## LEGO EV3をpython-ev3devで動かす

LEGO EV3用のDebian は ev3devである。
ev3devには python-ev3devというパッケージが含まれており、それを使うと、
モーターやセンサーを簡単に利用できる。

[[http://yakushi.shinshu-u.ac.jp/robotics/?EV3]]

モーターはLargeMotorというクラスのインスタンスとしてつくり、
run_foreverなどのメソッドで回す。
speed_spという引数が degree/sec を指定する。
-1000 < speed_sp < +1000 が限界のようだ。

run_foreverメソッドではうまく回転速度を指定できないので、自分でMotorクラスを定義した。
LargerMotorクラスを継承した。
0.01秒スリープして、リセットすると、希望の回転速度になる。

また、回転強度 val を -100 < val < +100 
で指定するようにした。
