# /aw-critic Skill — 部署和使用指南

## 这是什么

学术写作三层批判系统。

- **Layer 0 - Constitutional**: 用户的写作宪法（hard/soft/style 规则）
- **Layer A - Core**: Wittgenstein + Socrates + Popper（通用批判，总是加载）
- **Layer B - Domain**: 按需加载领域专家（目前只有 Damschroder + General Academic）

输出按 MUST FIX / SHOULD FIX / NICE TO HAVE 分级。

---

## 部署步骤

### 1. 复制到 Claude Code skills 目录

```bash
# macOS / Linux
cp -r aw-critic ~/.claude/skills/

# 或者如果你用项目级 skill
cp -r aw-critic .claude/skills/
```

### 2. 验证文件结构

```
~/.claude/skills/aw-critic/
├── SKILL.md
├── README.md (本文件)
├── constitutional/
│   └── rules.md
├── personas/
│   ├── core/
│   │   ├── wittgenstein.md
│   │   ├── socrates.md
│   │   └── popper.md
│   └── domain/
│       ├── implementation_science.md
│       └── general_academic.md
├── templates/
│   └── critique_report.md
└── examples/
    └── section_2_2_1_v4_expected_output.md
```

### 3. 重启 Claude Code

让 skill 被识别。

---

## 调用方式

### 基础调用（implementation science 章节）

```
/aw-critic
text: [paste your PhD section here]
domain: implementation_science
```

### 通用学术写作（非 implementation science）

```
/aw-critic
text: [paste text]
domain: general
```

## 验证 Skill 质量

部署后，用 `examples/section_2_2_1_v4_expected_output.md` 作为标准：

1. 把 示例章节文本输入 skill
2. 对照 expected output 看是否能复现：
   - 识别"45,000 / 57,100"数据精确度不一致
   - 识别统计基础混合（crude vs proportion vs age-standardised）
   - 识别 cost 段相对单薄
   - 识别 implementation gap 已建立（赞许）
   - 严格分级（无 MUST FIX，2 项 SHOULD FIX）

如果输出质量明显低于 expected，需要迭代 persona prompt。

---

## 迭代建议

### 如果 skill 输出太宽泛
→ 在每个 persona 的"问题类型"部分加更多具体示例

### 如果 skill 输出严重程度判断不准
→ 在 SKILL.md 强化"严格 severity 分级"的纪律

### 如果 skill 不引用具体句子
→ 在 SKILL.md 和每个 persona 强调"必须引用原文"

### 如果 skill 在合格段落硬挑毛病
→ 在 SKILL.md 强化"承认质量"和"不要 over-critique"

---

## 已知限制

1. **未覆盖的领域**: 目前只有 implementation_science。
   未来 Phase 2 添加 epidemiology / health_economics / qualitative。

2. **风格 DNA 联动**: RULE-201 提到了 PhD-Writing-Style-Fingerprint.md 文件路径，
   skill 应尝试读取。如果路径不可访问，使用基础规则。

---

## 下一步 Skill (Phase 2-3)

按优先级：
- `/aw-verify`: 数据和引用核验（配合 NotebookLM）
- `/aw-fingerprint`: 量化文风评分（调用 audit_2_*.py）
- `/aw-polish`: 基于 fingerprint 报告的精准调整
- `/aw-scope`: 写作前的论证骨架准备
- `/aw-draft`: 含数据占位的初稿生成
- `/aw-package`: 标准化交付物

---

## 版本

v1.0 — Phase 1 MVP
- Constitutional layer
- 3 core personas (W/S/P)
- 1 domain persona (Damschroder)
- 1 fallback persona (General Academic)
- Output template
- 1 validation example
