---
description: GitHub公開フローの手順と注意点。実行はしない。git操作は国ちゃん側が行う。
---

# /publish — GitHub公開フロー

このコマンドは手順の要約と注意点だけを述べる。**branch作成・push・PR作成・merge・版確認の実行はしない。** 実行は国ちゃん側が1本の exec コマンドに連結して行う。

## 手順（国ちゃん側が実行）

1. branch作成（例：`seller-vXXX`）
2. push
3. PR作成
4. merge
5. 版確認（公開先 https://furumusx.github.io/seller/ で版・動作を確認）

## 注意点

- 承認カードは公開1回につき原則1枚。branch→push→PR→merge→版確認を1本の exec に連結する。
- 小さな版上げは単独で公開せず、他の更新とまとめて1回にする。
- 公開前に `/check` の定型チェックを通すこと。
- git操作はこのセッションからは実行しない。
