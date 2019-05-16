* [**English version**](https://github.com/dreamrover/bigrats-go/wiki/Build-Bigrats-on-Debian-and-Ubuntu)

（以下步骤已在Debian stretch/buster和Ubuntu 18.04/19.04上测试过）
## 1. 安装并配置Golang
### 1.1 安装Git和Golang
* sudo apt-get install git
* sudo apt-get install golang<br>
**或者**<br>
从[Golang官网](https://golang.org)下载二进制包并安装
### 1.2 设置环境变量$GOPATH和$CGO_ENABLED
* mkdir ~/go
**将以下两行添加至 ~/.bashrc文件中：**<br>
`export GOPATH=${HOME}/go`<br>
`export CGO_ENABLED=1`<br>
* source ~/.bashrc
### 1.3 下载bigrats-go及相关源码
* go get github.com/visualfc/goqt
* go get golang.org/x/text
**如果你尚未习得翻墙术，无法访问[golang.org](https://golang.org)，可以采用下述替代方案：**<br>
_go get github.com/golang/text<br>_
_mkdir -p $GOPATH/src/golang.org/x<br>_
_ln -s $GOPATH/src/github.com/golang/text $GOPATH/src/golang.org/x/text<br>_
* go get github.com/dreamrover/bigrats-go

## 2. 编译qtdrv.ui动态链接库
### 2.1 安装Qt5及相关工具链
* sudo apt-get install qttools5-dev qt5-default make gcc g++
###  2.2 编译并安装libqtdrv.ui.so
* cd $GOPATH/src/github.com/visualfc/goqt/qtdrv
* qmake "CONFIG+=release"
* make
* sudo make install

## 3. 编译bigrats-go
* cd $GOPATH/src/github.com/dreamrover/bigrats-go
* go build