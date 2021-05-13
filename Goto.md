4月20日（火）走行ロボットを走らせ、モーターの出力とそれにより進んだ距離をグラフにまとめた。
![ex1](https://user-images.githubusercontent.com/82633308/115696965-19ec2a00-a39e-11eb-88a4-a7470b41fcba.png)

4月28日に行った走行実験の4号車の結果を以下のグラフにまとめた  
![104](https://user-images.githubusercontent.com/82633308/117277472-e1b71200-ae9a-11eb-9183-66bc2699dee3.png)  
このグラフは横軸がモータの出力、縦軸がそのモータの出力に対するロボットの速度である。  
また、このグラフを出力するにあたってmatplotlibを利用した。  
以下はmatplotlibのインストールの仕方である  
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー  
まず端末を開き下記のように入力する  
apt-get install python3-pip -y　　　・・・(1)  
E: http://ftp.nara.wide.ad.jp/debian/pool/main/p/python3-defaults/libpython3-dev_3.9.2-2_amd64.deb の取得に失敗しました  
このようなメッセージが出た場合はアップデートを行う  
→apt-get update  
そして再度(1)を行う  
その後pip3 install matplotlibと端末で打つ  
これでインストールは完了  
最後にimport matplotlibと打つ  
ーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーーー  

次にmatplotlibを使用したプログラムを紹介する  
![Screenshot from 2021-05-06 18-48-39](https://user-images.githubusercontent.com/82633308/117278590-db756580-ae9b-11eb-9e81-30616ab95691.png)  
このプログラムで読み込まれているdatファイルにはモータの出力とそれに対するロボットの速度が保存されている  
そして、読み込んだデータをグラフにプロットし、104.pngとして保存する  
ざっくり説明するとこのような流れである。

3,4号車のx,y座標の軌跡をグラフにまとめた。　　

![103_1_XY](https://user-images.githubusercontent.com/82633308/117752839-741c3480-b252-11eb-9fdb-c6a184d5df08.png)
![103_2_XY](https://user-images.githubusercontent.com/82633308/117752846-74b4cb00-b252-11eb-8a02-f655ce3b28a3.png)
![103_3_XY](https://user-images.githubusercontent.com/82633308/117752847-754d6180-b252-11eb-9577-839c08a372b8.png)
![104_1_XY](https://user-images.githubusercontent.com/82633308/117752862-7d0d0600-b252-11eb-83f6-f1a00e2b8351.png)
![104_2_XY](https://user-images.githubusercontent.com/82633308/117752863-7da59c80-b252-11eb-9b3a-34416cc8878c.png)
![104_3_XY](https://user-images.githubusercontent.com/82633308/117752864-7e3e3300-b252-11eb-91b7-3cfde5e060f3.png)　　
`import numpy as np
import math

data = np.genfromtxt("ssr101_10_take1.dat") #datファイルを読み込む

xs = data[0,2] #xの始点
ys = data[0,3] #yの始点
xg = data[-1,2] #xの終点
yg = data[-1,3] #yの終点
xm = (xs+xg)/2 #xsとxgの中点
ym = (ys+yg)/2 #ysとygの中点
#print(xs, ys, xg, yg, xm, ym)

#２つの座標を通る直線の傾きと切片を求める
a0 = (yg-ys)/(xg-xs) #傾き
b0 = ys-a0*xs #切片
#print(a0,b0)

#スタートとゴールの垂直二等分線の傾きと切片
a = -1/a0 
b = ym-a*xm
#print(a, b)

#弦の直線の方程式を出す


#ここから下完成してない、xc,ycの計算式が正しくない
#xc = (xg**2-xs**2+2*ys*b+yg*(yg-2*b))/2*(xg+a*yg-xs-a*ys) #円の中心のx座標
#yc = a*xc+b #円の中心のy座標
print(xc,yc)

r = math.sqrt((xs-xc)**2+(ys-yc)**2) #半径


#ここより下、曲率を求める
#--------------------------------------------------------------------

CG =   #終点と中心を結ぶ弦
GS = math.sqrt((xg-xs)**2+(yg-ys)**2)  #始点と中心を結ぶ弦

ΔS = (yg-ys)/(xg-xs) #曲線に沿って始点から終点へ進んだ距離
Δα = math.acos((r**2+CG**2-GS**2)/2*r*CG) #始点と終点から円の中心に引いた直線が成す角度

R = abs(ΔS/Δα) #曲率半径
k = 1/R #曲率
#print("曲率半径>>>"R, "曲率>>>"k)`

