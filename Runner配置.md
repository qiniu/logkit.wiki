在logkit主配置文件中，通过`confs_path`字段配置多个文件夹，文件夹中存放的则是具体的Runner的配置文件，Runner的配置文件以`.conf`结尾。

## Runner配置字段说明：

1. `name` 用来标识runner的名字。用来记录日志。
1. `batch_len` 可选，每读取多少行作为一个batch，进行解析和发送。默认无限制
1. `batch_size` 可选，每读取多少数据作为一个batch，单位为byte。默认2097152（2MB:`2*1024*1024`）
1. `batch_interval` 可选，每读取多长时间作为一个batch，无论batch达到多少都直接进行解析和发送。默认60秒
1. `batch_try_times` 可选，每个batch最多尝试发送多少次，如果仍然发送失败，则抛弃该数据。默认永远不抛弃数据始终重试
1. `reader` 格式为`map[string]string`的配置，详细配置见[wiki`readers`部分](https://github.com/qiniu/logkit/wiki/Readers)。
1. `parser` 格式为`map[string]string`的配置，用来配置日志解析方式，详细配置见[wiki`parsers`部分](https://github.com/qiniu/logkit/wiki/Parsers)。
1. `senders` 格式为`map[string]string`组成的数组，用来配置日志发送的策略，详细配置见[wiki`senders`部分](https://github.com/qiniu/logkit/wiki/Senders)。
1. `cleaner`  格式为`map[string]string`组成的数组，用来配置日志的删除策略，详细配置见[wiki`cleaner`部分](https://github.com/qiniu/logkit/wiki/Cleaner)。

## 注意

* `batch_size` 这项配置**极端重要**。如果读取单条日志已经超过batch 大小，logkit 会认为这条日志无法发送，**会直接丢弃该日志**。请用户务必重视，在打印日志的时候避免单条日志过长，请避免日志出现大量重复无用的信息。

## 典型的Runner配置如下。

```
{
    "name":"csv_logkit_runner",
    "batch_len": 1000,
    "batch_size": 2097152,
    "batch_interval": 300, 
    "batch_try_times": 3,
    "mutiline":false,
    "reader":{
        "log_path":"/home/user/app/log/dir/",
        "meta_path":"./metapath",
        "donefile_retention":"7",
        "read_from":"newest",
        "mode":"dir",
        "ignore_hidden":"true",
        "ignore_file_suffix":".pid, .swp",
        "valid_file_pattern":"qiniulog-*.log" // 可不选，默认为 "*"
    },
     "cleaner":{
        "delete_enable":"true",
        "delete_interval":"10",
        "reserve_file_number":"10",
        "reserve_file_size":"10240"
    },
    "parser":{
        "name":"csv_parser",
        "type":"csv",
        "csv_schema":"logtype string, service string, timestamp long, method string, path string , reqheader string, bucket string, httpcode long, respheader string, unkown1 string, unkown2 long, unkown3 long, unkown4 string, machine string"
    },
    "senders":[{
        "name":"req_io.pandora.sender",
        "sender_type":"pandora",
        "fault_tolerant":"false",
        "pandora_ak":"your_ak",
        "pandora_sk":"your_sk",
        "pandora_host":"https://pipeline.qiniu.com",
        "pandora_repo_name":"repo_req_io",
        "pandora_region":"nb",
        "pandora_schema":"logtype pandora_field1,service,timestamp pandora_field3"
}]
}
```

