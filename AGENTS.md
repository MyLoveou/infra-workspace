# infra 工作区

本目录是 **workspace 仓库**：只跟踪工作区清单（`workspace.toml`、`workspace.lock.toml`、`tools.toml`、`AGENTS.md`），9 个成员仓通过 `.gitignore` 排除，各自独立版本与发布。

## 仓库

| 目录 | 内容 | 依赖 |
|---|---|---|
| `infra-core/` | 配置 / 日志 / 错误 / 网络 | httpx |
| `infra-platforms/` | 站点适配器 + normalize + 注册表 | core |
| `infra-service/` | 资源池 + FastAPI + 后台补量 | core / platforms |
| `infra-media/` | `packages/` 下 media + metadata + watermark | core |
| `infra-audio/` | 音频 / 视频文案 | — |
| `infra-toolbox/` | `packages/` 下 system + catalog + release + novels + tools + schedule + netguard | core（netguard 零依赖） |
| `infra-web/` | `@infra/vue`、`@infra/design-review`（审查台基础设施，不含设计内容） | — |
| `infra-video/` | `@infra/video` | — |
| `infra-bundle/` | 元包 + 安装脚本 + 版本矩阵 + 文档 | 全部 |

`infra-toolbox/packages/infra-netguard` 是通用 IP 封禁基础能力：库 + CLI + 预设 + 一键脚本；Anthropic 只是内置预设。自 v0.6.0 起进入发布矩阵，详见包内 README。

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
- 一键发版：先改 `infra-bundle/versions.toml` 的 `version`（或 `python infra-bundle/scripts/release_bump.py --version X.Y.Z`），
  写 `infra-bundle/docs/releases/vX.Y.Z.md` 并提交，然后

  ```powershell
  cd infra-bundle
  python scripts/publish_release.py --dry-run   # 只检查
  python scripts/publish_release.py --yes       # 门禁 → 推送 → 打 tag → 等 Release 出齐
  ```

  脚本按 core → platforms → audio → media → toolbox → service → bundle 顺序发，最后一步才打 bundle tag，
  避免「bundle 要 wheel、wheel 要 bundle」的死锁。CI 会用 main 源码覆盖兄弟包，所以跨仓改动不必等对方发版。
- 包间依赖使用兼容区间 `~=X.Y.Z`，精确组合由 `infra-bundle/versions.toml` 负责。

## 外部工具（tools.toml）

根目录 `tools.toml` 是外部工具清单：别人写的完整应用（自带工作台），**不进发布矩阵**。
只收「与 infra 有数据交换契约」的工具；`ffmpeg` 这类纯依赖，以及工具内部已经管理的后端
（例如 Neiroha 自己的 CosyVoice / GPT-SoVITS 启动器）都不收——一个进程只能有一个管理者。

```powershell
infra-tools list                  # 清单里有什么、装没装
infra-tools info <id>             # 版本 / 许可 / 端口 / 谁在消费
infra-tools which <id>            # 可执行文件路径（给其他包和 agent 用）
infra-tools doctor                # 校验清单与本机安装状态
```

- 安装物在 `.tools/<id>/<version>/`，不入库；清单固定 `version` + `sha256`，升级必须走一次提交。
- 新增条目按 `infra-toolbox/packages/infra-tools/README.md` 的契约写。
- 两种形态：`desktop-gui`（有 `exe`，启动器拉起进程）与 `web-ui`（无 `exe`，启动器把解压目录当静态站点托管，必须写 `port` + `ui_url`）。
  同一个产品可以分两条登记，但只登记我们真正要管理的那一份；不完整的副本不进清单。
- `install / run / stop / serve` 已实现，GUI 是 `infra-toolbox/packages/infra-tools-ui` 的 Tauri 应用。
- 命令有两个来源：脚本侧 `pip install myloveou-infra[tools]` 提供 `infra-tools`；桌面侧是
  `infra-tools-ui` 打出的 `infra-launcher.exe`（自带 API，无需 Python）。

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

- `commit` 只在**根仓有未提交改动**时创建修订；否则报 `NOTHING_TO_COMMIT`。
  修订把 9 个成员的 HEAD 记入本地索引 `.gitmove/index.sqlite`（`.gitmove/` 不入库，所以修订不进 git 历史）。
- 成员有脏改动时 `commit` 会拒绝并列出成员名：要么先提交该成员，要么 `member commit <name>`，要么再执行一次同样的
  `commit` 明确只提交主仓。
- `checkout <id>` 会让成员进入 detached HEAD；回滚后在各仓执行 `git switch main` 回到主线。
- 修订默认不提交成员仓的脏改动；要让成员一起提交需显式传 `--members`。
