# Transition plan

* no virtual, just `libressl` USE flag (does _not_ substitute `ssl` USE flag)
* sequential bumping in unstable arch, just do it (for non-trivial ebuilds or even eclasses, create a bug report and make it block the [LibreSSL tracker bug](https://bugs.gentoo.org/show_bug.cgi?id=561854))
* use [this repository](https://github.com/gentoo/libressl) for testing your ebuilds, because `dev-libs/libressl` in here does not block `dev-libs/openssl` (which is a dummy ebuild)
* when you have bumped an ebuild, remove it from the [list below](https://github.com/gentoo/libressl/wiki/Transition-plan#packages-not-converted-yet)
* if a package does not build with libressl, look in [OpenBSD ports](http://cvsweb.openbsd.org/cgi-bin/cvsweb/ports/), [FreeBSD ports](https://github.com/freebsd/freebsd-ports), [FreeBSD LibreSSL/Ports](https://wiki.freebsd.org/LibreSSL/Ports) and friends for patches and/or create a gentoo bug
* you cannot migrate ebuilds that depend on `dev-libs/openssl:0.9.8`!
* don't make `libressl` USE flag collide with `openssl` USE flag. user should be able to set `USE="openssl libressl"`

## Fixing unstable arch ebuilds

e.g. if you had
```sh
IUSE="ssl"

RDEPEND="
    ssl? ( dev-libs/openssl:0 )
"
```
you will want to change it to
```sh
IUSE="libressl ssl"

RDEPEND="
	ssl? (
		!libressl? ( dev-libs/openssl:0 )
		libressl? ( dev-libs/libressl )
	)
"
```

## Eclasses not converted yet
```
apache-2.eclass          (bug 562324)
bitcoincore.eclass
ssl-cert.eclass
```

## Packages which need to be forked

For these packages, the maintainers have denied ebuild patches, so they will need to be forked, as in `${CATEGORY}/${PN}-libressl` and possibly creating virtuals.

```
dev-db/mysql
dev-db/mariadb
```

## Packages not converted yet
The trailing number represents the packages reverse dependencies and gives a rough priority overview.

```
app-accessibility/edbrowse		0
app-admin/apache-tools			3       (bug 562324)
app-admin/clustershell			0
app-admin/conserver				0
app-admin/lastpass-cli			0
app-admin/monit					0
app-admin/radmind				0
app-admin/tripwire				1
app-arch/dump					4
app-arch/xar					0
app-backup/bacula				0
app-backup/bareos				0
app-backup/boxbackup			0
app-backup/burp					0
app-backup/dar					1
app-backup/rear					0
app-backup/tarsnap				0
app-benchmarks/httperf			0
app-benchmarks/siege			0
app-benchmarks/wrk				0
app-crypt/af_alg				0
app-crypt/cardpeek				0
app-crypt/chntpw				0
app-crypt/crackpkcs12			0
app-crypt/easy-rsa				0
app-crypt/efitools				0
app-crypt/gnupg-pkcs11-scd		0
app-crypt/heimdal				5       (bug 562374)
app-crypt/johntheripper			2
app-crypt/keynote				0
app-crypt/openssl-tpm-engine	0
app-crypt/ophcrack				0
app-crypt/osslsigncode			0
app-crypt/pesign				0
app-crypt/pkcs11-dump			0
app-crypt/qca-ossl				2
app-crypt/sbsigntool			1
app-crypt/sign					0
app-crypt/simple-tpm-pk11		0
app-crypt/tc-play				0
app-crypt/tinyca				0
app-crypt/tpm-emulator			0
app-crypt/tpm-tools				2
app-crypt/xca					0
app-emulation/crossover-bin		0
app-emulation/ganeti			3
app-emulation/open-vm-tools		0
app-emulation/spice				2
app-emulation/vmware-player		1
app-emulation/vmware-view-open-client 0
app-emulation/vmware-vix		0
app-emulation/vmware-workstation 1
app-forensics/afflib			2
app-forensics/libewf			3
app-i18n/mozc					0
app-i18n/uim					3
app-misc/carbon-c-relay			0
app-misc/pwsafe					0
app-misc/tkpasman				0
app-mobilephone/kannel			1
app-mobilephone/kannel-sqlbox	0
app-office/grisbi				0
app-office/libreoffice			10      (bug 562336)
app-office/odeskteam			0
app-office/QtBitcoinTrader		0
app-pda/libimobiledevice		7
app-portage/conf-update			0
app-portage/deltup				1
app-shells/rrs					0
app-text/htmldoc				4
app-text/podofo					4
dev-ada/polyorb					0
dev-cpp/asio					5
dev-cpp/commoncpp2				3
dev-cpp/rudiments				0
dev-db/drizzle					2
dev-db/libzdb					1
dev-db/mysql-connector-c++		2
dev-db/pgpool2					0
dev-db/psqlodbc					0
dev-db/sqlcipher				2
dev-java/tomcat-native			0
dev-lang/parrot					2
dev-lang/rubinius				1
dev-lang/ruby					663    (bug 562286)
dev-lang/swi-prolog				3
dev-libs/ace					2
dev-libs/Ice					1      (bug 562122)
dev-libs/libmowgli				5
dev-libs/libp11					2
dev-libs/libsecp256k1			3
dev-libs/libxr					0
dev-libs/mongo-c-driver			2
dev-libs/mongo-cxx-driver		0
dev-libs/opencryptoki			2
dev-libs/opensc					1
dev-libs/skyutils				1
dev-libs/tntnet					1
dev-libs/ucommon				2
dev-libs/xmlsec					2
dev-libs/xml-security-c			1
dev-libs/yaz					3
dev-lua/luacrypto				1
dev-lua/luarocks				0
dev-lua/luasec					1
dev-lua/luvit					0
dev-ml/ocaml-ssl				4
dev-python/pypy					1
dev-python/pypy3				1
dev-python/pypy-bin				1
dev-qt/qtcore					1080    (bug 562048)
dev-qt/qtnetwork				95      (bug 562050)
dev-ruby/eventmachine			4
dev-ruby/ruby-ldap				2
dev-scheme/bigloo				2
dev-tcltk/tls					4
dev-util/android-tools			0
dev-util/bunny					0
dev-util/csup					0
dev-util/radare2				0
dev-util/skipfish				0
dev-vcs/fossil					1
games-action/swordandsworcery	0
games-mud/circlemud				0
games-mud/crystal				0
games-mud/tf					0
games-puzzle/meandmyshadow		0
gnome-extra/libgda				4
gnustep-base/gnustep-base		2
gnustep-libs/pantomime			1
kde-apps/kopete					5
kde-base/kdelibs				539
mail-client/alpine				2
mail-client/balsa				0
mail-client/cone				0
mail-client/mail-notification	0
mail-client/nail				1
mail-client/sylpheed			1
mail-filter/gld					0
mail-filter/imapfilter			0
mail-filter/libdkim				0
mail-filter/opendkim			1
mail-filter/opensmtpd-extras	0
mail-filter/policyd				0
mail-filter/popfile				0
mail-filter/sid-milter			0
mail-filter/spamdyke			0
mail-mta/msmtp					1
mail-mta/netqmail				4
mail-mta/opensmtpd				2
mail-mta/qmail-ldap				5
mail-mta/ssmtp					1
media-libs/openimageio			2
media-plugins/vdr-vdrmanager	0
media-sound/amarok				2
media-sound/cmusfm				0
media-sound/karlyriceditor		0
media-sound/murmur				0
media-sound/spotify				0
media-sound/xmms2				4
media-tv/mythtv					2
media-tv/tvheadend				0
media-video/aacskeys			0
media-video/gpac				4
media-video/libav				45      (bug 562256)
media-video/rtmpdump			10
net-analyzer/amap				0
net-analyzer/dsniff				0
net-analyzer/echoping			1
net-analyzer/ettercap			0
net-analyzer/ffp				0
net-analyzer/flow-tools			2
net-analyzer/httping			0
net-analyzer/hydra				0
net-analyzer/icinga2			2
net-analyzer/ike-scan			0
net-analyzer/monitoring-plugins	4
net-analyzer/nagircbot			0
net-analyzer/ncrack				0
net-analyzer/nessus-client		0
net-analyzer/nessus-libraries	4
net-analyzer/nessus-plugins		1
net-analyzer/nikto				0
net-analyzer/nrpe				1
net-analyzer/ntop				0
net-analyzer/pchar				0
net-analyzer/postal				0
net-analyzer/ssldump			0
net-analyzer/sslscan			0
net-analyzer/sslsniff			0
net-analyzer/tcpflow			1
net-analyzer/thc-ipv6			0
net-dialup/accel-ppp			0
net-dialup/freeradius			1
net-dns/dnssec-root				2
net-dns/dnssec-validator		3
net-dns/knot					0
net-dns/mydns					0
net-dns/namecoind				0
net-dns/namecoin-qt				0
net-dns/nsd						0
net-dns/unbound					5
net-firewall/fwbuilder			0
net-firewall/ipsec-tools		0
net-fs/cvmfs					0
net-fs/netatalk					0
net-ftp/frox					0
net-ftp/ftp						1
net-ftp/gftp					0
net-ftp/gproftpd				0
net-ftp/lftp					0
net-ftp/netkit-ftpd				0
net-ftp/proftpd					1
net-ftp/pure-ftpd				0
net-ftp/tlswrap					0
net-ftp/vsftpd					1
net-ftp/yafc					0
net-im/ayttm					0
net-im/bitlbee					1
net-im/centerim					0
net-im/climm					0
net-im/ejabberd					1
net-im/ekg2						0
net-im/jabberd2					1
net-im/licq						0
net-im/prosody					0
net-im/vacuum					0
net-irc/atheme-services			0
net-irc/bip						0
net-irc/bnc						0
net-irc/charybdis				0
net-irc/eggdrop					0
net-irc/epic4					0
net-irc/epic5					0
net-irc/iip						0
net-irc/inspircd				0
net-irc/iroffer-dinoex			0
net-irc/irssi					2
net-irc/kvirc					0
net-irc/ngircd					0
net-irc/ninja					0
net-irc/psybnc					0
net-irc/ptlink-ircd				0
net-irc/scrollz					0
net-irc/shadowircd				0
net-irc/ultimate				0
net-irc/unrealircd				0
net-irc/xaric					0
net-libs/c-client				3
net-libs/libbt					0
net-libs/libetpan				3
net-libs/libeXosip				1
net-libs/libgadu				5
net-libs/libircclient			4
net-libs/liboauth				4
net-libs/libopkele				1
net-libs/libsrtp				5
net-libs/libtorrent				1
net-libs/libyahoo2				1
net-libs/libzrtpcpp				2
net-libs/netembryo				0
net-libs/ortp					5
net-libs/osptoolkit				1
net-libs/rb_libtorrent			6
net-libs/serf					2
net-libs/sofia-sip				3
net-libs/wvstreams				1
net-libs/xrootd					1
net-mail/asmail					0
net-mail/bincimap				0
net-mail/courier-imap			1
net-mail/cyrus-imap-admin		0
net-mail/cyrus-imapd			0
net-mail/dbmail					0
net-mail/fdm					0
net-mail/fetchmail				0
net-mail/gnubiff				0
net-mail/isync					0
net-mail/mpop					0
net-mail/peephole				1
net-mail/perdition				0
net-mail/qpopper				0
net-mail/tpop3d					0
net-mail/up-imapproxy			0
net-mail/uw-imap				1
net-mail/uw-mailutils			1
net-misc/aria2					2
net-misc/badvpn					0
net-misc/cfengine				0
net-misc/elliptics				0
net-misc/elliptics-eblob		1
net-misc/gogoc					0
net-misc/guacamole-server		1
net-misc/icecast				1
net-misc/ipv6calc				0
net-misc/italc					0
net-misc/kumofs					0
net-misc/lcr					0
net-misc/mdidentd				0
net-misc/megatools				0
net-misc/mico					0
net-misc/mulk					0
net-misc/ntp					4
net-misc/omniORB				0
net-misc/openntpd				2
net-misc/openvpn				3
net-misc/openvswitch			2
net-misc/pavuk					0
net-misc/pen					0
net-misc/rdesktop				4
net-misc/ser					0
net-misc/socat					5
net-misc/spice-gtk				4
net-misc/spiped					0
net-misc/sslwrap				0
net-misc/sstp-client			1
net-misc/ssvnc					0
net-misc/stargazer				0
net-misc/stone					0
net-misc/strongswan				0
net-misc/stunnel				3
net-misc/stuntman				0
net-misc/suite3270				0
net-misc/tinc					0
net-misc/tlsdate				0
net-misc/tn5250					0
net-misc/uftp					0
net-misc/vde					2
net-misc/vmpsd					0
net-misc/vpnc					3
net-misc/vtun					0
net-misc/x11rdp					1
net-misc/xrdp					0
net-nds/389-ds-base				1
net-nds/adtool					0
net-nds/ldapvi					0
net-news/snownews				0
net-nntp/inn					0
net-nntp/nzbget					0
net-nntp/slrn					1
net-nntp/suck					0
net-p2p/bitcoin-cli				0
net-p2p/btpd					0
net-p2p/createtorrent			0
net-p2p/ctorrent				1
net-p2p/datacoin-hp				0
net-p2p/dclib					1
net-p2p/dogecoin-qt				0
net-p2p/eiskaltdcpp				0
net-p2p/hx						0
net-p2p/linuxdcpp				0
net-p2p/mktorrent				0
net-p2p/ppcoind					0
net-p2p/ppcoin-qt				0
net-p2p/primecoind				0
net-p2p/primecoin-qt			0
net-p2p/retroshare				0
net-p2p/transmission			0
net-p2p/tribler					0
net-p2p/wire					0
net-print/gtklp					0
net-print/hplip					0
net-print/lprng					2
net-proxy/haproxy				1
net-proxy/ratproxy				0
net-proxy/ufdbguard				0
net-voip/gnugk					0
net-voip/homer					0
net-voip/linphone				0
net-voip/telepathy-gabble		1
net-voip/telepathy-salut		1
net-voip/yate					1
net-wireless/aircrack-ng		0
net-wireless/airpwn				0
net-wireless/cpyrit-cuda		1
net-wireless/cpyrit-opencl		1
net-wireless/crda				2
net-wireless/hostapd			0
net-wireless/pyrit				2
net-wireless/wepattack			0
net-wireless/wepdecrypt			0
net-wireless/wpa_supplicant		4
sci-electronics/eagle			0
sci-mathematics/rstudio			0
sci-misc/boinc					0
sci-physics/root				6
sys-apps/ipmitool				0
sys-apps/ipmiutil				0
sys-apps/nca					0
sys-apps/pacman					0
sys-apps/qingy					1
sys-apps/ucspi-ssl				2
sys-auth/munge					2
sys-auth/nss_ldap				0
sys-auth/otpcalc				0
sys-auth/pam_mount				0
sys-auth/pam_mysql				0
sys-auth/pam_p11				0
sys-auth/pam_pkcs11				0
sys-auth/pam_ssh_agent_auth		0
sys-block/iscsitarget			0
sys-block/mbuffer				0
sys-block/partimage				0
sys-boot/vboot-utils			0
sys-cluster/galera				2
sys-cluster/keepalived			0
sys-cluster/pacemaker-gui		0
sys-cluster/slurm				2
sys-freebsd/freebsd-lib			21
sys-freebsd/freebsd-pam-modules	1
sys-freebsd/freebsd-rescue		0
sys-freebsd/freebsd-sbin		3
sys-freebsd/freebsd-ubin		14
sys-freebsd/freebsd-usbin		4
sys-fs/diskdev_cmds				1
sys-fs/dmg2img					0
sys-fs/ecryptfs-utils			0
sys-fs/encfs					2
sys-fs/lessfs					0
sys-fs/s3backer					0
sys-fs/s3fs						0
sys-libs/gwenhywfar				4
sys-libs/openipmi				4
sys-power/nut					1
www-apache/mod_ldap_userdir		0
www-apache/mod_log_sql			0
www-apache/mod_qos				0
www-apps/cgit					0
www-client/dillo				1
www-client/elinks				5
www-client/httrack				0
www-client/jd					0
www-client/links				5
www-client/lynx					27
www-client/phantomjs			2
www-client/qupzilla				0
www-client/w3m					5
www-client/w3mmee				1
www-misc/htdig					1
www-misc/litmus					0
www-misc/zoneminder				0
www-plugins/gnash				0
www-servers/apache				107     (bug 562324)
www-servers/bozohttpd			3
www-servers/cherokee			3
www-servers/gatling				0
www-servers/pound				0
www-servers/pshs				0
www-servers/uwsgi				1
www-servers/webfs				1
x11-base/xorg-server			356     (bug 561906)
x11-misc/growl-for-linux		0
x11-misc/macopix				0
x11-misc/qterm					0
x11-misc/synergy				1
x11-misc/virtualgl				1
x11-plugins/pidgin-sipe			1
x11-plugins/wmium				0
```