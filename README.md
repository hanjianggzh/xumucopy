# xumucopy

> **Universal End-to-End AI Short-Drama & Viral E-Commerce Video Replication Skill**
> 通用型连续性爆款短剧 / 情绪带货短视频 AI 全流程复刻技能（不限画布与模型）

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agent Skills](https://img.shields.io/badge/Format-Agent%20SKILL.md-blue.svg)](./skills/xumucopy/SKILL.md)

`xumucopy` 是一套沉淀自真实从零到成片实战的 **Agent Skill**，兼容 **Antigravity、Claude Code、Codex、Cursor** 等支持开放 `SKILL.md` 标准的 AI 编程与多模态代理，且**完全不绑定特定画布或视频模型**（适配任意节点式 AI 画布、网页视频工作台或本地管线）。

---

## 核心特性（六大实战铁律）

1. **严禁任何旁白 / 画外音（Zero Voiceover）**：全片（含结尾转化/种草 CTA）一律通过**画内真实出镜角色面对面自然对白**完成，绝不出现旁白或画外独白。
2. **景别倒金字塔（Wide / Medium First）**：全片 **≥65–70%** 采用远/全/中景（`Z7 / Z6 / Z5`），通过专属场景起幅图与链式续拍“景别呼吸法”，彻底根治 AI 视频“大头贴近景症”。
3. **180° 真人视线逻辑（Strict Real-World Eyelines）**：严格锁定角色左右站位与互视轴线，说话看人、干活看道具，绝不诡异盯镜头或看空气。
4. **单人口型严格隔离（Anti Double-Lip-Sync）**：同框双人戏精准划分秒数归属与听者闭唇约束，彻底杜绝“两人同时动嘴”穿帮。
5. **尾帧链式续拍（Last-Frame Continuity Chaining）**：同一连续场景严格遵守 `上一镜尾帧 → 下一镜 0.0s 首帧` 续拍（支持原生「截取尾帧」的画布原地无弹窗续拍；其余平台用 FFmpeg 自动抽尾帧兜底），跨物理地点/时间才换新起幅图。
6. **零串音精剪 + 末尾全片盲测（Zero-Overlap Mastering & End Review）**：原生 CFR 帧率统一、早开口跨场景切点采用淡出/淡入零重叠呼吸转场、动态人声压低配乐与 `-16 LUFS` 响度标准；全流程结束后统一执行 **全片 0.5fps 视觉 + 100% 真耳音频八维盲测闭环**。

---

## 六阶段完整流程

```text
Stage 1: 对标拉片与需求锁定（1fps拆解 + 商品真源图 + 锁定目标画布/模型/语言）
   ↓
Stage 2: 核心参考资产定妆（原创防查重人脸 + 零错字商品包装 + 固定主场景空镜）
   ↓
Stage 3: 纯画内对白无旁白剧本 + 宽/中景场景起幅图（10s 字数预算 + Z7/Z6/Z5 构图）
   ↓
Stage 4: 分轮并发起幅 + 尾帧链式续拍（同场景连续续拍 + 景别呼吸法）
   ↓
Stage 5: FFmpeg 专业剪辑与母版封装（原生 CFR + 零人声重叠转场 + -16 LUFS）
   ↓
Stage 6: 全流程结束后的总审阅与返工闭环（全片 0.5fps 视觉 + 全片真耳音频 + 八维红线清单）
```

完整规范、景别速查表、10 秒台词预算表、提示词骨架与 7 大踩坑返工阶梯请见：[skills/xumucopy/SKILL.md](./skills/xumucopy/SKILL.md)。

---

## 快速安装（Installation）

### 方式 1：命令行一键安装（支持支持 `skills` CLI 的客户端）
```bash
npx skills add hanjianggzh/xumucopy
```

### 方式 2：手动拷贝到对应 AI 工具的 Skills 目录

先克隆仓库：
```bash
git clone https://github.com/hanjianggzh/xumucopy.git
```

然后按你使用的工具复制到对应目录：
- **Antigravity（全局）**：
  ```bash
  cp -r xumucopy/skills/xumucopy ~/.gemini/config/skills/
  ```
- **Claude Code（全局）**：
  ```bash
  cp -r xumucopy/skills/xumucopy ~/.claude/skills/
  ```
- **Codex（全局）**：
  ```bash
  cp -r xumucopy/skills/xumucopy ~/.codex/skills/
  ```
- **Cursor / 项目级通用**：
  ```bash
  mkdir -p .agents/skills && cp -r xumucopy/skills/xumucopy .agents/skills/
  ```

---

## 使用方式（Usage）

安装完成后，在对话中直接提供对标视频并指定你想用的画布/平台即可触发，例如：

> 「用 `xumucopy` 工作流，帮我在 **[你指定的画布/平台名]** 里复刻这个爆款带货短剧：人物全部原创防查重、使用纯英文原生配音、不要字幕、不要旁白，最后剪出完整成片并做全片盲测。」

---

## 环境依赖（Prerequisites）

- **任意你指定的 AI 生图与视频生成画布/平台**（支持参考图/首帧生视频及原生音频效果最佳）
- **FFmpeg / FFprobe**（用于 1fps 拆解、尾帧提取、CFR 规范化、无串音精剪与响度封装）
- **Python 3**（可选：`numpy`、`soundfile`，用于语音毫秒边界探测与三幕动态压低配乐混音）

---

## License

[MIT License](./LICENSE)
