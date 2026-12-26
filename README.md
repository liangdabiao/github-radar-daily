# GitHub New-Project Daily Radar Publisher

独立项目：**每天定时调研「刚刚冒出来的新项目」，补齐中文译名、核心表达与简介分析，生成静态站点并推送 EdgeOne Pages。**

只收录**近 7 天内新建且 ≥90 Star** 的「冒头新星」，不收 0 Star 空壳、老牌成熟项目与批量刷星仿冒仓库。通过 GitHub Search 的 `created:>... stars:>=90` 直接捞取真实有热度的项目，并用 fork / issue / 仓库体积 / 模板化描述等硬信号过滤刷星网络。四大栏目固定为：

1. 全能 AI 与效率工具
2. 电商与跨境运营
3. 自媒体与知识库
4. 开发者与 Agent 生态

依赖已全部整合到 `core/`，本仓库可独立运行，无需外部项目。


<img width="1803" height="1109" alt="image" src="https://github.com/user-attachments/assets/3a8516fd-92a9-4d88-8c63-9e7ddec589ba" />

## 怎样使用：
在 codex/workbuddy等 agent ，对Agent命令 :

制作定时任务和工作内容： GitHub - liangdabiao/github-radar-daily

## 自定义内容

对Agent命令修改内容:
目前挑选的项目不是我需要的，我想要的是 关于炒股的github项目

## 发布到免费Page

除了 发布到 edgeone，用户也可以选择发到 cloudflare，或者不发布（直接本地浏览器打开）.
目前我已经发布到网站：http://github-radar.liangdabiao.com/

## 快速开始

```shell
# 1. 准备 GitHub 令牌（只用于提高 API 配额，切勿提交）
gh auth token > .env   # 或写 .env 内容：GITHUB_TOKEN=你的令牌

# 2. 新星搜索 + 反刷星筛选 + 候选汇总 -> exports/publish/<日期>/candidates.json
python -X utf8 main.py collect --per-preset 12 --new-days 7 --min-stars 90

# 3. 为 candidates.json 中每个项目写中文文案 content_zh.json
#    字段：title_zh / tagline_zh / summary_zh / highlights_zh / translation_status
#    render 会把 exports/publish/ 下所有历史日期一并打包成可按日期查看的归档站点
python -X utf8 main.py render

# 4. 选择发布目标：EdgeOne / Cloudflare / 本地打开（默认 edgeone）
python -X utf8 main.py deploy --publish-to edgeone --project github-radar-daily
python -X utf8 main.py deploy --publish-to cloudflare --project github-radar-daily
python -X utf8 main.py deploy --publish-to local          # 不发布，直接用本地浏览器打开

# 或一次跑完 collect + render + deploy（同样支持 --publish-to）
python -X utf8 main.py daily --publish-to local
```

令牌从项目根目录 `.env` 的 `GITHUB_TOKEN` 读取，也支持环境变量。

| 发布目标 | 参数 | 凭据与行为 |
|---|---|---|
| EdgeOne（默认） | `--publish-to edgeone` | 本机 `edgeone` CLI 登录态，可选 `EDGEONE_API_TOKEN`；部署到 EdgeOne Pages |
| Cloudflare | `--publish-to cloudflare` | 在 `.env` 设 `CLOUDFLARE_API_TOKEN` 与 `CLOUDFLARE_ACCOUNT_ID`，或先运行 `npx wrangler login`；调用 `wrangler pages deploy` |
| 不发布 / 本地 | `--publish-to local` | 只生成 `site/index.html` 并用默认浏览器打开；加 `--serve` 启动 `http://127.0.0.1` 本地服务；`--no-open` 仅生成不打开 |

`render` 会把 `data.json` 内联进 `index.html`，所以 `file://` 直接双击打开也能完整显示四栏目卡片（浏览器在 `file://` 下会拦截 `fetch('data.json')`）。`daily --no-deploy` 等价于 `--publish-to local --no-open`（适合无头定时任务）。

## 按日期查看历史

`render` 自动扫描 `exports/publish/*/candidates.json` 生成归档：

- `site/archive/index.json`：可用日期列表（日期、项目数、四栏目数量）
- `site/archive/<日期>.json`：当天完整条目 + 中文文案
- 页面工具栏左侧的日期下拉框可切换任意已发布日；URL 加 `?date=YYYY-MM-DD` 可直接分享/打开指定日期
- 所有日期同时内联进 `index.html`，本地 `file://` 离线也能切换日期；每次部署整目录覆盖，历史归档随站点一起发布，无需额外维护

## 目录

| 路径 | 说明 |
|---|---|
| `main.py` | 入口：四栏目扫描、栏目去重筛选、中文文案合并、站点渲染、EdgeOne 部署 |
| `core/` | 整合的扫描与评分内核：预设赛道、GitHub 抓取、Star 快照、9 维评分、筛选与导出 |
| `config.json` | 运行时生成，含用户自定义配置（不提交） |
| `exports/publish/<日期>/` | 候选清单、中文文案、部署记录（不提交） |
| `site/` | 生成的静态站点（含 `archive/` 历史日期归档，不提交） |

## 筛选口径

- **硬门槛**：`created_at` 在 `--new-days`（默认 7）天内，且 `stars_total >= --min-stars`（默认 90）。0 Star 一律不收。
- **反刷星**：剔除 0 fork + 0 issue + 小体积模板仓库、`.github.io` 自动落地页、批量 SEO 描述与仿冒知名产品名的仓库。
- **增速优先、防霸榜**：排序按日增 Star（`stars_1d` / 连续快照差值，冷启动用创建以来日均增速）降序；不做跨天硬排除，新星爆发期每天都可能出现，但连续上榜按 `0.75^连续天数` 软衰减，热度放缓即自动让位。四栏目各取 `--per-preset` 个、跨栏目去重。
- 中文文案须覆盖全部上线项目，包含中文译名、一句话核心表达、2–3 句简介分析、亮点与来源依据；无证据写「待核对」。

## 安全

`.env`、`config.json`、`.edgeone/`、`data/`、`exports/`、`site/` 均已加入 `.gitignore`。不要提交 `GITHUB_TOKEN`、`EDGEONE_API_TOKEN`、`CLOUDFLARE_API_TOKEN`、个人配置或平台登录态。

## 致谢

项目参考学习了：[https://github.com/wangge-dev/github-radar](https://github.com/wangge-dev/github-radar)

特别致谢 [https://linux.do](https://linux.do) 社区支持。
