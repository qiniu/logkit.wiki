用于去掉某个字段的Transformer

可以在Parser后使用，去除数据中key指定的字段。

配置如下：

```
{
		"type":"discard",
		"key":"DiscardFieldKey"
}
```

discard transformer的应用场景就在于，当你的数据解析完后，有一些字段是不需要的，就可以用来做反选，去掉这些字段，节省传输和存储成本。

一份带有discard Transformer的完整配置类似如下：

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
			"type":"discard",
		        "key":"DiscardFieldKey"
		}],
		"senders":[{
			"name":"file_sender",
			"sender_type":"file",
			"file_send_path":"./test2/test2_csv_file.txt"
		}]
}
```