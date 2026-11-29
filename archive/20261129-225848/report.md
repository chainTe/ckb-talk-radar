# Nervos Talk 社区简报

- 统计窗口: 2026-11-29 06:58:48 CST 到 2026-11-30 06:58:48 CST
- 生成时间: 2026-11-30 06:58:54 CST
- 话题数: 6
- 帖子数: 9
- 作者数: 5
- 总结模式: ai:openai-compatible

## 社区总结

## 今日发生了什么

今天论坛没有围绕单一争议展开，而是多个项目帖并行更新。[S01, S02, S04, S05, S06, S09] CellCat 申请方回应了技术选型与资产退出问题，Q-Day 话题继续讨论量子风险下的 CKB 角色，Will On-Chain 帖则提到 CRT 已在测试网上线。[S02, S03, S06, S07, S09] 此外，Rypto 和 CrowdCell 都披露了里程碑付款。[S04, S05]

## 重点话题

- DIS 隐私订单簿 appchain 帖更新了 2026.11.29 周报，帖中仅称继续上周的事情。[S01]
- CellCat 申请方解释了为何不采用 Spore：蛋 UTXO 不可转移是孵化安全所需，开放转移会带来免费重随基因漏洞，强绑定也会破坏 Spore 通用市场/钱包兼容性。[S02] 申请方同时表示可以接入 CCC，难度很小。[S02] 玩家可随时释放游戏资产取回 cell 占用的 CKB，前端下线后也可借助开源工具操作。[S03]
- Rypto 披露 M3 付款为 1,461,039 CKB 并附交易链接；CrowdCell 披露 M1 付款为 1,621,622 CKB，也附交易链接。[S04, S05]
- Q-Day 讨论中，有观点提出 CKB 可作为其他链的密码授权层，资产留在原链、授权逻辑放在 CKB；同时有人从博弈论讨论量子攻击者是否有经济激励披露能力，并引用 Jameson Lopp 的相关文章。[S06, S07, S08]
- Will On-Chain 帖中，CRT（CKB Revocable Timelock）被说明已在测试网上线，提供所有者可随时续期或撤销的通用机制。[S09]

## 值得继续跟进

- CellCat 后续是否接入 CCC，以及资产退出工具在前端下线后的可用性，值得观察。[S02, S03]
- Q-Day 讨论里“CKB 作为他链授权层”的设想是否会形成具体方案，以及量子攻击经济激励讨论是否影响 CKB 安全策略，值得跟进。[S06, S07, S08]
- CRT 测试网上线后的实际使用和反馈值得观察。[S09]

## 来源索引

- `S01` [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/55) | Lawliet_Chan | 2026-11-29 22:26:41 CST | 周报 2026.11.29 继续上周的事情
- `S02` [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/6) | cool007zqw | 2026-11-29 22:09:29 CST | 你好，感谢回复。回答你和一休的提问： 无法采用 Spore，原因是： egg-type 虽然数据全不可变，但并不适合直接做成标准 Spore：标准 Spore 允许任意 (1, 1) 转移，而当前孵化安全强依赖蛋 UTXO 不可转移；开放转移会导致免费重随基因的漏洞。 cat-type 若硬改成“Spore + 伴生状态 Cell”并用 Mutant 强绑定同进同出，会反向破坏 Spore 通用市场/钱包的兼容性，抵消接入 Spore 的主要收益。 可以接入CCC，难度很小...
- `S03` [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/7) | cool007zqw | 2026-11-29 22:12:29 CST | 玩家随时可以释放游戏中的资产取回这个 cell 占用的 CKB。即使在前端下线以后也可以借助开源的工具做到这一点。
- `S04` [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364/11) | zz_tovarishch | 2026-11-29 13:38:59 CST | M3 Payment $1,125/$0.00077 = 1,461,039 CKB https://explorer.nervos.org/transaction/0xbcbaea6f38c130fcb6ac8f6356a1eeb76913a10946478ecda36a2127bc010c45
- `S05` [[DIS] CrowdCell: From Testnet Demo to a Crowdfunding Product on CKB | CrowdCell：把 CKB 测试网上的免信任众筹做成产品](https://talk.nervos.org/t/dis-crowdcell-from-testnet-demo-to-a-crowdfunding-product-on-ckb-crowdcell-ckb/10937/18) | zz_tovarishch | 2026-11-29 13:36:54 CST | M1 Payment $1,200/$0.00074 = 1,621,622 CKB https://explorer.nervos.org/transaction/0x2974d9c8fd38969794375973c63031ef3cee579729e1fee69b1d917f86a615d2
- `S06` [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/3) | ArthurZhang | 2026-11-29 10:44:39 CST | 78721170×1333 233 KB @hao_zhang I think one possibility would be for CKB to serve as a cryptographic authorisation layer for other chains. Assets could remain on their native chains, whilst the authorisation logic lives on CKB, provided those chains have a means of verifying...
- `S07` [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/4) | ArthurZhang | 2026-11-29 10:48:22 CST | @jm9k On the question of Q-Day, I’d like to offer a slightly different perspective from game theory. If someone acquired the quantum computing capability to break widely used signature schemes, would they have an economic incentive to reveal it? A financially motivated actor...
- `S08` [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/5) | ArthurZhang | 2026-11-29 11:02:01 CST | I remember Jameson Lopp from the Bitcoin community explored some of these economic incentives in his essay Quantum Attack Game Theory, much is discussed in the section The Slow Bleed.
- `S09` [Spark Program | Will On-Chain: Tamper-Evident, Private Digital Wills on CKB](https://talk.nervos.org/t/spark-program-will-on-chain-tamper-evident-private-digital-wills-on-ckb/11257/3) | psawyerberlin | 2026-11-29 08:09:25 CST | Hi @Chaichamp, thanks for mentioning CRT as related work. CRT (CKB Revocable Timelock) is now live on testnet: https://crt.chainsolution.net It provides the general mechanism the committee pointed to. The owner can renew or revoke at any time, and the designated parties can...

## 活跃话题

1. [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015) | 1 条近窗帖子 | 最新活动 2026-11-29 22:26:41 CST | tags: appchain
2. [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308) | 2 条近窗帖子 | 最新活动 2026-11-29 22:12:29 CST | tags: Pending, Spark-Program
3. [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364) | 1 条近窗帖子 | 最新活动 2026-11-29 13:38:59 CST
4. [[DIS] CrowdCell: From Testnet Demo to a Crowdfunding Product on CKB | CrowdCell：把 CKB 测试网上的免信任众筹做成产品](https://talk.nervos.org/t/dis-crowdcell-from-testnet-demo-to-a-crowdfunding-product-on-ckb-crowdcell-ckb/10937) | 1 条近窗帖子 | 最新活动 2026-11-29 13:36:54 CST | tags: lang-en
5. [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384) | 3 条近窗帖子 | 最新活动 2026-11-29 11:02:01 CST
6. [Spark Program | Will On-Chain: Tamper-Evident, Private Digital Wills on CKB](https://talk.nervos.org/t/spark-program-will-on-chain-tamper-evident-private-digital-wills-on-ckb/11257) | 1 条近窗帖子 | 最新活动 2026-11-29 08:09:25 CST | tags: CKB, CKB-VM, Rejection

## 最近帖子摘录

- 2026-11-29 22:26:41 CST | Lawliet_Chan | [[DIS] Decentralized privacy order-book appchain based on CKB L1 - 2026.phase-1](https://talk.nervos.org/t/dis-decentralized-privacy-order-book-appchain-based-on-ckb-l1-2026-phase-1/10015/55) | 周报 2026.11.29 继续上周的事情
- 2026-11-29 22:12:29 CST | cool007zqw | [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/7) | 玩家随时可以释放游戏中的资产取回这个 cell 占用的 CKB。即使在前端下线以后也可以借助开源的工具做到这一点。
- 2026-11-29 22:09:29 CST | cool007zqw | [Spark Program 申请 | CellCat（暖暖猫舍）：能熔回 CKB 的链上基因猫](https://talk.nervos.org/t/spark-program-cellcat-ckb/11308/6) | 你好，感谢回复。回答你和一休的提问： 无法采用 Spore，原因是： egg-type 虽然数据全不可变，但并不适合直接做成标准 Spore：标准 Spore 允许任意 (1, 1) 转移，而当前孵化安全强依赖蛋 UTXO 不可转移；开放转移会导致免费重随基因的漏洞。 cat-type 若硬改成“Spore + 伴生状态 Cell”并用 Mutant...
- 2026-11-29 13:38:59 CST | zz_tovarishch | [[DIS] Rypto — CKB Content & Advocacy Campaign](https://talk.nervos.org/t/dis-rypto-ckb-content-advocacy-campaign/10364/11) | M3 Payment $1,125/$0.00077 = 1,461,039 CKB https://explorer.nervos.org/transaction/0xbcbaea6f38c130fcb6ac8f6356a1eeb76913a10946478ecda36a2127bc010c45
- 2026-11-29 13:36:54 CST | zz_tovarishch | [[DIS] CrowdCell: From Testnet Demo to a Crowdfunding Product on CKB | CrowdCell：把 CKB 测试网上的免信任众筹做成产品](https://talk.nervos.org/t/dis-crowdcell-from-testnet-demo-to-a-crowdfunding-product-on-ckb-crowdcell-ckb/10937/18) | M1 Payment $1,200/$0.00074 = 1,621,622 CKB https://explorer.nervos.org/transaction/0x2974d9c8fd38969794375973c63031ef3cee579729e1fee69b1d917f86a615d2
- 2026-11-29 11:02:01 CST | ArthurZhang | [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/5) | I remember Jameson Lopp from the Bitcoin community explored some of these economic incentives in his essay Quantum Attack Game Theory, much is discussed in the section The Slow...
- 2026-11-29 10:48:22 CST | ArthurZhang | [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/4) | @jm9k On the question of Q-Day, I’d like to offer a slightly different perspective from game theory. If someone acquired the quantum computing capability to break widely used...
- 2026-11-29 10:44:39 CST | ArthurZhang | [Q-Day: A Worst-Case Analysis of Crypto Agility](https://talk.nervos.org/t/q-day-a-worst-case-analysis-of-crypto-agility/11384/3) | 78721170×1333 233 KB @hao_zhang I think one possibility would be for CKB to serve as a cryptographic authorisation layer for other chains. Assets could remain on their native...
- 2026-11-29 08:09:25 CST | psawyerberlin | [Spark Program | Will On-Chain: Tamper-Evident, Private Digital Wills on CKB](https://talk.nervos.org/t/spark-program-will-on-chain-tamper-evident-private-digital-wills-on-ckb/11257/3) | Hi @Chaichamp, thanks for mentioning CRT as related work. CRT (CKB Revocable Timelock) is now live on testnet: https://crt.chainsolution.net It provides the general mechanism...
