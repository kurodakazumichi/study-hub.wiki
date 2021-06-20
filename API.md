# API全般

## Status Codeについて

Study Hub APIのResponseでは以下のStatus Codeを扱う

- 200：OK、データの取得、更新、削除に成功した。
- 201：データの新規作成に成功した。
- 404：リソースが存在しない
- 422：Requestの内容に誤りがある
- 500：例外など想定しないサーバーエラー

## Status 422について

入力内容に誤りがあるなどでリクエストを処理できない場合に422を返したいが
Laravelのバグなのかなんなのか、200 OKが返ってくる。

## Responseのデータフォーマット

```
{
  "message": "string", // 200, 201, 404, 500で含まれる
  "data"   : "object", // 2xx系で含まれる
  "errors" : "object", // 4xx, 5xxで含まれる
}
```