```
POST /api/articles/comment/ids
```

参数
```
["id"]
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": [{
    ...comment,
    "authorUsername": "authorUsername",
    "authorAvatar": "authorAvatar"
  }]
}
```