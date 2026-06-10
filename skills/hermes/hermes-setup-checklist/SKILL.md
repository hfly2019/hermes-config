---
name: hermes-setup-checklist
title: Hermes 上岗四步 checklist
description: 装好 Hermes App 后必做的 4 个接入动作，来自 @runes_leo 的实战经验
trigger: 装好 Hermes / 新部署 / Agent 交接差 / 任务跑一半停了
tags: [hermes, onboarding, workflow, memory, handoff]
created: 2026-06-05
updated: 2026-06-05
version: 1.0
---

# Hermes 上岗四步 checklist

来源：@runes_leo (https://x.com/runes_leo/status/2062330240370872542) 实测

**核心观点：** 很多 Agent 难用，问题出在「交接班制度太差」—— 它看不到历史，不知道下一步，工具一失败就停。

---

## Step 1 — Shared Memory（记忆同步）

**目标：** 让 Agent 能找到历史上下文和 handoff，知道任务推进到哪一段。

**检查清单：**
- [ ] LCM / 长上下文记忆已启用并运行
- [ ] Session 历史可以被下次会话访问（不是每次从零开始）
- [ ] Handoff 信息（谁干了一半、下一步谁接）有记录

**你的系统：**
- ✅ hermes-lcm（消息 DAG 持久化）
- ✅ evey-memory-consolidate（定时抽取 facts 进 MEMORY.md）
- ⚠️ 缺少：任务级别的「当前目标 + 阻塞点」显式记录

**落地动作：**
```bash
# 检查 LCM 状态
lcm_status

# 检查 MEMORY.md 最近更新
grep -A2 "^##" ~/memory/MEMORY.md | tail -20
```

---

## Step 2 — Workflow Sync（工作流同步）

**目标：** 把目标/已完成/阻塞点/下一步同步成固定状态，方便不同入口之间接力。

**检查清单：**
- [ ] 当前任务目标有文字记录（不是只在对话里）
- [ ] 已完成步骤有摘要
- [ ] 阻塞点明确标注（卡在哪、为什么）
- [ ] 下一步动作可执行（不是模糊的「继续优化」）

**你的系统：**
- ❌ Context Monitor 只监控上下文长度，没有沉淀任务状态
- ✅ Kanban plugin 有任务状态概念，但需要手动维护

**落地动作（推荐加到会话结束流程）：**
```json
// ~/.hermes/workspace/task_state.json
{
  "current_goal": "...",
  "completed": ["..."],
  "blocked_at": "描述卡点",
  "next_step": "下一步可执行动作",
  "session_id": "...",
  "updated": "2026-06-05T23:00:00+08:00"
}
```

**进阶：记忆冲刷（Memory Flush）机制**

来源：@dotey 深度拆解 Hermes 记忆系统（2026-03-20）

在上下文压缩之前，Hermes 会执行一次「记忆冲刷」：
1. 通知模型：会话即将压缩，请保存值得记住的内容
2. 单独调用模型，只开启 memory 工具
3. 把重要信息写入 MEMORY.md，再执行压缩

这确保压缩后重要事实不丢失。这是 Context Monitor 应该具备的核心能力之一。

**实现建议（待落地）：**
```python
# 在 context_monitor 检测到上下文超阈值时触发
# 1. 先调用 memory tool 把当前会话 facts 写入 MEMORY.md
# 2. 然后再执行压缩
# 这样压缩不会丢失关键信息
```

---

## Step 3 — Capability Unlock（能力自检 + 修复）

**目标：** 工具不够 / 权限掉了 / OAuth 失效，能自检并修复，然后回到原任务继续跑。

**检查清单：**
- [ ] 核心工具可用性有自检（gh/cli/API）
- [ ] OAuth/token 过期能自动刷新或告警
- [ ] Gateway / 服务挂了能自动重启
- [ ] 工具失败后不是停掉，而是重试或降级

**你的系统：**
- ✅ evey-learner（每次交互学习，错误不重犯）
- ✅ Health Check cron（每 4 小时）
- ⚠️ Health Check 目前是报告，不是「检查完自动修」

**落地动作：**
```bash
# 手动跑健康检查
exec ~/.hermes/workspace/scripts/health_checker.py --full

# 关键检查项
hermes plugins list          # 插件是否正常加载
hermes gateway status       # Gateway 是否在线
gh auth status              # GitHub token 是否有效
```

---

## Step 4 — Initial Setup（初始配置）

**目标：** 模型 / provider / tool-use / timeout / memory route 先调好，后面少摩擦。

**检查清单：**
- [ ] 主模型（GLM5 / MiniMax-M2.7）配置正确
- [ ] Provider 备用方案已设置（fallback 链路）
- [ ] Tool timeout 合理（不饿死也不空等）
- [ ] Memory route 已配置（哪些走 MEMORY，哪些走 session，哪些走 LCM）
- [ ] Role/Persona 清晰（Nova 的职责边界已定义）

**你的系统：**
- ✅ GLM5 主力 + MiniMax-M2.7 执行 + Qwen3.5 本地备用
- ✅ Memory 分层已建立
- ✅ Nova 角色定义在 USER.md

---

## 分工模型（runes_leo 推荐）

| Agent | 职责 |
|-------|------|
| **Codex** | 长期规划 + 工程闭环 |
| **Hermes** | 桌面执行 + 工具调用 + 临时任务 |

对照你的系统：
- **GLM5** = 战略层（长期规划、复杂推理）
- **MiniMax-M2.7** = 执行层（桌面任务、工具调用）
- **Qwen3.5** = 本地备用（隐私任务、离线场景）

---

## 新装 Hermes 必跑流程

```
1. Shared Memory  → lcm_status + evey-memory-consolidate 状态
2. Workflow Sync → 检查 task_state.json 是否存在且最新
3. Capability    → health_checker.py --full
4. Setup         → hermes config show | grep -E "model|provider"
```

全部绿灯 → 才能说 Hermes「上岗了」。

---

## 常见失败模式

| 症状 | 根因 | 解法 |
|------|------|------|
| 上下文压缩后 Agent 说「不知道之前做了什么」 | 压缩前没做记忆冲刷 | 在压缩前触发 memory write，把 facts 写入 MEMORY.md 再压 |
| 任务跑一半停了，不知道从哪继续 | Workflow Sync 缺失 | 建 task_state.json |
| 工具调用失败后 Agent 就停了 | Capability Unlock 未配置 | 开启 evey-learner + 重试逻辑 |
| 每次都要从头解释背景 | Initial Setup 没做 | 把角色/上下文写进 USER.md / prompt |

> 📋 **夜间自优化参考实现：** `references/night-self-improve.md` — 包含 `nova_night_self_improve.py` 脚本路径、cron job 配置、审计维度和已知发现。