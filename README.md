# 2API-Agent（订阅管理恢复版）

在 **官方上游的基础上，把被移除的「代理订阅管理」装回去**，并在 GitHub Actions 上编出 Windows 版 `agent2api.exe`。

上游从 v3.4.0 起移除了订阅管理（路由改成 410 Gone）。这里保留的是 **v3.1.0 的实现**——它是最后一个源码可得的订阅版，也是修掉前端 `contentB64` 坏键的版本。

## 仓库里有什么

```
patches/0001-subscription.patch   ← 对上游源码的全部改动（23 个文件，仅约 290 KB）
.github/workflows/build.yml       ← 编译流水线（现拉上游 → 打补丁 → 编译 → 校验）
LICENSE                           ← AGPL-3.0
```

**不含上游源码。** 每次编译时现从 `aimod-cc/Agent2API` 拉指定 tag，打上补丁再编。

## 怎么编

1. 打开 **Actions → build-sub → Run workflow**
2. `task` 选 `build`（`check` 只查编译错误，5~10 分钟；`build` 出 exe，25~40 分钟）
3. `upstream_ref` 留默认（`v3.6.3`）或填别的 tag
4. 跑完在 artifact `agent2api-<ref>-sub` 里下 `agent2api.exe` + `.sha256`

推送 `patches/**` 会自动触发一次 `check`（不出包）。

## 补丁里改了什么

| 类别 | 内容 |
|---|---|
| 新增订阅实现 | `api/subscriptions.rs`、`core/subscriptions.rs`、`core/sub_kernel/{mod,download,runtime}.rs`，前端 `proxies-sub-state.ts` / `proxies-sub-view.tsx` / `proxies-kernel-dialog.tsx` |
| 恢复路由 | `http.rs`：`/api/subscriptions` 从 410 Gone 换回真 handler |
| 恢复端口分配 | `proxy_pool.rs`：`listener_node_keys` / `subscription_node_keys` / `needs_listener` / `subscription_entries_with_ports`，`EnabledChange` 补 `source` / `had_port` |
| 监听器对账 | `api/proxies.rs`：`reconcile_listeners` / `listener_flow`（开关节点时补建 / 回收端口） |
| 接线 | `api/mod.rs`、`core/mod.rs`、`server/mod.rs`、`config/{mod,types}.rs`、`db/schema.rs`、`server/Cargo.toml`、`bridge.rs` |
| 界面入口 | `proxies-page.tsx`：订阅管理按钮 + 内核状态条 |
| 依赖 | `rqrr`（二维码识别，从截图导入订阅用）、`agent2api-provider-protocol` |

## 升级上游

1. 在 `workflow_dispatch` 的 `upstream_ref` 填新 tag 跑一次 `check`
2. 通过了就选 `build` 出包
3. 如果失败在「打补丁」那一步 → 上游动了补丁涉及的文件，需要更新 `patches/0001-subscription.patch`

补丁打不上时**流水线直接失败，不会自动放宽**。这是刻意的：宁可知情地停下来，也不要编出一个行为不对的包。

## 怎么重新生成补丁

本地有一份「官方源码基线 + 全部改动」的 git 仓库（开发副本），改完代码后：

```bash
cd <开发副本>
git diff <基线commit>..HEAD -- . ':(exclude).github/workflows' > patches/0001-subscription.patch
```

基线 commit 是那个「官方 v3.6.3 源码基线」提交，`git log --oneline | tail -1` 能看到。

## 合规

上游与本补丁均遵循 **AGPL-3.0**（见 `LICENSE`）。本仓库分发的是补丁而非完整源码；完整源码 = 上游对应 tag + 本目录补丁。

产物仅供自用；如需再分发，请同时提供上述源码获取方式。
