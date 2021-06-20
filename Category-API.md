# 新規

| title | value |
| - | - |
| URL | /api/categories |
| Method | post |

## Request

```
{
  "name": "category_name"
}
```

## Validation

### カテゴリ名

- 必須
- 最大255文字

## Response

- 201
- 422
- 500

# 編集

| title | value |
| - | - |
| URL | /api/categories/{id} |
| Method | put |

## Request

```
{
  "name": "category_name"
}
```

## Validation

### カテゴリ名

- 必須
- 最大255文字

## Response

- 200
- 404
- 422
- 500

# 削除

| title | value |
| - | - |
| URL | /api/categories/{id} |
| Method | delete |

## Request

```
{}
```

## Validation

- `id`に該当するカテゴリが存在しない = 404
- カテゴリに紐づくデータが存在する場合は削除不可 = 422

## Response

- 200
- 404
- 422
- 500

# 並び替え

| title | value |
| - | - |
| URL | /api/categories/sort |
| Method | put|

## Request

```
{
  "from_id": "category_id",
  "to_id": "category_id"
}
```

## Validation

- from_idに該当するカテゴリが存在すること
- to_idに該当するカテゴリが存在すること

## Response

- 200
- 404
- 500
