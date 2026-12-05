---
name: ai-berkshire
description: 巴菲特/芒格/段永平/李录四大师价值投资研究框架（AI Berkshire）。两种模式：(1) 深度研究——前置偏见自觉与 A/B/C 信息丰富度评级，八步框架（数据双源交叉验证→生意本质→护城河→逆向思考→管理层→文明趋势→估值与安全边际→综合决策备忘录），全部计算必须用 scripts/ 下的验算工具，禁止心算；(2) 快速筛选——六关 Checklist（能力圈/好生意/护城河/管理层/安全边际/决策纪律）+ 镜子测试 + 快速否决清单，支持多公司对比。触发词：四大师、巴菲特框架、AI Berkshire、伯克希尔、买入前 Checklist、六关、镜子测试、建仓建议、安全边际、深度投研；用户说"用四大师框架分析 XX""对 XX 过一遍 Checklist""XX 值不值得买，按伯克希尔框架来"时使用。
---

# AI Berkshire 四大师价值投资框架

## 模式选择

- **深度研究**（单家公司，完整报告）→ 读取 [references/deep-research.md](references/deep-research.md) 并严格按八步执行。
- **快速筛选**（一家或多家公司，10 分钟初判）→ 读取 [references/quick-checklist.md](references/quick-checklist.md) 执行六关 Checklist。

用户未指明模式时：给了一家公司且要求"深入研究/完整报告"走深度研究；给了多家公司或说"快速看看/初筛"走 Checklist。拿不准就先问一句。

## 运行环境适配（Kimi，非 Claude Code）

- 原框架的"Task 工具启动后台并行 Agent"在本环境不可用。替代做法：**单会话分角色顺序执行**——数据收集后，按段永平→巴菲特→芒格→李录的顺序分轮分析，后一视角必须显式指出与前面结论的冲突点，最后综合。多公司 Checklist 则逐家公司串行完成。
- 数据收集用联网搜索工具完成；无法搜到的数据如实标注"未获取"，禁止用训练记忆填数。
- 原框架的 `.claude/settings.local.json`、`run_in_background` 等概念一律忽略。
- 报告文件写入**当前工作目录**，文件名 `[公司名]投资研究报告.md` 或 `巴菲特Checklist-[公司名].md`。

## 铁律（两种模式共用）

1. **禁止心算**。市值、PE、三情景估值、十年 IRR 等一切计算，必须用 Bash 运行 `scripts/` 下的工具。运行前把脚本路径解析为绝对路径（即本 SKILL.md 所在目录下的 `scripts/`，可用 `python` 直接执行，零外部依赖）。
2. **双源交叉验证**。每个关键数据至少 2 个独立来源，偏差 >1% 必须标记并说明；来源冲突时优先公司年报/交易所数据。数据源：美股 macrotrends + stockanalysis；港股 aastocks + macrotrends ADR；A股 东方财富 + 巨潮资讯。
3. **反偏见前置**。先给目标公司做信息丰富度评级（A/B/C）写入报告开头，全程执行偏见自查。C 级公司禁止拼凑"看起来完整"的报告。
4. **大师点评硬约束**。只引用可核验的公开原话并注明出处（雪球原文、股东信、访谈实录，附 URL）；某位大师无公开表态就写"资料不足，不模拟代言"；禁止发明引语。
5. **结论必须明确**。给出买入/观望/回避、三档建仓策略（激进/稳健/保守，含价格区间）、卖出信号与加仓信号，不打太极。

## 验算工具速查

```bash
# 市值验算（股价×总股本 vs 报告市值，防单位/币种错误）
python scripts/financial_rigor.py verify-market-cap --price 510 --shares 9.11e9 --reported 4.65e12 --currency HKD

# 估值指标验算（PE/PB/ROE/FCF Yield/股息率）
python scripts/financial_rigor.py verify-valuation --price 510 --eps 23.5 --bvps 120 --fcf-per-share 18 --dividend 2.4

# 多源交叉验证
python scripts/financial_rigor.py cross-validate --field 营收 --values '{"年报": 7518, "macrotrends": 7500}' --unit 亿

# 三情景估值（贵不贵）
python scripts/financial_rigor.py three-scenario --price 510 --eps 23.5 --shares 91.1 --growth 0.15 0.08 0.0 --pe 25 20 15 --currency HKD

# 十年折现：口径准出检查（C1 同币种 / C2 r-g≥5pct / C3 离散风险不进 r）
python scripts/terminal_value.py audit --currency HKD --r 0.10 --roic 0.20 --g 0.015,0.03,0.04 --rf 0.047 --discrete-risks "监管重击:尾部档"

# 十年折现：r±2pp 敏感性，结论是否翻转（仓位压力测试，非买入否决）
python scripts/terminal_value.py flip --name 腾讯 --r 0.10 --delta 0.02 --currency HKD --g-shift -0.01
```

`terminal_value.py` 内置腾讯/阿里巴巴/拼多多/贵州茅台/泡泡玛特/美团/MiniMax 七家预设；新公司用 `--roic/--g/--p/--irr10` 内联参数或 `--config` JSON。各命令完整参数见脚本顶部 docstring。

## 角色分工（硬约束）

- 三年三情景回答"贵不贵"；十年折现回答"在声明的 r 下仓位能加到多重"。
- 十年基准 IRR 低于 r，只能收紧仓位建议，**不得**单独把最终决策改成回避/观望。最终决策由生意质量、护城河、管理层、风险、文明趋势、估值六维并列得出。
- 折现率区间：人民币口径 r 取 6%–9%（基准 8%），美元/港元口径取 9%–11.5%（基准 10%）；r 与 g 必须同币种，r−g ≥ 5 个百分点。禁止为迎合买入结论把 r 调出区间。
