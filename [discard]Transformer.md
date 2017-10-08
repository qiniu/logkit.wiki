用于去掉某个字段的Transformer

可以在Parser后使用，去除数据中key指定的字段。

配置如下：

```
{
		"type":"discard",
		"key":"DiscardFieldKey"
}
```


一份带有discard Transformer的完整配置类似如下：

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