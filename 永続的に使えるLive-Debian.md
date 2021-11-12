====== 書き込み可能な Live DebianをUSBメモリにつくる ======

  - Live Debian Nonfree: https://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/11.1.0-live+nonfree/amd64/iso-hybrid/
  - UNetbootin: https://unetbootin.github.io/
  - 設定: https://server-setting.info/debian/deabin-live-usb.html

Live DebianのisoファイルをddでUSBメモリに焼き付けると，boot可能なUSBメモリになる．
しかし，設定を変更したり追加ファイルを作ったりしても記憶してくれない．つまり
再起動するとそれらの変更はきえてしまう．

UNetbootinという書き込みツールをつかって，Live DebianのisoファイルをUSBメモリにかきこむと．
注意点は，FAT32でUSBメモリをフォーマットしておく必要がある．

===== Make Debian persistence =====
live-debian をpersistence（永続性）にするためのメモ
(2021 11/9)

UNetbootinはFAT32のパーティションにlive-debianを書き込もうとする．
UNetbootinを使う前にfdisk, mkfs.vfat, mkfs.ext4 を使って

<code>
/dev/sdx1 : FAT32
/dev/sdx2 : ext4
</code>

というパーティションを準備しておく．

<code>
mkfs.vfat -v -F 32 /dev/sdx1
mkfs.ext4 /dev/sdx2 -L persistence
</code>

/dev/sdx2をマウントしてpersistence.confふぁいるに "/ union"と書き込む．

<code>
mount /dev/sdx2 /mnt 
echo "/ union" > /mnt/persistence.conf 
</code>

grubの時点でeを押して編集モードに入る。
jaの箇所にpersistenceを加える。

grubの編集を起動毎回おこなうのは面倒なので、
/run/live/persistence/sdx1/boot/grub/grub.cfg 
内にある1番上にあるmenuentryで

<code>
linux  /live/vmlinuz-5.10.0-9-amd64 boot=live components locales=ja_JP.UTF-8 quiet persistence splash "${loopback}"
</code>

とする。
persistenceと同時に日本語環境をデフォルトにできる。
