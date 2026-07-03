# technical-analysis-skill

一个用于 Claude Code / Cursor 等 AI Agent 的**技术面投资分析 Skill**，融合两套互补的技术分析体系：

- **K线实战定律（形态层）**：底部/顶部形态识别、涨停板 13 种变化、均线定律、主力行为识别、成交量定律
- **缠论（结构层）**：分型 → 笔 → 线段 → 中枢 → 走势类型、三类买卖点、背驰判断、多级别联合分析、区间套精确定位

> **免责声明**：本 Skill 仅提供技术分析框架和知识参考。投资有风险，任何技术分析都不能保证盈利，不构成投资建议。

## 安装

将 `technical-analysis/` 目录复制到你的 skills 目录：

```bash
# Claude Code
cp -R technical-analysis ~/.claude/skills/

# Cursor
cp -R technical-analysis ~/.cursor/skills/
```

## 使用

安装后，当对话中出现"技术分析"、"K线分析"、"缠论分析"、"买卖点分析"、"背驰判断"、"涨停板分析"等关键词时自动触发，也可以直接说：

- "帮我分析一下 000001 平安银行的技术面"
- "用缠论分析 600519，我做中线"
- "今天的涨停板帮我看看哪些可以追"
- "什么是鬼脸洗盘？"

## 结构

```
technical-analysis/
├── SKILL.md                          # 主入口：分析 SOP、输出格式、核心原则
└── references/
    ├── kline/                        # 形态层
    │   ├── bottom-patterns.md        # 底部形态与买入信号
    │   ├── top-patterns.md           # 逃顶定律与卖出信号
    │   ├── zhangting-13-types.md     # 涨停板 13 种变化
    │   ├── moving-averages.md        # 均线实战定律
    │   └── main-force-and-volume.md  # 主力行为与成交量定律
    └── chan/                         # 结构层（缠论）
        ├── ch01-k-line-basics.md     # K线基础与包含处理
        ├── ch02-fractals.md          # 分型
        ├── ch03-pen-bi.md            # 笔
        ├── ch04-line-segments.md     # 线段
        ├── ch05-trend-types.md       # 走势类型与中枢
        ├── ch06-levels.md            # 级别与递归
        ├── ch07-divergence.md        # 背驰
        ├── ch08-interval-nesting.md  # 区间套
        ├── ch09-buy-sell-points.md   # 三类买卖点
        └── ch10-combination-law.md   # 结合律与操作流程
```

## 数据联动（可选）

SKILL.md 中包含与行情数据类 skill（如 tushare 等）的联动工作流示例。若你没有安装对应的数据 skill，可以直接提供 K 线截图或数据文件，分析流程不受影响。

## License

MIT
