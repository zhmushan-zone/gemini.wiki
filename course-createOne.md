```
POST /api/course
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
  "title": "title",
  "coverImg": "coverImg",
  "direction": "direction",
  "type": [0, 1, 2],
  "difficulty": 0,
  "price": 10,
  "section": [{text: "text"}]
}
```

返回
```
{
  "code": 1,
  "msg": "成功",
  "data": {}
}
```