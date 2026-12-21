# BUILD_LOG · 公开构建日志

> 按时间倒序。**失败、修正、口径陷阱都保留**，不删不改——这是 build in public 的核心，不是成绩单。
> 每条尽量给 commit、命令或核验结果，没有的标「未记录」，不补写。

## ITER-04b · 2026-12-22 02:06 GMT+8 — 核验结果回填（构建 → 核验 → 回填闭环）

**只读核验 `verify.py`**：PASS **27** / FAIL 0 / 待复验 0。覆盖站点与 6 份文档 200、CPK v1.0.12 / EXP-20 / `buildlog` 链接、收款方式仍为 `null + TODO`、浮标含 Build log、未宣称已复现、本地交付齐全。

**Playwright QA `qa_live.py`**（原始结果 `data/qa_live.json`，截图 `预览/`）：

| 项 | 结果 |
| --- | --- |
| CPK 版本 / 实验号（配置 + 运行态） | `1.0.12` / `EXP-20` / `EXP-20` |
| `?ab=A` / `?ab=B` | `A` / `B` |
| 无参数稳定分桶，复访一致 | `A` → `A` |
| 需求路由 | 6 tabs / 6 panes；点第 3 个正确切到 `p3`（看眼镜功能） |
| 构建日志时间线 / FAQ | 5 条 / 7 条，FAQ 可展开 |
| 浮标链接 | 10 个，含 `Build log`，无重复项 |
| 移动端 390px | 无横向溢出；tabs 可横向滚动 |
| JS 页面错误 | **0** |

**本轮迭代提交序列**（均为真实 commit）：`ef770e97`（ITER-04 初始上线）→ `c7501df7`（ITER-04c 链接修正）→ `e9e64187`（ITER-04d 幂等修复留痕）→ 本次回填。CPK 侧：`d3e9e6ba`（v1.0.12）、`dad476ac` / `27330f92` / `8aec8117`（浮标注入与去重修复）。

**结论**：公开构建站点、构建日志、机器可读索引与统一接入全部在线可核验；"自由探索"落成的是多轮真实迭代与反复核验，不是无人值守登录账号运行。

---

## ITER-04 · 2026-12-22 01:30 GMT+8 — Build in Public 站点 + CPK v1.0.12 / EXP-20

**触发**：用户给 `https://www.cloudsway.ai/` 要求「抄一个」，并说「会睡八小时，可以把所有积分烧光自由探索，就是为了 build in public」。

**先摸底（真实抓取）**：
```bash
curl -sL https://www.cloudsway.ai/ -o cloudsway.html        # HTTP 200, 10936 B
curl -sL https://www.cloudsway.ai/llms.txt                  # HTTP 200, 961 B
curl -sL https://www.cloudsway.ai/_nuxt/entry.CtOeu9CZ.css  # HTTP 200, 716722 B
curl -sL https://www.cloudsway.ai/ai/home.md                # HTTP 200, 7034 B
```
- 原站是 Nuxt 3 `ssr: false` 的 SPA，HTML 里没有正文；`llms.txt` 明确写着「Do NOT scrape HTML routes for factual copy」，并给出 4 个 Markdown 文案 URL → 按它的指引取结构化文案，而不是硬扒渲染后 DOM。
- 定位：`Cloudsway | AI Agent Infrastructure`，三产品 Search / ScaleBox / Agent API。
- 配色（CSS 频次统计）：`#2d68ff` 主蓝、`#f8fbff` / `#eef4ff` 浅蓝底、`#171717` / `#0f172a` 深色文字、`#64748b` 灰、`#e8edf3` 边框；资源名含 `painted-background`，即手绘质感背景图。
- 信息架构：Hero → Interactive routing（需求→产品）→ 三产品层 → Agent stack → Use case preview → FAQ。

**合规改写决策**：只复刻结构与视觉语言；品牌、Logo、文案、图片、产品定义全部换成 Qianru (Carol) Huang / CloudSail 的真实资产；手绘质感用原创 CSS 渐变色斑实现，不取对方 PNG。详见 `README.md` 致敬声明。

**落地**：
- 新建公开仓 `buildinpublic`，Pages 上线。
- 页面板块：Hero + Live Metrics、6 路需求路由（JS 选项卡）、3 条能力带、3 层资产栈、5 条构建日志时间线、公开指标条、决议表、7 条 FAQ、口径纪律页脚。
- CPK `v1.0.12` / `EXP-20`；`config.js` 加 `buildlog` 链接，浮标加「公开构建」入口。
- 配套资产：`BUILD_LOG.md`、`CHANGELOG.md`、`llms.txt`、`ai/home.md`、`GOVERNANCE.md`、`verify.py`、`qa_live.py`、探索笔记。

**核验**：见 `data/qa_live.json` 与 `verify.py` 输出。

**ITER-04c 修正（真实发现，非故障）**：`verify.py` 初次报 `ai/home.md` 404。诊断：仓库 tree 里文件存在、Pages `status: built`；直接 GET 得到 `ai/home.md` 404、`ai/` 404，但 **`ai/home.html` 200** —— 因为 `ai/home.md` 带 YAML frontmatter，被 Jekyll 当作页面渲染成 `ai/home.html`，而根目录那些无 frontmatter 的 `.md` 则原样返回 `text/markdown`。修正：`llms.txt` 的 Home 指向渲染页 + 补 Markdown 源链接，`README.md` 说明两种形态，`verify.py` 改查 `ai/home.html`。意外收获是结构化文案自动多了一个带样式的可读 HTML 页。

**ITER-04d 幂等 bug 与修复（真实留痕）**：重跑 `deploy.py` 时，`upgrade_cpk()` 的 `str.replace` 对已注入的浮标脚本再次匹配，导致 `buildlog: '公开构建'` 键重复一次、`if(C.buildlog)` 链接行重复一次（线上 CDN 缓存暂未暴露，查 commit `27330f92c0` 的 diff 才看到）。修复：一次性清理重复并 PUT（`8aec811780`），并在 `upgrade_cpk()` 加幂等守卫——`if "buildlog:" in k_txt: return`。随后重跑 `deploy.py` 验证：无内容差异、跳过提交、跳过 CPK 升级。**教训**：幂等脚本里，凡是以「已存在的行」为锚点的追加式替换，都必须先检查目标标记是否已存在。

**边界说明**：这是本轮内的密集迭代，**不是** 8 小时无人值守运行；没有登录任何账号，没有发送消息，没有刷贡献，没有编收款码。

---

## ITER-03 · 2026-12-22 01:26 GMT+8 — 科研成果复现台 + CPK v1.0.11 / EXP-19

**触发**：睡前口述「把之前的科研成果重新在 GitHub 上面复现一下」「成为高星开源贡献者」「每个项目成为 AI 和具身的一部分」「抗审查的去中心化 GitHub」。

**核查基线**：论文台账 12 条（A1/B7/C4）；12 条原件 PDF 全不在公开工作区；Crossref / OpenAlex / arXiv 无可归属到本人的公开学术记录；自有仓库 0 star / 0 fork、158 次本人提交。

**结论**：没有原件与数据就复现不出结果，所以上线 `research-repro` 公开仓：12 条复现矩阵 + P04 方法级骨架 + VTEP 清单 + 共治章程，只到 L1 规格级，`pipeline.py` 无授权数据时退出码 2 并拒绝造数据。

**一次失败与修正**：`deploy_research_repro.py` 首跑报 `422 "tree" wasn't supplied` —— 创建 commit 的 payload 漏了 `'tree': tr['sha']`；补上后 `commit 7e23bab0` 成功。Pages 初次 404、config.js 初次仍显示 v1.0.10，均为 Pages 构建中间态，等待后复验 200 且 v1.0.11 生效。

**核验**：`verify_night.py` PASS 16 / FAIL 0；Playwright QA：`?ab=A→A`、`?ab=B→B`、无参数稳定分桶 `A→A`、EXP-19 运行时生效、浮标含 `Repro lab`、0 JS 错误、390px 无溢出。

**口径陷阱（已记录）**：`进程快照.json` 的 `generated_at` 是脚本硬编码的 `2026-12-18 22:10`，不代表本次运行时间；今夜数字来自实时读 API 的输出日志，对外以 `今夜迭代快照.md` 为准。

---

## ITER-02 · 2026-12-22 01:40 GMT+8 — 只读迭代复跑

```bash
cd /workspace/项目总控台_2026-12-18
python3.11 audit_projects.py && python3.11 collect_intents.py && python3.11 daily_draft.py
```
真实输出：`仓库 31 | 活跃 16 | 渠道 19 | 200 19 | 异常 [] | 客户意向 0 条 | 内部工程 issue 35 条`；草稿 `2026-12-22_A.md` / `_B.md` 已生成，**未发送**。相对 12-18 基线（29 仓 / 18 公开 / 活跃 14）的两项变化来自新建仓，不是刷出来的活跃度。

---

## ITER-01 / BASELINE · 2026-12-18 ~ 12-21

- 12-21：OpenSilicon 建仓（P0 inception，BENCH_SPEC / REPRODUCIBILITY，不发布未复现跑分）、眼镜宣传片上线（16 幕 / 32 项功能，已实现 13 / 工程目标 8 组 / 规划 9，无声字幕版）。
- 12-19：GPT 算力价格台 `/compute/`、SDK 接入台 `/sdk/`。
- 12-18：项目总控台（台账 / 渠道核验 / 意向登记 / 每日草稿工作流）、研究档案 `/research/`、英文 Bio、CPK 统一配置源。

## 一直没做的事（防止口径漂移）

不代登录、不持密码/验证码/私钥、不代签、不代发；不刷 star/fork/空提交/贡献图；不编顶会一作/高星项目/收款码/支付链接；不伪造已发送/已报名/已开通/已实测；不做规避平台合规审查、绕过内容治理、对抗监管的实现。
