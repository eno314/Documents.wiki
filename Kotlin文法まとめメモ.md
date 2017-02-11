## 言語機能

### 関数の定義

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

### ローカル変数の定義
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

### null許容型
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

### スマートキャスト
* コードの文脈に合わせて自動的に型をキャストしてくれる機能
  * is演算子（Javaのinstanceofのようなもの）を使った型チェックが不要になる
  * nullチェックの後に自動的に非null型にキャストしてくれる
  * スマートキャストの有効範囲は同じ関数内のみ、別関数でチェックしいたらスマートキャストは動かない
```
fun length(text: String?): Int {
    if (text == null) {
        return 0
    }
    // スマートキャストで、自動的に非null型に変換してくれる　
    return text.count()
}
```

### 型推論
* 変数の定義と同時に初期値を代入すると、右辺の値の型に自動的になる
```
var text = "hgoe"
text.count()  // 自動的にStringになる
```

* 関数の本体が1行のみのケースでも、型の宣言を省略できる（ブロックがあるとできない）
```
fun add(a: Int, b: Int) = a + b  // OK

fun add(a: Int, b: Int) {
    return a + b  // コンパイルエラー
}
```

### エルビス演算子
* ?: を使うと、左辺がnullじゃなかったら左辺を返し、nullであったら右辺をかえす
```
fun length(text: String?): Int {
    // textがnullじゃなかったらcountの結果を返し、nullだったら0を返す
    return text?.count() ?: 0
}
```

## 制御構文

### if
* 通常
```
if (a == 0) {
    // aが0 
} else {
    // aが0でない
}
```

* 値を返すif
```
// if式を使った値の代入
val hoge = if (a == 0) "hoge" else "hogehoge"

// if式を戻り値に用いる
fun hoge(a: Int): String {
    return if (a == 0) {
        println("a is 0")
        "hgoe"  // ブロックの最後行の値が関数の戻り値になる
    } else {
        println("a is not 0")
        "hogehoge"
    }
}
```

### for
* ループカウンタ的な使い方はできず、for-inの形で使う
```
for (i in listOf(1, 2, 3, 4)) {
    println(i)
}
```

### when
* 条件を列挙して条件に一致したプロックや式を実行する（switchの豪華バージョン）
```
fun printEvent(value: Int) {
    when (value % 2) {
        0 -> println("it is even $value")
        else -> println("it is odd $value")
    }
}
```

* 値を返すwhen
  * すべての条件式のブロックは同じ型を返す必要がある
  * elseが必ず必要
```
fun hogehoge(value: Int): Int {
    return when (value) {
        1 -> 1
        2 -> 2
        else -> 3
    }
}
```

* 様々なマッチング
```
when (value) {
    in 1..10 -> {
        // 範囲内でのマッチング
    }
    calc(value) -> {
        // 関数の戻り値とのマッチング
    }
    is Int -> {
        // 型とのマッチング
    }
}


// 引数なしも可能（条件式はBooleanを返す必要がある）
when {
    条件式1 -> {}
    条件式2 -> {}
    else -> {}
}
```

## 関数

### デフォルト引数
* 関数の引数にはデフォルト値を設定できる
```
fun split(s: String, sp: String = ","): List<String> {
    return s.split(sp);
}

// 呼び出し元からはオーバーロードしているように見える
split("hoge,fuga")
split("hoge,fuga", "o")
```

### 名前付き引数
* `split(s = "hoge fuga", sp = " ")`のような記述で引数の名前を指定して渡すことができる
* デフォルト行数が複数あるばあいに、特定の引数だけを渡したいときに使う


### ローカル関数
* 関数の中に関数の定義ができる
```
fun add(a: Point, b: Point): Point {
    // 関数内でしか使わない関数をまとめる
    fun addX(a: Point, b: Point) = a.x + b.x

    fun addY(a: Point, b: Point) = a.y + b.y

    return Point(addX(a, b), addY(a, b))
}
```

## クラス

### 最小クラスの定義
* `class User` とかくだけでコンストラクタやクラス本体のブロックを省略できる

### プライマリコンストラクタとセカンダリコンストラクタ
* プライマリコンストラクタ
  * 必ず呼び出す必要があるコンストラクタ
```
// プライマリコンストラクタの定義はクラス名の後ろに書く
class User(id: Int)
```

* セカンダリコンストラクタ
  * プライマリコンストラクタ以外のコンストラクタ
  * プライマリコンストラクタを必ず呼び出す必要がある
```
class User(id: Int) {

    /**
     * セカンダリコンストラクタ
     */
    constructor(id: Int, name: String) : this(id) {
        // 処理
    }
}
```

### イニシャライザブロック
* プライマリコンストラクタで行う処理を記述する場所
```
class User(id: Int) {

    init {
        // プライマリコンストラクタで行う処理
    }
}
```

### クラスのインスタンス化
* `User(10)` のように、コンストラクタを関数のように呼び出す
* newキーワードは不要

### プロパティ
* アクセッサを隠蔽したフィールド
  * プロパティを定義すれば、アクセッサも自動的に生成される
```
class User {

    // varであれば、get関数とset関数が自動で定義される
    var id = 0

    // valであれば、get関数のみが自動で定義される
    val name = "hoge"
}

val user = User()
println(user.id)    // 0が出力
user.id = 10        // OK
user.name = "hoge"  // コンパイルエラー
```

* プロパティのアクセッサを定義する
  * 下のプログラムの`field`はバッキングフィールドと呼び、プロパティの実体
  * プロパティのアクセッサの中でのみ直接アクセスすることができる
```
class User {

    var id = 0
        get() {
            // 処理
            return field
        }
        set(value) {
            // 処理
            field = value
        }
}
```

* プライマリコンストラクタでプロパティを定義する
```
// プロパティの定義と同時に初期化する
class User(id: Int) {
    val id = id
}

// イニシャライザブロックで初期化する
class User(id: Int) {
    val id: Int

    init {
        this.id = id
    }
}

// 省略系
// コンストラクタの引数にvalかvarを付与することでプロパティとして定義できる
class User(val id: Int)
```
