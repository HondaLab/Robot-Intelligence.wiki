[gitのコマンドについて](gitのコマンドについて)

・git configについて
gitconfigの設定は3段階存在する。`--system`システム全体　`--global`ユーザー全体　`--local`対象リポジトリ  

・gitを入れたとき最初にするべきこと

```
git config --global user.name アカウント名  
git config --global user.email gitのメアド
```

これらをすることで`commit`や`push`ができるようになる