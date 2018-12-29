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