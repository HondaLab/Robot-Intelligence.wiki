### subversion(svn) を使うと，github のサブディレクトリごと複製できる．

githubでは，本来 git clone を使う．
しかし，巨大なレポジトリになると，全部をcloneしないで，ファイルや，ディレクトリごとに複製したくなる．
```
svn export https://github.com/<ユーザー名>/<リポジトリ名>/branches/<ブランチ名>/<ディレクトリパス>
```

githubを開くとブラウザのURLが表示されるので，"tree"の部分を "branches"に書き換えて指定すると，そのディレクトリだけが
カレントディレクトリに複製される．

### subversionのインストール 
subversionがない場合にはインストールする．

```
# aptitude install subversion
```