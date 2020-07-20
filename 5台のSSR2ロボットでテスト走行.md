# 2020 7/8(水)
ssr101, ssr102, ssr103, ssr104, ssr105 の５台で，b,alpha, alpha2を調整して，ロボット同士衝突しないように実験．

 VRシアターにて、半径２ｍの円形コース内でラズパイロボットを5台、同時に走らせ、モーションキャプチャーで座標データを取った。 ロボットのプログラム内の感覚運動写像におけるパラメータの内、ｂやalpha1、２の値を変えていきどのような動きになるか計測し、グラフ化した。

　この実験の中で取れたモーションキャプチャーのデータは完全ではなく、線が短いグラフは途中からデータが取れていないものであり、なにもかかれていないものはデータが全く取れていなかった。 
- [実験１回目](#実験１回目)
- [実験２回目](#実験２回目)
- [実験３回目](#実験３回目)
- [実験４回目](#実験４回目)
- [実験５回目](#実験５回目)
- [実験６回目](#実験６回目)
- [実験７回目](#実験７回目)

## 実験１回目

|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  200  |  400  |  右回り  |  4.2  |  3  |
|  102  |  350  |  200  |  左回り  |  4.2  |  3  |
|  103  |  330  |  200  |  左回り  |  4.2  |  3  |
|  104  |  200  |  400  |  右回り  |  4.2  |  3  |
|  105  |  300  |  500  |  右回り  |  4.2  |  3  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/1%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_1_105.png)

## 実験２回目
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  250  |  500  |  右回り  |  4.2  |  3  |
|  102  |  450  |  300  |  左回り  |  4.2  |  3  |
|  103  |  400  |  200  |  左回り  |  4.2  |  3  |
|  104  |  250  |  400  |  右回り  |  4.2  |  3  |
|  105  |  350  |  550  |  右回り  |  4.2  |  3  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/2%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_2_105.png)

## 実験３回目
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  300  |  600  |  右回り  |  4.2  |  3  |
|  102  |  600  |  300  |  左回り  |  4.2  |  3  |
|  103  |  600  |  300  |  左回り  |  4.2  |  3  |
|  104  |  300  |  600  |  右回り  |  4.2  |  3  |
|  105  |  300  |  600  |  右回り  |  4.2  |  3  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/3%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_3_105.png)

## 実験４回目
ここで、真正面から来るロボットのセンサの反応が悪いようなので、センサ位置を変更してあったロボットの元のセンサ位置に空いている穴をテープで塞いぎ、3回目と同じ設定で走行させた。
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  300  |  600  |  右回り  |  4.2  |  3  |
|  102  |  600  |  300  |  左回り  |  4.2  |  3  |
|  103  |  600  |  300  |  左回り  |  4.2  |  3  |
|  104  |  300  |  600  |  右回り  |  4.2  |  3  |
|  105  |  300  |  600  |  右回り  |  4.2  |  3  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/4%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_4_105.png)

## 実験５回目
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  300  |  600  |  右回り  |  4.2  |  10  |
|  102  |  600  |  300  |  左回り  |  4.2  |  10  |
|  103  |  600  |  300  |  左回り  |  4.2  |  10  |
|  104  |  300  |  600  |  右回り  |  4.2  |  10  |
|  105  |  300  |  600  |  右回り  |  4.2  |  10  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/5%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_5_105.png)

## 実験６回目
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  400  |  700  |  右回り  |  6  |  10  |
|  102  |  700  |  400  |  左回り  |  6  |  10  |
|  103  |  700  |  400  |  左回り  |  6  |  10  |
|  104  |  400  |  700  |  右回り  |  6  |  10  |
|  105  |  400  |  700  |  右回り  |  6  |  10  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/6%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_6_105.png)

## 実験７回目
|  ssr  |  左センサ b  |  右センサ b  |  進行方向  |  alpha1  |  alpha2  |
|  ---  |  ---  |  ---  |  ---  |  ---  |  ---  |
|  101  |  400  |  700  |  右回り  |  2.0  |  12  |
|  102  |  700  |  400  |  左回り  |  2.0  |  12  |
|  103  |  700  |  400  |  左回り  |  2.0  |  12  |
|  104  |  400  |  700  |  右回り  |  2.0  |  12  |
|  105  |  400  |  700  |  右回り  |  2.0  |  12  |

![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7_101.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7_102.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7_103.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7_104.png)
![](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/2020_7_8_graph/7%E5%9B%9E%E7%9B%AE_5%E5%8F%B0/5robots_7_105.png)
