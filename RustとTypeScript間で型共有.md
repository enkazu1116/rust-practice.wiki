# 概要
React Routerを使用してUIを作成するときに、Rustから型共有を行い、バックエンドのドメインモデルが正とする型定義に従いたい。

## 主なクレート
- ts-rs
- typeshare
- specta

今段階では、ここの技術選定は`ts-rs`で良いと考えている。
[参考記事](https://zenn.dev/ayaextech_fill/articles/new-rust-shared-type-to-typescript-gear-mesh)