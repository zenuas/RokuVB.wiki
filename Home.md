Rokuは.NET Framework上で動く実験的なコンパイラである  
実装目標は次の通り  

* 型のみ実装し、クラスは実装しない
* 関数の仕様はシンプルにする
* 総称型に対応
* インデントベースのパーサを使ってみる
* ifは文として実装する
* 先行評価の静的型付け言語に戻す
* CILのコード生成を優先的に実装する
* VS2015のVBでコードを全面的に書き直す(旧 RokuはVS2005/.NET Framework2だから色々面倒だった)
* ソース管理にGitを使ってみる

Rokuのコンパイルは次のフェーズに分かれる  
* [[パース部(Parse)|パース部(Parse)]]
* [[名前解決(NameResolve)|名前解決(NameResolve)]]
* [[正規化(Normalize)|正規化(Normalize)]]
* [[クロージャー変換(Closure)|クロージャー変換(Closure)]]
* [[プロトタイプ型付け(Typing.Prototype)|プロトタイプ型付け(Typing.Prototype)]]
* [[静的型付け(Typing.TypeStatic)|静的型付け(Typing.TypeStatic)]]
* [[型推論(Typing.TypeInference)|型推論(Typing.TypeInference)]]
* [[中間コード翻訳(Translater)|中間コード翻訳(Translater)]]
* [[コード出力(Assemble)|コード出力(Assemble)]]