LEFTとRIGHTのLEDの色と明るさを指定できる．
```
import ev3dev.ev3 as ev3
leds = ev3.Leds()
leds.set_color(ev3.Leds.LEFT,ev3.Leds.ORANGE,pct=1.0)
```
明るさはpctの値で与える．

[[python ev3dev]]にもどる