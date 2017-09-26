# testについて
## 使っているtestフレームワーク
<a href="http://facebook.github.io/jest/ja/">jest</a>
## testの実行
`npm test`

# testの概要
## component
### テスト内容
スナップショットを撮り、同じプロップスを渡した時に内容が同じかかどうかを確かめるテスト
### 作業フォルダ
`/__test__/components/`

## actionCreater
### テスト内容
実際にデータを渡して、帰ってくる値を確認するテスト

### 作業フォルダ
`/__test__/actionCreators/`


## reducer
### テスト内容
reducerのステータスをまとめている部分のテスト

データを処理させてステートの値があっているかどうか確かめる
### 作業フォルダ
`/__test__/reducers/`

