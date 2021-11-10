[活動記録　後藤](https://github.com/HondaLab/Robot-Intelligence/wiki/%E6%B4%BB%E5%8B%95%E8%A8%98%E9%8C%B2%E3%80%80%E5%BE%8C%E8%97%A4)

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

7/6
https://muroranit-my.sharepoint.com/:f:/g/personal/18024071_mmm_muroran-it_ac_jp/Ekv55TLRF-NOp46-BYn8J3wBhG_WBfvP6lnQBws4TKUN4w?e=XphrCA
