```
POST /api/articles
```

header
```
{
  "token": "token"
}
```

参数
```
{
  "title": "title",
  "coverImg": "coverImg",
  "type": [0, 1, 2],
  "content": "content"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": {
    "id": "id",
    "title": "title",
    "coverImg": "coverImg",
    "content": "content",
    "type": [0, 1, 2],
    "authorId": "authorId"
  }
}
```
