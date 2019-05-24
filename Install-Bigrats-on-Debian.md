* [**中文版**](https://github.com/dreamrover/bigrats-go/wiki/%E5%9C%A8Debian%E4%B8%8A%E5%AE%89%E8%A3%85%E7%A1%95%E9%BC%A0%E4%B8%8B%E8%BD%BD%E5%99%A8)

(The procedures bellow have been tested on Debian buster.)
## 1. Install runtime environment for bigrats-go
### 1.1 Install Qt5 runtime
* sudo apt-get install libqt5printsupport5 libqt5widgets5
### 1.2 Install [avidemux](http://fixounet.free.fr/avidemux/) for merging video segments
Add following line into /etc/apt/sources.list<br>
`deb http://ftp.kaist.ac.kr/debian-multimedia/ buster main`<br>
(replace _buster_ with your Debian codename, you can get it by `lsb_release -cs`)
* sudo apt-get update -oAcquire::AllowInsecureRepositories=true
* sudo apt-get install deb-multimedia-keyring
* sudo apt-get update
* sudo apt-get install avidemux-cli<br>
(you can also install avidemux-qt5 to merge video segments manually)

## 2. Install bigrats-go binaries
Download bigrats-go binaries built for Debian(x86_64 only) from [releases](https://github.com/dreamrover/bigrats-go/releases), extract to /opt, and:
### 2.1 Install qtdrv.ui library
* cd /opt
* sudo cp -d lib/* /usr/lib
### 2.2 Add execute permission
* cd /opt/bigrats-go
* chmod +x bigrats

## 3. Configure Firefox
### 3.1 Install flvcd-helper extension for Firefox
Install the extension from [https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper](https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper)
### 3.2 Set bigrats-go as the default program in content type
* Close Firefox, edit ~/.mozilla/firefox/xxxxxxxx.default/handlers.json, and add bigrats into it:<br>
("xxxxxxxx" may be different on different hosts)<br>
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
(**Notice:** don't miss the comma before "bigrats")
* Reopen Firefox, in _about:preferences_ Applications, it should look like this:
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-debian-firefox.png)
* Now you can use it as if you were using the Windows version!
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-debian-buster.png)