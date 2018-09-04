## 在社区版的基础上，我们开发了体验更好，功能更全的[专业版(logkit-pro)]((https://developer.qiniu.com/insight/manual/4738/logkit-pro-induction))，欢迎大家[安装](https://developer.qiniu.com/insight/manual/4682/logkit-pro-install)体验，官网地址：https://logkit-pro.qiniu.com/

# Logkit version  v1.5.3

# Windows 版本 logkit下载

[windows 64位版本下载](https://pandora-dl.qiniu.com/logkit_windows_v1.5.3.zip)

[windows 32位版本下载](https://pandora-dl.qiniu.com/logkit_windows32_v1.5.3.zip)


# Linux Ubuntu/Debian 版本下载

[linux 64位版本下载](https://pandora-dl.qiniu.com/logkit_v1.5.3.tar.gz)

[linux 32位版本下载](https://pandora-dl.qiniu.com/logkit_linux32_v1.5.3.tar.gz)

# Linux Centos/Redhat 版本下载

[linux 64位版本下载](https://pandora-dl.qiniu.com/logkit_centos_v1.5.3.tar.gz)

# MacOS 版本下载

[MacOS 版本下载](https://pandora-dl.qiniu.com/logkit_mac_v1.5.3.tar.gz)

# Docker 镜像版本下载

```
docker pull wonderflow/logkit:v1.5.3
docker run -d -p 3000:3000 -v /local/logkit/dataconf:/app/confs -v /local/log/path:/logs/path logkit:<version>
```

镜像中，logkit读取`/app/confs`下的配置文件，所以可以通过挂载目录的形式，将本地的logkit配置目录`/local/logkit/dataconf`挂载到镜像里面。

需要注意的是，镜像中的logkit收集 `/logs`目录下的日志，需要把本地的日志目录也挂载到镜像里面去才能启动，比如本地的日志目录为`/local/log/path`, 挂载到镜像中的`/logs/path`目录，那么`/local/logkit/dataconf`目录下的配置文件填写的日志路径必须是`/logs/path`。

# logkit on Kubernetes

您可以通过如下命令获取部署到Kubernetes的配置文件。

```
curl -L -O https://raw.githubusercontent.com/qiniu/logkit/develop/deploy/logkit_on_k8s.yaml
```

默认情况下，我们的配置文件会使用 `kube-system` 这个 Kubernetes 的 namespace ，所有的部署仅针对该 namespace 生效。如果你想要使用别的 namespace ，只需要修改配置文件的 namespace 部分，将之改为你的 namespace 名称。

运行这份默认的配置文件之前，只需要修改2个基本参数：
 
``` 
 - name: QINIU_ACCESS_KEY
   value: change_me_to_your_qiniu_access_key
 - name: QINIU_SECRET_KEY
   value: change_me_to_your_qiniu_secret_key
```

将 `change_me_to_your_qiniu_access_key` 改为您七牛账号的 AK(access_key) ，将 `change_me_to_your_qiniu_secret_key` 改为您七牛账号的SK(secret_key)。

执行 Kubernetes 命令，启动：

```
kubectl create -f logkit_on_k8s.yaml
```

然后日志就会源源不断流向你的pandora账号啦！
