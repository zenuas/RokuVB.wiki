Rokuは.NET Framework上で動く実験的なコンパイラである  
Rokuのコンパイルは次のフェーズに分かれる  

* [[パース部(Parse)|パース部(Parse)]]
* [[名前解決(NameResolve)|名前解決(NameResolve)]]
* [[正規化(Normalize)|正規化(Normalize)]]
* [[クロージャー探索(Closure)|クロージャー探索(Closure)]]
* [[プロトタイプ型付け(Typing.Prototype)|プロトタイプ型付け(Typing.Prototype)]]
* [[静的型付け(Typing.TypeStatic)|静的型付け(Typing.TypeStatic)]]
* [[型推論(Typing.TypeInference)|型推論(Typing.TypeInference)]]
* [[クロージャー翻訳(Translater.ClosureTranslate)|クロージャー翻訳(Translater.ClosureTranslate)]]
* [[中間コード翻訳(Translater.Translate)|中間コード翻訳(Translater.Translate)]]
* [[コード出力(CommonIL)|コード出力(CommonIL)]]