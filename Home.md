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
* パース部(Parse)
* [[名前解決(NameResolve)|https://github.com/zenuas/Roku/wiki/%E5%90%8D%E5%89%8D%E8%A7%A3%E6%B1%BA(NameResolve)]]
* [[正規化(Normalize)|https://github.com/zenuas/Roku/wiki/%E6%AD%A3%E8%A6%8F%E5%8C%96(Normalize)]]
* [[クロージャー変換(Closure)|https://github.com/zenuas/Roku/wiki/%E3%82%AF%E3%83%AD%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E5%A4%89%E6%8F%9B(Closure)]]
* [[プロトタイプ型付け(Typing.Prototype)|https://github.com/zenuas/Roku/wiki/%E3%83%97%E3%83%AD%E3%83%88%E3%82%BF%E3%82%A4%E3%83%97%E5%9E%8B%E4%BB%98%E3%81%91(Typing.Prototype)]]
* [[静的型付け(Typing.TypeStatic)|https://github.com/zenuas/Roku/wiki/%E9%9D%99%E7%9A%84%E5%9E%8B%E4%BB%98%E3%81%91(Typing.TypeStatic)]]
* 型推論(Typing.TypeInference)
* 中間コード翻訳(Translater)
* コード出力(Assemble)