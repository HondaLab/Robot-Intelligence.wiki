$ gitの使い方
git -clone　``https://github.com/~~~~~~~/~~~.git`` \
githubのブランチ内のソースをcloneする．

$ git pull \
githubのブランチ内のソースを引っ張ってくる． 

$ git branch \
現在のブランチがどこなのかを確認する. 

$ git checkout ○○○○○(user名)\
checkoutで移動するという．勘違い注意．

▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ \
ここでファイルを編集，バージョンアップしてください．\
今回はsigmoid_func.pyをアップロードする．\
▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ 

$ git add  sigmoid_func.py \
sigmoid_func.pyをアップロードする準備

$ git commit -m 'コミットメッセージ' \
変更内容を簡単に表すメッセージを書きましょう.

▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ - - ▼ \
エラー吐かれた場合は以下のコマンドを入力\
$ git config --global user.email "your e-mail address" \
$ git config --global user.name "Yamada Masashi" \
usernameはgithubの登録名と異なる場合でも大丈夫なのかも？ \
コミット失敗しているので，もう一度コミットしてください．\
▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲ - - ▲

コミットが成功したら，以下の手順でアップロードを完了させましょう．\
$ git push\
ユーザー名入力: ○○○○○○○○○○○○○○○○○○○○\
passwd入力:△△△△△△△△