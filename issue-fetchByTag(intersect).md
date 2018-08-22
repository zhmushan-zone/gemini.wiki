```
POST /api/issues/fetch/by-tag/intersect
```

参数
```
{
  "tags": [0]
}
```

返回
```
{
  "code": 1,
  "msg": "SUCCESS",
  "data": [{
    ...issue
  }]
}
```