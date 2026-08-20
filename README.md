# quant_resources

Shared documentation, evidence, reports, and data packs for HKUST Quant Society.

## 目录结构

```
docs/               # 数据字典、平台说明文档
  COS_us_massive_data_dictionary.md    US 行情/基本面/另类数据字典
  COS_ashare_lqtp_data_dictionary.md  A股 LQTP 数据字典
  SESSION_HANDOFF.md                  Session 交接文档
  CLAUDE.md                           Cursor Agent 项目规则
  requested_factors_dsl_dump.md       已请求因子 DSL dump
  Quant_Platform_Latest_Main_Reaudit_Taskbook_20260814.md   平台重审任务书
  FactorEngine_MultiBackend_DAG_RegionPlanner_Q_Backend_Full_Remediation_20260813.md  引擎 remediaiton
  factor_optimizer_audit_findings.md / .txt                优化器审计
  factor_preprocess_audit_findings.md / .txt               预处理审计
  QE_Factor_Evaluation_Metrics_Guide.html                  因子评估指标指南

evidence/           # R21/DEF 系列evidence manifest
  R21-*.yaml

reports/            # 回测报告（模板 + 说明）
  README.md         回测报告使用说明

data_packs/         # 打包数据
  weekly_factors_pack.zip
  extra20_factors_pack.zip
  lqtp_operator_supplement_pack.tar.gz

html_reports/       # HTML 因子报告
  *.html
```

## 数据迁移说明

- `data/` 目录（45G 历史数据）不需要迁移，新服务器重新拉取
- `.duckdb/` 不需要迁移
- `.env` / 凭据不需要迁移
- HTML 报告和 JSON 结果保留在本地即可，GitHub 仅存代码和文档
