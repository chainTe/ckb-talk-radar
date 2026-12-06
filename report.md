# Nervos Talk 社区简报

- 统计窗口: 2026-12-06 07:03:43 CST 到 2026-12-07 07:03:43 CST
- 生成时间: 2026-12-07 07:03:47 CST
- 话题数: 7
- 帖子数: 9
- 作者数: 8
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

今天论坛的主要动静来自 Cellula on Fiber 的主网里程碑 2：团队报告代理已在主网通过 Fiber/Nucleus 完成 HTTP 402 支付，随后讨论中有用户追问非 Nucleus 商店的接入条件。[S03, S04] 加密敏捷性讨论继续发酵，Q-Day 帖主张关注 hybrid multisig，RFC 448 则直接询问谁在构建 secp256k1 + 后量子根脚本的混合多签。[S09, S01] Spark 这边出现 ed25519-ccc 新提案，目标让 Solana、Stellar、Sui 钱包拥有原生 CKB 账户；Corven IDE 提案也在跟进报告材料。[S07, S02] 另外，Rypto 内容 campaign 和 Kaze X CKB Unitour 分别更新了最终月报与里程碑 1 报告。[S06, S08]

## 重点话题

- **Cellula on Fiber 主网里程碑 2 与外部商店接入**：团队报告代理在主网发起 HTTP 402 请求，收到 402 后通过 Nucleus 在 Fiber 上支付 1 CKB，再次请求完成流程。[S03] 有用户随后问，使用 Cellula Checkout 但自建 Fiber 节点、不在 Nucleus 内的商店今天还缺什么。[S04] 团队回复称缺的是己方路由和商店侧接收空间，seller kit 并非缺失，且 kit 已能在商店自有节点上通过 JSON-RPC 调用 fnn。[S05]
- **Q-Day 与 RFC 448 的混合多签线索**：janx 在 Q-Day 帖中认为 hybrid multisig 是值得更多关注的迁移路径，可降低用户迁移到新锁的风险，并推动 CKB 多签基础设施成熟。[S09] ebubedev 随后在 RFC 448 发帖，询问谁在构建结合 secp256k1 与后量子锁的通用多签根脚本，并提到任何 PQC lock 都是新代码、用户难以完全信任。[S01]
- **ed25519-ccc 新 Spark 提案**：Charles Mbhele（tx-cyber）提交 ed25519-ccc，定位为 CKB Infrastructure / Wallet Reach & CCC Signers。[S07] 提案目标是为 Solana、Stellar 和 Sui 钱包提供原生 CKB 账户。[S07]
- **Corven cloud-native IDE 的 Thika report 材料确认**：lestonEth 在提案帖中跟进询问，公共 Corven IDE 页面加一对一反馈总结是否已覆盖委员会 Thika report 所需。[S02] 其还问若仍有不清楚或缺失，例如活动数据的另一种拆分方式，应如何补充。[S02]
- **内容与线下活动报告更新**：Rypto 发布 CKB Content & Advocacy Campaign 第 4 月、也就是 2026 年 11 月的最终报告，称该月是 campaign 单月帖子数最高的一个月。[S06] Kaze X CKB Unitour 的里程碑 1 报告覆盖 11 月 19 日在 Machakos University 的开幕巡展，称到场人数远超计划、超过 180 名学生参加。[S08]

## 值得继续跟进

- **Cellula 非 Nucleus 商店的实际接入**：团队把缺口指向路由和商店侧接收空间。[S05] 后续要看自建 Fiber 节点的商店能否在路由与接收容量上跑通，而不只是依赖 Nucleus 租户。[S04, S05]
- **hybrid multisig 是否有人真正承建**：RFC 448 目前是在问“谁在构建”混合 secp256k1 + PQ 根脚本。[S01] Q-Day 讨论把 hybrid multisig 视为降低迁移风险的路径。[S09] 后续需观察是否出现具体实现者，以及 PQC 新代码的信任方案如何落地。[S01, S09]
- **Spark 提案的评审反馈**：Corven 方在等委员会确认 Thika report 材料是否齐全。[S02] ed25519-ccc 作为新 Spark 提案，后续评审反馈和钱包覆盖范围值得观察。[S07]

## 来源索引

- `S01` [RFC 448 (Arbitrary multisig): who is building the hybrid secp256k1 + PQ root script?](https://talk.nervos.org/t/rfc-448-arbitrary-multisig-who-is-building-the-hybrid-secp256k1-pq-root-script/11441/1) | ebubedev | 2026-12-07 03:53:42 CST | Hi all, I’m Ebube, a developer building on CKB and Fiber. @janx’s post in the Q-Day thread asks for a general multisig lock that can combine secp256k1 with post-quantum locks: Q-Day: A Worst-Case Analysis of Crypto Agility Any PQC lock is new code, and users can’t fully trust...
- `S02` [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807/36) | lestonEth | 2026-12-07 02:01:59 CST | Hi @xingtianchunyan, Just following up on my reply above. Does the public Corven IDE page, together with the one-on-one feedback summary, cover what the committee needs for the Thika report? If anything is still unclear or missing, such as a different breakdown of the activity...
- `S03` [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/29) | LusoCryptoLabs | 2026-12-06 22:08:23 CST | Milestone 2 report: checkout and the agent on mainnet The review of milestone 1 continues separately. This post is about milestone 2 only. A paid HTTP 402 request on mainnet. An agent asked a seller’s route, got 402, paid 1 CKB over Fiber through Nucleus, asked again with the...
- `S04` [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/30) | sarahdavis | 2026-12-07 00:31:05 CST | Thanks for the M2 details. One practical question: you note a mainnet agent currently pays only sellers that are also Nucleus tenants. For a shop using Cellula Checkout but running its own Fiber node outside Nucleus, what is missing today—routing, channel liquidity, or the...
- `S05` [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/31) | LusoCryptoLabs | 2026-12-07 01:13:37 CST | Routing, on our side, and room to receive, on the shop’s side. The seller kit is not what is missing. What a shop outside Nucleus can do today. The kit already runs on a shop’s own node: startOwnNodeMerchant talks to the shop’s fnn over JSON-RPC, and the money lands on that...
- `S06` [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364/12) | Rypto | 2026-12-06 21:33:34 CST | Month 4 Report — November 2026 (Final Report) Reporting Period: 1–30 November 2026 Grant: CKB Community Fund DAO — Content & Advocacy Creator: Rypto (@RyptoCrypto) Overview Month 4 closes out the CKB content grant campaign with the highest post count of any single month....
- `S07` [Spark Program | ed25519-ccc: Native CKB Accounts for Solana, Stellar and Sui Wallets](https://talk.nervos.org/t/spark-program-ed25519-ccc-native-ckb-accounts-for-solana-stellar-and-sui-wallets/11437/1) | cyber | 2026-12-06 17:52:17 CST | ed25519-ccc: Native CKB Accounts for Solana, Stellar and Sui Wallets Project: ed25519-ccc Applicant: Charles Mbhele (tx-cyber on GitHub: tx-cyber (Cyber) · GitHub ) Repository: GitHub - tx-cyber/ed25519-ccc · GitHub Category: CKB Infrastructure / Wallet Reach & CCC Signers...
- `S08` [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/33) | Dorex45 | 2026-12-06 14:36:48 CST | Milestone 1 Report: Machakos University University Tour Proposal, Kenya (Stage 1) 1. Summary Milestone 1 covered the opening tour at Machakos University, held on Thursday 19 November 2026 from 14:00 to 17:00. Turnout was far above what we planned for. More than 180 students...
- `S09` [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/12) | janx | 2026-12-06 12:30:25 CST | Great drill, and thanks for publishing the code. One migration path I think deserves more attention is hybrid multisig. It lowers the risk users take on when moving to a new lock, and it pushes CKB’s multisig infrastructure toward maturity at the same time. Any PQC lock is new...

## 活跃话题

1. [RFC 448 (Arbitrary multisig): who is building the hybrid secp256k1 + PQ root script?](https://talk.nervos.org/t/rfc-448-arbitrary-multisig-who-is-building-the-hybrid-secp256k1-pq-root-script/11441) | 1 条近窗帖子 | 最新活动 2026-12-07 03:53:42 CST
2. [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807) | 1 条近窗帖子 | 最新活动 2026-12-07 02:01:59 CST | tags: CKB, Grant, In-Progress, Spark-Program
3. [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089) | 3 条近窗帖子 | 最新活动 2026-12-07 01:13:37 CST | tags: CKB, Grant, Nervos-项目动态, dapp, fiber, lang-en, lang-zh
4. [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364) | 1 条近窗帖子 | 最新活动 2026-12-06 21:33:34 CST
5. [Spark Program | ed25519-ccc: Native CKB Accounts for Solana, Stellar and Sui Wallets](https://talk.nervos.org/t/spark-program-ed25519-ccc-native-ckb-accounts-for-solana-stellar-and-sui-wallets/11437) | 1 条近窗帖子 | 最新活动 2026-12-06 17:52:17 CST
6. [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736) | 1 条近窗帖子 | 最新活动 2026-12-06 14:36:48 CST | tags: CKB, CKB-VM, Grant, Nervos-项目动态, appchain, dapp
7. [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384) | 1 条近窗帖子 | 最新活动 2026-12-06 12:30:25 CST

## 最近帖子摘录

- 2026-12-07 03:53:42 CST | ebubedev | [RFC 448 (Arbitrary multisig): who is building the hybrid secp256k1 + PQ root script?](https://talk.nervos.org/t/rfc-448-arbitrary-multisig-who-is-building-the-hybrid-secp256k1-pq-root-script/11441/1) | Hi all, I’m Ebube, a developer building on CKB and Fiber. @janx’s post in the Q-Day thread asks for a general multisig lock that can combine secp256k1 with post-quantum locks:...
- 2026-12-07 02:01:59 CST | lestonEth | [Spark Program Proposal: Corven cloud-native IDE](https://talk.nervos.org/t/spark-program-proposal-corven-cloud-native-ide/10807/36) | Hi @xingtianchunyan, Just following up on my reply above. Does the public Corven IDE page, together with the one-on-one feedback summary, cover what the committee needs for the...
- 2026-12-07 01:13:37 CST | LusoCryptoLabs | [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/31) | Routing, on our side, and room to receive, on the shop’s side. The seller kit is not what is missing. What a shop outside Nucleus can do today. The kit already runs on a shop’s...
- 2026-12-07 00:31:05 CST | sarahdavis | [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/30) | Thanks for the M2 details. One practical question: you note a mainnet agent currently pays only sellers that are also Nucleus tenants. For a shop using Cellula Checkout but...
- 2026-12-06 22:08:23 CST | LusoCryptoLabs | [[DIS] Cellula on Fiber: a wallet, a checkout and an AI agent on a public mainnet LSP](https://talk.nervos.org/t/dis-cellula-on-fiber-a-wallet-a-checkout-and-an-ai-agent-on-a-public-mainnet-lsp/11089/29) | Milestone 2 report: checkout and the agent on mainnet The review of milestone 1 continues separately. This post is about milestone 2 only. A paid HTTP 402 request on mainnet. An...
- 2026-12-06 21:33:34 CST | Rypto | [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364/12) | Month 4 Report — November 2026 (Final Report) Reporting Period: 1–30 November 2026 Grant: CKB Community Fund DAO — Content & Advocacy Creator: Rypto (@RyptoCrypto) Overview...
- 2026-12-06 17:52:17 CST | cyber | [Spark Program | ed25519-ccc: Native CKB Accounts for Solana, Stellar and Sui Wallets](https://talk.nervos.org/t/spark-program-ed25519-ccc-native-ckb-accounts-for-solana-stellar-and-sui-wallets/11437/1) | ed25519-ccc: Native CKB Accounts for Solana, Stellar and Sui Wallets Project: ed25519-ccc Applicant: Charles Mbhele (tx-cyber on GitHub: tx-cyber (Cyber) · GitHub ) Repository:...
- 2026-12-06 14:36:48 CST | Dorex45 | [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/33) | Milestone 1 Report: Machakos University University Tour Proposal, Kenya (Stage 1) 1. Summary Milestone 1 covered the opening tour at Machakos University, held on Thursday 19...
- 2026-12-06 12:30:25 CST | janx | [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/12) | Great drill, and thanks for publishing the code. One migration path I think deserves more attention is hybrid multisig. It lowers the risk users take on when moving to a new...
