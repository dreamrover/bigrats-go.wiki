[English Wiki](https://github.com/dreamrover/bigrats-go/wiki)<br>
## 1. 安装指南
### 1.1 Debian: <br>
[在Debian上安装硕鼠下载器](https://github.com/dreamrover/bigrats-go/wiki/%E5%9C%A8Debian%E4%B8%8A%E5%AE%89%E8%A3%85%E7%A1%95%E9%BC%A0%E4%B8%8B%E8%BD%BD%E5%99%A8)
### 1.2 Ubuntu: <br>
[在Ubuntu上安装硕鼠下载器](https://github.com/dreamrover/bigrats-go/wiki/%E5%9C%A8Ubuntu%E4%B8%8A%E5%AE%89%E8%A3%85%E7%A1%95%E9%BC%A0%E4%B8%8B%E8%BD%BD%E5%99%A8)
### 1.3 RHEL/CentOS: <br>
暂不支持<br>
<br>
## 2. 从源码编译
### 1.1 Debian/Ubuntu: <br>
[在Debian和Ubuntu上从源码编译硕鼠下载器](https://github.com/dreamrover/bigrats-go/wiki/%E5%9C%A8Debian%E5%92%8CUbuntu%E4%B8%8A%E4%BB%8E%E6%BA%90%E7%A0%81%E7%BC%96%E8%AF%91%E7%A1%95%E9%BC%A0%E4%B8%8B%E8%BD%BD%E5%99%A8)<br>
### 1.2 RHEL/CentOS: <br>
尚无法成功编译qtdrv.ui库：<br>
`qmake "CONFIG+=release"`<br>
`Project ERROR: Unknown module(s) in QT: uitools`<br>