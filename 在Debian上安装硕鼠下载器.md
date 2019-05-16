* [**English version**](https://github.com/dreamrover/bigrats-go/wiki/Install-Bigrats-on-Debian)<br>

（以下步骤已在Debian10上测试过）<br>
## 1. 安装bigrats-go的运行时环境
### 1.1 安装Qt5运行时环境<br>
* sudo apt-get install libqt5printsupport5 libqt5widget5<br>
### 1.2 安装用于合并视频片段的[avidemux](http://fixounet.free.fr/avidemux/)<br>
在文件/etc/apt/sources.list中添加下面这行：<br>
`deb http://ftp.kaist.ac.kr/debian-multimedia/ buster main`<br>
（注意将_buster_替换成你所安装的Debian版本的开发代号）
* sudo apt-get update -oAcquire::AllowInsecureRepositories=true<br>
* sudo apt-get install deb-multimedia-keyring
* sudo apt-get update
* sudo apt-get install avidemux-cli<br>
（可以同时安装带图形界面的avidemux-qt5用于手动合并或编辑视频）<br>

## 2. 安装bigrats-go可执行文件及运行时库<br>
从[releases](https://github.com/dreamrover/bigrats-go/releases)下载为Debian编译的二进制包（仅提供64位版），解压至/opt目录，然后：<br>
### 2.1 安装qtdrv.ui库<br>
* cd /opt<br>
* sudo cp -d lib/* /usr/lib<br>
### 2.2 添加可执行权限<br>
* cd /opt/bigrats-go<br>
* chmod +x bigrats<br>

## 3. 配置火狐浏览器<br>
### 3.1 安装硕鼠下载器插件flvcd-helper<br>
从[https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper](https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper)安装插件<br>
### 3.2 在火狐浏览器的content type中将bigrats-go设置为默认程序<br>
* 关闭火狐浏览器，编辑 ~/.mozilla/firefox/xxxxxxxx.default/handlers.json 文件，向其中加入包含bigrats的一项:<br>
`{
    "defaultHandlersVersion": {
        "en-CA": 1,
        "en-US": 4
    },
    "mimeTypes": {
        "application/pdf": {
            "action": 3,
            "extensions": [
                "pdf"
            ]
        }
    },
    "schemes": {
        "ircs": {
            "action": 2,
            "ask": true,
            "handlers": [
                null,
                {
                    "name": "Mibbit",
                    "uriTemplate": "https://www.mibbit.com/?url=%s"
                }
            ]
        },
        "mailto": {
            "action": 2,
            "ask": true,
            "handlers": [
                null,
                {
                    "name": "Yahoo! Mail",
                    "uriTemplate": "https://compose.mail.yahoo.com/?To=%s"
                },
                {
                    "name": "Gmail",
                    "uriTemplate": "https://mail.google.com/mail/?extsrc=mailto&url=%s"
                }
            ]
        },
        "irc": {
            "action": 2,
            "ask": true,
            "handlers": [
                null,
                {
                    "name": "Mibbit",
                    "uriTemplate": "https://www.mibbit.com/?url=%s"
                }
            ]
        },
        "webcal": {
            "action": 2,
            "ask": true,
            "handlers": [
                null,
                {
                    "name": "30 Boxes",
                    "uriTemplate": "https://30boxes.com/external/widget?refer=ff&url=%s"
                }
            ]
        }`
        _**,"bigrats": {**_
            _**"action": 2,**_
            _**"handlers": [**_
                _**{**_
                    _**"name": "bigrats",**_
                    _**"path": "/opt/bigrats-go/bigrats"**_
                _**}**_
            _**]**_
        _**}**_
    `}
}`<br>
（注意开头的bigrats前面有个逗号，不要漏了）
* 重新打开火狐浏览器，在 _about:preferences_ 的Applications项中，应该出现如下图所示包含bigrats的一行：<br>
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-firefox.png)

* 至此，配置完毕。现在可以像使用Windows版的硕鼠下载器一样使用了，解析视频之后，点击“硕鼠专用链下载”，即可自动启动客户端：<br>
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-debian-buster.png)