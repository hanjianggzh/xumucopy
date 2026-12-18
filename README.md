# xumucopy (v2.0)

> **Zero-Guesswork End-to-End AI Short-Drama & Viral E-Commerce Video Factory Skill**
> 爆款短剧 / 中文情感带货剧情片 **零盲区工业化复刻工作流**（Flow MCP 四视图 + MuseCanvas `v0.24.1` SD2.5 `18–30s` + 中文人味 + 6 维逐帧听音质检 + 5 秒手术刀补镜）

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Format-Agent%20SKILL.md-blue.svg)](./skills/xumucopy/SKILL.md)

`xumucopy` v2.0 沉淀自真实 2 分钟级（5 幕 `135s`）爆款带货短剧从零到成片实战，兼容 **Antigravity、Claude Code、Codex、Cursor** 等所有支持开放 `SKILL.md` 标准的 AI 代理。

为了让**任何 AI 不靠额外思考或试错即可 1:1 复刻整套产线**，本仓库采用 **「主总控 + 4 份细节手册 + 4 个可执行脚本」** 三层零歧义架构：

```text
skills/xumucopy/
├── SKILL.md                                   # 主总控：7大硬红线 + 6阶段SOP + 门禁停止条件
├── references/
│   ├── 01_flow_mcp_4view_playbook.md          # Flow MCP 安装/2-4s连跑 + 标准四视图(左42%大头+右58%正侧背) & 无人空景模板
│   ├── 02_musecanvas_v024_ops.md              # MuseCanvas v0.24.1 画布实操：480p防超时、单包防弹窗、@芯片绑定、尾帧续接vs硬切决策树
│   ├── 03_sd25_30s_prompt_and_human_cn.md     # SD2.5 18-30s 容量、75/25防双嘴穿台、中文去播音腔拉满人味5铁律
│   └── 04_audit_and_splice_runbook.md         # 6维逐帧+亲耳听音盲测、一票否决红线、5秒手术刀补镜无损替换术
└── scripts/
    ├── teardown_benchmark.py                  # Stage 1：对标视频一键毫秒级拆解(1fps总览 + 镜头矩阵 + 分段MP3)
    ├── flow_batch_gen.py                      # Stage 2：Flow MCP (Nano Banana 3 · 0积分 · 2-4s连跑) 批量生图
    ├── build_muse_zip.py                      # Stage 3：多幕合集ZIP生成器(自动1600px压图 + @node芯片自动连线)
    └── audit_and_splice.py                    # Stage 5/6：2fps/4fps质检 + MP3抽音 + I帧切点探测 + 原生24fps无损替换直拼
```

---

## 核心七大实战铁律

1. **生图与视频通道严格分离**：全部母版资产走 **`GTAI-1/flow-mcp`（Nano Banana 3 · 0 积分 · 2K）**，绝不消耗 Muse 视频额度；生图失败必须硬停汇报，严禁私自用旧图顶替。
2. **人物一步直出「标准四视图」**：`16:9` 横版无缝浅灰棚拍底（左 42% 超清正面大头特写 + 右 58% 全身正面/90°侧面/180°背面），锁死脸部微细节与 360° 穿搭。
3. **画布单包合集 + `480p` 防超时 + 顺序出片**：多幕合并成单个 `.zip` 一次导入（全片最多 1 次上传确认），重抽与补拍全部在原画布原地复用（0 额外弹窗）；UI 锁 `480p · 9:16`。
4. **SD2.5 `18–30s` 架构 + `75/25` 防双嘴穿台 + 中文人味五铁律**：严禁 50/50 正脸双人对话；去播音腔/广告朗诵腔，改用真实北方市井碎口语与呼白气/轻叹/喘息副语言；结尾 2 秒禁双省略号 `……` 防吞音乱码。
5. **严禁任何旁白（Zero Voiceover）**：含结尾挂车 CTA 在内，100% 由画内可见角色自然对口型说出。
6. **6 维度逐帧 + 亲耳听音质检 & 5 秒手术刀补镜法**：每条片必须导出 `2fps/4fps` 拼图并亲耳通听 `.mp3`；仅衔接处 3–5 秒穿帮时用 `find-cut` 锁帧级 I-frame 切点 + 原画布补拍 `5s` 桥接镜无损替换。
7. **原生 `1.0x` 原帧率直拼先行**：首版永远交付 100% 原生 `1.0x · 24fps` 直拼版（严禁 `24→30` 插帧卡顿与 Python 正弦波 BGM），待用户验收后再按需精剪/调色/加字幕。

---

## 快速安装（Installation）

### 方式 1：命令行一键安装（`skills` CLI）
```bash
npx skills add hanjianggzh/xumucopy
```

### 方式 2：手动克隆安装
```bash
git clone https://github.com/hanjianggzh/xumucopy.git

# Antigravity（全局）
cp -r xumucopy/skills/xumucopy ~/.gemini/config/skills/

# Claude Code（全局）
cp -r xumucopy/skills/xumucopy ~/.claude/skills/

# Codex（全局）
cp -r xumucopy/skills/xumucopy ~/.codex/skills/

# 跨客户端通用（.agents）
mkdir -p ~/.agents/skills && cp -r xumucopy/skills/xumucopy ~/.agents/skills/
```

---

## 使用方式（Usage）

安装完成后，在任意支持 `SKILL.md` 的 AI 助手里直接说：

> 「调用 `xumucopy`，按全套四视图 + MuseCanvas 18–30s 流程复刻这个爆款带货视频，产品换成手工锻打老式铁菜刀，先出母版资产验收，再连拍全片并完成逐帧听音质检。」

---

## 环境依赖（Prerequisites）

- **Google Flow + [`GTAI-1/flow-mcp`](https://github.com/GTAI-1/flow-mcp)**（Node.js `>=22` + Google Chrome，0 积分生图）
- **MuseCanvas `v0.24.1+`**（支持原生 `4–30s`、`全能参考模式` 与 `尾帧续接`）
- **FFmpeg / FFprobe** 与 **Python 3**（标准库即可，零额外 pip 依赖）

---

## License

[MIT License](./LICENSE)
