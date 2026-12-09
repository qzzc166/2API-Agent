# 2API-Agent（订阅管理恢复版）

在 **官方上游的基础上，把被移除的「代理订阅管理」装回去**，并在 GitHub Actions 上编出 Windows 版 `agent2api.exe`。

上游从 v3.4.0 起移除了订阅管理（路由改成 410 Gone）。这里保留的是 **v3.1.0 的实现**——它是最后一个源码可得的订阅版，也是修掉前端 `contentB64` 坏键的版本。

当前验证过的上游版本：**v3.6.6**（2026-12-09 适配；v3.6.3 曾是上一版基线）。

## 仓库里有什么

```
patches/0001-subscription.patch   ← 对上游源码的全部改动（24 个文件，约 300 KB）
.github/workflows/build.yml       ← 编译流水线（现拉上游 → 打补丁 → 编译 → 校验）
.gitattributes                    ← 锁定 *.patch 为二进制，防止换行被转成 CRLF
LICENSE                           ← AGPL-3.0
README.md
```

**不含上游源码。** 每次编译时现从 `aimod-cc/Agent2API` 拉指定 tag，打上补丁再编。

## 怎么编

1. 打开 **Actions → build-sub → Run workflow**
2. `task` 选 `build`（`check` 只查编译错误，5~10 分钟；`build` 出 exe，约 15~20 分钟）
3. `upstream_ref` 留默认（`v3.6.6`）或填别的 tag
4. 跑完在 artifact `agent2api-<ref>-sub` 里下 `agent2api.exe` + `.sha256`
   （例如 `upstream_ref = v3.6.6` → artifact 名 `agent2api-v3.6.6-sub`）

推送 `patches/**` 会自动触发一次 `check`（不出包）。

## 产物验证

流水线上传 artifact **之后**会跑一次特征串校验，只要有缺失，job 就会失败（但产物已上传，仍可下载人工核查）。校验查这 7 条，全部来自 `上游源码 + 3.1.0 订阅文件`，确认每一串都能进二进制：

| 特征串 | 含义 |
|---|---|
| `/api/subscriptions/kernel/` | 后端订阅路由 |
| `订阅管理` | 前端入口文案 |
| `listenerPortBase` / `listenerPortEnd` | 订阅节点端口分配 |
| `mihomo-windows-amd64` | 内核档名 |
| `contentBase64` | 订阅内容字段（3.1.0 修好的键） |
| `内核已手动关闭` | 后端 `sub_kernel` 日志文案 |

另外反向检查 `contentB64`（3.0.8 的坏键）**必须为 0 次**——出现即说明前端用了 3.0.8 版本。

> 顺序是刻意的：校验放在上传之后。校验用来判断成品是否完整，不该因为一条文案对不上就让整轮编译白跑。

## 补丁里改了什么

| 类别 | 内容 |
|---|---|
| 新增订阅实现 | `api/subscriptions.rs`、`core/subscriptions.rs`、`core/sub_kernel/{mod,download,runtime}.rs`，前端 `proxies-sub-state.ts` / `proxies-sub-view.tsx` / `proxies-kernel-dialog.tsx` |
| 恢复路由 | `http.rs`：`/api/subscriptions` 从 410 Gone 换回真 handler |
| 恢复端口分配 | `proxy_pool.rs`：`listener_node_keys` / `subscription_node_keys` / `needs_listener` / `subscription_entries_with_ports`，`EnabledChange` 补 `source` / `had_port` |
| 监听器对账 | `api/proxies.rs`：`reconcile_listeners` / `listener_flow`（开关节点时补建 / 回收端口） |
| 界面入口 | `proxies-page.tsx`：订阅管理按钮 + 内核状态条；按钮「测试设置」→「代理设置」 |
| 代理设置弹窗 | `proxies-dialogs.tsx`：上游 3.6.3 把 `ProxySettingsModal` 砍成只剩「测试网址」，这里按 3.1.0 恢复三字段——**节点端口范围（起始/结束）+ 出口测试网址** |
| 接线 | `api/mod.rs`、`core/mod.rs`、`server/mod.rs`、`config/{mod,types}.rs`、`db/schema.rs`、`server/Cargo.toml`、`bridge.rs` |
| 依赖 | `rqrr`（二维码识别，从截图导入订阅用）、`agent2api-provider-protocol` |

## 已知行为

- **改端口范围后需重启内核**，新范围才对**新建**的监听端口生效；已分配出去的端口不会因为改范围而失效。弹窗上也有这句提示。
- 后端 `core/proxy_settings.rs` 的默认范围是 **19101–19200**，这一段上游一直保留，只是 3.6.3 的界面没有编辑入口（本补丁把入口补回来了）。
- 订阅节点在同一时间只走一份内核；「手动关闭内核」有挡板，不会因为开关订阅节点又自动拉起来。

## 升级上游

1. 在 `workflow_dispatch` 的 `upstream_ref` 填新 tag 跑一次 `check`
2. 通过了就选 `build` 出包
3. 如果失败在「打补丁」那一步 → 上游动了补丁涉及的文件，需要更新 `patches/0001-subscription.patch`

补丁打不上时**流水线直接失败，不会自动放宽**。这是刻意的：宁可知情地停下来，也不要编出一个行为不对的包。

## 怎么重新生成补丁

本地有一份「官方源码基线 + 全部改动」的 git 仓库（开发副本）。改完代码后，**在开发副本根目录**执行：

```bash
git diff <基线commit> -- desktop-tauri > patches/0001-subscription.patch
```

基线 commit 是那个「官方 v3.6.3 源码基线」提交，`git log --oneline | tail -1` 能看到。

两个必须注意的点：

1. **必须限定 `desktop-tauri`**。别写 `-- .`，那会把仓库里 `.github/workflows/` 之类的本地改动一起卷进补丁。
2. **不要加 `..HEAD`**。开发副本通常只有一条基线提交、改动都还没提交，`<基线>..HEAD` 会算出**空 diff**。

生成后建议本地验一遍再推：

```bash
git worktree add /tmp/verify <基线commit> --detach
cd /tmp/verify && git apply --check -p1 <补丁路径>
```

## 合规

上游与本补丁均遵循 **AGPL-3.0**（见 `LICENSE`）。本仓库分发的是补丁而非完整源码；完整源码 = 上游对应 tag + 本目录补丁。

产物仅供自用；如需再分发，请同时提供上述源码获取方式。
