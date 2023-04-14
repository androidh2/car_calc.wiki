# メンテナンス
* まず作業フォルダに移動（my-app）

## 【NG】npm start でアプリ起動しない
* unsupportとかのエラー
* node のバージョンが18になっていたので、バージョン8にしようとして9になっちゃったけど起動した

## $npm list xxx
* Package-lock.json 内にある「xxx」の現バージョンではsecurity vulnerabilityがあると指摘された場合
* 「xxx」が Package.json 内のどれが依存しているか調べたいときに使う。

## $npm outdated
* バージョンが最新ではない、パッケージを確認できる。

## $npm update yyy
* パッケージ「yyy」のバージョンを更新する。
* （Package.json でバージョンが固定されていたので、書き換えてから実行した。）
* Package-lock.json 内の依存先も自動的に更新された。

## $npm check-updates
* 使ったことないけど、package.json を更新してくれるらしい。
* これをやった後に、npm update すると便利らしい。

# 準備
## $node -v
* Node.js バージョンの確認
* ES6はversion8以上
## $nvm install 8
## $nvm use 8
## $nvm alias default v8.1.3
* デフォルトバージョンの切り替え
## $npm install -g create-react-app
## $create-react-app my-app
* my-appというプロジェクトを生成
## $cd my-app
## $npm start
* 開発環境での動作確認
## $npm ci / npm install
* npm startが失敗した場合に実行。
* 開発環境を移行等してnode_modules等が存在しないことが理由。
* このコマンドによりpackage-lock.json から依存関係がインストールされる。
## $npm run build
* ビルドコマンド
* 生成されたbuildフォルダをダウンロード
* 正常動作しない場合は「index.html」内のパス記述を確認
# 用語
## Props
* 親コンポーネントから流れてくる。
* コンポーネントで宣言したpropsは、決して修正できない。
## State
* 自コンポーネント内部で状態を管理するデータ。
* 直接修正せず、setStateを使う。（状態が変わったことをReactさんが分かるように。）
* stateの更新は非同期になるかも知れない。
* prevStateは確実に一つ前の状態。
# 技術的なこと
## thisの扱い
* JSXではデフォルトでクラスメソッド上ではthisはバインドされない
###
	onClickButton(e){
	  console.log(this); // 出力：null 
	}

	render(){
	  return(
	    <button onClick={this.onClickButton}>
	      実行ボタン
	    </button>
	  );
	}
* アロー関数で記述すればOK
###
	onClickButton = (e) => {
	  console.log(this);
	}
* または、コンストラクタでbind
###
	constructor(props) {
	  super(props);
	  this.onClickButton = this.onClickButton.bind(this);
	}
## コンポーネントを非表示にしたい場合
* renderメソッドで`return null;`
* nullで返しても、ライフサイクルメソッドの起動は行われる。
## リストとキー
* 配列内の要素にKeyを設定する必要がある。
* どのアイテムが変更されたのか、Reactさんに識別させるため。
## Stateを持ち上げる
* いくつかのコンポーネントが同じ変更データを扱う場合
* 共通の親コンポーネントにそのstateを保持する。
