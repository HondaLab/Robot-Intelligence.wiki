[マインドストームEV3](https://ja.wikipedia.org/wiki/Lego_Mindstorms_EV3)
はレゴのコンピュータブロックです。
センサーやモーターをつないでロボットをつくれます。

オリジナルなOSがプレインストールされていますが、ev3devを利用すると、より自由にプログラミングできます。


[Download ev3dev](https://www.ev3dev.org/downloads/)

dfコマンドなどででmicroSDのデバイス名を確認します．

あるいは，microSD カードを挿入するときに，tailコマンドで，/var/log/messagesを観察してください．
```
sudo tail -f /var/log/messages
```
下記のような表示が含まれていたら，microSDカードは，/dev/sdbとして認識されています．
```
Jan  7 18:12:07 rock7 kernel: [446972.114686] sd 3:0:0:0: [sdb] 31116288 512-byte logical blocks: (15.9 GB/14.8 GiB)
Jan  7 18:12:07 rock7 kernel: [446972.117997]  sdb: sdb1
```

この場合，
```
dd bs=2M if=ev3dev-stretch-ev3-generic-2018-11-13.img of=/dev/sdb
```
を実行することで，ev3devがmicroSDにインストールされます．
ifに指定してあるimgファイルが，先にダウンロードしたイメージファイルです．
もし異なるファイル名ならば，そちらを指定してください．

bsの値は，書き込みの際のブロックサイズです．
指定しなくてもインストールはできますが，指定することですこし書き込みが速くなります．



参考：
 * [ev3dev home](https://www.ev3dev.org/)
 * [[https://www.ev3dev.org/downloads/]] ev3dev Download
