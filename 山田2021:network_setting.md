# PCを家に持ち帰った際のネットワーク接続手順
zelkovaや黒PC(fm2xx)のPCを持って帰った際の設定手順を記載します．\
zelkovaのOSがDebian 10の場合は外部アンテナをUSBに挿さなければ，無線インターフェースは認識されません．\
Debian 11の場合は内蔵無線LANを認識できます．\
fm系PCは内蔵無線LAN認識されるので問題ありません．\
以下の手順通りに設定すれば，問題なく接続可能だと思います．\
まずは，自宅ネットワークのSSIDとパスワードを確認してください．\

# NetworkManagerを起動する方法
１番簡単にインターネットに接続する方法はNetworkManagerを起動することです．\
WindowsやMACのように，画面端のネットワークアイコンをクリックし，パスワードを入力することで，自動的に接続してくれます．\

```
$systemctl status NetworkManager \
```

これでNetworkManagerの状態を確認しましょう． 

```
$systemctl start NetworkManager 
```

これで起動するはずです．\
もしも起動しないよって方がいれば，以下のコマンドを試してください． 

```
$ sudo /etc/init.d/network-manager start \ 
```

その情報をもとにconfファイルを生成します．\
<code>
$ wpa_passphrase SSID PASSWD > wpa_xxx.conf
</code>
これでSSIDとパスワードがセットのconfファイルが生成されます．\
