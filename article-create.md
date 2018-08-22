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
  "content": "content",
  "category": 0
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": article
}
```
