### 研究テーマ：カメラによる走行ロボットの認識を利用したtofセンサーを用いた距離測定（20211007）

opencvを用いて、色のついたカップを対象物とする


## １１月１１日
たとえば，
 * サーボモーターを動かすプログラム作成
 * tof距離センサーの値を読み込む
 * 距離測定の結果

グラフを貼り付ける
## 11月10日
## 11月9日
* ワクチン摂取
## 11月8日
## 11月7日
## 11月6日
* 2dovrのプログラムでカメラサーボモーターを動かしたかったができなかった。
* 取り敢えず、KeybordRCのssr109a.pyを改良して、tofセンサーで距離測定できるよにしたい。
* 色を追いかけるプログラムではなく、キーボードの入力によってカメラの向きを変え、距離測定できるものを作ってみたい。(明日か明後日に先生と相談する)
## 11月5日
* KeybordRCのssr109a.pyを改良して、色を追いかけてカメラが動くようにしたい。
プログラムを理解しようと見ていたが、今日も何も作ることはできなかった。
## 11月4日
* 2dovr.pyでサーボモーターを動かすプログラムを作成している途中。
* カメラのサーボモーター(27番)のモジュールがどこにあるかわからなかった。
* picam.pyの画像認識を利用する。画像の中心を捉えている場合はモータを動かさない。右に見えている場合はモーターを右へ動かすようにしたい。


### モーションキャプチャでモーターの出力と、軌道を計測した。（20210511）
違うモーターで行っても、結果が同じにならないといけない前提がありこの測定を行った。　モーターの補正を行うため、より正確な移動距離や速度を調べた。

下記の各号車の軌道をグラフにした。

[ssr101](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr101_trace)
　[ssr102](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr102_trace)
　[ssr103](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr103_trace)
　[ssr104](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr104_trace)
　[ssr107](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr107_trace)
　[ssr108](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr108)


### 廊下でモーター出力テスト(20210420)

R棟3Fの廊下で，モーターの出力テスト．
12号車を用いた．
10秒間，左右のモーターを同時に回転させる．
走行距離を測定した．
メジャーを使って，スタート地点と到着地点の間の直線距離を測定した．

![20210420_motor](https://user-images.githubusercontent.com/83003766/117613800-64451780-b1a2-11eb-9b58-9d62e8077146.png)

横軸は，モーターの出力，縦軸は直線距離である．
