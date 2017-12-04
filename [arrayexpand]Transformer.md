## 作用

该 transformer 可以解析数组类型，并将其转化为键值对填充到原数据中.

## 作用时间

在 Parser 后使用，针对指定的字段做数组展开操作

## 配置

```
{
    "type":"arrayexpand",
    "key":"arrayExpandFieldKey",
}
```

## 配置说明

* `key` 指定要解析的数据所在字段名称，支持多级嵌套，多级间用`.`符号连接，如`abc.xyz`，表示 data["abc"]["xyz"]中的数据。


## 完整配置说明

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
        "type":"arrayexpand",
        "key":"arrayfield"
    }],
    "senders":[{
        "name":"file_sender",
        "sender_type":"file",
        "file_send_path":"./test2/test2_csv_file.txt"
    }]
}
```

## 数据变换示例

例如， parser 解析后的数据为:

```
{
    "field1": "aaaa",
    "field2": "bbbb",
    "arrayfield": ["a", 1, 3.0, "d", "e"]
}
```

经过 arrayexpand 后的数据将变为:

```
{
    "field1": "aaaa",
    "field2": "bbbb",
    "arrayfield": ["a", 1, 3.0, "d", "e"],
    "arrayfield0": "a",
    "arrayfield1": 1,
    "arrayfield2": 3.0,
    "arrayfield3": "d",
    "arrayfield4": "e"
}
```

### 注意事项

* 若 arrayexpand 解析生成的字段与数据中原有字段冲突，则会再加一个数字位进行重命名。
    例如:

    ```
    {
        "field1": "aaaa",
        "field2": "bbbb",
        "arrayfield3": "xxx",
        "arrayfield": ["a", "b", "c", "d", "e"]
    }
    ```

    经过 arrayexpand 后的数据将变为:

    ```
    {
        "field1": "aaaa",
        "field2": "bbbb",
        "arrayfield3": "xxx",
        "arrayfield": ["a", "b", "c", "d", "e"]
        "arrayfield0": "a",
        "arrayfield1": "b",
        "arrayfield2": "c",
        "arrayfield3_0": "b",
        "arrayfield4": "e"
    }
    ```