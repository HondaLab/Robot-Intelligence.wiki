### 廊下でモーター出力テスト(20210420)

R棟3Fの廊下で，モーターの出力テスト．
12号車を用いた．
10秒間，左右のモーターを同時に回転させる．
走行距離を測定した．
メジャーを使って，スタート地点と到着地点の間の直線距離を測定した．

![20210420_motor](https://user-images.githubusercontent.com/83003766/117613800-64451780-b1a2-11eb-9b58-9d62e8077146.png)

横軸は，モーターの出力，縦軸は直線距離である．

### モーションキャプチャでモーターの出力と、軌道を計測した。（20210511）
違うモーターで行っても、結果が同じにならないといけない前提がありこの測定を行った。　モーターの補正を行うため、より正確な移動距離や速度を調べた。

下記の各号車の軌道をグラフにした。

[ssr101](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr101_trace)
　[ssr102](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr102_trace)
　[ssr103](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr103_trace)
　[ssr104](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr104_trace)
　[ssr107](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr107_trace)
　[ssr108](https://github.com/HondaLab/Robot-Intelligence/wiki/ssr108)

### (20210518)
210511.py を用いる

プログラムの変更点：
メインルーチンでやってる
143行目のcv2.waitkeyを書いて
cv2.imshowを使う

設定：
研究室、昼間、蛍光灯をつける、ピンクのフェルトを認識させる。
色相h=174(max179)　彩度s=138(max255)　明度v=144(max255)
92～132行目は距離と角度

picam_210518b.pyを使うことに。

45度が限界、

ovm_py

calc 最適速度、