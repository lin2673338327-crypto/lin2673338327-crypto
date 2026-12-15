# AI 应用交付与业务自动化

我做过 ERP 和金融场景的工作流，也参与过内网模型部署。和客户讨论需求时，我会先问清楚业务规则，再用可操作的原型验证。下面三个作品，分别展示了我如何处理数字出错、图片保存失败和语音识别偏差。

## 精选作品

<table>
<tr>
<td width="36%"><a href="https://github.com/lin2673338327-crypto/business-ops-agent/blob/main/screenshots/weekly.png"><img width="320" src="https://cdn.jsdelivr.net/gh/lin2673338327-crypto/lin2673338327-crypto@2737e16e3053a8bb581930a0faa9f0179262f2ca/weekly.png" alt="企业运营周报 Agent界面预览"></a></td>
<td>
<strong><a href="https://github.com/lin2673338327-crypto/business-ops-agent">企业运营周报 Agent</a></strong><br>
<strong>怎样避免周报里的数字被模型改写？</strong><br>
先用脚本计算金额、环比和商品排名，再由模型撰写。归档前核对关键数字，发现不一致就拦截。<br>
<sub>Python · FastAPI · Excel / CSV</sub>　<a href="https://github.com/lin2673338327-crypto/business-ops-agent/blob/main/frontend/sample.csv">查看样例数据</a>
</td>
</tr>
<tr>
<td width="36%"><a href="https://github.com/lin2673338327-crypto/ai-commerce-studio/blob/main/screenshots/workbench.png"><img width="320" src="https://cdn.jsdelivr.net/gh/lin2673338327-crypto/lin2673338327-crypto@2737e16e3053a8bb581930a0faa9f0179262f2ca/workbench.png" alt="AI 商品主图工作台界面预览"></a></td>
<td>
<strong><a href="https://github.com/lin2673338327-crypto/ai-commerce-studio">AI 商品主图工作台</a></strong><br>
<strong>图已生成，保存失败还要重新付费吗？</strong><br>
将生成与保存拆成两个步骤。已有临时地址且仍在有效期内时，只重试转存。过期后提示重新生成可能产生费用。<br>
<sub>Vue 3 · FastAPI · PostgreSQL · MinIO</sub>　<a href="https://github.com/lin2673338327-crypto/ai-commerce-studio/blob/main/backend/test_recovery.py">查看恢复测试</a>
</td>
</tr>
<tr>
<td width="36%"><a href="https://github.com/lin2673338327-crypto/retail-voice-intelligence/blob/main/screenshots/daily.png"><img width="320" src="https://cdn.jsdelivr.net/gh/lin2673338327-crypto/lin2673338327-crypto@2737e16e3053a8bb581930a0faa9f0179262f2ca/daily.png" alt="连锁门店经营助手界面预览"></a></td>
<td>
<strong><a href="https://github.com/lin2673338327-crypto/retail-voice-intelligence">连锁门店经营助手</a></strong><br>
<strong>店长如何核实录音里的事件？</strong><br>
本地转写后按时间片段回听，人工核对再写入日报。模拟 OA 提交超时后先查回执，减少重复提交。<br>
<sub>React · TypeScript · SenseVoice</sub>　<a href="https://github.com/lin2673338327-crypto/retail-voice-intelligence/blob/main/screenshots/stores.png">查看门店概览</a>
</td>
</tr>
</table>

以上为比赛作品的脱敏展示版，使用合成数据或模拟会话。我根据赛题与 AI 协作设计流程、开发原型并补充测试。仓库中说明了本地运行条件和外部服务依赖。

## 工作实践

- **需求与原型**　参与线上客户沟通，围绕 ERP、金融等场景搭建约 12 个工作流。做报表原型时，用延期、订单变更和空值数据核对统计口径。
- **测试与交付**　为大模型安全网关设计 40 条测试用例，覆盖放行、脱敏、待复核和阻断四种结果。参与过内网模型部署、服务升级和故障排查。

`Dify`　`Python`　`FastAPI`　`Docker`　`vLLM`　`Git`

欢迎交流 AI 应用交付与 FDE 岗位机会。技术问题可以在对应项目的 Issues 中讨论。
