もっとも簡単にロボットのハード部分を構築する方法の一つは，
[LEGO Mindstorm EV3](https://ja.wikipedia.org/wiki/Lego_Mindstorms_EV3) を利用することです．
DebianベースのOSと，入出力を制御できる[Pythonライブラリ](Pythonプログラムでロボットをうごかす)もそろっています．

EV3のCPUはラズパイなどと比べても，それほど高性能ではないので，あまりリアルタイムな処理はできませんが，
ロボット知能のプログラミングを練習するには十分です．

* [[ev3devをインストール]]
* [[usbネットでログイン]]
* [[wifi設定]]
* [[Pythonプログラムでロボットをうごかす]]
* [ベースモデル組み立て説明](https://le-www-live-s.legocdn.com/sc/media/lessons/mindstorms-ev3/building-instructions/ev3-rem-driving-base-79bebfc16bd491186ea9c9069842155e.pdf)
* [Bulding-tutorial](http://robotsquare.com/category/tutorials/ev3-building-tutorials/) by Laurens Valk 

このwiki内の説明では，EV3ロボットに接続するPCの方もDebianを使うことを前提とします．
しかし，PCの側のOSがDebianである必要は必ずしもなく，EV3にログイン(ssh)できれば，WindowsやMacでも同様のことは可能です．
またJupyter NOtebookというPython開発環境はブラウザ上で動作しますので，PC側のOSを選びません．