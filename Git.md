# よく使う
## $git status
## $git add <ファイル名>
## $git add .
## $git commit -m "<コメント>"
## $git commit --amend
* 直前のコミットメッセージを修正
## $git commit
* nanoの終了：ctrl+X -> Enter
* viの保存＆終了：Esc -> :wq
## $git diff
* 変更したファイルの差分を確認
* （作業ディレクトリとステージングエリアの比較）
## $git diff --staged
* ステージングエリアに追加した後に差分を確認したい場合
* （ステージングエリアとコミットの比較）
## $git branch
* ローカルブランチを確認する
## $git branch -r
* リモートブランチを確認する
## $git branch -a
* ローカル＆リモートブランチを確認する
## $git branch <ブランチ名>
* ブランチを作成する
## $git checkout <ブランチ名>
* ブランチを切り替える
## $git checkout <ファイル名>
* ファイルの内容を変更前の状態に戻す
* 変更直後でステージングエリアに追加する前であれば使用可能
* 新規ファイルには使用できない。（１回はステージングエリアに追加する必要がある。）
## $git checkout .
* すべてのファイルを変更前の状態に戻す
## $git checkout -b <ブランチ名>
* 途中からBranchを変更する
## $git merge <ブランチ名>
* メインとなるブランチをcheckoutしてから、合流させたいブランチ名を指定する。
## $git fetch
* リモートブランチ（origin/master）に、サーバの追跡ブランチを反映する。
* リポジトリへのデータ取得のみ。作業ディレクトリへは反映されない。
## $git pull
* $git fetch + $git merge origin/<ブランチ名>

# 知ってると便利
## $git rm
* 作業ディレクトリとステージングエリアから削除
* ファイルが削除され、追跡対象外になる
## $git rm --cached
* ステージングエリアからのみ削除
* ファイルは削除されず、追跡対象外になる
## $git mv file_from file_to
* ファイル名の変更
## $git log --pretty=format:"%h %s" --graph
* ブランチやマージの歴史をアスキーグラフで表示
## $git stash
* コミットしたくない変更を一時退避
## $git stash list
## $git stash apply [stash@{0}]
## $git stash drop stash@{0}

# 初期設定
## $git config -l
* Gitの環境設定を確認
## $git config --global user.name "<ユーザ名>"
## $git config --global user.email "<メールアドレス>"
## $git config --global core.quotepath false
* 日本語対応
## $git config --global color.ui true
* 出力メッセージの色分け設定
## $pwd
* 作業ディレクトリを確認
## $cd <サブディレクトリ名>
## $mkdir <サブディレクトリ名>
* 複数のプロジェクトに対応できるよう、作業ディレクトリ下にサブディレクトリを用意し、リポジトリを作成する。
## $git init
* リポジトリの作成