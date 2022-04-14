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

