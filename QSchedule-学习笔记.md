## QSchedule是用来解决定时任务的单点问题
***
QSchedule 依赖于配置中心，在使用前必须确保应用已经在应用中心注册，
拿到properties 文件后放在resource资源目录下，应用启动的时候，就会自动注册任务，任务注册后默认是不启动的，
并且Cron表达式也是空的（不会调度）owner可以进入管理后台修改各项配置。
如果有多套环境并行开发的话，只需要在不同的profile里放置一个myid文件（文件名就叫myid），
里面放一个环境标识即可。

##  参数传递
Qschedule可以在后台里面填写json参数，然后在任务执行的方法里获取到参数，
在这里输入的参数是永久参数，也就是每次任务执行qschedule 都会将该参数传递给执行任务的应用。
参数的接收方法。

`public class Job{`
  `public void work(qunar.tc.schedule.Parameter parameter){`
     `//以keyvalue的方式获取参数`
     `String order = parameter.getString("order");`
 
  `}`
`}`
## 任务拆分
使用QSchedule任务拆分可以将任务拆分到多个workers同时执行任务，提高执行效率。QSchedule提供了多重任务拆分策略:
不拆分(即现在的方式)
广播(即任务开始执行时会调度所有当前可用的workers执行任务)
自动分片(设置将任务拆分成几片，然后根据可用workers的数量进行分配。比如当前可用workers数量为3,如果分片数为3片，则每个workers执行一个，如果分片数为2，则有一个worker空闲，如果分片数为4，则有一个worker将执行两个任务)
参数分片(在管理界面配置参数的地方配置json数组，QSchedule将根据json数组的数量分片，并且数组元素作为参数传递给worker)






