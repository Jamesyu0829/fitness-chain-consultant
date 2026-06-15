# 健身连锁随身 CFO · fitness-chain-consultant

> **上传你的成本结构，3 分钟拍出一张对标差异表——告诉你利润被谁吃掉了，先打哪一刀。**
>
> 给线下健身 / 瑜伽 / 普拉提 / SPA 连锁老板的运营诊断顾问。不讲空泛的"控制成本提高续费"，而是开箱自带行业基准、按顾问方法论把你的店和同业拍在同一张表上。

![Agent Skill](https://img.shields.io/badge/Agent-Skill-6E56CF)
![Claude Code](https://img.shields.io/badge/Claude_Code-compatible-brightgreen)
![Cross-runtime](https://img.shields.io/badge/Codex_·_OpenClaw-compatible-blue)
![Domain](https://img.shields.io/badge/垂直-健身/瑜伽/SPA连锁-orange)
![License](https://img.shields.io/badge/License-MIT-black)
[![skills.sh](https://img.shields.io/badge/skills.sh-install-6E56CF)](https://skills.sh/b/YOUR_GITHUB_HANDLE/fitness-chain-consultant)

![诊断结果卡示例](assets/showcase.svg)

---

## 为什么是它，而不是临时问 AI？

临时问通用 AI："健身房怎么提利润？" → 你会得到一段正确但没用的废话（控成本、提续费、做私教）。

装上这个 Skill → 你得到的是 **一个懂行的顾问的完整诊断闭环**：

- 🎯 **开箱自带行业基准**：收入/成本/利润/KPI 全套区间模型，按"占营收 %"统一口径，经公开行业资料交叉验证——**这是全网少有的、垂直到健身连锁且自带数据的咨询 Skill**。
- 📊 **看得见的产物**：对标差异表、风险清单、解决方案路线图、KPI 看板、降本测算与敏感性分析，每张表都能直接拿去给决策层看。
- 🧠 **顶级咨询方法论内核**：假设驱动、MECE、议题树、80/20、金字塔原理（结论先行）、证据标注、魔鬼代言人——让诊断像顾问，不像填表。

## 你什么时候需要它？

1. **"我的店一直不太赚钱，但不知道问题出在哪"** → 一张对标差异表告诉你病灶在收入端还是成本端。
2. **"房租/人力是不是太高了？"** → 和行业基准对标，量化差距，给止血动作 + 结构方案。
3. **"想给股东/合伙人一份专业的经营诊断"** → 选「客户交付物」模式，产出结论先行、排版可呈递的报告。

## 它会交付什么？（真实产物示例）

**对标差异表**（摘自 [瑜伽馆样例](examples/example-01-yoga-studio.md)）：

| 项目 | 我公司 | 基准 | 差异 | 证据 | 风险 |
| :--- | :---: | :---: | :---: | :--- | :---: |
| 私教/康复 | 15% | 40% | **−25pt** | 〔用户数据×基准〕 | 高 |
| 营销获客 | 12% | 8% | +4pt | 〔用户数据×基准〕 | 中 |
| 净利率 | 4% | 12% | **−8pt** | 〔用户数据×基准〕 | — |

**降本测算与敏感性分析**（摘自 [健身房样例](examples/example-02-gym-hr-deepdive.md)）：

| 建议方案 | 利润变化(月) | 敏感性 |
| :--- | :--- | :--- |
| 重构教练薪酬 | **+2.9 万**〔假设待验证〕 | 私教若仅+8%，则 +1.7 万 |
| 教练银行工时 | +0.5 万 | 取决于工时考核能否落地 |
| **合计** | **≈ +3.8 万/月 ≈ 净利率 +5–6pt** | — |

> 👉 看完整两份诊断：[example-01 瑜伽馆](examples/example-01-yoga-studio.md) · [example-02 健身房人效](examples/example-02-gym-hr-deepdive.md)

## 快速开始

```bash
# Claude Code / 兼容 runtime：复制到个人 skills 目录
cp -r fitness-chain-consultant/ ~/.claude/skills/fitness-chain-consultant/

# 或（如已发布到 skills 市场）
npx skills add <owner>/fitness-chain-consultant
```

Windows（PowerShell）：

```powershell
Copy-Item -Recurse fitness-chain-consultant "$env:USERPROFILE\.claude\skills\fitness-chain-consultant"
```

## 怎么触发

直接说人话即可，例如：

- "我健身房一直不赚钱，帮我诊断一下"
- "我开了 3 家瑜伽馆，帮我看看成本结构正不正常"
- "我的私教渗透率太低了怎么办"
- "房租占比是不是太高了，和同行比怎么样"
- "帮我做一份能给股东看的经营诊断"
- "教练底薪太高了，帮我重构薪酬激励"

## 工作流（三阶段）

```
开场 → 确认深度模式（快速诊断 / 完整诊断 / 客户交付物）
  ├─ 阶段 A 建立行业基准（无需你的数据，先给参照系 + 请求数据）
  ├─ 阶段 B 对标诊断（差异表 → 80/20 → 风险清单 → 路线图 → KPI 看板 → 反方质询）
  └─ 阶段 C 人效深挖（人力命中时启动：成本拆解 → 人效指标 → 方案 → 降本测算）
```

## 它和同类有什么不同？

| | 通用管理咨询 Skill | 金融分析 Skill | **本 Skill** |
| :--- | :--- | :--- | :--- |
| 行业数据 | 无，给框架 | 面向上市公司/投行 | ✅ 自带健身连锁基准 |
| 口径 | 通用 | DCF/估值 | ✅ 线下场馆 P&L（占营收） |
| 产物 | 框架/思路 | 估值模型/研报 | ✅ 对标表/风险清单/降本测算 |
| 适用对象 | 任意行业 | 投资人/分析师 | ✅ 健身/瑜伽/SPA 连锁老板 |

> 不攻击同行——通用咨询 Skill 很强，但当你的问题是"我这家瑜伽馆"，你需要的是垂直数据和行业手感。

## 安全边界

- **不编造数字**：缺失数据标"待补充"，绝不虚构数值冒充你的实测。
- **不越界**：提供经营诊断与运营建议，**不构成财务审计、税务筹划或法律意见**。
- **保护隐私**：你的客户与财务数据严格保密，不外发、不写入公开文件。
- **基准是经验模型**：行业基准为区间参考、非保证值，一切以你的实际数据为准。

## 文件结构

| 路径 | 作用 |
| :--- | :--- |
| `SKILL.md` | 工作流编排 |
| `references/methodology.md` | 咨询方法论内核（思考手艺） |
| `references/industry-benchmarks.md` | 行业基准 + 公开交叉验证来源 |
| `references/data-checklist.md` | 分阶段数据采集 + 自检 |
| `references/diagnostic-framework.md` | 对标诊断模板 |
| `references/hr-efficiency.md` | 人力深挖与降本测算 |
| `examples/` | 两个端到端诊断样例 |

## 验证与测试

试这三条 prompt 验证它是否按工作流运行：

1. "我健身房不赚钱" → 应先确认深度模式、抛初始假设、再要关键数据（而非直接给通用建议）。
2. 贴一段收入/成本结构（占营收%）→ 应先跑 MECE 自检，再结论先行给对标差异表 + 80/20 + 反方质询。
3. "教练底薪太高" → 应触发阶段 C，给人力拆解 + 降本测算与敏感性分析。

## License

[MIT](LICENSE)
