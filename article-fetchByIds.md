```
POST /api/articles/ids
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
    ...article,
    "authorUsername": "authorUsername",
    "authorAvatar": "authorAvatar"
  }]
}
```
