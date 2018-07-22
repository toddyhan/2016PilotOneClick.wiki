## 环境信息

* PC：Windows10
* 车机：雅阁混动锐领
（附上车辆信息照片）

## 破解步骤

> 特别说明：本贴是基于汽车之家论坛共享资料整理的。由于汽车之家上的帖子有些操作步骤缺失，导致报了一些错。在此进行了整理。
> 汽车之家帖子链接：[汽车之家论坛-关于16款雅阁破解车机安装app](https://club.autohome.com.cn/bbs/thread/e1d58b8a5d132eb0/61145069-1.html)

### PC端准备

1. windows笔记本，安装java环境，检查是否安装OK

![java](https://github.com/toddyhan/2016PilotOneClick/blob/master/java.png)

2. windows笔记本，安装adb，[adb工具下载路径](http://g.pconline.com.cn/dl/pc/359035.html)，检查工具是否可用。

![adb](https://github.com/toddyhan/2016PilotOneClick/blob/master/adb.png)

3. 准备一个wlan网络，可以是自己家里的无线路由，也可以是手机热点。
   这个wlan网络的功能是，PC用adb命令，通过这个网络与车机通讯。

4. 把本仓工具下载到本地，可以放到C盘，例如C:\OneClick，把adb工具中的文件也拷贝到这个路径下。

5. 在PC上，提前把想要安装的应用的apk包下载好，放到本仓OneClick工具的同目录下。例如网易云音乐，高德地图车机版。

6. 本仓默认带的bin目录下的exe文件是不全的，我实际执行时，发现缺少grep.exe，head.exe等，请查看bin目录的readme，里面有下载的路径，可用自行下载后，放到C:\OneClick\bin下，重名的覆盖即可。[完整exe文件的下载路径](http://unxutils.sourceforge.net/)

### 车机端准备

1. 车机端没有什么特殊准备，保证跟PC接入了同一个wlan即可。接入后，到设置-wifi-wifi信息里面查看一下IP地址，然后在PC端ping一下，保证能通就行了。

2. 在PC上，打开cmd，执行connect命令，显示Connected就说明连接成功。车机是默认监听5555端口的，工具也是默认连接5555端口。

### 开始破解

1. 真正的破解步骤，执行很简单，就是执行工具脚步，带两个参数：车机的IP地址，和要安装的apk文件名称。

2. 原理解读：浏览一下[OneClickInstall.sh](https://github.com/toddyhan/2016PilotOneClick/blob/master/OneClickInstall.sh)可以看出，这个工具首先是对车机进行root，获取root权限。成功之后，把车机上的Whitelist.xml文件取下来，然后把第二个参数apk文件的签名、包名等添加到Whitelist.xml，然后再上传回指定路径，对车机执行reboot，重启之后，执行install对应用进行安装。经多次验证，只要whitelist里面有你要安装的apk的签名、包名，都可以安装成功。如果没有、或者不正确，都会报INTERNAL_ERROR
![error](https://github.com/toddyhan/2016PilotOneClick/blob/master/error.png)

### 特别说明

如果执行过程中正常，最后报了internal error，说明whitelist.xml没有把安装包加进去。可以手工加。
在C:\OneClick目录下，有whitelist.xml文件，打开看看结构，自己手工增加一个application，其他属性不变，把应用名称，包名，和签名添加进去，然后手工push到指定目录下，重启车机，然后手工install。application示例，以网易云音乐为例：

```
<application>
    <property>
        <name>netease_music</name>
        <package>com.netease.cloudmusic</package>
        <versionCode>1-999999999</versionCode>
        <keyStoreLists>             
            <keyStore>3082038f30820277a00302010202041b2514e1300d06092a864886f70d01010b05003077310f300d060355040613063331303030303111300f060355040813085a68654a69616e673111300f0603550407130848616e675a686f7531133011060355040a130a436c6f75644d7573696331153013060355040b130c436f72702e4e65746561736531123010060355040313094c69616e674a69616e3020170d3133303132303134343332305a180f32303633303130383134343332305a3077310f300d060355040613063331303030303111300f060355040813085a68654a69616e673111300f0603550407130848616e675a686f7531133011060355040a130a436c6f75644d7573696331153013060355040b130c436f72702e4e65746561736531123010060355040313094c69616e674a69616e30820122300d06092a864886f70d01010105000382010f003082010a0282010100d4eb1197057d6aadc01780a5374f6317b7300937ee2689e4532442c1f645889b35987003b7399b65f402e83fa2713ff4eb948d51a9ff58eb826fcc4d3df0d27aba22205f91f871946990d5c95b438262d7aaec6ca43f6f0b9e1c82f96300156e0647232873699b5194807121f15836003a05caf5b9a1e1835f511f9fcced9cc8019487d0dd8b54838ee334d75abee122c84e7b50e32196d909ca7cdc6b42f720491624bdcb08d24a5b91025a49aa1a5314ca21321655bd9dd2b530e3adbb2511faf4eb33c250a750991548abfdc0a25a113ee775d70db9776af68230cf4db54348871b16b3ac7e36abc2ea674bda2e7398443ed5a516efc7e6cc647e49b651750203010001a321301f301d0603551d0e04160414afecb0251960e67e88fcf419f9bf29d90feabb70300d06092a864886f70d01010b050003820101006348db444925ca715103a9a3d1eb4874dcc5b85034dc56e812091043fce64f10bdf584635bf90b6f16d5d4afa189972fac9588f2988afb33fe9a564383f0789a8ec820cdeb96a724df35f79bdbe08127c3ba2564b3c86a561e552728cb24b979a93c4d85d4265f81b0cb0482e1fb0ceedc87209fbc1a0173b0f37b24521a64e7cd24279cb1cc2ff9ca0dcff772296e34388c0599339ef7690e3cba988085e0a7951d7b539d35f70e7e5ec46e16a0a89b27edcbed76f1990ec8521ebad2311e73aa25e18902a87e55747c0a9fb4c0be1dfea47d172cbee1c090a4cbd393f13be9599a4088e3892c9a2363ef0c0cbbe5b276a9b6ff18828812449df0bb10c8bbf2</keyStore>
        </keyStoreLists>
    </property>
    <controlData>
        <withAudio>with</withAudio>
        <audioStreamType>null</audioStreamType>
        <regulation>null</regulation>
        <revert>no</revert>
    </controlData>
</application>
```
改好之后，push和install的步骤：

```
.\adb.exe push whitelist-new.xml /data/local/tmp/whitelist.xml
.\adb.exe shell "su -c 'cp /data/local/tmp/whitelist.xml /data/system/'"
.\adb.exe shell "su -c 'mount -o remount,ro /system'"
.\adb.exe shell "su -c 'reboot' 2>/dev/null"
.\adb.exe disconnect
.\adb.exe connect 192.168.0.104
.\adb.exe install yunyinyue.apk
```

手工安装的截图：

![manual](https://github.com/toddyhan/2016PilotOneClick/blob/master/manual.png)

> 另外，Oneclick工具也支持在linux上执行，同样需要安装java，adb。我没有真实验证，不过，看脚步，本身就是linux的脚步，只是包了一层支持windows执行了而已。
> 原理上，只要whitelist添加了相应的应用，车机就允许安装了。无论是通过工具的第二个参数传入的方式安装，还是usb安装。雅阁车机打开应用列表，可以看到usbinstall的选项。通过U盘插入usb也是可以安装的。


