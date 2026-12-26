# Nervos Talk 社区简报

- 统计窗口: 2026-12-26 04:38:05 CST 到 2026-12-27 04:38:05 CST
- 生成时间: 2026-12-27 04:38:09 CST
- 话题数: 6
- 帖子数: 8
- 作者数: 8
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

今天 Nervos Talk 的主角仍是 Spark Program 的项目进展：ShareCut、FiberContinuity、MeterNet 三个项目在同一天更新了各自的里程碑[S01, S07, S08]。同时，关于 DAO 资助是否该暂停复盘的讨论继续延伸，有成员提出要全面调研生态项目，也有人给出追踪生态项目的工具入口[S03, S04]。技术讨论方面，Owl Pilot/Paymaster 的会话权限边界和链上强制执行成为焦点[S05, S06]；另有社区成员发布了一个基于 CKB 的 A2A（Agent-to-Agent）自主接单与内容确权市场构想，供参考实现[S02]。

## 重点话题

- Spark Program 三个项目同日更新：ShareCut 宣布第 1 周完成，并称原计划第 2–3 周的支付相关大部分工作也已完成，代码都在仓库中[S01]；FiberContinuity 发布第 2 周进展，重点是让设备配对在真实条件下更可靠，并已开始第 3 周工作[S07]；MeterNet 表示已收到最后一期款项并感谢委员会评审，同时承认让真实用户来试用比预期更难，认为这一反馈是合理的[S08]。
- DAO 资助复盘的讨论从“要不要复盘”转向生态支持：9527 认为有必要全面调研生态项目开发者面临的问题，并建议成立社区组织，在推广、资金等层面帮助项目成长[S03]；zz_tovarishch 则列出 CKBdapps、CKB Pulse、Nervos Lens 等可以追踪生态项目及其开发情况的地方[S04]。
- Owl Pilot/Paymaster 讨论聚焦安全边界：Ayoub_Lesfer 说明测试网上已有基于 ckb-session-kit 的可选会话，可在 pledge 竞争失败时自动重建并重新签名、无需弹窗，但它无法限制资金流向，只能按交易设上限[S05]；Birdmannn 回应称这正是计划中的链上强制执行要补的安全缺口，方向是 authority cell 承诺用户批准的规则和 validator，Pilot 的 lock 要求链上验证[S06]。
- 新提案方面，Thinker 提出基于 CKB 的 A2A 自主接单与内容确权市场构想，出发点是对未来个人智能体“最懂主人但不全能”这一能力割裂的观察[S02]。

## 值得继续跟进

- DAO 资助复盘讨论已延伸到生态调研和社区支持组织，后续是否会形成具体提案或实际行动值得观察[S03, S04]。
- Owl Pilot 的会话“能自动签名但限不住资金流向”问题，下一步要看链上强制执行方案在 Nervos Catalyst 讨论中的推进情况[S05, S06]。
- Spark Program 各项目进入不同交付阶段，MeterNet 的用户验证难题以及 ShareCut、FiberContinuity 的后续里程碑节奏值得继续关注[S01, S07, S08]。

## 来源索引

- `S01` [Spark Program | ShareCut: referral payouts for small shops over Fiber (testnet)](https://talk.nervos.org/t/spark-program-sharecut-referral-payouts-for-small-shops-over-fiber-testnet/11218/15) | abdul | 2026-12-27 02:44:35 CST | Week 1 update: ShareCut (19–26 Dec) Hi @xingtianchunyan, Week 1 is done, and I’ve also finished most of the payout work planned for weeks 2–3. Everything is in the repo: GitHub - Olagold-hackxx/sharecut: Referral payouts for small shops over CKB Fiber (testnet). Spark Program...
- `S02` [【周末随想】基于CKB的 A2A（Agent-to-Agent）自主接单与内容确权市场（供参考实现）](https://talk.nervos.org/t/ckb-a2a-agent-to-agent/11593/1) | Thinker | 2026-12-27 00:50:24 CST | 周末在使用 AI 时突发了这个想法，和AI简单聊了几轮后梳理出了下面这套方案： 一、 背景与核心需求 2026 年，各大厂商都在加速推进垂直领域的智能体（xAI 的 Grok Bot、Google 的 Gemini Agent/Minis、Meta 的 Muse、OpenAI 的 Bots 等）。未来每个人手里都会有一个或多个最懂自己的个人智能体助手，沉淀了主人的偏好、习惯与上下文。 在这个趋势下，行业里存在两个非常显著的结构性痛点： “最懂主人”但“并不全能”的能力割裂 不同用户使用的主力 Agent...
- `S03` [DAO资助是否需暂停复盘下？](https://talk.nervos.org/t/dao/11476/25) | 9527 | 2026-12-26 22:12:15 CST | 另外，我认为很有必要对生态项目进行全面的调研，主要是项目开发者面临的问题，以及社区在什么层面可以提供协助？很有必要成立一个帮助项目成长的社区组织，不单单依靠官方的团队。如项目面临的推广问题–可以通过社区成员自发宣传；资金问题–好的项目，社区某些成员可能有意愿出资换取一些股权，或者在熊市期间通过众筹解决项目维护费用等。
- `S04` [DAO资助是否需暂停复盘下？](https://talk.nervos.org/t/dao/11476/26) | zz_tovarishch | 2026-12-27 00:16:06 CST | 9527: 很有必要对生态项目进行全面的调研 几个可以追踪生态项目的地方 供大家参考 @yixiu.ckbfans.bit 等开发维护的Explore · CKBdapps 可以分门别类的查看项目 image2418×1646 353 KB @T_Silva 等开发维护的 CKB Pulse · Last 30 days 可以查看各项目的开发情况汇总 image1898×1640 286 KB @JackyLHH 开发维护的 Nervos Lens 除了集成了 CKB Pulse的数据，还接入了Nervos...
- `S05` [Owl Pilot and Owl Paymaster: Passkey based wallet ckb session handling, scoped transitions and sponsored fees](https://talk.nervos.org/t/owl-pilot-and-owl-paymaster-passkey-based-wallet-ckb-session-handling-scoped-transitions-and-sponsored-fees/11554/8) | Ayoub_Lesfer | 2026-12-26 18:55:55 CST | Thanks, that answers it. I should’ve said we already have an opt-in session on testnet, built on ckb-session-kit, so a pledge that loses the race gets rebuilt and signed again without a popup. What it can’t do is limit where the money goes. There’s a cap per transaction, but a...
- `S06` [Owl Pilot and Owl Paymaster: Passkey based wallet ckb session handling, scoped transitions and sponsored fees](https://talk.nervos.org/t/owl-pilot-and-owl-paymaster-passkey-based-wallet-ckb-session-handling-scoped-transitions-and-sponsored-fees/11554/9) | Birdmannn | 2026-12-26 21:42:04 CST | Yes that’s exactly the security gap the planned on-chain enforcement is intended to address. I’ve put forth that direction in the nervos catalyst discussion that the authority cell commits to the user-approved rules and validator, and Pilot’s lock requires on-chain validation...
- `S07` [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396/12) | Dangbaty2004 | 2026-12-26 17:26:59 CST | FiberContinuity — Week 2 Progress Update (December 26, 2026) Hi @xingtianchunyan and the Spark Program Committee, Thank you for following the project. Since my v1.4.0 update, I have focused on making device pairing dependable in real conditions, and I have started the Week 3...
- `S08` [Spark Program | MeterNet: Pay-per-MB Wi-Fi Hotspots Metered by Fiber Payments](https://talk.nervos.org/t/spark-program-meternet-pay-per-mb-wi-fi-hotspots-metered-by-fiber-payments/11041/26) | Timilehin_Olowu | 2026-12-26 09:39:15 CST | Hi @xingtianchunyan and the Spark Program Committee, I’ve received the final installment. Thank you very much. Thank you for the careful, fair review and for recognising the technical work. The feedback on user validation is fair: getting real people to try MeterNet was harder...

## 活跃话题

1. [Spark Program | ShareCut: referral payouts for small shops over Fiber (testnet)](https://talk.nervos.org/t/spark-program-sharecut-referral-payouts-for-small-shops-over-fiber-testnet/11218) | 1 条近窗帖子 | 最新活动 2026-12-27 02:44:35 CST | tags: In-Progress
2. [【周末随想】基于CKB的 A2A（Agent-to-Agent）自主接单与内容确权市场（供参考实现）](https://talk.nervos.org/t/ckb-a2a-agent-to-agent/11593) | 1 条近窗帖子 | 最新活动 2026-12-27 00:50:24 CST
3. [DAO资助是否需暂停复盘下？](https://talk.nervos.org/t/dao/11476) | 2 条近窗帖子 | 最新活动 2026-12-27 00:16:06 CST
4. [Owl Pilot and Owl Paymaster: Passkey based wallet ckb session handling, scoped transitions and sponsored fees](https://talk.nervos.org/t/owl-pilot-and-owl-paymaster-passkey-based-wallet-ckb-session-handling-scoped-transitions-and-sponsored-fees/11554) | 2 条近窗帖子 | 最新活动 2026-12-26 21:42:04 CST
5. [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396) | 1 条近窗帖子 | 最新活动 2026-12-26 17:26:59 CST | tags: In-Progress
6. [Spark Program | MeterNet: Pay-per-MB Wi-Fi Hotspots Metered by Fiber Payments](https://talk.nervos.org/t/spark-program-meternet-pay-per-mb-wi-fi-hotspots-metered-by-fiber-payments/11041) | 1 条近窗帖子 | 最新活动 2026-12-26 09:39:15 CST | tags: In-Progress

## 最近帖子摘录

- 2026-12-27 02:44:35 CST | abdul | [Spark Program | ShareCut: referral payouts for small shops over Fiber (testnet)](https://talk.nervos.org/t/spark-program-sharecut-referral-payouts-for-small-shops-over-fiber-testnet/11218/15) | Week 1 update: ShareCut (19–26 Dec) Hi @xingtianchunyan, Week 1 is done, and I’ve also finished most of the payout work planned for weeks 2–3. Everything is in the repo: GitHub...
- 2026-12-27 00:50:24 CST | Thinker | [【周末随想】基于CKB的 A2A（Agent-to-Agent）自主接单与内容确权市场（供参考实现）](https://talk.nervos.org/t/ckb-a2a-agent-to-agent/11593/1) | 周末在使用 AI 时突发了这个想法，和AI简单聊了几轮后梳理出了下面这套方案： 一、 背景与核心需求 2026 年，各大厂商都在加速推进垂直领域的智能体（xAI 的 Grok Bot、Google 的 Gemini Agent/Minis、Meta 的 Muse、OpenAI 的 Bots...
- 2026-12-27 00:16:06 CST | zz_tovarishch | [DAO资助是否需暂停复盘下？](https://talk.nervos.org/t/dao/11476/26) | 9527: 很有必要对生态项目进行全面的调研 几个可以追踪生态项目的地方 供大家参考 @yixiu.ckbfans.bit 等开发维护的Explore · CKBdapps 可以分门别类的查看项目 image2418×1646 353 KB @T_Silva 等开发维护的 CKB Pulse · Last 30 days 可以查看各项目的开发情况汇总...
- 2026-12-26 22:12:15 CST | 9527 | [DAO资助是否需暂停复盘下？](https://talk.nervos.org/t/dao/11476/25) | 另外，我认为很有必要对生态项目进行全面的调研，主要是项目开发者面临的问题，以及社区在什么层面可以提供协助？很有必要成立一个帮助项目成长的社区组织，不单单依靠官方的团队。如项目面临的推广问题–可以通过社区成员自发宣传；资金问题–好的项目，社区某些成员可能有意愿出资换取一些股权，或者在熊市期间通过众筹解决项目维护费用等。
- 2026-12-26 21:42:04 CST | Birdmannn | [Owl Pilot and Owl Paymaster: Passkey based wallet ckb session handling, scoped transitions and sponsored fees](https://talk.nervos.org/t/owl-pilot-and-owl-paymaster-passkey-based-wallet-ckb-session-handling-scoped-transitions-and-sponsored-fees/11554/9) | Yes that’s exactly the security gap the planned on-chain enforcement is intended to address. I’ve put forth that direction in the nervos catalyst discussion that the authority...
- 2026-12-26 18:55:55 CST | Ayoub_Lesfer | [Owl Pilot and Owl Paymaster: Passkey based wallet ckb session handling, scoped transitions and sponsored fees](https://talk.nervos.org/t/owl-pilot-and-owl-paymaster-passkey-based-wallet-ckb-session-handling-scoped-transitions-and-sponsored-fees/11554/8) | Thanks, that answers it. I should’ve said we already have an opt-in session on testnet, built on ckb-session-kit, so a pledge that loses the race gets rebuilt and signed again...
- 2026-12-26 17:26:59 CST | Dangbaty2004 | [Spark Program | FiberContinuity — Real-Time Multi-Device Fiber Wallet Continuity, Backup and Recovery](https://talk.nervos.org/t/spark-program-fibercontinuity-real-time-multi-device-fiber-wallet-continuity-backup-and-recovery/11396/12) | FiberContinuity — Week 2 Progress Update (December 26, 2026) Hi @xingtianchunyan and the Spark Program Committee, Thank you for following the project. Since my v1.4.0 update, I...
- 2026-12-26 09:39:15 CST | Timilehin_Olowu | [Spark Program | MeterNet: Pay-per-MB Wi-Fi Hotspots Metered by Fiber Payments](https://talk.nervos.org/t/spark-program-meternet-pay-per-mb-wi-fi-hotspots-metered-by-fiber-payments/11041/26) | Hi @xingtianchunyan and the Spark Program Committee, I’ve received the final installment. Thank you very much. Thank you for the careful, fair review and for recognising the...
