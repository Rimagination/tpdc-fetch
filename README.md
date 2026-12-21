<div align="center">
  <img src="./assets/banner.webp" alt="tpdc-fetch" width="100%" />

  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-0EA5E9?style=flat-square" /></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.8%2B-0EA5E9?style=flat-square" />
  <img alt="Unofficial" src="https://img.shields.io/badge/unofficial-community%20tool-64748B?style=flat-square" />

</div>

<div align="center">

# TPDC Fetch

**简体中文** · [English](./README.en.md)

**用自然语言检索国家青藏高原科学数据中心（TPDC）的数据集，比较时间范围、分辨率与访问条件，再下载获准使用的文件。**

[开始使用](#开始使用) · [访问权限](#访问权限) · [常见问题](#常见问题) · [任务示例](examples/)

</div>

<a href="./assets/desert-download-result.webp"><img src="./assets/desert-download-result-thumb.webp" width="620" alt="下载完成：43 个文件、7.3 MB，附数据说明、manifest 与引用"></a>

上图是一次沙漠分布数据下载结果。点开可核对文件数、数据说明和引用信息。

## 开始使用

需要 Python 3.8+ 和网络连接。公开检索可先做，下载前再按数据集要求登录或申请。把下面的安装指令发给支持 Skill 的 Agent。

```text
帮我安装 https://github.com/Rimagination/tpdc-fetch
```

### 先找数据

```text
查找覆盖青藏高原的土地覆盖数据，列出 ID、年份、空间分辨率和访问权限，暂不下载。
```

对照 TPDC 原始说明检查年份和覆盖范围。缺少投影基准时保留未知，再用 `status` 检查访问条件。

### 再下载已获授权的数据

> 使用tpdc-fetch下载中国1:200万沙漠分布图（1974）

## 这是什么

TPDC Fetch 是一个面向[国家青藏高原科学数据中心](https://data.tpdc.ac.cn)（TPDC）的 Skill：检索、筛选、查阅、下载数据集，一句话就能跑完，Claude Code、Codex、Cursor、ZCode、Qoder、WorkBuddy 等支持 Skill 的 AI Agent 均可直接调用。

**你不需要知道数据集 ID，也不需要记 FTP 地址、端口和账号。**

## 能做什么

| 你想要 | 你可以这样说 | 它会做什么 |
|---|---|---|
| 登录一次，之后全自动 | “我登录一下，别的你自己来” | `auth` 起浏览器拿令牌并保存；过期自动重登 |
| 找数据 | “搜 TPDC 的沙漠分布数据” | 返回 ID、访问级别、作者、DOI |
| 判断能不能下 | “这个数据集我的账号能下吗？” | `status` 三段探测（无登录→登录→FTP），输出结论与依据 |
| 看说明 | “这个数据集的投影是什么？” | 读 `description`，原样输出，不猜 datum |
| 下开放数据 | “把 `122c9ac2...` 下到 `./data`” | 免登录 FTP，分段、续传、进度条 |
| 下登录数据 | “用我的 Cookie 下这个数据集” | `--cookie` 或 `TPDC_COOKIE`；会话 Cookie 读不到时用 `--token` / `TPDC_TOKEN` |
| 引用 | “给我这个数据集的 BibTeX” | `CITATION.txt` / BibTeX |

## 你会得到什么

- `DATASET_DESCRIPTION.md` — TPDC 原始数据说明；
- `manifest.json` — ID、DOI、访问级别、逐文件大小 / SHA256；
- `CITATION.txt` — 可直接粘贴的引用。

## 访问权限

| 级别 | 含义 | 工具怎么做 |
|---|---|---|
| **A** | 开放，免登录 | 直接拿 FTP 账号下载 |
| **B** | 需要登录 | 用浏览器 Cookie：`--cookie` 或 `TPDC_COOKIE`；Cookie 是 httpOnly 时改用 Bearer 令牌：`--token` 或 `TPDC_TOKEN` |
| **C** | 需要申请 | 只给页面链接，不绕过申请 |

标签不等于实际权限：有的 B 类数据集登录后仍会返回「未查询到对应 FTP 账户」——那说明还需要单独申请，登录本身不够；也有的 C 类数据集对已授权账号可以直接下。以接口实际返回为准，工具会把服务端原因原样报出来。拿不准就用 `status <id>` 探测一遍，它会区分「无权限」和「服务端瞬时错误」这两种看起来一样的东西。

## 使用边界

非官方工具，与 TPDC 无隶属关系；用的是网页内部接口，可能随时变更；不绕过登录/申请。密码永不经过工具——登录发生在 TPDC 自己的页面上；`auth` 只把几小时有效的会话令牌存在本机 `~/.tpdc-fetch/credentials.json`（`auth --logout/--purge` 随时清除），不运行 `auth` 则凭据只在内存里、不落盘；实时面板与登录浏览器只绑定 127.0.0.1。数据版权与引用以 TPDC 页面为准。

## 进度与命令行

**显示进度条：**

> 显示tpdc-fetch下载任务实时面板

加 `--panel` 会起一块本机实时面板（只绑定 127.0.0.1），分段进度、已传文件数、写入速度一目了然；终端进度条照常（`--no-progress` 可关闭）。已经在跑的下载也能单独监视：`python scripts/progress_panel.py --dir ./data`：

<a href="./assets/progress-panel.webp"><img src="./assets/progress-panel-thumb.webp" width="480" alt="tpdc-fetch 下载任务实时面板"></a>

也可以直接用命令行（Python 3.8+，无第三方依赖）：

```bash
python scripts/tpdc.py search "沙漠" --limit 10
python scripts/tpdc.py meta <metadataId>
python scripts/tpdc.py auth          # 登录一次，令牌自动保存、过期自动重登
python scripts/tpdc.py status <metadataId>   # 我的账号到底能不能下这个数据集
python scripts/tpdc.py download <metadataId> --out ./data
```

常用参数：`--workers 4`、`--include/--exclude`、`--metadata-only`、`--dry-run`、`--sha256`。

## 常见问题

**为什么慢？** 本项目以往观察到白天限速，单连接约 100 KB/s，4 路约 0.4 MB/s；02:00–10:00 更快。

**为什么只有 4 路？** 项目遇到过每 IP 最多 5 个连接的限制，第 6 个会 `421`。

**为什么没有 `.prj`？** 数据集本身没带；说明只写“大地坐标系”，没有 datum。工具不猜。

**中断了怎么办？** 重跑同一条 `download`，完成的跳过，`.seg` 续传。

## 许可证

MIT · [LICENSE](LICENSE) · 详细用法见 [SKILL.md](SKILL.md)

## 免责声明

- **非官方工具**：本项目与国家青藏高原科学数据中心（TPDC）及其运营方无任何隶属、合作或认可关系；"tpdc-fetch" 仅为社区贡献的第三方辅助工具。
- **按现状提供**：本工具不附带任何明示或默示的担保。作者与贡献者不对因使用本工具导致的任何直接或间接损失负责，包括但不限于数据缺失或错误、下载中断、时间损失、账号受限等。使用前请通过 `verify` 自行核验数据完整性，重要用途请以 TPDC 官方渠道重新获取为准。
- **接口可能失效**：工具依赖 TPDC 网页端内部接口，站点改版可能随时导致功能失效，作者无义务保证其持续可用。
- **遵守站点规则**：使用即表示你同意遵守 TPDC 的服务条款、数据使用协议与版权声明。数据的授权范围与引用方式以 TPDC 官方页面为准；请合理控制并发与频率，不将工具用于批量爬取、转售或任何绕过访问控制的用途。需要申请的数据请走官方申请流程。
- **凭据自担**：通过 `auth` 保管的会话令牌、你手动传入的 Cookie 均由使用者自行保管；因凭据泄露或账号共享造成的后果由使用者承担。
- **联系**：若 TPDC 方认为本工具影响其服务，或内容有不妥之处，请提 issue 联系，我们会及时调整或下架相关功能。

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Ftpdc-fetch&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/tpdc-fetch">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Ftpdc-fetch&type=date&legend=top-left)
