# 入門

以下のコードが何をしているかの理解を試みる。

```rust
async fn fetch_json(json_path: &str) -> Result<JsValue, JsValue> {
    let window = web_sys::window().unwrap();
    let resp_value = wasm_bindgen_futures::JsFuture::from(window.fetch_with_str(json_path)).await?;
    let resp: web_sys::Response = resp_value.dyn_into()?;

    wasm_bindgen_futures::JsFuture::from(resp.json()?).await
}
```

## async

- 関数を非同期化するもの
- 返り値の型は Future と呼ばれるもの
- 関数内でawaitすることで非同期操作を実行できる
- 上記の fetch_json 関数の場合だと、.awaitの箇所でJSONの読み込みを非同期で実行できる

【参考資料】
https://async-book-ja.netlify.app/01_getting_started/01_chapter

## fn

- Rustで関数または関数ポインタを定義する際に用いるフレーズ(予約語)
- デフォルトでprivate(モジュールの外側からのアクセスが不可能)関数として定義される
- パブリック関数として定義したい場合は、pub fn というように、fnの前にpubと書く

`関数ポインタ`

```rust
fn add(x: i32, y: i32) -> i32 {
    x + y
}

fn subtract(x: i32, y: i32) -> i32 {
    x - y
}

fn operate(x: i32, y: i32, operation: fn(i32, i32) -> i32) -> i32 {
    operation(x, y)
}

fn main() {
    let result1 = operate(5, 3, add); // 8
    let result2 = operate(5, 3, subtract); // 2

    println!("Result1: {}", result1);
    println!("Result2: {}", result2);
}
```

- operate(5, 3, add) としている時の add は関数への参照を渡している
  - そのため、operate関数内でaddを呼び出すときに add(5, 3)が呼び出される
- 関数ポインタは実行時にどの関数を使用するかを動的に切り替えたいときに便利

## fetch_json(json_path: &str)

- 関数の名前
- 引数に&str(文字列スライス)型の値を取る
- 関数の内部では&str(文字列スライス)型の値をjson_pathという名前で扱うことができる

### &strとStringの違い

これはもう全くわからんのでChatGPTの説明をそのまま引用

`文字列スライス &str`
1. 定義: &str は文字列スライスを示し、文字列データへの参照を保持します。これは文字列の一部または全部を参照するためのものです。
2. イミュータブル: &str はデフォルトで不変（immutable）です。つまり、参照されているデータを変更することはできません。

`文字列型 String`

Rustにはもう一つの主要な文字列型、Stringがあります。これを理解することで、&strとの違いが明確になります。

1. 定義: String はヒープ上に保存される可変、成長可能な文字列を示します。
2. 可変性: String は可変です。このため、内容を変更したり、新しい内容を追加したりすることができます。

```rust
let s: &str = "Hello, world!";  // 文字列スライス
let mut t: String = String::from("Hello");  // String型
t.push_str(", world!");  // Stringは可変で、文字列を追加できる
```

`&str vs String`

&str は、固定サイズで、メモリ上で連続した文字のシーケンスへの参照です。主に文字列リテラルや、既存のStringの部分を参照するのに使います。

String は、動的にメモリを確保して拡張することができる文字列型です。これにより、ランタイム中に新しいデータを追加したり、変更したりすることができます。

`なぜ2つの型が存在するのか`

1. パフォーマンス: 文字列リテラルや固定の文字列データを表すための&strは非常に効率的です。一方、動的な操作（追加、変更など）が必要な場合は、Stringが適しています。
2. セーフティ: Rustはメモリ安全を最優先としています。2つの異なる文字列型を持つことで、コンパイラはメモリへのアクセスや操作を正確に追跡できます。

簡潔に言えば、&strとStringは、Rustのメモリ安全性と効率性の2つの側面をバランス良く補完するように設計されています。

## -> Result<JsValue, JsValue>

- fetch_json関数の戻り値の型注釈
- ResultはRustの標準ライブラリに含まれる列挙型(enum)
  - 成功(Ok)または失敗(Err)のどちらかの値を持つことができる
  - なので、成功したらJsValue型の値が返ってくることを期待し、失敗してもJsValue型の値が返ってくることを期待している
- JsValue型はJavaScriptの値とRustの間で値をやり取りするための型

## let window = web_sys::window().unwrap();

- letはRustで変数を定義する際に使うフレーズ(予約語)
  - デフォルトではimmutableとして定義される
  - mutableな変数にしたい場合は let mut window のように、変数名の前に mut キーワードを付与すればOK
- web_sys::window()関数は、Web ブラウザのwindowオブジェクトを取得するための関数
  -  web_sys::window()関数は、Option<Window> 型を返す
  - Option<T> は、値が存在するかしないかの2つの状態を持つ列挙型で、Some(T) と None の2つの値を返しうる
- unwrap()はSome<T>で値が存在する場合はその値を返し、Noneなら例外をthrowする関数

## wasm_bindgen_futures::JsFuture::from

- WASMとRustのFuture間での変換をサポートするクレートの一部
- JsFuture::fromはJavaScriptのPromiseをRustのFutureに変換する関数
- JavaScriptのfetchメソッドはPromiseを返すので変換が必要になる

## (window.fetch_with_str(json_path)).await?

- fetch_with_strはweb_sysのWindowオブジェクトに提供されるメソッドの1つ
- 指定されたURLからリソースを非同期的に取得する
- awaitは、非同期の処理が完了するまで関数の実行を一時停止し、その後結果を返して関数の実行を再開できる関数
- 「?」
  - もし値がErrまたはNoneであれば、その時点での関数の実行を早期終了し、そのエラーまたはNoneを関数の呼び出し元に返す
  - もし値がOkまたはSomeであれば、その値の中身を取り出して続行します。

【参考】
https://doc.rust-jp.rs/book-ja/appendix-02-operators.html

## web_sys::Response

- 変数の型注釈
- respという変数がweb_sys::Response型であることを明示できる
- vscodeなどのエディタにRustの拡張ライブラリinstallされていれば、マウスオーバーすると型の情報が表示される

<img width="518" alt="スクリーンショット 2023-08-12 14 10 49" src="https://github.com/kossy0701/walk-the-dog/assets/38195368/2e378b57-b745-485e-9b48-c9601fa465d5">

## resp_value.dyn_into()?

- dyn_intoは、wasm_bindgenクレートが提供するメソッドの一つ
  - 一つのJavaScriptの型を別のJavaScriptの型に動的にキャストできる
  - 正確に型変換が期待通りに行えるかどうかを検査し、変換が可能な場合はその変換を行い、不可能な場合はエラーを返す
  - 「dyn」は dynamic の略語のようである

## wasm_bindgen_futures::JsFuture::from(resp.json()?).await

- resp.json()はレスポンスボディをJSONとして読み込むJavaScriptのメソッド
- resp.json()は返り値としてPromiseを返却するので、wasm_bindgen_futures::JsFuture::fromを使用してRustのFutureに変換する
- awaitで非同期にそのJSONの読み込みを待つことができる