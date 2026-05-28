# Critique Report Template

整合所有 critic 输出时，按以下结构组织：

---

# Critique Report: {section_id or text_title}

**Reviewed**: {timestamp}
**Domain**: {domain}
**Word Count**: {word_count}

---

## Executive Summary

- **MUST FIX**: {count} items
- **SHOULD FIX**: {count} items
- **NICE TO HAVE**: {count} items

**Overall Assessment**: {一句话总评}

**Recommended Next Step**:
- If MUST FIX > 0: "解决 MUST FIX 项后再进入下一阶段"
- If SHOULD FIX > 3: "建议处理 SHOULD FIX 前 3 项"
- Otherwise: "可以进入 /aw-verify 阶段"

---

## Constitutional Violations

{逐条列出违反 用户写作宪法的句子}

格式：

### C-{编号}: [RULE-XXX 规则名]
**原文**: "[引用]"
**违反规则**: [规则 ID 和说明]
**修正方向**: [给方向]
**Severity**: [MUST/SHOULD/NICE]

---

## Layer A: Core Critique

### 1. Wittgenstein (概念精确性)

{完整输出 Wittgenstein 的所有 W-编号 问题清单 + 总评}

### 2. Socrates (论证目的性)

{完整输出 Socrates 的所有 S-编号 问题清单 + 总评}

### 3. Popper (方法论敏感性)

{完整输出 Popper 的所有 P-编号 问题清单 + 总评}

---

## Layer B: Domain Critique

{如果有 domain expert，输出在这里}

例如 implementation_science:
### Damschroder (Implementation Science)
{完整输出 D-编号 问题清单 + 总评}

---

## Severity-Sorted Action List

### MUST FIX (优先处理)
1. [C-1 / RULE-002] AI cliché "shifting landscape" in paragraph 2
2. [W-3] DALYs 类别归属错误
3. [P-2] "is responsible for" 因果归因过强
4. ...

### SHOULD FIX (建议处理)
1. [S-1] Cost 段缺乏 directionality
2. ...

### NICE TO HAVE (有时间再说)
1. [GA-1] 句子开头变化建议
2. ...

---

## Quantitative Scores

| 维度 | 评分 |
|------|------|
| 概念精确性 (Wittgenstein) | X/10 |
| 论证目的性 (Socrates) | X/10 |
| 方法论敏感性 (Popper) | X/10 |
| Implementation Science 视角 (Damschroder, if applicable) | X/10 |
| 通用学术规范 (General Academic) | X/10 |
| **综合** | X/10 |

---

## Author-Level Decision Points

以下问题需要 用户自己决策，critic 不替你回答：

1. [列出 critic 发现但需要作者判断的取舍]
2. [例如：equity 数据是否升级为独立段落？]
3. ...

---

## Final Recommendation

[基于上述分析，给出明确的下一步建议]
- 例如："本段已达到博士初稿水准。建议解决 2 项 MUST FIX (RULE-002 cliché 和 DALYs 类别) 后进入 /aw-verify。"
- 或："本段质量不足，建议先回到 /aw-scope 重新组织论证骨架。"

---
