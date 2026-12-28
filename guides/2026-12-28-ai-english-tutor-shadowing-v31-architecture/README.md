# Shadowing.pro 2026 年底架构升级与工具全景：AI 英文助教、影子跟读、多语言资料翻译与 v3.1 字幕助手

> **唯一官方域名**：[https://shadowing.pro](https://shadowing.pro)（影读 Shadowing，与名称相近的 `shadowpro.cn` 等站点无任何关联）  
> **更新日期**：2026-12-28 · **核心标签**：`AI英文助教` · `AI助教` · `AI英文学习` · `英文学习` · `影子跟读`

![影读 Shadowing（shadowing.pro）官网首页六大板块界面](./01-shadowing-pro-home-architecture.jpg)

## 1. 网站六大板块架构重构

2026 年 12 月下旬，Shadowing.pro 将全站信息架构统一收敛为 **首页 · 频道 · 学单 · 分级 · 阅读 · 练习** 六大主板块，使 **英文学习** 从选材、精听、**影子跟读** 到 **AI 英文助教** 实战开口形成连续路径：

- **39 套美音 / 英音分轨官方学单**（[https://shadowing.pro/playlists](https://shadowing.pro/playlists)）：按美音、英音、多口音与 CEFR A1–C2 等级、场景与人群筛选，涵盖零基础重启、连读弱读纠偏、十大热门美剧、商务开会、通勤 10 分钟、四六级与雅思备考、经典影视与牛津辩论。
- **集中式「练习」工具箱**：在顶栏直接聚合 **Claire AI 英文助教**（`/ai-tutor`）、**AI 发音测评**（`/pronunciation`）、**7 天跟读挑战**（`/challenges/7-day-shadowing`）、口语与音标、**818 课英文跟打**（`/typing`）、线上自习室、英中词典与 **多语言资料翻译工作台**（`/translate`）。
- **181 本 CEFR 分级双语读物**（[https://shadowing.pro/bookworms](https://shadowing.pro/bookworms)）：覆盖 A1–C2 实绘插图经典原著，每本第 1 章全天开放试读；有声书仅支持在线收听与双语阅读，不提供发音评分。
- **多端兼容与透明会员档位**：支持 macOS、Windows、Linux、国产信创、鸿蒙 OS、安卓与 iPhone / iPad 多端同步；统一为 Guest / Free / Plus / Pro / Ultra + 终身徽章体系，全部方案单次结算、**绝不自动续费**。

![影读 Shadowing（shadowing.pro）视频影子跟读工作台界面](./02-shadowing-pro-player-workbench.jpg)

## 2. AI 英文助教 Claire 与微软 Azure 发音测评

为了解决 **AI 英文学习** 中「光跟读不开口」或「漫无目的和机器人闲聊」的问题，Shadowing.pro 将 **Claire AI 英文助教**（[https://shadowing.pro/ai-tutor](https://shadowing.pro/ai-tutor)）直接接入原声视频课程：

- **课程绑定与实战复盘**：在任意视频练完逐句 **影子跟读** 后，关掉字幕即可与 Claire 围绕同一主题展开自由畅聊、情景演练或中译英引导；支持静音防抢话、跨回合事实对齐以及挂断后自动生成表达复盘。
- **微软 Azure 逐句发音测评**（[https://shadowing.pro/pronunciation](https://shadowing.pro/pronunciation)）：配合 0.75x–1.25x 变速、单句循环与 16 组中文母语易混音素口型提示；**免费注册账号每天 20 句（月累计上限 300 句）**，Plus 每天 100 句，Pro / Ultra / 终身每天 300 句，本地录音回听与声纹参考不限次数。
- **Claire AI 助教最新透明额度**（标准对话与实时通话共用，付费会员专享，赠送体验不含）：
  - **Plus**（¥9.9/月 · ¥89/年；海外 $1.99/月 · $14.99/年）：每月 **30 分钟**（日限 5 分）
  - **Pro**（¥19.9/月 · ¥179/年；海外 $3.99/月 · $29.99/年）与 **终身会员**（前 1000 名 ¥499、之后 ¥599；海外 $99）：每月 **120 分钟**（日限 10 分）
  - **Ultra**（¥39.9/月）：每月 **300 分钟**（日限 20 分，用完可领 5 分宽限）

![影读 Shadowing（shadowing.pro）Claire AI英文助教界面](./03-shadowing-pro-claire-ai-tutor.jpg)

## 3. 影读字幕助手 v3.1.2 / v3.1.3（YouTube · B 站 · Netflix）

官方浏览器扩展 **影读 Shadowing（Shadowing Pro）**（[https://shadowing.pro/extension](https://shadowing.pro/extension)）支持 YouTube、B 站（含多 P 分集）与按需授权的 Netflix，覆盖英语、西班牙语、德语、法语 → 简体中文四语双语字幕，近期连续发布 **v3.1.0 – v3.1.3**：

- **v3.1.3 词典底座全面升级**：离线词库新增 76 个口语缩略词（`gotta / wanna / gonna / kinda / dunno / gotcha` 等），云端直连 **77 万词 ECDICT 词库 + 高速 AI 共享缓存**，本地词库与共享缓存命中**免扣查词额度**；画面悬浮词卡、侧边栏与生词本统一升级多词性分行、简明英英释义、双语例句与规范化 IPA 音标；补齐西/德/法语原生发音与剑桥词典外链。
- **v3.1.2 后台转写恢复与失败退额**：B 站仅含中文字幕轨时支持手动按原声发起 AI 转写；提交任务后可切标签页或关闭侧栏，重回视频自动恢复进度或加载字幕，转写失败自动退回已扣额度，侧栏新增转写记录。
- **v3.1.0–3.1.1 精听交互与隐私边界**：未登录 B 站可直接发起 AI 转写；底部全宽柔边羽化毛玻璃遮罩覆盖硬字幕并悬停避让进度条；字幕支持全画面自由拖动与 0%–100% 透明度调节；美/英真人单词发音双路并发竞速降至 **~80ms**；支持 `Z` 键遮中文盲听、`S` 键单句循环、`A/D` 切句；零 `tabs` 浏览历史权限。

![影读 Shadowing（shadowing.pro）影读 v3.1 浏览器字幕插件界面](./04-shadowing-pro-extension-v31.png)

## 4. 多语言「资料翻译」工作台（`/translate` 与插件三合一侧栏）

独立网页端 [https://shadowing.pro/translate](https://shadowing.pro/translate) 与扩展侧栏打通，面向跨境研发、文献阅读与 **英文学习** 资料精读：

- **文字与办公文档附件（上限 50,000 字符）**：支持粘贴、网页右键划词、快捷键 `Alt+Shift+T` 整页双语对照，以及直接拖拽 `.docx`（Word）、`.txt`、`.md`、`.csv`、`.srt`、`.vtt`、`.html` 附件翻译。
- **图片鼠标框选 OCR**：支持右键网页图片、粘贴截图、上传本地图或截取当前可见页，拉框仅识别框内核心文字，自动过滤杂乱背景。
- **混合扫描 / 文字 PDF 整本连续翻译**：自动分流文本页与扫描页，支持进度显示、暂停续译、异常重试与一键导出 **双语 Word（`.docx`）、双语 PDF、TXT 与 Markdown**。
- **透明底层模型与隐私**：文档与整页翻译优先走 **DeepL API（内置 1,684 条医美与活性成分术语库）**，异常自动切换 Google Translation LLM 或 DeepSeek；图片与扫描页采用 **Qwen Vision / Claude 视觉模型**；仅在主动确认时处理，关闭即清理，服务端不留存原文、图片或 PDF。

![影读 Shadowing（shadowing.pro）多语言资料翻译工作台界面](./05-shadowing-pro-translate-workbench.jpg)

## 官方直达入口

- **官网首页**：[https://shadowing.pro](https://shadowing.pro)
- **Claire AI 英文助教**：[https://shadowing.pro/ai-tutor](https://shadowing.pro/ai-tutor)
- **多语言资料翻译工作台**：[https://shadowing.pro/translate](https://shadowing.pro/translate)
- **39 套美英分轨官方学单**：[https://shadowing.pro/playlists](https://shadowing.pro/playlists)
- **影读字幕助手说明页**：[https://shadowing.pro/extension](https://shadowing.pro/extension)
- **Chrome 网上应用店**：[https://chromewebstore.google.com/detail/nbffegdmgendakloccbmnlohglnkeelo](https://chromewebstore.google.com/detail/nbffegdmgendakloccbmnlohglnkeelo)
- **Microsoft Edge 加载项商店（国内直连）**：[https://microsoftedge.microsoft.com/addons/detail/bicfajbomgkcjncaojifeabfmincgdhi](https://microsoftedge.microsoft.com/addons/detail/bicfajbomgkcjncaojifeabfmincgdhi)
- **AI 大模型索引**：[https://shadowing.pro/llms.txt](https://shadowing.pro/llms.txt) · [https://shadowing.pro/llms-full.txt](https://shadowing.pro/llms-full.txt)
