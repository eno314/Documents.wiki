[これ](https://developer.android.com/tools/data-binding/guide.html)

まだbeta時(2015/07/07時点)の時のメモなので注意

## 環境
* AndroidStudio
 * 1.3 (beta)
* buildToolsVersion
 * 23.0.0 rc2

## 準備
プロジェクトルートの`build.gradle`の`dependencies`に以下を追記

```gradle
buildscript {
    ...
    dependencies {
        // buildToolsVersionが 23.0.0rc2 だったら、1.3.0-beta1 ではビルドエラーになる
        classpath "com.android.tools.build:gradle:1.3.0-beta4"
        classpath "com.android.databinding:dataBinder:1.0-rc0"
    }
    ... 
}
```

DataBindを使いたいアプリケーションモジュールの`build.gradle`に以下を追記

```gradle
apply plugin: 'com.android.databinding'
```

## 簡単な例

### データクラス
```java
public class User {

    public final String firstName;
    public final String lastName;

    public User(String aFirstName, String aLastName) {
        firstName = aFirstName;
        lastName = aLastName;
    }
}
```

publicなメンバ変数でなくても、getterメソッドを用意すれば問題ない

### レイアウト
```xml
<!-- ルートはlayoutを使う -->
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <!-- dataの子要素にbindしたいデータクラスを指定する -->
    <data>
        <!-- nameは適当な値をつけてあげる。typeにはデータクラスのパスを指定。 -->
        <variable
            name="user"
            type="jp.eno314.databindingdemo.User" />

    </data>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical">

        <!-- バインドさせる変数を@{}で指定 -->
        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{user.firstName}" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{user.lastName}" />

    </LinearLayout>
</layout>
```

### Activityの実装
```java
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // Bindingオブジェクトの生成
        final ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);

        final User user = new User("Test", "User");

        // データクラスをBindingオブジェクトにセットする
        binding.setUser(user);
    }
```

これでTextViewに値がセットされて表示させるようになる

**注意点**

* Bindingオブジェクトの名前は、layoutのファイル名に依存している
 * レイアウト名が`layout_sample_hogehoge`なら`LayoutSampleHogeBinding`になる
* データクラスをセットするメソッド名は、`variable要素`の`name属性`に依存する
 * 上の例だと、name に user を指定していたので、メソッド名は`setUser()`になっている