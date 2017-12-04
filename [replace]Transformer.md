可以在Parser前使用，也可以在Parser后使用，用stage字段区别。

在parser前使用表示对reader获得的数据整体做字符串替换；在parser后使用则针对`key`指定的字段做字符串替换。

**配置如下**：


```
{
		"type":"replace",
		"stage":"before_parser",
		"key":"MyReplaceFieldKey",
		"old":"myOldString",
		"new":"myNewString",
                "regex":false,
}
```

* `key` 字段支持多级嵌套，多级间用`.`符号连接，如`abc.xyz`，表示 data["abc"]["xyz"]中的数据。
* replace Transformer支持正则表达式，当 regex 标志位为 `true` 时，把 `old` 字段对应的字符串当作正则表达式处理。