# CHANGELOG · 版本与实验号演进

> 公开记录口径：只写真实上线、真实核验过的版本；失败的构建在 `BUILD_LOG.md` 里留痕，不混进本文件充数。

## CPK（统一联系 / 付款 / Agent / A-B 配置源）

| 版本 | 日期 | 实验号 | 变化 | 核验 |
| --- | --- | --- | --- | --- |
| v1.0.12 | 2026-12-22 | EXP-20 | 新增 Build in Public 站点与浮标入口 | HTTP 200；Playwright A/B 通过 |
| v1.0.11 | 2026-12-22 | EXP-19 | 新增科研成果复现台 | PASS 16 / FAIL 0 |
| v1.0.10 | 2026-12-21 | EXP-18 | 新增眼镜宣传片 | 线上 QA 0 JS 错误 |
| v1.0.9 | 2026-12-21 | EXP-17 | 新增 OpenSilicon | Pages 200 |
| v1.0.8 | 2026-12-19 | EXP-16 | 新增算力价格台 | `/compute/` 200 |
| v1.0.7 | 2026-12-19 | EXP-15 | 新增 SDK 接入台 | `/sdk/` 200 |
| v1.0.5 | 2026-12-18 | EXP-13 / EXP-14 | 研究档案 / 意向登记 | `/research/`、`/intent/` 200 |

> 说明：`v1.0.6` 及部分早期实验号（EXP-02～12）属既有站点接入，未在本轮复验，故不在本表逐条声明；`/user` 侧配置以线上 `config.js` 为准。

## 站点

| 日期 | 站点 | 状态 |
| --- | --- | --- |
| 2026-12-22 | `/buildinpublic/` | 新建，本轮核验 |
| 2026-12-22 | `/research-repro/` | 新建，PASS 16 / FAIL 0 |
| 2026-12-21 | `/opensilicon/`、`/glasses-film/` | 已上线 |
| 2026-12-19 | `/compute/`、`/sdk/` | 已上线 |
| 2026-12-18 | `/research/`、`/intent/`、`/qianru-huang-bio/` | 已上线 |
| 更早 | `/pay/`、`/boli/`、`/raumplus/`、`/ai-steam/`、`/ai-frontier-under-30/` | 已上线 |

## A/B 口径（未变）

- 主指标 `pay_click`，护栏指标 `contact_click`（不得下降 > 10%）
- `minSamplePerArm: 200`，`minRunDays: 14`
- `?ab=A/B` 强制分桶（FORCE 分支按设计不写 localStorage）；无参数时用 `cpk_ab_v1` 稳定分桶
- 埋点未配端点时只入本地队列，不外发

## 仍缺（不写进「已完成」）

真实收款方式（`wechatQr` / `alipayQr` / `paypal` / `stripe` / `wise` / `bank` 均为 `null + TODO`）、Agent endpoint、WhatsApp / Telegram / booking 链接、域名邮箱开通确认。
