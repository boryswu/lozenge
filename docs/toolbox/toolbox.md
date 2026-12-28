# Toolbox

## I. FileZilla登录出现无法连接到服务器的问题

### 错误日志

状态:	连接建立，等待欢迎消息...
响应:	220 Welcome to www.net.cn FTP service.
命令:	AUTH TLS
错误:	20 秒后无活动，连接超时
错误:	无法连接到服务器
状态:	正在等待重试...
状态:	正在连接 120.*.*.*:21...
状态:	连接建立，等待欢迎消息...
响应:	220 Welcome to www.net.cn FTP service.
命令:	AUTH TLS
错误:	尝试连接被用户终止

### 原因

是因为FTP的连接设置为FTP over TLS造成的。

![](../assets/img/fileftp.jpg)


FTP over TLS是指客户端显式请求（客户端发送"AUTH TLS"命令）对FTP会话加密。
目前虚拟主机不支持FTP over TLS的连接方式。因此虚拟主机服务器会拒绝请求TLS的连接。

### 解决方法

加密类型改为明文传输
![](../assets/img/fileftp1.jpg)

## II. SourceInsight

### 快捷键

ctrl+alt+c   
ctrl+=     define
alt+0      base type  
alt+ -      protocype:

### source insight右边的项目文件列表没有显示

在view->panels下，勾选project file list
![](../assets/img/ssprojectlist.jpg)

### 显示函数的outlining(概述)

![](../assets/img/ssoutling.jpg)

### project window窗口独立的问题

把最小化的project window窗口拖到source insight最右端滑块处，调整位置 当出现箭头所指的方框的时候，释放按钮，即可成功把project window嵌入到窗口中。
![](../assets/img/ssprowindow.jpg)
![](../assets/img/ssprowindow1.jpg)

## III. VNC远程控制的使用

### 服务器端

1:安装VNCserver  
2:打开option，选择认证方式是:VNC password

![](../assets/img/vnc_pass.jpg)
![](../assets/img/vnc_pass1.jpg)

### 客户端

- 1:安装VNCView,
- 2:输入VNCserver的IP地址，点击回车
- 3:输入VNC password之后，就可以连接上了

### 外网Internet链接

通过外网IP来连接本地机器
将无线路由器ip端口映射到运行VNCserver的私有ip地址上

### 安卓客户端与电脑端的注册码

注册码是:77NVU-D9G5T-79ESS-V9Y6X-JMVGA

RealVNC-Viewer_4.8.0.52006_apk