AndroidのRESTクライアントライブラリであるRetrofitを使ってみる

# ダウンロード
仕様するモジュール内の build.gradle の dependenciesに以下を追記するだけ

```
compile 'com.squareup.retrofit:retrofit:1.9.0'
compile 'com.squareup.okhttp:okhttp-urlconnection:2.0.0'
compile 'com.squareup.okhttp:okhttp:2.0.0'
```

> OkHttpも合わせていれておく

# POJO作成
RetrofitがデフォルトでJSONをPOJOに変換してくれるので、jsonschema2pojoでレスポンス用のクラスを作っておく

jsonschema2pojo については[こちら](https://github.com/eno314/Documents/wiki/jsonschema2pojo%E3%82%92Android%E3%81%A7%E4%BD%BF%E3%81%A3%E3%81%9F%E3%81%A8%E3%81%8D%E3%81%AE%E3%83%A1%E3%83%A2)を参考に

# インタフェース作成
RestAPIの情報を記すインタフェースクラスを作成する

GoogleFeedAPIだとこんな感じ

```
import retrofit.Callback;
import retrofit.http.GET;
import retrofit.http.Query;

public interface GoogleFeedLoad {

    @GET("/ajax/services/feed/load?hl=ja&v=1.0")
    void get(@Query("q") String query, @Query("num") int num, Callback<Response> callback);
}
```

* `@GET`の括弧にリクエストのホスト部以降を指定
* `@GET`は他にPOSTやPUT、DELETEなども指定可能
* メソッド名は適当でおｋ
* メソッドの引数の`@Query`で、渡してあげたいリクエストパラメータを指定する
* 返り値をvoidにすると非同期になり、Callbackに返ってくる

# リクエストの実装
以下、簡単なリクエストの実装サンプル

```
public class MainActivity extends ActionBarActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // setEndpointにホストを渡してadapter生成
        final RestAdapter restAdapter = new RestAdapter.Builder()
                .setEndpoint("https://ajax.googleapis.com")
                .build();

        final GoogleFeedLoad googleFeedLoad = restAdapter.create(GoogleFeedLoad.class);
        googleFeedLoad.get("http://hogehoge", 10, new Callback<Response>() {

            @Override
            public void success(Response response, retrofit.client.Response response2) {
                // responseにPOJOが返ってくる
            }

            @Override
            public void failure(RetrofitError error) {
                // エラー発生時
            }
        });
    }
}
```

簡単！
