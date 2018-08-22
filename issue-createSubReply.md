```
POST /api/issues/reply/:id/subreply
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
  "content": "content",
  "to": "userId"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data":{
    ...subReply,
    "fromUsername": "fromUsername",
    "fromAvatar": "fromAvatar",
    "toUsername": "toUsername",
    "toAvatar": "toAvatar"
  }
}
```