# 所持キャラクター管理 仕様

## 概要
自分の所持キャラクター状況を他のユーザーへ共有できるようにする。

## 機能
- ユーザー認証
  - データを保存するため
- 所持キャラクター
  - キャラクター
  - 装備
    - 武器
    - 護符
    - ドラゴン
  - ステータス（できれば）
  - 備考
- カテゴリー
  - 名前を付けれるようにする
  - 順番を入れ替えたい（できれば）
- 装備が複数パターンのケースもあると思うので同一キャラクターも登録できるようにする

## 技術
- [Firebase Authentication](https://firebase.google.com/docs/auth/?hl=ja)
- [Cloud Firestore](https://firebase.google.com/products/firestore/?hl=ja)

## テーブル
|characters||
|---|---|
|id|AUTOINCREMENT PK|
|user_id|
|category_id|
|character_id|
|weapon_id|
|wyrmprint1_id|
|wyrmprint2_id|
|dragon_id|
|note|

## 画面

### 真ミド
|キャラ|武器|護符1|護符2|ドラゴン|備考|削除|
|---|---|---|---|---|---|---|
|<img src="https://github.com/SnowCait/dragalialost-library/blob/master/src/assets/img/adventurer/110043_02_r05.png" width="50" height="50" title="ヒルデガルド(バレンタインVer.)">|<img src="https://github.com/SnowCait/dragalialost-library/blob/master/src/assets/img/weapon/308031_01_50101.png" width="50" height="50" title="赤帝の炎杖">|<img src="https://github.com/SnowCait/dragalialost-library/blob/master/src/assets/img/wyrmprint/400072_02.png" width="50" height="50" title="テンペストグローリー">|<img src="https://github.com/SnowCait/dragalialost-library/blob/master/src/assets/img/wyrmprint/400052_02.png" width="50" height="50" title="ケガは私が治します">|<img src="https://github.com/SnowCait/dragalialost-library/blob/master/src/assets/img/dragon/210024_01.png" width="50" height="50" title="ケルベロス">||×|
|＋|||||||

\[カテゴリーを追加＋\]

## 操作
ログインユーザーのときだけ表示する。
- `＋` タップで追加
  - キャラクター、装備
  - ダイアログ？
- `×` タップで削除
  - 確認ダイアログを出す
- `[カテゴリーを追加＋]` タップでカテゴリーを追加