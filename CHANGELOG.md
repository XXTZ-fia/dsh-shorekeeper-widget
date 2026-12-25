# 更新日志

本项目从上游 `dsh-whale-widget` 0.4.2 移植并独立发展，版本号从 **1.0.0** 重新起算。

## 1.3.0 — 双账本暗色记账面板、传输压缩与开屏协作

### 新增

- **双账本暗色毛玻璃记账面板**：点击右键菜单「- = 守岸人记账 = -」直接打开独立暗色面板（冰蓝微光描边，呼应守岸人视觉），原「预警与模型设置」收进右上角入口完整保留。
  - 顶部 3 张 KPI 卡：官方账户余额（含今日/7 日实扣）、OpenCode Go / 套餐消耗（7 日 Token + 折算省）、按实扣预计可用天数。
  - 4 个视图 Tab：`总览`（近 7 天堆叠对比柱状图 + 今日模型分布 + 来源计费分类一键切换）、`官方充值`、`OpenCode Go`、`明细`（实时搜索 + 按天分组）。
- **来源与计费分类追踪**：后端事件新增 `provider` 与 `billing`（`payg` 按量充值 / `plan` 订阅套餐 / `legacy` 旧记录），默认 `opencode-go` 为订阅套餐、`deepseek` 为按量充值，可在面板中一键切换并持久化。
- **桌面原生开屏协作**：检测到 `~/.dsh/shorekeeper-splash/splash.html` 存在时，在桌面端自动注入 `window.__dshskNativeSplash = true`，跳过挂件内黑幕与重复播放；预览按钮与 `dsh web` 浏览器端不受影响。

### 优化

- `/dsh-shorekeeper/widget.js` 启用 `gzip` 传输压缩 + `ETag` / `304 Not Modified`，实测传输体积 **1138.0 KB → 341.3 KB（压缩 70.0%）**。
- `STARTUP_ASSETS`、`image.png`、`bubble-img.png` 补齐 `ETag` / `304`，`bubble-img.png` 新增 `image/webp` 支持。
- `assets/bubble-money1.gif`（2641.0 KB）转为动图 `assets/bubble-money1.webp`（1057.5 KB，省 1.58 MB / 60%）。

### 修复

- 清理 `lib/index.js` 中空的 `DATA_CANDIDATES_TAIL` 及 16 处会拼出 `'undefined...'` 的失效路径兜底。
- 移除与 `shorekeeper.png` 完全重复的 `assets/shorekeeper-alt.png`（省 504.8 KB）。
- `tools/check.mjs` 新增 `README.md` 与 `package.json` 版本号一致性检查。

## 1.2.1 — 启动观感修复

### 修复

- **先看到主页面再播动画**：挂件要等「主界面判定 + 配置加载」才播，空窗里应用已经画出来了。
  现在由宿主在 `<head>` 内联一段最早执行的脚本先盖一层黑幕（桌面端是最前面的一条注入行），
  挂件在判定完成后接管或撤掉它；`skdw-intro-enabled=0` 的用户不会盖。实测黑幕在 7ms 出现、
  动画 190ms 接管，中间不再露出主界面。
- **动画结束硬切到主界面**：`.skf-root` 上有 `animation: ... both`，它一直占着 `opacity`，
  原来加的 `data-fading` 淡出被整条覆盖，最后直接移除图层。现在改为 rAF 手动补间：
  粒子散尽后 0.9 秒把界面渐显出来；点击跳过也是 0.38 秒淡出，不再瞬切。

### 变更

- 黑幕会认领宿主已经插入的那一层（`window.__skdwBootVeil`），不会叠出两层。
- 非聊天页面（插件市场等）1.2 秒内没有输入框就自动撤掉黑幕；另有 8 秒硬兜底。

## 1.2.0 — 完整启动编排

### 新增

- 启动动画补齐「守岸人主题」插件里的**整套编排**（不再只是播视频）：
  - 443 条矢量线稿按结构/中景/细节三批逐笔生长，黑底星尘衬底
  - `DeepSeek` 与「守岸人正在苏醒」自下而上渐显
  - 3.83s 睁眼硬切：闪光 + 下扫光 + 46 颗粒子爆发，线稿淡出、影片亮起
  - 「欢迎回来，漂泊者」逐字推入（位移 + 去模糊 + 沿行蓝色渐变）
  - 黑海岸标识 24 个部件自右向左拼装，`BLACK SHORES` 后淡入
  - 退场：画面采样成数千彩色光点，先扩散再向中心汇聚
- 播放速度 1.25×，与主题插件一致；`Esc` / 点击 / 跳过按钮立即结束。
- 线稿与标识数据（`sketch-paths.json` 40 KB、`logo-parts.json` 12 KB）与样式（`splash.css` 13 KB）
  由宿主路由按需下发，不占首屏体积。

### 变更

- 退场改为「粒子在黑底上散尽 → 整层淡出」：主题插件背后有循环背景，挂件背后是应用界面，
  直接透明会闪白。
- 原有「海报 + 两行文字」的简洁版保留为兜底：编排资源拉取失败时自动降级。
- 版本号 1.2.0。

## 1.1.0 — 启动影片

### 新增

- 启动动画从「静态立绘 + 进度条」升级为**守岸人睁眼影片**：闭眼特写 → 睁眼 →「守岸人正在苏醒」→
  「欢迎回来，漂泊者」，约 10 秒，播完淡出。
- 两档画质：`1600×900 / 60fps`（约 4.0 MB）与 `1280×720 / 30fps`（约 1.7 MB）。
  `auto` 按 `hardwareConcurrency` / `deviceMemory` / `saveData` 选档；设置面板可强制。
- **首帧海报先上屏**：黑底 + 定格画面，视频解码慢也不白闪、不黑屏。
- 起播 2.6 秒超时（停在海报上收场）、总时长 13.5 秒兜底；点击 / `Esc` / 空格 / 回车跳过。
- 播完主动释放视频解码器（`src` 置空 + `load()`）。
- `prefers-reduced-motion` 下**不下载视频**，只显示海报 1.6 秒。
- 检测到「守岸人主题」插件（`.dshsk-theme-on` / `.dshsk-root`）时主动让位，避免两段动画叠加。
- 新增设置项 `introQuality`（auto/hd/sd）与 `introText`；设置面板改为「画质 + 文字 + 预览」。

### 变更

- 影片与海报走独立路由 `/dsh-shorekeeper/startup-hd.mp4` / `startup-sd.mp4` / `startup-poster.jpg`，
  支持 HTTP Range 与长缓存，不再内嵌进 client bundle（避免首屏脚本 +3 MB）。
- 旧的 `introStyle` 三种样式选择退场，配置字段保留以兼容旧数据。

### 素材

- 影片来自《鸣潮》；角色与影像版权归库洛游戏（Kuro Games）。随包分发仅用于个人非商业的界面装饰，
  详见 `PROVENANCE.md`。若权利人要求，会立即移除。

## 1.0.0 — 首个独立版本

### 新增

- **启动动画**：打开 DSH 主界面时播放一段守岸人过场（星海底 + 立绘 + 标题 + 进度条），
  点击任意处或按 `Esc` / 空格 / 回车跳过；每个标签页只播一次，站内切页不重复。
  - 三种样式：`深海微光` / `星海夜幕` / `极简留白`
  - 时长 0.8–6.0 秒可调，默认 2.6 秒
  - 支持系统「减少动态效果」；开启后自动降级为 0.7 秒的静态过场
  - 入口：菜单 →「启动动画」开关 + 「设置」（时长 / 样式 / 预览）
- **备份与迁移**：菜单 →「备份与迁移」可把外观开关、泡泡配置、模型注册表与账本导出成一个 JSON，
  在另一台机器导入即可原样恢复。导出内容**不含任何密钥**（模型表里只有凭据名）。
  导入前会在同目录留一份 `*.before-import` 备份。
- **旧数据自动迁移**：首次启动时若发现上游 `dsh-whale-widget` 的数据（`.dshw-*` 文件、`whale-roles` /
  `whale-audio` / `whale-bubble-imgs` 目录），自动**复制**到本插件的新前缀下，不删旧文件、不覆盖已有新数据。
- **安装脚本** `install.ps1`：自动识别桌面端 / Web 形态，按当前形态给出可执行步骤。

### 变更

- 包名、插件 id、仓库名统一为 `dsh-shorekeeper-widget`；宿主插件名 `shorekeeper-balance-widget`。
- 路由前缀 `/dsh-whale/*` → `/dsh-shorekeeper/*`。
- 数据文件前缀 `.dshw-*` → `.skdw-*`；资源目录 → `shorekeeper-roles` / `shorekeeper-audio` / `shorekeeper-bubble-imgs`。
- 浏览器端全局前缀 `skdw*` / CSS 类 `skdwv*`，与上游并存时不打架。
- 环境变量 `DSHW_TRUSTED_HOSTS` / `DSHW_ADMIN_HOSTS` → `SKDW_TRUSTED_HOSTS` / `SKDW_ADMIN_HOSTS`。
- 立绘文件名 `DSniang1.png` / `DSniang02.png` → `shorekeeper.png` / `shorekeeper-alt.png`。
- 版本号 1.0.0；README / PROVENANCE / CHANGELOG 重写。

### 移除

- 上游 README 用的展示图（`DSH2.png`）—— 那是小鲸鱼题材，与本项目角色无关。

### 保留

- 上游 0.4.2 的全部既有能力：余额与峰谷定价、今日已用记账、每轮消耗、泡泡系统（模块 / 随机 / 图片 /
  并列加权）、提醒、音效与角色管理、多厂商余额与额度、Codex 本地统计等。
