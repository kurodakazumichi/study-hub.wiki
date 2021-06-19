# Category

## 削除

| title | value |
| - | - |
| URL | /api/categories/{id} |
| Method | delete |

### Request

```
{}
```

### Validation

- `id`に該当するカテゴリが存在しない = 404
- カテゴリに紐づくデータが存在する場合は削除不可 = 422

### Response

- 200
- 404
- 422
- 500
