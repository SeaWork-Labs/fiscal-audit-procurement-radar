---
name: fiscal-audit-procurement-radar
version: "3.1.1"
display_name: "保标·财税审计招采天眼"
display_name_en: "Finance, Tax & Audit Procurement Radar"
description_zh: "检索财务、税务、审计及相邻采购公告，分类服务范围并优先呈现首页线索，保留原文依据和核验缺口。"
description_en: "Find finance, tax, audit, and related procurement notices; classify scope, prioritize first-page leads, and retain source evidence and verification gaps."
description: "面向会计师事务所、税务及财税服务机构、审计咨询机构和财务软件服务商，检索公开财税审计招采线索；按公告原文区分财务审计、专项审计、涉税服务、会计服务和软件系统，不把关键词命中直接视为商机。"
examples_zh:
  - "查全国近30个自然日财务审计和专项审计采购公告，默认只看接口第1页，并列预算口径、采购人、发布日期和原文链接。"
  - "筛选浙江省税务鉴证、税务咨询、汇算清缴和代理记账采购线索，区分服务范围与人员资质要求，未读正文的字段标待核验。"
  - "分析近6个月政府采购中的财务审计、绩效评价和财务软件项目，说明统计口径、分页覆盖和未核验事项。"
examples_en:
  - "Find finance and special-audit procurement notices nationwide from the past 30 calendar days; show only the API's first page with buyer, date, budget basis, and source link."
  - "Screen Zhejiang tenders for tax assurance, tax advisory, annual tax filings, and bookkeeping; separate service scope from qualifications and flag fields not verified in full text."
  - "Analyze finance audits, performance evaluation, and financial software procurement over the past six calendar months, stating the metric, page coverage, and verification gaps."
---

# 保标·财税审计招采天眼

## 范围与分类

面向会计师事务所、税务师事务所、财税服务企业、审计咨询机构、财务软件与运维供应商，发现和初筛公开采购公告。以公告正文中的采购标的和服务范围为准；标题或关键词不能单独证明相关性、承接资格或可投性。

区分财务报表/年报审计、专项审计/审计调查、经济责任与内控审计、预算绩效评价、资产清查/清产核资、工程或项目财务决算审计、涉税鉴证/税务咨询/汇算清缴、代理记账/会计核算/财务外包、财务软件/系统建设运维。相邻专业服务单列并说明依据；仅在背景中出现财务/审计/税务词语、政策招聘信息、税费通知及无采购行为的信息排除或标为不相关。分类详见 [references/fiscal-audit-scope.md](references/fiscal-audit-scope.md)。资质与人员条件仅按采购文件摘录；不提供法律、税务或审计专业结论。

## 查询和分析

先区分公告查询、单项目核验、统计分析。用户给定文件/链接时优先处理，不扩展成全市场检索。默认口径：

- 查询：全国近30个自然日（含执行日，Asia/Shanghai），按公告发布时间排序，接口第1页、每页10条。动态列明起止日期、日期字段、地区、原始返回数和筛选后数量。
- 分析：按日历回溯近6个月至执行日（含），注明实际日期、字段和口径；这不代表平台只有6个月历史。无适用聚合接口时最多取5页有限样本，明确页数/条数和覆盖限制，不称总体结论。
- 默认不自动全量翻页、不逐条读取详情或下载所有附件。用户明确要求下一页时仅续一页并沿用日期/条件；要求全部时先说明耗时、额度及接口限制，再在明确授权范围内执行。

快速列表只用当前列表字段呈现标题、地区、采购人、公告类型、发布日期、已披露金额及口径、原文入口和匹配依据。证据不足标“待核验/未作深度核验”；未读正文不得称“未披露”。仅在用户选定项目、要求核验资格/服务范围/节点或结论依赖正文时，按需读取该条详情、更正及相关附件。未完整核验不称“符合资格/可投”，不提供无依据的匹配分或中标概率。

回复须说明“本次默认展示第1页，并非全部数据”，列明地区、日期范围、日期字段、实际返回数、筛选后数和限制。接口无可靠总数时不推算总命中数；成功空结果与请求失败、权限/额度错误、业务错误、结构异常分别说明。未发业务请求时明确写“未发出业务查询请求”。下一步至多给1—2项。

## 随包查询组件

- Python 3.10+；网络访问 `https://gate.gov-bid.com`；凭据由用户授权配置在 `BBIAO_API_KEY` 环境变量。`BBIAO_SERVER_URL` 可选，缺省使用契约默认地址。脚本不安装依赖、不注册、不把密钥写入命令行或日志。
- 入口：`python scripts/query_bid.py query --keyword "财务审计" --dry-run` 只显示计划，不读密钥、不联网。真实调用须移除 `--dry-run`；用 `python scripts/query_bid.py --help` 查看选项。接口字段依据见 [references/bbiao-api-contract-v1.112.md](references/bbiao-api-contract-v1.112.md)。
- 只在用户指定项目后，凭实际返回的 `id`、`publishTime` 调用 `detail`；不自动取全部详情或下载附件。
- 分别报告凭据检测、业务请求、HTTP状态、业务解析、筛选/分页、目标平台安装状态。凭据存在不表示有效、有权或有余额；错误不得伪装成“无匹配”。普通使用者遇到接口阻塞时转由维护方处理，不要求其粘贴密钥。

## 试试这样问我

1. 查全国近30个自然日财务审计和专项审计采购公告，默认只看接口第1页，并列预算口径、采购人、发布日期和原文链接。
2. 筛选浙江省税务鉴证、税务咨询、汇算清缴和代理记账采购线索，区分服务范围与人员资质要求，未读正文的字段标待核验。
3. 分析近6个月政府采购中的财务审计、绩效评价和财务软件项目，说明统计口径、分页覆盖和未核验事项。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

- 密钥读取 `BBIAO_API_KEY`；服务地址读取 `BBIAO_SERVER_URL`，未配置时使用[世舶科技 API 服务地址](https://gate.gov-bid.com)。
- 未找到密钥即停止调用，提示访问[世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ)获取密钥（首次注册可免费获取300次调用），或使用已有密钥。如需协助，联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
- 不自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求URL中显示真实密钥。额度不足时访问[世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package)。未发出业务请求不得称查询成功或没有项目。

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

## 验收边界

本包提供接口契约摘要和可运行脚本；制作时未发出真实业务数据请求，未验证凭据权限/额度，亦未完成平台上传、安装或首次调用。静态检查和模拟测试不替代实际接入验收。
