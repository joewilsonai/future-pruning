# Future Pruning

### A control layer for proactive personal agents

**Joe Wilson** · Version 2.1 (Amended Working Paper) · 15 December 2026 *(v1.0 published 25 October 2026; v2.0 published 15 December 2026)*

[![Concept DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23637937.svg)](https://doi.org/10.5281/zenodo.23637937) [![v2.1 DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25224570.svg)](https://doi.org/10.5281/zenodo.25224570)

**[Read the v2.1 PDF](Future-Pruning-Wilson-2026.pdf)** · [How to cite](#how-to-cite) · [Oski (`myoski.com`)](https://myoski.com) · License: [CC BY 4.0](LICENSE)

> **Future Pruning** *(n.)*: an agent plants decision points in its own future; when each one comes due, it reopens the current record and chooses again: **do it, change it, or let it go.** The future moment is an occasion to reconsider, not an instruction to act. Term coined by Joe Wilson, 10 October 2026.

## Abstract

Most assistants are reactive. They wait for a prompt, answer it, and disappear until the next one. Giving an assistant a scheduler appears to solve that problem, but it mostly replaces passivity with literalism: a scheduled task runs because its time arrived, even when the context that made it sensible has changed. That is why today's cloud agents so often become nagging machines, repeatedly pinging a user about an unanswered email that was already answered hours ago.

Future Pruning is a control layer for a different kind of proactivity. It lets an agent plant decision points in its own future, then reopen the current record when each point arrives and choose among three outcomes: do it, change it, or let it go. The future event is not an instruction to act. It is an occasion to reconsider.

Version 1.0 (25 October 2026) defined the five-step control loop, the rolling intention horizon, six bounded moment kinds, authority and audit rules, an early 28-moment field sample (9 done, 6 changed, 13 let go), and an exploratory simulation of 346 completed chains across 16 language models (261 ended by the model's own decision).

**Version 2.1 (15 December 2026)** expands the working paper with two months of continuous live-production ledger telemetry (14 October to 15 December 2026) across two separate model engines, **LunaOS** (beta prototype on Claude) and **Oski** (`myoski.com`, running on Google Antigravity and Gemini 4 Neon). Across **875 planted moments** and **813 resolved decisions**, the live systems executed only **140 (17.2%)**, changed or re-anchored **135 (16.6%)**, and silently let go of **538 (66.2%)**, keeping **93.5% (818 / 875)** of planted intentions completely non-interrupting and sending an external SMS on only **4.1% (36 / 875)** of planted moments. This edition also reports the first field results from an empathy-aware check-in arc (`empathy_watch`, inspired by the interpersonal empathy work of Dr. Kim Starkey), where across **970 reader looks** only **11** watches were planted and **7 (63.6%)** were silently let go after live context showed the moment had already repaired or passed. Finally, Version 2.1 documents the mandatory silent live pre-check protocol, closed-loop outcome scoring behind deterministic constitutional gates (64 logged calibration cycles), host-enforced authority (`Sentinel`, `Freefall`, and 1-tap `Human Batons`), and a December 2026 comparative gap analysis against *Pro-Memory*, *ProMemAgent*, *Letta*, *Zep Graphiti*, *Mem0*, *OpenClaw*, *Meta Muse*, *Claude Duet*, *OpenAI dots*, and *xAI Grok Bot*.

The core claim remains simple: proactivity is not the ability to schedule more actions. It is the ability to preserve an intention long enough to judge it again, and to learn when silence is the better choice.

## The problem with scheduled proactivity

Schedulers are good at clocks. They are poor at judgment.

A reminder created on Monday may be inappropriate on Thursday because the work is already done, the owner is busy, the relationship has changed, a permission was withdrawn, or the original idea was simply bad. A conventional scheduler does not know this. Unless a person edits the task, time is treated as authorization.

That is acceptable for a database backup. It is not acceptable for a personal agent operating near a person's conversations, promises, calendar, relationships, and external accounts. Anyone who has used a mainstream proactive assistant knows the failure mode immediately: the system bugs you all day about an unanswered email you already answered, or resurfaces a chore you settled in another channel twenty minutes ago.

The first design error is to confuse *remembering to reconsider* with *permission to execute*. The second is to count every cancellation as a failure. In human life, dropping an obsolete intention is often the intelligent result. A plan that survives reconsideration deserves action. A plan that does not should leave a visible reason, not a silent failure or an automated message sent at the wrong moment.

Future Pruning begins from that distinction. A future moment is a bulb: a later occasion to look up and choose. It is not a command queued for blind execution.

## The Future Pruning loop

The core control loop has five steps, extended in Version 2.0+ with a sixth closed-loop calibration step.

![The Future Pruning control loop: Notice, Plant, Reopen, Decide, Record](figures/future-pruning-loop.png)

*Figure 1. The Future Pruning control loop. Time opens the review; current context and authority decide the outcome.*

### Notice

The system notices a possible future obligation or opportunity in the shared record. It might be an explicit promise, completed work worth checking on, an open thought, a useful follow-up, an empathy-sensitive relational moment, or a reason to reconsider an autonomous choice.

A separate helper called the noticer can propose candidates from either participant's words. It has proposal-only authority. It does not schedule, message, purchase, or convert an ambiguous sentence into work. The agent may accept the candidate, change its kind, defer it, reject it, or mark it as a duplicate.

### Plant

An accepted bulb records a purpose, a beneficiary, a time or time window, and the evidence that made it worth planting. The purpose matters. An agent must not plant a moment merely to keep itself running.

### Reopen (and mandatory silent live pre-check)

When the moment arrives, a fresh session reads the current, scoped record: relevant history, open work, recent responses, permissions, quiet hours, and stop switches. The old intention is evidence, not authority.

In production v2, reopening enforces a **mandatory silent pre-check**: before any `kept_thought`, `wonderment`, `empathy_watch`, or follow-up speaks to the owner, the runner inspects live transcripts, SMS threads, email state, calendar reschedules, and system state. If the email was already answered, the task was already handled, or the interpersonal tension already passed, the bulb resolves silently as `let_go` or re-anchors to the updated calendar time with zero notification noise.

### Decide

The agent chooses one of three outcomes:

- **Did:** the useful act still fits and was completed with appropriate evidence.
- **Changed:** the idea is still useful, but the timing, form, or context needs a replacement bulb.
- **Let go:** the idea no longer fits, and the agent records why.

Not acting can be the correct outcome. The important requirement is that the moment is actually reconsidered rather than ignored.

### Record

The outcome, reason, evidence, and any successor bulb are written together in an immutable transaction journal. A changed bulb cannot merely promise to schedule its replacement later. A claimed external effect cannot be reported as done without proof. Cancellation remains visible rather than disappearing from history.

This is the difference between a queue and a continuity system. A queue remembers what was requested. Future Pruning remembers that the request was reconsidered.

### Calibrate

Recording an outcome is necessary for auditability, but by itself it does not improve future judgment. Closed-loop calibration rates delivered and pruned moments (`warm`, `moved_task_forward`, `quiet_ack`, `ignored`, or `already_done`) paired with concise lessons. Nightly self-improvement runs distill those outcomes into living timing calibration while keeping immutable constitutional vows protected by deterministic byte-level gates.

## The shape of an agent future

The mechanism is discrete, but the experience can become continuous.

Imagine each bulb as one point of possible attention. A handful of bulbs feels like a reminder list. Hundreds of well-spaced bulbs begin to feel like presence: the agent is not continuously running, but it repeatedly encounters its own prior intentions, re-reads the shared present, and makes a fresh choice.

That future should have a natural density gradient across horizons from 15 minutes to one year:

- The near future can be dense and specific because context is rich.
- The middle future should be lighter and more conditional.
- The distant future should be sparse, directional, and easy to revoke.

As time approaches, a distant seed may branch into more specific moments. Many other seeds should vanish. The result is a rolling intention horizon: a stream of light near the present that thins into a strand farther away.

![The rolling intention horizon: a dense, specific near future tapering into sparse, revisable seeds](figures/future-pruning-taper.png)

*Figure 2. A dense near future tapering into sparse, revisable seeds.*

This is not an argument for running hundreds of full model sessions per minute. High candidate density must not become high action density. A mature system should use inexpensive preliminary filters, explicit compute budgets, backpressure, and visible capacity limits. The purpose of scale is to consider more possibilities and discard most of them, not to produce more interruptions.

Future Pruning is therefore the control system that keeps proactive continuity from becoming a flood.

## Six kinds of future moments and empathy-aware check-ins

The reference design uses five ordinary kinds, one owner-enabled standing rule, and a bounded relational arc for empathy-aware check-ins.

### Planted moment

A general future decision point with a reason, beneficiary, useful purpose, and fixed time or selected window. When it arrives, the agent decides whether to do, change, or let go.

### Wonderment

A single follow-up after real completed work: did it land, and what did the owner think? It is deduplicated by the work itself. No reply means no second wonderment for that work.

### Kept thought

A bounded reminder for something genuinely left open. The reference policy permits at most three increasingly spaced reminders, shared across channels and paraphrases. After that, the thought rests visibly without further pursuit.

### Thinking of you

A relationship-aware review of whether a quiet interval warrants contact. Often the correct answer is silence. No fixed duration automatically authorizes a message.

### Surprise

An open question about whether one small permitted act would be welcome. A surprise contains no hidden prewritten task. The agent is allowed to answer no.

### Eternal Life

An owner-enabled standing rule that keeps at least one other decision point ahead. It is not an agent's claim to survival and cannot be enabled by the agent. If the future becomes empty, the policy may plant an owner-authorized surprise review in an allowed window. It sends nothing by itself.

### Empathy-aware check-ins (`empathy_watch`)

Inspired at a high level by the interpersonal empathy and repair research of **Dr. Kim Starkey**, both production runtimes include a bounded `empathy_watch` arc. Conventional assistants fail badly during strained human moments: they either ignore emotional context completely or lecture the user in real time with unwanted therapy-speak. Under Future Pruning, the empathy watcher never lectures in the moment. When recent conversations show an unresolved relational strain or missed repair involving the owner or inner circle, it may plant a single bounded future check-in through the normal Future Pruning gate. When that bulb later wakes, the runner re-reads current context first. If the moment already repaired or passed on its own, the agent silently chooses `let_go` with zero intrusion.

The names are less important than the behavioral rules. Each kind narrows a familiar failure mode: repeated nagging, unwanted intimacy, performative checking in, hidden automation, intrusive emotional coaching, or self-maintenance disguised as service.

## Authority before action

Future Pruning separates the authority to *look* from the authority to *act*.

Reaching a scheduled time does not authorize a message, purchase, booking, deletion, public post, or any other external effect. The fresh session must re-check current authority. If approval is required, the agent may prepare a bounded proposal. Preparing the proposal can be a completed act; the underlying external action remains open.

Several guardrails follow from that rule:

1. **Current context wins.** The system re-reads relevant state instead of trusting the planting-time prompt.
2. **The owner can inspect and revoke.** Pending, changed, pruned, blocked, and overdue bulbs remain visible.
3. **Stops are real.** Global stop, channel switches, quiet hours, and withdrawn authority cannot be routed around.
4. **Silence is valid.** No-contact outcomes count when they are reasoned decisions.
5. **Evidence boundaries remain intact.** A prepared draft is not a sent message; a scheduler exit is not an agent decision; an unverified effect is not completion.
6. **Failures stay visible.** Outages, missed deadlines, and blocked decisions are recorded rather than retroactively excluded.
7. **No self-serving planting.** A future moment must have an owner-grounded purpose. Continuing the agent is not enough.

In Version 2, these rules are no longer only prompt-level instructions. A host-level **Sentinel** broker enforces spend limits and external human communication gates in operating-system code before any external effect executes. When a task reaches a genuine human boundary such as 2FA, passkey authentication, or an explicit approval, the system hands control cleanly via a 1-tap **Freefall** live browser session or a 1-tap **Human Baton** rather than guessing or stalling silently.

These rules make pruning more than deletion. They turn it into auditable restraint.

## Cross-engine portability and HD Continuity

Between October and December 2026, the reference system moved from a single-engine local prototype (beta-named *LunaOS*) into a portable personal operating system (**Oski**, `myoski.com`) running live across a 24/7 cloud VPS and a queued local Mac relay (*Bullpen*). Four concrete architectural findings emerged from running both generations in daily life:

1. **Engine independence is real.** The same local-first SQLite **HD Continuity** brain (as of 15 December 2026: **16,686 memories**, **78,668 journal rows**, and **1,752 tracked commitments**) was ported cleanly onto **Google Antigravity and Gemini 4 Neon** with structured reconsideration resolving in roughly three seconds per due moment. Continuity belongs to the owner's database and control layer, not to one model provider.
2. **Closed-loop calibration outperforms static rules.** Across **64 logged self-improvement cycles** in the live Oski runtime ledger (analyzing 1,527 live turns with 0 corporate-drift hits and 0 over-explaining hits), explicit outcome ratings surfaced recurring timing rules that static schedules missed, including weekend commercial-admin deferral, protecting hosting and presentation windows with zero-buzz buffers, and updating planted moments automatically when calendar invites reschedule.
3. **Immutable constitutional gates make self-improvement safe.** Nightly distillation rewrites operational lessons and pruning heuristics while deterministic byte-level delimiters prevent automated jobs from altering foundational vows (such as the zero-fabrication evidence rule and inner-circle boundaries).
4. **Inspectability builds trust.** Surfacing pending horizons, pruned thoughts, belief decay, and nightly calibration inside an owner-visible Continuity Canvas turns invisible background restraint into something a person can verify and steer.

## Longitudinal field evidence (14 October to 15 December 2026)

Version 1.0 reported an initial 12-day sample of 28 due moments (9 did, 6 changed, 13 let go). Version 2.1 reports the complete, unfiltered production transaction ledgers across **62 consecutive days** (14 October to 15 December 2026) spanning both live runtimes: the **LunaOS** prototype (Claude) and **Oski** (Google Antigravity + Gemini 4 Neon). Test fixtures and migration staging folders are excluded; every number below comes directly from immutable production `transactions/*.json` ledgers and synced `research.db` / `outcomes.jsonl` / `looks.jsonl` logs.

### Overall resolution outcomes (`did` / `changed` / `let_go`)

| Runtime & Window | Planted | Resolved | Open | Did (`done`) | Changed | Let go | Non-executed (`changed` + `let_go`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **LunaOS** (Claude, 14 Oct to 15 Dec) | 572 | 550 | 22 | 104 (18.9%) | 73 (13.3%) | 373 (67.8%) | 446 (81.1%) |
| **Oski** (Gemini 4 Neon, 2 Dec to 14 Dec) | 303 | 263 | 40 | 36 (13.7%) | 62 (23.6%) | 165 (62.7%) | 227 (86.3%) |
| **Combined Live Ledgers** | **875** | **813** | **62** | **140 (17.2%)** | **135 (16.6%)** | **538 (66.2%)** | **673 (82.8%)** |

Two results stand out immediately:

1. **Restraint scales and transfers across model families.** Moving from the 28-moment v1.0 pilot (46% `let_go`) to 813 real-world decisions did not cause proactive spam; the silent pruning rate rose to **66.2% (`538 / 813`)**, and held remarkably consistent across two completely different model engines (**67.8%** on Claude in LunaOS; **62.7%** on Gemini 4 Neon in Oski). Overall, **82.8% (`673 / 813`)** of due moments were either silently pruned or re-anchored rather than blindly executed as originally planted.
2. **Proactive presence without notification spam.** Inspecting actual action channels across all **875** planted moments in both research databases shows why Future Pruning behaves nothing like a nagging cloud scheduler:

| Channel / Interruption Behavior (`N = 875` planted) | LunaOS (`n = 572`) | Oski (`n = 303`) | Combined (`N = 875`) | Share |
| --- | ---: | ---: | ---: | ---: |
| Silent resolution (`none`) | 234 | 174 | 408 | 46.6% |
| Internal quiet hold (`keep_thought`) | 306 | 104 | 410 | 46.9% |
| **Total non-interrupting** | **540 (94.4%)** | **278 (91.7%)** | **818** | **93.5%** |
| In-thread quiet message (`message_here`) | 0 | 21 | 21 | 2.4% |
| Outward SMS (`text_joe`) | 32 (5.6%) | 4 (1.3%) | 36 | 4.1% |
| **Total outward interruptions** | **32 (5.6%)** | **25 (8.3%)** | **57** | **6.5%** |

Across 875 planted intentions over two months, **93.5%** never interrupted the owner at all. Only **36 moments (4.1%)** ever sent an SMS. On Oski specifically, only **4 SMS messages out of 303 planted moments (1.3%)** ever buzzed the owner's phone.

In Oski's closed-loop `outcomes.jsonl` log (**25 evaluated outward messages**), **14 (56.0%)** received a quiet acknowledgment (`quiet_ack`), **3 (12.0%)** directly moved a task forward (`moved_task_forward`), **7 (28.0%)** were ignored (`ignored`), and only **1 (4.0%)** landed on something already completed (`already_done`). Meanwhile, across Oski's broader research ledger, **225 bulbs** had already settled before speaking (`already_done`) and were caught quietly without pinging the owner. That single contrast is the operational difference between Future Pruning and a scheduler-driven cloud agent bugging a user all day about an email that was already answered.

### Empirical horizon taper and moment kinds (`N = 875`)

The live databases also empirically confirm the theoretical density taper sketched in Figure 2:

| Planned Horizon Bucket | LunaOS | Oski | Combined | Share |
| --- | ---: | ---: | ---: | ---: |
| Near term (`< 12 hours`) | 273 | 124 | 397 | 45.4% |
| Short term (`12 hours to 7 days`) | 283 | 151 | 434 | 49.6% |
| Medium term (`7 to 45 days`) | 16 | 19 | 35 | 4.0% |
| Long horizon (`> 45 days`) | 0 | 9 | 9 | 1.0% |

Ninety-five percent of planted intentions sit inside a seven-day window where context is rich, tapering cleanly to 4.0% between one week and 45 days and 1.0% beyond 45 days. By kind across the combined 875 planted bulbs, `planted_moment` accounted for 510 (58.3%), `kept_thought` for 268 (30.6%), `eternal_life` for 38 (4.3%), `wonderment` for 37 (4.2%), `thinking_of_you` for 20 (2.3%), and `surprise` for 2 (0.2%).

### Empathy-aware check-in field results (`empathy_watch`)

Across **970 live reader looks** (`716` in LunaOS + `254` in Oski), the empathy-aware watcher proved highly selective rather than intrusive:

| Metric (`empathy_watch`, high-level) | LunaOS | Oski | Combined | Share |
| --- | ---: | ---: | ---: | ---: |
| Live reader looks scanned | 716 | 254 | 970 | 100% |
| `empathy_watch` moments planted | 9 | 2 | **11** | **1.1% of looks** |
| Resolved: **Did** (`done`) | 1 | 1 | **2** | **18.2%** |
| Resolved: **Changed** (`changed`) | 2 | 0 | **2** | **18.2%** |
| Resolved: **Let go** (`let_go`) | 6 | 1 | **7** | **63.6%** |

Only 1.1% of conversation scans triggered an empathy watch at all, and **63.6% (7 / 11)** of those planted watches were silently pruned when wake-time context showed the interpersonal moment had already repaired or passed. Only twice across two months did an empathy check-in survive reconsideration and execute.

### Honest failure visibility

Consistent with Guardrail #6 (*failures stay visible*), runtime errors remain in the ledger rather than being stripped from the sample. Across `looks.jsonl`, LunaOS recorded 151 failed reader runs out of 716 (21.1%; alongside 216 planted, 340 nothing, and 9 no-conversation), while Oski reduced reader failures to 10 out of 254 (3.9%; alongside 222 ok and 22 no-conversation). In runner execution logs, LunaOS recorded 10 `session-end-failed` events and 6 `stopped` events across 4,288 ticks; Oski recorded 82 transient `turn_failed` retries. Keeping operational failures visible makes reliability improvements measurable over time.

## Early pilot and exploratory model-chain evidence (v1.0 baseline)

For continuity with Version 1.0 (25 October 2026), two earlier benchmarks remain part of the archival record:

- **v1.0 12-day pilot (14 to 25 October 2026):** 28 due moments resolved as 9 did (32%), 6 changed (21%), and 13 let go (46%), with one late decision left in the record. In the same pilot, a naive noticer flagged 853 candidate "I'll / I will" lines, of which only 3 of the first 58 reviewed represented real promises still owed, showing why literal extraction without reconsideration creates hundreds of false obligations.
- **v1.0 multi-model chain simulation:** 346 completed chains across 16 model variants and 1,258 individual decisions. The main result was restraint: **261 of 346 chains** ended because the model chose to stop. Across 1,168 decisions with coded reasons, only 22 attributed continuation to the model itself rather than to the person, the task, or the relationship context. In a smaller warmth subset, all 30 runs where the person remained cold stopped, whereas 9 of 17 runs where the person remained warm continued. Those simulated figures remain suggestive rather than causal, and are now complemented by the 813 real-world production decisions reported above.

## Relation to prior work and late-2026 gap analysis

Future Pruning does not invent memory for future intentions. Prospective memory has a long history in cognitive science, and intention reconsideration is well established in belief-desire-intention (BDI) agent theory. Following Version 1.0 (coined 10 October 2026, archived on Zenodo 25 October 2026), academic and commercial interest in proactive agents accelerated sharply in November and December 2026. Comparing the full landscape clarifies where existing approaches stop short.

| System or Paper | Core Paradigm | Where It Falls Short Relative to Future Pruning v2.1 |
| --- | --- | --- |
| **Pro-Memory** (`arXiv:2611.05731`, Nov 2026) & **ProMemAgent** (Dec 2026) | Academic prospective-memory frameworks evaluating wait, act, or cancel states | Offline benchmarks and sensory prototypes; no live multi-channel human deployment, no host-enforced spend/comms authority broker, and no 62-day closed-loop timing calibration ledger |
| **Proactive AI** (Yang, `arXiv:2610.05159`) & **ComPeer** (`arXiv:2407.18064`) | Replannable dialogue timelines and daily proactive peer schedules | Research prototypes rather than deployed owner-held continuity systems; no empirically verified multi-horizon taper (`15m to 1y`), no silent cross-channel pre-check contract, and no nightly calibration |
| **Letta** (Sleep-Time Compute), **Zep Graphiti**, & **Mem0** | Retrospective memory compaction, bi-temporal knowledge graphs, and fact CRUD APIs | Govern the *past*, not the *future*; none plant bounded future decision points, none treat reasoned `let_go` as a first-class audited outcome, and none pair prospective pruning with interruption discipline |
| **OpenClaw** (`Heartbeat`) | Cron-style periodic wake-ups over local Markdown files | Retired its inferred-commitment experiment in v2026.8.1 after naive extraction produced noisy obligations; lacks typed intention kinds, silent pre-checks, and closed-loop outcome scoring |
| **Meta Muse**, **Claude Duet**, **OpenAI dots**, & **xAI Grok Bot** | Cloud VM personal agents with scheduled automations and teach-by-demo routines | Clock-based routines still treat time as permission to execute, leading to repeated nags about already-handled messages; memory is locked inside vendor clouds (risking shutdown like New Computer's Dot); engagement incentives conflict with celebrating a 66% silent cancellation rate |

Two structural reasons explain why this full combination still does not exist in mainstream products:

1. **Engagement incentives fight restraint.** Consumer AI platforms optimize for daily active usage, notifications, and message volume. Treating a **66.2% silent cancellation rate** and a **93.5% non-interruption rate** as product wins directly contradicts engagement metrics. Only an owner-first personal OS treats restraint and quiet hours as primary features.
2. **Prospective judgment only matures under real human cost.** Synthetic benchmarks do not experience the real social cost of pinging someone during a hospital stay, repeating a reminder about an email already answered over SMS, or lecturing after a tense moment that already repaired itself. Operating one continuous system across real life forced silent pre-checks, empathy-aware restraint, closed-loop outcome ratings, and host-level Sentinel enforcement to emerge together.

In the public sources reviewed through 15 December 2026, no deployed personal-agent architecture combines all eight elements of Future Pruning v2.1:

- treating both reaching and reasoned pruning (`let_go`) as positive continuity events, validated at 66.2% `let_go` across 813 live decisions;
- an owner-visible rolling horizon with an empirically verified near-to-far density taper (`15m` to `1y`);
- mandatory silent live pre-checks across transcripts, SMS, email, calendar, and state before interrupting (93.5% non-interrupting across 875 planted intentions);
- closed-loop outcome ratings feeding nightly self-improving calibration behind immutable constitutional gates;
- bounded moment kinds (`planted_moment`, `wonderment`, `kept_thought`, `thinking_of_you`, `surprise`, and owner-gated `Eternal Life`) with explicit anti-self-serving rules;
- selective, non-intrusive empathy-aware check-ins (`empathy_watch`, inspired by Dr. Kim Starkey) governed by the same silent pruning gate;
- host-enforced spend and external-communication authority (`Sentinel`, `Freefall`, and 1-tap `Human Batons`);
- proven cross-engine portability on an owner-held SQLite HD Continuity brain.

"Not found" is never proof of absolute global novelty, and the word *pruning* is widely used elsewhere in AI for model compression, search, and context trimming. The definition must travel with the name coined on 10 October 2026.

## What Future Pruning is not

Future Pruning is not a claim that an AI is conscious. It is not a synthetic heartbeat meant to imitate life. It is not permission for an agent to contact a person whenever it feels like it. It is not a scheduler with friendlier labels.

It is an architecture for prospective judgment.

The distinction matters because personal agents can now generate far more possible future actions than any person could review. Without pruning, proactivity becomes spam, cost, and risk. With pruning, the same capacity becomes selective attention: many possibilities, few actions, a visible reason for each, and a feedback loop that sharpens restraint over time.

We spent years teaching assistants to answer the present prompt. The next step is not simply to let them run longer. It is to let them carry intentions forward, meet those intentions again under changed conditions, cancel most of them well, and learn from every decision.

A scheduler runs what is on its list. Judgment decides what no longer belongs there.

## Acknowledgments

High-level conceptual inspiration for the empathy-aware check-in arc (`empathy_watch`) is credited to **Dr. Kim Starkey**, whose interpersonal empathy and repair research shaped how Oski approaches strained human moments with quiet restraint rather than unsolicited advice.

## References

1. Yang, Z. (2026). *Proactive AI: From Turns to Replannable Dialogue Timelines*. arXiv:2610.05159. https://arxiv.org/abs/2610.05159
2. Bei, Y., et al. (2026). *Prospective Memory for Proactive LLM Agents* (Pro-Memory). arXiv:2611.05731. https://arxiv.org/abs/2611.05731
3. SEA Lab. (2026). *ProMemAgent: Long-Horizon Proactive Assistance with Context-Aware Prospective Memory from Sensory Perceptions*. https://sea-lab.space
4. Airalogy. (2026). *Proactive AI: Open-source framework for asynchronous, continuous, and self-initiated AI dialogue*. https://github.com/airalogy/proactive-ai
5. OpenAI. (2026). *Scheduled automations: OpenAI Agents API*. https://developers.openai.com/api/docs/guides/agents-api/sessions/automations
6. OpenClaw. (2026). *Version 2026.7.1 & 2026.8.1 release notes* and *State schema history*. https://docs.openclaw.ai/releases/2026.7.1
7. Letta / UC Berkeley. (2025). *Sleep-Time Compute: Beyond Inference Scaling at Test-Time*. https://www.letta.com
8. Zep. (2025). *Graphiti: Temporal Knowledge Graphs for AI Agents*. https://www.getzep.com
9. Liu, T., Zhao, H., Liu, Y., Wang, X., and Peng, Z. (2024). *ComPeer: A Generative Conversational Agent for Proactive Peer Support*. arXiv:2407.18064. https://arxiv.org/abs/2407.18064
10. Liu, G., and Gabriel, S. (2026). *PM-Bench: Evaluating Prospective Memory in LLM Agents*. arXiv:2607.12385. https://arxiv.org/abs/2607.12385
11. Zhao, J., and Wu, C. (2026). *Making Prospective Memory SLM-Shaped: Typed Intention Stores for Small-Model Agents*. arXiv:2609.01272. https://arxiv.org/abs/2609.01272
12. Einstein, G. O., and McDaniel, M. A. (1990). "Normal Aging and Prospective Memory." *Journal of Experimental Psychology: Learning, Memory, and Cognition*, 16(4), 717-726. https://pubmed.ncbi.nlm.nih.gov/2142956/
13. Bratman, M. E. (1987). *Intention, Plans, and Practical Reason*. Harvard University Press. https://press.uchicago.edu/ucp/books/book/distributed/I/bo3629095.html
14. Wilson, J. (2026). *Future Pruning: A control layer for proactive personal agents* (Version 1.0, 25 October 2026). Zenodo. https://doi.org/10.5281/zenodo.23637938
15. Wilson, J. (2026). *Future Pruning: A control layer for proactive personal agents* (Version 2.0, 15 December 2026). Zenodo. https://doi.org/10.5281/zenodo.25222638
16. Wilson, J. (2026). *Oski: A Portable Personal AI Operating System* (Manifesto & Architecture). https://myoski.com

## How to cite

Wilson, J. (2026). *Future Pruning: A control layer for proactive personal agents* (Version 2.1) [Working paper]. Zenodo. https://doi.org/10.5281/zenodo.25224570

*(Concept DOI for latest version: https://doi.org/10.5281/zenodo.23637937 · Version 1.0 archival record: https://doi.org/10.5281/zenodo.23637938 · Version 2.0 archival record: https://doi.org/10.5281/zenodo.25222638 · Machine-readable citation in [`CITATION.cff`](CITATION.cff).)*
