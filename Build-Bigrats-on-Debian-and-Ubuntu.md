* [**中文版**](https://github.com/dreamrover/bigrats-go/wiki/%E5%9C%A8Debian%E5%92%8CUbuntu%E4%B8%8A%E4%BB%8E%E6%BA%90%E7%A0%81%E7%BC%96%E8%AF%91%E7%A1%95%E9%BC%A0%E4%B8%8B%E8%BD%BD%E5%99%A8)<br>

(The procedures bellow have been tested on Debian stretch/buster and Ubuntu 18.04/19.04)<br>
## 1. Install and configure Golang<br>
### 1.1 Install Golang and Git<br>
* sudo apt-get install git<br>
* sudo apt-get install golang<br>
**or**<br>
download Golang binary release form [golang.org](https://golang.org) and install<br>
### 1.2 Configure $GOPATH and $CGO_ENABLED<br>
* mkdir ~/go<br>
**add following lines into ~/.bashrc:**<br>
`export GOPATH=${HOME}/go`<br>
`export CGO_ENABLED=1`<br>
* source ~/.bashrc
### 1.3 Download bigrats-go source code<br>
* go get github.com/visualfc/goqt<br>
* go get golang.org/x/text<br>
**if you can't bypass the GFW to access [golang.org](https://golang.org), you can follow the steps below instead:**<br>
_go get github.com/golang/text<br>_
_mkdir -p $GOPATH/src/golang.org/x<br>_
_ln -s $GOPATH/src/github.com/golang/text $GOPATH/src/golang.org/x/text<br>_
* go get github.com/dreamrover/bigrats-go<br>

## 2. Build qtdrv.ui library<br>
### 2.1 Install Qt5 and tool chain<br>
* sudo apt-get install qttools5-dev qt5-default make gcc g++<br>
###  2.2 Build and install libqtdrv.ui.so<br>
* cd $GOPATH/src/github.com/visualfc/goqt/qtdrv<br>
* qmake "CONFIG+=release"<br>
* make<br>
* sudo make install<br>

## 3. Build bigrats-go<br>
* cd $GOPATH/src/github.com/dreamrover/bigrats-go<br>
* go build<br>