RaspbianやRaspiOSのデスクトップ環境を，普段自分が使い慣れているデスクトップ環境と同じにすると，
作業効率がアップするかもしれない．

例えばmateを使いたい場合には，
```
# aptitude install mate-desktop-environment
```

下記コマンドを実行すると，現在インストールされているデスクトップ環境からxsessionを選択できる．
```
# update-alternatives --config x-session-manager
```

<img src="https://scontent-nrt1-1.xx.fbcdn.net/v/t1.6435-9/192086139_4286541758057392_4888585702765538864_n.jpg?_nc_cat=108&ccb=1-3&_nc_sid=730e14&_nc_ohc=jmBwjEvIjCAAX-kN_Ly&_nc_ht=scontent-nrt1-1.xx&oh=047b7d6e5749c7493e2df1fa581e25b1&oe=60D32592" width=400>