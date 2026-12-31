## I. Computer hardware

![](../assets/img/honor-laptop.jpg)









## II. Win11不联网安装 跳过联网激活的终极教程

windows11安装需要连接网络才可以进行下一步，如何跳过连接网络直接安装

### 1. :绕过OOBE，

不链接网络安装Windows11

shift+f10:打开命令行
windows/system32/oobe/BypassNRO

系统会重启，之后有【我没有网络】选项



### 2. :先链接手机的热点，

然后关闭热点，就可以离线安装


## III. windows10 备份与还原


### 1. 配置还原点
打开系统属性中的系统保护
![](../assets/img/winret.jpg)

### 2. 配置还原设置
![](../assets/img/winret3.jpg)

### 3. 创建还原点
![](../assets/img/winret1.jpg)
![](../assets/img/winret2.jpg)




### 4.系统还原
![](../assets/img/winret4.jpg)
![](../assets/img/winret5.jpg)
![](../assets/img/winret6.jpg)

## IV. Windows什么是 TPM

TPM (受信任的平台模块) 可用于提高电脑的安全性。  它可由 BitLocker 驱动器加密、Windows Hello 等服务用于安全地创建和存储加密密钥，以及确认设备上的操作系统和固件符合要求，并且未被篡改。

通常，它是母板上单独的芯片，但 TPM 2.0 标准允许 Intel 或 AMD 等制造商将 TPM 功能构建到芯片组中，而无需单独的芯片。
![](../assets/img/win-tpm.jpg)

### 如何查看电脑是否已有 TPM？

#### 1:很可能你的电脑已经拥有TPM，

而且如果使用年限小于 5 年，则应具有 TPM 2.0。 

若要了解你的 Windows 10 电脑是否已拥有它，请转到“开始”>“设置”>“更新和安全”>“Windows 安全”>“设备安全”。 如果已拥有，屏幕上将看到" 安全处理器 "部分。

#### 2:下一步是了解电脑的 TPM 版本。

 选择“安全处理器详细信息”，并在显示的屏幕上查找“规范版本”。 它应显示“1.2”或“2.0”。

##  V. 文件删除需要SYSTEM权限

对某些文件删除需要SYSTEM权限，使用下面方法可以解决

### 1.高级按钮  
![](../assets/img/win-system1.jpg)

### 2.更改，在框内输入Everyone   
![](../assets/img/win-system2.jpg)
### 3. 编辑,为Everyone勾选所有权限	
![](../assets/img/win-system3.jpg)

## VI. windows10录音

出现回音与电流滋滋音的解决办法

### 1. 双击打开任务栏中

的声音符号，打开声音设置

![](../assets/img/win-sou1.jpg)
### 2. 找到录音，

双击打开麦克风阵列，

![](../assets/img/win-sou2.jpg)
### 3. 找到侦听一栏，

去掉侦听此设备

![](../assets/img/win-sou2.jpg)
### 4，找到级别一栏，

将麦克风加强设置威0.0dB

![](../assets/img/win-sou3.jpg)
### 5，找到高级一栏，

勾选启用音频增强

![](../assets/img/win-sou4.jpg)

## VII. 文件的后缀名

### 1:Windows文件管理器

无法显示文件的后缀名

原因
这是因为在文件管理器中的查看没有打开后缀名造成的
解决办法
在文件管理器中点击上面的查看菜单，然后找到文件拓展名对话框，勾选上就可以看到文件的后缀名显示出来了

### 2:无法隐藏的文件

###  原因

这是因为在文件管理器中的查看没有开启隐藏项目造成的

### 解决办法

在文件管理器中点击上面的查看菜单，然后找到隐藏文件对话框，勾选上就可以看到隐藏的文件的显示出来了
![](../assets/img/win-suffix.jpg)

## VIII. 常见错误

- 1删除不了的软件，可以使windows进入安全模式后，进行删除

- 2本地磁盘(C:)本地磁盘是Volume label，C是drive letter or path

- 3可以把 powershell 理解为 cmd 的升级版。

- 4程序出现乱码：将unicode改为UTF-8

- 5 <font color="Red">不要修改打开exe的默认方式，否则无法打开任何应用程序</font> 
- 运行某个程序    在cmd下输入start **.exe
- 查看SSD`按 Ctrl + Shift + Esc,打开性能,点磁盘，右上角通常会显示 SSD 或 HDD`
- 卸载windows store安装的软件,开始菜单里找到你想卸载的应用，右击（或长按），在弹出的菜单里选择“卸载



##  IX. 什么是凭据管理器Credential Manager

凭据管理器使你能够查看和删除用于登录网站、连接的应用程序和网络的已保存凭据。

### 1. 凭据管理器的原理

Windows 凭据管理是这样一个过程：操作系统从服务或用户接收凭据，并保护该信息，以便将来提供给身份验证目标。 对于已加入域的计算机，身份验证目标是域控制器。 身份验证中使用的凭据是将用户身份与某种形式的真实性证明关联的数字文档，例如证书、密码或 PIN。

默认情况下，Windows 凭据通过 Winlogon 服务针对本地计算机上的安全帐户管理器 (SAM) 数据库进行验证，或针对已加入域的计算机上的 Active Directory 进行验证。 凭据通过登录用户界面上的用户输入或通过应用程序编程接口 (API) 以编程方式收集，以提供给身份验证目标。

本地安全信息存储在注册表中的 HKEY_LOCAL_MACHINE\SECURITY 下。 存储的信息包括策略设置、默认安全值和帐户信息，例如缓存的登录凭据。 SAM 数据库的副本也存储在此处，但对其进行了写保护。

  ### 2. 打开凭据管理器

  若要打开凭据管理器，请在任务栏上的搜索框中键入“凭据管理器”，然后选择“凭据管理器控制面板”。 
 ![](../assets/img/win-credit1.jpg)

### 3. 选择凭据管理器 

选择“Web 凭据”或“Windows 凭据”以访问要管理的凭据。
![](../assets/img/win-credit2.jpg)

## X. windows分区
![](../assets/img/win-partation.jpg)
![](../assets/img/win-partation1.jpg)
![](../assets/img/win-partation2.jpg)
![](../assets/img/win-partation3.jpg)
![](../assets/img/win-partation4.jpg)
![](../assets/img/win-partation5.jpg)


▶ Primary partition
The primary partition is the boot partition of the hard disk. It is independent and the first partition of the hard disk. Under normal circumstances, the C drive is the primary partition on the hard disk, also known as the "boot partition". Because the operating system and motherboard identify as the first partition of this hard disk, the C drive will always be in the first position of all disk partitions.

An HDD allows users to create a maximum of four primary partitions. After a user creates four primary partitions, no extended partitions can be created.

▶ Extended partition
In addition to the main partition, the remaining disk space is the extended partition. The extended partition is a concept. When the entire hard disk is divided into one primary partition, there is no extended partition.

▶ Logical partition
The extended partition cannot be used directly, it must be divided into several logical partitions to allow users to perform next operations. So, we can say that all logical partitions are part of an extended partition. If the extended partition is no longer partitioned, then the entire extended partition is a logical partition.

### MBR (Master Boot Record)


On an MBR disk, if you wish to create 3 primary partitions, then you can only create one logical partition with the rest of the space. The result would be the following picture shows:

• MBR disk can only boot the system from the primary partition.
• You cannot boot your computer without a primary partition.
• The number of primary partitions depends on your needs but can't be over 4.
• You can create many logical partitions to store your data if you need and the disk capacity is sufficient.
![](../assets/img/mbr-partitions.jpg)


Primary partition and logical partition are two different partitions that each has their own roles but both can store data, so we can’t say which is better. Only two types work well, your disk and PC can perform well.

By the way, we should mention an important thing: **GPT** disk doesn’t need a primary and logical partition. It’s different from an MBR disk. All partitions can be used as primary partitions of the MBR disk.

## XI. windows reset重新安装

![](../assets/img/win-reset.jpg)