## 関数の定義

* 基本
```
fun 関数名(引数の名前: 引数の型, ...): 戻り値の型 {
  // 関数の本体
}
```

* 関数の本体が1行のときはブロックとreturnを省略できる
```
fun 関数名(引数の名前: 引数の型, ...): 戻り値の型 = // 関数の本体
```

* 戻り値がない場合はUnit型を使う
```
fun 関数名(引数の名前: 引数の型, ...): Unit {
  // 関数の本体
}
```

* Unit型は省略できる
```
fun 関数名(引数の名前: 引数の型, ...) {
  // 関数の本体
}
```

* インスタンスの関数を呼び出す場合は`.`演算子を使う
  * Kotlinにはプリミティブ型は無く、すべてオブジェクトで表現される
```
"hoge".count() // テキストの長さを返す
10.plus(5)     // 10 + 5 をする
```

## ローカル変数の定義
* var で定義すると再代入が可能
```
var name : String = "hoge"
name = "fuga"  // OK
```

* val で定義すると読み込み専用
```
val name : String = "hoge"
name = "fuga"  // コンパイルエラー
```

## null許容型
* デフォルトは非null型
```
var str: String = null   // コンパイルエラー
```

* null許容型の宣言
  * 型の後ろに`?`を付ける
```
var str: String? = null  // OK
```

* null許容型の操作
  * `?.`演算子を使うと、null許容型の関数が呼べる
  * `?.`演算子を使うと、nullの場合は何もしない
```
fun main(args: Array<String>) {
    println(length("hoge"))  // 4
    println(length(null))    // null
}

fun length(text: String?): Int? {
    return text?.count()
}
```

* null許容型から非null型への変換
  * `!!`演算子を利用するとnull許容型を非null型に変換してくれる
  * nullの変数に`!!`を使うと実行エラー（ヌルポ）になる
```
var hoge: String? = "hoge"
val fuga: String = hoge!!  // ok

hoge = null;
val piyo: String = hoge!!  // KotlinNullPointerException
```


