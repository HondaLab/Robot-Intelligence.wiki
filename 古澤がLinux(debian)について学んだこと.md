ファイルを研究室内の強いコンピュータに送るとき  
`scp -r 2021_0608/ yamada@172.16.0.19:/home/yamada/`

一般ユーザーでsudoを実行できるようにする  
まず`su`でrootにログインする  
そこで`gpasswd -a username sudo`  
ログインしなおすと実行できるようになっているはず