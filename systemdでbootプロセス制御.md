Debian stretch以降は起動プロセスをsystemdで扱うようになりました．
設定は /etc/systemd/system, /lib/systemd/systemの中のserviceファイルに書かれています．

## サービスリストを得る
```
# systemctl list-units --type=service
```

## wpa_supplicant.serviceを止めてみる
```
sudo systemctl stop wpa_supplicant.service
sudo systemctl mask wpa_supplicant.service
```
２行目のmaskオプションを実行すると，以降の起動で自動実行されなくなる．
