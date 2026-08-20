# saas-contract-generator

> **分类**：原创 / AI 打磨 ｜ **文件数**：5 ｜ **仓库目录**：`saas-contract-generator`

## 📌 简介

SaaS 软件订阅服务合同生成器。根据用户输入的订阅服务需求，自动生成符合中国合同规范的 SaaS 软件订阅服务合同 Word

## 🎯 适用场景

适用于该技能的能力范围，详见下方「📖 使用说明」。

## 📂 目录结构

```text
  - .gitignore
  - LICENSE
  - README.md
  - SKILL.md
  - **scripts/**
    - generate_contract.py
```

## 🚀 安装方法

将本文件夹整体复制到 WorkBuddy 的技能目录即可启用：

```bash
# 用户级（推荐）
cp -r . ~/.workbuddy/skills/saas-contract-generator

# 或项目级
cp -r . <你的项目>/.workbuddy/skills/saas-contract-generator
```

复制完成后，**重启或刷新 WorkBuddy**，即可在对话中用自然语言触发该技能。

## ⚙️ 配置说明

本技能开箱即用，**无需额外配置**。若涉及外部 API 调用，请在使用时按需提供您自己的密钥（不要提交到公开仓库）。

## 📖 使用说明（完整规范）

> 以下为该技能的完整说明，涵盖核心能力、工作流程与关键规则，帮助您全面了解其运作方式。

## 概述

本技能用于生成专业的 SaaS（Software as a Service）软件订阅服务合同 Word 文档。合同严格遵循《中华人民共和国民法典》及相关法律法规，格式规范，条款完备。

## 触发条件

当用户提出以下意图时触发本技能：
- 要求生成/起草 SaaS 软件订阅服务合同
- 要求生成软件订阅合同、云服务合同模板
- 关键词：SaaS合同、订阅服务合同、软件服务协议

## 合同条款结构

生成的合同包含以下核心条款：

1. **鉴于条款** - 合同背景与订立依据
2. **第一条 定义与解释** - SaaS服务、SLA、用户数据等关键术语
3. **第二条 服务内容与SLA承诺** - 服务功能、服务期限、SLA指标（可用性≥99.5%、三级故障响应）
4. **第三条 费用结算与付款方式** - 费用构成、付款方式（年付/季付/月付）、逾期处理
5. **第四条 数据安全与隐私保护** - 加密措施、数据所有权、个人信息保护（PIPL合规）、数据可迁移性
6. **第五条 知识产权** - 双方知识产权归属、乙方使用限制
7. **第六条 保密条款** - 双向保密义务、保密期限
8. **第七条 违约责任与合同终止** - 双方违约责任、合同终止情形及后续处理
9. **第八条 不可抗力** - 定义、通知、合同解除
10. **第九条 争议解决** - 协商、仲裁或诉讼
11. **第十条 其他条款** - 通知送达、合同变更、可分割性、完整协议、签署生效

## 使用方法

### 依赖检查

生成合同前，确保 Python 环境已安装 `python-docx`：

```bash
# 使用托管 Python 环境
PYTHON="C:/Users/Administrator/.workbuddy/binaries/python/envs/default/Scripts/python.exe"
$PYTHON -c "import docx" 2>$null || $PYTHON -m pip install python-docx
```

### 执行生成脚本

调用 `scripts/generate_contract.py` 脚本生成合同文档：

```bash
python scripts/generate_contract.py --output "<输出路径>.docx"
```

脚本接受以下参数（均在脚本内预设默认值，一般无需修改）：
- `--output`：输出文件路径（默认：`SaaS软件订阅服务合同_模板.docx`）

### 自定义填写项

生成的合同为模板格式，所有需双方协商填写的空白项以 `______` 下划线标注，包括：
- 合同编号、签订日期、签订地点
- 甲乙双方名称、统一社会信用代码、地址
- 服务内容描述、用户许可数量、存储配额、API限额
- 服务期限、费用金额、付款方式
- 联系人信息、银行账号
- SLA具体指标、数据安全审计频率

提示用户根据实际情况填写上述空白项，重大合同建议由执业律师审核。

## 输出格式

- 文件格式：`.docx`（Microsoft Word）
- 页面设置：A4 纵向，上下边距 2.54cm，左右边距 3.18cm
- 字体：标题黑体，正文宋体，符合中文合同排版规范
- 包含：封面、正文条款、签章区、附件清单

## 注意事项

- 本技能生成的合同为**参考模板**，不构成法律意见
- 涉及重大利益或特殊业务场景时，应由执业律师进行最终审核
- 合同中预留的空白填写项（`______`）必须由双方当事人协商确定后填写
- 本技能不处理合同的电子签署，仅生成可供打印/电子填写的 Word 文档

## 💡 命令示例

```bash
# 使用托管 Python 环境
PYTHON="C:/Users/Administrator/.workbuddy/binaries/python/envs/default/Scripts/python.exe"
$PYTHON -c "import docx" 2>$null || $PYTHON -m pip install python-docx
```

```bash
python scripts/generate_contract.py --output "<输出路径>.docx"
```

## ⚠️ 注意事项

- 本技能从本地 WorkBuddy 环境导出，**所有真实密钥 / 凭据 / 个人数据均已脱敏为占位符**，重新使用前请配置您自己的 Key。
- 如为原创技能，可自由使用、修改与再分发；若对外分享请保留作者与来源信息。
- 技能提供的是自动化辅助能力，不替代专业判断；涉及交易、法律、医疗等高风险场景请谨慎并自担风险。

## 📄 许可证

MIT License —— 详见仓库内 `LICENSE` 文件。
