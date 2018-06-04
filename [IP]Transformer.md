只能在parser后使用，对ip进行数据的扩展，扩展出如下字段：

* "Region"： 区域信息
* "City"：城市信息
* "Country"：国家信息
* "Isp"：运营商信息


**配置如下**:

```
{
		"type":"IP",
		"stage":"after_parser",
		"key":"MyIpFieldKey",
                "key_as_prefix":false,
		"data_path":"your/path/to/ip.dat(x)"
}
```

其中 data_path 填写你拥有的ip数据库文件路径，可以在 ipip.net 下载，也可以使用logkit 源码包中的ip数据库

* dat格式:（ https://raw.githubusercontent.com/qiniu/logkit/master/transforms/ip/test_data/17monipdb.dat ）

* datx格式: ( https://raw.githubusercontent.com/qiniu/logkit/master/transforms/ip/test_data/17monipdb.datx )

* `key` 字段支持多级嵌套，多级间用`.`符号连接，如`abc.xyz`，表示 data["abc"]["xyz"]中的数据。
* `key_as_prefix` bool类型，为true则强制把key作为新扩展的字段前缀