# Nervos Talk 社区简报

- 统计窗口: 2026-12-10 16:19:14 CST 到 2026-12-11 16:19:14 CST
- 生成时间: 2026-12-11 16:19:20 CST
- 话题数: 9
- 帖子数: 17
- 作者数: 14
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

过去 24 小时，论坛主要动静集中在抗量子实践、节点收入层进展和 DAO 自动化提案讨论上 [S01, S02, S09, S14]。抗量子方向同时出现了 devnet 上手体验帖和 CKB 抗量子调查帖 [S02, S14]；CSR 发起人则报告启动 41 天仍只有一个节点排名在线 [S01]。此外，Shared State 被重新提起 [S04]，Spark 的 TalkDID 与 CellCat 有进展 [S03, S15, S17]，CKBadger 和 QuotaCell 也有开发更新 [S06, S07]。

## 重点话题

- 抗量子实践开箱：RetricSu 在 offckb 0.5.1 上 bundle 了 CKB 主网抗量子 lock SPHINCS+，配合插件可在本地 devnet 把 CKB 打进抗量子地址再用 SPHINCS+ 签名花出 [S02]；同日还有 Post Quantum Survey on CKB，指出 Shor 算法可攻破 RSA、ECC、BLS12-381 等，现有区块链仍依赖相关密码算法 [S14]。
- 节点收入层进展缓慢：CSR 发起人称 CSR 启动第 41 天，仍只有一个节点排名且在线 [S01]；其引用的 CKB Node Probe 看到 667 个 CKB 节点在线，并称项目只需要网络 3% 的 20 个节点 [S01]。
- Shared State 再讨论：xxuejie 重发 2025 年内部文章，称 UTXO 本身没有问题，但 CKB 在足够强 VM 下实现 UTXO 的方式有不少 quirks [S04]；hao_zhang 在回复中称“这是AI的回复” [S05]。
- DAO 补偿自动化提案有分歧：CKAutomata 提案用自动化循环处理 Nervos DAO 补偿提取与再存入，目前作者在 testnet 运行两个 executor，并计划发布自托管工具和运营指南 [S09, S11]；有回复认可“CKB 脚本执行规则、执行器负责时机与提交”的分离 [S10]；Fai 则质疑 DAO 优化并非社区核心痛点，imjiuyi 表示完全认同 [S12, S13]。
- Spark 与生态小更新：Spark Program 回复 TalkDID 称连接 did:ckb 与 Nervos Talk 是有价值方向 [S03]；CellCat 首期 20%、129,032 CKB 已打款到项目多签钱包，申请人确认收到并称下周二更新 [S15, S16]，且已发布公测地址 cellcat.xyz [S17]；CKBadger 的 DevRel 部署更新到 v1.0.1 [S06]；QuotaCell 讨论并发 pledge 会争抢 campaign cell、RBF 以及重建支付时共享额度变更 [S07, S08]。

## 值得继续跟进

- CSR 能否从当前仅 1 个排名在线节点增长到 20 个节点目标，以及这 20 个节点（网络 3%）的参与能否真正形成收入层 [S01]。
- CKAutomata 的自托管工具和运营指南是否落地，以及社区对 Nervos DAO 补偿自动化是否值得投入的分歧会不会影响提案推进 [S09, S11, S12, S13]。
- 抗量子 devnet 体验的后续反馈，以及 Post Quantum Survey 是否会引出更具体的 CKB 抗量子讨论或方案 [S02, S14]。

## 来源索引

- `S01` [A Revenue Layer for CKB Nodes](https://talk.nervos.org/t/a-revenue-layer-for-ckb-nodes/10734/34) | psawyerberlin | 2026-12-11 15:27:38 CST | Day 41 since CSR launched, and still only one node ranked and online. 1132×521 47.8 KB CKB Node Probe sees 667 CKB nodes online. Screenshot 2026-12-11 0758221302×728 130 KB The project needs only 20 of you, 3% of the network. Here’s the win-win once we reach 20 nodes spread...
- `S02` [在 devnet 上体验抗量子 lock](https://talk.nervos.org/t/devnet-lock/11457/1) | RetricSu | 2026-12-11 14:43:40 CST | 抗量子最近很热，大家都在关注。CKB 上已经有了比较多的实践，那么用起来到底是什么样子的，我自己也很好奇，因此我在最新的 offckb 0.5.1 上 bundle 了 CKB 主网上的抗量子lock SPHINCS+，配合 offckb 的一个插件，现在可以在本地 devnet 上实际体验一下：把 CKB 打进抗量子地址，再用 SPHINCS+ 签名花出去。 准备 Linux x86_64，或 Apple 芯片的 Mac（macOS arm64） Node 22 或更高 1. 安装 offckb 0.5.1 npm install -g...
- `S03` [Spark Program | TalkDID — Bind did:ckb to Nervos Talk](https://talk.nervos.org/t/spark-program-talkdid-bind-did-ckb-to-nervos-talk/11206/9) | xingtianchunyan | 2026-12-11 12:24:21 CST | Hi @PANAGOT , Thank you for your interest in the Spark Program and for submitting a proposal. We see the potential value of connecting did:ckb with Nervos Talk, and agree that bringing CKB’s DID infrastructure to an existing community platform is a worthwhile direction to...
- `S04` [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/1) | xxuejie | 2026-12-11 07:42:17 CST | This is a post I wrote and shared internally in 2025, huge thanks to @matt_ckb for digging it out. In 2026 now, I firmly believe this: there is nothing inherently wrong with UTXOs. But the way CKB implements UTXOs in the presence of a powerful enough VM, has enough quirks. I’m...
- `S05` [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/2) | hao_zhang | 2026-12-11 10:33:47 CST | 这是AI的回复1260×1460 219 KB
- `S06` [CKBadger: a local-first CKB-native explorer, and a vibe-coding experiment](https://talk.nervos.org/t/ckbadger-a-local-first-ckb-native-explorer-and-a-vibe-coding-experiment/10276/17) | Hanssen | 2026-12-11 07:43:42 CST | DevRel 部署的 CKBadger 也已经更新到了 v1.0.1，Happy badgering！
- `S07` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/3) | Ayoub_Lesfer | 2026-12-11 01:41:04 CST | Following up on a chat with Ticoworld, since section 6 is the same problem I ran into on CrowdCell. Every pledge spends and recreates the campaign cell, so two backers pledging at once race for it, pretty much like two spenders paying from one Pocket. The node refuses the...
- `S08` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/4) | Ticoworld | 2026-12-11 05:03:40 CST | Thanks for sharing this, Ayoub. The RBF case is particularly useful. We’ll also need to account for changes to the remaining shared allowance when rebuilding a payment. I’ll take a closer look at your implementation. Appreciate you sharing the code too.
- `S09` [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/1) | Hallab | 2026-12-10 18:09:14 CST | Context Nervos DAO depositors who want to collect their accrued compensation while keeping their original amount deposited must plan a withdrawal, wait for it to mature, and return to claim it and re-deposit. CKAutomata’s DAO Harvest automates that cycle on CKB testnet. It...
- `S10` [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/2) | Code3ks | 2026-12-10 18:40:14 CST | I like the direction of this proposal, especially the separation between transaction execution and control over users’ funds. Having CKB scripts enforce the rules while executors handle the timing and submission is a sensible approach to automation. One thing I’d be interested...
- `S11` [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/3) | Hallab | 2026-12-10 20:28:39 CST | Thanks for reading. Right now, I run both testnet executors. The plan is to publish self-hosting tools and an operator guide so independent operators can discover eligible jobs directly on CKB and earn the posted reward when their transaction succeeds. For operators to stick...
- `S12` [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/4) | Fai | 2026-12-11 01:42:12 CST | Nervos DAO本来是用来解决CKB经济学问题的，现在反倒搞得像是官方留下的一个Bug一样。从早期的 dCKB、NexisDAO 到后来的 iCKB，前前后后一堆项目都在围着它折腾。从前面这些项目来看其实已经证明了，这根本不是社区核心痛点，存在DAO与不存DAO的，本来就是两类完全不同的人群，真想长期拿币的人根本不在乎多点一两次，不想锁仓的人也不会因为优化了提款流程就跑来存。 感觉没必要在这方面花费太大时间与精力。...
- `S13` [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/5) | imjiuyi | 2026-12-11 02:46:07 CST | 完全认同。
- `S14` [Post Quantum Survey on CKB](https://talk.nervos.org/t/post-quantum-survey-on-ckb/11455/1) | xjd | 2026-12-10 22:03:19 CST | Post Quantum Survey on CKB Quantum computers threaten cryptographic algorithms, most critically through Shor’s algorithm. Shor’s algorithm can efficiently break schemes such as RSA, ECC, BLS12-381, etc. Yet today’s blockchains, including Bitcoin, Ethereum, and CKB, all rely on...
- `S15` [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/16) | xingtianchunyan | 2026-12-10 19:52:39 CST | Hi @cool007zqw, The first installment (20%, 129,032 CKB) has been disbursed. The funding has been transferred to the project’s multi-signature wallet, multi-signature wallet address :...
- `S16` [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/17) | cool007zqw | 2026-12-10 20:05:49 CST | Hi Xingtian, I have received the transfer of the first installment. Thank you. I’ll deliver as planned and update next Tuesday.
- `S17` [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/18) | cool007zqw | 2026-12-10 21:26:22 CST | 公测地址 Beta Test： cellcat.xyz 暖暖猫舍 · CellCat 欢迎大家来玩

## 活跃话题

1. [A Revenue Layer for CKB Nodes](https://talk.nervos.org/t/a-revenue-layer-for-ckb-nodes/10734) | 1 条近窗帖子 | 最新活动 2026-12-11 15:27:38 CST | tags: CKB, CKB-VM
2. [在 devnet 上体验抗量子 lock](https://talk.nervos.org/t/devnet-lock/11457) | 1 条近窗帖子 | 最新活动 2026-12-11 14:43:40 CST | tags: CKB
3. [Spark Program | TalkDID — Bind did:ckb to Nervos Talk](https://talk.nervos.org/t/spark-program-talkdid-bind-did-ckb-to-nervos-talk/11206) | 1 条近窗帖子 | 最新活动 2026-12-11 12:24:21 CST | tags: Rejection, Spark-Program
4. [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456) | 2 条近窗帖子 | 最新活动 2026-12-11 10:33:47 CST
5. [CKBadger: a local-first CKB-native explorer, and a vibe-coding experiment](https://talk.nervos.org/t/ckbadger-a-local-first-ckb-native-explorer-and-a-vibe-coding-experiment/10276) | 1 条近窗帖子 | 最新活动 2026-12-11 07:43:42 CST | tags: app, lang-en
6. [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447) | 2 条近窗帖子 | 最新活动 2026-12-11 05:03:40 CST | tags: CKB, Grant, dapp, lang-en
7. [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454) | 5 条近窗帖子 | 最新活动 2026-12-11 02:46:07 CST
8. [Post Quantum Survey on CKB](https://talk.nervos.org/t/post-quantum-survey-on-ckb/11455) | 1 条近窗帖子 | 最新活动 2026-12-10 22:03:19 CST | tags: CKB-VM
9. [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308) | 3 条近窗帖子 | 最新活动 2026-12-10 21:26:22 CST | tags: In-Progress, Spark-Program

## 最近帖子摘录

- 2026-12-11 15:27:38 CST | psawyerberlin | [A Revenue Layer for CKB Nodes](https://talk.nervos.org/t/a-revenue-layer-for-ckb-nodes/10734/34) | Day 41 since CSR launched, and still only one node ranked and online. 1132×521 47.8 KB CKB Node Probe sees 667 CKB nodes online. Screenshot 2026-12-11 0758221302×728 130 KB The...
- 2026-12-11 14:43:40 CST | RetricSu | [在 devnet 上体验抗量子 lock](https://talk.nervos.org/t/devnet-lock/11457/1) | 抗量子最近很热，大家都在关注。CKB 上已经有了比较多的实践，那么用起来到底是什么样子的，我自己也很好奇，因此我在最新的 offckb 0.5.1 上 bundle 了 CKB 主网上的抗量子lock SPHINCS+，配合 offckb 的一个插件，现在可以在本地 devnet 上实际体验一下：把 CKB 打进抗量子地址，再用 SPHINCS+...
- 2026-12-11 12:24:21 CST | xingtianchunyan | [Spark Program | TalkDID — Bind did:ckb to Nervos Talk](https://talk.nervos.org/t/spark-program-talkdid-bind-did-ckb-to-nervos-talk/11206/9) | Hi @PANAGOT , Thank you for your interest in the Spark Program and for submitting a proposal. We see the potential value of connecting did:ckb with Nervos Talk, and agree that...
- 2026-12-11 10:33:47 CST | hao_zhang | [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/2) | 这是AI的回复1260×1460 219 KB
- 2026-12-11 07:43:42 CST | Hanssen | [CKBadger: a local-first CKB-native explorer, and a vibe-coding experiment](https://talk.nervos.org/t/ckbadger-a-local-first-ckb-native-explorer-and-a-vibe-coding-experiment/10276/17) | DevRel 部署的 CKBadger 也已经更新到了 v1.0.1，Happy badgering！
- 2026-12-11 07:42:17 CST | xxuejie | [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/1) | This is a post I wrote and shared internally in 2025, huge thanks to @matt_ckb for digging it out. In 2026 now, I firmly believe this: there is nothing inherently wrong with...
- 2026-12-11 05:03:40 CST | Ticoworld | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/4) | Thanks for sharing this, Ayoub. The RBF case is particularly useful. We’ll also need to account for changes to the remaining shared allowance when rebuilding a payment. I’ll...
- 2026-12-11 02:46:07 CST | imjiuyi | [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/5) | 完全认同。
- 2026-12-11 01:42:12 CST | Fai | [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/4) | Nervos DAO本来是用来解决CKB经济学问题的，现在反倒搞得像是官方留下的一个Bug一样。从早期的 dCKB、NexisDAO 到后来的...
- 2026-12-11 01:41:04 CST | Ayoub_Lesfer | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/3) | Following up on a chat with Ticoworld, since section 6 is the same problem I ran into on CrowdCell. Every pledge spends and recreates the campaign cell, so two backers pledging...
- 2026-12-10 22:03:19 CST | xjd | [Post Quantum Survey on CKB](https://talk.nervos.org/t/post-quantum-survey-on-ckb/11455/1) | Post Quantum Survey on CKB Quantum computers threaten cryptographic algorithms, most critically through Shor’s algorithm. Shor’s algorithm can efficiently break schemes such as...
- 2026-12-10 21:26:22 CST | cool007zqw | [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/18) | 公测地址 Beta Test： cellcat.xyz 暖暖猫舍 · CellCat 欢迎大家来玩
- 2026-12-10 20:28:39 CST | Hallab | [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/3) | Thanks for reading. Right now, I run both testnet executors. The plan is to publish self-hosting tools and an operator guide so independent operators can discover eligible jobs...
- 2026-12-10 20:05:49 CST | cool007zqw | [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/17) | Hi Xingtian, I have received the transfer of the first installment. Thank you. I’ll deliver as planned and update next Tuesday.
- 2026-12-10 19:52:39 CST | xingtianchunyan | [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/16) | Hi @cool007zqw, The first installment (20%, 129,032 CKB) has been disbursed. The funding has been transferred to the project’s multi-signature wallet, multi-signature wallet...
- 2026-12-10 18:40:14 CST | Code3ks | [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/2) | I like the direction of this proposal, especially the separation between transaction execution and control over users’ funds. Having CKB scripts enforce the rules while...
- 2026-12-10 18:09:14 CST | Hallab | [[DIS] CKAutomata: Automated Nervos DAO Compensation Harvesting](https://talk.nervos.org/t/dis-ckautomata-automated-nervos-dao-compensation-harvesting/11454/1) | Context Nervos DAO depositors who want to collect their accrued compensation while keeping their original amount deposited must plan a withdrawal, wait for it to mature, and...
