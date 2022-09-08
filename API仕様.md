## `GET /api/mydata`

### クエリ
- `id: string` ユーザーID
### レスポンス
残金や投票履歴など諸々

## `GET /api/horse`
### レスポンス
全馬のデータの配列

## `GET /api/horse/{id}`
### レスポンス
該当馬のデータ

## `GET /api/race`
### クエリ
- `after?: number` 指定したUNIX時間以後のデータを取得
- `until?: number` 指定したUNIX時間以前のデータを取得
### レスポンス
全レースのデータの配列

## `GET /api/race/{id}`
### レスポンス
該当レースのデータ

## `POST /api/vote`
### クエリ
- `rece: number` 投票するレースのID
- `number: number` 投票する馬番
レスポンス: なし

参考: [issue#5](https://github.com/ueckoken/chofu-race-course/issues/5)