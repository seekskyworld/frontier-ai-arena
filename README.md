# Frontier AI Creative Showdown · 同题创意硬核实测

> **Codex CLI (`GPT-6.3-Astra · ultra`) vs Claude Code (`Fable 5.2 · max · 1M/128K`)**  
> 在完全一致的任务书、空工作区与客观验收标准下，展开 4 轮高难度开放工程与多模态创作正面交锋。

🌐 **在线交互展示站（浅色 macOS 风格 · 桌面 & 手机双端适配）**  
👉 **https://seekskyworld.github.io/frontier-ai-arena/**

### 直达在线试玩与 3D 体验
- 🚀 **Round 4 · 星舰 IFT-5 升空至筷子夹箭（原生 WebGL2 3D 高斯实时直播）**：[Codex 版 (102 KB)](https://seekskyworld.github.io/frontier-ai-arena/media/codex_r4_starship.html) · [Claude 版 (193.5 KB)](https://seekskyworld.github.io/frontier-ai-arena/media/claude_r4_starship.html) · [对比专区](https://seekskyworld.github.io/frontier-ai-arena/#r4)
- 🎮 **Round 2 · 《终局防线》双端动作肉鸽生存**：[Codex 版 (1,170 KB)](https://seekskyworld.github.io/frontier-ai-arena/media/codex_r2_game.html) · [Claude 版 (229 KB)](https://seekskyworld.github.io/frontier-ai-arena/media/claude_r2_game.html) · [对比专区](https://seekskyworld.github.io/frontier-ai-arena/#r2)
- 🎬 **Round 1 · 《霓虹雨夜 2099》程序化短片双片同步对比**：[在线影院](https://seekskyworld.github.io/frontier-ai-arena/#r1)
- ✂️ **Round 3 · 《复仇者联盟 4》全自主搜集素材剪辑与溯源**：[在线影院与 sources.json 对比](https://seekskyworld.github.io/frontier-ai-arena/#r3)

---

## 视觉实拍对比一览

### Round 4 · 原生 WebGL2 3D 高斯泼溅：《Starship IFT-5 升空与筷子夹火箭》

| Codex (`GPT-6.3-Astra Ultra` · 102 KB) | Claude (`Fable 5.2 Max` · 193.5 KB) |
| :---: | :---: |
| ![Codex R4 筷子夹火箭](frames/codex_r4_catch.jpg) | ![Claude R4 热分级分离](frames/claude_r4_hotstage.jpg) |
| **筷子捕获与金属光影（最高 63,744 活跃高斯）** | **热分级 6 机点火与双级遥测曲线（74,524 颗高斯）** |
| ![Codex R4 0.25x 椭球验真](frames/codex_r4_ellipsoid.jpg) | ![Claude R4 0.25x 椭球验真](frames/claude_r4_ellipsoid.jpg) |
| **0.25× 椭球解剖模式验真（真实各向异性 3D 高斯）** | **0.25× 椭球解剖模式验真（球面明暗描边 + GPU EWA 自检）** |

### Round 1 ~ Round 3 · 视频生成 / 动作游戏 / 复联 4 自主搜集剪辑

| 赛题 | Codex (`GPT-6.3-Astra Ultra`) | Claude (`Fable 5.2 Max`) |
| :---: | :---: | :---: |
| **R1 视频生成**<br>《霓虹雨夜 2099》 | ![Codex R1 云海日出](frames/codex_r1_3.jpg) | ![Claude R1 云海尖塔](frames/claude_r1_3.jpg) |
| **R2 动作肉鸽**<br>《终局防线》 | ![Codex R2 像素原画封面](frames/codex_r2_title.jpg) | ![Claude R2 量子战场封面](frames/claude_r2_title.jpg) |
| **R3 复联 4 剪辑**<br>全自主搜集素材 | ![Codex R3 终局冲锋](frames/codex_r3_2.jpg) | ![Claude R3 金色传送门](frames/claude_r3_2.jpg) |

---

## 4 轮全景实测数据对照（8 / 8 全部通过独立验收）

| 赛题 | Codex (`GPT-6.3-Astra Ultra`) | Claude (`Fable 5.2 Max · 1M/128K`) | 核心风格与能力差异 |
| :--- | :--- | :--- | :--- |
| **R1 视频生成**<br>《霓虹雨夜 2099》<br>零外部素材 15s 720p30 | 原片 33.4 MB → 流媒体 **1.65 MB**<br>响度均值 `-16.3 dB` / 峰值 `-1.9 dB`<br>C++17 光栅化 + 多次散射体积云 + 8 块双语赛博广告牌 | 原片 42.0 MB → 流媒体 **1.67 MB**<br>响度均值 `-15.4 dB` / 峰值 `-1.9 dB`<br>127 KB 单文件零依赖内嵌纯 C 光追 + 手写距离场矢量字体<br>85 轮 · 124 万思考 tokens · `$53.02` | **Codex 视觉上限更震撼**（云海日出与赛博广告牌极具剧场感）；**Claude 工程纯度极致**（单文件零第三方库一键复现，雨滴涟漪湿路面质感突出）。 |
| **R2 动作游戏**<br>《终局防线》<br>单文件桌面+手机双端 | 单文件 **1,170 KB**（0 外部链接）<br>子 Agent 协作 + AI 生图内嵌横/竖屏双像素封面与符文底图<br>7/7 模块通关校验 · 双端 Chromium `0 errors` | 单文件 **229 KB**（0 外部链接）<br>纯 Canvas 量子几何风 + 107 KB 自动化验证套件<br>**399 / 399 全通过**（60FPS Bot 打穿 Boss）<br>288 轮 · 304 万思考 tokens · `$209.41` | **Codex 美术包装胜出**（打开即独立游戏质感）；**Claude 工程鲁棒性拉满**（轻量纯代码 + 极致边界自测）。 |
| **R3 复联 4 剪辑**<br>不给任何预置素材<br>全自主搜集 + 28s 混剪 | 原片 26.3 MB → 流媒体 **1.80 MB**<br>响度均值 `-15.7 dB` / 峰值 `-1.3 dB`<br>自主挖出 **5 段 Disney 官方 HD 预告** + **21 份 VSCO 2 CC0 真实管弦采样**，波形精准对齐美队 “Avengers assemble” | 原片 49.7 MB → 流媒体 **1.77 MB**<br>响度均值 `-14.6 dB` / 峰值 `-1.8 dB`<br>严守开源版权采集 **34 份 CC/公有领域素材** + 自写抠像响指消散与三道金色传送门<br>371 轮 · 81.6 万思考 tokens · `$117.98` | **最鲜明的 Agent 性格分野**：Codex 直奔“影院级高燃预告剪辑”；Claude 坚持 100% 版权合规并在约束下完成创意致敬。 |
| **R4 星舰 3DGS 直播**<br>《Starship IFT-5》<br>原生 WebGL2 全 8 幕 | 单文件 **102 KB**（0 外部依赖）· **单程 1h12m 一次完工**<br>最高 **63,744** 活跃高斯（手机 `17,536`）· 4×RGBA32F 纹理 + 16-bit 稳定排序<br>10/10 套件通过 · SwiftShader `1.4–6 FPS` · 双端 `0 errors` | 单文件 **193.5 KB**（0 外部依赖）· **单程 5h20m 一次完工**<br>高配 **74,524** / 手机 **21,626** 颗高斯 · 20 镜头自动导播 + 双遥测弯弧曲线 + GPU EWA 误差自检<br>**238 / 238 全通过** · SwiftShader **`14–20 FPS`**（排序 `0.1–0.3ms`）<br>353 轮 · 79.1 万思考 tokens · `$102.37` | **Codex 光影质感封神**（深黑桁架、暖黄筷子灯带、镜面不锈钢与等离子再入极具电影感）；**Claude 性能与官方直播还原度碾压**（软渲染快 5–10 倍，同步追踪 148 km 入轨星舰与 238 项物理/像素验收）。 |

---

## 测试方法与真实运行边界说明

- **公平对等**：每一轮均向两个 Agent 下发逐字一致的 `TASK.md`，并在独立空白目录并行启动；所有页面与交互产物均使用独立无头 Chromium（桌面 `1280×720`/`1440×900` + 手机 `390×844` 触屏模拟）验证零报错与真实渲染画面。
- **真实运行边界透明披露**：
  - **Claude `max`（1M 上下文 / 128K 输出上限）**：R1 重写 C 光追渲染器时单轮思考+输出曾撞穿 128K 上限，随后以 `high` 续跑基于已有模块完成总装；R2、R3、R4 均单程完整收尾。
  - **Codex `ultra`**：R3 与 R4 均单程零中断完整交付；R1 与 R2 在超长会话末尾出现 ChatGPT Responses 通道 `408 Request Timeout` 重试循环（核心 C++/游戏模块均已落盘），切换干净短上下文续跑总装后顺利验收。
- **移动端流媒体优化**：4 部 720p30 MP4 均以 2-pass H.264 (`+faststart`) 精压至 `1.65–1.80 MB`，并拆分为 `~440 KB` 二进制静态分片存放于 `media/chunks/`，浏览器在 `https://` 下并行拉取并无缝拼装为内存 `Blob` 播放（支持桌面与 iOS Safari 零卡顿拖拽与双片同步播放）。

---

## 仓库目录与本地预览

```text
.
├── index.html                   # 浅色 macOS + 手机端适配单页展示站（零外部 CDN 依赖）
├── frames/                      # 4 轮实拍关键帧、游戏截图与 0.25× 3DGS 椭球验真图
└── media/
    ├── codex_r2_game.html       # Round 2 Codex 版《终局防线》单文件游戏
    ├── claude_r2_game.html      # Round 2 Claude 版《终局防线》单文件游戏
    ├── codex_r4_starship.html   # Round 4 Codex 版《Starship IFT-5》原生 WebGL2 3DGS 直播
    ├── claude_r4_starship.html  # Round 4 Claude 版《Starship IFT-5》原生 WebGL2 3DGS 直播
    └── chunks/                  # Round 1 & Round 3 视频静态分片（.bin）
```

本地启动静态服务即可完整预览（无需安装任何依赖）：

```bash
python3 -m http.server 8765
# 打开 http://localhost:8765
```
