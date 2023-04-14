# デプロイ
## $npm run build
* buildフォルダが作成される
## Firebase Console でプロジェクトを作成しておく
## $npm install -g firebase-tools
## $firebase login --no-localhost
* Cloud9の場合はオプション（--no-localhost）指定
* 表示されたURLを開く
* Firebaseのアカウントを選択
* 表示されたコードをコピー
* bashに戻って、上記をペースト
## $cd my-app
* firebase init の準備
## $firebase init
* Hosting（必要に応じて、Dabase等も）を選択
  > Hosting: Configure files for Firebase Hosting and (optionally) set up GitHub Action deploys
* デフォルトプロジェクトに、作成しておいたプロジェクトを指定
* 公開ディレクトリは、buildフォルダを指定
  > build
* index.htmlのrewrite確認は**No**
  > N
* その他の確認も**No**
  > N  
  > N  
## $firebase deploy
## Ctrl+Shift+R
* ブラウザのハード再読み込み

***
