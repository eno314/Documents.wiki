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

### 継承とオーバーライド
* クラスの継承
  * クラスはデフォルトでfinal(継承不可能)
```
// 継承可能にする場合はopenキーワードを付与
open class User(val id: Int)

// プライマリコンストラクタで継承
class PremiumUser(id: Int, val plan: String) : User(id) {
}

// セカンダリコンストラクタで継承
class GuestUser : User {

    constructor(id: Int) : super(id) {
        // 処理
    }
}
```

* 関数のオーバーライド
  * 関数もデフォルトはオーバーライドを禁止
```
open class User(val id: Int) {

    // オーバーライド可能にするには、関数の先頭にopenキーワードを付与
    open fun isValid(): Boolean {
        // 処理
        return false
    }
}

class PremiumUser(id: Int, val plan: String) : User(id) {

    // オーバーライドする際はoverrideキーワードを関数の先頭に付与
    override fun isValid(): Boolean {
        // 処理
        return true
    }
}
```

### 抽象クラス
* javaと同様
```
// 抽象クラス定義
abstract class Request(val url: String) {

    // 抽象関数
    abstract fun get(): String

    fun path(): String {
        return url.substring(url.lastIndexOf('/'))
    }
}
```

### インタフェース
* 抽象関数と抽象プロパティを宣言できる
* 抽象関数のデフォルト実装も記述できる
```
// インタフェースの定義
interface Request {

    // 抽象プロパティ
    val url: String

    // 抽象関数
    fun get(): String

    // 抽象関数のデフォルト実装
    fun path(): String {
        return url.substring(url.lastIndexOf('/'))
    }
}
```

* 抽象プロパティの実装
```
class NetworkRequest() : Request {
    // overrideキーワードを用いて抽象プロパティの実体を実装する
    override val url = "hoge"
}

// コンストラクタで実装もできる
class NetworkRequest(override val url: String) : Request {
}
```

### 抽象クラスとインタフェースの違い
* 抽象クラスは単一継承、インタフェースは多重継承が可能
* 抽象クラスはコンストラクタとプロパティを持てる
* インタフェースはコンストラクタを持てないが抽象プロパティは宣言できる

### オブジェクト
* kotlinのクラスには静的な関数やプロパティを定義する方法がない
* 代わりにオブジェクトを用いて擬似的なクラスを表現する
```
// classキーワードの代わりにobjectキーワードを用いる
object FileUtil {

    val tag = "FileUtil"

    fun read(path: String): String {
        // 処理
        return "";
    }

    fun write(path: String, data: String) {
        // 処理
    }
}

// 呼び出すときはクラス名をそのまま用いる
FileUtil.tag
FileUtil.read("hoge")
```

* ネストしたオブジェクト
  * オブジェクトはクラスの中にも定義ができ、これにより静的な関数やプロパティをクラスに持たせることができる
```
class User(val id: Int) {
    object Factory {
        // これを呼び出す時は User.Factory.create(10)  という形になる
        fun create(id: Int): User {
            return User(id)
        }
    }
}
```

### コンパニオンオブジェクト
* クラスに静的な関数やプロパティが存在しているかのように振る舞わせるための機能
```
class User(val id: Int) {
    // companionキーワードを先頭に付ける
    companion object Factory {
        // これを呼び出す時は User.create(10) という形になり、オブジェクトを省略できる
        fun create(id: Int): User {
            return User(id)
        }
    }
}
```

### オブジェクト式
* objectキーワードは無名クラスの作成にも利用できる
```
interface Callback {
    fun onResponse(response: String)
}

val callback = object : Callback {
    // 関数を実装する
    override fun onResponse(response: String) {
        // 処理
    }
}
```

### データクラス
* クラスを単純なデータ構造として扱うときに便利なクラス
* 保持する値の内容に基いたhashCode関数やequals関数を自動的に実現してくれる
* classキーワードの前にdataキーワードを付与することで定義できる
```
// dataクラスの定義
data class Product(val id: Int, val name: String)

// この比較がtrueになる
a == b

// dataクラスを使わなかったらインスタンスの比較になるのでfalseとなる
```

* 分解宣言
  * 複数の宣言をした変数に対して、一度に値を代入することができる
```
// dataクラスの定義
data class Product(val id: Int, val name: String)

// 以下のようにすることで、id = 1, name = "hoge" となる 
val product = Product(1, "hoge")
val (id, name) = product
```

* データクラスの注意点
  * プライマリコンストラクタに引数を1つ以上もたせなければならない
  * プライマリコンストラクタのすべての引数にvarかvalをつないといけない
  * abstract, open, inner, sealed を付与できない
  * データクラスを継承することはできない（インタフェースの実装はできる）

### ジェネリクス
* クラスの型パラメータ
```
// ジェネリクスを使ったクラス定義
// <T>が型パラメータ（Tは任意の名前をつけられる）
class Box<T>(val item: T)

// 呼び出すときは型パラメータに型を指定する
val a = Box<Int>(1)

// 型パラメータは省略できる
val b = Box("hoge")
```

* 関数の型パラメータ
  * 型パラメータのクラスを関数の引数で受け取るときは、関数にも型パラメータを宣言することになる
```
class Box<T>(val item: T)

// fucキーワードの後に、型パラメータを宣言する
fun <T> shallowCopy(box: Box<T>) = Box(box.item)
```

* 上限制約の設定
  * 型の範囲を指定したい場合に使う
  * `class <T : View>(val view: T)` のように、型パラメータの宣言に`:`で区切った後ろに書く
```
class ViewWrapper<T : View>(val view: T) {
    fun hide() {
        // 上限設定によって、Viewクラスの関数にアクセスできる
        view.visibility = View.GONE
    }
}
```