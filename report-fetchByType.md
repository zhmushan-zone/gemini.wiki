```
GET /api/reports/type/:type
```

header
```
{
  "token": "token"
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": { ...report, reporterUsername }
}
```