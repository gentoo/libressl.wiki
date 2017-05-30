# LibreSSL compatibility

Some of these may be outdated. Please fix it if you find incorrect information.

* app-admin/apache-tools-2.2.27 - seems to work
* app-admin/syslog-ng-3.4.7 - seems to work
* app-arch/libarchive-3.1.2-r1 - seems to work
* app-arch/unshield-0.6_p20120308 - seems to work
* app-crypt/mit-krb5-1.11.4 - [fails to build](https://gist.github.com/hasufell/98f17e202cb835a898bd)
* app-crypt/qca-ossl-2.0.0_beta3-r2 - [with patch](https://github.com/gentoo/libressl/blob/master/app-crypt/qca-ossl/files/qca-ossl-2.0.0_beta3-libressl.patch)
* app-emulation/virtualbox-4.3.12 - seems to work
* app-forensics/afflib-3.7.4 - [fails to build](https://gist.github.com/hasufell/7ccce0de54ed151f1e65)
* app-office/libreoffice-4.2.5.2 - seems to work
* dev-db/mysql-5.1.70 - seems to work
* dev-db/postgresql-base-9.3.3 - seems to work
* dev-games/libggz-0.0.14.1 - seems to work
* dev-lang/erlang-15.2.3.1 - seems to work
* dev-lang/python-2.7.6:2.7 - [fails to build](https://gist.github.com/hasufell/a0e92c70f8e68365b2f7)
* dev-lang/python-3.2.5-r3:3.2 - [fails to build](https://gist.github.com/hasufell/99f7555fbd40638b4db2)
* dev-lang/python-3.3.5:3.3 - [fails to build](https://gist.github.com/hasufell/2c6f66ed0bb4c4f55b14)
* dev-lang/python-3.4.1 - [fails to build](https://gist.github.com/hasufell/d5cbe77899d2a79f9cd6)
* dev-lang/ruby-1.9.3_p484 - [fails to build](https://gist.github.com/hasufell/b1c6a3554150dcb1f287)
* dev-lang/ruby-2.0.0_p353:2.0 - [fails to build](https://gist.github.com/hasufell/8d3b49fe1e87d043fc3e)
* dev-libs/libevent-2.0.21 - seems to work
* dev-libs/libgit2-0.20.0-r1 - seems to work
* dev-libs/poco-1.4.6_p1 - seems to work
* dev-libs/poco-1.7.6[apache] - [fails to build](https://gist.github.com/591d737a8d8bf3e4fe11be8eaf67a150)
* dev-lua/luvit-9999 - seems to work
* dev-perl/Net-SSLeay-1.650 - seems to work
* dev-python/pyopenssl-0.13.1 - seems to work, [compiler warnings](https://gist.github.com/hasufell/3301d5e70cd82dd7ad3c)
* dev-python/pypy3-5.7.1-r2 - [fails to build], upstream will not work on a fix, [see](https://bugs.gentoo.org/show_bug.cgi?id=619648)
* dev-qt/qtcore-4.8.5-r1 - seems to work
* dev-vcs/git-2.0.0-r1 - seems to work
* games-puzzle/meandmyshadow-0.4 - seems to work
* gnome-base/gnome-vfs-2.24.4-r1 - seems to work
* mail-filter/imapfilter-2.5.6 - seems to work
* mail-mta/ssmtp-2.64-r2 - seems to work
* mail-mta/exim-4.83_rc3 - seems to work
* media-libs/openimageio-1.3.5 - seems to work
* media-libs/opusfile-0.4 - seems to work
* media-sound/mumble-1.2.6 - seems to work
* media-sound/umurmur-0.2.14 - seems to work
* net-analyzer/nmap-6.25 - seems to work
* net-analyzer/tcpdump-4.5.1-r1 - seems to work
* net-analyzer/tcpflow-1.4.4_p2 - seems to work
* net-dns/bind-tools-9.9.4 - seems to work
* net-im/jabberd2-2.3.2 - seems to work
* net-irc/hexchat-9999 - seems to work
* net-libs/gloox-1.0.9 - [fails to build](https://gist.github.com/hasufell/c34a55cc87b353c290fb), [ticket](http://bugs.camaya.net/ticket/?id=245)
* net-libs/libssh-0.6.4 - seems to work
* net-libs/libssh2-1.4.3 - seems to work
* net-libs/libvncserver-0.9.9-r1 - seems to work
* net-libs/neon-0.30.0 - seems to work
* net-libs/serf-1.3.4 - seems to work
* net-misc/iputils-20121221 - seems to work
* net-misc/openconnect-5.99-r1 - seems to work
* net-misc/openssh-6.6.1_p1 - [with patch](https://github.com/gentoo/libressl/blob/master/net-misc/openssh/files/openssh-arc4random.diff)
* net-misc/openvpn-2.3.4-r1 - seems to work
* net-misc/tor-0.2.5.5_alpha - [fails to build] (https://gist.github.com/hasufell/efe7695ebde15bf060fe)
* net-misc/wget-1.14 - [with patch](https://github.com/gentoo/libressl/blob/master/net-misc/wget/files/wget-1.14-libressl.patch)
* net-nds/openldap-2.4.35-r1 - seems to work
* net-p2p/bitcoin-qt - seems to work, but is dangerous (LibreSSL has not been audited for consensus compatibility)
* net-p2p/bitcoind - seems to work, but is dangerous (LibreSSL has not been audited for consensus compatibility)
* net-p2p/retroshare-0.5.5c - seems to work
* net-p2p/transmission-2.82-r3 - seems to work
* sci-mathematics/rstudio-0.98.490 - seems to work
* sys-lib/uclibc - Works with latest git/HEAD but not 0.9.33.2
* sys-lib/musl - Works with release >=musl-1.1.4.
* www-client/dillo-3.0.4 - seems to work
* www-client/elinks-0.12_pre6 - [fails to build](https://gist.github.com/hasufell/3294808e2692091c3b2a)
* www-client/httrack-3.48.13 - [fails to build](https://gist.github.com/hasufell/6460e61fdb6519b5c6df)
* www-client/jd-2.8.5_p120826 - seems to work
* www-client/links-2.8-r1 - [fails to build](https://gist.github.com/hasufell/2bbcb9705104c35e1149)
* www-client/lynx-2.8.8_p2 - seems to work
* www-client/qupzilla-1.6.6 - seems to work
* www-client/w3m-0.5.3-r5 - [fails to build](https://gist.github.com/hasufell/79d7b46da5b247be7a1f)
* www-client/w3mmee-0.3.2_p24-r7 - [fails to build](https://gist.github.com/hasufell/c41ec8ab63965f295c25)
* www-servers/apache-2.2.27 - [fails to build](https://gist.github.com/hasufell/f89d511e6ea6e8971940)
* www-servers/lighttpd-1.4.35 - works (tested using SSL/TLS)
* x11-base/xorg-server-1.15.0 - seems to work
* x11-misc/x11vnc-0.9.13-r1 - seems to work