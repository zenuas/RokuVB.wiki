https://github.com/zenuas/Roku/blob/master/Compiler/Typing.vb

型付けを行うにあたり、プロトタイプ型付けでは型と関数の定義のみを行う  
まだこの時点では全ての型が出来上がってないため**型は未定義**のまま型のメンバや関数の引数を定義する  

型の作成時には総称型の場合に限りインスタンス生成関数を定義しておく  
疑似コードに表すと次のとおりとなる  
(総称型でなければ`sub #Alloc(@T) @T`が定義されているため定義不要である)  
```
struct Hoge(@Ta, @Tb)
    var a: @Ta
    var b: @Tb
↓
sub #Alloc(Hoge(@T1, @T2), @T1, @T2) Hoge(@T1, @T2)
```


<strike>関数の作成時にはクロージャの場合に限り引数にBindを追加する  
[[クロージャー変換(Closure)|https://github.com/zenuas/Roku/wiki/%E3%82%AF%E3%83%AD%E3%83%BC%E3%82%B8%E3%83%A3%E3%83%BC%E5%A4%89%E6%8F%9B(Closure)]]の例で示したframeの引数追加に当たる</strike>  