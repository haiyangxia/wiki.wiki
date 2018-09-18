1. 部署服务，确定tomcat 启动完成。
2. 通过 socat  TCP4-LISTEN:10043,fork,range=本机IP/32 TCP4:127.0.0.1:9002命令连接远程机器。（需要vim startenv.sh 确认端口是不是 9002）
3.在IDEA中打开自己想要调试的项目，打上项目调试功能处的断点，在IDEA中run->edit configurations中配置host和port进行热部署
host为服务器的ip,port为自己映射的10043端口。
4. debug 后进入线上机器，在 access.log中copy一条访问记录
5. 通过 `http://tool.chinaz.com/tools/urlencode.aspx `  解码工具，查看解码后的url地址。可以在chrome下载个jsonView插件，方便看json串