# 仕様書

## 所持キャラクター管理

### 概要
自分の所持キャラクター状況を他のユーザーへ共有できるようにする。

### 機能
- ユーザー認証
  - データを保存するため
  - [Firebase Authentication](https://firebase.google.com/docs/auth/?hl=ja)
- 所持キャラクター
  - キャラクター
  - 装備
    - 武器
    - 護符
    - ドラゴン
  - ステータス（できれば）
  - カテゴリー
    - 名前を付けれるようにする
  - [Cloud Firestore](https://firebase.google.com/products/firestore/?hl=ja)
