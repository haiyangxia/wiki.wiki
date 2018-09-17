1、netstat -ano | findstr "8001"    查看端口8001被哪个进程占用；由下图可以看出，被进程为3736的占用

2、查看进程号为3736对应的进程；由下图可以看出，是被java.exe占用了

命令：tasklist | findstr "3736"

3、结束该进程
命令：taskkill /f /t /im java.exe

4、查看所有的端口占用情况

命令：netstat -ano