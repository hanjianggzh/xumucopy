---
name: xumucopy
description: >-
  End-to-end viral short-drama and e-commerce video replication workflow adaptable to any
  user-specified AI canvas or generation platform (node-based canvases, web studios, or local
  pipelines): benchmark teardown, anti-dedup original master assets, Wide/Medium establishing
  start frames, zero-voiceover pure character-dialogue scripting, strict 180-degree real-world
  eyelines, last-frame continuity chaining (preferring native in-canvas tail-frame extraction
  to avoid repeated upload prompts), FFmpeg zero-overlap mastering, and end-of-workflow
  full-film visual + real-ear blind review. Use whenever the user invokes xumucopy or asks to
  replicate/produce a continuous AI short drama or product story video from scratch through
  final mastered MP4 on their chosen canvas/platform.
---

# `xumucopy` — 连续性爆款短剧/带货复刻全流程工作流（通用画布版）

本技能为单一完整版实战手册，适配**用户指定的任意 AI 画布或视频生成平台**（如节点式 AI 画布、网页生成工作台或本地产线），覆盖从“拿到对标视频”到“导出最终母版并完成总审阅”的全部步骤、禁区、模板与参数规范。

---

## 全局六大铁律（贯穿全程，零妥协）

1. **严禁任何旁白 / 画外音解说（ZERO Voiceover — 最高红线）**：
   - 不管做什么题材、什么语言、什么结尾转化（CTA），**全片绝对不允许出现任何旁白、画外音独白、解说词或背影画外口播**！
   - 全片每一句话都必须是**画内真实出镜角色面对面交流的自然对白**（哪怕结尾种草/转化，也必须通过画内顾客/店主/邻里之间的真实互动对话自然带出，绝不许用旁白兜底）。
2. **景别倒金字塔（根治“大头近景症”）**：
   - 全片 **≥65–70% 必须为远/全/中景（`Z7/Z6/Z5`）**，保留完整环境、道具车、肢体动作与空间呼吸感；近景/特写（`Z3/Z2`）仅用于情绪爆发或商品/烹饪操作细节。
3. **180° 真人视线逻辑**：
   - 谁说话、听谁说话，眼睛就必须直视那个人（或自然低头看手中商品/锅/道具）；**严禁无故瞄镜头、盯镜头或看空气**。
4. **单人口型严格隔离**：
   - 同框出现 2 人及以上时，任意时间窗内 **仅 1 名说话者动嘴**，其余听者严格闭唇静听或纯背肩过肩（OTS），彻底杜绝“双人同时动嘴”。
5. **同场景严守“截尾帧续拍”，跨场景才换新起幅图**：
   - 同一连续地点/时间的相邻 10 秒片段必须用上一镜尾帧做下一镜 `0.0s` 首帧；只有切换物理地点或跨时间（如老街→后厨→老屋→次日清晨）才启用新的宽/中景场景起幅图。
6. **画布适配、零破坏与最小化上传弹窗**：
   - 严格使用**用户指定的画布/平台与模型**；绝不删除或覆盖用户已有项目/画布；
   - 批量资产/起幅图/独立开场镜优先合并批次导入或同画布管理；同一连续场景的后续续拍，**若目标画布支持原生「截取尾帧 / 尾帧续接」功能，优先直接留在当前已打开画布内原地续拍**，彻底避免反复触发本地文件上传弹窗。

---

## Stage 1：对标拉片与需求锁定

### 应该做什么（DO）
1. **量化拆解对标视频**：
   - 用 `ffprobe` 读取精准时长、分辨率、画幅（`9:16`）与帧率；
   - 按 `1fps` 导出带时间戳的全片拼图，并抽离原音频；
   - 拆出爆款骨架：黄金 3 秒强反差钩子 → 冲突升温 → 情绪/态度反转 → 核心商品自然融入剧情 → 尊严/温情高潮 → 善举落地 → 善意回响与自然画内种草收尾。
2. **明确锁定用户约束与目标画布**：
   - **目标画布与模型锁定**：确认用户指定的画布/平台地址（或当前已打开的画布项目）、生图模型、视频模型（确认是否支持多图参考/首尾帧/原生音频），以及默认分辨率与单段时长（如 `10s · 9:16`）。
   - **语言与音频路线**：默认以用户当次指定为准（如：模型原生纯英文、不加字幕、不用外置 TTS；或中文原生等），绝不擅自套用旧习惯。
   - **防查重边界**：角色脸型、穿搭、店铺名称 100% 原创防查重；核心带货商品包装 100% 忠实还原。
   - **截取商品真源图 `P00`**：从对标视频中最清晰、无遮挡的一帧截出商品实拍图，作为后续锁死商品文字与配色的唯一真源。

### 不该做什么（DON'T）
- ❌ 不要把对标原视频直接当作参考视频硬喂给所有镜头（会诱发 AI 模仿原片节奏提前切镜、串脸或带入原视频杂音）。
- ❌ 不要忽略原片的真实镜头距离与人物占比（必须先看 1fps 拼图确认原片大量使用中全景）。
- ❌ 不要硬编码未获用户指定的画布工具或模型名。

---

## Stage 2：核心参考资产定妆（人物 / 商品 / 主场景）

### 应该做什么（DO）
1. 在用户指定的画布中新建项目/分组（合并单次导入或原地批量创建，避免重复上传），使用用户指定的文生图/图生图模型（`9:16`）一次生成 3 类底层锁定资产：
   - **原创角色定妆照（`C01..Cn`）**：每名核心角色 1 张独立正面微侧定妆照，固定年龄、五官、发型、真实自然素颜肤质与唯一固定服装/围裙/围巾。
   - **商品与核心道具实拍图（`P01`, `P02`）**：锚定 `P00`，生成“带核心道具的全套商品图”（如手推车+整箱商品）与“单袋高清近景图”，死锁商品品牌汉字、Logo 与色块 100% 零错字。
   - **主场景空镜（`S01`）**：锁死门头牌匾汉字、门窗结构、街对面地标（如药店、路牌等）的固定空间位置。
2. 生成后逐张核对：确保所有原创人脸不撞脸对标、所有牌匾与商品包装文字笔画 100% 准确。

### 不该做什么（DON'T）
- ❌ **绝不直接拿半身/大头定妆照（`C01`/`C02`）作为视频起幅参考图！**（直接喂半身肖像会导致视频模型锁定怼脸近景，全片人物脸巨大。）
- ❌ 不要指望视频模型在空白道具/招牌上临时“写汉字”——一切关键文字必须在图片阶段 100% 锁死。
- ❌ 不要写负向触发词（如“严禁红眼眶/不要哭得丑”），一律用正向写实描写（如“自然健康老人肤质、平静湿润眼眸”）。

---

## Stage 3：纯台词无旁白分镜剧本 + 宽/中景场景起幅图

### 应该做什么（DO）
1. **划分“独立场景”与“连续链条”**：
   - 将全片按物理地点/时间分组（例：场景1 老街连续链 `E01→E07`；场景2 后厨 `E08`；场景1B 门前送汤送药 `E09`；场景3 农村暖炕连续链 `E10→E11`；场景4 次日爆满与街坊互动收尾 `E12→E13`）。
   - **每个物理场景只生成 1 张专属宽/中景起幅图（`KF_*`）**，在目标画布中合并批次一次生成。
2. **编写 100% 纯画内对白剧本（严禁任何旁白！）**：
   - 每句台词必须明确归属到**画内正在出镜并面对某人说话的具体角色**；
   - 结尾转化/种草也必须设计为**画内真实对话**（例如：次日排队的老顾客对身旁邻里或老板笑着说“他家做菜用这调料真鲜，家里缺调料的赶紧备上！”——**绝不允许出现角色背对镜头走路同时播放画外旁白！**）。
3. **严格遵守 10 秒台词字数预算与早开口纪律**：
   | 语言 | 10 秒安全字数/词数 | 开口时间要求 | 说完目标时间 | 常见翻车原因 |
   |---|---|---|---|---|
   | **纯英文（Native Audio）** | **18–24 词**（极限 26 词） | `0.2–0.4s` 立即开口 | `8.2–9.4s` 前说完 | 前摇发呆 >2s + 超过 26 词必然在 9.9s 切掉尾词 |
   | **纯中文（Native Audio）** | **30–42 字** | `0.2–0.4s` 立即开口 | `8.5–9.4s` 前说完 | 定语过长或停顿过多导致吞尾字 |
4. **景别控制表（起幅图与视频均严格对照执行）**：
   | 景别代号 | 中文景别 | 相机距离与人物占画高 | 适用剧情功能 | 全片占比 |
   |---|---|---|---|---|
   | `Z8` | 远景 (LS) | 8–15m，人物占 20–35% | 晨光街景、环境交代、人物远景互动 | 5–10% |
   | `Z7` | 全景 (FS) | 4.5–6m，头到脚完整占 45–55% | 场景建立（门头+整车+街景）、热闹排队、喊人奔跑 | 25–30% |
   | `Z6` | 中全景 (MFS) | 3–4m，膝上/大半身+完整道具车 | 连续双人对手戏主力景别、商品整车展示、室内双人对话 | 30–35% |
   | `Z5` | 中景 (MS) | 2–2.5m，腰上带充裕空间留白 | 情绪推进、掏钱/推辞/分钱、后厨灶台加调料 | 20–25% |
   | `Z3/Z2` | 近景/特写 | 0.8–1.5m | 仅限情绪泪点、商品细节/盛汤微距操作 | ≤15% |
5. **宽/中景场景起幅图标准提示词骨架（`KF_*`，9:16）**：
   *(按目标画布的参考图引用语法替换 `[REF_S01]` / `[REF_C01]` 等占位符)*
   ```text
   9:16 vertical 35mm [wide full-body / medium-full] establishing cinema shot ([Z7/Z6/Z5], camera [X] meters back showing [full bodies head-to-toe / waist-up] with generous [sky/street/room] breathing room — NOT a close-up).
   Location strictly matches [REF_S01]: [locked signboard text, doorway, background landmarks].
   Screen-LEFT (occupying ~[45–50]% height): [REF_C01] [exact outfit/action], eyes locked DIRECTLY right onto [Partner]'s face (NEVER looking at the camera).
   Screen-RIGHT (occupying ~[45–50]% height): [REF_C02] [exact outfit/action beside full prop REF_P01], eyes locked DIRECTLY left into [Partner]'s eyes (NEVER looking at the camera).
   35mm realistic cinema still, natural daylight, authentic film grain, realistic skin texture, NO subtitles, NO watermarks, strict real-world eyelines.
   ```

### 不该做什么（DON'T）
- ❌ **绝不在任何镜头（包括结尾 CTA）里写旁白、画外独白或解说词！**
- ❌ 不给连续场景的每一段都重新出独立起幅图（会破坏连续性）。
- ❌ 不让起幅图中的人物直视镜头（起幅看镜头会导致视频全程视线跑偏）。
- ❌ 不把超过字数预算的长难句塞进 10 秒镜头。

---

## Stage 4：分轮并发起幅 + 尾帧链式续拍（画布自适应）

### 应该做什么（DO）
1. **第 1 轮（批量并发所有独立场景开场镜）**：
   - 将所有不互相依赖的场景首镜（如 `E01`, `E08`, `E09`, `E10`, `E12`）在同一新画布/批次内一次并发生成；
   - 模式锁定：用户指定画布的多图全能参考模式（或首帧+主体参考模式）、`9:16 · 10s`、开启原生音频、关闭水印；
   - 每个视频任务将对应场景起幅图 `KF_*` 放在 **首位（首帧 / 图片1）**，后接该镜所需角色/商品主资产，提示词开头明确从首帧精准 `0.0s` 起幅。
2. **第 2 轮起：同一连续场景采用“截尾帧 → 续下一段”（双路径自适应）**：
   - **路径 A（首选 — 目标画布支持原生「截取尾帧 / 尾帧续接」）**：
     1. 留在当前已打开的同一个画布中，右键或选中上一镜成功生成的视频节点 → 点击原生 **`截取尾帧` / `尾帧续接`** 生成精准尾帧图片节点；
     2. 在同一画布内新建下一镜视频节点，按顺序接入 `1: 上一镜尾帧`（作为首帧/图片1）+ 画布内已有的角色/商品参考资产；
     3. 清晰度优先选择该平台实测最稳且画质锐利的档位（避免高峰期高档位长时间拥堵超时）；
     4. 生成完成后直接下载单条 MP4，全程 **0 次本地批量导入、0 次上传弹窗**！
   - **路径 B（兜底 — 目标画布不支持原生截尾帧）**：
     1. 下载上一镜 MP4 后，用 `ffmpeg -y -sseof -0.12 -i prev.mp4 -frames:v 1 -q:v 2 tail_prev.jpg` 提取精准清晰尾帧；
     2. 将该尾帧作为下一镜首帧/图片1 接入目标画布继续生成。
   - *(注：每次续拍下一镜前，快速确认上一镜成功生成且尾帧清晰可用即可顺畅往下链；全面深度质检统一放在全流程结束后的 Stage 6 总审阅。)*
3. **链式续拍“景别呼吸法”（防止越链越怼脸）**：
   - 连续多镜续拍时，若上一镜缓慢推进到了 `Z5` 中景，下一镜必须主动安排柔和缓拉（`smooth gentle pull-back from Z5 medium to Z6 medium-full so full cart & both bodies come comfortably back into view`），让镜头像电影摄影机一样有推有拉。
4. **尾帧链式续拍标准提示词骨架（10s，纯画内对白无旁白）**：
   ```text
   SEAMLESS CONTINUATION: Start at 0.0s from the EXACT frame, lighting, weather, and character positions of [START_FRAME / 图片1] ([brief recap of left/right characters & foreground props]). Single unbroken 10s take, [steady Z6 medium-full / smooth gentle pull-back from Z5 to Z6] keeping both characters and key props clearly visible (do NOT zoom into tight close-ups!).
   0.3–[T1]s: Screen-[LEFT/RIGHT] [Speaker A] [concrete action], looking directly into [Partner]'s eyes, speaking right away at 0.4s in a [voice tone] [English/Chinese] voice (ONLY [Speaker A] speaks; [Listener] keeps lips completely closed while listening silently): "[on-screen dialogue only, within word budget]"
   [T1+0.3]–[T2]s: [Speaker A] stands silently with lips closed. Screen-[RIGHT/LEFT] [Speaker B] responds looking directly into [Speaker A]'s eyes (ONLY [Speaker B] speaks): "[on-screen dialogue only]"
   [T2]–10.0s: Both hold naturally in clean Z6 framing with lips closed, eyes locked on each other.
   35mm realistic cinema footage, natural daylight, authentic film grain. AUDIO & SPEECH: 100% pure natural on-screen character dialogue ONLY (ZERO narrator, ZERO voiceover, ZERO subtitles, ZERO text overlays, ZERO background music — subtle ambient foley only). STRICT SINGLE-SPEAKER LIP DISCIPLINE: ONLY the active speaker moves their lips; all non-speaking people keep lips completely closed. STRICT REAL-WORLD EYELINE: characters ALWAYS look directly into each other's eyes — NEVER glance or stare into the camera lens.
   ```
5. **后端异常与用户接管铁律**：
   - 若生成平台返回超时提示并要求“先到平台核对，切勿直接重复生成”，**必须立刻停止重试并通知用户核对上游平台**，绝不死循环刷单浪费积分；
   - 若用户在浏览器面板接管标签页，**立即暂停所有浏览器操作**，等用户交回控制权再继续。

### 不该做什么（DON'T）
- ❌ 绝不在支持原地截尾帧的画布里每续拍 1 个镜头就重新打 1 个 `.zip` 上传（反复触发上传弹窗）。
- ❌ 绝不连续 5 个镜头都写 `push-in / 缓推`（必然越拍越近成大头贴）。
- ❌ 绝不删除或覆盖用户原有旧画布/旧项目。
- ❌ 绝不在任何一镜的提示词里加入 `voiceover`、`narration`、`旁白`、`画外音`。

---

## Stage 5：专业剪辑与母版封装（零漂移 + 零人声重叠）

### 应该做什么（DO）
结合 `ffmpeg-best-practice` 与 `drama-explainer` 规范执行工程化剪辑：
1. **先探测物理规格与语音毫秒边界**：
   - 用 `ffprobe` 检查全部原片分辨率与帧率（如全为原生 `24fps`），**直接沿用原生帧率 CFR**，不要盲目强转 `25/30fps` 制造抽帧抖动；
   - 用 Python RMS/VAD 扫描每镜语音起止毫秒，避免裁切误伤首尾音节；若某镜尾段有纯动作怪异穿帮（且台词早已结束），导出该段 2fps 细审条并在有效动作完成瞬间精准裁切。
2. **逐镜统一预处理**：
   - 统一缩放到标准竖屏 `720×1280`（`scale=720:1280:flags=lanczos,setsar=1,fps=<native_fps>,format=yuv420p`）与 `48kHz` 立体声 PCM；
   - 每镜音频首尾加 `25–30ms` 微淡入淡出彻底消除切点爆音。
3. **三类转场铁律（彻底消灭人声重叠）**：
   - **同场景尾帧续拍之间（如 `E01→E07`、`E10→E11`）**：一律 **`0.00s` 无缝硬切**，保持一镜到底的电影顺滑感；
   - **跨地点且两端均为无台词环境动作（如抱箱进门 → 汤锅微沸）**：可用 `0.30–0.35s` 柔和叠化（`xfade` + `acrossfade`），**务必在滤镜最前端给所有视频流设 `fps=<native_fps>,settb=1/24000` 并在每次拼接后补 `settb=1/24000`**，防止 FFmpeg `xfade` timebase 不一致报错退出码 `234`；
   - **跨地点/跨天且后镜开口极早（`<0.3s` 说话）**：**严禁使用 `acrossfade` 叠化**（会导致前镜尾字与后镜首字叠音打架！），改用 **前镜尾部 `0.25–0.45s` 画面淡出 + 后镜头部 `0.25–0.30s` 画面淡入的呼吸转场（零音频重叠）**。
4. **原生对白优先 + 轻柔原创三幕动态压低配乐**：
   - 100% 保留干净画内原生对白与自然环境音；
   - 叠加克制原创三幕纯器乐铺底（如轻柔毛毡钢琴 + 温暖大提琴），按实时语音能量包络自动压低（人声期约 `-23~-25 dB` 绝不抢戏，转场留白柔和托底）；
   - 严格按用户要求决定是否烧录字幕（用户指定无字幕时，绝对不加任何字幕）。
5. **最终母版封装标准**：
   - 视频：`libx264`、`high` profile、`crf 18`、`yuv420p`、原生 CFR 帧率、`-movflags +faststart`；
   - 音频：`loudnorm=I=-16:TP=-1.5:LRA=11`、`aac 192k`、`48kHz` 立体声。

### 不该做什么（DON'T）
- ❌ 不要直接用 `ffmpeg -f concat -c copy` 粗暴拼 AI 原片（必现音画漂移或卡帧）。
- ❌ 不要在 `xfade` 前漏设统一 `settb=1/24000`（必报错 234）。
- ❌ 不要在后镜早开口的跨场景切点强上 `acrossfade`（必现 0.15–0.3s 人声重叠）。
- ❌ 不要让 BGM 盖过人声，也不要违背用户字幕开关要求。

---

## Stage 6：全流程结束后的总审阅与返工闭环（Final End-to-End Review）

> **执行时机**：全部镜头生成、剪辑与母版 MP4 封装完成之后，**交付用户之前**统一执行此总审阅。不通过绝对不交片！

### 1. 生成全片盲测审阅包
直接以最终母版 `Final.mp4` 为唯一输入（严禁只看中间草稿）：
1. **全片视觉拼图**：从 `00:00` 到最后一秒，按 `0.5fps`（每 2 秒 1 帧）生成带时间戳的 4×4 拼图组（`visual_part1..N.jpg`），逐帧通看全片；
2. **全片完整音频切片**：从 `00:00` 到最后一秒，每 30 秒切一段 MP3（`audio_part1..N.mp3`），**1 秒不漏真耳通听全片**；
3. **技术规格校验**：`ffprobe` 核实分辨率 `720×1280`、`yuv420p`、原生 CFR 帧率、`48kHz` 立体声、总时长与体积。

### 2. 八维总审阅红线清单（逐项必须 100% PASS）
- [ ] **零旁白核验**：全片是否存在任何旁白、画外独白或背影画外口播？（有则必须返工改为画内真实角色对白！）
- [ ] **故事因果与连续性**：不靠任何脑补，从头到尾能否一眼看懂每个人的动机、动作与时空承接？同场景尾帧续拍切点是否丝滑无跳帧？
- [ ] **景别节奏核验**：全片是否保持 ≥65% 远/全/中景舒展构图，彻底摆脱“大头贴”压迫感？
- [ ] **180° 真人视线核验**：是否全片角色都直视对话对象或手中道具，无诡异盯镜头/看空气？
- [ ] **单人口型与唇音同步**：同框双人镜头是否零“同时动嘴”？每句台词与说话人口型是否吻合？
- [ ] **商品与文字道具守恒**：核心商品包装汉字、店铺招牌、道具（如手推车货品、现金、汤桶、药袋）是否跨镜守恒、零错字、零畸变？
- [ ] **全片音频零瑕疵核验**：真耳通听确认 **0 切尾**（无 9.9s 吞半个词）、**0 跨场景人声重叠**（哪怕 0.15s 串音也必须修）、**0 切点爆音**、**配乐不压人声**、**语言 100% 纯净**。
- [ ] **字幕与画幅合规**：是否严格遵守用户字幕要求、无黑边、无水印、无怪异尾帧残留？

### 3. 实战 7 大高频坑与低成本返工阶梯

| 发现的问题类型 | 根因定位 | 最低成本精准修复方式 |
|---|---|---|
| 1. 人物脸太大像大头贴 | 起幅图过近或连续多镜一直 `push-in` | 重出宽景起幅图或该镜改为 `Z5→Z6` 缓拉重拍 |
| 2. 说话不看人 / 瞄镜头 | 提示词未锁死左右互视轴线 | 补齐左右站位与直视对方指令，原位重拍该镜 |
| 3. 同框双人同时动嘴 | 未写清秒数归属与听者闭唇 | 补全分段说话权与听者闭唇指令（或改 OTS），原位重拍 |
| 4. 出现旁白 / 画外音 | 剧本偷懒写了 VO/旁白 | 删除旁白，改写为画内角色面对面自然对白重拍该镜 |
| 5. 10 秒末尾吞词切尾 | 前摇停顿过长或词数 >26 词 | 精简至 18–24 词并强制 `0.3–0.4s` 开口，在目标画布原位重拍 |
| 6. 镜尾最后 1–2 秒出现无台词怪动作 | 台词已结束但 AI 尾段自由发挥 | **无需重拍**！导出 2fps 尾段条，后期在有效动作完成瞬间精准裁切 |
| 7. 跨场景切点 `0.15–0.3s` 人声重叠 | 后镜早开口却用了 `acrossfade` 叠化 | **无需重拍**！剪辑脚本改用前淡出+后淡入呼吸转场，重封并复听验证 |

### 4. 终审通过与交付
只有当上述 **8 维总审阅清单全部 100% PASS**（若有返修则必须对**最新重封的最终 MP4** 重新复看/复听确认）后，才向用户交付最终成片与关键成果摘要。
