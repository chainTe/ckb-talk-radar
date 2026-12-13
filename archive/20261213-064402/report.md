# Nervos Talk 社区简报

- 统计窗口: 2026-12-12 14:44:02 CST 到 2026-12-13 14:44:02 CST
- 生成时间: 2026-12-13 14:44:05 CST
- 话题数: 5
- 帖子数: 13
- 作者数: 9
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

今天论坛最集中的讨论是 Fiber 非托管移动钱包 RFC，围绕轻客户端同步门槛、测试网准备金和 hosted LSP 经验继续细化。[S01, S02, S03, S04] 同时，Shared State、QuotaCell 和 Spark FiberContinuity 等提案都有新回复，Kaze X CKB Unitour 提案下则出现付款进度询问。[S05, S06, S09, S10, S11, S12, S13, S07, S08] 整体上，今天更像是在研提案的反馈和推进日，而非集中发布新内容。[S01, S05, S09, S13]

## 重点话题

- Fiber 非托管移动钱包 RFC：ebubedev 认为钱包应等链头和所有被监视脚本同步完成后再开放发送、开通道等正常操作，而不只看 `get_tip_header`。[S01] LusoCryptoLabs 分享自十月在测试网运行 fiber#1623 hosted LSP、签名放在钱包里的经验。[S02] 讨论中还确认测试网 100 CKB reserve 由钱包自己的 CKB 在开通道充值中支出，尚未尝试让 LSP 承担。[S03, S04]

- Shared State：ArthurZhang 说自己在做 L2 设计时也考虑同一问题，并提出把共享 Cell 的持久身份与当前 OutPoint 分离，让用户可提前授权状态转换。[S05] Ayoub_Lesfer 以 CrowdCell 为例指出，并发 pledge 会导致后一个用户等待前一个 commit、重建和签名。[S06]

- QuotaCell：ArthurZhang 认可 10,000 CKB 示例，认为给 bot 限额不必让等额 CKB 闲置，并想探索与 Morph 的链下模型。[S09] RikoKurnia 称该方案通过 Pockets 在 CKB 上给团队和应用受控支出权限，初始版本已在 Pudge 上线。[S10] Ticoworld 回应称可把部分共享预算分配到 channel，避免频繁支付干扰其他 spender，并关注未用 channel 资金如何回流 Pocket。[S11]

- Kaze X CKB Unitour 付款：有回复称周一应该发送转账、2 分钟就能到账。[S07] Barsil_Nzola 表示这是 milestone one 付款请求，仍在等团队消息。[S08]

- Spark FiberContinuity：Dangbaty2004 表示已处理 Spark Program Committee 的两项 outstanding recommendations，并在主帖更新完整修订提案。[S13]

## 值得继续跟进

- Fiber 钱包的同步门槛和离线体验：讨论强调要等链头与被监视脚本都同步，且 #1623 被认为让离线接收和备份更干净，后续看这些设计如何落地。[S01, S03]

- 测试网 100 CKB reserve 的成本归属：目前由钱包自己的 CKB 在开通道充值中支出，尚未尝试 LSP 覆盖，后续可观察是否会调整承担方式。[S03, S04]

- 共享状态与 QuotaCell 的并发和资金回流：Shared State 关注并发 pledge 排队，QuotaCell 关注 channel 未用资金如何回到 Pocket，后续看这些设计是否缓解并发冲突和资金调度问题。[S05, S06, S11]

## 来源索引

- `S01` [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/3) | ebubedev | 2026-12-12 17:29:57 CST | Good catch—yes, the wallet should gate normal channel operations (sends, new opens, etc.) until both chain headers and all watched scripts have caught up, not just get_tip_header. Because SyncProtocol and FilterProtocol progress independently in ckb-light-client, the recovery...
- `S02` [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/4) | LusoCryptoLabs | 2026-12-13 03:00:43 CST | Hi Ebube, nice to see someone else working on this. We’ve been running the hosted LSP from fiber#1623 on testnet since October, with the signing done in the wallet, so a few of your questions overlap with things we’ve seen. On the phone being offline: with a hosted LSP the...
- `S03` [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/5) | ebubedev | 2026-12-13 07:14:59 CST | Appreciate you sharing this, especially confirming the 100 CKB reserve on testnet. I’d only seen it in network.rs, so good to know it actually hits in practice. Yeah, #1623 definitely makes offline receives and backups way cleaner. I’m mostly trying to see how far we can push...
- `S04` [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/6) | LusoCryptoLabs | 2026-12-13 07:42:11 CST | Yes, on testnet the wallet funds it on-chain first. The reserve comes out of the same top-up that opens the channel, from the wallet’s own CKB. We haven’t tried having the LSP cover it.
- `S05` [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/3) | ArthurZhang | 2026-12-12 22:55:00 CST | I was thinking about the very same problem while working on an L2 design, and also looked at how Sui handles shared objects. I wonder if we could separate the persistent identity of a shared Cell from its current OutPoint, allowing users to authorise state transitions before...
- `S06` [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/4) | Ayoub_Lesfer | 2026-12-13 01:23:46 CST | I’d have a use for this on CrowdCell. Every pledge spends and recreates the campaign cell, so when two people pledge at once the second one has to wait for the first to commit, rebuild and sign again. The campaign cell itself doesn’t need a signature, but the backer’s...
- `S07` [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/38) | Tact_To | 2026-12-12 21:57:12 CST | 好的，周一应该发送转账2分钟就可以到账哈，谢谢配合
- `S08` [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/39) | Barsil_Nzola | 2026-12-13 00:26:55 CST | @zz_tovarishch mentioned it was milestone one payment request, we are still waiting to hear from the team.
- `S09` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/5) | ArthurZhang | 2026-12-12 15:11:54 CST | I like the 10,000 CKB example. Giving a bot permission to spend up to 3,000 CKB doesn’t mean you have to leave 3,000 CKB sitting idle in its wallet. I think that is quite useful in practice. Longer term, I’d be curious to explore an off-chain model with Morph. Say the bot pays...
- `S10` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/6) | RikoKurnia | 2026-12-12 15:17:44 CST | Really solid proposal @Ticoworld! Giving teams and apps controlled spending permissions directly on CKB through Pockets solves a very real treasury pain point, and it’s great to see an initial version already live on Pudge. The scope and timeline look super clear and...
- `S11` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/7) | Ticoworld | 2026-12-12 15:44:10 CST | Thanks, @ArthurZhang. I particularly like the idea of allocating part of the shared budget to a channel so frequent payments don’t interfere with other spenders. It would be interesting to explore how unused channel funds could return to the Pocket and how that would affect...
- `S12` [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/8) | Ticoworld | 2026-12-12 15:44:37 CST | Really appreciate the support, Riko. I’m looking forward to making QuotaCell easier for other builders to use in their own applications too.
- `S13` [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396/5) | Dangbaty2004 | 2026-12-12 15:07:37 CST | Hi @xingtianchunyan, Thank you and the Spark Program Committee for the constructive feedback. I have addressed both outstanding recommendations: 1. Complete proposal in the main post The original forum post has been updated with the complete revised proposal, including the...

## 活跃话题

1. [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460) | 4 条近窗帖子 | 最新活动 2026-12-13 07:42:11 CST | tags: CKB, fiber
2. [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456) | 2 条近窗帖子 | 最新活动 2026-12-13 01:23:46 CST
3. [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736) | 2 条近窗帖子 | 最新活动 2026-12-13 00:26:55 CST | tags: CKB, CKB-VM, Grant, Nervos-项目动态, appchain, dapp
4. [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447) | 4 条近窗帖子 | 最新活动 2026-12-12 15:44:37 CST | tags: CKB, Grant, dapp, lang-en
5. [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396) | 1 条近窗帖子 | 最新活动 2026-12-12 15:07:37 CST | tags: Pending

## 最近帖子摘录

- 2026-12-13 07:42:11 CST | LusoCryptoLabs | [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/6) | Yes, on testnet the wallet funds it on-chain first. The reserve comes out of the same top-up that opens the channel, from the wallet’s own CKB. We haven’t tried having the LSP...
- 2026-12-13 07:14:59 CST | ebubedev | [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/5) | Appreciate you sharing this, especially confirming the 100 CKB reserve on testnet. I’d only seen it in network.rs, so good to know it actually hits in practice. Yeah, #1623...
- 2026-12-13 03:00:43 CST | LusoCryptoLabs | [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/4) | Hi Ebube, nice to see someone else working on this. We’ve been running the hosted LSP from fiber#1623 on testnet since October, with the signing done in the wallet, so a few of...
- 2026-12-13 01:23:46 CST | Ayoub_Lesfer | [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/4) | I’d have a use for this on CrowdCell. Every pledge spends and recreates the campaign cell, so when two people pledge at once the second one has to wait for the first to commit,...
- 2026-12-13 00:26:55 CST | Barsil_Nzola | [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/39) | @zz_tovarishch mentioned it was milestone one payment request, we are still waiting to hear from the team.
- 2026-12-12 22:55:00 CST | ArthurZhang | [Revisiting Shared State](https://talk.nervos.org/t/revisiting-shared-state/11456/3) | I was thinking about the very same problem while working on an L2 design, and also looked at how Sui handles shared objects. I wonder if we could separate the persistent...
- 2026-12-12 21:57:12 CST | Tact_To | [[DIS] Kaze X CKB Unitour Continuation Proposal](https://talk.nervos.org/t/dis-kaze-x-ckb-unitour-continuation-proposal/10736/38) | 好的，周一应该发送转账2分钟就可以到账哈，谢谢配合
- 2026-12-12 17:29:57 CST | ebubedev | [RFC / Feedback: Non-custodial Fiber mobile wallet (on-device `fnn` + embedded CKB light client) & Studio LSP](https://talk.nervos.org/t/rfc-feedback-non-custodial-fiber-mobile-wallet-on-device-fnn-embedded-ckb-light-client-studio-lsp/11460/3) | Good catch—yes, the wallet should gate normal channel operations (sends, new opens, etc.) until both chain headers and all watched scripts have caught up, not just...
- 2026-12-12 15:44:37 CST | Ticoworld | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/8) | Really appreciate the support, Riko. I’m looking forward to making QuotaCell easier for other builders to use in their own applications too.
- 2026-12-12 15:44:10 CST | Ticoworld | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/7) | Thanks, @ArthurZhang. I particularly like the idea of allocating part of the shared budget to a channel so frequent payments don’t interfere with other spenders. It would be...
- 2026-12-12 15:17:44 CST | RikoKurnia | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/6) | Really solid proposal @Ticoworld! Giving teams and apps controlled spending permissions directly on CKB through Pockets solves a very real treasury pain point, and it’s great to...
- 2026-12-12 15:11:54 CST | ArthurZhang | [[DIS] QuotaCell: Shared Spending Accounts for Teams and Applications on CKB](https://talk.nervos.org/t/dis-quotacell-shared-spending-accounts-for-teams-and-applications-on-ckb/11447/5) | I like the 10,000 CKB example. Giving a bot permission to spend up to 3,000 CKB doesn’t mean you have to leave 3,000 CKB sitting idle in its wallet. I think that is quite useful...
- 2026-12-12 15:07:37 CST | Dangbaty2004 | [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396/5) | Hi @xingtianchunyan, Thank you and the Spark Program Committee for the constructive feedback. I have addressed both outstanding recommendations: 1. Complete proposal in the main...
