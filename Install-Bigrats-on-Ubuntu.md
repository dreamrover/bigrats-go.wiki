(The procedures bellow have been tested on Ubuntu 18.04/19.04)<br>
## 1. Install runtime environment for bigrats-go
### 1.1 Install Qt5 runtime<br>
* sudo apt-get install libqt5printsupport5 libqt5widget5<br>
### 1.2 Install [avidemux](http://fixounet.free.fr/avidemux/) for merging video segments<br>
* sudo add-apt-repository ppa:ubuntuhandbook1/avidemux<br>
* sudo apt-get update<br>
* sudo apt-get install avidemux2.7-plugins-common avidemux2.7-plugins-cli avidemux2.7-cli<br>
(you can also install avidemux2.7-qt5 to merge video segments manually)<br>

## 2. Install bigrats-go binaries<br>
download bigrats-go binaries(x86_64 only) from [releases](https://github.com/dreamrover/bigrats-go/releases), extract to /opt, and:<br>
### 2.1 Install qtdrv.ui library<br>
* cd /opt<br>
* sudo cp -d lib/* /usr/lib<br>
### 2.2 Add execute permission<br>
* cd /opt/bigrats-go<br>
* chmod +x bigrats<br>

## 3. Configure Firefox<br>
### 3.1 Install flvcd-helper extension for Firefox<br>
install the extension from [https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper](https://addons.mozilla.org/zh-CN/firefox/addon/flvcd-helper)<br>
### 3.2 Set bigrats-go as the default program in content type<br>
* close Firefox, edit ~/.mozilla/firefox/xxxxxxxx.default/handlers.json, and add bigrats into it:<br>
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
(**notice:** don't miss the comma before "bigrats")<br>
* reopen Firefox, in _about:preferences_ Applications, it should look like this:<br>
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-ubuntu-firefox.png)<br>
* Now you can use it as if you were using the Windows version!<br>
![](https://github.com/dreamrover/screenshots/blob/master/bigrats-ubuntu-19.04.png)