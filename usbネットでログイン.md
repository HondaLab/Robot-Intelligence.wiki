EV3とDebianPCをUSBケーブルでつなぐと、ネットワークとして利用できる。

DebianPCで
```
dmesg
```
を実行すると、
```
[31550.509342] cdc_ether 1-3.3:1.0 enp0s20f0u3u3: renamed from usb0
```
の様な表示がある。
この場合、EV3につないだUSBはenp0s20f0u3u3として認識されている。

## EV3のWireless and Networks
から  All Network Connections　を選んで，load linux default を選ぶ．

設定が終わりしばらくすると，
EV3の液晶の上部にIPアドレスが10.42.0.3などと表示されます．

そこで、DebianPC側で
```
ifconfig enp0s20f0u3u3 10.42.0.1
```
と、アドレスをそれにあわせることで、通信可能となります。

DebianPCからEV3のrobotというIDでログインします。
```
ssh robot@10.42.0.3
```
初期パスワードは maker になっています。

```
robot@10.42.0.3's password: 
             _____     _
   _____   _|___ /  __| | _____   __
  / _ \ \ / / |_ \ / _` |/ _ \ \ / /
 |  __/\ V / ___) | (_| |  __/\ V /
  \___| \_/ |____/ \__,_|\___| \_/

Debian jessie on LEGO MINDSTORMS EV3!

The programs included with the Debian GNU/Linux system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
permitted by applicable law.
Last login: Wed Jul 25 14:18:44 2018 from 10.42.0.1
```

