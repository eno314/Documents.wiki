## ライフサイクルとプロパティの初期化
ActivityやFragmentを継承したクラスでは、プライマリコンストラクタでの定義やイニシャライズブロックでの初期化が行えない

```
class MainActivity : AppCompatActivity() {

    // この時点では初期化できないため、null許容型にしている
    var title: TextView? = null

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        title = findViewById(R.id.title) as TextView

        // 本当は非null型を想定しているが、
        // null許容型のためnullチェックか!!演算子が必要
        title!!.text = "Hello Kotlin"
    }
}
```

### lateinitでプロパティの初期化を遅延する
再代入可能な非null型の、初期化の遅延を許可する機能

初期化されないまま実行しようとすると実行エラーになる

```
class MainActivity : AppCompatActivity() {

    lateinit var title: TextView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        title = findViewById(R.id.title) as TextView
        title.text = "Hello Kotlin"
    }
}
```

### デリゲートプロパティでプロパティの初期化を遅延する
プロパティのアクセサを他のオブジェクトに委譲するしくみ

```
class MainActivity : AppCompatActivity() {

    // lazyはプロパティを遅延初期化するデリゲートオブジェクトを返す関数
    // lazyに渡したラムダ式のスコープはMainActivity
    val title by lazy { findViewById(R.id.title) as TextView }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // ここで初めてtitleプロパティを初期化する
        title.text = "Hello Kotlin"
    }
}
```