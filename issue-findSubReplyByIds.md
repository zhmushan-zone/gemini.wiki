```
POST /api/issues/reply/subreply/ids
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
    "id": "id",
    "from": "userId",
    "to": "userId",
    "content": "content",
    "updateAt": "2018-08-17",
    "createAt": "2018-08-17"
  }]
}
```