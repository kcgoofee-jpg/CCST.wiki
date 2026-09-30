代理可以装在一台 Linux 服务器（云酒馆）或跑在 Docker 里。订阅登录、API 密钥、Bedrock、Vertex、OpenRouter 都能用。两种方式默认都只让服务器本机访问；别的机器访问必须带**访问密码**（`Authorization: Bearer <密码>`，也就是酒馆 / TauriTavern Custom 端点的 API 密钥栏）。拿到密码的人用的就是你的订阅或密钥，不要外传。

### 一条命令安装（Linux）

需要 Node 18+、git、npm。服务器上已经有 SillyTavern 也可以：

```bash
curl -fsSL https://raw.githubusercontent.com/kcgoofee-jpg/CCST/main/deploy/install.sh | sh
```

脚本可以重复运行（相当于更新）。它做的事：检查环境 → 把 CCST 下载到 SillyTavern 旁边（没找到酒馆就是 `~/CCST`）→ `npm install` → 生成随机访问密码存到 `~/.config/ccst/env`（权限 0600，**只在最后显示一次**）→ 用 `systemd --user` 启动代理（没有 systemd 就用 `nohup`，pid 和日志也在 `~/.config/ccst/`）。不需要 root，不改系统设置。

常用选项（写在 `sh -s --` 后面，或本地 `sh deploy/install.sh ...`）：

| 选项 | 作用 |
| --- | --- |
| `--dir DIR` / `--port N` | 安装目录（路径不能有空格）/ 端口，默认 8901 |
| `--public` | 监听 `0.0.0.0`。必须带访问密码才能用（代理本来就强制），脚本会再打一次警告。明文 HTTP，建议只对你自己的 IP 开放防火墙，前面加 HTTPS 反向代理；**同机反向代理转来的请求在代理看来是「本机」，会绕过访问密码，反代自己要做认证**。不需要公网就用 SSH 隧道：`ssh -N -L 8901:127.0.0.1:8901 用户@服务器` |
| `--dry-run` | 只打印会做什么 |
| `--no-service` | 只装文件，不启动 |
| `--uninstall` | 停止并删掉服务和配置（`--remove-files` 连安装目录一起删；`~/.claude` 登录信息不动） |

装完要做两件事：

1. **登录**。订阅登录需要浏览器，服务器上没有：运行 `cd <安装目录> && npm run login`，它会打印一个网址，在你自己电脑的浏览器打开、授权，把网页给的授权码粘贴回终端。只需一次。想让服务在你退出 SSH 后继续跑：`sudo loginctl enable-linger $USER`。
2. **或者不用订阅**：把后端的环境变量加进 `~/.config/ccst/env`（一行一个 `名字=值`，不加引号），重启（`systemctl --user restart ccst-proxy`）。变量见下表。

服务器上有 SillyTavern 的话还有另一条路：把 CCST 当酒馆插件装（见 README「手动装进原版酒馆」），代理随酒馆一起启动，酒馆和代理在同一台服务器上、走本机连接，不需要访问密码。它和上面的独立代理二选一，别同时占同一个端口。

### Docker

仓库根目录有 `Dockerfile`（Node 22 slim，非 root 用户，健康检查读 `/status`），示例配置在 `deploy/docker-compose.yml`：

```bash
echo "CCST_ACCESS_KEY=$(openssl rand -hex 24)" > deploy/.env
docker compose -f deploy/docker-compose.yml up -d --build
# 订阅登录（用 API 密钥等后端就跳过）：打印的网址在自己的浏览器打开授权，授权码粘贴回终端
docker compose -f deploy/docker-compose.yml exec ccst node bin/claude-cli.js auth login
```

- 端口默认只映射到 `127.0.0.1:8901`。在容器里，从宿主机或别的机器进来的请求都算远程，**必须带访问密码**（`CLAUDE_SUBSCRIPTION_LAN_KEY`，compose 里由 `CCST_ACCESS_KEY` 提供，没设会拒绝启动）。
- 数据卷 `/data`：后端设置、用量统计（`CLAUDE_SUBSCRIPTION_DATA_DIR`），Claude 登录信息在 `/data/claude`（`CLAUDE_CONFIG_DIR`）。删容器不会丢，删卷会。
- 用 `docker run` 的话：`docker run -d -p 127.0.0.1:8901:8901 -v ccst-data:/data -e CLAUDE_SUBSCRIPTION_LAN_KEY=<密码> ccst`。
- 目前需要自己 `docker build`，还没有发布到镜像仓库。

### 用环境变量选后端

不设就是订阅。设了 `CLAUDE_SUBSCRIPTION_BACKEND` 以后它优先于面板里选的（面板会提示）。用 Docker 时写在 compose 的 `environment`，用安装脚本时写在 `~/.config/ccst/env`：

| 后端 | 变量 |
| --- | --- |
| Anthropic API 密钥 | `CLAUDE_SUBSCRIPTION_BACKEND=apikey`、`CLAUDE_SUBSCRIPTION_API_KEY` |
| OpenRouter | `CLAUDE_SUBSCRIPTION_BACKEND=openrouter`、`CLAUDE_SUBSCRIPTION_OPENROUTER_KEY` |
| AWS Bedrock | `CLAUDE_SUBSCRIPTION_BACKEND=bedrock`、`CLAUDE_SUBSCRIPTION_AWS_REGION`，再加 `CLAUDE_SUBSCRIPTION_BEDROCK_TOKEN`，或 `..._AWS_ACCESS_KEY_ID` + `..._AWS_SECRET_ACCESS_KEY`（+ `..._AWS_SESSION_TOKEN`）、`..._AWS_PROFILE` |
| Google Vertex | `CLAUDE_SUBSCRIPTION_BACKEND=vertex`、`CLAUDE_SUBSCRIPTION_VERTEX_PROJECT`、`..._VERTEX_REGION`、`..._VERTEX_CREDENTIALS`（服务账号 JSON 的路径，Docker 里放进 `/data`） |
| Anthropic 兼容网关 | `CLAUDE_SUBSCRIPTION_BACKEND=gateway`、`CLAUDE_SUBSCRIPTION_GATEWAY_URL`、`CLAUDE_SUBSCRIPTION_GATEWAY_TOKEN` |

也可以不设环境变量，用访问密码连上代理后在面板「设置 → 代理后端」里填（存在服务器的 `data/backend.json`，权限 0600，Docker 里在 `/data`）。API 密钥类后端按 token 计费，用量页显示的是估算花费。
