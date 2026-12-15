# AI 应用交付与业务自动化

我做过 ERP 和金融场景的工作流，也参与过内网模型部署。和客户讨论需求时，我会先问清楚业务规则，再用可操作的原型验证。

## 精选作品

| 项目与演示 | 业务痛点 | 解决方案 |
| :--- | :--- | :--- |
| **[企业运营周报 Agent](https://github.com/lin2673338327-crypto/business-ops-agent)**<br>[界面截图](https://github.com/lin2673338327-crypto/business-ops-agent/blob/main/screenshots/weekly.png)　[查看样例数据](https://github.com/lin2673338327-crypto/business-ops-agent/blob/main/frontend/sample.csv) | 运营人员每周要手工汇总销售数据、计算环比，再逐个排查商品销量变化，留给经营分析的时间很少。 | 导入 Excel 或 CSV，按统一口径计算销售额和环比，分析热销商品和表现不佳的商品，生成周报并标出待核实的数据。<br><sub>Python · FastAPI · Excel / CSV</sub> |
| **[AI 商品主图工作台](https://github.com/lin2673338327-crypto/ai-commerce-studio)**<br>[界面截图](https://github.com/lin2673338327-crypto/ai-commerce-studio/blob/main/screenshots/workbench.png)　[查看恢复测试](https://github.com/lin2673338327-crypto/ai-commerce-studio/blob/main/backend/test_recovery.py) | 商家上新时有商品照片和卖点，却很难把款式、配色和构图要求写成合适的生图提示词。 | 商家上传参考图，用日常语言描述商品和画面要求。工作台优化提示词，批量生成主图，供商家挑选和保存。<br><sub>Vue 3 · FastAPI · PostgreSQL · MinIO</sub> |
| **[连锁门店经营助手](https://github.com/lin2673338327-crypto/retail-voice-intelligence)**<br>[界面截图](https://github.com/lin2673338327-crypto/retail-voice-intelligence/blob/main/screenshots/daily.png)　[查看门店概览](https://github.com/lin2673338327-crypto/retail-voice-intelligence/blob/main/screenshots/stores.png) | 店长每天要把现场沟通重新整理成日报，总部看到汇报结论后，很难追溯当时的原话。 | 将录音转成带时间标记的文字，按栏目整理日报草稿。店长可回听原声、核对事件后提交，总部可按门店查看待复核事项。<br><sub>React · TypeScript · SenseVoice</sub> |


以上为比赛作品的脱敏展示版，使用合成数据或模拟会话。我根据赛题与 AI 协作设计流程、开发原型并补充测试。仓库中说明了本地运行条件和外部服务依赖。

## 工作实践

- **需求与原型**　参与线上客户沟通，围绕 ERP、金融等场景搭建约 12 个工作流。做报表原型时，用延期、订单变更和空值数据核对统计口径。
- **测试与交付**　为大模型安全网关设计 40 条测试用例，覆盖放行、脱敏、待复核和阻断四种结果。参与过内网模型部署、服务升级和故障排查。

`Dify`　`Python`　`FastAPI`　`Docker`　`vLLM`　`Git`

欢迎交流 AI 应用交付与 FDE 岗位机会。技术问题可以在对应项目的 Issues 中讨论。
