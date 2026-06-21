# AI 训练数据集

高质量多领域训练数据集集合，用于 AI 模型训练与评估。

## 项目概览

本项目收集并整理了多个领域的训练数据集，包括计算机科学、数学、化学、地理、物理、日常对话等。总计处理 **12 个数据集**，原始数据超过 **400 万条**记录。

## 目录结构

```
PROJECT/
├── datasets/                    # 原始数据集
│   ├── ai_dataset.jsonl         # AI 基础知识数据集
│   ├── chemical/                # 化学数据集
│   ├── cs_dataset.json          # 计算机科学数据集
│   ├── daily_dialogue_dataset.json  # 日常对话数据集
│   ├── distill/                 # Distill R1 推理数据集
│   ├── geography/               # 地理知识数据集
│   ├── identity_multilingual.jsonl  # 多语言身份对话数据集
│   ├── math_dataset.json        # 数学数据集
│   ├── pretrain.jsonl           # 预训练数据集
│   └── r1_mix_1024.jsonl        # R1 混合数据集
├── processed_datasets/          # 处理后的数据集
├── reports/                     # 数据集分析报告
│   ├── ai_dataset_report.json
│   ├── cs_dataset_report.json
│   ├── daily_dialogue_dataset_report.json
│   ├── distill_r1_110k_report.json
│   ├── geography_dataset_report.json
│   ├── identity_multilingual_report.json
│   ├── math_dataset_report.json
│   ├── pretrain_report.json
│   ├── r1_mix_1024_report.json
│   └── summary_report.md        # 汇总报告
└── docs/                        # 数据集文档
    ├── chemical_dataset_dictionary.md
    ├── geography_dataset_dictionary.md
    └── physics_dataset_documentation.md
```

## 数据集列表

| 数据集 | 记录数 | 类型 | 描述 |
|--------|--------|------|------|
| ai_dataset | 50,000 | 问答 | AI 基础知识问答 |
| chemical_dataset | 1,000,000 | 结构化 | 化学物质属性数据 |
| cs_dataset | 200,000 | 问答 | 计算机科学知识问答 |
| daily_dialogue_dataset | 300,000 | 对话 | 日常对话数据集 |
| distill_r1_110k | 110,000 | 推理 | R1 风格推理数据 |
| geography_dataset | 1,000,000 | 问答 | 地理知识问答 |
| identity_multilingual | 10,000 | 对话 | 多语言身份对话 |
| math_dataset | 200,000 | 问答 | 数学问题与解答 |
| physics_dataset | 2,479 | 问答 | 物理问题与解答 |
| pretrain | 1,413,103 | 文本 | 预训练文本语料 |
| r1_mix_1024 | 190,139 | 对话 | 混合推理对话 |

## 快速开始

### 数据格式

数据集支持多种格式：
- `.jsonl` - JSON Lines 格式
- `.json` - 标准 JSON 格式

### 加载示例

```python
import json

# 加载 JSONL 数据集
with open("datasets/ai_dataset.jsonl", "r", encoding="utf-8") as f:
    for line in f:
        data = json.loads(line)
        print(data)

# 加载 JSON 数据集
with open("datasets/math_dataset.json", "r", encoding="utf-8") as f:
    data = json.load(f)
```

## 数据集详情

### AI 基础知识数据集

包含机器学习、深度学习相关的问答数据，涵盖迁移学习、CNN、池化层等核心概念。

### 化学数据集

包含化合物的理化性质数据：
- `molecular_weight` - 分子量
- `melting_point_celsius` - 熔点
- `boiling_point_celsius` - 沸点
- `density_g_cm3` - 密度
- `smiles` - SMILES 分子式
- `safety_data` - 安全数据

### 计算机科学数据集

涵盖算法、数据结构、编程语言等计算机科学基础知识。

### 地理/物理数据集

包含对应学科的选择题、简答题，支持难度分级（简单/中等/困难）。

### 预训练数据集

大规模文本语料，适用于语言模型预训练。

## 数据处理报告

详细的数据质量分析和处理策略见 `reports/summary_report.md`。

## 许可证

统一使用 Apache 2.0 协议
