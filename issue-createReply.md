```
POST /api/issues/:id/reply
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
  "content": "content"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    ...reply,
    "authorUsername": "authorUsername",
    "authorAvatar": "authorAvatar"
  }
}
```