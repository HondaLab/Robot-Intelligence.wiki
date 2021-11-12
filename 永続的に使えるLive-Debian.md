# 書き込み可能な Live DebianをUSBメモリにつくる 

Live Debianの[isoファイル](https://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/11.1.0-live+nonfree/amd64/iso-hybrid/)
をddでUSBメモリに焼き付けると，boot可能なUSBメモリがつくれます．
ためしに使ってみたり，同じOS環境をいくつも複製したりするには便利です．

しかし，設定を変更したり追加ファイルを作ったりしても記憶してくれません．
つまり再起動するとそれらの変更は消えてしまいます．
基本的にDebianを含めて，Live Linuxには，このように永続性(persistence)がない
仕様のようです．
CD-RやDVD-Rのような読み取り専用のメディアを使うことを前提にしているので，
永続性のない仕様になっているのかもしれません．

これでは本格的に使おうとしたときに，起動のごとに毎回同じ設定をやり直さなければならない
ので不便です．
新しいファイルを作って保存しても，電源を切ると消えてしまうということです．

UNetbootinという書き込みツールをつかって，UbuntuをUSBメモリにかきこむと，
永続的に使える領域を確保できるとのことで，試してみました．
残念ながらUNetbootinだけでは永続的なLive Linuxは作成に失敗しましたが，様々なOSをネットから
ダウンロードして自動インストールしてくれるので，なかなか便利です．
ローカルにダウンロードしてあるisoファイルからもインストールできます．

persistenceという名前のパーティションをOSを入れるパーティションとは別にUSBメモリの中に
作っておけば，永続的なLive Debianをつくることができたので，その方法を下記に示します．

## FAT32とext4のパーティションをつくる

UNetbootinはFAT32のパーティションにlive-debianを書き込もうとします．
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

## 参考
  - Live Debian Nonfree: https://cdimage.debian.org/cdimage/unofficial/non-free/cd-including-firmware/11.1.0-live+nonfree/amd64/iso-hybrid/
  - UNetbootin: https://unetbootin.github.io/
  - 設定: https://server-setting.info/debian/deabin-live-usb.html
