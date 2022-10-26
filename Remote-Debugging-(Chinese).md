# 远程调试

> :warning: **警告** 
>  
> 在开始此部分前，请确认您已阅读过 [调试与维护 - 安全警告 & 注意事项]() 部分并了解调试前需要进行的硬件准备。  

<br>
<br>

## 首次进行远程调试时所需要进行的准备

> 首次开始远程调试前您需要安装一些必要的软件并进行一些设置。如您已完成过这些配置，可[点此跳过](#对机器人进行远程调试)此部分。  

为了满足远程调试的需要，实验室设置了一台Windows PC作为远程调试时的管理与监控设备。  

此PC拥有：  
- 获取来自树莓派的显示输入的HDMI采集卡  
- 控制车辆电源开关的Python脚本
- 监控可调电源的上位机软件
- 拍摄机器人运转的摄像头  

> 遗憾的是，虽然能够看到来自树莓派的显示画面，但目前无法透传键鼠信号以操作树莓派的Ubuntu桌面环境。对树莓派的访问仍需使用SSH连接完成。

<br>

### SSH客户端

为了控制机器人上的树莓派且方便管理，您需要安装一个SSH客户端软件。Windows用户推荐使用[MobaXterm](https://mobaxterm.mobatek.net/)，macOS/Linux用户推荐使用[Termius](https://termius.com/)，当然您也可以使用任何您熟悉的其他SSH客户端。之后将有部分（[点此跳转](#通过SSH访问并控制树莓派)）详细介绍如何远程连接并控制树莓派。

<br>

### Parsec远程桌面

为了能在远程调试时看到机器人的运转情况并在紧急情况时或是完成调试后关闭机器人的电源，你须远程连接至实验室的PC。这需要使用Parsec远程桌面，您可以通过安装客户端（[点此下载](https://parsec.app/downloads)）或直接在网页中（ <https://web.parsec.app/> ）登录来访问此服务。在此建议使用客户端软件以获得更好的稳定性。

> :warning: **注意**
>
> Parsec在中国大陆的网络环境中有机率不可用。您可能需要使用科学上网工具以访问Parsec网站以及下载客户端。
> 
> 客户端在大部分网络环境下可以直接连接，但在如中国移动提供的家庭宽带等部分网络环境下同样不可用。客户端默认不使用代理，需要手动修改配置文件进行设置，请见 [Configure App-Level HTTP Proxy](https://support.parsec.app/hc/en-us/articles/5805484240269-Configure-App-Level-HTTP-Proxy)。

您需要自行注册一个Parsec账号并且通过邮箱激活账号。在注册完成后点击客户端/网页左侧的 `Friends` 图标，点击 `Add Friend` ，输入 `Mochi#11104763` 并确认以发送好友申请。  
<img width="1072" alt="Screen Shot 2022-10-25 at 19 21 50" src="https://user-images.githubusercontent.com/36181581/197946379-94952130-0b3a-4e3c-8ee5-4235abf217d3.png">  
<img width="1072" alt="Screen Shot 2022-10-26 at 13 56 37" src="https://user-images.githubusercontent.com/36181581/197946424-22ddcf70-5cf0-4663-ab0e-5ca81b403874.png">  
随后在实验室的PC上打开Parsec客户端，点击 `Friends` 图标，点击 `View Friend Requests` 并通过您刚才发送的申请。至此您应当在自己的计算机上看见一个名为 `EB375-LAB` 的远程主机。  
<img width="1072" alt="Screen Shot 2022-10-26 at 13 59 56" src="https://user-images.githubusercontent.com/36181581/197946825-63259557-93cc-4879-bdb5-1dc470a71891.png">  
最后您需要在实验室的PC上点击 `Friends` 图标，选择您的账号并在弹出的窗口中勾选所有选项以获得随时对实验室的PC的远程控制能力。  
<img width="1072" alt="Screen Shot 2022-10-26 at 14 00 09" src="https://user-images.githubusercontent.com/36181581/197946857-9b2742da-54e1-44ed-95f0-8df3e92469fe.png">  

<br>
<br>

## 对机器人进行远程调试