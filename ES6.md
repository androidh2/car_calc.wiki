# 基本文法
## テンプレート文字列
* 変数・改行を埋め込み可能  
###
    var test = 'テスト';  
    var literalString1 = '文字列\nリテラル ' + test; // 従来の方法  
    var literalString2 = `文字列  
    リテラル ${test}`; // ES6  
## 展開演算子
* 関数の引数で利用する場合
###
    var args = [1,2,3];
    function test(a,b,c){console.log(a+b+c)}
    test(args[0],args[1],args[2]) // 従来の方法
    test(...args); // ES6
* 配列リテラル内で利用する場合
###
    var args2 = [4,...args,5,6];
    console.log(args2) // [4,1,2,3,5,6]
## for ~ of 命令
* 配列のインデックスではなく、値を返す。
* イテレータ（列挙可能なオブジェクト）である必要あり。
## Promiseオブジェクト
* 非同期処理制御オブジェクト
## Mapオブジェクト
* キーと値でデータを管理するオブジェクト
* コレクションとして使う。
* Objectのキーは文字列のみ。Mapは任意の値が可能。
* Objectはサイズを取得できない。Mapは簡単に取得可能。
* Mapはfor ... of が使用可能。
## Setオブジェクト
* 一意な値を格納するオブジェクト
* 同じ値を格納しようとしても無視される。
