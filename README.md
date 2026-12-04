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

- 两个 workflow 均为 `active`，cron `*/10` 已生效
- 9 个 repository secrets 已全部写入（值取自本机 `~/.oci/config`、`oci_api_key.pem`、`retry.sh`、`~/.ssh/oci_prysm.pub`）
- `workflow_dispatch` 试跑通过：`attempt 1..6` 全部 `out of capacity`，正常退出，`LAUNCHED=false`
- 本机 `watch.sh` 未在运行；开机自启项已改名为 `oci-a1-watch.vbs.off`

## 文件

```
.github/workflows/grab-2c12g.yml   2 OCPU / 12 GB / 100 GB  每 10 分钟，单次最多 6 次尝试
.github/workflows/grab-4c24g.yml   4 OCPU / 24 GB / 200 GB  每 10 分钟，单次最多 6 次尝试
```

单次运行内部循环 6 次 × 30–40 秒，所以有效频率约 90 秒一次。`TooManyRequests` 额外退避 30 秒；`LimitExceeded` / 鉴权 / 参数错误直接 exit 1，不再浪费请求。

## 一、准备仓库

1. 在 GitHub 新建仓库。**建议 public**：私有仓库每月只有 2000 Actions 分钟，这个任务一天约 150 次 × 1 分钟 ≈ 4500 分钟/月，会超额；public 仓库不计分钟。
2. 把 `.github/workflows/` 整个目录推到仓库的**默认分支**（schedule 只认默认分支）。
3. Settings → Actions → General，确认允许 Actions 运行（public 仓库默认允许）。

仓库里不要放任何密钥，全部走 Secrets。

## 二、配置 Secrets

Settings → Secrets and variables → Actions → New repository secret，逐个添加：

| Secret | 值从哪来 |
|---|---|
| `OCI_CLI_USER` | `C:\Users\zhaoc\.oci\config` 里的 `user=` |
| `OCI_CLI_FINGERPRINT` | 同上的 `fingerprint=` |
| `OCI_CLI_TENANCY` | 同上的 `tenancy=` |
| `OCI_CLI_REGION` | `us-phoenix-1` |
| `OCI_CLI_KEY_CONTENT` | `C:\Users\zhaoc\.oci\oci_api_key.pem` **全文**，含 `-----BEGIN/END PRIVATE KEY-----` |
| `OCI_COMPARTMENT_ID` | 等于 tenancy OCID |
| `OCI_SUBNET_ID` | `retry.sh` 里 `SUBNET=` 的值 |
| `OCI_IMAGE_ID` | `retry.sh` 里 `IMG=` 的值 |
| `SSH_PUBLIC_KEY` | `C:\Users\zhaoc\.ssh\oci_prysm.pub` 的内容（`ssh-ed25519 ...` 一行） |

AD 列表写在 workflow 的 `ADS` 里（`DFSB:PHX-AD-1..3`），轮转顺序和本地脚本一致。

## 三、启动

Actions → 左侧选 `grab-a1-2c12g` → Run workflow。跑一次确认日志正常：

- `attempt 1 @ DFSB:PHX-AD-1: out of capacity` → 正常，等下一次 cron
- `LAUNCHED prysm-2c12g ocid1.instance...` → 抢到了，随后会自动执行清理重复 + 禁用自己
- `::error::fatal error` → 配额/鉴权问题，去控制台核对，修好后重新启用 workflow

`grab-a1-4c24g` 同样手动跑一次确认。

## 四、停掉本地那一套

两套同时跑 = 双倍请求 + 双倍限流，跨机器没有互斥锁，只能靠第 3 层事后清理。上 Actions 后务必：

```powershell
# 停掉正在跑的本机看门狗
New-Item -ItemType File C:\Users\zhaoc\.oci\stop.flag -Force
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
