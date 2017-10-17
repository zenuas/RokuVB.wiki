https://github.com/zenuas/Roku/blob/master/Compiler/Translater.vb

関数(RkFunction)を仮想マシン語(InCode0)に翻訳する  
この仮想マシン語は構造化できないためif文やswitch文などを全てgoto文に翻訳する必要がある  
1命令で1回の代入か、関数呼び出ししかできないがすでに[[正規化(Normalize)|正規化(Normalize)]]で事前に変換済みのためここでは意識しない  

* クロージャ関数呼び出し
  クロージャ関数呼び出し前にframeの各フィールドへ代入を行う
* if文の変換  
  ifの分岐先、elseの分岐先にラベルを設定し、ifの結果によりgotoを行うよう変換する  
* switch文の変換  
  caseを上から順に検証するif文の形に変換する  
  キャストパターンや、配列パターンの場合は条件にあえば代入を行うようにする  

```
if a + b >= 10
    print(1)
else
    print(2)

↓ 正規化

$0 = a + b
$1 = $0 >= 10
if $1
    print(1)
else
    print(2)

↓ 仮想マシン語に翻訳

$0 = a + b
$1 = $0 >= 10
if $1 goto THEN_ else goto ELSE_
THEN_:
print(1)
goto ENDIF_
ELSE_:
print(2)
goto ENDIF_
ENDIF_:
```