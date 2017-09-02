https://github.com/zenuas/Roku/blob/master/Compiler/Typing.vb

プロトタイプ型付けが済むと静的型付けを行う  
ここでは型付けが簡単に済むものだけ型推論の前に型付けを行っておくフェーズである  

簡単に済む型付けは次の通り  
* 数値は[Int|Long|Short|Byte]の複合型
* 文字列はString型
* TypeFunctionNode
* TypeNode(総称型でない場合に限る)
* DeclareNode
* FunctionNode(総称型でない場合に限る)


本来、型推論中に行ってもよいのだが型推論は仕組み上、型付けが完了するまで何度も繰り返す必要がある  
静的型付けで解決するものは1回で確定するものであるため本フェーズで行い、処理速度の向上を目的とする  