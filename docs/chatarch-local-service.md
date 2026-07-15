# ChatArch Gitea 本地服务运维

这份文档记录当前 ChatArch 托管的 Gitea 实例如何启动、如何取登录凭据、以及如何通过 local/public 双域名暴露。它是 ChatArch fork 的内部运维说明，不是 Gitea upstream 的通用开发文档。

## 当前入口

- 公网 HTTPS：https://gitea.public.wzhecnu.cn/
- 本地域名 HTTPS：https://gitea.local.wzhecnu.cn/
- 本机上游：http://127.0.0.1:3000/
- 版本检查：https://gitea.public.wzhecnu.cn/api/v1/version

版本检查期望返回：

```json
{"version":"1.0.0"}
```

## 当前托管路径

- Gitea binary：`/home/zhihong/.chatarch/chattea/bin/gitea`
- Gitea work path：`/home/zhihong/.chatarch/chattea/gitea`
- Gitea config：`/home/zhihong/.chatarch/chattea/gitea/custom/conf/app.ini`
- Runner binary：`/home/zhihong/.chatarch/chattea/runner/bin/gitea-runner`
- Runner config：`/home/zhihong/.chatarch/chattea/runner/config/config.yaml`
- 凭据 env 文件：`/home/zhihong/.chatarch/chattea/local-gitea.env`
- 启动/配置过程记录：`/home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/`

凭据 env 文件权限是 `0600`。不要把里面的密码、token 或私钥内容复制到文档、shell log、聊天消息或截图里。

## 启动和管理服务

先加载当前托管环境：

```bash
set -a
source /home/zhihong/.chatarch/chattea/local-gitea.env
set +a
```

优先使用 ChatTea CLI 管理 Gitea 服务：

```bash
/home/zhihong/.chatarch/venv/bin/chattea server status
/home/zhihong/.chatarch/venv/bin/chattea server start
/home/zhihong/.chatarch/venv/bin/chattea server restart
/home/zhihong/.chatarch/venv/bin/chattea server logs --lines 100
```

当前服务安装为 user-level systemd unit：

```bash
systemctl --user status chattea-gitea.service
systemctl --user status chattea-runner.service
systemctl --user restart chattea-gitea.service
systemctl --user restart chattea-runner.service
```

当前 Gitea 进程形态应类似：

```bash
/home/zhihong/.chatarch/chattea/bin/gitea web \
  --config /home/zhihong/.chatarch/chattea/gitea/custom/conf/app.ini \
  --work-path /home/zhihong/.chatarch/chattea/gitea
```

当前 runner 进程形态应类似：

```bash
/home/zhihong/.chatarch/chattea/runner/bin/gitea-runner daemon \
  -c /home/zhihong/.chatarch/chattea/runner/config/config.yaml
```

不要在 `chattea-gitea.service` 已经运行时，再手动启动一个前台 `gitea web` 占用同一个端口。

## 获取管理员账号和密码

当前管理员账号、密码和 token 存在受限 env 文件和 ChatEnv 里。先用 masked 命令看状态：

```bash
/home/zhihong/.chatarch/venv/bin/chatenv cat -t chattea
/home/zhihong/.chatarch/venv/bin/chattea auth status
```

如果需要登录浏览器，在服务所在机器的私有终端里读取受限 env 文件，只打印需要的值：

```bash
set -a
source /home/zhihong/.chatarch/chattea/local-gitea.env
set +a

printf 'Gitea URL: %s\n' "$GITEA_BASE_URL"
printf 'Username: %s\n' "$GITEA_USERNAME"
printf 'Password: %s\n' "$GITEA_PASSWORD"
```

同一个 env 文件还包含 `GITEA_TOKEN` 和 `CHATTEA_TOKEN`，用于 API 和 ChatTea 访问；它们都按 secret 处理。

如果需要重置账号密码，或者重新和 ChatEnv 对齐，不要手改 env 文件；使用 bootstrap project 里的脚本：

```bash
python3 /home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/scripts/configure_gitea_account_env.py
bash /home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/scripts/verify_gitea_env.sh
```

这些脚本的详细日志写在 bootstrap project 的 `playground/` 目录里，并使用 `0600` 权限。

## Nginx 和公网化方式

Gitea 进程只监听本机 loopback：

```text
127.0.0.1:3000
```

本机 nginx 暴露它：

- nginx 文件：`/etc/nginx/sites-available/single/gitea-local.conf`
- local server name：`gitea.local.wzhecnu.cn`
- upstream：`http://127.0.0.1:3000`

SSL 使用 WZHECNU 共享通配证书：

- certificate：`/etc/nginx/cert/wzhecnu-wildcard/fullchain.pem`
- private key：`/etc/nginx/cert/wzhecnu-wildcard/privkey.pem`

证书覆盖：

- `*.local.wzhecnu.cn`
- `*.public.wzhecnu.cn`

public 域名不是作为单独的 Gitea nginx `server_name` 配进去的。当前模式是：

1. 本机 nginx 明确服务 `gitea.local.wzhecnu.cn`；
2. wildcard DNS 覆盖 `gitea.public.wzhecnu.cn`；
3. 既有 public-entry 层把公网 HTTPS 请求转回本机 nginx；
4. 运维动作只验证 public URL，不为每个服务单独加 DNS 或单独申请证书。

验证命令：

```bash
curl --noproxy '*' -sS \
  --resolve gitea.local.wzhecnu.cn:443:127.0.0.1 \
  https://gitea.local.wzhecnu.cn/api/v1/version

curl -sS https://gitea.public.wzhecnu.cn/api/v1/version
```

## 截图

公网首页：

![Gitea public homepage](assets/chatarch-local-service/gitea-public-home.png)

公网登录页：

![Gitea public login page](assets/chatarch-local-service/gitea-public-login.png)

当前两张截图是在 SSH 机器上用 headless Chrome 生成的。如果 SSH 环境截图不可用，可以回到本地浏览器重新截，然后覆盖同名文件。

从仓库根目录刷新截图：

```bash
mkdir -p docs/assets/chatarch-local-service

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/chatarch-local-service/gitea-public-home.png \
  https://gitea.public.wzhecnu.cn/

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/chatarch-local-service/gitea-public-login.png \
  https://gitea.public.wzhecnu.cn/user/login
```

## 当前已知边界

- 不提交密码、token 或私钥内容。
- 普通 Gitea 服务运维不改 `/srv/frp/frpc.toml`。
- 不为这个 Gitea endpoint 单独添加 DNS 记录。
- 不为这个 Gitea endpoint 单独申请证书，使用共享通配证书。
- 当前 `ROOT_URL` / ChatTea base URL 是否切到 public/local 域名需要单独决策，因为它会影响 clone URL 和 API client 默认地址。
