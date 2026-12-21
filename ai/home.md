---
page: home
canonical: https://sinyu1998-eng.github.io/buildinpublic/
updated: 2026-12-22
format: build-in-public-context
---

# Build in Public · CloudSail — Home

## SEO

- **Title:** Build in Public · CloudSail | Qianru Huang
- **Description:** 把构建过程本身做成可核验的产品：真实的仓库、真实的核验命令、真实的决议与督办。
- **Primary keyword:** build in public
- **Secondary keywords:** 可验证研究、可复现基准、AI 与具身、公开构建日志、决议与督办

## One-line definition

公开构建 = 把过程与证据（构建日志、只读审计数字、A/B 配置、决议与督办、核验脚本）连同成品一起放出，失败与卡点同样保留。

## Core narrative

多数项目页只给结论。本页给出的是「哪一个上线了、哪一个还没跑、哪一个需要本人授权」的逐条标注。所有数字来自只读审计脚本复跑，所有关键判断附可复跑命令。

## Hero

- **Eyebrow:** BUILD IN PUBLIC · AI & EMBODIED SYSTEMS
- **H1:** 把构建过程，做成可核验的产品
- **Subtitle:** 不是又一份漂亮的介绍页。这里公开的是真实的仓库、真实的核验命令、真实的决议与督办。

## Interactive routing（你现在需要什么？）

| 需求 | 路由资产 | 当前状态 |
| --- | --- | --- |
| 核验科研成果 | `/research-repro/` 12 条复现矩阵 | L1 规格级，不发布未复现结果 |
| 看算力基准 | `/opensilicon/` BENCH_SPEC | 规范先行，未跑实测 |
| 看眼镜功能 | `/glasses-film/` 32 项功能 | 已实现 13 / 工程目标 8 组 / 规划 9 |
| 联系 / 付款 | `/pay/` 统一组件 | 收款方式待本人提供 |
| 参与共治 | `GOVERNANCE.md` / RFC | Apache-2.0，公示 ≥ 7 天 |
| 看进程与意向 | 总控台 / `/intent/` | 客户意向真实 0 条 |

## Capability layers

| 层 | 定位 | 关键资产 | 缺口 |
| --- | --- | --- | --- |
| 可验证研究 | 从自述变成可复核档案 | 论文台账、复现矩阵、VTEP 白皮书 | 原件与数据授权 |
| 可复现基准 | 规范先于硬件 | BENCH_SPEC、REPRODUCIBILITY、`pricing.json` | NVIDIA 卡 |
| 可联系可付款 | 全站统一接入与 A/B | CPK v1.0.12、20 个实验号 | 真实收款方式 |

## The stack

1. **底层 · 六条版图带** — 感知/视觉、决策/Agent、算力/推理、可信/结算、具身/机器人、数据/研究
2. **中间层 · 统一接入** — CPK 单一配置源 + contact-pay-kit 浮标 + 只读总控台
3. **上层 · 公开构建** — 本页、BUILD_LOG、CHANGELOG、llms.txt、决议与督办、核验脚本

## Live metrics（2026-12-22 01:40 GMT+8，只读 API 复跑）

31 仓 / 20 公开 / 19-19 渠道 200 / 客户意向 0 条 / 12 条研究条目 / 只读核验 PASS 16 / 0 JS 错误。

## Decisions（决议 — 责任人 — 时限）

- D-01 上线复现台与公开构建站点（大管家，12-22，已闭环）
- D-02 只读迭代复跑（大管家，12-22，已闭环）
- D-04 真实收款方式接入 `/pay/`（本人，12-25，待本人）
- D-05 boli 家具群回应（本人，12-22 12:00，待本人）
- D-06 论文原件 / 数据授权 / 账号授权范围（本人，12-31 起，待本人）

## FAQ 口径

不说「已复现」（只到 L1）；不刷 star（90 天合规贡献路线）；不做抗审查实现（只做抗单点故障与社区共治）；收款方式未配置时组件诚实降级；「8 小时自由探索」是本轮内的密集真实迭代，不是无人值守登录账号运行。

## Discipline

不编顶会一作/高星项目/收款码/支付链接；不刷贡献；不伪装已发送/已报名/已开通/已实测；不把在审写成已发表、把规划写成实测、把规格写成已复现；不做规避平台合规审查、绕过内容治理、对抗监管的实现。

## Links

- Human page: https://sinyu1998-eng.github.io/buildinpublic/
- Build log: https://sinyu1998-eng.github.io/buildinpublic/BUILD_LOG.md
- Machine index: https://sinyu1998-eng.github.io/buildinpublic/llms.txt
- Source: https://github.com/sinyu1998-eng/buildinpublic
