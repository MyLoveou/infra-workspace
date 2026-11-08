# infra 工作区

本目录是 **workspace 仓库**：只跟踪工作区清单（`workspace.toml`、`workspace.lock.toml`、`AGENTS.md`），9 个成员仓通过 `.gitignore` 排除，各自独立版本与发布。

## 仓库

| 目录 | 内容 | 依赖 |
|---|---|---|
| `infra-core/` | 配置 / 日志 / 错误 / 网络 | httpx |
| `infra-platforms/` | 站点适配器 + normalize + 注册表 | core |
| `infra-service/` | 资源池 + FastAPI + 后台补量 | core / platforms |
| `infra-media/` | `packages/` 下 media + metadata + watermark | core |
| `infra-audio/` | 音频 / 视频文案 | — |
| `infra-toolbox/` | `packages/` 下 system + catalog + release + novels | core |
| `infra-web/` | `@infra/vue` | — |
| `infra-video/` | `@infra/video` | — |
| `infra-bundle/` | 元包 + 安装脚本 + 版本矩阵 + 文档 | 全部 |

跨项目临时沉淀在 `D:\Project\temp`（独立仓库），不要放进本工作区。

## 常用命令

```bash
# 安装（消费者）
infra-bundle/scripts/install-infra.ps1 -Feature service -Version v0.5.0

# 单仓开发
cd infra-core && pip install -e . && pytest

# 各仓 CI 等价检查
ruff check . && pytest -q && python -m build
```

## 发布

- 各仓打 `vX.Y.Z` tag → GitHub Actions 自动构建并发布 Release。
- `infra-bundle` 打 tag 时会汇总各仓 wheels，生成 `SHA256SUMS` 并发布；消费者只认它。
- 包间依赖使用兼容区间 `~=X.Y.Z`，精确组合由 `infra-bundle/versions.toml` 负责。

## 工作区管理（GitMove）

本工作区由 GitMove 管理，清单是根目录 `workspace.toml`（由本仓跟踪）。

```powershell
$gm = "D:\Project\GitMove\gitmove-v2\target\release\gitmove-core.exe"

& $gm -C D:\Project\infra ws status        # 9 个成员的 HEAD / 脏状态
& $gm -C D:\Project\infra audit --all      # 体积与健康
& $gm -C D:\Project\infra changes          # 跨仓未提交改动
& $gm -C D:\Project\infra rev log          # 跨仓修订时间线
& $gm -C D:\Project\infra commit -m "..."  # 记录各成员 HEAD（跨仓锚点）
& $gm -C D:\Project\infra checkout <id>    # 整体回滚到某次修订
& $gm -C D:\Project\infra asset backup     # 双盘 restic 备份
& $gm -C D:\Project\infra mcp              # MCP server（stdio）
```

restic 密码在 `D:\Project\_archive\restic.pass`，不在任何仓库内。

## 规范库（agent-runtime-spec）

- 唯一真源：`D:\Project\agent-runtime-spec`（`MyLoveou/agent-runtime-spec`）。
- 本工作区的 `.dsh/` / `.cursor/` / `.codex/` 由该库的装配单 `projects/infra/assembly.json` 导出，**不入库**（生成物）。
- 更新方式：先 `git -C D:\Project\agent-runtime-spec pull`，再在规范库根目录执行
  `& .\.dsh\skills\project-assembly\scripts\assemble.ps1 -Project infra -Target D:\Project\infra`；
  内容有冲突时加 `-Force`。
- 不要直接改 `.dsh` / `.cursor` 里的文件——先改规范库，再重新导出。

## 约定
- 改代码前先确认改哪个仓；不再有"改一处跑全量"的 monorepo。
- 根仓只提交清单，成员仓各自提交；旧仓历史保留在 `D:\Project\_archive\infra.git`（bare mirror）。
- 代码不加 `#` 注释，用 docstring 表达意图。
- 各仓独立版本；跨仓升级先改依赖区间，再发依赖方。
### 修订与回滚

- `commit` 只在有改动时创建修订；修订会把 9 个成员的 HEAD 一并记入 `workspace.lock.toml`。
- `checkout <id>` 会让成员进入 detached HEAD；回滚后在各仓执行 `git switch main` 回到主线。
- 修订默认不提交成员仓的脏改动；要让成员一起提交需显式传 `--members`。