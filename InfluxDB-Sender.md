InfluxDB Sender 是将结构化的数据发送到InfluxDB的发送器

## 典型配置

```
{
        "name":"influxdb_sender",
        "sender_type":"inlfuxdb",
        "fault_tolerant":"false",
        "influxdb_host":"127.0.0.1:8086",
        "influxdb_retention":"oneDay",
        "influxdb_db":"testdb",
        "influxdb_measurement":"test_table",
        "influxdb_tags":"bucket, service",
        "influxdb_fields":"timestamp, logtype, service, method, path",
        "influxdb_timestamp":"timestamp",
        "influxdb_timestamp_precision":"100"
}
```

1. `influxdb_host` influxdb 服务地址
2. `influxdb_db` influxdb 的数据库名
2. `influxdb_retention` influxdb 的retention policy名字，可不填
3. `influxdb_measurement` influxdb 的measurement名字
4. `influxdb_tags` influxdb 的tag 列名,用","逗号分隔，分隔后每一个字符串中间有空格，则认为是起了别名，如"name alias,name2"这样
5. `influxdb_fields` influxdb 的field 列名，同tags
6. `influxdb_timestamp` influxdb 的时间戳列名
7. `influxdb_timestamp_precision` 时间戳列的精度，如果设置100，那么就会在send的时候将`influxdb_timestamp*100`作为nano时间戳发送到influxdb