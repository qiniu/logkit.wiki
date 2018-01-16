## 作用

该transformer可以解析json类型数据。

## 作用时间

在Parser后使用，针对key指定的json字段进行解析，解析成json的interface类型赋予指定的字段。

## 配置

```
{
  "type":"json",
  "key":"myOldKey",
  "new":"myNewKey",
}
```

## 配置说明

- `key`指定要解析的json数据所在的字段，支持多级嵌套，多级间用*.* 符号连接，表示data["abc"]["xyz"\] 中的数据。
- `new`指定要解析json数据字段的新字段，可以指定为新字段。如果指定新的字段跟`key`字段名称相同或者不指定新字段，则相当于替换原始字段。

## 完整配置示例

```
{
    "name":"test2.csv",
    "reader":{
        "log_path":"./tests/logdir",
        "mode":"dir"
    },
    "parser":{
        "name":"jsonps",
        "type":"json"
    },
    "transforms":[{
        "type":"json",
        "key":"myOldKey",
        "new":"myNewKey"
    }],
    "senders":[{
        "name":"file_sender",
        "sender_type":"file",
        "file_send_path":"./test2/test2_csv_file.txt"
    }]
}
```



## 数据变换示例

例如， parser 解析后的数据为:

~~~~
{
    "field1": "aaaa",
    "field2": "bbbb",
    "myOldKey": "{"uid":123,"name":"tom","age":10}"
}
~~~~

经过json变换后的数据将变为:

~~~~
{
    "field1": "aaaa",
    "field2": "bbbb",
    "myOldKey": "{\"uid\":123,\"name\":\"tom\",\"age\":10}"
    "myNewKey": {"uid":123,"name":"tom","age":10}
}
~~~~





