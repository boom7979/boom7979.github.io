---
title: "Docker 实战笔记：Windows 环境配置、Nginx 挂载与 Compose 编排"
date: 2026-11-13 10:00:00
tags:
  - Docker
  - Nginx
  - Docker Compose
  - 容器化
---

本文记录了在 Windows 环境下配置 Docker Desktop、挂载 Nginx 静态页面，以及使用 Docker Compose 编排 Nginx 和 Redis 容器的实践过程。

## 一、环境安装与配置

### 1. 自定义目录静默安装

为减少 Docker Desktop 程序本身对 C 盘的占用，将其安装到 `E:\Tool\Docker\`。

以**管理员身份打开 CMD**，进入安装包所在目录后执行：

```cmd
start /w "" "Docker Desktop Installer.exe" install --quiet --accept-license --installation-dir=E:\Tool\Docker
```

**踩坑记录：**

- `start /w` 属于 **CMD** 命令，不是 PowerShell 的标准启动语法。
- `start /w` 后的 `""` 是空窗口标题。如果省略，后面的带引号路径可能被误当成窗口标题。
- `--installation-dir` 控制的是 **Docker Desktop 程序安装位置**，不等于镜像和容器数据的保存位置。

若使用**管理员 PowerShell**，应改为：

```powershell
Start-Process -FilePath ".\Docker Desktop Installer.exe" -Wait -ArgumentList 'install', '--quiet', '--accept-license', '--installation-dir=E:\Tool\Docker'
```

安装完成后，启动 Docker Desktop，并确认使用 WSL 2 后端。验证命令：

```powershell
docker --version
docker compose version
docker info
```

### 2. 配置镜像加速器

在 Docker Desktop 的 **Settings → Docker Engine** 中编辑 Docker Engine 的 JSON 配置。以下保留本次学习中使用的镜像源作为**配置示例**；第三方镜像源的可用性和可信程度可能变化，实际使用时应自行确认。

```json
{
  "builder": {
    "gc": {
      "defaultKeepStorage": "20GB",
      "enabled": true
    }
  },
  "experimental": false,
  "registry-mirrors": [
    "https://docker.m.daocloud.io",
    "https://docker.1panel.live",
    "https://hub.rat.dev"
  ]
}
```

修改后保存并应用配置。

可尝试通过以下命令查看 Docker Engine 当前的镜像仓库配置：

```powershell
docker info
```

### 3. 迁移数据存储位置（WSL 2）

Windows 上的 Docker Desktop 使用 WSL 2 后端时，Linux 容器与镜像数据通常保存在虚拟磁盘文件（`.vhdx`）内，**并不会因为更改程序安装目录而自动迁移**。

在 Docker Desktop 中打开：

**Settings → Resources → Advanced → Disk image location**

将数据位置调整为：

```text
E:\Tool\Docker\wsl
```

按界面提示完成迁移。不要在 Docker 运行期间直接剪切或改名虚拟磁盘文件。

**易混点：**

```powershell
docker info
```

其中显示的：

```text
Docker Root Dir: /var/lib/docker
```

是 **Linux 容器引擎内部** 的路径，不是 Windows 上的真实磁盘路径。应以 Docker Desktop 配置界面显示的位置为准，并检查目标目录中的数据文件。

## 二、容器实战：Nginx 静态页面挂载

### 1. 准备静态页面

在 Windows 中创建：

```text
E:\Tool\nginx_html\index.html
```

例如写入：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <title>Docker Nginx Demo</title>
</head>
<body>
  <h1>Hello Docker Nginx!</h1>
</body>
</html>
```

### 2. 运行 Nginx 容器

在 PowerShell 中执行：

```powershell
docker run -d -p 80:80 -v E:\Tool\nginx_html:/usr/share/nginx/html --name my-nginx nginx
```

参数说明：

| 参数 | 作用 |
| --- | --- |
| `-d` | 在后台运行容器 |
| `-p 80:80` | 将 Windows 主机的 80 端口映射到容器的 80 端口 |
| `-v 本地目录:容器目录` | 将 Windows 文件夹以 Bind Mount 方式挂载到容器 |
| `--name my-nginx` | 指定容器名称 |
| `nginx` | 使用 Nginx 镜像 |

浏览器访问 `http://localhost`，应能看到刚才编写的页面。如果主机 80 端口被占用，可以改成 `-p 8080:80`，然后访问 `http://localhost:8080`。

## 三、容器排错与网络验证

### 1. 精简镜像缺少常用命令

官方 `nginx` 镜像为控制体积，可能没有预装 `ps`、`ping`、`vi` 等命令。执行：

```powershell
docker exec my-nginx ps -ef
```

可能报错：

```text
executable file not found
```

这通常意味着容器内缺少对应的可执行程序，**不代表 Nginx 一定启动失败**。

### 2. 替代验证方法

```powershell
# 在宿主机查看容器进程
docker top my-nginx

# 查看运行状态
docker ps -a

# 查看容器日志
docker logs my-nginx

# 检查 Nginx 配置（镜像内自带 nginx 程序）
docker exec my-nginx nginx -t
```

访问网页可直接从 Windows 主机测试：

```powershell
curl.exe -I http://localhost
```

如需检查容器网络，不要默认每个精简镜像都装有 `curl` 或 `nslookup`。可以使用另一个专门用于诊断的临时容器。

## 四、Docker 网络与 Compose 编排

### 1. 自定义桥接网络与子网

Docker 的默认 `bridge` 网络一般**不提供基于容器名称的自动 DNS 解析**；自定义桥接网络则可以让同一网络中的容器通过容器名通信。

```powershell
# 创建自定义桥接网络
docker network create my-net

# 指定子网和网关
docker network create --driver bridge --subnet=192.168.100.0/24 --gateway=192.168.100.1 my-subnet-net
```

注意：这里的 `192.168.100.0/24` 是示例网段，实际使用时要避免与局域网、VPN 或已有 Docker 网络的地址范围冲突。

常用检查命令：

```powershell
docker network ls
docker network inspect my-net
```

若需让已有容器加入自定义网络：

```powershell
docker network connect my-net my-nginx
```

### 2. Docker Compose 多容器编排

在一个项目目录中准备如下结构：

```text
docker-demo/
├── docker-compose.yml
└── nginx_html/
    └── index.html
```

创建 `docker-compose.yml`：

```yaml
services:
  web:
    image: nginx:latest
    container_name: my-web
    ports:
      - "8080:80"
    volumes:
      - ./nginx_html:/usr/share/nginx/html
    depends_on:
      - redis

  redis:
    image: redis:alpine
    container_name: my-redis
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```

说明：

- `web` 和 `redis` 是 Compose **服务名**，同一 Compose 默认网络中的服务可以通过这些名称互相寻址。
- `./nginx_html` 是相对 Compose 项目目录的主机路径；应确保其下存在 `index.html`。
- `redis_data` 是由 Docker 管理的**命名数据卷**，不同于前面挂载 Windows 文件夹的 Bind Mount。
- `depends_on` 控制启动顺序，**不代表等待 Redis 已经准备好接收请求**。如需等待服务健康，应额外配置 `healthcheck` 和 `condition: service_healthy`。
- 这里的 Nginx 只是提供静态文件，并没有实际连接 Redis；同时启动两个服务主要用于演示编排和网络。

**易混点：** 较新版本的 Docker Compose v2 不必在 YAML 文件顶部声明 `version: "3.8"`，旧的顶层 `version` 字段可能出现过时警告。建议使用 `docker compose`（中间有空格），而不是旧版独立命令 `docker-compose`。

### 3. 启动与验证

在 `docker-compose.yml` 所在目录执行：

```powershell
# 检查 Compose 配置
docker compose config

# 后台启动全部服务
docker compose up -d

# 查看状态和日志
docker compose ps
docker compose logs
```

访问 `http://localhost:8080`，确认 Nginx 页面可访问。

验证 Redis 容器本身是否正常工作：

```powershell
docker compose exec redis redis-cli ping
```

正常应返回：

```text
PONG
```

要进一步验证**容器网络中通过服务名访问 Redis**，先使用 `docker network ls` 找到 Compose 自动生成的默认网络（通常形如 `项目名_default`），再启动临时 Redis 客户端容器：

```powershell
docker run --rm --network 项目名_default redis:alpine redis-cli -h redis ping
```

将 `项目名_default` 替换为实际网络名。返回 `PONG` 说明客户端可以通过服务名 `redis` 找到 Redis 并连接它。

## 五、环境清理最佳实践

### 1. 停止和移除 Compose 服务

```powershell
# 停止并移除 Compose 容器与相关网络；默认保留命名数据卷
docker compose down

# 确认不需要 Redis 数据后，再连同命名数据卷删除
docker compose down -v
```

**特别注意：** `docker compose down -v` 会删除 Compose 声明的命名数据卷；本例中的 Redis 数据卷也会被删除。普通停止服务优先使用 `docker compose down`，不要把 `-v` 当成无风险的常规选项。

### 2. 删除独立创建的容器和网络

```powershell
# 强制停止并删除前面单独运行的 Nginx 容器
docker rm -f my-nginx

# 删除前面单独创建的网络（先断开仍在使用网络的容器）
docker network rm my-net my-subnet-net

# 查看数据卷
docker volume ls
```

`E:\Tool\nginx_html` 是 **Bind Mount 的主机目录**，不是名为 `nginx_html` 的 Docker 数据卷。因此通常不应该执行 `docker volume rm nginx_html` 来清理该目录；应根据实际情况手动管理 Windows 文件夹。

如果曾经创建了独立的命名数据卷，应先通过 `docker volume ls` 核对准确名称，确认不再使用后再删除。

### 3. 清理未使用资源

```powershell
# 查看 Docker 磁盘占用
docker system df

# 清理停止的容器、未使用网络、悬空镜像及部分构建缓存
docker system prune

# 进一步删除未被容器使用的镜像
docker system prune -a
```

执行清理前务必检查资源是否仍需保留；尤其不要随意添加 `--volumes`。

另外，`bridge`、`host`、`none` 是 Docker 自带的默认网络，无需手动清理。

## 六、实践总结

本次实践形成的关键认识有五点：

1. **程序安装目录不等于镜像存储目录。** Windows 上应分别配置 Docker Desktop 安装位置与 WSL 2 磁盘镜像位置。
2. **Windows 和 Linux 路径属于不同环境。** 使用 Bind Mount 时，需要明确宿主机路径与容器路径的对应关系。
3. **精简镜像缺少命令很正常。** 优先使用 `docker top`、`docker logs`、`docker exec`，必要时启动临时诊断容器。
4. **自定义网络和 Compose 服务名是容器互联的基础。** `depends_on` 管理顺序，不自动保证应用已经就绪。
5. **清理命令必须区分容器、镜像和数据卷。** 特别注意 `docker compose down -v` 和 `docker system prune -a` 的影响。
