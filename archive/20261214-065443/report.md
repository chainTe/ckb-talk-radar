# Nervos Talk 社区简报

- 统计窗口: 2026-12-13 14:54:43 CST 到 2026-12-14 14:54:43 CST
- 生成时间: 2026-12-14 14:54:52 CST
- 话题数: 11
- 帖子数: 13
- 作者数: 6
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

从最近 24 小时的帖子看，论坛主要围绕 CellScript/协议设计和 Spark Program 项目审核两条线展开。[S01, S04, S06, S09, S11] 技术侧有 Recipes 新讨论、CellScript Roadmap 完成更新，以及一篇关于表达性成本的讨论。[S01, S04, S06] 项目侧则有多个 Spark Program 审核回复，以及 Unitour、Vellum 和 Pocket Node 等社区事项更新。[S03, S08, S09, S10, S11, S12, S13]

## 重点话题

- ArthurZhang 根据 @matt_ckb 上周提到的 Recipes 想法，做了一个 CellScript 版本。[S01] 他同时提醒，Recipe 可能通过 planner 的所有兼容性检查，甚至每个参与的 Type Script 都经过审计，仍然不安全。[S02] 因此他认为 Recipes 需要自己的安全审查。[S02]
- CellScript Roadmap 帖子更新称 Parts 3–5 已完成，11 个对应 issue 已关闭，并记录了实现和可执行验收证据。[S06] 其中 Part 3 是集中流动性（#61–#65）。[S06] ArthurZhang 还发了《What Else Could a Cell Become? [S04, S05] [2]》，讨论 covenants、可组合性以及知道在哪里停下，并在帖中 @phroi。[S04, S05]
- Spark Program 线程集中出现审核反馈：CKB Lending Validation Kit 提案被委员会拒绝。[S09] CellSweep 提案也被拒绝。[S11] PagePay 提案收到委员会感谢，并提到本地 Fiber Devnet 上的端到端原型。[S10] Corven 线程则要求把 Thika 活动报告和原始材料存储起来。[S08]
- 社区事项也有更新：Kaze X CKB Unitour Continuation Proposal 中有人表示没有明确时间线，计划很难排，当前处于 limbo。[S03] Vellum 在 did:ckb 信誉扩展线程公布了 M3 付款，金额为 1,346,154 CKB，并附交易链接。[S12] Pocket Node for iPhone 开放 TestFlight 测试招募，iOS 版本由 Community Fund DAO 资助，且仅限测试网。[S13] privacy order-book appchain 的周报称 2026.12.8~12.20 休息两周。[S07]

## 值得继续跟进

- Recipes 的安全审查机制会怎么设计，以及它是否会进入 CellScript 下一阶段，是接下来值得观察的重点。[S01, S02]
- CellScript Parts 3–5 完成后的实际可用性和验收证据值得继续看，新文章引发的 covenants/可组合性边界讨论也可能继续发酵。[S04, S05, S06]
- Spark Program 被拒项目是否会修改后重提、PagePay 和 Corven 线程后续是否补充材料，都需要继续跟进。[S08, S09, S10, S11] 另外，Unitour 延续提案缺少明确时间线，社区沟通风险仍在。[S03]

## 来源索引

- `S01` [CellScript Recipes: Declarative Composition for CKB](https://talk.nervos.org/t/cellscript-recipes-declarative-composition-for-ckb/11464/1) | ArthurZhang | 2026-12-14 12:21:20 CST | Last week, @matt_ckb mentioned the idea of Recipes for organising combinations of CKB Type Scripts in our discussion on cryptographic agility. I’ve spent the past few days building a version of this idea in CellScript, using much of what we already have in ProtocolBundle,...
- `S02` [CellScript Recipes: Declarative Composition for CKB](https://talk.nervos.org/t/cellscript-recipes-declarative-composition-for-ckb/11464/2) | ArthurZhang | 2026-12-14 14:19:30 CST | One thing I should mention again, a Recipe may pass all the planner’s compatibility checks and still be unsafe, even if every participating Type Script has been audited. I think Recipes will need security reviews of their own. For the next phase of CellScript, it might still...
- `S03` [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/40) | Barsil_Nzola | 2026-12-14 14:11:15 CST | @zz_tovarishch GM GM, It’s getting quite hard to lay out a plan with no specified timeline for this, we are in limbo.
- `S04` [What Else Could a Cell Become? [2] : The Price of Expressiveness](https://talk.nervos.org/t/what-else-could-a-cell-become-2-the-price-of-expressiveness/11465/1) | ArthurZhang | 2026-12-14 13:19:33 CST | On covenants, composability, and knowing where to stop. I. A rather sophisticated brick Towards the end of my previous article, I made a somewhat flippant observation about Polytype/Metatype: three perfectly respectable protocols, each behaving exactly as intended, could quite...
- `S05` [What Else Could a Cell Become? [2] : The Price of Expressiveness](https://talk.nervos.org/t/what-else-could-a-cell-become-2-the-price-of-expressiveness/11465/2) | ArthurZhang | 2026-12-14 13:26:37 CST | @phroi Thought you might find this interesting.
- `S06` [CellScript Roadmap: Expanding the Frontier of CKB-Native DeFi](https://talk.nervos.org/t/cellscript-roadmap-expanding-the-frontier-of-ckb-native-defi/10936/7) | ArthurZhang | 2026-12-14 12:14:52 CST | Parts 3–5 completed Parts 3–5 are now complete. All eleven corresponding issues have been closed as completed, with implementation and executable acceptance evidence recorded for the supported profiles. [x] Part 3 — Concentrated liquidity (#61–#65) [x] Part 4 — Multi-operation...
- `S07` [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/57) | Lawliet_Chan | 2026-12-14 10:19:01 CST | 周报 2026.12.8 ~ 2026.12.20 休息两周
- `S08` [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807/40) | xingtianchunyan | 2026-12-14 05:28:38 CST | Hello @lestonEth, Thank you for publishing the Thika event report and explaining how you collected the event logs and participant feedback. Regarding the Week 3 review, the report itself has already been published in this post. We’d like you to store the report and its raw...
- `S09` [Spark Program | CKB Lending Validation Kit: A Reusable Test Harness for Cell-Based Lending Markets](https://talk.nervos.org/t/spark-program-ckb-lending-validation-kit-a-reusable-test-harness-for-cell-based-lending-markets/11411/2) | xingtianchunyan | 2026-12-14 05:27:40 CST | Hi @NOrththebear, Thank you for your continued interest in the Spark Program and for submitting the CKB Lending Validation Kit proposal. After careful review and discussion, the committee has decided to decline the CKB Lending Validation Kit proposal at this time. We...
- `S10` [Spark Program | PagePay: pay only for the pages that actually print, settled per page over Fiber](https://talk.nervos.org/t/spark-program-pagepay-pay-only-for-the-pages-that-actually-print-settled-per-page-over-fiber/11403/2) | xingtianchunyan | 2026-12-14 03:52:43 CST | Hi @Rendevor, Thank you for submitting your detailed proposal and for the working end-to-end prototype on a local Fiber Devnet. We appreciate the effort you have put into demonstrating a concrete use case for Fiber Hold Invoices — paying only for pages that actually print is a...
- `S11` [Spark Program | CellSweep](https://talk.nervos.org/t/spark-program-cellsweep/11410/2) | xingtianchunyan | 2026-12-14 03:46:10 CST | Hi @Carl, Thank you for your continued interest in the Spark Program and for submitting the CellSweep proposal. The committee has completed its review and, after careful discussion, regrets to reject the CellSweep proposal at this time. The main reason is that several of...
- `S12` [[DIS] Vellum: Reputation Extension on did:ckb](https://talk.nervos.org/t/dis-vellum-reputation-extension-on-did-ckb/10613/29) | zz_tovarishch | 2026-12-13 23:08:17 CST | M3 Payment $1,750/$0.0013 = 1,346,154 CKB https://explorer.nervos.org/transaction/0x5d015c654519e96da8415accf8f89f356b3f2cd47b77a45e096e2402a804a1cc
- `S13` [Pocket Node for iPhone: testers wanted for the TestFlight beta](https://talk.nervos.org/t/pocket-node-for-iphone-testers-wanted-for-the-testflight-beta/11463/1) | Jnr6 | 2026-12-13 17:03:32 CST | Hi everyone, The iPhone version of Pocket Node is ready for community testing. This is the iOS build funded by the Community Fund DAO. It brings the same idea as the Android app to iPhone. What this beta is iPhone only, through Apple TestFlight. Testnet only. No real CKB is...

## 活跃话题

1. [CellScript Recipes: Declarative Composition for CKB](https://talk.nervos.org/t/cellscript-recipes-declarative-composition-for-ckb/11464) | 2 条近窗帖子 | 最新活动 2026-12-14 14:19:30 CST | tags: CellScript
2. [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736) | 1 条近窗帖子 | 最新活动 2026-12-14 14:11:15 CST | tags: CKB, CKB-VM, Grant, Nervos-项目动态, appchain, dapp
3. [What Else Could a Cell Become? [2] : The Price of Expressiveness](https://talk.nervos.org/t/what-else-could-a-cell-become-2-the-price-of-expressiveness/11465) | 2 条近窗帖子 | 最新活动 2026-12-14 13:26:37 CST | tags: CKB, Cell
4. [CellScript Roadmap: Expanding the Frontier of CKB-Native DeFi](https://talk.nervos.org/t/cellscript-roadmap-expanding-the-frontier-of-ckb-native-defi/10936) | 1 条近窗帖子 | 最新活动 2026-12-14 12:14:52 CST | tags: CKB, CellScript, DeFi
5. [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015) | 1 条近窗帖子 | 最新活动 2026-12-14 10:19:01 CST | tags: appchain
6. [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807) | 1 条近窗帖子 | 最新活动 2026-12-14 05:28:38 CST | tags: CKB, Grant, In-Progress, Spark-Program
7. [Spark Program | CKB Lending Validation Kit: A Reusable Test Harness for Cell-Based Lending Markets](https://talk.nervos.org/t/spark-program-ckb-lending-validation-kit-a-reusable-test-harness-for-cell-based-lending-markets/11411) | 1 条近窗帖子 | 最新活动 2026-12-14 05:27:40 CST | tags: Rejection
8. [Spark Program | PagePay: pay only for the pages that actually print, settled per page over Fiber](https://talk.nervos.org/t/spark-program-pagepay-pay-only-for-the-pages-that-actually-print-settled-per-page-over-fiber/11403) | 1 条近窗帖子 | 最新活动 2026-12-14 03:52:43 CST | tags: CKB, Pending, Spark-Program, lang-en
9. [Spark Program | CellSweep](https://talk.nervos.org/t/spark-program-cellsweep/11410) | 1 条近窗帖子 | 最新活动 2026-12-14 03:46:10 CST | tags: Rejection
10. [[DIS] Vellum: Reputation Extension on did:ckb](https://talk.nervos.org/t/dis-vellum-reputation-extension-on-did-ckb/10613) | 1 条近窗帖子 | 最新活动 2026-12-13 23:08:17 CST
11. [Pocket Node for iPhone: testers wanted for the TestFlight beta](https://talk.nervos.org/t/pocket-node-for-iphone-testers-wanted-for-the-testflight-beta/11463) | 1 条近窗帖子 | 最新活动 2026-12-13 17:03:32 CST | tags: Pocket-Node

## 最近帖子摘录

- 2026-12-14 14:19:30 CST | ArthurZhang | [CellScript Recipes: Declarative Composition for CKB](https://talk.nervos.org/t/cellscript-recipes-declarative-composition-for-ckb/11464/2) | One thing I should mention again, a Recipe may pass all the planner’s compatibility checks and still be unsafe, even if every participating Type Script has been audited. I think...
- 2026-12-14 14:11:15 CST | Barsil_Nzola | [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/40) | @zz_tovarishch GM GM, It’s getting quite hard to lay out a plan with no specified timeline for this, we are in limbo.
- 2026-12-14 13:26:37 CST | ArthurZhang | [What Else Could a Cell Become? [2] : The Price of Expressiveness](https://talk.nervos.org/t/what-else-could-a-cell-become-2-the-price-of-expressiveness/11465/2) | @phroi Thought you might find this interesting.
- 2026-12-14 13:19:33 CST | ArthurZhang | [What Else Could a Cell Become? [2] : The Price of Expressiveness](https://talk.nervos.org/t/what-else-could-a-cell-become-2-the-price-of-expressiveness/11465/1) | On covenants, composability, and knowing where to stop. I. A rather sophisticated brick Towards the end of my previous article, I made a somewhat flippant observation about...
- 2026-12-14 12:21:20 CST | ArthurZhang | [CellScript Recipes: Declarative Composition for CKB](https://talk.nervos.org/t/cellscript-recipes-declarative-composition-for-ckb/11464/1) | Last week, @matt_ckb mentioned the idea of Recipes for organising combinations of CKB Type Scripts in our discussion on cryptographic agility. I’ve spent the past few days...
- 2026-12-14 12:14:52 CST | ArthurZhang | [CellScript Roadmap: Expanding the Frontier of CKB-Native DeFi](https://talk.nervos.org/t/cellscript-roadmap-expanding-the-frontier-of-ckb-native-defi/10936/7) | Parts 3–5 completed Parts 3–5 are now complete. All eleven corresponding issues have been closed as completed, with implementation and executable acceptance evidence recorded...
- 2026-12-14 10:19:01 CST | Lawliet_Chan | [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/57) | 周报 2026.12.8 ~ 2026.12.20 休息两周
- 2026-12-14 05:28:38 CST | xingtianchunyan | [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807/40) | Hello @lestonEth, Thank you for publishing the Thika event report and explaining how you collected the event logs and participant feedback. Regarding the Week 3 review, the...
- 2026-12-14 05:27:40 CST | xingtianchunyan | [Spark Program | CKB Lending Validation Kit: A Reusable Test Harness for Cell-Based Lending Markets](https://talk.nervos.org/t/spark-program-ckb-lending-validation-kit-a-reusable-test-harness-for-cell-based-lending-markets/11411/2) | Hi @NOrththebear, Thank you for your continued interest in the Spark Program and for submitting the CKB Lending Validation Kit proposal. After careful review and discussion, the...
- 2026-12-14 03:52:43 CST | xingtianchunyan | [Spark Program | PagePay: pay only for the pages that actually print, settled per page over Fiber](https://talk.nervos.org/t/spark-program-pagepay-pay-only-for-the-pages-that-actually-print-settled-per-page-over-fiber/11403/2) | Hi @Rendevor, Thank you for submitting your detailed proposal and for the working end-to-end prototype on a local Fiber Devnet. We appreciate the effort you have put into...
- 2026-12-14 03:46:10 CST | xingtianchunyan | [Spark Program | CellSweep](https://talk.nervos.org/t/spark-program-cellsweep/11410/2) | Hi @Carl, Thank you for your continued interest in the Spark Program and for submitting the CellSweep proposal. The committee has completed its review and, after careful...
- 2026-12-13 23:08:17 CST | zz_tovarishch | [[DIS] Vellum: Reputation Extension on did:ckb](https://talk.nervos.org/t/dis-vellum-reputation-extension-on-did-ckb/10613/29) | M3 Payment $1,750/$0.0013 = 1,346,154 CKB https://explorer.nervos.org/transaction/0x5d015c654519e96da8415accf8f89f356b3f2cd47b77a45e096e2402a804a1cc
- 2026-12-13 17:03:32 CST | Jnr6 | [Pocket Node for iPhone: testers wanted for the TestFlight beta](https://talk.nervos.org/t/pocket-node-for-iphone-testers-wanted-for-the-testflight-beta/11463/1) | Hi everyone, The iPhone version of Pocket Node is ready for community testing. This is the iOS build funded by the Community Fund DAO. It brings the same idea as the Android app...
