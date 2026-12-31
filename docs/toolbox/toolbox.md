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

## IV. FFmepg

### 1. 只修改音频音量，不重新编码视频

`ffmpeg -i input.mp4 -filter:a "volume=2.0" -c:v copy output.mp4`

### 2. 微信upload出现0S视频提示

#### 2.1 ffprobe检查

```
Input #0, mov,mp4,m4a,3gp,3g2,mj2, from '.\x.mp4':
Metadata:
major_brand : iso6
minor_version : 1
compatible_brands: iso6dsmsmsixdash
creation_time : 2026-07-28T15:15:48.000000Z
encoder : GPAC-2.4-revrelease
Duration: 00:00:47.60, start: 0.000000, bitrate: 848 kb/s
Stream #0:00x1: Video: h264 (High) (avc1 / 0x31637661), yuv420p(tv, bt709, progressive), 1280x720, 246 kb/s, SAR 1:1 DAR 16:9, 25 fps, 25 tbr, 12800 tbn (default)
Metadata:
handler_name : VideoHandler
Stream #0:10x2: Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, stereo, fltp, 128 kb/s (default)
Metadata:
handler_name : ISO Media file produced by Google Inc.
```

####  2.2文件信息解读

文件封装格式：**MP4 (mov 容器)**

##### 元数据 Metadata

- `major_brand: iso6`：MP4 版本标识
- `creation_time: 2026-07-28T15:15:48Z`：文件生成时间 UTC
- `encoder: GPAC‑2.4‑revrelease`：由 GPAC（MP4Box）工具生成

##### 文件整体信息

- **时长**：`00:00:47.60` → 47.6 秒
- **总码率**：`848 kb/s`

##### 视频流 Stream #0:0

- 编码：**H.264 High Profile**
- 色彩：`yuv420p`，BT.709 色彩空间（高清视频标准）
- 分辨率：**1280×720 (720P)**，画面比例 16:9
- 视频码率：`246 kb/s`
- 帧率：**25fps**

##### 音频流 Stream #0:1

- 编码：**AAC‑LC**
- 采样率：`44100 Hz`，立体声
- 音频码率：`128 kb/s`

#### 2.3 在微信upload时提示是0s原因

1. GPAC 输出的这个 MP4，`moov`盒子（存放时长、轨道索引的元数据）放在**文件末尾**。
2. 微信的解析器只读取文件开头一小段，不会扫描整个文件去找末尾的 moov；读不到时长元数据，直接判定为 0 秒，无法正常发送 / 上传。
3. 另外文件品牌标记 `compatible_brands: iso6dsmsmsixdash`，这是 DASH 分片兼容标记，普通 MP4 解析器对这种组合兼容性差，加重识别异常。

**本地播放器完整扫描整个文件可以播放；微信只读文件头部，拿不到时长信息 → 0 秒**。

#### 2.4 解决办法

修复命令（FFmpeg，无损封装，不重新编码，速度快）

```
ffmpeg -i b.mp4 -c copy -movflags +faststart bfix.mp4
```

### 3. 用JPG和MP3合成mp4

```
ffmpeg -y -loop 1 -i yarn.jpg -i yarn.mp3 -filter:v "scale=trunc(iw/2)*2:trunc(ih/2)*2" -c:v libx264 -tune stillimage -c:a aac -b:a 192k -pix_fmt yuv420p -shortest output.mp4
```

### 4. 动态文字水印

```
ffmpeg  -i in.mp4 -vf "drawtext=text='DYDTEK':x=mod(60*t\,w):y=abs(sin(t/3))*h*0.7:fontsize=48:fontcolor=red:alpha=0.6" output.mp4

ffmpeg  -i in.mp4 -vf "drawtext=fontfile='C\:/Windows/Fonts/simhei.ttf':text='DYDTEK':x=mod(60*t`\,w):y=abs(sin(t/3))*h*0.7:fontsize=48:fontcolor=red:alpha=0.6" output.mp4

ffmpeg  -i in.mp4 -vf "drawtext=fontfile='C\:/Windows/Fonts/msyhbd.ttc':text='dydtek.com':x=mod(60*t\,w):y=abs(sin(t/3))*h*0.7:fontsize=48:fontcolor=red:alpha=0.4:borderw=2:bordercolor=black:shadowx=2:shadowy=2:shadowcolor=black@0.4" output.mp4
```

### 5.  想从第 10 秒开始，取 50 秒
`ffmpeg -i input.mp4 -ss 10 -t 50 output.mp4 `