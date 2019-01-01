EV3 は，意外と上手に日本語を喋ります．
```
#!/usr/bin/python3
# 2018 12/31 Yasushi Honda
# happy_new_year_1a.py
# -----------------------------------------
import ev3dev.ev3 as ev3

sp = ev3.Sound()
sp.speak('A Happy New Year 2019').wait()
sp.speak('Akee Ma. shetee. Omeedee Toh. Gozai Masu').wait()
sp.speak('Kyunen chyuu wa. taiiheen. oseewani nari mashita').wait()
sp.speak('Kotoshi Mo. Yoroshiku. Oneegai. Itashi Masu').wait()
```
[[python ev3dev]]にもどる