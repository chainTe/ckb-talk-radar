# Nervos Talk 社区简报

- 统计窗口: 2026-12-27 05:14:28 CST 到 2026-12-28 05:14:28 CST
- 生成时间: 2026-12-28 05:14:33 CST
- 话题数: 6
- 帖子数: 9
- 作者数: 7
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

今天论坛的主线是 Spark Program 两个项目的资助拨付与阶段进展：CKB Quantum Exposure Index 的首笔 20%（62,015.6 CKB）已转入项目多签钱包，项目方随后确认收到 [S02, S03]；ckb-cycle-tools 也确认收到首笔 20%（61,538.4 CKB），并发布了 12 月 21—27 日的第 1 周更新 [S04]。同时，社区继续讨论 CKB 上的应用与内容：Cais 7 浏览器射击游戏开放测试至 12 月 31 日 [S01]，Builder Story 第 2 期介绍 Tea 与 Quantum Purse [S05, S06]，Sorus 徽章/票券协议也在讨论共享 SMT-backed Cell 的适用场景 [S07, S08]。此外，Invisibook 发布每周进展，提到更新 ACM CCS 论文并测试多节点性能 [S09]。

## 重点话题

- **Spark Program 两个项目进入拨款与周报节奏**：CKB Quantum Exposure Index 确认首笔 20% 资助已拨付 [S02]，项目方回复已收到款项 [S03]；ckb-cycle-tools 确认收到首笔 20%（61,538.4 CKB），并说明剩余 80% 将随工作进展或完成时支付 [S04]。
- **Cais 7 开放测试临近截止**：这是一个无需安装、可在电脑或手机浏览器运行的第一人称射击游戏，目前运行在 CKB 测试网上，开放测试将于 12 月 31 日 23:59 UTC 结束 [S01]。
- **Builder Story 第 2 期上线并转载到论坛**：本期讲述 Tea 与 Quantum Purse 的故事，提供中英文版本，并邀请社区在论坛提问交流 [S05, S06]；文中提到 Tea 最初被“把已有密码学库编译成 RISC-V 程序直接上链运行”吸引，后来答应开发抗量子钱包 [S06]。
- **Sorus 讨论共享 SMT-backed Cell 的定位**：有回复认为，共享 SMT-backed Cell 很适合徽章、票券、游戏成就这类大规模、低价值数字资产，并认为这对游戏场景来得正是时候 [S07]；LusoCryptoLabs 回应称，高价值或需要其他脚本读取和组合的资产更适合放在独立 Cell 中，并提到 Spore [S08]。
- **Invisibook 更新研究进展**：本周周报提到更新 Invisibook 论文，并为 ACM CCS 论文测试多节点性能 [S09]。

## 值得继续跟进

- **Cais 7 测试收尾与反馈**：开放测试将在 12 月 31 日结束，后续可关注玩家反馈和项目是否公布测试结果 [S01]。
- **Spark Program 项目的后续里程碑**：CKB Quantum Exposure Index 和 ckb-cycle-tools 都处于首笔资助后的执行阶段，后续可观察交付进展与下一阶段拨付情况 [S02, S03, S04]。
- **Sorus 在游戏资产场景的落地方式**：共享 SMT-backed Cell 与独立 Cell 的取舍仍在讨论中，后续可关注徽章、票券和游戏成就等场景如何实际采用 [S07, S08]；Invisibook 的 ACM CCS 论文与多节点性能测试结果也值得继续观察 [S09]。

## 来源索引

- `S01` [Cais 7: a browser shooter built on CKB, in open beta until December 31](https://talk.nervos.org/t/cais-7-a-browser-shooter-built-on-ckb-in-open-beta-until-december-31/11595/1) | LusoCryptoLabs | 2026-12-28 02:37:42 CST | Cais 7 is a first-person shooter that runs in the browser, on a computer or a phone. There is nothing to install. The open beta is on now, on CKB testnet, and ends on Thursday 31 December at 23:59 UTC. Play: https://cais7.com Every week, the best player's name is painted on a...
- `S02` [Spark Program | CKB Quantum Exposure Index: how much CKB sits behind public keys that are already on-chain](https://talk.nervos.org/t/spark-program-ckb-quantum-exposure-index-how-much-ckb-sits-behind-public-keys-that-are-already-on-chain/11453/6) | xingtianchunyan | 2026-12-27 23:11:20 CST | Hi @ebubedev , The first installment (20%, 62,015.6 CKB) has been disbursed. The funding has been transferred to the project’s multi-signature wallet, multi-signature wallet address :...
- `S03` [Spark Program | CKB Quantum Exposure Index: how much CKB sits behind public keys that are already on-chain](https://talk.nervos.org/t/spark-program-ckb-quantum-exposure-index-how-much-ckb-sits-behind-public-keys-that-are-already-on-chain/11453/7) | ebubedev | 2026-12-28 01:18:13 CST | payment has been recieved
- `S04` [Spark Program | ckb-cycle-tools: cycle reports on pull requests, first run outside my own repositories](https://talk.nervos.org/t/spark-program-ckb-cycle-tools-cycle-reports-on-pull-requests-first-run-outside-my-own-repositories/11446/6) | tun_tunn03 | 2026-12-28 01:04:49 CST | Week 1 update (21-27 Dec) Hi xingtian and the committee, First, I confirm receipt of the first installment, 20% (61,538.4 CKB), in transaction 0x15b4cabf…2be3. I understand the remaining 80% comes as the work progresses or at completion. Done this week The Action in its own...
- `S05` [Builder Story No. 02 - At First, He Just Thought It Was Cool: Tea and Quantum Purse](https://talk.nervos.org/t/builder-story-no-02-at-first-he-just-thought-it-was-cool-tea-and-quantum-purse/11594/1) | yixiu.ckbfans.bit | 2026-12-27 21:36:23 CST | 中文版 image1600×900 116 KB Builder Story No. 02 · First published on CKBdapps: At First, He Just Thought It Was Cool: Tea and Quantum Purse . Mirrored here for discussion — Tea is on this forum as @tea , questions welcome. One word kept coming up in my conversation with Tea....
- `S06` [Builder Story No. 02 - At First, He Just Thought It Was Cool: Tea and Quantum Purse](https://talk.nervos.org/t/builder-story-no-02-at-first-he-just-thought-it-was-cool-tea-and-quantum-purse/11594/2) | yixiu.ckbfans.bit | 2026-12-27 21:43:49 CST | English version Builder Story No. 02 · 是来自 @tea 的故事，首发于 CKBdapps： 一开始，只是觉得很酷：Tea 与 Quantum Purse（English version）。转载到这里方便大家评论交流。 在与 Tea 的交谈中，有一个回答反复出现。 “我觉得很酷。” 刚接触 CKB 时，Tea 发现，开发者可以把已有的密码学库编译成 RISC-V 程序，直接放到链上运行。 问起当时的感受，他就是这么说的。 后来，有人问他，愿不愿意为 CKB 开发一个抗量子钱包。他几乎毫不犹豫就答应了。...
- `S07` [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587/3) | ArthurZhang | 2026-12-27 11:47:58 CST | Cool. Using a shared SMT-backed Cell makes a lot of sense for large-scale, low-value digital assets such as badges, tickets and game achievements. This comes at a very good time, especially with gaming in mind. My original idea for bringing game equipment into channels was to...
- `S08` [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587/4) | LusoCryptoLabs | 2026-12-27 19:04:22 CST | Thank you, this is a very useful way to look at it. I agree about Spore: an asset with high value, or one that other scripts need to read and compose with, is better in a cell of its own. Thanks also to apltang.bit for the kind words. On your two questions, this is what the...
- `S09` [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/58) | Lawliet_Chan | 2026-12-27 10:09:57 CST | Weekly Report 2026.12.27 update the invisibook paper for ACM CCS test multi-node performance of invisibook for ACM CCS paper

## 活跃话题

1. [Cais 7: a browser shooter built on CKB, in open beta until December 31](https://talk.nervos.org/t/cais-7-a-browser-shooter-built-on-ckb-in-open-beta-until-december-31/11595) | 1 条近窗帖子 | 最新活动 2026-12-28 02:37:42 CST | tags: dapp
2. [Spark Program | CKB Quantum Exposure Index: how much CKB sits behind public keys that are already on-chain](https://talk.nervos.org/t/spark-program-ckb-quantum-exposure-index-how-much-ckb-sits-behind-public-keys-that-are-already-on-chain/11453) | 2 条近窗帖子 | 最新活动 2026-12-28 01:18:13 CST | tags: In-Progress
3. [Spark Program | ckb-cycle-tools: cycle reports on pull requests, first run outside my own repositories](https://talk.nervos.org/t/spark-program-ckb-cycle-tools-cycle-reports-on-pull-requests-first-run-outside-my-own-repositories/11446) | 1 条近窗帖子 | 最新活动 2026-12-28 01:04:49 CST | tags: In-Progress
4. [Builder Story No. 02 - At First, He Just Thought It Was Cool: Tea and Quantum Purse](https://talk.nervos.org/t/builder-story-no-02-at-first-he-just-thought-it-was-cool-tea-and-quantum-purse/11594) | 2 条近窗帖子 | 最新活动 2026-12-27 21:43:49 CST | tags: Builder-Story
5. [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587) | 2 条近窗帖子 | 最新活动 2026-12-27 19:04:22 CST | tags: dapp
6. [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015) | 1 条近窗帖子 | 最新活动 2026-12-27 10:09:57 CST | tags: appchain

## 最近帖子摘录

- 2026-12-28 02:37:42 CST | LusoCryptoLabs | [Cais 7: a browser shooter built on CKB, in open beta until December 31](https://talk.nervos.org/t/cais-7-a-browser-shooter-built-on-ckb-in-open-beta-until-december-31/11595/1) | Cais 7 is a first-person shooter that runs in the browser, on a computer or a phone. There is nothing to install. The open beta is on now, on CKB testnet, and ends on Thursday...
- 2026-12-28 01:18:13 CST | ebubedev | [Spark Program | CKB Quantum Exposure Index: how much CKB sits behind public keys that are already on-chain](https://talk.nervos.org/t/spark-program-ckb-quantum-exposure-index-how-much-ckb-sits-behind-public-keys-that-are-already-on-chain/11453/7) | payment has been recieved
- 2026-12-28 01:04:49 CST | tun_tunn03 | [Spark Program | ckb-cycle-tools: cycle reports on pull requests, first run outside my own repositories](https://talk.nervos.org/t/spark-program-ckb-cycle-tools-cycle-reports-on-pull-requests-first-run-outside-my-own-repositories/11446/6) | Week 1 update (21-27 Dec) Hi xingtian and the committee, First, I confirm receipt of the first installment, 20% (61,538.4 CKB), in transaction 0x15b4cabf…2be3. I understand the...
- 2026-12-27 23:11:20 CST | xingtianchunyan | [Spark Program | CKB Quantum Exposure Index: how much CKB sits behind public keys that are already on-chain](https://talk.nervos.org/t/spark-program-ckb-quantum-exposure-index-how-much-ckb-sits-behind-public-keys-that-are-already-on-chain/11453/6) | Hi @ebubedev , The first installment (20%, 62,015.6 CKB) has been disbursed. The funding has been transferred to the project’s multi-signature wallet, multi-signature wallet...
- 2026-12-27 21:43:49 CST | yixiu.ckbfans.bit | [Builder Story No. 02 - At First, He Just Thought It Was Cool: Tea and Quantum Purse](https://talk.nervos.org/t/builder-story-no-02-at-first-he-just-thought-it-was-cool-tea-and-quantum-purse/11594/2) | English version Builder Story No. 02 · 是来自 @tea 的故事，首发于 CKBdapps： 一开始，只是觉得很酷：Tea 与 Quantum Purse（English version）。转载到这里方便大家评论交流。 在与 Tea 的交谈中，有一个回答反复出现。 “我觉得很酷。” 刚接触 CKB 时，Tea...
- 2026-12-27 21:36:23 CST | yixiu.ckbfans.bit | [Builder Story No. 02 - At First, He Just Thought It Was Cool: Tea and Quantum Purse](https://talk.nervos.org/t/builder-story-no-02-at-first-he-just-thought-it-was-cool-tea-and-quantum-purse/11594/1) | 中文版 image1600×900 116 KB Builder Story No. 02 · First published on CKBdapps: At First, He Just Thought It Was Cool: Tea and Quantum Purse . Mirrored here for discussion — Tea is...
- 2026-12-27 19:04:22 CST | LusoCryptoLabs | [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587/4) | Thank you, this is a very useful way to look at it. I agree about Spore: an asset with high value, or one that other scripts need to read and compose with, is better in a cell...
- 2026-12-27 11:47:58 CST | ArthurZhang | [Sorus: an open protocol for badges and tickets on CKB, with no CKB locked to hold them](https://talk.nervos.org/t/sorus-an-open-protocol-for-badges-and-tickets-on-ckb-with-no-ckb-locked-to-hold-them/11587/3) | Cool. Using a shared SMT-backed Cell makes a lot of sense for large-scale, low-value digital assets such as badges, tickets and game achievements. This comes at a very good...
- 2026-12-27 10:09:57 CST | Lawliet_Chan | [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/58) | Weekly Report 2026.12.27 update the invisibook paper for ACM CCS test multi-node performance of invisibook for ACM CCS paper
