专门为Kubernetes用户制作的Transformer，对于收集的Kubernetes用户，其日志路径信息就带有包括`k8s_pod_name`,`k8s_namespace`,`k8s_container_name`,`k8s_container_id`在内的信息，所以logkit通过收集到Kubernetes日志的路径，获取这些标签。

在[File Reader](https://github.com/qiniu/logkit/wiki/File-Reader)的配置中，`datasource_tag` 这个选项会记录文件路径，如果是通过网页配置的，logkit默认会开启这个选项，并记录为 `datasource`字段。然后只需要按如下配置即可。

## 实例配置

```
{
	"type":"k8stag",
	"sourcefilefield":"datasource"
}
```

