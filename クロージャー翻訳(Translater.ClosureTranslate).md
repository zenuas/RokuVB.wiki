https://github.com/zenuas/Roku/blob/master/Compiler/Translater.vb

クロージャーを関数に翻訳する
[[クロージャー変換(Closure)|クロージャー変換(Closure)]]でマークを付けた変数をまとめる構造体を作成する  
クロージャ関数の第一引数にその構造体受け取るようにする  
構造体の定義と関数の定義のみを行う  

```
var x = 1
sub f(a: Int)
    print(x)
f(2)
↓
sub f(frame: Frame, a: Int)
    struct Frame
        var x: Int
```