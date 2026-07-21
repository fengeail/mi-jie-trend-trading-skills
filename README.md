# 《mi姐-Mistery趋势交易论》蒸馏Skill

> 使用 [cangjie-skill](https://github.com/kangarooking/cangjie-skill) 流水线，从543页的趋势交易书籍中蒸馏出10个可执行的Hermes Agent skill。

## 📖 这本书在讲什么？

从人性博弈角度理解股市趋势，建立包含**情绪、筹码、时间**三要素的完整交易体系。

---

## 🧠 10个核心Skill

### 框架类（怎么想）

| Skill | 文件 | 核心要点 |
|-------|------|---------|
| 三周期选股 | `skills/f01.md` | 月线看方向、周线看趋势、日线找机会 |
| 交易三要素 | `skills/f02.md` | 情绪+筹码+时间三维分析 |
| 情绪周期六阶段 | `skills/f03.md` | 冰点→启动→加速→高潮→退潮 |
| 破相思维 | `skills/f04.md` | 看行为不看表象，看筹码不看价格 |
| 量价时空 | `skills/f05.md` | 成交量+价格+时间+空间四维分析 |

### 原则类（做不做）

| Skill | 文件 | 核心要点 |
|-------|------|---------|
| 不与趋势为敌 | `skills/p01.md` | 顺势而为是生存底线 |
| 控制风险第一步 | `skills/p02.md` | 本金是生命线 |
| 不追高买入 | `skills/p03.md` | 不在情绪最高点买入 |
| 设立止盈止损 | `skills/p04.md` | 买入前想好离场点 |
| 远离小道消息 | `skills/p05.md` | 独立思考，不听内幕 |

---

## 📁 项目结构

```
├── skills/                 # 10个可执行skill
│   ├── f01.md ~ f05.md    # 框架类
│   └── p01.md ~ p05.md    # 原则类
├── INDEX.md                # Skill总览 + Mermaid引用图
├── GLOSSARY.md             # 30个核心术语词典
├── DIGEST.md               # 精华速读长文
├── BOOK_OVERVIEW.md        # 整书理解（Adler分析）
├── test-prompts.json       # 压力测试用例
├── test-results.md         # 测试结果
└── candidates/             # 候选池（122个）
    ├── frameworks.md       # 30个框架
    ├── principles.md       # 42个原则
    ├── cases.md            # 12个案例
    ├── counter_examples.md # 20个反例
    └── glossary.md         # 30个术语
```

---

## 🚀 使用方法

### 1. 安装到Hermes Agent

```bash
# 克隆仓库
git clone https://github.com/fengeail/mi-jie-trend-trading-skills.git

# 复制skill到Hermes skills目录
cp -r skills/*.md ~/.hermes/skills/meta/mi-jie-trend-trading/
```

### 2. 在对话中使用

安装后，Hermes Agent会根据上下文自动调用相关skill：

- 问"如何选股？" → 调用三周期选股框架
- 问"该不该追高？" → 调用不追高买入原则
- 问"如何判断市场情绪？" → 调用情绪周期六阶段

---

## 📊 蒸馏统计

| 指标 | 数值 |
|------|------|
| 原书页数 | 543页 |
| 提取字符 | 169,363字 |
| 候选方法论 | 122个 |
| 最终Skill | 10个 |
| 核心术语 | 30个 |
| 压力测试通过率 | 100% |

---

## 🔧 技术栈

- **蒸馏工具**: [cangjie-skill](https://github.com/kangarooking/cangjie-skill)
- **运行环境**: [Hermes Agent](https://hermes-agent.nousresearch.com)
- **Skill格式**: Markdown + YAML frontmatter

---

## 📝 许可

本项目仅供学习参考。

---

*蒸馏时间：2026-07-20*
