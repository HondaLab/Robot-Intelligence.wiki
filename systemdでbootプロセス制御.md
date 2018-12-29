Debian stretch以降は起動プロセスをsystemdで扱うようになりました．
設定は /etc/systemd/system, /lib/systemd/systemの中のserviceファイルに書かれています．

## サービスリストを得る
```
# systemctl list-units --type=service
```