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
![103_1_XY](https://user-images.githubusercontent.com/82633308/117752288-7762f080-b251-11eb-84a4-9a5e4d0b0c53.png)
![103_2_XY](https://user-images.githubusercontent.com/82633308/117752291-792cb400-b251-11eb-82ae-55907275bea8.png)
![103_3_XY](https://user-images.githubusercontent.com/82633308/117752297-7af67780-b251-11eb-9e60-736524cd3dc3.png)
![104_1_XY](https://user-images.githubusercontent.com/82633308/117752314-821d8580-b251-11eb-95aa-de2daf99fe7a.png)
![104_2_XY](https://user-images.githubusercontent.com/82633308/117752317-83e74900-b251-11eb-8504-50586ce00272.png)
![104_3_XY](https://user-images.githubusercontent.com/82633308/117752319-85187600-b251-11eb-8730-a66d23aad83f.png)
