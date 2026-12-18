---
name: xumucopy
description: >-
  Zero-guesswork end-to-end industrial production workflow for replicating viral short dramas and
  e-commerce story videos (Chinese or English) using Flow MCP (Nano Banana 3, 0 credits) for
  4-view character sheets and documentary scene masters + MuseCanvas v0.24.1 (Seedance 2.5,
  480p, 18-30s native multi-shot video) + automated 6-dimension visual and real-ear audio audit
  + 5-second surgical bridge-shot patching + raw 1.0x native-24fps mastering. Use whenever the
  user invokes xumucopy or asks to replicate a viral short drama, swap a product in a benchmark video, generate
  consistent 4-view character sheets via Flow MCP, produce multi-act 20-30s videos on MuseCanvas,
  fix bad clip transitions with 5s bridge shots, or run this full video-drama factory pipeline.
---

# `xumucopy` — 爆款短剧 / 带货剧情片零盲区工业化产线

> **设计原则**：任何 AI 代理读取本 Skill 后，**无需额外猜测、试错或踩坑**，严格按以下 6 阶段 SOP + 配套脚本 + 4 份深度操作手册执行，即可稳定复刻出 2 分钟级（5 幕 `18–30s` 连拍）高一致性、高中文人味、零双嘴穿台、零旁白、零衔接穿帮的电影级带货短剧。

---

## 全局七大铁律（违反任意一条 = 自动 FAIL，禁止交付）

1. **生图与视频通道严格分离（绝不碰 Muse 生图额度）**：
   - **所有母版图片（人物四视图、无人空景、产品图）**：100% 走本地 **`GTAI-1/flow-mcp`（Google Flow · Nano Banana 3 · 0 积分 · 2K）**，绝不使用 Muse 生图（`muse-image` / `muse-image-协议` 会烧光 24 小时视频额度），也不依赖容易 429 限额的内置生图工具。
   - **所有视频生成**：100% 走 **MuseCanvas `v0.24.1`（`muse-video-协议` · 锁定 `480p` · `9:16`）**。
   - **资产失败硬停铁律**：任何人物四视图或场景图生成失败时，**立刻停止并如实汇报**；**严禁私自复用旧图、单正脸图或残缺图顶替开拍**！
2. **人物资产一步直出「标准四视图」（严禁先出三视图再返工）**：
   - 统一采用 **`16:9` 横版无缝浅灰棚拍底**：**左侧 42% 超高清正面大头近景特写 + 右侧 58% 全身正面 / 90° 侧身 / 180° 背面三视图**（无分割线、无文字标签、无美颜磨皮）。详参 [01_flow_mcp_4view_playbook.md](./references/01_flow_mcp_4view_playbook.md)。
3. **MuseCanvas `480p` 防超时 + 单包合集防弹窗 + 顺序出片铁律**：
   - UI 画质永远锁 **`480p`**（防止代理链路触发 3 分钟大文件下载超时）；
   - 永远**新建画布导入**，绝不覆盖/删除用户已有画布；
   - 多幕资产与配置节点用 [build_muse_zip.py](./scripts/build_muse_zip.py) **合并成单个 `.zip` 一次导入**（全片最多 1 次上传确认弹窗）；后续单幕重抽、尾帧续接或补拍 5 秒镜头，**全部留在已打开画布内原地操作（0 额外上传弹窗）**；
   - 同画布内多幕生成必须**顺序逐条执行（生成 → 等待完成 → 立即下载 → 再点下一条）**，避免账号池争抢与下载文件名混淆。详参 [02_musecanvas_v024_ops.md](./references/02_musecanvas_v024_ops.md)。
4. **SD2.5 `18–30s` 结构 + `75/25` 防双嘴穿台 + 中文人味五铁律**：
   - 每条 `28–30s` 控制 **`5–6` 个干净硬切（`HARD CUT TO:`）**、每切必换景别、总口语字数 **`110–130` 汉字**（约 `4–4.5 字/秒`）、严禁慢动作与假数码变焦；
   - **严禁在 50/50 双人平视正脸同框镜头里安排台词**——所有双人对话强制走 **`75/25` 过肩主次镜头**（说话人占 75% 清晰对焦，听者以虚化后脑勺/背肩居前景且脸背对镜头）或单人特写；画外配动作（如塞钱）必须用**纯手部无脸微特写**；
   - **中文人味**：彻底去播音腔/广告朗诵腔，改用真实碎口语、呼白气/轻叹/急喘副语言、4–10 字自然气口、结尾 2 秒严禁双省略号 `……` 防吞音乱码。详参 [03_sd25_30s_prompt_and_human_cn.md](./references/03_sd25_30s_prompt_and_human_cn.md)。
5. **严禁任何旁白 / 画外解说（ZERO Voiceover）**：
   - 包括结尾挂车 CTA 在内，全片每一句话必须由**画内可见角色自然对口型说出**。
6. **强制 6 维度逐帧 + 亲耳听音盲测质检 & 5 秒手术刀补镜法**：
   - 任何一条视频交付前，必须用 [audit_and_splice.py](./scripts/audit_and_splice.py) 导出 `ffprobe` 规格 + 音量检测 + `2fps` 全时轴总表 + `4fps` 口型/产品/接缝条 + **提取 `.mp3` 并用 `read_file` 亲耳通听每个字**；
   - 若仅幕与幕衔接处（3–5 秒）出现朝向/站位/路人穿帮，**绝不推倒重拍整条 30 秒**——改用 **5 秒手术刀补镜法**（`select='gt(scene,0.25)'` 锁帧级 I-frame 切点 + 原画布零上传生成 `5s` 桥接镜 + 无损替换）。详参 [04_audit_and_splice_runbook.md](./references/04_audit_and_splice_runbook.md)。
7. **原生 `1.0x` 原帧率直拼先行（严禁擅自剪辑/变速/加合成配乐）**：
   - 首次交片永远是 **100% 原生 `1.0x` 速度 · 原生 `24fps` · 零合成 Python 正弦波 BGM · 零擅自加倍速/抽帧** 的直拼版；只有在用户看完原片明确要求后，才做精剪、统一调色或加字幕。

---

## 六阶段零盲区标准 SOP（按顺序执行，不得跳步）

### Stage 1：对标视频毫秒级拉片与 5 幕骨架映射
1. 运行一键拆解脚本：
   ```bash
   python3 ~/.gemini/config/skills/xumucopy/scripts/teardown_benchmark.py \
     --video "<对标视频绝对路径>" \
     --out-dir "<项目目录>/ref_teardown"
   ```
2. 用 `read_file` 逐页查看 `overview_1fps_p*.jpg` 并亲耳听完 `audio_part*.mp3`。
3. 输出 5 幕精确映射表（典型 2 分钟爆款带货结构：`30s + 28s + 30s + 28s + 18s = 134s`），锁定：
   - **100% 保留**：情绪反转秒点、景别节奏、核心痛点与尊严高潮；
   - **100% 原创换皮**：全新人物、全新店名与街景、用户指定的新带货产品（把原产品桥段自然改写为新产品的“首露 + 实测高潮 + 角色口播挂车”）。

### Stage 2：Flow MCP 一步直出全套母版资产（0 积分，2–4s 连续出图）
> 详细安装、配置与提示词模板见 [01_flow_mcp_4view_playbook.md](./references/01_flow_mcp_4view_playbook.md)。

1. 检查 Flow MCP 会话状态（首次运行确认专用 Chrome 窗口已登录 Google Flow）；确认环境变量 `FLOW_MCP_PAUSE_MIN_S=2`、`FLOW_MCP_PAUSE_MAX_S=4`（取消默认 25–70s 慢休眠）。
2. 用 [flow_batch_gen.py](./scripts/flow_batch_gen.py) 一次性连续生成本片所需 3 类母版资产（**全部 0 积分**）：
   - **所有核心角色标准四视图**（`16:9`：`T01..Tn_4View.jpeg`，左 42% 大头特写 + 右 58% 全身正/侧/背）；
   - **所有物理场景无人纪实空镜**（`9:16`：`S01..Sn.jpeg`，店招汉字与空间坐标必须在图片阶段 100% 锁死，零人物）；
   - **核心带货商品图**（`P01_3View` + 干净单品主图 `R03_Hero`，零乱码文字）。
3. 用 `read_file` **逐张肉眼验收所有母版图**（检查四视图排版、肤质写实度、店招每个汉字笔画、产品比例）。
4. **用户验收门禁**：把全部母版资产嵌入可视化验收文档发给用户，确认通过后再进入 Stage 3（若用户已明确授权全自动做到成片，可自检全绿后直接推进）。

### Stage 3：SD2.5 分幕剧本撰写 & 单包合集 ZIP 构建
> 提示词撰写铁律与中文人味规范见 [03_sd25_30s_prompt_and_human_cn.md](./references/03_sd25_30s_prompt_and_human_cn.md)；画布 JSON 与合包规则见 [02_musecanvas_v024_ops.md](./references/02_musecanvas_v024_ops.md)。

1. 按幕准备配置文件 `project_spec.json`（每幕严格绑定 `3–6` 张精简参考图，绝不无脑全连；每句台词用大括号 `{"..."}` 包裹，标注角色声线+副语言+75/25 过肩机位）。
2. 运行 [build_muse_zip.py](./scripts/build_muse_zip.py) 自动将图片压至长边 `1600px` 高清 JPEG、生成标准 MuseCanvas `projects.json`、自动连线并注入 `@[node:image-XXX]` 真实参考芯片，同时暂存一份到 `<ArtifactDir>/browser_sandbox/uploads/`。

### Stage 4：MuseCanvas `v0.24.1` 画布生成与下载
> 完整画布 DOM 实操、尾帧续接决策树与防踩坑指南见 [02_musecanvas_v024_ops.md](./references/02_musecanvas_v024_ops.md)。

1. 委派 `browser` 子代理（默认 `Model: "flash"`）打开 `http://localhost:3000`，**一次性导入合集 `.zip` 为全新画布**。
2. 逐条核对配置节点参数：`muse-video-协议` · **`480p`** · **`9:16`** · **`全能参考模式`** · 精确时长（`30s/28s/18s`）· 提示词内联 `@` 芯片全部完整无残留占位符。
3. **顺序逐条生成并立即下载 MP4**（生成一条 → 等完 → 点下载并记录精确文件名 → 再点下一条）。
4. **重要决策（`尾帧续接` vs 独立硬切）**：
   - 仅当下一幕 `0.0s` **维持完全相同的景别与人物朝向**时才用画布原生 `尾帧续接`；
   - 若下一幕需要切换景别（如全景切近景）或切新机位，**禁用 `尾帧续接`**，改用独立 `全能参考模式` 干净硬切，避免人物 180° 诡异拧身。

### Stage 5：6 维度逐帧 + 亲耳听音质检 & 原画布精准修复
> 完整质检标准、一票否决项与 5 秒手术刀补镜流程见 [04_audit_and_splice_runbook.md](./references/04_audit_and_splice_runbook.md)。

1. 对每一条下载的原始 MP4 运行质检脚本：
   ```bash
   python3 ~/.gemini/config/skills/xumucopy/scripts/audit_and_splice.py audit \
     --video "<raw.mp4>" --out-dir "<audit_dir>" --name "<act_name>"
   ```
2. **必须用 `read_file` 同时检查**：
   - `2fps` 全时轴拼图（检查跨幕变脸、服装漂移、道具畸形、人物瞬移、双嘴穿台）；
   - `4fps` 关键口型/产品/接缝验证图；
   - **提取出的 `.mp3` 音频文件（亲耳通听每个汉字！）**——重点拦截尾字吞音乱码（如“一生平安→生计受平社”）、跨轮串词、静音轨。
3. **分情况零弹窗原画布修复**：
   - **某幕台词吞音/串词**：留在已打开画布内，**只改出错那 1–2 句台词**（保留全部 `@` 芯片），重抽该幕（0 上传弹窗）；
   - **两幕交接 3–5 秒人物朝向/站位穿帮**：用 `audit_and_splice.py find-cut` 锁死精确 I-frame 切点，在已打开画布空白处新建 1 个 **`5s · 480p · 9:16`** 桥接节点（复用画布现有图片节点，0 上传弹窗），审计通过后无损替换原幕开头 4–5 秒！

### Stage 6：原生 `1.0x` 原帧率无损直拼交付
1. 全部 5 幕（及必要 5 秒补救镜）验收全绿后，运行：
   ```bash
   python3 ~/.gemini/config/skills/xumucopy/scripts/audit_and_splice.py splice \
     --manifest "<splice_plan.json>" --out "<FullFilm_Raw_1.0x_Native24fps.mp4>"
   ```
   - 统一缩放到主分辨率（`720×1280` `lanczos` + `setsar=1`）、锁定原生 `24fps`（严禁 `24→30` 抽帧卡顿）、`48000Hz` 立体声 `AAC 192k`、`+faststart`。
2. 自动生成**全片 20 帧跨幕总览图**与**每个替换接缝的 4fps 核验图**，全部用 `read_file` 复核确认零 1 帧闪切。
3. 向用户交付：**完整原生直出全片路径 + 分幕原生素材表 + 如实质检报告（包含任何残余微瑕疵，绝不隐瞒）**，再询问是否进入后期精剪/统一调色/字幕环节。

---

## 配套深度手册与脚本索引
- **Flow MCP & 四视图规范**：[01_flow_mcp_4view_playbook.md](./references/01_flow_mcp_4view_playbook.md)
- **MuseCanvas `v0.24.1` 画布实操手册**：[02_musecanvas_v024_ops.md](./references/02_musecanvas_v024_ops.md)
- **SD2.5 `18–30s` 提示词 & 中文人味规范**：[03_sd25_30s_prompt_and_human_cn.md](./references/03_sd25_30s_prompt_and_human_cn.md)
- **6 维度质检 & 5 秒补镜替换手册**：[04_audit_and_splice_runbook.md](./references/04_audit_and_splice_runbook.md)
- **可执行脚本**：[teardown_benchmark.py](./scripts/teardown_benchmark.py) · [flow_batch_gen.py](./scripts/flow_batch_gen.py) · [build_muse_zip.py](./scripts/build_muse_zip.py) · [audit_and_splice.py](./scripts/audit_and_splice.py)
