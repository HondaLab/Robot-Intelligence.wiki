Raspbian(Raspi OS) にはデフォルトで vncサーバー(realvnc-vnc-server)がインストールされている．
ラズパイデスクトップのツールバーに，アイコン
![VNCアイコン](https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/vnc.png)
が表示されていれば，VNCサーバーはすでに起動している．


パソコン側には Viewer ([Real VNC (Viewer)](https://www.realvnc.com/en/connect/download/viewer/) )
をインストールする．

### パソコン側で Real VNCを起動し，ロボットのアドレスを入力する．
<img src="https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/vnc_url.png" width=600px>

### Username と Password を入力
<img src="https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/vnc_login.png" width=400px>

Passwordはデフォルトでは画面上に表示されないようになっています．
セキュリティー上はこのほうが好ましいですが，入力されたPasswordを確認したい場合には，右側の目玉アイコンをクリックすると
Passwordを表示することもできます．


### デスクトップにロボット側のデスクトプが表示される
<img src="https://github.com/HondaLab/Robot-Intelligence/blob/master/Pics/vnc_screen.png" width=600px>

このときパソコン側のデスクトップ解像度が，ロボット側のデスクトップ解像度よりも低いと，全体が表示できず，非常に使いづらい状態に
なるので注意が必要です．