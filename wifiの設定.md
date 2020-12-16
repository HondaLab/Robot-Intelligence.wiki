ロボットと基地DebianPCは無線LANでつなぐ必要がある．
無線LANの設定は

  1. WPA2による認証
  2. IPアドレス設定

の２つが必要である．
スマホなどの無線LAN接続ではDHCPによる自動アドレス割当が行われるが，ここでは固定IPをコマンドで行う方法を示す．

インターネットに接続する場合はこの他に

  3. DNSの設定
  4. routeの設定

が必要となる．
ロボットに固定IPアドレスを割り振って直接接続する場合は，3,4の設定は必要ないが，1,2の設定は最低限必要である．

Wi-Fiは[[WPA2 |https://ja.wikipedia.org/wiki/Wi-Fi_Protected_Access]] で認証を行う．

具体的には，wpa_supplicant というコマンドをつかう．
wpa_supplicantがインストールされていない場合は下記の様にインストールする必要がある．
```
# apt-get install wpasupplicant
```
暗号化されたpassphraseを生成して、ファイルに追加。既存のssid, passphraseがあったら、重複しないように その内容を整理。
```
cd /etc/wpa_supplicant
wpa_passphrase ESSID PASSPHRASE >> wpa_supplicant.conf
```
ESSIDとPASSPHRASEは、接続しようとする無線LANに対応したものを用いる。
wpa_supplicant.conf の内容例は下記のような感じになる。
```
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1
network={
	ssid=ESSID
 	#psk=PASSPHRASE
	psk=abcdefg12345xxx----------------
}
```
pskは暗号化されている。
過去に失敗したwpa_supplicantが残っている可能性があるので、killallする。

```
killall wpa_supplicant
```
wpa_supplicantを起動。使うインターフェイス名はwlan0の例。 wpa_passphraseコマンドでつくったwpa_supplicant.confファイルを指定する。
```
/sbin/wpa_supplicant -Dwext -iwlan0 -c/home/xxxx/wpa_supplicant.conf
```
hostapd側でSuccessなどと/var/log/syslogに出たら成功
/etc/network/interfaces 内で
```
auto wlan0
    iface wlan0 inet static
    wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
```
などと、wpa_supplicant.confを指定すれば、再起動してもwpa_supplicantが自動的にAPにアクセスする。


端末からwpa_supplicantを実行する以外に、GUIアプリ、wicdでも接続可能である。
 