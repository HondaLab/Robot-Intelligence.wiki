WPA2方式の無線LANは、wpa_supplicantをつかって設定します。

wpa_supplicantがインストールされていない場合、インストールする。
```
# apt-get install wpasupplicant
```
暗号化されたpassphraseを生成して、ファイルに追加。既存のssid, passphraseがあったら、重複しないように その内容を整理。
```
wpa_passphrase ESSID PASSPHRASE >> wpa_supplicant.conf
```
wpa_supplicant.conf の内容例は下記のような感じ。
```
ctrl_interface=/var/run/wpa_supplicant
ap_scan=1
network={
	ssid=ESSID
 	#psk=PASSPHRASE
	psk=abcdefg12345xxx----------------
}
```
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
 