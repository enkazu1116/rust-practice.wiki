# 概要
React Routerを使用してUIを作成するときに、Rustから型共有を行い、バックエンドのドメインモデルが正とする型定義に従いたい。

## 主なクレート
- ts-rs
- typeshare
- specta

## 使用方法
```rust
#[derive(ts_rs::TS)]
#[ts(export)]
struct User {
    user_id: i32,
    first_name: String,
    last_name: String,
}
```
```zsh
cargo test
```