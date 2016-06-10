https://github.com/zenuas/Roku/blob/master/Compiler/Closure.vb

Rokuにおけるクロージャとは**関数の外の変数を参照する関数のこと**と定義する  
クロージャ変換とは**関数の外の変数を参照している関数へマークを付ける**だけの処理である  

名前解決が済むとVariableNode.Scopeへ変数定義されたスコープのインスタンスが入っている  
変数を使っているスコープとVariableNode.Scopeが一致しなければクロージャである  


以下はのfは全てクロージャである  
なお、無名関数とは名前付きでない関数のことでクロージャとは別である  
```
sub f(x) x + y # 外の変数を参照しているのでクロージャ

var f = sub (x) x + y # 外の変数を参照しているのでクロージャ、無名関数でもある

sub x() {}
    return(y)
var f = x() # 外の変数を参照しているのでクロージャ、関数の戻り値には名前がついてないので無名関数でもある

sub f() {}
    z = z + 1
    sub y(a) a + a 
    return(y)
var fx = f() # fはクロージャだが、yはクロージャのインナー関数でクロージャではない
```


クロージャは最終的に次のような変換を行う  
```
sub f0()
    var x = 1
    sub f1(y: Int) Int
        sub f2(z: Int) Int
            return(x + y + z)
        return(f2(3))
    print(f1(2))
↓
sub f0()
    f0_frame.x = 1
    print(f1(f0_frame, 2))

sub f1(f0_frame, y: Int) Int
    f1_frame.y = y
    return(f2(f0_frame, f1_frame, 3))

sub f2(f0_frame, f1_frame, z: Int) Int
    return(f1_frame.x + f1_frame.y + z)
```
`return(x + y + z)`について考える  
`x`はf0の変数で`y`はf1の変数である、いずれも関数外の変数のためf2はクロージャとなる  
`x`を参照しているため、f2とf0の間にある関数へ引数`f0_frame`を取るようにBind操作を行う  
同じく`y`を参照しているため、f2とf1の間にある関数へ引数`f1_frame`を取るようにBind操作を行う  

この時f1は関数外の変数を参照していないがf2とf0の間にあるため引数に`f0_frame`を付けられる  
当処理はあくまでBind操作だけを行い、中間コード翻訳(Translater)で残りの処理が行われる  