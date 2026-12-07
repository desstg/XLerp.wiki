<div align="right"><sub>[← 返回目录](Home)</sub></div>

# 二十九、部署到群晖 NAS

## 29.1 为什么用 NAS

- 24 小时开机，服务不会断
- 数据存在 NAS 的硬盘上，有 RAID 保护
- 局域网内所有设备都能访问
- 可以配外网访问（DDNS / 内网穿透）

## 29.2 前置

- 群晖（或任何支持 Docker 的 Linux）
- 装好「Container Manager」（原 Docker 套件）
- 会 SSH 登进去（或会用套件的图形界面）

## 29.3 用 Docker Compose 部署（推荐）

### 第一步：建目录

SSH 登录后：

```bash
mkdir -p /volume1/docker/xlerp/data
cd /volume1/docker/xlerp
```

### 第二步：写 docker-compose.yml

```yaml
services:
  xlerp:
    image: desstg/xlerp:latest
    container_name: xlerp
    restart: unless-stopped
    ports:
      - "8686:8686"
    volumes:
      - ./data:/data
    environment:
      - XERP_ADMIN_PASSWORD=你的管理员密码
```

几个关键点：

| 项 | 说明 |
|---|---|
| `image` | 用 `latest` 或指定版本号（推荐指定，比如 `2.23.0`） |
| `container_name` | 容器名，日志/操作时用 |
| `restart` | `unless-stopped` 保证崩溃自动重启 |
| `ports` | 左边是宿主机端口，可以改成别的（比如 `18686:8686`） |
| `volumes` | `./data` 映射到容器 `/data`，**数据在这里** |
| `XERP_ADMIN_PASSWORD` | 首次启动的管理员密码 |

### 第三步：启动

```bash
docker compose up -d
docker compose logs --tail 30
```

看到这些就成功了：

```
已创建默认管理员账号 admin / 你的密码
XLerp 服务端 v2.23.0 已启动
数据目录：/data
访问地址：http://192.168.1.x:8686
```

### 第四步：访问

浏览器打开 `http://NAS的IP:8686`，用 `admin` 登录。

## 29.4 升级

```bash
cd /volume1/docker/xlerp
docker compose pull
docker compose up -d
```

只改镜像不动数据。**升级前建议先备份**（见 [三十](30-数据备份与恢复)）。

### 指定版本升级

```yaml
image: desstg/xlerp:2.23.0
```

改完 `docker compose up -d`。

## 29.5 数据存哪

容器内 `/data`，映射到宿主机 `/volume1/docker/xlerp/data`。

里面有：

```
data/
  erp.db              ← 主数据库（SQLite）
  erp.db-wal          ← 事务日志
  erp.db-shm
  logs/
    desktop.log       ← 运行日志
```

**`erp.db` 就是你的全部数据**，拷走这个文件就是完整备份。

## 29.6 镜像下载失败怎么办

群晖拉 Docker Hub 有时会报：

```
Get "https://registry-1.docker.io/v2/...": EOF
```

原因通常是网络问题。

### 方案 A：配镜像加速

Container Manager → 注册表 → 设置 → 添加镜像站。

### 方案 B：用发布页的 tar 包

GitHub Release 里有两个离线镜像包：

```
xlerp-2.23.0-docker-amd64.tar.gz     （x86 群晖）
xlerp-2.23.0-docker-arm64.tar.gz     （ARM 群晖）
```

下载后 SSH 导入：

```bash
gunzip -c xlerp-2.23.0-docker-amd64.tar.gz | docker load
docker images | grep xlerp
```

然后 `docker compose up -d` 就能用本地镜像了。

### 方案 C：从别的机器导

```bash
# 有网的机器
docker pull desstg/xlerp:2.23.0
docker save desstg/xlerp:2.23.0 | gzip > xlerp.tar.gz

# 传到 NAS 后
docker load < xlerp.tar.gz
```

## 29.7 外网访问

**警告：XLerp 没有内置 HTTPS 和账号锁定，直接暴露公网有风险。**

推荐做法：

| 方案 | 说明 |
|---|---|
| **VPN**（最安全） | 群晖自带的 VPN Server，先连 VPN 再用 |
| **Tailscale / ZeroTier** | 组虚拟局域网，不用改路由器 |
| **Cloudflare Tunnel** | 有 HTTPS，但要配 Access 策略 |
| **反向代理 + HTTPS** | 群晖自带反向代理，配合 Let's Encrypt |

**不要**直接把 8686 端口映射到公网。

## 29.8 用套件界面部署

不想用命令行的：

1. Container Manager → 项目 → 新增
2. 路径选 `/volume1/docker/xlerp`
3. 来源选「创建 docker-compose.yml」
4. 粘贴上面的 yml
5. 下一步 → 完成

## 29.9 备份 NAS 的数据

三种方式：

**方式 A：应用内备份**

WebDAV 或「设置 → 备份 → 导出」，导出 json 文件。

**方式 B：直接拷 `erp.db`**

```bash
# 先停容器，避免拷到一半的数据
docker stop xlerp
cp /volume1/docker/xlerp/data/erp.db /volume1/backup/erp-$(date +%F).db
docker start xlerp
```

**方式 C：群晖 Hyper Backup**

把 `/volume1/docker/xlerp/data` 加进备份任务，每天增量。

## 29.10 常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 容器起不来，日志说端口占用 | 8686 被占 | 改端口映射 |
| 网页打不开 | 防火墙 | 群晖防火墙放行端口 |
| 数据没了 | volumes 没配 | 检查 yml 的 volumes |
| 拉镜像 EOF | 网络 | 见 29.6 |
| 容器反复重启 | yml 语法错 | `docker compose config` 检查 |
| 升级后打不开 | 版本不兼容 | 回滚到上一个 tag |

---

**下一步** → [三十、数据备份与恢复](30-数据备份与恢复)

---

<div align="center"><sub>[← 二十八、开发指南](28-开发指南) &nbsp;|&nbsp; [三十、数据备份与恢复 →](30-数据备份与恢复)</sub></div>

