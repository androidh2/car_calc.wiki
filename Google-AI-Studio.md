# CI/CDの流れ
## 0. Cromeログイン
* androidache@gmail.com
## 1. AI Studio でコードを編集
* 左サイドメニュー - My apps - car_calc
## 2. Sync to GitHub を押して master に push
* Preview →　<>Code に変更
* コード修正
* 右側にある Export - Push to GitHub
## 3. GitHub Actions が自動で起動
* npm install → npm run build
* Firebase Hosting に自動デプロイ
## 4. 公開サイトが更新される
* Firebase コンソールで確認