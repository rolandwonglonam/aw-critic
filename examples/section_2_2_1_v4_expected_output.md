# Example: §2.2.1 v4 Critique Output

这是 `/aw-critic` 对 示例章节文本审查的**预期输出示例**。
用于验证 skill 部署后输出质量是否达到该水平。

---

## 输入

```
/aw-critic
text: [§2.2.1 完整文本]
domain: implementation_science
```

---

## 预期输出

# Critique Report: §2.2.1 Incidence and burden

**Domain**: implementation_science
**Word Count**: ~520

## Executive Summary

- **MUST FIX**: 0 items
- **SHOULD FIX**: 2 items
- **NICE TO HAVE**: 3 items

**Overall Assessment**: 本段已达到博士初稿合格水准，无 MUST FIX 项。
剩余问题为论证精细度和数据精确度一致性。

**Recommended Next Step**: 可以进入 /aw-verify 阶段进行数据核验。

---

## Constitutional Violations

无 Hard Rules 违反。

---

## Layer A: Core Critique

### 1. Wittgenstein (概念精确性)

### W-1: 统计基础混合
**原文**: "45,000 deaths in Australia — 24% of all deaths recorded that year — at a rate of 173 per 100,000 population"
**问题**: crude count (45,000)、proportion (24%)、age-standardised rate (173/100,000) 是三个不同统计基础，用破折号连接暗示等价。
**追问**: 这三个数字描述的是同一件事吗？crude rate 和 age-standardised rate 之间的区别是什么？
**修正方向**: 明确每个数字的统计基础，或调整连接方式让等价关系不被暗示。
**Severity**: SHOULD FIX

### Wittgenstein 总评
**概念精确性评分**: 8/10
**主要问题模式**: 大部分概念边界清晰，DALYs 类别归属处理得当，仅统计基础混合一处可改进。
**建议**: 微调统计描述即可。

### 2. Socrates (论证目的性)

### S-1: Cost 段的孤立感
**原文**: "Direct healthcare expenditure on CVD reached AUD 14.3 billion in 2020–21, or 9.5% of total allocated health spending in Australia, of which 65% went to hospital services (AIHW, 2025). The dominance of hospital-based treatment over population-level prevention in this allocation is one element of the implementation gap that motivates the present thesis."
**问题**: 这段相对其他段落较短，"implementation gap" 这一关键概念在此首次出现但未充分展开。
**追问**: 这是 implementation gap 的核心论点吗？读者是否需要更多桥接？
**修正方向**: 考虑展开"dominance of hospital-based treatment"的含义，或在下一节明确接续。
**Severity**: NICE TO HAVE

### Socrates 总评
**论证目的性评分**: 8/10
**主要问题模式**: equity 数据"用起来了"，preventability 桥接到 sodium 流畅，仅 cost 段稍显单薄。

### 3. Popper (方法论敏感性)

### P-1: 数据精确度不一致
**原文**: "45,000 deaths" vs "57,100 acute coronary events" vs "41,100 stroke events" vs "331,400 emergency department presentations"
**问题**: 45,000 是 round number 暗示精确度较低，但 57,100/41,100/331,400 是精确到百，暗示精确度较高。
**追问**: 这些数字的实际精确度一致吗？为什么呈现方式不同？
**修正方向**: 统一精确度——全部 round 或全部 precise。
**Severity**: SHOULD FIX

### Popper 总评
**方法论敏感性评分**: 9/10
**主要问题模式**: "recorded as the underlying cause of" 等方法论敏感语言使用得当。"principal diagnosis" 精确。仅数字精确度一致性可改进。

---

## Layer B: Damschroder (Implementation Science)

### D-1: Implementation gap 已明示但可强化
**原文**: "The dominance of hospital-based treatment over population-level prevention in this allocation is one element of the implementation gap that motivates the present thesis"
**问题**: implementation gap 已明示，这是这一版相对之前版本的重要进步。但"one element of"暗示有其他 elements，但未在本节展开。
**追问**: 这是本论文最核心的 implementation gap 吗？还是只是引子？
**修正方向**: 如果 hospital-vs-prevention 是核心 gap，明确说明。如果还有其他更核心的 gap（如 sodium intake 未下降），让两者在结构上呼应。
**Severity**: NICE TO HAVE

### Damschroder 总评
**Implementation Science 视角强度**: 7/10
**Framing 完整性**: 已建立 implementation gap（cost allocation + sodium persistence）
**Framework 应用**: 本节为流行病学背景，未涉及 CFIR/RE-AIM，符合章节定位。
**关键建议**: cost 段的 implementation gap 论证可在 §2.3 详细展开。

---

## Severity-Sorted Action List

### MUST FIX (优先处理)
无。

### SHOULD FIX (建议处理)
1. [W-1] 统计基础混合 — 调整 mortality 描述的连接方式
2. [P-1] 数据精确度不一致 — 统一处理 45,000 / 57,100 等

### NICE TO HAVE (有时间再说)
1. [S-1] Cost 段稍显单薄 — 可扩展
2. [D-1] Implementation gap 可强化
3. 句子开头变化（"In 2022" / "In 2024" / "In 2023" 连续相同结构）

---

## Quantitative Scores

| 维度 | 评分 |
|------|------|
| 概念精确性 (Wittgenstein) | 8/10 |
| 论证目的性 (Socrates) | 8/10 |
| 方法论敏感性 (Popper) | 9/10 |
| Implementation Science 视角 (Damschroder) | 7/10 |
| **综合** | 8/10 |

---

## Author-Level Decision Points

1. Cost 段是保持简短作为"引子"，还是扩展为本节的另一个核心维度？
2. 数据精确度统一时，倾向 round（更易读）还是 precise（更严谨）？
3. "implementation gap" 在本节首次出现是否需要正式定义？

---

## Final Recommendation

本段已达到博士初稿合格水准。剩余问题为精细度优化，不影响推进。
**建议解决 2 项 SHOULD FIX 后进入 /aw-verify 阶段。**
NICE TO HAVE 项可在整章完成后统一调整。
