rename Transformer 用于字段重命名，在Parser后使用。

将 `key` 参数指定的字段名重命名为 `new_key_name` 参数指定的名称

**配置如下**：


```
{
	"type":"rename",
	"key":"old_key_name"
        "new_key_name":"new_key_name"
}
```

* `key` 字段支持多级嵌套，多级间用`.`符号连接，如`abc.xyz`，表示 data["abc"]["xyz"]中的数据，重命名后会删除该字段，并将数据赋予到新的字段名称。
* `new_key_name` 字段支持多级嵌套，多级间用`.`符号连接，如`abc1.xyz1`，表示 data["abc1"]["xyz1"]中的数据。