# ChatTea CLI Tree

这份文档是 ChatTea CLI 的能力地图，按命令树列出当前能操作 Gitea 的主要入口。它用于快速 review ChatTea 已覆盖哪些 Gitea 能力、哪些还需要补封装。

生成依据：在当前机器上运行 `/home/zhihong/.chatarch/venv/bin/chattea --help` 及各子命令 `--help`，并人工补充每个命令的一句话用途。

## 顶层命令

```text
chattea
├── api                 # 调用尚未被 ChatTea 封装的原始 Gitea API 路径
├── artifact            # 查看、下载、删除 Gitea Actions artifact
├── auth                # 配置和检查 ChatTea 使用的 Gitea base URL / token
├── issue               # 管理仓库 issue、issue 评论、标签和负责人
├── job                 # 查看或重跑 Gitea Actions job
├── label               # 管理仓库 label
├── milestone           # 管理仓库 milestone
├── pr                  # 管理 pull request、PR 评论、review、diff/patch、合并
├── project             # 管理 Gitea repo project board、column 和 issue/PR card
├── release             # 管理仓库 release 和 release asset
├── repo                # 管理仓库创建、查看、列表、clone、migrate
├── run                 # 查看或控制 Gitea Actions workflow run
├── runner              # 管理 Gitea Actions runner 和 runner registration token
├── server              # 安装、初始化、启动、检查本机托管的 Gitea 服务
├── set-token           # 配置 ChatTea API token 和当前 git repo 的 repo-local auth
└── token               # 创建、列出、删除 Gitea access token
```

## Raw API

```text
chattea api PATH
  --method GET|POST|PUT|PATCH|DELETE
  --data JSON
  --param KEY=VALUE
```

用途：覆盖 ChatTea 还没有专门封装的 API，例如当前 quick start 里的 org/user/team 操作。

已用真实案例：

- `POST /orgs`：创建组织；
- `POST /admin/users`：创建用户；
- `GET /orgs/{org}/teams`：查看组织 teams；
- `PUT /teams/{id}/members/{username}`：把用户加入 team。

## Auth And Token

```text
chattea auth
├── login               # 写入 ChatTea base URL / token，并尝试配置 repo-local git auth
├── status              # 显示当前 base URL 和 masked token 状态
└── token               # 显示 masked token 便于确认

chattea set-token       # login 的旧入口/快捷入口；常用于当前 git repo 配置 extraHeader

chattea token
├── bootstrap           # 创建 token，并同步配置 ChatTea / git credentials
├── create              # 用用户名密码 BasicAuth 创建 access token
├── delete              # 按 id 或 name 删除 access token
└── list                # 用用户名密码 BasicAuth 列出 access token
```

注意：`chattea set-token` 当前按不带 `.git` 的 repo path 写 `http.<url>.extraHeader`，因此文档里的 remote 使用 `https://host/owner/repo`，不使用 `https://host/owner/repo.git`。

## Repository

```text
chattea repo
├── clone               # 从配置的 Gitea base URL clone 仓库
├── create              # 创建用户或组织仓库；默认 private，传 --public 则公开
├── list                # 列出当前用户或指定组织的仓库
├── migrate             # 从已有 Git URL 迁移仓库到 Gitea
└── view                # 查看 owner/name 仓库详情
```

当前权限相关结论：

- `repo create --public` -> public repo；
- 不加 `--public` -> private repo；
- 当前 ChatTea 没有显式 `--private`，也没有 repo-level `internal` 创建选项。

## Issue

```text
chattea issue
├── create              # 创建 issue
├── list                # 按 open/closed/all 列 issue
├── view                # 查看 issue 详情
├── edit                # 修改标题、正文、状态、label、milestone、assignee
├── close               # 关闭 issue
├── reopen              # 重开 issue
├── delete              # 删除 issue，需要 --yes
├── comment
│   ├── create          # 添加 issue 评论
│   ├── list            # 列出 issue 评论
│   ├── edit            # 编辑 issue 评论
│   └── delete          # 删除 issue 评论，需要 --yes
├── label
│   ├── add             # 给 issue 添加 label id
│   └── remove          # 从 issue 移除 label id
└── assign
    ├── add             # 添加 issue assignee
    └── remove          # 移除 issue assignee
```

真实 quick start 覆盖了 create/view/comment/list/edit/close/reopen/close。

## Pull Request

```text
chattea pr
├── create              # 从 head 分支向 base 分支创建 PR
├── list                # 按 open/closed/all 列 PR
├── view                # 查看 PR 详情
├── edit                # 修改 PR 标题、正文、状态或 base
├── close               # 关闭 PR
├── reopen              # 重开 PR
├── merge               # 合并 PR，可选择 merge/rebase/squash/fast-forward 等 method
├── diff                # 输出 PR diff
├── patch               # 输出 PR patch
├── commits             # 列出 PR commits
├── files               # 列出 PR 变更文件
├── comment
│   ├── create          # 添加 PR issue-comment
│   └── list            # 列出 PR issue-comments
└── review
    ├── create          # 创建 PR review，可指定 COMMENT/APPROVE/REQUEST_CHANGES 等 event
    ├── list            # 列出 PR reviews
    └── submit          # 提交已有 pending review
```

真实 quick start 覆盖了 create/view/files/commits/comment/review/close/reopen/merge。

## Labels And Milestones

```text
chattea label
├── create              # 创建仓库 label
├── list                # 列出仓库 label
├── view                # 查看 label
├── edit                # 编辑 label
└── delete              # 删除 label

chattea milestone
├── create              # 创建 milestone
├── list                # 列 milestone
├── view                # 查看 milestone
├── edit                # 编辑 milestone
├── close               # 关闭 milestone
└── delete              # 删除 milestone
```

用途：配合 issue / PR 的 `--label`、`--milestone` 使用。

## Project Boards

```text
chattea project
├── create              # 创建 repo-scoped project board
├── list                # 列 repo projects
├── view                # 查看 repo project
├── edit                # 编辑 repo project
├── delete              # 删除 repo project
├── column
│   ├── create          # 创建 project column
│   ├── list            # 列 project columns
│   ├── edit            # 编辑 project column
│   └── delete          # 删除 project column
├── issue               # issue/PR card helpers
│   ├── add             # 把 issue/PR 加入 column
│   ├── list            # 列 column 中的 issue/PR cards
│   ├── move            # 移动 issue/PR card 到其他 column
│   └── remove          # 从 column 移除 issue/PR card
└── card                # project issue/PR card helpers 的别名入口
```

用途：覆盖 Gitea project board 的基本看板操作。

## Releases

```text
chattea release
├── create              # 创建 release
├── list                # 列 releases
├── view                # 查看 release
├── latest              # 查看 latest release
├── by-tag              # 按 tag 查看 release
├── edit                # 编辑 release
├── delete              # 删除 release
└── asset               # release asset helpers
```

用途：发布版本、查看 tag release、管理 release 附件。

## Actions: Runs, Jobs, Artifacts, Runner

```text
chattea run
├── list                # 列 workflow runs
├── view                # 查看 run
├── jobs                # 列 run jobs
├── logs                # 查看 run logs
├── rerun               # 重跑 run
├── rerun-failed        # 只重跑失败 jobs
└── delete              # 删除 run

chattea job
├── view                # 查看 Actions job
├── logs                # 查看 job logs
└── rerun               # 重跑 job

chattea artifact
├── list                # 列 artifacts
├── view                # 查看 artifact
├── download            # 下载 artifact
└── delete              # 删除 artifact

chattea runner
├── setup               # 安装、注册并管理本机 runner
├── list                # 列 runners
├── view                # 查看 runner
├── edit                # 编辑 runner
├── delete              # 删除 runner
└── token               # 获取 runner registration token
    ├── --scope repo    # repo 级 runner token，需要 --repo OWNER/NAME
    ├── --scope org     # org 级 runner token，需要 --org ORG
    ├── --scope user    # user 级 runner token
    └── --scope admin   # admin/global runner token
```

用途：覆盖 Gitea Actions 的运行记录、日志、artifact 和 runner 管理。

## Server

```text
chattea server
├── bootstrap           # 安装/初始化 Gitea、创建 admin、创建 token、写 ChatTea 配置
├── install             # 下载 ChatArch Gitea binary
├── init                # 创建最小 app.ini
├── start               # 安装并启动 user systemd service
├── stop                # 停止 user systemd service
├── restart             # 重启 user systemd service
├── status              # 查看 user systemd service 状态
├── logs                # 查看服务日志
├── health              # 检查 Gitea API 是否可达
├── config              # 查看/编辑托管 app.ini
├── version             # 查看 binary 或 server 版本
└── serve               # 前台运行 Gitea；不要和 systemd service 同端口并行
```

用途：本机托管 Gitea 的生命周期管理。当前 ChatArch Gitea 实例由 `chattea-gitea.service` 和 `chattea-runner.service` 管理。

## 当前封装缺口

真实 quick start / 权限验证里还需要 raw API 的部分：

- org create/view/list；
- admin user create/view/list；
- team list/add-member/remove-member；
- user-owned repo 的 admin create-as-user 路径；
- repo visibility 更显式的 `--private` 参数；
- `set-token` 对 remote URL 带 `.git` 时的兼容。

这些可以作为后续 ChatTea CLI 能力补全项。更新 CLI 时，应同步更新本文件。
