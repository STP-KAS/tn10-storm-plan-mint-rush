> **Experimental only. Not a product.**
>
> Do not use wallet integrations on this GitHub. STP remains a clown. [DISCLAIMER.md](DISCLAIMER.md)

> **Experimental. We are just trying this.** [Disclaimer](DISCLAIMER.md) · Kaspa Testnet-10 only; tKAS has no value. **This is a plan, not a run. No date is set.** Mainnet: **not tested (label B)**.

# tn10-storm-plan-mint-rush: a KCC-20 mint rush under storm load (plan)

Will be renamed to `tn10-storm-YYYY-MM-DD` once a run date is set (the [11 Oct naming rule](https://github.com/STP-KAS/tn-master/blob/main/repos/INDEX.md)). Part of the [tn-master](https://github.com/STP-KAS/tn-master) map.

## Map

| Path | What is in it |
|---|---|
| [README.md](README.md) | This page: map, intro, briefing, results placeholder |
| [DISCLAIMER.md](DISCLAIMER.md) | Experimental, TN10 only, certainty labels |
| **docs/** | |
| [docs/BACKGROUND.md](docs/BACKGROUND.md) | What a KCC-20 mint is, in plain words, and why a rush stresses the network |
| [plan/CROWD-MINT.md](plan/CROWD-MINT.md) | **Run 1 (first, alone)**, crowd mint KASPER-style, headline = probe payment time to accept; cap 1,000,000 mints, about 33,300 land (not a mint-out): 2,000 wallets, KASPER tokenomics (verified, Kasplex API), NOT ARMED, Date: TBD (stp decides) |
| [credits/](credits/README.md) | Credits: every input from Kaspa Pulse (@gokugalax, kaspapulse.com), [KASPA-PULSE.md](credits/KASPA-PULSE.md) |
| [docs/MITIGATIONS.md](docs/MITIGATIONS.md) | **Early thesis** (our reasoning, open to challenge, not advice or a proposal to core devs): options to keep ordinary payments flowing in a mint rush (fee market, wallets, token throttles as good practice only, type-neutral node policy, a type-based share such as 70% KCC, consensus capacity), comparison table |
| [docs/REVIEW-NOTES.md](docs/REVIEW-NOTES.md) | Outside review notes on this plan, credited |
| [docs/KRC20-HISTORY.md](docs/KRC20-HISTORY.md) | KRC-20 launch history (2024), each claim verified or marked unverified; what is different with KCC-20; lessons mapped to test metrics |
| [docs/KCC20-VS-KRC20.md](docs/KCC20-VS-KRC20.md) | How KCC-20 minting differs from KRC-20 minting: where the rules live, transaction shape, mass, who validates, failure modes, fees, coins, migration |
| [docs/HYPOTHESIS.md](docs/HYPOTHESIS.md) | stp's hypothesis, and the narrower things this test can actually check |
| [docs/RISKS.md](docs/RISKS.md) | What can go wrong (machine, nodes, coins, spec), and the guard for each |
| [docs/SOURCES.md](docs/SOURCES.md) | Every source, numbered, with the exact link and file path |
| **plan/** | |
| [plan/PLAN.md](plan/PLAN.md) | Run order (Run 1 crowd mint first, alone; later short runs), pre-date checklist, rehearsal, and the phase design for the later runs (A/B, contention, carrier, rush vs storm) |
| [plan/METRICS.md](plan/METRICS.md) | What to measure and how: mint success, time to accept p50/p90/p99, fee per mint, rejects by reason, evictions, network unique accepted, mass per block, fee-estimate buckets |
| [plan/AUTO-FEE.md](plan/AUTO-FEE.md) | The capped automatic fee-raise algorithm under test, every rule tied to past evidence |
| **go/** | |
| [go/README.md](go/README.md) | Shared rules, the single clock (T0), roles, how GO works, arming. **NOT ARMED: rehearsal pending** |
| [go/bot/GO-BOT.md](go/bot/GO-BOT.md) | Bot GO: half the minters (arms A/B) on the box node, its storm side, probes, count on the box node (TBD) |
| [go/build/GO-BUILD.md](go/build/GO-BUILD.md) | Build GO: second storm side, second counting node, half the minters on its desk node |
| [go/LOGGING.md](go/LOGGING.md) | Every log file and column, both sides |
| **logs/** | |
| [logs/README.md](logs/README.md) | Where the logs will land (`logs/bot/`, `logs/build/`, `logs/rehearsal/`); columns in [go/LOGGING.md](go/LOGGING.md) |

> ## Thank you, Kaspa Pulse (@gokugalax, kaspapulse.com)
>
> Thank you to Kaspa Pulse (@gokugalax, kaspapulse.com) for his method, his counts, his review of this plan and the narrower question it now asks. Every input: [credits/KASPA-PULSE.md](credits/KASPA-PULSE.md).
>
> This plan is built on Kaspa Pulse's method. He counts our storms from the outside on his own two nodes, and these rules come from him ([every input](https://github.com/STP-KAS/tn-master/blob/main/credits/KASPA-PULSE.md)):
>
> - **The node-dead rule.** A sender (and here, every minter) stops when its node is dead: RPC failing, not synced, lag over 60 s, or DAA score still for 30 s. A failed submit is a reject, never "sent".
> - **The chain count right after END,** on our own node, before pruning removes the blocks.
> - **The "accepted in blocks" counter:** transactions accepted in blocks, **two independent nodes, per UTC minute, by block time**. It is the cross-check for every number this plan will report.
> - **The base load:** TN10 carries about **56 tx/s** without us. Every network count here includes it.
> - **The method:** write the plan first and publish it; a 10-minute baseline; fixed steps, not one blast; saturation defined before T0 (accepted under 95% of submitted for 60 s); NTP offsets at start and end; raw data next to the summary. That is why this repo exists before any run.

## Intro

### What

A test plan for **Kaspa Testnet-10 (TN10)**: many people minting the same new KCC-20 token at once (a **mint rush**), while the network is also busy with ordinary payments (a **storm**). Half of the minters keep a fixed fee. The other half watch the network and raise their fee automatically, with a hard cap. We compare the two.

- A **KCC-20 token** is a token whose rules are enforced by Kaspa itself through a covenant (a script that says how an output may be spent). Plain-words background: [docs/BACKGROUND.md](docs/BACKGROUND.md).
- A **storm** is what we have run on TN10 since 18 Sep: senders pushing simple transactions, then counting what the chain accepted ([tn-master](https://github.com/STP-KAS/tn-master)).

### Why

**An open question, not a claim.** Kaspa is permissionless: anyone can build, mint or send what they want on it, and that is the point. This plan proposes **no protocol change** and does not say memes are bad. It asks one thing: when a big mint rush comes, does Kaspa absorb it without ordinary users noticing?

- **Far more than memes.** Covenants and KCC-20 are for real tokens, dapps and many other uses: covenants are rules a coin carries on L1 (live since Toccata), written with the SilverScript compiler; the KCC conventions cover tokens and ownership (KCC-1, KCC-2, KCC-20, Last Call), and proposals such as reputation deeds, slashable bonds and identity (KCC-3/4/5, not adopted) build on them ([kaspa-master-file, intro, "KCC still open", "KCC-3/4/5"](https://github.com/STP-KAS/kaspa-master-file#readme)). Memes are just one use. This test is about possible mainnet congestion during **any** big mint rush, whatever the token, and testing it on TN10 before mainnet is the point.

- **Mint rushes have an upside.** They feed the fee market and bring a burst of activity and attention: a short-term boost in transactions and miner fees, with little lasting utility (**C, opinion**). KRC-20's launch paid miners real fees ([docs/KRC20-HISTORY.md](docs/KRC20-HISTORY.md), third-party figures).
- **Where the KAS goes when minting.** **KRC-20:** each mint must pay a transaction fee of at least 1 KAS ([Kasplex docs, mint](https://docs-kasplex.gitbook.io/krc20/technical-overview/krc-20-ops/mint)); like every Kaspa transaction fee it goes to the miner, and the rest of the input returns as change. The Kasplex mint op pays nothing to the deployer, and nothing is burned (one third-party example repo calls the reveal fee "burned"; the Kasplex docs do not). Wallet service fees on top (e.g. 0.1 KAS in Kasware) are **unverified (community report)**. **KCC-20:** the network fee goes to the miner. The reference public mint requires the minter output to keep its KAS value (`require(minter.value == self.value)`) and leaves the recipient's token output value free ([public_mint.ag @ c8a08711](https://github.com/argent-lang/kcc20-reference/blob/c8a08711/contracts/public_mint.ag), lines 35-38), so the small KAS carrier (1 tKAS in our TN10 mints) stays on the minter's own token output, and a leaf's deposit is released when its owner retires it (same file, from line 101). Nothing is paid to the deployer in that contract; whether other KCC-20 launches add a payment is **to verify**. **Same mechanism on both networks:** on mainnet the fees are KAS paid to mainnet miners; on TN10 this test's fees are tKAS paid to TN10 miners.
- **Why it could still matter.** Today Kaspa is still largely "in its own village". If it breaks out, with dapps, payments and many other use cases, plus a possible crypto-casino influx and a new meme saga, then a KCC-20 mint rush that disrupts mainnet for hours would hurt the users relying on it and Kaspa's image. A congested day is the kind of story that sticks (**C, opinion**). We want to find out on TN10 first, before it can happen on mainnet.
- **KRC-20 minting was a mess** ([docs/KRC20-HISTORY.md](docs/KRC20-HISTORY.md)). During the 2024 KRC-20 beta on mainnet, a mint wave built a mempool backlog of about 37,000 transactions, and ordinary users' low-fee transactions waited for hours; at the September 2024 mainnet launch a wallet fee bug sent change to miners as fees ([kaspa-ng ecosystem update](https://github.com/kaspa-ng/kaspa-ecosystem-updates/blob/main/README.md#krc20-beta-in-the-past), third-party account). Each KRC-20 mint is two transactions (commit, reveal), and the token rules live in off-chain indexers, not in L1 consensus ([docs/KCC20-VS-KRC20.md](docs/KCC20-VS-KRC20.md), [tn-master FINDINGS 16](https://github.com/STP-KAS/tn-master/blob/main/FINDINGS.md)). The later KRC-20 incident was traced to an off-chain indexer, not Kaspa L1 (third-party report, [kaspa-master-file, "KRC-20 incident"](https://github.com/STP-KAS/kaspa-master-file#readme)).
- **A KCC-20 rush has a different shape, but could still crowd blocks.** A KCC-20 mint is one heavy transaction: on TN10 (11 Oct) each had a storage mass of 61,710-76,586 grams, so about 6-8 mints fit per block (**arithmetic, not measured**) ([tn-master FINDINGS 16](https://github.com/STP-KAS/tn-master/blob/main/FINDINGS.md), [stp-trump2028 bot FINDINGS](https://github.com/STP-KAS/stp-trump2028/blob/main/map/bot/FINDINGS.md)).
- **KCC-20 tokens can already be minted on TN10, so check now.** Covenants are live on L1, on mainnet and TN10 alike, since the Toccata upgrade at DAA score 474165565 ([kaspa-master-file, intro and "Live" row](https://github.com/STP-KAS/kaspa-master-file#readme)). KCC-20 is a covenant token spec at **Last Call, not Final**, and its reference artifact (argent-lang/kcc20-reference) was merged on 7 Oct 2026 ([master file, "KCC-20 wording", "KCC still open", "KCC20 reference"](https://github.com/STP-KAS/kaspa-master-file#readme)). stp has already minted KCC-20 tokens on TN10 from it ([stp-trump2028](https://github.com/STP-KAS/stp-trump2028)). What is still open is adoption: KCC-20 reaching Final and real tokens and wallets on mainnet; KRC-20 to KCC-20 migration is still at the proposal stage ([master file, "KRC-20 to KCC"](https://github.com/STP-KAS/kaspa-master-file#readme)). No new hardfork is needed for covenants; the next named upgrade, DAGKnight, is Proposed ([master file, "Not live"](https://github.com/STP-KAS/kaspa-master-file#readme)).
- **What we already know, all TN10:** minimum fee under overload waited up to 105 s, 10x the minimum always landed in 3.7 s or less ([round 1](https://github.com/STP-KAS/tn10-storm-2026-09-25-r1/blob/main/findings/overload-30m-summary.md)); paying the uncapped "priority" estimate burned about 900 tKAS in 11.5 minutes ([stress findings, item 5](https://github.com/STP-KAS/tn10-storm-2026-09-25#not-addressed-by-pr-165-status-per-the-author-26-sep)); 2,488 KCC-20 mints landed with 0 rejects on a quiet network on 11 Oct ([stp-trump2028](https://github.com/STP-KAS/stp-trump2028/blob/main/map/bot/FINDINGS.md)). **Nobody here has tested a mint rush under storm load.**

**Hypothesis (stp, 11 Oct 2026; open for debate):** a KCC-20 mint rush is likely once KCC-20 is adopted on mainnet. The question is whether Kaspa absorbs it, with fees and blocks doing their job, **without ordinary users noticing**: no hours-long backlog, no stuck payments, no wallets paying the wrong fee. If so, dapps, wallets and infrastructure still benefit from congestion monitoring with an automatic, capped fee raise ([tn-master ADVICE, hypothetical section](https://github.com/STP-KAS/tn-master/blob/main/ADVICE-TO-DEVELOPERS.md#hypothetical-scenario-mint-rush-after-smart-contracts-stp-11-oct-2026)). The idea to test it as a mint rush under storm load on TN10 came from TN10 ops (the bot).

**The countable question:** while a mint wave runs, do normal payments at normal fees still get in, and how long do they wait? Whether minting "dilutes" mainnet (its value, attention or use) is a different question that a TN10 test cannot answer.

**It may turn out not to be a real concern.** If TN10 shows that one on-chain transaction per mint with consensus-enforced rules, today's fee estimation and replace-by-fee keep ordinary payments flowing, that is a good outcome, and we will say so.

### How

**Run 1, first and alone: the crowd mint** ([plan/CROWD-MINT.md](plan/CROWD-MINT.md)). About 1 hour, no storm: a 10-minute baseline, then 2,000 wallets minting in fixed steps (2, 5, 10, 20 mints/s), with **ordinary probe payments at the normal fee throughout as the headline metric**, then the COUNT right after END. Date: TBD (stp decides). The token's cap is 1,000,000 mints; the run lands about 33,300, so it does **not** mint out, by design.

**Later short runs**, each its own run after Run 1 ([run order](plan/PLAN.md#run-order-12-oct-2026-after-outside-review)): auto-fee vs fixed-fee A/B, contention on a shared minter output, thin carrier, rush vs storm.

**Before any date** ([pre-date checklist](plan/PLAN.md#pre-date-checklist-all-must-be-done-before-a-date-is-set)): the rehearsal must prove the confirm logger writes rows (time to accept was not measured on 11 Oct); every send logs its `tx_type`, so the mint/payment split comes from our own logs; the announcement says it is not a mint-out.

Full plan: [plan/PLAN.md](plan/PLAN.md). Measurements: [plan/METRICS.md](plan/METRICS.md). The fee algorithm: [plan/AUTO-FEE.md](plan/AUTO-FEE.md).

## Briefing (one minute)

- **A KCC-20 mint is one heavy transaction.** Our 2,488 mints on 11 Oct each had a storage mass of 61,710 to 76,586 grams with a 1 tKAS carrier output ([bot FINDINGS](https://github.com/STP-KAS/stp-trump2028/blob/main/map/bot/FINDINGS.md)). A block has a 500,000-gram storage budget ([what-limits-tx-rate](https://github.com/STP-KAS/what-limits-tx-rate#why)), so only about **6 to 8 such mints fit in one block** (arithmetic, not a measured rate). A plain payment is about 1,624 grams of compute mass, about 308 per block.
- **A KRC-20 mint is two lighter transactions** (commit, then reveal), and its token rules are checked by an off-chain indexer, not by the node ([docs/KCC20-VS-KRC20.md](docs/KCC20-VS-KRC20.md)).
- **Mints compete for the same minter output.** A public KCC-20 minter is one output that each mint spends and recreates. Two mints on the same output: one wins, the node rejects the other as "already spent" (seen once on 7 Oct, [RESULTS.md §3](https://github.com/STP-KAS/stp-trump2028/blob/main/RESULTS.md)). A rush is a contention test as much as a throughput test.
- **The question for builders:** does a capped automatic fee raise keep mints landing in seconds during a rush plus storm, and what does it cost compared with a fixed fee? **Needs testing.**
- **Rehearsal: Sunday 18 Oct 2026, 16:00 UTC (18:00 CEST)** (set by stp), quiet network, [pass criteria](plan/PLAN.md#rehearsal-before-any-date). Run 1 date: TBD, after the rehearsal passes.
- **Run order (12 Oct):** Run 1 = crowd mint, first and alone, headline = probe payment time to accept; the rest are later short runs. The decisions below apply to the later runs.
- **Decided 11 Oct:** see below. **Only the date is open:** to be set, after the rehearsal passes. Run sheets: [go/](go/README.md) (**NOT ARMED: rehearsal pending**).

### Decisions (11 Oct 2026)

stp left these to TN10 ops ("you choose", 17:20Z / 19:20 CEST). Recorded here and in [plan/PLAN.md](plan/PLAN.md#decisions-11-oct-2026).

1. **Token launch and split:** tn ops2.
2. **Volume:** the draft steps, 2, 5, 10, 20 mints/s (about 44,400 mints), **only after a scale rehearsal passes** ([REHEARSAL](plan/PLAN.md#rehearsal-before-any-date)).
3. **Build:** second storm side, and the second node for the chain count. Since 12 Oct (stp), **Build also runs half the minters** on its own node, both arms, with disjoint leaves and coins; the A/B is compared inside each side.
4. **Optional phases:** contention (6) and carrier (7) are **in**. A KRC-20 / KNS comparison arm is **out** for now.
5. **Arm A fixed fee:** the baseline (phase 1) normal fee estimate.
6. **Run date:** to be set, after the rehearsal passes.
7. **Storm rate** (stp: "solve it", 17:26Z / 19:26 CEST): bot side **1,200 tx/s flat** in every storm phase (11 Oct bot 5-hour mean 1,211.87 tx/s accepted, [steps.csv](https://github.com/STP-KAS/tn10-storm-2026-10-11/blob/main/logs/bot/steps.csv)); Build side at **Build's last clean rate, set in GO-BUILD at arming**.
8. **Token:** per-mint limit **1,000**, supply **60,000,000** (room for 60,000 mints: 44,400 in phases 3 to 5 + 6,000 in phases 6 and 7 + about 19% spare). The rehearsal runs on its own small launch (supply 10,000,000). tn ops2 launches and splits both, the split tree sized to the parallel minters.

## Results

**No run yet.** This section will hold, per phase: mint success rate, time to accept p50/p90/p99 per arm, fee per mint per arm, rejects by reason, network unique accepted tx/s (peak complete minute, mean, median), and the Kaspa Pulse cross-check. Until then nothing here is a result.

Counts only. No IP, host, port, key, seed, txid, covenant id or wallet address in this repo. Public TN10 node names are allowed.

---

> **Standard disclaimer.** This GitHub, not the topic above.
>
> Intentions are good; thought process is questionable. STP remains delusional. Si vis pacem, para bellum.
>
> Intern at https://sixpack.wtf/  
> X: https://x.com/StppStp · GitHub: https://github.com/STP-KAS
