## LEGO EV3をpython-ev3devで動かす

LEGO EV3用のDebian は ev3devである。
ev3devには python-ev3devというパッケージが含まれており、それを使うと、
モーターやセンサーを簡単に利用できる。

 * 公式マニュアル[[https://media.readthedocs.org/pdf/python-ev3dev/latest/python-ev3dev.pdf]]
 * ロボティクス入門ゼミ[[http://yakushi.shinshu-u.ac.jp/robotics/?EV3]]

入力系プログラム例：
 * [[タッチセンサーでループを止める]]
 * [[NXTの音センサーをつかう]]
 * [[超音波センサーで距離を測る]]
 * [[ジャイロセンサーで角度と角速度を測る]]

出力系プログラム例：
 * [[LEDの色と明るさをコントロールする]]
 * [[数秒間モーターを回転]]
 * [[しゃべるEV3]]

ここに挙げた例だけでも，入力系が４種類と，出力系が３種類あります．
単純に組み合わせただけでも，４ｘ３＝１２種類の，入力-->出力の組み合わせが考えられます．
複数入力 --> 複数出力ももちろん可能なので，感覚運動写像の可能性は無限に広がりそうです．

<iframe width="560" height="315" src="https://www.youtube.com/embed/Sowh-eHuF7Y" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

## モーターを回転させるプログラム例
モーターはLargeMotorというクラスのインスタンスとしてつくり、
run_foreverなどのメソッドで回す。
speed_spという引数が degree/sec を指定する。
-1000 < speed_sp < +1000 が限界のようだ。

run_foreverメソッドではうまく回転速度を指定できないので、自分でMotorクラスを定義した。
LargerMotorクラスを継承した。
0.01秒スリープして、リセットすると、希望の回転速度になる。

また、回転強度 val を -100 < val < +100 
で指定するようにした。

```
import ev3dev.ev3 as ev3
import time
import random

class Motor(ev3.LargeMotor):
   #def __init__(self,out):
   #   super().__init__(self,out)

   def run(self,val):
      val=val*10
      self.run_forever(speed_sp=val)
      time.sleep(0.01)
      self.reset()
      #print(val)
      
if __name__ == '__main__':

   ma=Motor('outA')
   ma.reset()
   md=Motor('outD')
   md.reset()
   us=ev3.UltrasonicSensor('in4')

   color=ev3.ColorSensor('in3')

   dist_min=300
   dt=0.01
   t=0.0
   turn=50
   turn_time=0.5
   while(color.value()==0):
      try:
         dist=us.value()
         fwd=int(dist/2550.0*500.0)
         #print(fwd)
         if fwd>100:
           fwd=100 
         if dist<dist_min:
            rand=random.randint(0,100)
            if rand < 50:
               t=0
               while t<turn_time:
                  ma.run(-turn)
                  md.run(turn)
                  t=t+dt
            else:
               t=0
               while t<turn_time:
                  ma.run(turn)
                  md.run(-turn)
                  t=t+dt
         else:
            ma.run(fwd)
            md.run(fwd)
         time.sleep(0.02)
         t=t+dt

      except KeyboardInterrupt:
         ma.stop()
         md.stop()
         ma.reset()
         md.reset()
         break

   ma.reset()
   md.reset()
```

## 参考
[[https://qiita.com/haneuma/items/a301186d832beee639d0]]

[[LEGO robot note]]にもどる