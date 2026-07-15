# ChatTea / Gitea Quick Start

这份 quick start 记录一组真实跑过的 ChatTea + Gitea 常规操作：创建组织、创建用户、创建仓库、配置仓库 token、push、issue、PR、comment、review、关闭、重开、合并和查看。

它假设 Gitea 服务已经按 [ChatArch Gitea 本地服务运维](chatarch-local-service.md) 跑起来，并且当前机器可以读取受限 env 文件。

如果想先获得全局命令视图，先看 [ChatTea CLI Tree](chattea-cli-tree.md)。那份文档列出每个 command/subcommand 的用途，也作为后续 CLI 能力 review 的入口。

## 真实案例

本次真实运行使用的对象：

- organization：`qs-org-20260716012425`
- user：`qs-user-20260716012425`
- repository：`qs-org-20260716012425/quickstart-demo`
- feature branch：`feature/quickstart-note`
- issue：`#1`
- pull request：`#2`
- public repo：https://gitea.public.wzhecnu.cn/qs-org-20260716012425/quickstart-demo
- run log：`/home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/playground/chattea-quickstart-demo-20260716-012425.log`

真实执行脚本：

```bash
python3 /home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/scripts/run_chattea_quickstart_demo.py
```

脚本生成的 demo 用户密码保存在 project-local `*.secrets.env` 文件中，权限为 `0600`，不会写入仓库文档。

## 0. 准备环境

在 Gitea 所在机器上加载受限 env：

```bash
set -a
source /home/zhihong/.chatarch/chattea/local-gitea.env
set +a

export CHATTEA=/home/zhihong/.chatarch/venv/bin/chattea
export GITEA_API="$GITEA_BASE_URL"
export GITEA_PUBLIC=https://gitea.public.wzhecnu.cn
```

检查当前登录状态：

```bash
$CHATTEA auth status
$CHATTEA api /version --url "$GITEA_API"
```

## 1. 创建组织

ChatTea 目前没有专门的 `org create` 包装命令，所以这里用 raw API：

```bash
export DEMO_ORG=qs-org-20260716012425

$CHATTEA api /orgs \
  --method POST \
  --url "$GITEA_API" \
  --data '{
    "username": "qs-org-20260716012425",
    "full_name": "ChatTea Quickstart Demo Organization",
    "description": "Temporary demo organization for the ChatTea/Gitea quickstart.",
    "visibility": "public"
  }'
```

常用查看：

```bash
$CHATTEA api /orgs/$DEMO_ORG --url "$GITEA_API"
$CHATTEA api /orgs/$DEMO_ORG/teams --url "$GITEA_API"
```

## 2. 创建用户并加入组织

创建用户需要密码。密码用环境变量或受限 secret 文件传入，不要写入仓库：

```bash
export DEMO_USER=qs-user-20260716012425
export DEMO_USER_PASSWORD='<put-password-in-private-terminal-only>'
```

用 Python 生成 JSON，避免把真实密码写进 shell history 之外的文档：

```bash
python3 - <<'PY' >/tmp/gitea-demo-user.json
import json
import os

user = os.environ['DEMO_USER']
payload = {
    'username': user,
    'email': f'{user}@example.invalid',
    'full_name': 'ChatTea Quickstart Demo User',
    'password': os.environ['DEMO_USER_PASSWORD'],
    'must_change_password': False,
    'send_notify': False,
    'visibility': 'public',
}
print(json.dumps(payload))
PY

$CHATTEA api /admin/users \
  --method POST \
  --url "$GITEA_API" \
  --data "$(cat /tmp/gitea-demo-user.json)"

rm -f /tmp/gitea-demo-user.json
```

把用户加入组织的 Owners team。`OWNERS_TEAM_ID` 以 `/orgs/$DEMO_ORG/teams` 的实际输出为准，本次真实运行里是 `3`：

```bash
$CHATTEA api /orgs/$DEMO_ORG/teams --url "$GITEA_API"

export OWNERS_TEAM_ID=3

$CHATTEA api /teams/$OWNERS_TEAM_ID/members/$DEMO_USER \
  --method PUT \
  --url "$GITEA_API"
```

真实运行中，`qs-user-20260716012425` 已加入 `qs-org-20260716012425` 的 `Owners` team。

## 3. 创建仓库

ChatTea 已经有 repo 包装命令：

```bash
export DEMO_REPO=quickstart-demo
export DEMO_FULL_REPO=$DEMO_ORG/$DEMO_REPO

$CHATTEA repo create \
  --owner "$DEMO_ORG" \
  --name "$DEMO_REPO" \
  --description 'ChatTea quickstart demo repository.' \
  --public \
  --default-branch main \
  --url "$GITEA_API" \
  --json-output \
  -I
```

常用查看：

```bash
$CHATTEA repo view "$DEMO_FULL_REPO" --url "$GITEA_API" --json-output -I
$CHATTEA repo list --owner "$DEMO_ORG" --limit 10 --url "$GITEA_API" --json-output
```

## 4. 初始化本地仓库并 set-token

创建一个本地 git repo：

```bash
mkdir -p /tmp/chattea-quickstart
cd /tmp/chattea-quickstart

git init -b main
git config user.name 'ChatTea Quickstart Bot'
git config user.email 'chattea-quickstart@example.invalid'

cat > README.md <<EOF
# ChatTea Quickstart Demo

Created for \`$DEMO_FULL_REPO\`.
EOF

git add README.md
git commit -m 'docs: add quickstart readme'
```

添加 public remote：

```bash
git remote add origin "$GITEA_PUBLIC/$DEMO_FULL_REPO"
```

当前 `chattea set-token` 会把 repo-local git auth 写进 `http.<url>.extraHeader`。它会把 repo path 规范化为不带 `.git` 的形式，所以 remote 也使用不带 `.git` 的 URL。

为当前 repo 配置 token：

```bash
CHATARCH_HOME="$PWD/.chatarch" \
  $CHATTEA set-token \
  --base-url "$GITEA_PUBLIC" \
  --token "$GITEA_TOKEN" \
  -I
```

验证只看 config key，不打印 header 内容：

```bash
git config --local --name-only --get-regexp '^http\..*\.extraHeader$'
```

推送 main：

```bash
git push -u origin main
```

## 5. 更新仓库并推 feature branch

```bash
git switch -c feature/quickstart-note

cat >> README.md <<'EOF'
- This line is added from a feature branch and merged through a PR.
EOF

git add README.md
git commit -m 'docs: add quickstart branch note'
git push -u origin feature/quickstart-note
```

## 6. Issue 常规操作

创建 issue：

```bash
$CHATTEA issue create \
  --repo "$DEMO_FULL_REPO" \
  --title 'Quickstart tracking issue' \
  --body 'Track the end-to-end ChatTea/Gitea quickstart run.' \
  --url "$GITEA_API"
```

真实运行创建了 `#1`。

查看、评论、列评论、编辑评论：

```bash
export ISSUE=1

$CHATTEA issue view "$ISSUE" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"

$CHATTEA issue comment create "$ISSUE" \
  --repo "$DEMO_FULL_REPO" \
  --body 'Issue comment from the quickstart demo.' \
  --url "$GITEA_API"

$CHATTEA issue comment list "$ISSUE" \
  --repo "$DEMO_FULL_REPO" \
  --json-output \
  --url "$GITEA_API"

export ISSUE_COMMENT=11

$CHATTEA issue comment edit "$ISSUE_COMMENT" \
  --repo "$DEMO_FULL_REPO" \
  --issue "$ISSUE" \
  --body 'Edited issue comment from the quickstart demo.' \
  --url "$GITEA_API"
```

关闭、重开、再次关闭：

```bash
$CHATTEA issue close "$ISSUE" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA issue reopen "$ISSUE" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA issue close "$ISSUE" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
```

常用列表：

```bash
$CHATTEA issue list --repo "$DEMO_FULL_REPO" --state open --url "$GITEA_API"
$CHATTEA issue list --repo "$DEMO_FULL_REPO" --state closed --url "$GITEA_API"
$CHATTEA issue list --repo "$DEMO_FULL_REPO" --state all --json-output --url "$GITEA_API"
```

## 7. Pull Request 常规操作

创建 PR：

```bash
$CHATTEA pr create \
  --repo "$DEMO_FULL_REPO" \
  --title 'Add quickstart branch note' \
  --head feature/quickstart-note \
  --base main \
  --body 'Demonstrate PR creation, comments, review, close/reopen, and merge.' \
  --url "$GITEA_API"
```

真实运行创建了 `#2`。

查看 PR、文件、commit：

```bash
export PR=2

$CHATTEA pr view "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA pr files "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA pr commits "$PR" --repo "$DEMO_FULL_REPO" --limit 10 --url "$GITEA_API"
```

评论和 review：

```bash
$CHATTEA pr comment create "$PR" \
  --repo "$DEMO_FULL_REPO" \
  --body 'PR comment from the quickstart demo.' \
  --url "$GITEA_API"

$CHATTEA pr comment list "$PR" \
  --repo "$DEMO_FULL_REPO" \
  --json-output \
  --url "$GITEA_API"

$CHATTEA pr review create "$PR" \
  --repo "$DEMO_FULL_REPO" \
  --body 'Review comment from the quickstart demo.' \
  --event COMMENT \
  --url "$GITEA_API"

$CHATTEA pr review list "$PR" \
  --repo "$DEMO_FULL_REPO" \
  --json-output \
  --url "$GITEA_API"
```

关闭、重开、合并：

```bash
$CHATTEA pr close "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA pr reopen "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"

$CHATTEA pr merge "$PR" \
  --repo "$DEMO_FULL_REPO" \
  --method merge \
  --delete-branch \
  --title 'Merge quickstart branch note' \
  --message 'Merged by ChatTea quickstart demo.' \
  --url "$GITEA_API"
```

合并后同步 main：

```bash
git switch main
git pull --ff-only origin main
```

常用列表和 diff：

```bash
$CHATTEA pr list --repo "$DEMO_FULL_REPO" --state open --url "$GITEA_API"
$CHATTEA pr list --repo "$DEMO_FULL_REPO" --state closed --url "$GITEA_API"
$CHATTEA pr list --repo "$DEMO_FULL_REPO" --state all --json-output --url "$GITEA_API"
$CHATTEA pr diff "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
$CHATTEA pr patch "$PR" --repo "$DEMO_FULL_REPO" --url "$GITEA_API"
```

## 8. 截图

仓库首页：

![Quickstart repository overview](assets/chattea-quickstart/repo-overview.png)

关闭后的 issue：

![Quickstart closed issue](assets/chattea-quickstart/issue-closed.png)

合并后的 PR：

![Quickstart merged PR](assets/chattea-quickstart/pr-merged.png)

截图刷新命令：

```bash
mkdir -p docs/assets/chattea-quickstart

BASE=https://gitea.public.wzhecnu.cn/qs-org-20260716012425/quickstart-demo

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/chattea-quickstart/repo-overview.png \
  "$BASE"

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/chattea-quickstart/issue-closed.png \
  "$BASE/issues/1"

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/chattea-quickstart/pr-merged.png \
  "$BASE/pulls/2"
```

## 9. 基础检查清单

一次 Gitea/ChatTea 常规验证至少覆盖：

- `chattea api /version`：确认 API 可达；
- `chattea repo create/list/view`：确认仓库 API；
- `chattea set-token` + `git push`：确认 git transport 鉴权；
- `chattea issue create/view/comment/list/close/reopen`：确认 issue 流程；
- `chattea pr create/view/files/commits/comment/review/close/reopen/merge`：确认 PR 流程；
- 浏览器访问 public repo/issue/PR 页面：确认公网入口和页面渲染。

不要把 `GITEA_TOKEN`、`CHATTEA_TOKEN`、用户密码、证书私钥或 git `extraHeader` 的值写进仓库文档。
