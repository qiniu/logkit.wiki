File Sender 

## 典型配置

```
{
        "name":"file_sender",
        "sender_type":"file",
        "fault_tolerant":"false",
        "file_send_path":"./a.txt"
}
```

`file_send_path` 发送文件路径，会将数据按照行，使用json格式写入本地文件。

## 使用场景

1. 在做测试时使用该模式，发送到本地磁盘，查看发送情况
1. 部署虚拟文件系统，挂载volume，使用HDFS等