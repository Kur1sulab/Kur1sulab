安全研究员 / SRC 猎人（EDUSRC · 补天 · CNVD）。黑盒渗透与白盒审计，把挖洞方法论整理成 AI Agent 可直接加载的技能库，实战复盘发在博客。

Blog [xycovo.com](https://xycovo.com) · Mail xuyichen2025@outlook.com

## 产品

| 产品 | 定位 | 形态 |
|------|------|------|
| [diting](https://github.com/Kur1sulab/diting) | **谛听** · 资产测绘引擎——子域、端口、指纹、敏感路径、API 未授权、JS 端点，多源空间测绘 + 免 key 被动源，带本地 Web 控制台 | Python 编排 + Go 单文件内核 |
| [kara](https://github.com/Kur1sulab/kara) | **空境** · 本地漏扫——填目标 → 开扫 → 命中入账 → 复验 → 导报告，一条命令从端口走到 CVE 验证，运行时零外联 | Go 引擎 + 单 CLI |
| [atfield](https://github.com/Kur1sulab/atfield) | **心之壁 AT Field** · 终端安全态势融合平台——EDR + HIDS + UEBA + NDR + 诱饵 + SOAR，非特权优先、root 增强 | Python 与 Go 双实现并行 |
| [ukiyo](https://github.com/Kur1sulab/ukiyo) | **浮世** · 面向自主 LLM 攻击 agent 的叙事一致性诱捕蜜罐——证词剧场胶囊，零第三方依赖，离线可跑 | Python 标准库 |
| [lance](https://github.com/Kur1sulab/lance) | **脉序 Maixu** · 自主渗透测试平台——多智能体 planner / worker / reporter + 资产图 + 流量录制 + 人工审批拦截 | Go 单二进制 + Web 控制台 |

## 界面

<img src="assets/diting.png" width="49%" alt="谛听 · 资产测绘控制台" /> <img src="assets/kara.png" width="49%" alt="空境 · 漏扫报告" />
<img src="assets/atfield.png" width="49%" alt="心之壁 · 本机入侵自检" /> <img src="assets/ukiyo.png" width="49%" alt="浮世 · 证词剧场回放" />
<img src="assets/maixu.png" width="49%" alt="脉序 · 控制台" />

## 技能集

给 AI Agent 直接加载的 playbook，不是给人读的教程。

| 仓库 | 内容 |
|------|------|
| [blackbox](https://github.com/Kur1sulab/blackbox) | 黑盒测试技能集，144 个渗透 playbook |
| [whitebox](https://github.com/Kur1sulab/whitebox) | 白盒审计技能集，38 个审计 / 逆向 / 密码分析 playbook |

## 其他

| 仓库 | 内容 |
|------|------|
| [pentest-ops](https://github.com/Kur1sulab/pentest-ops) | 把渗透情报档案渲染成作战看板，数据与展示分离 |
