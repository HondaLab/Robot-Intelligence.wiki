## EV3本体をつかった設定
Wireless and Networks 内のWi-FiをPower Onにし，ESSIDとPASSWDを入力する．
All Netowk Connections でIPアドレスなどを手動で設定すると，外部からログインできる．

## USBでログインしてwpa_supplicant
USBネットワークでログインしている場合は，コマンドを実行するか，スクリプトを作成することで，wifiを有効にすることができる．

confファイルを作成する．
```
cd /etc/wpa_supplicant
wpa_passphrase ESSID KEY >> wpa_supplicant.conf
```