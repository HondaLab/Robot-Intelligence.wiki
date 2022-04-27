## EV3本体をつかった設定の場合
Wireless and Networks 内のWi-FiをPower Onにし，ESSIDとPASSWDを入力する．
All Netowk Connections でIPアドレスなどを手動で設定すると，外部からログインできる．

[参考](https://afrel.co.jp/archives/16530)

この方法では，EV3のボタンを操作して文字入力をする必要があるので，手間がかかる．

下記のUSBでログインしてから設定ファイルを作成する方法をおすすめする．

## USBでログインしてwpa_supplicant を設定する
[USBネットワーク](usbネットでログイン)でログインしている場合は，コマンドを実行するか，スクリプトを作成することで，wifiを有効にすることができる．

### IPアドレスなど設定する
```
ifconfig インターフェイス名 172.16.xxx.yyy
ifconfig インターフェイス名 netmask 255.255.255.0
```

### confファイルを作成する．
```
cd /opt
wpa_passphrase ESSID KEY >> wpa_supplicant.conf
```

### wpa_supplicantの実行
```
pkill wpa_supplicant
wpa_supplicant -B -iインターフェイス名 -c/opt/wpa_supplicant.conf
```
pkill はすでに実行されているwpa_supplicantがある場合，必要である．

## rc.localで自動的にwifi接続する

## systemdに登録
上記の設定は再起動するたびに必要になる．
スクリプトを作成して，起動時に自動的に実行するためには，stretchの場合，systemdに登録する必要がある．
参考：[[https://qiita.com/tkato/items/6a227e7c2c2bde19521c]]