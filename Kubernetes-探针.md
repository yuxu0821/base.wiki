# Kubernetes 探针类型

在 Kubernetes 中，探针（Probe）用于检测容器的健康状态和就绪状态。主要有三种类型的探针：

1. **Liveness Probe**（存活探针）
2. **Readiness Probe**（就绪探针）
3. **Startup Probe**（启动探针）

## 1. Liveness Probe（存活探针）

**Liveness Probe** 用于检测容器是否处于健康状态。如果探针失败，Kubernetes 会杀死容器并根据策略重启它。有助于修复由于应用程序内部错误导致的容器死锁或崩溃等问题。影响的是单个容器，如果检查失败，将杀死容器。

### 示例配置：

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
  timeoutSeconds: 1
  failureThreshold: 3
```

## 2. Readiness Probe（就绪探针）

**Readiness Probe** 用于检测容器是否已经准备好接受流量。如果探针失败，Kubernetes 会从服务的端点列表中移除该容器，直到探针成功。这通常用于在应用程序初始化完成之前阻止流量进入。影响的是整个pod，即如果pod中有多个容器，只要有一个容器的readiness探针诊断失败，那么整个pod都会处于unready状态。

### 示例配置：

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
  timeoutSeconds: 1
  failureThreshold: 3
  successThreshold: 1
```

## 3. Startup Probe（启动探针）

**Startup Probe** 用于检测容器应用程序是否已成功启动。对于启动时间较长的应用程序，可以使用启动探针来替代存活探针和就绪探针。在启动探针完成之前，其他探针不会运行。

### 示例配置：

```yaml
startupProbe:
  httpGet:
    path: /startup
    port: 8080
  initialDelaySeconds: 0
  periodSeconds: 10
  timeoutSeconds: 1
  failureThreshold: 30
```

## 探针的配置参数

- `initialDelaySeconds`：探针首次执行前的延迟时间。
- `periodSeconds`：探针执行的间隔时间。
- `timeoutSeconds`：探针的超时时间。
- `failureThreshold`：探针失败的次数，如果超过这个次数，Kubernetes 将认为容器不健康。
- `successThreshold`：探针成功的次数，如果超过这个次数，Kubernetes 将认为容器健康（主要用于 Readiness Probe）。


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