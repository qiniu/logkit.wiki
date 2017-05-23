Inner SQL Parser 是为MySQL以及MSSQL两个reader提供的数据解析方式，选择了mysql 或者 mssql作为数据源后，必须选择`_sql`(Inner SQL Parser)模式。

Inner SQL Parser 典型配置如下

```
    "parser":{
        "name":"innermql",
        "type":"_sql",
        "labels":"machine nb110,team pandora",
        "inner_sql_schema":"field1 long,field2 float,field3 date,field"
    },
```

* `type` 必须填写 "_sql"
* `labels` 填一些额外的标签信息，同样逗号分隔，每个部分由空格隔开，左边是标签的key，右边是value。
* `inner_sql_schema` 按顺序填写sql那边传来的数组对应的字段名和类型，顺序不能错，类型不能填错,仅限`long`,`string`,`date`,`float`，类型不写则默认是`string`。sql读到的都是string, parser这边进行类型转换。