```
PUT /api/issues/:id/status/:status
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
  "data": [issue]
}
```