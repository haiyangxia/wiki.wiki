# 1. 安装zookeeper
tar -zxvf zookeeper 解压完后
进入conf文件夹 zoo-sample配置文件，将其改名为zoo.cfg
在 zookeeper 里面新建一个data 目录  
在 config 里面 配置dataDir
启动zookeeper   在bin 里面 有 zkServer.sh
bin/zkServer.sh start 

bin/zkServer.sh stop  关闭zookeeper
bin/zkServer.sh states  查看zookeeper 状态

================
进入bin目录输入
sudo ./zkCli.sh -server 10.93.83.143:2181
然后 ls /
ls /dubbo
可以查看dubbo 服务对外接口

查看消费者命令：
ls /dubbo/com.ivan.service.provider.UserService/consumers
查看生产者命令:
ls /dubbo/com.ivan.service.provider.UserService/providers