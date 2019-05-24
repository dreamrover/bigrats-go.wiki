### DEBIAN/control:
Package: bigrats-go
Version: 0.2.0
Architecture: amd64
Maintainer: dreamrover < aenuyh@gmail.com >
Pre-depends: jq
Depends: libqt5core5a, libqt5gui5, libqt5widgets5, libqt5printsupport5, avidemux2.7-plugins-common, avidemux2.7-plugins-cli, avidemux2.7-cli
Recommends: avidemux2.7-qt5
Installed-Size: 9468
Section: net
Priority: extra
Homepage: https://github.com/dreamrover/bigrats-go
Suggests:
Provides: bigrats-go, libqtdrv.ui.so
Description: Bigrats Webpage Video Downloader for Linux
 The official site of Bigrats is flvcd.com, which only provides Windows version.
 This project is the Linux version of Bigrat written in Golang with GUI by deploying GoQt, and uses avidemux to merge video segments.
### DEBIAN/postinst:
#!/bin/bash

all_handlers=()

for home in `getent passwd | cut -d: -f6`; do
  [ -d $home/.mozilla/firefox ] && all_handlers+=(`find $home/.mozilla/firefox -maxdepth 2 -type f -regextype grep -regex "$home/\.mozilla/firefox/[a-z0-9]\{8\}\.default/handlers.json$"`)
done

#echo ${all_handlers[@]} ${#all_handlers[*]}

if [ ${#all_handlers[*]} -eq 0 ]; then
  echo "handlers.json for firefox not found, you need to configure it manually."
  exit 1
fi

for handlers in ${all_handlers[@]}; do
  #echo $handlers
  content=`jq -c '.schemes .bigrats={action:2,handlers:[{name:"bigrats-go",path:"/usr/bin/bigrats-go"}]}' $handlers`
  echo $content > $handlers
done
### DEBIAN/postrm:
#!/bin/bash

all_handlers=()

for home in `getent passwd | cut -d: -f6`; do
  [ -d $home/.mozilla/firefox ] && all_handlers+=(`find $home/.mozilla/firefox -maxdepth 2 -type f -regextype grep -regex "$home/\.mozilla/firefox/[a-z0-9]\{8\}\.default/handlers.json$"`)
done

if [ ${#all_handlers[*]} -eq 0 ]; then
  exit 0
fi

for handlers in ${all_handlers[@]}; do
  #echo $handlers
  content=`jq -c '.schemes .bigrats={action:2,handlers:[null]}' $handlers`
  #echo $content
  echo $content > $handlers
done
