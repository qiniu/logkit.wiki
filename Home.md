Logkit快速开始
======

简介
------

Logkit是[Pandora](https://pandora-docs.qiniu.com)开源的一个通用的日志收集工具，可以将不同数据源的数据方便的发送到Pandora进行数据分析，除了基本的数据发送功能，Logkit还有容错、并发、监控、删除等功能。

下载
-----

请移步至[Download页面](https://github.com/qiniu/logkit/wiki/Download)

收集数据 支持的数据源
------

* [File Reader](https://github.com/qiniu/logkit/wiki/File-Reader): 读取文件中的日志数据，包括csv格式的文件，kafka-rest日志文件，nginx日志文件等,并支持以grok的方式解析日志。
* [Elasticsearch Reader](https://github.com/qiniu/logkit/wiki/ElasticSearch-Reader): 读取ElasticSearch中的数据。
* [MongoDB Reader](https://github.com/qiniu/logkit/wiki/MongoDB-Reader): 读取MongoDB中的数据。
* [MySQL Reader](https://github.com/qiniu/logkit/wiki/MySQL-Reader): 读取MySQL中的数据。
* [MicroSoft SQL Server Reader](https://github.com/qiniu/logkit/wiki/MicroSoft-SQL-Server-Reader): 读取Microsoft SQL Server中的数据。
* [Kafka Reader](https://github.com/qiniu/logkit/wiki/Kafka-Reader): 读取Kafka中的数据。
* [Redis Reader](https://github.com/qiniu/logkit/wiki/Redis-Reader): 读取Redis中的数据。

发送数据 支持的发送服务端
------

1. [Pandora Sender](https://github.com/qiniu/logkit/wiki/Pandora-Sender): 发送到Pandora(七牛大数据处理平台)。
1. [Elasticsearch Sender](https://github.com/qiniu/logkit/wiki/ElasticSearch-Sender): 发送到ElasticSearch。
1. [File Sender](https://github.com/qiniu/logkit/wiki/File-Sender): 发送到本地文件。
1. [InfluxDB Sender](https://github.com/qiniu/logkit/wiki/InfluxDB-Sender): 发送到InfluxDB。
1. [MongoDB Accumulate Sender](https://github.com/qiniu/logkit/wiki/Mongodb-Accumulate-Sender): 聚合后发送到MongoDB。

典型使用场景
-----

1. 收集业务日志(包括nginx等基础组件日志)至Pandora进行大数据分析
1. 将MongoDB/MySQL/MSSQL/ElasticSearch/Kafka中的数据导入Pandora进行大数据分析


工作方式
-----
Logkit本身支持多种数据源，并且可以同时发送多个数据源的数据到Pandora，每个数据源对应一个逻辑上的runner，一个runner负责一个数据源的数据推送，工作原理如下图所示


![Logkit 工作原理图](http://op26gaeek.bkt.clouddn.com/alltech.png)

使用方式
------

1. 下载&解压logkit工具

**Linux 版本**

```
wget http://op26gaeek.bkt.clouddn.com/logkit.tar.gz && tar xvf logkit.tar.gz && cd _package_linux64/
```

**MacOS 版本**

```
wget http://op26gaeek.bkt.clouddn.com/logkit_mac.tar.gz && tar xvf logkit_mac.tar.gz && cd _package_mac/
```

2. 修改runner的配置，以解析 nginx 日志为例

```
打开 confs/nginx.conf
```

按照图示进行修改
![需要修改的字段](https://raw.githubusercontent.com/qiniu/logkit/develop/resources/democonfig.png)

3. 启动logkit工具

```
./logkit -f logkit.conf
```

logkit.conf是logkit工具本身的配置文件，主要用于指定logkit运行时需要的资源和各个runner配置文件的具体路径。

1. `max_procs` logkit运行过程中最多用到多少个核
2. `debug_level` 日志输出级别，0为debug，数字越高级别越高
3. `confs_path` 必填项，监听Runner配置文件夹，是一个列表，列表中的每一项都是一个监听的配置文件文件夹路径。**文件夹路径若为相对路径，则根据运行logkit路径为基础路径寻找相对路径**，如果每一项中文件夹下配置发生增加、减少或者变更，会根据配置创建相应的runner，每个conf文件是一个runner，可以使用表达式来监听文件夹。当符合表达式的文件夹增加或减少时，每隔十秒能检测出变动。

典型的配置如下：
```
{
    "max_procs": 8,
    "debug_level": 1,
    "confs_path": ["/your/path/to/confs"]
}
```
上面的配置指定了一个runner的配置文件夹，这个配置文件夹下面每个以.conf结尾的文件就代表了一个运行的runner，也就代表了一个logkit正在运行的推送数据的线程。


配置详解
------

典型的 csv Runner配置如下。

```
{
    "name":"csv_runner", # 用来标识runner的名字,用以在logkit中区分不同runner的日志
    "reader":{
        "mode":"dir", # 是读取方式，支持`dir`和`file`两种
        "log_path":"/home/user/app/log/dir/", # 需要收集的日志的文件（夹）路径
        "meta_path":"./metapath", # 是reader的读取offset的记录路径，必须是文件夹
    },
    "parser":{
        "name":"csv_parser", # parser的名字，用以在logkit中区分不同的parser
        "type":"csv",
        "csv_schema":"timestamp long, method string, path string, httpcode long" # 按照逗号分隔的字符串，每个部分格式按照`字段名 字段类型`构成，字段类型现在支持`string`, `long`, `jsonmap`, `float`
    },
    "senders":[{ # senders是
        "name":"pandora_sender",
        "sender_type":"pandora", # 如果数据要发送到Pandora，那么必须写pandora
        "pandora_ak":"your_ak", # 账号的ak
        "pandora_sk":"your_sk", # 账号的sk
        "pandora_host":"https://pipeline.qiniu.com",
        "pandora_repo_name":"your_repo_name", # 账号的repo name
        "pandora_region":"nb",
        "pandora_schema":"" # 留空表示将parse出来的字段全数发到pandora
}]
}
```

对于csv文件的上传，只需要修改上述配置文件的`log_path`,`csv_schema`,`pandora_ak`,`pandora_sk`,`pandora_repo_name`就完成了一个基本的上传csv文件的logkit配置。

