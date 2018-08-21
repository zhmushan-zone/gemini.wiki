```
POST /api/issues/reply/ids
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
    ...reply,
    "authorUsername": "authorUsername",
    "authorAvatar": "authorAvatar"
  }]
}
```