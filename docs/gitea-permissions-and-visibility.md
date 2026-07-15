# Gitea 权限、可见性与 Token Scope

这份文档说明当前 ChatArch Gitea 实例里，哪些内容匿名用户可见，哪些需要登录或 token，以及组织、用户、团队和仓库之间的权限关系。

结论来自两部分：

- 当前源码检查：`modules/structs/repo.go`、`modules/structs/org.go`、`modules/structs/admin_user.go`、`modules/structs/org_team.go`；
- 真实验证脚本：`/home/zhihong/Playground/projects/gitea/07-15-local-service-bootstrap/scripts/run_gitea_visibility_demo.py`。

## 两种 Scope 不要混淆

这里有两类常被混称为 scope 的东西：

1. 可见性 scope：决定对象对匿名用户、登录用户、成员、管理员是否可见；
2. access token scope：决定某个 token 能调用哪些 API。

本文主要讲可见性 scope；token scope 只在最后单独说明。

## 仓库可见性：public / private

当前 ChatTea `repo create` 和当前 Gitea API 普通创建仓库路径覆盖的是 public/private：

- `chattea repo create ... --public` 创建公开仓库；
- 不加 `--public` 默认创建 private 仓库；
- Gitea `CreateRepoOption` / `EditRepoOption` 里只有 `private` 字段；
- API response 里有 `internal: false` 字段，但当前普通 create/edit option 没有 internal 入参，所以不要把它当成已验证的 GitHub Enterprise-style internal repo 能力。

真实验证对象：

- public org repo：`scopepuborg20260716013639/public-scope-demo`
- private org repo：`scopepuborg20260716013639/private-scope-demo`
- public user repo：`scopepub20260716013639/user-public-scope-demo`
- private user repo：`scopepub20260716013639/user-private-scope-demo`

匿名 API / 页面 / git 结果：

| Repository | private | anonymous API | anonymous HTML | anonymous git ls-remote | token API | token git ls-remote |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `scopepuborg20260716013639/public-scope-demo` | false | 200 | 200 | 0 | 200 | 0 |
| `scopepuborg20260716013639/private-scope-demo` | true | 404 | 404 | 128 | 200 | 0 |
| `scopepub20260716013639/user-public-scope-demo` | false | 200 | 200 | 0 | 200 | 0 |
| `scopepub20260716013639/user-private-scope-demo` | true | 404 | 404 | 128 | 200 | 0 |

解释：

- 非登录用户可以看到 public repo 的页面、API 元数据，也可以匿名 `git ls-remote` / clone；
- 非登录用户看 private repo 返回 404，而不是暴露“存在但无权限”；
- 带有足够权限的 token 可以访问 private repo API，也可以通过 git extraHeader 访问 private repo；
- 用户仓库和组织仓库在 public/private 行为上是一致的。

## 用户和组织可见性：public / limited / private

Gitea 对 user 和 org 有三种 visibility：

- `public`：所有人可见，包括匿名用户；
- `limited`：只有登录用户可见；
- `private`：只有自己 / 成员 / admin 等有权限主体可见。

源码依据：

- `VisibleTypePublic`：visible for everyone；
- `VisibleTypeLimited`：visible for every connected user；
- `VisibleTypePrivate`：visible only for self or admin user；
- `CreateUserOption.Visibility` 支持 `public`、`limited`、`private`；
- `CreateOrgOption.Visibility` 支持 `public`、`limited`、`private`。

真实验证用户：

| User | visibility | anonymous API | anonymous HTML | token API |
| --- | --- | ---: | ---: | ---: |
| `scopepub20260716013639` | public | 200 | 200 | 200 |
| `scopelim20260716013639` | limited | 404 | 404 | 200 |
| `scopepriv20260716013639` | private | 404 | 404 | 200 |

真实验证组织：

| Organization | visibility | anonymous API | anonymous HTML | token API |
| --- | --- | ---: | ---: | ---: |
| `scopepuborg20260716013639` | public | 200 | 200 | 200 |
| `scopelimorg20260716013639` | limited | 404 | 404 | 200 |
| `scopeprivorg20260716013639` | private | 404 | 404 | 200 |

注意：这里 token API 使用的是当前 admin token，所以能看到 limited/private 对象。普通登录用户是否可见，还取决于它是否登录、是否是对象本人、组织成员、team 成员或 admin。

## 组织、成员和团队

Gitea 的组织权限主要通过 team 组织：

- 一个 org 可以有多个 team；
- 用户通过加入 team 成为组织成员；
- team 决定成员对仓库的权限；
- team 可以选择是否包含所有仓库；
- team 可以设置能否创建组织仓库；
- team 也有自己的 visibility。

当前真实验证里：

- organization：`scopepuborg20260716013639`
- user：`scopepub20260716013639`
- team：`Owners`
- team id：`4`
- add member API：`PUT /api/v1/teams/4/members/scopepub20260716013639`
- result：HTTP `204`

Team visibility 的源码定义：

- `public`：任何登录用户都能 list 到这个 team；
- `limited`：组织成员和组织 owner 可 list；
- `private`：team 成员和组织 owner 可 list；
- team visibility 仍然受 org visibility 约束。

当前 quick start 主要使用自动创建的 `Owners` team，它拥有 owner 权限并包含所有仓库。

## GitHub 相似点和不同点

相似点：

- 都有用户仓库和组织仓库；
- 都有 public/private 仓库；
- public repo 可匿名浏览和 clone；
- private repo 对匿名用户不可见；
- 组织通过成员和 team 管理权限；
- token 可以用于 API 和 git transport 鉴权。

不同点 / 当前未验证点：

- GitHub Enterprise 常见的 `internal` repository visibility，在当前 Gitea 普通创建/编辑 API 里没有作为可用入参暴露；
- 当前 ChatTea `repo create` 只提供 `--public`，否则默认 private；
- org/user 的 `limited` / `private` 是 Gitea 的可见性层，和 GitHub repo visibility 不是同一个概念；
- team 也有 visibility，但它控制的是 team 本身是否可 list，而不是直接等价于 repo visibility。

## Access Token Scope

当前 bootstrap token 使用的是全权限：

```text
CHATTEA_BOOTSTRAP_TOKEN_SCOPES=all
```

这适合 bootstrap 和管理员级 quick start，但生产或自动化脚本可以考虑更小 scope。

ChatTea 支持 token 管理：

```bash
/home/zhihong/.chatarch/venv/bin/chattea token list
/home/zhihong/.chatarch/venv/bin/chattea token create --help
/home/zhihong/.chatarch/venv/bin/chattea token bootstrap --help
```

写文档或日志时只写 token name / scope，不写 token 值。

## 匿名视角截图

匿名可见的 public repo：

![Anonymous public repo](assets/gitea-permissions/public-repo-anon.png)

匿名访问 private repo 返回 404：

![Anonymous private repo 404](assets/gitea-permissions/private-repo-anon-404.png)

匿名访问 limited user 返回 404：

![Anonymous limited user 404](assets/gitea-permissions/limited-user-anon-404.png)

截图刷新命令：

```bash
mkdir -p docs/assets/gitea-permissions

BASE=https://gitea.public.wzhecnu.cn

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/gitea-permissions/public-repo-anon.png \
  "$BASE/scopepuborg20260716013639/public-scope-demo"

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/gitea-permissions/private-repo-anon-404.png \
  "$BASE/scopepuborg20260716013639/private-scope-demo"

google-chrome --headless --disable-gpu --no-sandbox \
  --window-size=1440,1000 \
  --screenshot=docs/assets/gitea-permissions/limited-user-anon-404.png \
  "$BASE/scopelim20260716013639"
```

## Infra Follow-ups

当前验证暴露出几个可以后续改善的点：

- ChatTea 可以补 `org create/view/list`、`user create/view/list`、`team add-member/list` 这类封装，减少 raw `chattea api`；
- ChatTea `repo create` 可以考虑显式增加 `--private`，让 public/private 选择更清晰；
- ChatTea 可以在 `set-token` 文档或实现里处理 remote URL 带 `.git` 的情况，避免 git extraHeader key 和 remote 不匹配；
- 如果以后需要 GitHub-style internal repo，需要先在当前 Gitea 源码/API 中确认是否有可用入口，再补 CLI 和文档。
