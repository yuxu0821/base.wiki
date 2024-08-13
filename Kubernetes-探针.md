
# 探针检测方法

## 1. Http

kubelet 将 HTTP GET 请求发送到 endpoint，并检查 2xx 或 3xx 响应。我们可以重复使用现有的 HTTP endpoint 或设置轻量级 HTTP 服务器以进行探测（例如，具有 `/healthz` endpoint 的 Express server）。HTTP 探针包含其他额外参数：

```yaml
livenessProbe:
  failureThreshold: 3
  httpGet:
    path: /xxx/health
    port: http
  initialDelaySeconds: 60
  periodSeconds: 10
  successThreshold: 1
  timeoutSeconds: 5
```

这种方法适用于对外提供HTTP服务的service，因为其有HTTP的API，且暴露了对应的端口。

## 2. TCP

如果仅需要检查是否可以建立 TCP 连接，则可以指定 TCP 探针。如果建立 TCP 连接，则将 Pod 标记为运行状况良好。对于不适合使用 HTTP 探针的 gRPC或FTP 服务器，TCP 探针可能会有用。

```yaml
readinessProbe:
  tcpSocket:
    port: 20
```

## 3. Command

可以将探针配置为运行 shell 命令。如果命令返回的退出代码为 0，则检查通过，否则 Pod 将被标记为不健康。如果不希望公开 HTTP 服务器与端口，或者希望通过命令检查初始化步骤（例如，检查是否已创建配置文件、运行 CLI 命令），这种类型的探针会很有用。下面介绍一个实际的例子：

```sh
#!/bin/sh
death_interval=300
if test $# -gt 0; then
  death_interval=$1
fi
pretime=$(head -n 1 /var/log/healthy)
now=$(date +%s)
interval=$(expr ${now} - ${pretime})
if test ${interval} -lt ${death_interval}; then
  exit 0
else
  exit 1
fi
```

在实际的生产中，我们有的服务是没有只是一个内部服务，不会对外提供HTTP服务和端口，这个时候，可以往文件里面写入时间戳，有一个线程会频繁更新，探针脚本就会去取时间戳，如果这个时间戳和当前时间戳大于3秒，则认为服务异常，返回0退出。