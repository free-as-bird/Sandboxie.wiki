## EN
1.[Open](https://github.com/free-as-bird/Sandboxie/releases/latest/download/Sandboxie_x64.zip) to download the latest modified version of the software.<br>
2.[Open](https://github.com/sandboxie-plus/Sandboxie/releases/latest) to download the latest original version of the software, complete the installation, and exit the software.<br>
3.In the command prompt (Administrator), run the following commands one by one:

`cd /D "C:\Program Files\Sandboxie-Plus"`<br>
`KmdUtil.exe stop SbieDrv`<br>
`kmdutil.exe stop SbieSvc`

4.Extract Sandboxie_x64.zip to get SbieDrv.sys and SbieDrv.pdb, and sign SbieDrv.sys with a valid (can be expired but not revoked) driver signing certificate.<br>
5.Replace the corresponding files under C:Program FilesSandboxie-Plus with the two newly downloaded files.<br>
6.Run the Sandboxie Plus software, open Global Settings - Donation Support, and enter a "fictitious" license in the following format:

NAME: *<br>
DATE:<br>
TYPE:<br>
UPDATEKEY:<br>
SIGNATURE: *

Fields with * are required, but can be filled freely.<br>
7.Start enjoying all features for free.<br>
<img width="781" height="591" alt="image" src="https://github.com/user-attachments/assets/fc36f126-92aa-4749-b048-39415ce52564" />


## CN
1、[打开](https://github.com/free-as-bird/Sandboxie/releases/latest/download/Sandboxie_x64.zip)下载最新构建好的修改版软件。<br>
2、[打开](https://github.com/sandboxie-plus/Sandboxie/releases/latest)下载最新的原版软件，完成安装，并退出软件。<br>
3、在命令提示符（管理员）中依次运行以下指令

`cd /D "C:\Program Files\Sandboxie-Plus"`<br>
`KmdUtil.exe stop SbieDrv`<br>
`kmdutil.exe stop SbieSvc`

4、解压Sandboxie_x64.zip 提取 SbieDrv.sys 和 SbieDrv.pdb 用有效的（可以是过期但没有被吊销的）驱动签名证书签名 SbieDrv.sys<br>
5、用新下载的两个文件替换 C:\Program Files\Sandboxie-Plus\ 下对应的文件<br>
6、运行 Sandboxie Plus 软件，打开全局设置-捐赠支持，输入一个“莫须有”的许可证，格式如下：

NAME: *<br>
DATE:<br>
TYPE:<br>
UPDATEKEY:<br>
SIGNATURE: *

带有*表示必填，但可以自由发挥<br>
7、开始免费享受所有功能
<img width="751" height="615" alt="image" src="https://github.com/user-attachments/assets/e6c8c83c-5c1a-4702-8907-dbc753fb5ee3" />