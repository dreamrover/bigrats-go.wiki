### DEBIAN/control:
Package: bigrats-go<br>
Version: 0.2.0<br>
Architecture: amd64<br>
Maintainer: dreamrover<br>
Pre-depends: jq<br>
Depends: libqt5core5a, libqt5gui5, libqt5widgets5, libqt5printsupport5, avidemux2.7-plugins-common, avidemux2.7-plugins-cli, avidemux2.7-cli<br>
Recommends: avidemux2.7-qt5<br>
Installed-Size: 9468<br>
Section: net<br>
Priority: extra<br>
Homepage: https://github.com/dreamrover/bigrats-go<br>
Suggests:<br>
Provides: bigrats-go, libqtdrv.ui.so<br>
Description: Bigrats Webpage Video Downloader for Linux<br>
 The official site of Bigrats is flvcd.com, which only provides Windows version.<br>
 This project is the Linux version of Bigrat written in Golang with GUI by deploying GoQt, and uses avidemux to merge video segments.<br>
### DEBIAN/postinst:
#!/bin/bash<br>
all_handlers=()<br>
for home in `getent passwd | cut -d: -f6`; do<br>
  [ -d $home/.mozilla/firefox ] && all_handlers+=(`find $home/.mozilla/firefox -maxdepth 2 -type f -regextype grep -regex "$home/\.mozilla/firefox/[a-z0-9]\{8\}\.default/handlers.json$"`)<br>
done<br>
if [ ${#all_handlers[*]} -eq 0 ]; then<br>
  echo "handlers.json for firefox not found, you need to configure it manually."<br>
  exit 1<br>
fi<br>
for handlers in ${all_handlers[@]}; do<br>
  content=`jq -c '.schemes .bigrats={action:2,handlers:[{name:"bigrats-go",path:"/usr/bin/bigrats-go"}]}' $handlers`<br>
  echo $content > $handlers<br>
done<br>
### DEBIAN/postrm:
#!/bin/bash<br>
all_handlers=()<br>
for home in `getent passwd | cut -d: -f6`; do<br>
  [ -d $home/.mozilla/firefox ] && all_handlers+=(`find $home/.mozilla/firefox -maxdepth 2 -type f -regextype grep -regex "$home/\.mozilla/firefox/[a-z0-9]\{8\}\.default/handlers.json$"`)<br>
done<br>
if [ ${#all_handlers[*]} -eq 0 ]; then<br>
  exit 0<br>
fi<br>
for handlers in ${all_handlers[@]}; do<br>
  content=`jq -c '.schemes .bigrats={action:2,handlers:[null]}' $handlers`<br>
  echo $content > $handlers<br>
done<br>
