# QMQ简介
QMQ是一个可靠的消息队列，qmq 中最重要的3个组成部分是producer,broker和consumer这三个部分都可以分布。
producer指的是消息的生产者，subject是消息队列中的消息主题，可以理解为一个消息的分类，或者消息的目录。
consumer在消费消息的时候就是按照subject来进行订阅与消费。
consumer.addListener时需要传入prefix，如果一个consumer 同时对多个生产者生产的消息感兴趣时，它只需要
订阅这两个消息的共同前缀即可。
## broker
broker是qmq 可靠消息队列的服务器端，生产者先将消息发送到broker，broker会将消息推送到所有订阅了该类消息
的consumer，这个的作用有点类似有dubbo中的zookeeper。
## broker group
qmq broker 的集群，在qmq目前的实现中，该group即对应着dubbo 的group，不允许使用者进行自行指定。

## consumer group 
在qmq中，所有的consumer都属于某一group，一个group中的consumer形成一个集群，
在broker 将消息推送到consumer的时候，给每个consumer group 推送一条消息，比如
groupA中有10个consumer，broker会使用负载均衡策略从10 geconsumer中选取一个consumer推送消息，
如果你的消息是广播模式，那么每台机器自己就是一个group就可以了（订阅的时候consumer group）留空 qmq client会自动为每台机器生成
一个组。

# 注意事项
QMQ为了在分布式环境中确保消息一定送达，所以采用重试机制直到确认消息被消费成功，由于分布式环境的不确定性，所以会存在，实际消费成功了，
但是消息还是重发的情况，所以Consumer端应该做幂等设计来消除这种重复对业务的影响，QMQ不承诺不发重复消息。
1.1.0版本的qmq中新增了消息过期的时间，客户端更新到1.1.0后MessageProducer新增了接口：
`Message generateMessage(String subject, long timeDelay, TimeUnit timeUnit);`
默认的过期时间是15分钟，最大过期时间不能超过24小时。

QMQ从用了consumer group的方式来处理订阅模式。QMQ里面所有的消费者，必须属于某个集群（consumer group），一个consumer gorup里有一个或者多个消费者，QMQ Broker 在收到一条消息后会给每个consumer gorup 发送一条消息，在代码的实现上只需要consumer group为空即可

`QmqConsumer(prefix="${your prefix}")
public void onMessage(Message message){
  //
}`

# Producer
**消息发送状态监听器**
在Producer端，业务可以通过注册MessageSendStateListener来监听消息是否发送到Broker(注意，这里是指是否发送到Broker，不是 指是否发送到Consumer)。
`public class Listener implements MessageSendStateListener{
  public void onSuccess(Message message){
    System.out.println(message.getMessageId() + "send to broker sucess");
  }
  public void onFailed(Message message){
    System.out.println(message.getMessageId() + "send to broker failed");
  }
}
 
private final MessageSendStateListener listener = new Listener();
 
producer.sendMessage(message, listener);`

**消息类型**
根据业务对消息可靠性的需求，producer支持三种不同类型的消息，从上到下可靠性依此降低：

事务持久消息 (需要数据库)
非事务持久消息
非事务非持久消息
这三种类型的消息对producer的配置方式也稍微不同，下面依此介绍。
## **配置**
### 事务持久消息
事务持久消息的意思是业务操作和发送消息在同一个事务里，这样业务操作如果成功，消息也一定会成功，业务操作失败消息也不会发送出去。这件事情的意思在什么地方呢？请看下面的例子：
public void payOrder(Order order){
 //更新数据库状态表示支付成功
   updatePayState(order);
   //发送消息通知商户系统支付成功
   producer.sendMessage(buildMessage(order));
}`
这样的代码，数据库的操作和消息的发送不在同一个事务里，可能存在数据库更新成功而消息没有及时发给商户，
所以需要将这两个操作放在一个事务里执行。

`@Transactional`
`public void payOrder(Order order){`
   `//发送消息通知商户系统支付成功`
   `producer.sendMessage(buildMessage(order));`
   `//更新数据库状态表示支付成功`
   `updatePayState(order);`
`}`

## 如何开启事务持久型消息？
使用TransactionManager(QMQ 1.x & 2.x 版本)
Qmq通过重写Spring的DataSourceTransactionManageer来确保消息的持久化和业务操作在同一个事务中，
，如果目前的应用重新实现了Spring的TransactionManager则需要继承一下qunar.tc.qmq.producer.tx.TransactionManager。

如果业务应用的数据源mysql是单instance，则在spring配置文件中配置
`<bean id="transactionManager" class="qunar.tc.qmq.producer.tx.TransactionManager">`
    `<constructor-arg name="dataSource" ref="prodDataSource" />`
`</bean>`
`<!-- 必须指定成qmq提供的事务管理器 -->`
`<tx:annotation-driven transaction-manager="transactionManager" />`

如果业务应用的数据源mysql是多instance，则在spring配置文件中配置
`<bean id="transactionManager" class="qunar.tc.qmq.producer.tx.TransactionManager">`
    `<constructor-arg name="dataSource" ref="prodDataSource" />`
        `<constructor-arg name="instanceDatasouce" ref="instanceSingletonDataSource"/>`
`</bean>`
`<!-- 必须指定成qmq提供的事务管理器 -->`
`<tx:annotation-driven transaction-manager="transactionManager" />`

其中dataSource为本身业务的datasource，instanceDatasouce是一个datasource的集合，里面有一个List需要注入多个mysql instance的datasource，trackerRegistry为 qmq_task dubbo服务的注册中心地址

配置生产者：
`<bean id="messageProducer" class="qunar.tc.qmq.producer.MessageProducerProvider" >`
        `<property name="transactionManager" ref="transactionManager" />`
`</bean>`
## 在QMQ 3.x & 4.x 版本中，QMQ不再使用TransactionManager来管理事务，而是提供了新的TransactionProvider机制。
## 请看下面的示例代码：
`<!-- 以下为多数据源情况下配置transaction provider的方法，和前面提到的TransactionManager配置方法类似 -->`
`<bean class="qunar.tc.qmq.producer.tx.SpringTransactionProvider">`
    `<constructor-arg name="bizDataSource" ref="数据源bean" />`
    `<constructor-arg name="shardDataSource" ref="instanceSingletonDataSource"/>`
`</bean>`
 
 
`<!-- 以下为单数据源情况下配置transaction provider的方法，和前面提到的TransactionManager配置方法类似 -->`
`<bean class="qunar.tc.qmq.producer.tx.SpringTransactionProvider">`
    `<constructor-arg name="bizDataSource" ref="数据源bean" />`
`</bean>`
 
`<!-- 不要配置 zk -->`
`<bean id="messageProducer" class="qunar.tc.qmq.producer.MessageProducerProvider">`
    `<property name="transactionProvider">`
       `<bean class="qunar.tc.qmq.producer.tx.SpringTransactionProvider">`
         `<constructor-arg name="bizDataSource" ref="数据源bean" />`
       `</bean>`
    `</property>`
`</bean>`
 
 
`<!--如果要发送事务消息-->`
`<bean id="transactionManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">`
    `<property name="dataSource" ref="数据源bean(与上面的要相同)"/>`
`</bean>`
`<tx:annotation-driven/>`
这样在事务生效的时候会使用事务消息，在不启用事务的时候会自动降级到非事务持久消息。

## 非事务非持久消息
在有的业务场景种，我们对可靠性要求很低，比如在网络出现异常时，消息出现丢失也对业务没有任何影响。比如在数据库更新之后，发送一个消息记录一条日志，这个日志记录只需尽可能确保记录成功就可以了，即使记录失败对业务也无任何影响，那么这个时候你可以选择使用非事务非持久消息，这种消息的性能也是最高的。

非事务非持久消息即不保证事务，也不将消息持久化。发送的消息只是放在内存队列中，然后发送

## 延迟和定时消息投递
延迟和定时消息投递是qmq 1.3.1及以上版本的新增功能。即可以让qmq将消息延迟指定的时间送达。比如，用户下单之后，如果一个小时内没有支付，系统会取消订单，在以前我们可能使用一个定时任务定时来扫库，现在我们可以在下单之后发送一条一个小时后送达的延迟消息，当收到消息后判断该订单是否支付，如果没有支付取消订单。

# 消息推送策略
下面的规则对于实时消息和延迟消息都适用

如果该subject从来没有消费者订阅过，那么在消费者上线之前的消息不会重新推送给消费者，不过如果这些消息是可靠消息的话，qmq会保留三个月内的历史消息，可以重放这些消息
如果该消费者订阅过这个消息，现在只是临时下线(比如故障处理等)，则消费者再次上线后消息会被重新推送给消费者
如果消费者消费过这个消息，但是之前都消费失败了，然后消费者离线，那么将根据之前的消费次数和过期时间做出重发决定:
如果之前已经消费过最低消费次数(这是qmq配置的，目前是3次)，但是现在消息过期了，则不再重推这条消息
如果之前消费的次数低于最低消费次数，但是现在消息过期了，那么消费者上线后会继续推送消息，直到满足最低次数条件
如果消费者离线再上线一直在过期时间内，则消费者再次上线后会重推这些消息


