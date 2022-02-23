该文档的目的是帮助用户更好的了解如何使用此项目。

# 配置文件

配置文件可以分为两个部分，第一部分初始化了数据库的连接方式，第二部分描述了需要订阅的事件，相关事件信息可以在 [行星边际 API](http://census.daybreakgames.com/) 中找到。

## 使用 Mysql

```json
{
  "source": "mysql",
  "database": {
    "host": "localhost",
    "port": 3306,
    "database": "hydrogen",
    "user": "root",
    "password": "123.com"
  },
  "service": "wss://push.planetside2.com/streaming?environment=ps2&service-id=s:yinxue",
  "events": [
    "Death",
    "FacilityControl",
    "MetagameEvent"
  ],
  "worlds": ["1", "9", "10", "11", "13", "17", "18", "19", "25", "1000", "1001"],
  "character": "all"
}
```

## 使用 MongodDB

```json
{
  "source": "mongodb",
  "database": {
    "url": "mongodb://localhost:27017",
    "database": "hydrogen"
  },
  "service": "wss://push.planetside2.com/streaming?environment=ps2&service-id=s:yinxue",
  "events": [
    "Death",
    "FacilityControl",
    "MetagameEvent"
  ],
  "worlds": ["1", "9", "10", "11", "13", "17", "18", "19", "25", "1000", "1001"],
  "character": "all"
}
```

对于需要用户名和密码的连接，格式如下：

```
mongodb://[用户名:密码@]连接地址[:端口号]
```

