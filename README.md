# OCI A1 抢机 · GitHub Actions 版

两个 workflow，各自抢一台，抢到后自动自我禁用。防重复共四层：

| 层 | 机制 | 防的是什么 |
|---|---|---|
| 0 | 本机 `watch.sh` / 启动项 VBS 停掉 | 两个轮询器同时打，跨机器无法互斥 |
| 1 | `concurrency: group: grab-a1-<label>` | 同一仓库两次运行重叠（cron 延迟导致的自我撞车） |
| 2 | 每次尝试前 `instance list --display-name` 查云端 | 账号里已经有同名实例时不再创建 |
| 3 | 成功后 `Terminate duplicates, keep the oldest` | 极端竞态下多开的那台，自动保留最早、终止其余 |
| 4 | 成功后 `gh workflow disable` | 忘了手动关，每 10 分钟再开一台（maoucodes 项目的坑） |

## 部署状态（2026-12-05）

仓库 <https://github.com/MasterLaters/oci-a1-actions>（public）已建好并推送：

- 两个 workflow 均为 `active`，cron `*/10`
- 9 个 repository secrets 已全部写入（值取自本机 `~/.oci/config`、`~/.oci/oci_api_key.pem`、`~/.oci/retry.sh`、`~/.ssh/oci_prysm.pub`）
- `workflow_dispatch` 试跑通过：`attempt 1..6` 全部 `out of capacity`，正常退出，`LAUNCHED=false`
- 本机 `watch.sh` 未在运行；开机自启项已改名为 `oci-a1-watch.vbs.off`

### 日志脱敏

public 仓库的运行日志人人可看，所以 workflow 第一段就定义了 `redact()`：

- OCID 压成前缀形式 `ocid1.instance.oc1.phx.<redacted>`
- 报错不再打印 OCI 原始输出，只留错误码：`::error::fatal error (LimitExceeded)`
- request-id、UUID 一并打码

密钥本身始终只在 Secrets 里：代码只引用名字，日志里自动显示为 `***`。

## 文件

```
.github/workflows/grab-2c12g.yml   2 OCPU / 12 GB / 100 GB  每 10 分钟触发；单次运行持续 320 分钟
.github/workflows/grab-4c24g.yml   4 OCPU / 24 GB / 200 GB  每 10 分钟触发；单次运行持续 320 分钟
```

单次运行按**时长**循环（`MAX_SECONDS: '19200'`，即 320 分钟，job 超时 340 分钟留余量），所以被限流退避也不会提前撞超时。

## 规格策略：先小后大

容量总是先出现在小规格上，所以每个 workflow 按尝试次序交替提问：

| workflow | 奇数次尝试 | 偶数次尝试 | 最终目标 |
|---|---|---|---|
| grab-a1-2c12g | 1 OCPU / 6 GB / 50 GB | 2 OCPU / 12 GB / 100 GB | 2C / 12G / 100G |
| grab-a1-4c24g | 2 OCPU / 12 GB / 100 GB | 4 OCPU / 24 GB / 200 GB | 4C / 24G / 200G |

任何一次命中后，`Escalate to target spec` 会：停实例 → 改 `shape-config` → 扩引导卷 → 启动。改配置有 1–2 分钟停机；扩容失败不会把实例丢在停机状态，它按当前规格继续跑，下一轮 run 会再试。

## 节流

运行内每 45 秒一次创建请求，每 20 次重查一次云端同名实例。被限流（`TooManyRequests`）时指数退避：`INTERVAL` → 2× → 封顶 3×，任何非限流回应都会重置回基线。启动时有 0–20 秒随机抖动（`JITTER_MAX`），避免两个 workflow 同拍互撞。`LimitExceeded` / 鉴权 / 参数错误直接 exit 1，不再浪费请求。

cron 只是兜底：一次 run 提前死了，下一轮 10 分钟内接上。

**真正的连续性靠 run 自己接力**：跑满 320 分钟仍没容量时，`Chain the next run` 用 `curl` 直接 POST `/actions/workflows/<file>/dispatches` 拉下一轮，所以前后几乎无缝，不依赖 cron 是否触发（实测新仓库的 cron 稀疏到几个小时才来一次，曾出现 1.4 小时空档）。条件写成 `always() && LAUNCHED != 'true'`，job 撞超时被 cancel 也能接上。

注意两点，否则接力会静默失败：

- 这个步骤没有 checkout，`gh workflow run` 会报 `fatal: not a git repository`，所以直接用 API，不要用 gh
- 仓库 Settings → Actions → General 的 Workflow permissions 必须是 **Read and write**，否则 `GITHUB_TOKEN` 调 dispatch 会 403（workflow 里的 `permissions: actions: write` 只申请、不能突破仓库级设置）

抢到实例后走另一条分支：清重复 → 升级规格 → 通知 → 自动 `disable`，不会再接力。升级那步若失败，`disable` 会被跳过，下一轮 run 检测到同名实例后会再升级一次。

## 通知（可选）

加一个 `DISCORD_WEBHOOK_URL` secret（Discord 频道 → Integrations → Webhooks → Copy URL）就会在抢到并升级后发一条消息；不配这个 secret 则跳过，不报错。

## 一、准备仓库

1. 在 GitHub 新建仓库，**必须是 public**：私有仓库每月只有 2000 Actions 分钟，而实测单次 4–5 分钟、每台 144 次/天，两台约 1300 分钟/天，额度一天半就用光，之后 schedule 会被静默停掉并按分钟计费；public 仓库不计分钟。
2. 把 `.github/workflows/` 整个目录推到仓库的**默认分支**（schedule 只认默认分支）。
3. Settings → Actions → General，确认允许 Actions 运行（public 仓库默认允许）。

仓库里不要放任何密钥，全部走 Secrets。

## 二、配置 Secrets

Settings → Secrets and variables → Actions → New repository secret，逐个添加：

| Secret | 值从哪来 |
|---|---|
| `OCI_CLI_USER` | `~/.oci/config` 里的 `user=` |
| `OCI_CLI_FINGERPRINT` | 同上的 `fingerprint=` |
| `OCI_CLI_TENANCY` | 同上的 `tenancy=` |
| `OCI_CLI_REGION` | `us-phoenix-1` |
| `OCI_CLI_KEY_CONTENT` | `~/.oci/oci_api_key.pem` **全文**，含 `-----BEGIN/END PRIVATE KEY-----` |
| `OCI_COMPARTMENT_ID` | 等于 tenancy OCID |
| `OCI_SUBNET_ID` | `retry.sh` 里 `SUBNET=` 的值 |
| `OCI_IMAGE_ID` | `retry.sh` 里 `IMG=` 的值 |
| `SSH_PUBLIC_KEY` | `~/.ssh/oci_prysm.pub` 的内容（`ssh-ed25519 ...` 一行） |

AD 列表写在 workflow 的 `ADS` 里（`DFSB:PHX-AD-1..3`），轮转顺序和本地脚本一致。

## 三、启动

Actions → 左侧选 `grab-a1-2c12g` → Run workflow。跑一次确认日志正常：

- `attempt 1 @ DFSB:PHX-AD-1: out of capacity` → 正常，等下一次 cron
- `LAUNCHED prysm-2c12g ocid1.instance.oc1.phx.<redacted>` → 抢到了，随后会自动执行清理重复 + 禁用自己
- `::error::fatal error (LimitExceeded)` 这类带错误码的行 → 配额/鉴权问题，去控制台核对，修好后重新启用 workflow

`grab-a1-4c24g` 同样手动跑一次确认。

注意 GitHub 的 cron 是 best-effort：新仓库的第一个定时任务可能等 20–60 分钟才被调度，之后高峰期也会推迟几分钟到几十分钟。

## 四、停掉本地那一套

两套同时跑 = 双倍请求 + 双倍限流，跨机器没有互斥锁，只能靠第 3 层事后清理。上 Actions 后务必：

```powershell
# 停掉正在跑的本机看门狗
New-Item -ItemType File "$env:USERPROFILE\.oci\stop.flag" -Force
# 取消开机自启（改名即可，想恢复就改回来）
Rename-Item "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\oci-a1-watch.vbs" oci-a1-watch.vbs.off
```

## 五、收尾

- **成功后两个 workflow 都会自我禁用**，Actions 页面会显示 disabled。想再抢（比如误终止了实例），手动 Enable 即可。
- GitHub 对**连续 60 天无提交**的仓库会自动停用 schedule，届时 Actions 页面会提示，点一下 Enable workflow 即可；或者偶尔提交一次。
- 抢到后实例是 PROVISIONING → RUNNING，公网 IP 会在控制台出现；`SSH_PUBLIC_KEY` 已经注入，直接用对应私钥登录。
- 想核对结果：
  ```bash
  oci compute instance list --profile APIKEY --compartment-id <tenancy> \
    --query 'data[].["display-name","shape","lifecycle-state"]' --output table
  ```
