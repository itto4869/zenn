---
title: "Rustで始めるAtCoder"
emoji: "💭"
type: "idea" # tech: 技術記事 / idea: アイデア
topics: [Rust, AtCoder]
published: false
---

## 動作確認
WSL2 (Ubuntu22.04)で動作確認を行っています。

## Rustのインストール
Rustの公式ドキュメントに書いてあるとおりにインストールを進めます。
https://rust-lang.org/ja/tools/install/

### rustupのインストール
rustupはRustそのものとツールチェーンの管理を行うツールです。
これを用いてRustをインストールします。

以下のコマンドでrustupをインストールします。
```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

### cargo-competeのインストール