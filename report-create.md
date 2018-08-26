```
POST /api/reports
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
  "srcId": "srcId",
  "type": 0,
  "msg": "msg",
  "reason": 0
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": report
}
```