Discard Sender 是将解析后的数据扔掉的发送器，不发送到任何地方。

## 典型配置

```
{
        "name":"discard_sender",
        "sender_type":"discard"
}
```

* discard sender 不发送给任何一个sender，但是为了使用cleaner的功能，将整个逻辑走完。纯粹使用logkit进行日志的删除。

## 使用场景

希望走完整个发送流程，通过Logkit Cleaner删除日志的用户，可以使用Discard Sender。