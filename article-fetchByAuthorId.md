```
GET /api/articles/author/:id
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": [{
    ...article,
    "authorUsername": "authorUsername",
    "authorAvatar": "authorAvatar"
  }]
}
```
