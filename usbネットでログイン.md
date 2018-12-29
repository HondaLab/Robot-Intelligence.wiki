EV3とDebianPCをUSBケーブルでつなぐと、ネットワークとして利用できる。
```
dmesg
```
を実行すると、
```
[31550.509342] cdc_ether 1-3.3:1.0 enp0s20f0u3u3: renamed from usb0
```
の様な表示がある。
この場合、EV3につないだUSBはenp0s20f0u3u3として認識されている。

EV3の液晶ディスプレイを覗くと、上部にIPアドレスが10.42.0.3などと表示されているはずです。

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
