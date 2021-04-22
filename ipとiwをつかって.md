ipとiwコマンドをつかってネットワークの設定をする．

```
#!/usr/bin/sh
intf=wlan0
addr=172.16.7.113/255.255.255.0
route=172.16.7.54
dns=157.19.221.51

pkill wpa_supplicant
sleep 1
wpa_supplicant -B -i $intf -c /opt/wpa_rock7.conf
sleep 1
ip addr add $addr dev $intf
sleep 1
ip route add default via $route dev $intf
sleep 1
echo "nameserver $dns" > /etc/resolv.conf
sleep 1
```