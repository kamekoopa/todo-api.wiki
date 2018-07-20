# Todo API Document

## Todo作成

Todoを作成する

### リクエスト
* URL
    * /api/todos
* メソッド
   * POST

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type | application/json |

#### ペイロード
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| title | string | true | Todoタイトル |
| content | string | true | Todo内容 |

### レスポンス
#### ステータス
| code | description |
| ---- | ----- |
| 201 | 作成成功 |
| 400 | パラメータエラー |
| 500 | その他サーバエラー |

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type | application/json |

#### ペイロード
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| id | number | true | Todo Id |
| title | string | true | Todoタイトル |
| content | string | true | Todo内容 |

### Example
#### リクエスト
```bash
curl --request POST --url http://{host}/api/todos --header 'content-type: application/json' \
  --data \
'{
  "title": "タイトル",
  "content": "内容"
}'
```

#### レスポンス
```json
{
  "id": 1,
  "title": "タイトル",
  "content": "内容"
}
```

## Todo更新

既存のTodoを更新する

### リクエスト
* URL
    * /api/todos/{id}
* メソッド
    * PUT

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type | application/json |

#### URIパラメータ
| name | description |
| ---- | ----------- |
| id | 更新対象のTodo Id |

#### ペイロード
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| title | string | true | 変更したいTodoタイトル |
| content | string | true | 変更したいTodo内容 |

### レスポンス
#### ステータス
| code | description |
| ---- | ----- |
| 201 | 更新成功 |
| 400 | パラメータエラー |
| 404 | idで指定されたTodoが存在しない |
| 500 | その他サーバエラー |

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type | application/json |

#### ペイロード
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| id | number | true | Todo Id |
| title | string | true | 更新されたTodoタイトル |
| content | string | true | 更新されたTodo内容 |

### Example
#### リクエスト
```bash
curl --request PUT --url http://{host}/api/todos/1 --header 'content-type: application/json' \
  --data \
'{
  "title": "タイトル変更",
  "content": "内容変更"
}'
```

#### レスポンス
```bash
{
  "id": 1,
  "title": "タイトル変更",
  "content": "内容変更"
}
```

## Todo取得

idでTodoを取得する

### リクエスト
* URL
    * /api/todos/{id}
* メソッド
    * GET

#### URIパラメータ
| name | description |
| ---- | ----------- |
| id | 取得したいTodoのId |

### レスポンス
#### ステータス
| code | description |
| ---- | ----- |
| 200 | 取得成功 |
| 404 | 指定IdのTodoが存在しない |
| 500 | その他サーバエラー |

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type| application/json |

#### ペイロード
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| id | number | true | Todo Id |
| title | string | true | Todoタイトル |
| content | string | true | Todo内容 |

### Example
#### リクエスト
```bash
curl --request GET --url http://{host}/api/todos/1
```

#### レスポンス
```json
{
  "id": 1,
  "title": "タイトル",
  "content": "内容"
}
```

## Todo検索

タイトルや内容でTodoを検索する

### リクエスト
* URL
    * /api/todos?title={title}&content={contnet}&limit={limit}
* メソッド
    * GET

#### クエリパラメータ

| name | required | default | description |
| ---- | ---------| ------- | ----------- |
| title | false | empty | 検索したいタイトル文字列 |
| content | false | empty | 検索したい内容文字列 |
| limit | false | 10 | 結果セットの上限数 |

`title` と `content` を両方指定した場合は `AND` 検索となります

### レスポンス
#### ステータス
| code | description |
| ---- | ----- |
| 200 | 取得成功 |
| 500 | その他サーバエラー |

#### ヘッダ
| key | value |
| --- | ----- |
| Content-Type | application/json |

#### ペイロード

| key | type | required | description |
| --- | ---- | -------- | ----------- |
| todos | array of [todo](#todo) | true | todoオブジェクトのリスト |

##### todo
| key | type | required | description |
| --- | ---- | -------- | ----------- |
| id | number | true | Todo Id |
| title | string | true | Todoタイトル |
| content | string | true | Todo内容 |

### Example
#### リクエスト
```bash
curl --request GET --url 'http://{host}/api/todos?limit=1&content=%E5%86%85%E5%AE%B9&title=%E3%82%BF%E3%82%A4%E3%83%88%E3%83%AB'
```

#### レスポンス
```json
{
  "todos": [
    {
      "id": 1,
      "title": "タイトル",
      "content": "内容"
    }
  ]
}
```

## Todo削除

指定IdのTodoを削除する

### リクエスト
* URL
    * /api/todos/{id}
* メソッド
    * DELETE

#### URIパラメータ
| name | description |
| ---- | ----------- |
| id | 削除したいTodoのId |

### レスポンス
#### ステータス
| code | description |
| ---- | ----- |
| 204 | 削除成功 |
| 404 | 削除対象のTodoが存在しない |
| 500 | その他サーバエラー |

### Example
#### リクエスト
```bash
curl --request DELETE --url http://{host}/api/todos/1
```

#### レスポンス
`<none>`
