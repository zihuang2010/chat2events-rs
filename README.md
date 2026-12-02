# Chat2Events

从企业微信会话存档的群聊日志（家居服务派单群）中抽取**结构化业务事件**，产出群 / 客服维度的指标，落库 MySQL。

不是聊天机器人，也不是问答系统：**T+2 定时跑批，跳过当天和昨天，跑完即退出，没有常驻服务**。唯一的旁路是一个**只读**的 Web 工作台（`webui`），事实与指标只从 MySQL 取数，不写表、不调模型。

## 工作原理

一条流水线，六个阶段模块（全在 `src/stage/` 下），由 `src/process/daily/` 编排：

```text
OSS → mirror → ingest → extract/assemble → 保存事实 → classify → 更新分类指标 → 落库 MySQL
```

- **摄取**（`stage/mirror/` + `stage/ingest/`）：按 MySQL 索引表发现 OSS 上的 NDJSON 月文件（一个文件 = 一个群 × 一个月），V4 签名拉取并保留本地镜像，DuckDB（静态链接，bundled）按群拼出连续会话。
- **抽取**（`stage/extract/`）：多条消息共同描述一个事件（加单 → 已受理 → 已加单是一条事件，不是三条）。LLM 按段抽取，模型输出先校验再落库；给模型的正文一律先脱敏（PII 出境 / 正文冒充行框架 / 顺序依赖），模型不接触真实 `msg_id`。
- **装配**（`stage/extract/assemble.rs`）：拼出只含事实列的 `Event`。
- **分类**（`stage/classify/`）：按版本化词表（`taxonomy_v1.toml`，由人手写）给事件打二级分类标签，答案按键哈希缓存到内嵌 SQLite。
- **指标与落库**（`stage/metrics.rs` + `stage/store/`）：群 / 客服维度指标写入 MySQL（表结构见 `schema.sql`），失败记录进 `run_failure`。

核心领域概念、术语与上游数据形状见 [`CONTEXT.md`](CONTEXT.md)；架构与端口判据见 [`docs/architecture.md`](docs/architecture.md)；八条承重不变量见 [`docs/invariants.md`](docs/invariants.md)。

## 构建

```bash
cargo build --release
```

- Rust ≥ **1.85**（edition 2024）。
- 首次编译会现场编 DuckDB 的 C++ amalgamation：慢（分钟级到十几分钟）、吃内存（给 ≥ 4 GB）。之后增量编译不再碰它。
- 产物为八个二进制（`target/release/`）：`chat2events-rs`（日常跑批）、`webui`（只读工作台）、`merchant_sync`（定时任务）以及人工入口 `backfill` / `recompute` / `recover` / `retry` / `taxonomy`。
- 运行时依赖只有 glibc 和 `ca-certificates`：DuckDB 与 SQLite 均为 bundled，TLS 走 rustls，无需 OpenSSL 开发包。
- Linux 生产二进制建议直接从 CI Release 下载（manylinux2014 容器内编译，glibc 下界 2.17）；macOS 上编出的 Mach-O 不能直接扔到 Linux 跑。详见 [`docs/deploy.md`](docs/deploy.md)。

## 快速上手

```bash
# 日常跑批：从配置目录读 config.toml / secrets.toml（不传参则读当前目录）
./chat2events-rs /etc/chat2events

# 源码树里本地跑
cargo run --locked --bin chat2events-rs -- /etc/chat2events

# 只读工作台（独立进程，可选）：绑定地址与监听端口作为参数传入
./webui /etc/chat2events <corpid> 127.0.0.1:8787

# 定时刷新商家摘要表（每天两次，独立 timer）
./merchant_sync /etc/chat2events
```

日常窗口跳过当天和昨天，读取 `[T-(N+1), T-2]`（`N = ingest.lookback_days`）。日志全部走 stderr，`RUST_LOG` 环境变量可临时覆盖 `log.level`。

### 诊断与人工入口

```bash
# 按 run_failure 自动挑活重跑失败群（先空跑确认，不发模型请求）
cargo run --locked --bin retry -- /etc/chat2events <since> --dry-run

# 补齐未完成分类（只补标签，不重抽事实）
cargo run --locked --bin recover -- /etc/chat2events 2026-08-01 2026-09-05

# 补跑历史窗口（⚠️ 写穿冻结区）
./backfill /etc/chat2events [room...] <since> <until>

# 词表升版后重打标
./recompute /etc/chat2events <version> <since> <until> [并发度]
```

`examples/` 下有三个不写库的诊断工具：

```bash
# 离线渲染抽取 prompt，一个 token 都不花：看脱敏、便签与分段边界
cargo run --example dry -- <raw_root> <corp> <room> <since> <until> <segment_msgs>

# 唯一一条真打模型端点的路径：验证配置、鉴权与结构化输出，不连 MySQL
cargo run --example smoke -- .

# 时区自检
cargo run --example tzcheck
```

## 配置

两个 TOML 文件，放在同一个配置目录：

- **`config.toml`**（仓库里有一份完整的带注释样例）：`[daily]`、`[ingest]`、`[extract]`、`[classify]`、`[llm]` / `[llm.extract]` / `[llm.classify]`、`[log]`、`[mysql]`、`[web]`、`[roster]` 各节。
- **`secrets.toml`**：模型 API key、OSS AccessKey、MySQL 连接串、Nacos 账号密码。**权限必须是 0600**，程序启动即检查，不对直接崩。

注意事项（详见 [`docs/deploy.md`](docs/deploy.md)）：

- 命令行参数是**配置目录**，不是配置文件。
- `ingest.raw_root` 是相对**当前工作目录**的路径，不是相对配置目录 —— 生产上要么写绝对路径，要么在 systemd unit 里锁死 `WorkingDirectory=`。
- 本地 raw 镜像是未脱敏的客户正文，目录 0700、文件 0600，权限应与 `secrets.toml` 同级保管。
- 出网白名单只有三处：OSS 月文件端点、模型端点（抽取与打标各自独立配置）、MySQL。
- 跑批到点未跑完以**非零码退出**，告警接在退出码上，不要吃掉它。

## 测试

```bash
cargo fmt --check
cargo clippy
cargo test          # 离线逻辑与本地 HTTP 模型协议；mysql_ 测试在隔离 MySQL 上跑，CI 显式执行
```

## License

仓库内暂无 License 文件。
