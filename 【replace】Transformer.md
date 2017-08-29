可以在Parser前使用，也可以在Parser后使用，用stage字段区别。

在parser前使用表示对reader获得的数据整体做字符串替换；在parser后使用则针对`key`指定的字段做字符串替换。

**配置如下**：


```
{
		"type":"replace",
		"stage":"before_parser",
		"key":"MyReplaceFieldKey",
		"old":"myOldString",
		"new":"myNewString"
}
```