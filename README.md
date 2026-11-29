[Uploading README.md…]()
# RedioNeko
Just a radio.

ShowVideo:https://www.bilibili.com/video/BV1zp1szYEL4/?

解压压缩包，创建python虚拟环境装好依赖，运行build_exe.cmd，下载解压cpu版的llama.cpp，运行RedioNeko.exe，配置tts与llm模型路径，开始体验。

# RedioNeko · 本地 LLM 热搜播报 + 桌面字幕（v7 模块化结构）

在 **Windows 本机 CPU** 上用 llama.cpp 跑 GGUF 量化模型，把「时段问候 → 热搜去重 → 联网检索详情 → LLM 两段式文稿 → TTS 播报 → 桌面字幕 → 系统托盘常驻」串成一条链路。

> **核心设计**：三个阶段共用**同一个 `llama-server` 进程**（7B 权重只加载一次），问候与文稿都是同一个 session 的 `/v1/chat/completions` 调用。主程序只用 Python 标准库（`urllib`），不引入 `requests`。
>
> **字幕两种模式**：逐句模式按中文句末标点切句，每句「上屏 → TTS 念完 → 转空闲」；整段模式（默认新音色）一次合成 wav + Whisper 强制对齐 srt，按时间戳精确切句。
>
> **桌面字幕**：走 **PySide6 圆形悬浮挂件**（`orbit_widget.py`）——一张旋转的圆图 + 从圆边缘弹出的自适应气泡字幕，独立进程 + TCP 推文本。Tk 字幕窗已剔除，字幕只此一种。
>
> **v7 结构改动**：主程序拆成 5 个 `radio_*.py` 模块；运行产物不再散落在脚本旁，统一归入 `runtime/`、二进制归 `bin/`、配置归 `config/`。整段播报每轮直接合成并覆盖写，**不缓存、不预取**，磁盘不增长。

---

## 0. 当前版本

| 文件（均在 `src/`） | 版本 | 职责 |
|------|------|------|
| `cyber_radio.py` | `v7.35-tmpclean` | **主程序**：装配 + 编排（问候/新闻）+ CLI + 主循环/托盘调度 + GTS/大模型双配置门禁（阻塞补问候/恢复不补 + 未配置上屏）+ 首轮问候合成前 ensure 服务（防预热竞态，进程内互斥锁杜绝重复拉起）+ 模型目录就绪后动态加载 + 热搜素材质量门禁（泛词标题/视频元数据/多热点拼盘拦截，只播单一具体热点）+ 全局无框兜底（入口装配 no_console，覆盖第三方库内部子进程）|
| `radio_time.py` | `v7.0` | 6 时段划分、问候提示词、无模型兜底 |
| `radio_caption.py` | `v7.0` | 字幕同步后端、逐句切分、字幕 JSON 流、统一收尾 |
| `radio_audio.py` | `v7.6` | GPT-SoVITS 合成、服务生命周期（每轮按需启停）、Whisper 对齐、wav 播放（AudioSession 实时音量：pygame 播放中可调 / winsound 降级预增益、隐藏字幕整段门控） |
| `radio_tray.py` | `v7.2` | 系统托盘菜单、指令消费（Controller 类）；TTS 唯一引擎、唯一字幕、音色预设、GPT-SoVITS目录、音量调节 |
| `radio_selftest.py` | `v7.2` | 全链路自检（模块打桩），含唯一引擎/唯一字幕/音色来源/文本播报/GPT-SoVITS目录/音量回归断言 |
| `text_input_mode.py` | `v2` | **文本播报模式**：复用挂件圆角矩形输入框（回车提交/Esc取消）+ 整段合成链路，由托盘触发 |
| `hotsearch_monitor.py` | `v7.35-tmpclean` | 热搜拉取（含抖音/B站）、FIFO + 相似度去重、检索详情、LLM 两段式文稿；大模型目录配置任意绝对路径忠实相对化（项目外含 ../、读回忠实还原所选位置，不再按项目代号重锚）；视频页面元数据正文（罗小黑类二次创作）拦截；**内容质量门禁：拒答/材料不足跳过、社媒元数据（无作者、多条互动统计）拦截、正文抓取失败时敏感人物严重指控摘要跳过；提示词强化事实准确（人物/机构/球队/数字不张冠李戴、重大断言需权威来源）与人格段第一人称视角约束；拒答门禁本质化（标题核心词零命中 + 放弃/信息不足信号即拒答，长篇新措辞不再漏过）** |
| `orbit_caption.py` | `v2-orbit-backend` | **唯一字幕后端**：拉起圆形挂件子进程 + TCP 推字幕、输入/音量模式指令、失败降级 |
| `orbit_widget.py` | `v3-stable-canvas` | **PySide6 圆形悬浮挂件**：旋转圆图 + 边缘气泡字幕、选图/裁剪、TCP 文本流、圆角矩形输入框、音量滑杆；**固定尺寸画布（气泡动画期间零 resize，根治圆横向抽搐 + 消除圆心 1px 偏移）** |
| `tts_broadcaster.py` | `v4.3-relative-faithful` | **唯一 TTS 引擎 GPT-SoVITS** + 音色管理（预设目录 / 自定义音频 / 配置读写）+ GPT-SoVITS目录配置（任意绝对路径忠实相对化，项目外含 ../、读回还原所选位置）+ 文本清洗（提示词回显剥离 / 日文中点 GBK 安全化 / 比例号 ∶ 安全化） |
| `gpt_sovits_zero_shot_tts.py` | `v4-configurable-path` | 独立脚本：v5turbo 整段合成；整合包目录从配置/环境变量解析（无硬编码绝对路径）；主程序托管模式只发 HTTP（`--no-auto-service`） |
| `whisper_subtitle.py` | `v2-sentence-only` | 独立脚本：文本对齐音频 → 逐句时间戳 srt；顿号不作软切点（并列词不拆）+ 尾部对齐漏词时按真实音频时长兜底铺满时间轴 |
| `no_console.py` | `v7.33-diag` | **全局无框兜底 + 子进程审计**：入口装配后 monkey-patch `subprocess.Popen`，令本进程所有子进程（含第三方库内部 ffmpeg/powershell）强制带 `CREATE_NO_WINDOW`；v7.33 新增每次 Popen 把 argv[0]+flags+时间戳写入 `runtime/log/child_process.log`，闪框时可确切定位漏网进程；非 Windows 空操作、幂等 |

> 入口只有 `cyber_radio.py`（根目录 `run.cmd` 自动 `cd src` 后调用）。主程序用文件名动态 import 复用 `hotsearch_monitor.py` / `tts_broadcaster.py` / `orbit_caption.py`。

---

## 1. 目录结构

```
RedioNeko/
├─ run.cmd                          # ★ 一键启动：cd src → python cyber_radio.py --loop
├─ start_cyber_radio.cmd            # 常驻模式显式脚本（等价 run.cmd 默认行为）
├─ README.md                        # 本文档（使用说明）
├─ src/                             # 全部业务源码
│   ├─ cyber_radio.py               # ★ 主程序入口
│   ├─ radio_time.py                # 时段 / 问候
│   ├─ radio_caption.py             # 字幕同步 / 切句 / JSON 流
│   ├─ radio_audio.py               # 合成 / 对齐 / 播放
│   ├─ radio_tray.py                # 系统托盘
│   ├─ radio_selftest.py            # 自检
│   ├─ hotsearch_monitor.py         # 热搜 / 检索 / 文稿
│   ├─ tts_broadcaster.py           # TTS 后端
│   ├─ orbit_caption.py             # ★ 唯一字幕后端：圆形挂件子进程 + TCP 推文本
│   ├─ orbit_widget.py              # 字幕本体：PySide6 圆形悬浮挂件
│   ├─ gpt_sovits_zero_shot_tts.py  # GPT-SoVITS 整段合成脚本
│   └─ whisper_subtitle.py          # 文本对齐 → srt
├─ config/
│   ├─ caption_config.json          # 字幕样式（可编辑，不存在用默认值）
│   ├─ tts_voice.json               # 当前音色配置（程序维护：预设名/参考音频/原文/语种）
│   ├─ gpt_sovits_path.json         # GPT-SoVITS 整合包目录（托盘选择，覆盖写）
│   └─ volume.json                  # 音量 0..100（挂件滑杆滑动即时写入）
├─ tts_presets/                     # ★ 音色预设目录（每子文件夹 = 一个音色）
│   ├─ README.txt                   #   预设目录说明
│   └─ <预设名>/                    #   放 参考音频 + 同名 .txt 原文 + 可选 meta.json
├─ runtime/                         # 所有运行时生成文件
│   ├─ log/llama_server.log         # llama-server 日志
│   ├─ state/
│   │   ├─ hot_history.json         # 去重历史队列
│   │   └─ gpt_sovits_service.pid   # 服务 PID（本程序拉起时才有）
│   └─ output/
│       ├─ latest_news.txt          # 每轮覆盖写的播报文稿
│       ├─ greeting.txt / .wav      # 启动问候文本 / 整段音频
│       ├─ output.wav               # 新闻整段合成音频
│       └─ aligned.srt              # 逐句时间戳字幕（每轮覆盖写）
├─ bin/llama-bin/                   # llama-server.exe + dll（解压到这里）
├─ models/                          # 自己的 .gguf 模型放这里
└─ .venv/                           # 虚拟环境（保持在项目根）
```

> v7 起运行产物按职责分层，**不再写入 `src/`**。各脚本既能被主程序用绝对路径调用，也能独立运行并落到上述固定目录。

---

## 2. 准备（Windows）

1. Python 3.14+，使用项目内虚拟环境 `.venv`（保持原样，不用重建）。
2. 依赖：
   - `pip install PySide6`（**默认圆形字幕挂件需要**；没装则字幕自动降级为无字幕，播报正常）
   - `pip install pystray pillow`（系统托盘，可选；无则托盘不启用但播报正常）
   - `pip install requests`（GPT-SoVITS 合成脚本需要）
   - `pip install stable-ts`（Whisper 强制对齐 srt，仅整段字幕模式需要）
   - `pip install pygame`（**实时音量需要**：播放中拖滑杆即时生效；**务必用运行程序的同一个 python 装**——即 `python -m pip install pygame`，与 run.cmd 的解释器一致。没装/装到别的解释器则降级为「下一段才生效」，播报正常）
3. 把 Windows CPU 版 llama.cpp 解压到 `bin/llama-bin/`（内含 `llama-server.exe`）。
4. 把自己的 `.gguf` 模型放到 `models/`。
5. **在托盘「TTS语音设置 → GPT-SoVITS目录」选择 api_v2.py 所在的整合包根目录**（首次必做）。
   选好即覆盖写入 `config/gpt_sovits_path.json`，脚本自动推导 `runtime/python.exe` 与
   `GPT_SoVITS/configs/tts_infer.yaml`，不再有写死的 `D:\Exe\...` 绝对路径；权重路径沿用整合包标准结构。
   参考音频与原文**也不写死在代码里**：在托盘选择音色预设或自定义音频（见下文「选择音色」）。

---

## 3. 快速开始

所有命令在**项目根目录**执行（推荐双击 `run.cmd`，或先 `cd src`）。

```powershell
# 0) 全链路自检（不加载模型、不联网、不出声；产物不落盘）
python src\cyber_radio.py --selftest

# 1) 一键常驻（托盘）：双击 run.cmd，或
run.cmd

# 2) 单次完整播报（开机那一轮）
run.cmd --model-dir models --llama-dir llama-bin --count 1

# 3) 只跑文字链路、不出声（先验证模型与文稿）
run.cmd --silent --no-llm --count 1

# 4) 字幕窗演示（不加载模型）
run.cmd --subtitle-demo

# 5) 列出语音 / 输出 JSON 字幕流
run.cmd --list-voices
run.cmd --captions --captions-file captions.jsonl --count 1
```

> `--model-dir` / `--llama-dir` 默认已指向 `models/` 与 `bin/llama-bin/`，通常可省略。

### 配置 GPT-SoVITS 目录（首次必做）

- 托盘「TTS语音设置 → GPT-SoVITS目录（当前：…）」→ 弹出系统目录框，选 **api_v2.py 所在的整合包根目录**。
  选完校验 api_v2.py 是否存在，随后**覆盖写** `config/gpt_sovits_path.json`：
  ```json
  {"gpt_sovits_dir": "D:\\你的整合包\\GPT-SoVITS-v5-...",
   "python_exe": "<dir>\\runtime\\python.exe",
   "config_path": "<dir>\\GPT_SoVITS\\configs\\tts_infer.yaml"}
  ```
- 合成脚本来源优先级：环境变量 `GPT_SOVITS_DIR` / `GPT_SOVITS_PYTHON` / `GPT_SOVITS_CONFIG`
  → 上面的 JSON 配置 → 空（明确报错引导到托盘选择，绝不猜路径）。`python_exe` / `config_path`
  在标准整合包结构下可省略，脚本自动推导；非标准结构才需手动填或设环境变量。
- 托盘改动后立即注入环境变量，下一轮播报生效，**无需重启**。

### 接入 GPT-SoVITS（唯一引擎 / 默认音色）

- **TTS 唯一引擎就是 GPT-SoVITS**：SAPI / edge / pyttsx3 旧引擎已全部剔除，`--tts-engine` 只接受 `gpt_sovits`。启动播报前自动确保 `api_v2.py` 服务并切好 v5turbo 权重。不再有"回退 SAPI"。
- **参考音频 / 原文来自你的选择，不再写死在代码里**（详见下文「选择音色（参考音频 + 正确原文）」）。选中的音色写入 `config/tts_voice.json` 并注入环境变量；合成子进程继承同一份环境变量，与逐句播报共用同一音色。推理参数仍在 `src/gpt_sovits_zero_shot_tts.py` 顶部配置。
- **服务所有权归主程序**：主程序拉起服务、切权重、退出时关闭；合成子进程带 `--no-auto-service` 只发 HTTP，绝不自行拉服务/写 PID/切权重。这从根上杜绝了「主程序关服务后，孤儿合成子进程又把它拉起来」的残留竞态。
- **每轮按需服务（默认开，`v7.2`）**：首轮服务在启动时拉起，供启动问候与第一轮播报共用；**每轮正文合成出 `output.wav` 后立即关服务释放约 2GB 显存**；下一轮拿到新 `latest_news.txt` 后重新拉起再合成。因此显存只在「合成那一两分钟」占用，播报/等待间隔期间不占。srt 对齐走 CPU、播放读本地文件，都不依赖服务；**逐句回退已剔除**（合成失败只记日志、跳过本轮），所以关服务无后顾之忧。加 `--no-service-per-round` 可退回「全程常驻」旧行为。
- 退出清理严格按序：先终止所有在跑的合成/对齐子进程，再关闭本程序拉起的服务；复用你手工启动的服务不会被关。服务 PID 记录在 `runtime/state/gpt_sovits_service.pid`，仅作安全关闭时的身份校验。
- 独立运行合成脚本（不带 `--no-auto-service`）时行为不变：仍可自行拉服务合成，适合单独调试。

### 选择音色（参考音频 + 正确原文 + 语种）

音色 = 一段 3~10 秒干净人声 + 与它逐字对应的原文文本 + 参考音频语种。两种选法，任选其一：

**默认启动音色 = 千早爱音（日语）**：项目已内置 `tts_presets/千早爱音/` 目录
（`meta.json` 已指定 `prompt_lang: ja`）。你只需往里放入 **参考音频 + 同名原文 .txt**，
重启程序即自动作为默认音色（托盘显示“千早爱音”，语种 ja）；未放好时优雅提示、
不出声，不报错。详见该目录内的 `请放入参考音频和原文.md`。

**方法一：预设目录（推荐批量管理多个角色）**

在项目根 `tts_presets/` 下，每个子文件夹就是一个预设，文件夹名会显示在托盘菜单。例如：

```
tts_presets/
├─ README.txt
└─ 千早爱音/                  ← 默认启动音色（日语）
   ├─ ref.wav        # 参考音频
   ├─ ref.txt        # 逐字对应的原文（UTF-8）
   ├─ meta.json      # {"prompt_lang": "ja", "text_lang": "zh"}
   └─ 请放入参考音频和原文.md # 说明（.md 不会被当原文）
```

- 音频支持 wav/mp3/flac/m4a/aac/ogg/opus；原文取"与音频同名的 .txt"，否则取目录里第一个 .txt。
- `meta.json` 可选，指定参考语种 `prompt_lang`（日文角色填 `ja`）与目标语种 `text_lang`，缺省 `zh`。
- **预设刷新**：启动时读取一次；此后在托盘「参考音色 → 刷新预设列表」点一下即可即时重扫目录，新增/改名/删除的预设无需重启就出现在菜单里（刷新只更新可选清单，不切换当前音色）。

**方法二：托盘自定义选择**

托盘 →「TTS语音设置 → 参考音色（当前：…）→ 自定义：选择参考音频（文件名作参考文本）…」，只弹一次系统文件对话框选音频，程序**直接把音频文件名（去掉扩展名）当作参考文本**，例如 `千早爱音.wav` → `千早爱音`，即刻应用（音色维护到 `config/tts_voice.json`）。无需再单独准备 .txt；想要逐字精确的原文请用上面的预设目录方式。菜单里还可「清除音色选择」。

**参考音频语种（可随时切换）**

托盘 →「参考音色 → 参考音频语种」，单选：`zh 中文` / `ja 日语` / `en 英语` /
`ko 韩语` / `yue 粤语` / `zh_ja 中日混合` / `ja_en 日英混合` / `zh_en 中英混合`。
选中后写入当前音色配置并注入环境变量，下一轮播报生效；用「自定义选择」时按当前语种带入。
预设自带的 `meta.json` 语种在选中该预设时自动带入（千早爱音为 ja）。

- 选中的音色（预设名或自定义路径 + 原文 + 语种）保存在 `config/tts_voice.json`，下次启动自动载入。
  - **参考音频路径随项目走**：落在项目内的 `ref_audio` 一律以相对项目根目录保存（如 `tts_presets/千早爱音/千早爱音.wav`），整个项目换机器/搬位置后预设音色仍有效；读取时自动还原成绝对路径供合成使用。项目外的自定义音频、旧版绝对路径配置均原样兼容。
- 命令行自检：`python src\tts_broadcaster.py --list-presets` 列出所有预设，`--list-voices` 看当前音色。
- 直连合成脚本时，也可设 `GPT_SOVITS_REF_AUDIO` / `GPT_SOVITS_PROMPT_TEXT` / `GPT_SOVITS_PROMPT_LANG` 环境变量临时覆盖。

### 基础验证：一条命令把文稿合成音频

```powershell
cd src
python gpt_sovits_zero_shot_tts.py    # 读 runtime/output/latest_news.txt → output.wav
python gpt_sovits_zero_shot_tts.py --text runtime\output\greeting.txt --out runtime\output\g.wav --one-shot
```

### 用已知文本 + output.wav 生成时间戳字幕

```powershell
cd src
python whisper_subtitle.py            # runtime/output/latest_news.txt + output.wav → aligned.srt
```

### 整段播报 + srt 精确字幕（默认新音色）

- 托盘菜单「TTS语音设置 → 整段播报+srt精确字幕」开启，或加 `--file-mode`。
- 流程：整段合成 `output.wav` → Whisper 对齐 `aligned.srt` → 新线程播放 + 主线程按时间戳切字幕。

### 文本播报模式（输入文字即念，不跑热搜）

- **在托盘「播报控制 → 文本播报…」点一下**：立即停止当前播报（掐断合成/对齐子进程、purge 音频、字幕收尾），
  圆形挂件**收回当前字幕气泡、弹出一个空的圆角矩形输入框**等待输入——就是复用字幕挂件那个气泡，
  遵循原有的自动拉长与边界检测，支持中文输入法。
- 直接打字，**回车 = 播报**，**Esc = 取消**。输入框消失、播完自动回归正常热搜循环；期间热搜轮次暂停。
- 播报链路与热搜整段播报**完全同一套后端**：文字经挂件写回 `runtime/state/widget_input.json` →
  落盘 `runtime/output/text_input.txt` → 确保服务 → 整段合成 `text_input.wav` → 关服务释放显存 →
  Whisper 对齐 `text_input.srt` → 播放 + 圆形挂件字幕。合成/对齐失败时文字仍上字幕流。
- 需先配好音色（默认千早爱音）与 GPT-SoVITS 目录；取消或空输入不播报。文件独立命名，不覆盖热搜产物。

### 启动问候：整段一次合成

- GPT-SoVITS 下把整段问候一次 POST（cut0 不分句）合成 `runtime/output/greeting.wav`，播报时整段文本一次性上屏（无逐句间断）；合成失败则跳过语音、问候文字仍上字幕流（无逐句回退）。

### 配置门禁（GTS / 大模型未配置时阻塞等待）

主循环每轮投递前依次过两道门禁，**任一未就绪就阻塞在问候之前 + 持续上屏**，等托盘选好目录后下一轮自动恢复：

- **大模型目录门禁**（v7.12）：仿 GTS 机制。托盘「热搜设置 → 大模型目录」选择含 `.gguf` 的目录，覆盖写到 `config/model_path.json`（优先于命令行 `--model-dir`）。`hot.model_is_ready()` 实时校验目录存在且含 `.gguf`（覆盖「模型被移动/删除」）。首启未配置时**不退出程序**，圆形挂件**持续上屏「大模型未配置 · 请在托盘选目录」**；选好后自动**动态加载 llama-server 权重**再恢复播报，无需重启。
- **GPT-SoVITS 目录门禁**：`tts.gts_is_ready()` 实时检测 `config/gpt_sovits_path.json` + 校验目录实体含 `api_v2.py`。首启未配置时上屏「GPT-SoVITS未配置 · 请在托盘选目录」，选好后先补问候再播报；运行中失效恢复后不补问候。
- 阻塞期间托盘队列照常消费（用户随时可选目录）；提示靠 show 内部取消挂件隐藏计时而常驻，就绪后由 `__CLEAR__` 撤销。
- `--no-llm` 调试模式不加载模型，自动跳过大模型门禁。

### 音画一致性（旧音频复用修复，v7.12）

- 曾出现「字幕是当前轮次、音频却是第一轮」：根因是 pygame 播放 `output.wav` 后不释放句柄，下一轮合成子进程写不进去而回退临时目录，父进程却只看「文件存在且够大」把残留旧 wav 当成本轮产物。
- 修复三管齐下：①播放收尾 `music.unload()` 释放 wav 句柄，让下一轮可直接覆盖；②合成子进程把**真实写入路径**回传标记，父进程只认本轮产物；③删除旧 wav 失败显式告警，宁可跳过本轮也绝不拿旧音频配新字幕。

### 热搜素材质量门禁（v7.13）

曾出现「播报像念热搜拼盘 / B站播放页」：根因是榜单混入「热搜榜」这类空壳标题，或视频型话题没有正文，拿去检索只命中汇总页，摘要里是一堆不相干热点或播放/点赞等元数据，模型照着复述就成了怪播报。五道门禁保证只播**单一具体热点**：

1. **泛词标题整条剔除**：标题是「热搜榜/今日热点/热搜」等聚合占位词或过短（≤2字）时，不进去重队列、不投模型。
2. **摘要质量门禁**：无正文时，摘要命中 3 类以上视频元数据（播放/弹幕/点赞/投币…）或 2 个以上拼盘连接词（此外/最后/总的来说…）、或不足 40 字，判为无效素材 → **跳过本条**，不再硬上。
3. **相关性加固**：泛词标题即便抓到正文也一律不收，避免「热搜榜」当关键词时命中率形同虚设。
4. **注入隔离**：泛词标题不写进 `latest_news.txt`；正常标题末尾补句号，防止与正文粘连被切句工具合并成一句。
5. **提示词约束**：两段式第一段明确「只复述【热点标题】指向的这一个事件，其他无关热点一律不要写进来」。

### 配置路径：摈弃固定绝对路径，忠实相对化（v7.14 → v7.16 修正）

曾出现「大模型目录指向旧项目 `1109017`」：根因是托盘选目录时把 `askdirectory()` 返回的**绝对路径**直接写进 `config/model_path.json`，项目换目录/换机器后这条绝对路径仍指向旧项目。

- v7.14 改为**相对项目根**定位，但引入了「按项目代号重锚」的副作用：**用户在托盘真实选的项目外目录（如兄弟项目 `1109017/models`，里面有模型）被错误重锚成 `<当前根>/models`（无模型）**，门禁于是永远卡在"目录内无 .gguf"。
- **v7.16 彻底修正为「忠实相对化」**：对用户在托盘选的**任意**绝对路径，一律相对当前项目根落盘（项目内 `models`；项目外含 `../`，如 `../1109017/models`），读回时按**当前根**拼回，**忠实还原用户实际所选位置，绝不按项目代号自作主张改写**。既摈弃固定绝对路径、配置随工作区搬迁，又准确无误地指向用户选的目录。
- 适用范围：`model_dir`（`config/model_path.json`）、GPT-SoVITS 三路径（`config/gpt_sovits_path.json`）、`ref_audio`（`config/tts_voice.json`），同一套机制。
- **已是绝对路径的旧配置原样保留**（向后兼容），跨盘符无法相对化时也保留绝对路径。

### 长篇跑题式婉拒拦截（v7.19 → v7.20 本质化）

实体机日志出现「小马哥国考申论考前叮嘱」标题、材料却是《小马宝莉》剧情，模型输出「并未在材料中得到证实…材料中没有关于…无法对此进行客观陈述」的婉拒，却因客观段约 150 字、仅命中 1 个弱信号，躲过 v7.17 的「信号数 + 短文本(<120字)」双阈值被照念播报。修复：`is_refusal_reply` 新增 `_REFUSAL_STRONG_HINTS` 强放弃信号集（「无法对此进行客观陈述/评价」「材料中没有关于」「未在材料中得到证实」等），客观段命中任一即判拒答、与长度无关；保留 v7.17 短文本兜底。只依据客观段判断，避免误伤人格段正常的「我认为…」。自检含实体机真实漏过案例 + 正常长篇播报不误杀断言。

v7.20 针对同类漏检继续收口。实体机又出现「周深新歌梦游记」标题、材料跑题，模型改用「材料信息不足以支撑…材料中未提及任何关于…无法从材料中直接得出…结论」的新措辞——这些词当时只在弱表，长文本下命中数够不到阈值再次漏过。本版做两层处理：

1. **新变体补强信号**：把「材料信息不足 / 信息不足以支撑 / 材料中未提及 / 未提及任何关于 / 无法从材料中直接得出」等明确放弃措辞加入 `_REFUSAL_STRONG_HINTS`，命中即拒答。
2. **本质判据（不再堆词表）**：新增 `_title_ngrams` 取标题汉字二元组（不引入分词库），`is_refusal_reply(obj, view, title)` 收到标题后，若客观段**一个标题核心词都没出现**，却带着放弃/信息不足信号，则无论文本多长、措辞多新，一律判拒答。这才是跑题婉拒的本质特征，避免后续继续追着模型的新说法打补丁。
3. 调用处传入当前标题；自检新增「周深梦游记变体 + 标题零命中长文本 + 传入标题后正常播报不误杀」三条断言。

#### v7.21 元叙述型婉拒（标题词复述）

实体机日志再暴露一种漏检：标题「悬置百年的黎曼猜想到底有多难」，材料却是汉字「悬」的字词典解释，模型输出「材料中并未直接提及关于黎曼猜想的详细信息…材料没有关于黎曼猜想的任何信息」。它**复述了标题词**（关于黎曼猜想），使 v7.20 的「标题核心词零命中」判据失效；「并未直接提及 / 没有关于…信息」也不在固定词表，于是一段 42 秒废话被照念播报。

本质特征：这类拒答通篇在**元叙述「材料」本身**（材料如何、材料没有），而非陈述标题事件——正常播报直接讲事实，几乎不提「材料」二字（日志里一箭四星/IG/AI芯片样本均为 0~1 次）。故新增判据：客观段「材料」出现 ≥2 次且伴随放弃/缺失语义（没有关于/并未提及/无法/不足/并不相关/本义…）即判拒答，与标题词是否命中无关。自检含黎曼真实案例 + 正常播报引用材料两次的对抗样本。`hotsearch_monitor.py` 的 `VERSION` 也同步到 v7.21（此前日志还显示 v7.19，版本号已统一）。

### 无黑框启动（v7.22）

需求：**双击一个 exe 就能运行，且全程不出现任何 CLI 黑框控制台**。实现走 pythonw 轻量方案，不把所有脚本打成一个大 exe（那会因 stable-ts/torch 达数 GB 且打包高风险）：

1. `launcher.py` 是极简启动器：定位项目根 → 找 `.venv/Scripts/pythonw.exe`（无控制台版 Python）→ 用它启动 `src/cyber_radio.py`。双击无参数时默认加 `--subtitle --loop --interval 30`（v7.25 补挂件、v7.26 缩短间隔），带参数则原样透传。
2. **关键机制**：pythonw 不建控制台，且主程序内部所有 Python 子进程都用 `[sys.executable, 子脚本]` 拉起——此时 `sys.executable` 就是 pythonw.exe，挂件/合成/对齐子进程**天然无框**，无需改这些调用。
3. **外部控制台程序另处理**：llama-server（`hotsearch_monitor.py`）、PowerShell/tasklist/taskkill（`gpt_sovits_zero_shot_tts.py`/`radio_audio.py`/`orbit_caption.py`）是独立 Windows 控制台程序，默认仍弹框，已在各调用点统一加 `CREATE_NO_WINDOW`（Linux 下为 0，不影响自检）。自检 `[OK] v7.22` 锁定这四处。
4. 打包：`build_exe.cmd` 在项目根执行，用 `.venv\Scripts\python.exe -m PyInstaller -w -F -n RedioNeko launcher.py` 生成单个无框 exe，复制到项目根。`-w` 保证启动器自身无控制台。
5. 保留约束：exe 需与 `.venv/`、`models/`、`bin/`、`config/`、`runtime/` 同目录（这些不打包）。**排查问题时不要用 exe**，改用 `.venv\Scripts\python.exe src\cyber_radio.py <参数>` 看命令行输出。

### exe 下 srt 生成修复（v7.27）

现象：双击 exe 后文本播报（和首轮播报）能合成 wav、却生成不了 srt，日志里"子进程日志如下"后一片空白、`未生成 srt，字幕将不可用`。手动在 cmd 里用 `python.exe` 跑则完全正常——极具迷惑性。

根因：pythonw.exe（GUI 子系统）下 `sys.stdout`/`sys.stderr` 恒为 `None`。主程序的 `print()` 写 `None` 只是被静默忽略（所以看似正常、日志能写），但 stable-ts 的 tqdm 进度条直接调 `sys.stderr.write()`，在 `None` 上抛 `AttributeError: 'NoneType' object has no attribute 'write'` 崩溃，强制对齐中断、srt 不产出；子进程输出也随 `None` 流全部丢失。父进程把 fd 重定向到日志文件也救不了——pythonw 在 Python 层就把标准流设成了 `None`。

修复（`whisper_subtitle.py`）：模块级新增 `_ensure_streams()`，在 `import stable_whisper` **之前**检测 `sys.stdout`/`sys.stderr is None`，兜底重定向到 `runtime/log/whisper_subtitle.log`——既让 tqdm 能写、对齐完整跑完、srt 真正生成（不做降级播放），子进程日志也可见。命令行环境标准流正常时零改动。自检 `[OK] v7.27` 锁定"兜底在 import stable_whisper 之前"这一关键顺序。

### 百度热榜抓取修复（v7.29）

现象：清空历史队列后仍连续多轮 `本轮没有产出播报文稿`；verbose 日志显示 `来源：baidu 共获取热搜条目：1 条`、`剔除泛化标题：1 条`、`本次命中不重复热点：0 条`。

根因：百度页面改版，旧 `class="title_*"` 正则已失效——它现在只匹配到 CSS/导航里的占位词「热搜榜」这 1 条，被 `is_generic_title` 判为泛化剔除，命中 0 条。与去重/历史队列无关（`跳过重复热点=0` 可证）。真实榜单已改为内嵌 JSON，每条形如 `{"query":"标题",...,"url":"...","word":"标题","hotScore":...}`。

修复（`fetch_baidu_hot()`）：改为从内嵌 JSON 的 `"query"` 字段提取标题、在同一对象内取 `"url"`，实测拿到 **58 条真实热搜、0 条泛化**；保留旧 HTML 正则兜底（万一改回旧结构）。同时修正两处误导提示——accepted=0 且全是泛化标题时，明确提示"疑似榜单源解析失效、可换 --source"，不再武断说成"都已播报过"。自检 `[OK] v7.29` 用离线 HTML 样本 mock 验证解析逻辑（不依赖网络）。

### exe 整段播报三问题修复（v7.30）

现象：双击 exe 后——① 每句字幕标题都带【热点客观详细陈述】/【人格解读评价】段落标签；② 实时音量调节失效；③ 整段播报变成"切一段播一段"的逐句模式。

根因：三者同源——launcher 无参数默认参数**缺 `--file-mode`**。日志实证 exe 启动参数为 `--subtitle --loop --interval 30 --verbose`，主程序 `ctx["file_mode"]=False` 走逐句旧路径：字幕走 `sink.show(label,...)`（label 就是段落标签）、逐句 `speak()` 不经 `AudioSession`/pygame 音量监控、合成按段切分。用户手动命令历来带 `--file-mode`，故这些问题只在 exe 下复现。

修复：launcher 默认参数补 `--file-mode --srt-model base`，exe 走整段路径——字幕来自 `dump_tts_text` 已剥离标签的 srt、音量走 `AudioSession` 实时可调、整段一次合成上屏。自检 `[OK] v7.30` 锁定"默认参数含 `--file-mode`"与"主程序按 `ctx["file_mode"]` 分叉整段路径"。

### 全链路无框兜底（v7.31）

现象：exe 运行时仍有 CLI 黑框弹出。v7.22 的无框加固只覆盖了**外部控制台程序**（llama-server / PowerShell / tasklist / taskkill），漏了几处**以 `sys.executable` 拉起的主 Popen**——合成/对齐子进程（`_run_child`）、关闭服务、圆形挂件两处 Popen、tts_broadcaster 调度主程序。pythonw 主程序下 `sys.executable=pythonw.exe` 本应无框，但一旦 launcher 找不到 pythonw 回退到 `python.exe`，这些没有 `creationflags` 的 Popen 就会弹黑框。

修复：四处模块各加 `_NO_WINDOW = getattr(subprocess, "CREATE_NO_WINDOW", 0) if os.name == "nt" else 0`，并给上述所有 Popen/run 补 `creationflags=_NO_WINDOW`（Linux 下为 0 不影响自检）。自检 `[OK] v7.31` 锁定全链路覆盖。

### 全局无框兜底 no_console（v7.32）

现象：v7.31 后仍偶有「CLI 界面弹出再关闭」。逐点加 `creationflags` 只能覆盖**项目自己写的** subprocess 调用，堵不住**第三方库内部**的进程：稳定版日志显示主程序由 `pythonw.exe` 启动、项目内 Popen 全部带无窗标志，弹框只可能来自库内部——`stable-ts/openai-whisper` 的 `load_audio()` 在音频非 16kHz 时用 `subprocess.run(["ffmpeg", ...])` 启动 **ffmpeg 控制台程序**，pythonw 无控制台时 Windows 为它**新建控制台窗口，ffmpeg 结束即关闭**，正是"弹出再关闭"。

修复：新增 `src/no_console.py`，在 main 入口**最早处**（导入会拉子进程的第三方库之前）装配——把 `subprocess.Popen` 换成强制注入 `CREATE_NO_WINDOW` 的子类。因 `subprocess.run/call/check_output` 内部都走模块级 `Popen`，本进程内**任何**库（含 `from subprocess import Popen` 的库，只要在其 import 前装配）创建的子进程都自动无框。设计上：非 Windows 空操作（不影响自检）、幂等、按位或保留既有 `creationflags`、尊重显式 `CREATE_NEW_CONSOLE`、不碰 stdout/stderr 管道。`cyber_radio.py`/`whisper_subtitle.py`/`gpt_sovits_zero_shot_tts.py` 三个入口装配。自检 `[OK] v7.32` 锁定装配位置（早于 `import stable-ts`）与实现要点。

> 说明：exe 启动器 `RedioNeko.exe` 仍是 PyInstaller `-w -F` 单文件无框打包；其 Popen 启动 `pythonw.exe` 主程序时已带无窗标志，主程序再经本补丁覆盖全链路——两层合力，全程零黑框。

### 闪框自诊断 + 子进程审计（v7.33-diag）

现象：v7.32 后用户仍报「有 CLI」。核查新日志发现**关键证据**：日志第 4 行打印 `hotsearch_monitor.py=v7.31-no-cli`——实体机运行的**仍是 v7.31 旧代码**，v7.32 的全局无框补丁根本没有部署上去。继续盲加无框标志只会重复无效循环，必须先让程序**自证**环境并**记录**每个子进程。

新增两处诊断能力：

1. **启动器控制台自愈**（`launcher.py`）：`diagnose_and_hide_console()` 在最早时机用 `GetConsoleWindow()` 检测启动器 exe 自身是否绑定了控制台（即 PyInstaller 是否被误用 console 模式打包——这是"双击弹出黑框又立刻关闭"的另一真凶：launcher 用 pythonw 拉起主程序后立即退出，console 随之关闭）。若存在则 `ShowWindow(hwnd, SW_HIDE)` 强制隐藏，并把结论（`hwnd` / 曾绑定 / 已隐藏 / 主程序解释器）写进 `exe_launch.log` 顶部自证。**根治手段**：重新用 `build_exe.cmd` 的 `-w` 参数打包。
2. **子进程创建审计**（`no_console.py`）：每次 Popen 把 `argv[0]` + 最终 `creationflags` + 时间戳追加写入 `runtime/log/child_process.log`。下次若仍闪框，对照日志即可确切看到**有没有漏网进程、是谁、何时创建**，不再靠猜。审计与补丁分离，写文件失败静默，绝不拖垮主流程。

> **重要**：请务必确认实体机已用本包**完整覆盖** `src/` 目录（尤其 `no_console.py` 必须与 `cyber_radio.py` 同版本），并**重新运行 `build_exe.cmd`** 生成新的 `RedioNeko.exe`。日志版本仍是 v7.31 说明旧文件未替换——这是当前"还有 CLI"的首要排查项。运行后查看 `exe_launch.log` 顶部的 `[诊断]` 行与 `child_process.log`。

> 结果：v7.33 部署后用户确认「能正常运行了」，诊断行 `曾绑定控制台=False`（exe 确为 `-w` 无框打包），`child_process.log` 显示所有子进程 flags 均含 `CREATE_NO_WINDOW`——CLI 闪框问题闭环。

### 退出即静音 + 退出释放显存（v7.34-exit）

用户确认运行正常后报告两个退出问题：

1. **播报中途退出，音频仍在播**。日志第 126 行 `[整段播报] 播放 output.wav（78.38s）` 紧跟第 128 行 `[正在执行资源释放]`——退出发生在播放中途。根因：播放跑在 daemon worker 线程，主进程退出时其 `finally` 未必完整执行；而 `AudioSession` 只认 `skip_evt`，退出链路只 set 了 `stop_evt`（拦新任务），没停当前音频。修复：`radio_audio.py` 用 `_ACTIVE_SESSION` 登记当前会话 + 新增 `stop_current_audio()`（主线程强制 `session.stop()` + winsound purge），`cyber_radio.py` 的 `_stop_service_once()`（atexit + finally 两条路径共用、幂等）**第一步**就掐断音频。退出即静音。

2. **退出不释放 TTS 显存**。日志第 9 行 `GPT-SoVITS 服务已就绪，直接复用（非本程序拉起，退出时不关闭）`——无 PID 凭证、`SERVICE_STARTED_BY_US=False`，`stop_gpt_sovits_service` 守卫直接 return，9880 上的 api_v2.py 服务残留占 ~2GB 显存。修复：`gpt_sovits_zero_shot_tts.py` 新增按端口定位（`netstat -ano` 找 9880 LISTENING 的 PID）+ 命令行校验（确含 `api_v2.py` 才 kill）的 `stop_service_by_port()`，新增 `--stop-service-by-port` 子命令；`radio_audio.py` 包装 `stop_gts_service_by_port()`；`_stop_service_once` 在按凭证关闭之后追加按端口兜底。**安全**：双重校验确保只关确属 GPT-SoVITS 的服务，绝不误杀占用同端口的无关进程；非 Windows 空操作。

自检 `[OK] v7.34` 锁定两处退出清理接线；`v7.18` 的凭证机制保留，两者互补（凭证在→按凭证关，凭证丢/复用→按端口关）。

### onefile 临时目录清理（v7.35-tmpclean）

用户报告退出时弹出系统警告框：`Failed to remove temporary directory: C:\...\Temp\_MEI00004a042`。此前 CLI 黑框、音频/显存退出清理都已解决（`child_process.log` 所有子进程 flags 均为 `0x8000000`=CREATE_NO_WINDOW，CLI 已闭环），这是**独立新问题**。根因是 PyInstaller **onefile 模式**特有：

- launcher.exe 运行时把解压目录 `_MEIxxxxxx` 注入环境变量（`_MEIPASS2` / `_PYI_*`）并前置到 `PATH`；
- `launcher.py` 用 `Popen` 拉起 `pythonw.exe` 时**原样继承**这份环境，且 Popen 后**不等待**就退出；
- 孙进程加载 DLL 时命中并长期持有 `_MEI` 里的文件句柄 → bootloader 删目录时因句柄占用失败 → 弹警告框（bootloader C 层弹窗，Python 层拦不住）。

修复（`launcher.py`，双保险）：① 新增 `clean_child_env()`，给子进程一份剔除 `_MEI`/`_PYI` 注入变量、并从 `PATH`/`LD_LIBRARY_PATH` 清洗掉 `_MEI` 条目的干净环境（用 `ntpath.basename` 兼容 Windows 反斜杠与 POSIX 斜杠）；② `Popen` 后 `proc.wait()` 等主程序真正结束（含 v7.34 退出清理）再让 launcher 退出，保证 bootloader 清理时孙进程句柄已释放。自检 `[OK] v7.35` 锁定修复逻辑。

> 说明：`RedioNeko.exe` 仍为 PyInstaller `-w -F` 单文件无框打包（用户要"点一个 exe 就能运行"），不能改用 onedir；故采用上述"干净环境 + 等待"从占用侧根治，而非改打包模式。

### 服务进程泄漏修复（v7.18）

退出后残留的 ~2GB 显存进程是 GPT-SoVITS 的 `api_v2.py` 服务（孤儿进程，加载 GPT/SoVITS 权重）。根因是「所有权内存标记」与真实进程状态脱节、且关闭未果时误删 PID 凭证（详见自检 `[OK] v7.18`）：

1. **凭证不再误删**：`stop_service_from_pidfile` 校验失败/强杀失败时不再无条件 `clear_pid_file()`。改用端口探测区分「查询误判」与「进程已退出」——端口仍在监听就保留 PID 凭证供重试，端口无服务才清理僵死凭证。
2. **复用认领所有权**：主程序确保服务就绪时，若 PID 凭证存在（说明是本程序上一轮拉起、跨轮复用的服务），就认领 `SERVICE_STARTED_BY_US=True`；只有确实无凭证的手工服务才保持「退出时不关闭」。
3. **守卫以凭证为准**：`stop_gpt_sovits_service` 守卫改为「内存标记 OR PID 凭证存在」，且仅在凭证确已消失时才复位标记——关闭未果时保留标记，让退出兜底再关一次。
4. **退出强制回收**：退出兜底不再只看内存标记，改为无条件调用 `stop_gpt_sovits_service(force=True)`；`--force` 前置端口探测，避免 PID 被复用时误杀无关进程。手工服务没有 PID 凭证，内部守卫直接返回，绝不误关。
5. **LLM 无此问题**：llama-server 用 CPU（不占显存），`close()` 走 `CTRL_BREAK_EVENT` + `wait(15s)` + `kill()` 两级回收，主程序 `finally` 无条件调用。

### 内容质量门禁（v7.17）

针对实体机长日志暴露、上次仅分析未修的问题逐项优化（详见自检 `[OK] v7.17`）：

1. **拒答/材料不足跳过**：模型输出"材料未提供…无法提供…""材料并未提供…无法从材料中提取…"这类拒答时（多因正文抓取失败、摘要跑题），此前照念一段废话。新增 `is_refusal_reply`，客观段命中拒答信号且无实质内容时整条跳过，不进 TTS。
2. **社媒元数据放宽**：`is_video_meta_page` 原要求"作者 + ≥3 统计项"，"点赞5.1万、转发3.6万、评论区调侃"这类无"作者"字样的帖子漏网。改为统计项 ≥3 即判（或 ≥2 且带作者/主页特征），覆盖社媒帖文。
3. **顿号切句**：切句口径把顿号当软切点，字幕被拆成"预计汽、""柴油价将上调…"。软切分改用不含顿号的 `_CUT_SOFT`（可见长度计算仍含顿号），并列词不再拆；`whisper_subtitle.py` 同款同步。
4. **人格段视角污染**：提示词（system + 两段式要求）明确人格段须以观察员自身身份评价，严禁代入材料里人物的第一人称视角（如"作为某队球迷/某明星粉丝"）。
5. **事实/假新闻约束**：提示词强化人物/机构/球队/时间/数字不得张冠李戴、不得把不同材料混为一谈；"首次/突破/已证明"等重大断言无权威来源支持不得当事实复述。
6. **高风险摘要跳过**：正文抓取失败（如知乎 403）仅凭摘要时，若摘要含敏感人物 + 严重负面指控（大概率谣言），整条跳过，不喂模型、不播报。
7. **stable-ts 尾部对齐兜底**：尾部漏词时未匹配句此前按"已对齐末词时间"当总时长，字幕全挤在前段；改传真实音频时长，按全文字符比例铺满时间轴。
8. **比例号 ∶ 安全化**：`∶`（U+2236，GBK 不可编码）纳入 `tts_broadcaster` / `radio_audio` 两处安全映射，防 TTS 400。

### 内容层五项修复（v7.15）

针对长日志暴露的 5 个问题逐项修复：

1. **提示词回显泄漏**：7B 小模型偶发把 `OUTPUT_FORMAT` 的指令句（"基于给定材料，客观、中立、完整地复述…"）当成正文照抄播报。`clean_for_speech` 落盘前剥离这类指令回显，只留真正的内容。
2. **日文中点导致 TTS 400**：日文中点 `・`（U+30FB）在 Windows GBK(cp936) 无法编码，会让 TTS 请求 400、整轮静音。文本清洗（含标题）统一把 `・` 等符号规范化为 GBK 安全的中文间隔号 `·`。
3. **问候阶段 GTS 重复拉起**：启动预热线程与 `do_greeting` 并发调用 `ensure`，曾各自拉起服务、产生两个 PID。`ensure` 加进程内互斥锁，把"探测+拉起"串行化，后到者见服务已就绪直接复用。
4. **视频型话题漏过门禁**："罗小黑"这类二次创作话题没有新闻正文，检索命中 B站页面，喂给模型的是播放量/弹幕/点赞/投币/作者等页面元数据。新增 `is_video_meta_page` 检测（作者 + 多条统计项），在详情正文收录与上下文构造两处拦截，连 `articles` 通道一并堵住。
5. **标题与正文粘连**：标题落盘做 GBK 安全化并确保句末标点 + 单独成行，防止与正文首句被切句工具合并。

### 磁盘占用：不缓存、不预取

- 整段播报每轮**直接合成** `output.wav` 并 Whisper 对齐 `aligned.srt`，都是覆盖写，`runtime/output/` 始终只有一份，磁盘不会随轮次增长。
- 已移除旧版的缓存与后台预取模块（`radio_cache.py` 及相关 CLI 参数），不再产生 `.radio_cache/` 堆积。
- 若磁盘上仍有旧版遗留的 `cache/.radio_cache/` 目录，可直接手动删除，不影响运行。

---

## 4. 参数速查

| 参数 | 说明 | 默认 |
|------|------|------|
| `--model-dir` / `--llama-dir` | 模型 / llama 二进制目录 | `models` / `llama-bin` |
| `--no-llm` | 不加载模型，仅文字链路 | 关 |
| `--source` | baidu/toutiao/weibo/douyin/bilibili/auto | `baidu` |
| `--count` / `--history-size` | 每轮热点数 / 去重队列容量 | `1` / `50` |
| `--history` | 去重队列文件 | `runtime/state/hot_history.json` |
| `--no-dedup-similar` | 关闭相似度去重、只做逐字精确匹配 | 关（即默认开启相似度） |

> **去重（`v7.1`）**：播过的标题进 `hot_history.json`（FIFO，容量 `--history-size`）。默认除逐字精确匹配外，还用字符 bigram Jaccard≥0.6 / 序列相似度≥0.82 判定「同一件事换说法」，挡住「欢迎宴会→欢迎宴会（多个字）」「请特朗普吃猪脚饭→请特朗普吃猪脚饭（换词）」这类改写重复；短标题（<6字）只走精确匹配防误杀。加 `--no-dedup-similar` 可退回纯精确模式。
| `--detail` / `--context-chars` | 详情篇数 / 投模型字数预算 | `1` / `600` |
| `--tts-engine` | `gpt_sovits`（唯一引擎） | `gpt_sovits` |
| `--file-mode` | 整段播报 + srt 精确字幕 | 关 |
| `--no-service-per-round` | 关闭每轮按需启停服务（退回全程常驻、显存一直占） | 关（即默认每轮按需） |
| `--srt-model` / `--srt-lang` | 对齐模型 / 语种 | `base` / `zh`（强对齐只是给已知文本打时间戳，`tiny`/`base` 已够用且更快；改小可提速，`small` 更慢） |
| `--save-wav` | 不播放，保存逐句音频 | 无 |
| `--silent` | 完全不出声 | 关 |
| `--caption-image` | 圆形挂件图片路径（找不到用内置渐变圆） | 配置里的 avatar.png |
| `--caption-port` | 圆形挂件 TCP 端口 | `17321` |
| `--subtitle` / `--subtitle-demo` | 字幕窗 / 演示 | 关 |
| `--subtitle-config` | 字幕样式文件 | `config/caption_config.json` |
| `--loop` / `--interval` | 常驻循环 / 间隔秒 | 关 / `300` |
| `--selftest` | 全链路自检 | 关 |

---

## 5. 桌面字幕（唯一：PySide6 圆形挂件）

RedioNeko 有两套桌面字幕，`--subtitle` 开启，二者 sink 接口一致、播报链路无感：

### 默认：PySide6 圆形挂件（`orbit`）

- 一张**持续旋转的圆形图片** + 从圆边缘弹出的**自适应气泡字幕**（取圆内平均色做底色、对比色文字）；仅圆区可左键拖动，其余鼠标穿透。
- **独立进程**：主程序拉起 `orbit_widget.py`（`--no-demo`），通过短连接 TCP `127.0.0.1:17321` 推 `__REPLACE__` / `__CLEAR__` / `__FONT__` / `__FONTSIZE__` / `__QUIT__`。这样绕开「Qt 必须在主线程」的限制，挂件崩溃也不影响播报。
- **单托盘（已融入项目）**：挂件以 `--managed` 启动，**不再自建托盘、双击圆也不再自行退出**（双击改为收起气泡）；选图/裁剪/恢复默认圆的入口全部收敛到**主程序托盘**「字幕设置 → 圆形图片」，通过 TCP 让挂件进程弹框执行。全局只有一个托盘图标。
- **子进程所有权**：只有本程序拉起的挂件才由本程序关闭；若端口上已有你手动开的挂件则直接复用、绝不误关。退出时先发 `__QUIT__` 优雅退出，再统一清理子进程。
- **图片**：默认 `C:\Users\Administrator\Desktop\avatar.png`（可在 `config/caption_config.json` 的 `image` 或 `--caption-image` 改），找不到自动用内置紫蓝渐变圆。运行时用主程序托盘「更换圆形图片… / 裁剪圆形图片… / 恢复默认渐变圆」切换。
- **渲染修复（v2 参考版）**：挂件**不用 `setMask`**（透明区分层窗口天然穿透，字幕气泡不会被二值区域硬裁导致不显示）+ `ROT_PAD` 旋转留白（旋转无方角毛边）。上一版字幕不显示即因旧版 `setMask` 硬裁，已换用修复版基线。
- **排障**：挂件进程输出（含真实 import 错误）落 `runtime/log/orbit_widget.log`，日志开头记录**所用解释器路径**。PySide6 探测仅作告警、**不拦截启动**——历史上曾因「pip 装在 A 解释器、脚本跑在 B 解释器」导致预检误判 False、在创建日志前就静默退出（表现为字幕不显示且连日志都没有），现已根治。
- 字号/字体：托盘「字幕设置」可调；配置见 `caption_config.json` 的 `font` / `font_size` / `direction`（气泡弹出方向）。字幕二级菜单只有唯一一种圆形挂件，无后端/类型切换。
- 没装 PySide6 / 端口异常 → 自动降级为无字幕，stderr 有提示，播报照常。若日志里见 `ModuleNotFoundError: PySide6`，按日志第一行「解释器 = ...」用**同一个 Python** 重装：`"<解释器>" -m pip install "PySide6==6.11.3"`。推荐 **6.11.3**：它兼容新 Python（3.10–3.14）且逐像素绘制稳定；**别装 6.12.0**（逐像素绘制有 `none_dealloc` 崩溃 bug，挂件起不来）。老 Python（3.8–3.12）也可选 6.6.1。

> 配置见 `config/caption_config.json`（`image/font/font_size/direction/port` 等）；`--subtitle-save-config` 写回当前样式。

---

## 6. 系统托盘菜单（`--loop` 时出现）

- **显示/隐藏字幕**：**持久化状态**——隐藏后所有后续字幕（含逐句与整段 srt 播报）都不上屏，音频照常播；再次点击「显示字幕」才恢复，切换下一句/下一轮都不会自己弹出来。
- **播报控制**：文本播报…（输入文字即念）/ 立即执行一轮 / 暂停-恢复循环 / 切换下一条热点
  - 「切换下一条热点」= **立即中止当前播报并进入下一轮**：若正在合成/对齐会即时掐断子进程、丢弃半成品；若正在播放则音频与字幕同步停下，不会出现「有声音没字幕」。
- **热搜设置**：重置历史队列 / 来源切换（百度/头条/微博/抖音/B站/auto）
- **TTS语音设置**（唯一引擎 GPT-SoVITS，无引擎切换）
  - GPT-SoVITS目录（当前：…）：选 api_v2.py 所在整合包根目录，覆盖写 `config/gpt_sovits_path.json`
  - 参考音色（当前：…）：刷新预设列表 / `tts_presets/` 下的预设单选（默认“千早爱音”）/ 参考音频语种（zh/ja/en/ko/yue/混合）/ 自定义：选择参考音频（文件名作参考文本）… / 清除音色选择
  - 整段播报+srt精确字幕开关
  - 关闭 GPT-SoVITS 服务进程
- **字幕设置**（唯一一种：圆形挂件，无后端/类型切换）
  - 音量调节…：点击后**先播放「收起当前字幕气泡」动画、再弹出音量条**（与退出时的收回/字幕恢复动画对称）；调节期间**音频不停止、字幕后台继续跑**。弹出无文本圆角矩形 + 横线圆点，拖动圆点左小右大，滑动即时写 `config/volume.json`；**点旋转圆形图片退出**，若播报未结束字幕自动恢复显现。**音量实时生效**：装 `pygame` 后播放中拖动即时变声（播放层监控线程读 volume.json 并 `set_volume`）；没装则降级为「下一段才生效」。
  - 字号增减 / 字体单选
  - 圆形图片：更换圆形图片… / 裁剪圆形图片… / 恢复默认渐变圆
- **关于** / **退出**

> 全局只有一个托盘图标：orbit 挂件以 `--managed` 托管，不再显示自己的托盘，双击圆只收起气泡不退出；生命周期与图片操作都由上面这个托盘统一调度。

> 架构：主线程只做队列消费 + 调度；pystray 子线程只投递指令；worker 线程串行执行含阻塞 TTS 的播报。点击瞬时响应，不被音频拖住。

---

## 7. 热搜来源与 `--source auto`

`auto` 按当前秒个位自动换榜（百度/头条/微博/抖音/B站），某榜失败自动回退下一榜。

---

## 8. 6 个时段划分规则

清晨 5–9 / 上午 9–12 / 午间 12–14 / 下午 14–18 / 傍晚 18–21 / 夜间 21–5（跨零点）。逻辑在 `radio_time.py`。

---

## 9. 自检与测试

```powershell
python src\cyber_radio.py --selftest          # 全链路自检（主程序，含字幕后端接线断言）
cd src
python orbit_caption.py --selftest            # 圆形字幕后端（TCP 协议 / sink 接口）
python tts_broadcaster.py --selftest          # TTS 后端
```

自检不加载模型、不联网、不出声，且产物全部重定向到临时目录，不污染 `runtime/`。

---

## 10. 常见问题

- **托盘不出现**：确认 `--loop` 且 `.venv` 里装了 `pystray`、`pillow`；看 stderr 的 `[托盘] 未启用` 提示。
- **字幕不显示**：需 `--subtitle` 且不加 `--silent`。圆形挂件需 Windows 桌面 + `PySide6`。**先看 `runtime/log/orbit_widget.log`**（连日志都没有说明主程序根本没走到拉起——确认已用新包且带 `--subtitle`）；日志第一行会写「解释器 = ...」，多数是 pip 装到了另一个 Python，用同一个解释器重装 PySide6 即可。见 `ModuleNotFoundError` 用该解释器装 `PySide6==6.11.3`；`none_dealloc` 说明装了 6.12.0，降到 6.11.3。
- **没有声音 / 提示未配置 GPT-SoVITS 目录**：首次必须托盘「TTS语音设置 → GPT-SoVITS目录」选 api_v2.py 所在的整合包根目录（写 `config/gpt_sovits_path.json`）。**配置门禁**：启动后若目录未配置/无效，程序会**阻塞在问候之前**，圆形挂件持续上屏「GPT-SoVITS未配置」；在托盘选好目录后下一轮即检测到就绪、撤销提示，**先执行启动问候、再进入正常播报**。若是在播报途中目录失效（整合包被移动/删除），同样阻塞+上屏，但**恢复后不补问候、直接进入正常播报**。托盘始终可用（服务预热走后台线程），随时可选目录。若提示未配置音色：默认音色是「千早爱音」——往 `tts_presets/千早爱音/` 放入参考音频 + 同名原文 .txt，再在托盘「参考音色 → 刷新预设列表」点一下（或重启）；也可选预设 / 用「自定义：选择参考音频（文件名作参考文本）…」。日语参考音频在预设 `meta.json` 设 `prompt_lang: ja`，或托盘「参考音色 → 参考音频语种」选 `ja`。
- **音量调节（实时生效需要 pygame）**：装了 `pygame` 后播放中拖滑杆即时变声——播放层用 `pygame.mixer` 并起监控线程读 `config/volume.json`，一变就 `set_volume`。**必须用运行程序的同一个 python 装**：在 run.cmd 同目录打开命令行执行 `python -m pip install pygame`（装到别的解释器不起作用）。没装 pygame 则降级为「播放前采样增益、下一段才生效」（纯标准库、不依赖已移除的 `audioop`；0=静音、100=原音量），播报不中断。若发现"音量只对下一段生效"，几乎都是 pygame 装到了别的 python，用同一个解释器重装即可。
- **隐藏字幕后又弹出**：已修复为持久化状态——隐藏后逐句/整段 srt 都不上屏，音频照播；点「显示字幕」才恢复。
- **找不到 llama-server**：放 `bin/llama-bin/`，或用 `--llama-dir` 显式指定。
- **Permission denied 写 log**：v7 已把日志统一到 `runtime/log/`，服务输出走 DEVNULL，不再写脚本目录。

---

## 11. 已验证情况与边界

- 12 个 py 编译通过；`cyber_radio.py --selftest`、`orbit_caption.py --selftest`、`tts_broadcaster.py --selftest` 全绿。
- 自检产物零落盘；整段直接合成、问候整段上屏、`--file-mode` 注入均已回归验证。
- 字幕后端运行时 mock 已验证：复用外部挂件不误关、TCP 指令 `__REPLACE__/__FONTSIZE__/__FONT__/__CLEAR__` 与图片控制 `__CHOOSE_IMAGE__/__CROP__/__RESET_IMAGE__/__IMAGE__` 正确、退出先 `__QUIT__`。
- 单托盘集成已验证：挂件 `--managed` 托管、主程序托盘接管选图/裁剪/恢复默认圆。
- Windows 实机需确认：`api_v2.py` 路径/权重（脚本顶部）、托盘里已选参考音色、`bin/llama-bin/llama-server.exe`、`models/*.gguf`、托盘依赖、`PySide6`（圆形挂件）与图片路径。
