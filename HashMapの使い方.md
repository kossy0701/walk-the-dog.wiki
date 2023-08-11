# 入門

1. 作成

```rust
let mut hash_map = HashMap::new();
```

2. 追加

```rust
hash_map.insert("key", "value");
```

3. 検索

```rust
if let Some(value) = hash_map.get("key") {
    println!("Found: {}", value);
}
```

4. 削除

```rust
hash_map.remove("key");
```

5. keyの存在確認

```rust
if hash_map.contains_key("key") {
    println!("Key exists!");
}
```

6. 反復

```rust
for (key, value) in &hash_map {
    println!("{}: {}", key, value);
}
```

7. 要素数の確認

```rust
let length = hash_map.len();
```

8. 空かどうかのチェック

```rust
if hash_map.is_empty() {
    println!("Map is empty!");
}
```

9. 全ての要素の削除:

```rust
map.clear();
```


10. 2つのHashMapの結合

```rust
map1.extend(map2);
```