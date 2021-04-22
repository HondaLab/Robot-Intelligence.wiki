Python-ev3dev で NXT SoundSensorを使うときには，下記コードのように用いなければ動作しない．

```
import ev3dev.ev3 as ev3
import time

p = ev3.LegoPort(ev3.INPUT_1)
p.set_device = 'lego-nxt-sound'
time.sleep(1)
ss = ev3.SoundSensor(ev3.INPUT_1)

print(ss.value())
```
つまり，set_deviceでセンサータイプを教えてあげないといけないらしい．
他のセンサーはset_sensorしなくても使えるので，バグらしい．

もちろん，INPUT_1の部分は音センサーをつないだインターフェイスに応じて書き換えてほしい．

公式マニュアルには，すべてのEX3, NXTのセンサーが利用可能とあるが，
どうやらバグなのか？
下記のような普通の使い方ではエラーとなる．

```
ss=ev3.SoundSensor('in1')
print(ss.value())
```

[[python ev3devでロボットをうごかす]]にもどる