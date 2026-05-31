<h1 align="center">🌊 AquaSkill</h1>
<p align="center"><strong>水产养殖行业智能知识引擎</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-blue" alt="Python">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  <img src="https://img.shields.io/badge/status-active-success" alt="Status">
</p>

<p align="center">
  <b>规则引擎</b> · <b>知识图谱</b> · <b>因果链推理</b> · <b>信用评估</b> · <b>智能问答</b>
</p>

---

## 项目简介

AquaSkill 是一个面向水产养殖行业的智能知识引擎，为 **FinTrust 水产养殖户信用评估平台** 提供领域知识支撑。它不只是数据的堆砌，而是将水产行业数十年的养殖经验、病害规律、环境因子关系以及产业链风险传导逻辑结构化、可计算化，让 AI 真正"懂"水产。

### 核心能力

| 能力 | 描述 | 技术实现 |
|------|------|----------|
| **规则推理** | 200+ 条环境-生长-病害规则，覆盖海参/鲍鱼/海带三大品种 | YAML 规则 + Python 推理引擎 |
| **知识图谱** | 40+ 实体节点，60+ 关系边，5 条完整风险传导链 | NetworkX 有向图 |
| **因果链分析** | 宏观事件 → 产业链传导 → 信用影响的完整追踪 | 多跳路径搜索 |
| **信用评估** | 六维度评分体系（经营稳定/资产质量/还款能力/绿色合规/风险管理/发展潜力） | 规则+图谱混合评分 |
| **智能问答** | 自然语言输入，基于领域知识给出可追溯的专业建议 | 关键词匹配 + 规则触发 |

---

## 快速开始

### 安装

```bash
git clone https://github.com/your-org/aquaskill.git
cd aquaskill
pip install -r requirements.txt
```

### 运行演示

```bash
# 规则引擎演示
python examples/demo_rules.py

# 知识图谱 & 因果链演示
python examples/demo_kg.py

# 完整信用评估演示
python examples/demo_skill.py

# Streamlit Web 界面
streamlit run demo/app.py
```

---

## 架构设计

```
┌─────────────────────────────────────────────────────────┐
│                    Skill 层（应用接口）                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ CreditSkill  │  │ AdvisorSkill │  │  Streamlit   │  │
│  │  信用评估    │  │  养殖顾问    │  │  Web Demo    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────────┘  │
├─────────┼─────────────────┼─────────────────────────────┤
│         │         引擎层（核心推理）          │             │
│  ┌──────▼───────┐  ┌──────▼───────┐  ┌──────▼───────┐  │
│  │ RuleEngine   │  │ KnowledgeGraph│  │ CausalChain  │  │
│  │  规则引擎    │  │  知识图谱    │  │  因果推理    │  │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  │
├─────────┼─────────────────┼─────────────────┼───────────┤
│         │           知识层（领域知识）          │          │
│  ┌──────▼─────────────────▼─────────────────▼───────┐  │
│  │         YAML 规则 + JSON 本体 + 物种知识           │  │
│  │  environment.yaml  disease.yaml                   │  │
│  │  risk.yaml         credit.yaml                    │  │
│  │  sea_cucumber.py   abalone.py    kelp.py          │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 示例：规则推理

```yaml
# 环境规则示例
sea_cucumber_high_temp:
  condition:
    species: "海参"
    water_temp_gt: 28
    duration_gt_hours: 6
  logic: AND
  then:
    feeding_reduction: 0.3
    growth_delay_days: 15
    risk_level: "warning"
    message: "水温持续超28°C，海参摄食量预计下降30%"
    suggestion: "建议开启增氧设备，降低投喂密度"
  confidence: 0.85
  source: "辽宁省水产养殖协会-海参养殖技术规范"
```

## 示例：因果链推理

```
台风预警 → 海域封闭 → 饲料运输中断 → 投喂中断
         → 养殖成本上升 → 养殖周期延后 → 信用风险上升

传导周期: 15天 | 综合置信度: 0.70
```

## 示例：信用评估输出

```
养殖户: 张海生
综合信用分: 78.5 | 等级: A (良好)
六维度: 经营稳定82 | 资产质量75 | 还款能力80 | 绿色合规68 | 风险管理45 | 发展潜力55
风险预警: 1个警告（保险覆盖率低）
建议授信: 28万元
```

---

## 项目结构

```
aquaskill/
├── aquaskill/
│   ├── engine/           # 核心引擎
│   │   ├── rule_engine.py       # 规则推理
│   │   ├── knowledge_graph.py   # 知识图谱
│   │   └── causal_chain.py      # 因果链推理
│   ├── knowledge/        # 领域知识
│   │   ├── rules/               # 4套YAML规则
│   │   ├── species/             # 3个品种知识模块
│   │   └── ontology/            # 水产领域本体
│   ├── data/             # 数据模块
│   │   └── generator.py         # 模拟数据生成器
│   └── skill/            # Skill 模块
│       ├── credit_skill.py      # 信用评估 Skill
│       └── advisor_skill.py     # 养殖顾问 Skill
├── demo/
│   └── app.py            # Streamlit 演示
├── examples/             # 示例脚本
├── tests/                # 测试
└── requirements.txt
```

---

## 技术亮点

- **零外部数据依赖**：内置模拟数据生成器，开箱即用
- **规则可追溯**：每条推理结果带 `rule_id` 和知识来源，满足金融合规要求
- **多品种覆盖**：海参/鲍鱼/海带，支持扩展
- **双引擎协同**：规则 + 知识图谱互补，覆盖常规场景和复杂因果推理

## 关联项目

- **FinTrust** — 基于 GraphRAG 和 CognTKE 的水产养殖户信用评估平台
- 本项目由东北财经大学金融科技学院 FintechLab 支持
- 与辽宁省水产养殖协会、沈阳盛京征信深度合作

## 引用

```bibtex
@software{aquaskill2026,
  title = {AquaSkill: 水产养殖行业智能知识引擎},
  year = {2026},
  organization = {FinTrust Team, DUFE FintechLab},
  note = {基于 GraphRAG + CognTKE 技术栈}
}
```

## License

MIT License. See [LICENSE](LICENSE) for details.
