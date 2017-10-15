### 初期設定
* LocalのリポジトリをGitHubのリポジトリに登録して使い始める場合
## New Repository
* Initialize しない（.gitignore も license も **None**）
* 空のリポジトリにすることが重要
## $ git remote add origin https://github.com/ユーザ名/リポジトリ名.git
## $ git push -u origin master
* Localのリポジトリで一度コミット済みの状態で行う。

### 機能について
## Insights -> Network
* ブランチやコミットの状況を視覚的に確認できる。
## Issues
* GitHubのバグトラッキング、タスク管理機能
* Gitリポジトリのコミットやプルリクエスト履歴との連携が簡単
* プロジェクト管理ツールとして利用できる
* コミットメッセージに`#+Issue番号` を含めると、コミット後にIssueにコミット表示される。
## Milestones
* 複数のIssueを束ねて期限を割り当て、その対応状況を可視化する機能
## Project
* コード、Issue、プルリクエストをリスト化
* 残りタスク、作業中タスク、完了タスクをカラムとして登録して、作業状況や優先度をチーム内で共有
