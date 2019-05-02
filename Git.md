# よく使う
## git checkout -b <ブランチ名>
* 途中からBranchを変更する
# 初期設定
## $git config -l
* Gitの環境設定を確認
## $git config --global user.name "<ユーザ名>"
## $git config --global user.email "<メールアドレス>"
## $git config --global color.ui true
* 出力メッセージの色分け設定
## $pwd
* 作業ディレクトリを確認
## $mkdir <サブディレクトリ名>
* 複数のプロジェクトに対応できるよう、作業ディレクトリ下にサブディレクトリを用意し、リポジトリを作成する。
## $cd <サブディレクトリ名>
## $git init
* リポジトリの作成
## $git add <ファイル名>
## $git add .
## $git commit
* nanoの終了：ctrl+X -> Enter
## $git commit -m "<コメント>"
## $git status
## $git diff
* 変更したファイルの差分を確認
## $git diff --cached
* ステージングエリアに追加した後に差分を確認したい場合
## $git checkout <ファイル名>
* ファイルの内容を変更前の状態に戻す
* 変更直後でステージングエリアに追加する前であれば仕様可能
* 新規ファイルには使用できない。（１回はステージングエリアに追加する必要がある。）
## $git merge <ブランチ名>
* メインとなるブランチをcheckoutしてから、合流させたいブランチ名を指定する。
