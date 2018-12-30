[マインドストームEV3](https://ja.wikipedia.org/wiki/Lego_Mindstorms_EV3)
はレゴのコンピュータブロックです。
センサーやモーターをつないでロボットをつくれます。

オリジナルなOSがプレインストールされていますが、ev3devを利用すると、より自由にプログラミングできます。


[Download ev3dev](https://www.ev3dev.org/downloads/)

dmesgでmicroSDのデバイス名を確認する．
```
dmesg
```
あるいは，tailコマンドで，/var/log/messagesを観察する．
```
sudo tail -f /var/log/messages
```


/dev/sdcの場合，
```
dd bs=2M if=ev3dev-stretch-ev3-generic-2018-11-13.img of=/dev/sdc
```



参考：
 * [ev3dev home](https://www.ev3dev.org/)
 * [[https://www.ev3dev.org/downloads/]] ev3dev Download
