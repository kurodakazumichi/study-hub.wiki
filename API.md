# Category

## 削除

| title | value |
| - | - |
| URL | /api/categories/{id} |
| Method | delete |

### Request

```
{
  "name": "string"
}
```

### Validation

- {id}に該当するカテゴリが存在しない
- `name`が空、または255文字を超える。

### Response

- 404
- 422
- 200