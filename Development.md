## 開発に関するあれこれ

### テストが落ちる場合
大抵の場合はコードスタイルの問題で落ちているため、以下のコマンドを実行して修正すると通る可能性が高い  
ツールチェイン等が最新版でない場合は `rustup update` しておく  

```bash
cargo clippy --no-deps --all-features --fix # 場合によっては --allow-dirty
cargo +nightly fmt --all
```