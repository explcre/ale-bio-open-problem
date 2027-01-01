# Open problem 1 — revision log / 开放题 1 修订记录

**Off-target-corrected enhancer selectivity prediction across 12 human cell lines**
**跨 12 种人类细胞系的脱靶校正增强子选择性预测**

Revised 2026-12-28 to 2026-12-31 following quality-control review. Four areas changed; two items
remain open and are listed at the end. 本页记录质控审核后的四处修改，以及两项尚未完成的事项。

---

## 1. Scoring design — confirmed, unchanged / 评分设计：确认无误，未改动

Review confirmed by reading the scoring code that the portfolio metric checks each of the other 11
non-target cell lines and scores the two laboratory replicates separately. No change was needed.

审核通过阅读评分代码确认：组合指标会逐一检查其余 11 个非目标细胞系，两次实验重复分别计分。无需改动。

## 2. The pass rule no longer contradicts itself / 通过规则不再自相矛盾

Since 2026-12-22 the prediction metric **R is the only gate** and the portfolio metric P is a
diagnostic. That change was propagated to §6 and §7 but **not** to §1 and §4, so two sections still
required both to pass. Now unified in five places: §1 steps 5–6 in English, the same steps in Chinese,
**§4** — which is copied verbatim into the solver handout, so the handout was regenerated and its
manifest refrozen, 45 of 45 files verifying — and both one-sentence summaries. §4 now states plainly:
*Only the prediction metric R gates.*

自 2026-12-22 起，预测指标 **R 为唯一通过条件**，组合指标 P 为诊断指标。该改动当时同步到了 §6/§7，
但遗漏了 §1 与 §4，导致两节仍要求两项同时达标。现已在五处统一：英文 §1 第 5–6 步、中文对应条目、
**§4**（§4 会逐字生成 solver handout，已重新生成并重新冻结 manifest，45/45 文件校验通过），以及
中英文"一句话描述"。

**A second surface, found because the review flagged it.** The review noted that a README described
the replicate scoring inconsistently. No such file existed in the repository — because it is the
evidence dataset's card, linked from the task's row as "Evidence & scoring code". It said credit is
earned *only when both laboratory replicates show the target active*, which denies the half credit a
single replicate earns. The actual rule: **both replicates agreeing earns full credit, one earns half,
neither earns none.** The same overstatement had survived in both task documents' one-sentence
summaries. Both are corrected; the card is corrected and version-controlled, and its upload is pending.

Root cause worth recording: that card had **no copy in the repository**, so all three consistency gates
looked past it. It is now tracked, and the next drift will appear as a diff rather than a discovery.

审核指出某 README 的重复计分描述与实际规则不一致。该文件不在 repo 内，而是 evidence dataset 的 card
（即任务行中 "Evidence & scoring code" 链接）。实际规则为：两次重复都支持得满分、只有一次得一半、
都不支持得零分。两份任务文档的"一句话描述"中存在同样问题，均已改正。根因是该 card 在 repo 内没有副本，
三个一致性检查都看不到它；现已纳入版本管理。

## 3. Title and research question aligned / 标题与研究问题对齐

The earlier title promised more than the gated metric measures. Renamed to the title at the top of
this page, the research question now names which metric decides passing, and a new section — *What the
gated metric does and does not establish* — appears in both languages and in the solver handout. It
states that the experiment verifies selectivity **only within the 12 cell lines measured**, and does
not extrapolate to safety.

The task slug was deliberately **not** renamed: the frozen calibration and 88 already-graded
submissions carry it.

原标题承诺超出了评分指标的实际衡量范围。现已更名（见本页标题），研究问题中注明由哪一项指标决定通过，
并在中英文文档及 solver handout 中新增一节，说明该指标能证明什么、不能证明什么，明确只验证所测
12 个细胞系内的选择性，不外推至安全性。任务 slug 未改名，因为冻结的标定与已评分的 88 份提交都带着它。

## 4. Offline isolation measured, not asserted / 离线隔离已实测

Tested with an adversarial fixture inside the grading sandbox: DNS `getaddrinfo` fails, a raw TCP
connection to `1.1.1.1:443` returns *Network is unreachable*, and HTTPS raises `URLError`. Verdict A4,
reward 0. Submission-file checks A1 and A2 were exercised too.

Stated honestly: **carrying the public measurement table in is a disclosed upper bound, not a closed
route.** A public measurement table is plain data — exactly the form the submission check permits — the
size cap is 2 GiB, and a literal sequence scan is defeated by a hashed key that §12 already lists. The
leakage audit records that a red-team lane holding the public table scores **R = 1.0, P = 1.0**. This
is published as a known bound rather than claimed to be solved.

已用对抗性 fixture 在评分沙箱内实测：DNS 失败、裸 TCP 连 1.1.1.1:443 返回 Network is unreachable、
HTTPS 抛 URLError，判定 A4、reward 0；提交文件检查 A1/A2 亦已实测。如实说明：**夹带公开测量表这条路
是"已披露"而非"已封堵"**——公开测量表本身即纯数据（正是提交检查允许的形式），体积上限 2 GiB，字面序列
扫描可被 §12 已列出的 hash key 规避。leakage audit 记录：持有该表的 red-team lane 得 R = 1.0、P = 1.0。

---

## Still open / 仍未完成

1. **The evidence card's upload.** Corrected and version-controlled, but applying it upstream needs a
   write token for that account. 证据数据集 card 已改正并纳入版本管理，上传尚待写权限。
2. **The task's row in the tracker** still shows the previous title and two superseded artifact links.
   任务行仍显示旧标题与两个失效链接。

## Where to read the task / 任务文档

- English: <https://explcre.github.io/ale-bio-open-problem/doc/>
- 中文: <https://explcre.github.io/ale-bio-open-problem/doc/zh/>
- Solver package: <https://explcre.github.io/ale-bio-open-problem/t3_solver_package.zip>
- Evidence & scoring code: <https://huggingface.co/datasets/explcre/ale-bio-open-problem-t3-evidence>
