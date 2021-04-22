LEFTとRIGHTのLEDの色と明るさを別々に指定できます．
```
import ev3dev.ev3 as ev3
leds = ev3.Leds()
leds.set_color(ev3.Leds.LEFT,ev3.Leds.ORANGE,pct=1.0)
```
pctの値は明るさを指定します．

指定できる色の種類は，
```
Leds.RED, Leds.GREEN, Leds.YELLOW, Leds.ORANGE, Leds.AMBER
```
です．

[[python ev3devでロボットをうごかす]]にもどる