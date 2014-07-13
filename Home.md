# LibreSSL compatibility

* app-arch/libarchive - seems to work
* net-misc/wget - [with patch](https://github.com/gentoo/libressl/blob/master/net-misc/wget/files/wget-1.14-libressl.patch)
* net-misc/openssh - [with patch](https://github.com/gentoo/libressl/blob/master/net-misc/openssh/files/openssh-arc4random.diff)
* git - seems to work
* python - [fails to build](https://gist.github.com/hasufell/2c6f66ed0bb4c4f55b14)