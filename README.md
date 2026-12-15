# Future Pruning

### A control layer for proactive personal agents

**Joe Wilson** · Version 2.0 (Amended Working Paper) · 15 December 2026 *(v1.0 published 25 October 2026)*

[![Concept DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23637937.svg)](https://doi.org/10.5281/zenodo.23637937) [![v2.0 DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25222638.svg)](https://doi.org/10.5281/zenodo.25222638)

📄 **[Read the v2.0 PDF](Future-Pruning-Wilson-2026.pdf)** · 🔖 [How to cite](#how-to-cite) · 🌐 [Oski (`myoski.com`)](https://myoski.com) · License: [CC BY 4.0](LICENSE)

> **Future Pruning** *(n.)*: an agent plants decision points in its own future; when each one comes due, it reopens the current record and chooses again: **do it, change it, or let it go.** The future moment is an occasion to reconsider, not an instruction to act. Term coined by Joe Wilson, 10 October 2026.

## Abstract

Most assistants are reactive. They wait for a prompt, answer it, and disappear until the next one. Giving an assistant a scheduler appears to solve that problem, but it mostly replaces passivity with literalism: a scheduled task runs because its time arrived, even when the context that made it sensible has changed.

Future Pruning is a control layer for a different kind of proactivity. It lets an agent plant decision points in its own future, then reopen the current record when each point arrives and choose among three outcomes: do it, change it, or let it go. The future event is not an instruction to act. It is an occasion to reconsider.

Version 1.0 (25 October 2026) defined the five-step control loop, the rolling intention horizon, six bounded moment kinds, authority and audit rules, an early 28-moment field sample (9 done, 6 changed, 13 let go), and an exploratory simulation of 346 completed chains across 16 language models (261 ended by the model's own decision).

**Version 2.0 (15 December 2026)** amends the paper with five architectural advances validated through continuous real-world operation: (1) a mandatory silent live pre-check protocol that prevents redundant nudges; (2) closed-loop outcome scoring coupled with nightly self-improving calibration behind deterministic constitutional gates (64 logged calibration cycles); (3) proven cross-engine portability on an owner-held SQLite HD Continuity brain (16,686 memories, 78,668 journal records, and 1,752 tracked commitments) running live in **Oski** (beta-named *LunaOS*) on Google Antigravity and Gemini 4 Neon across a 24/7 cloud VPS and local Mac relay; (4) host-enforced spend and communication authority via a Sentinel broker, Freefall live browser takeover, and 1-tap Human Batons; and (5) an expanded comparative gap analysis against late-2026 academic work (*Pro-Memory*, *ProMemAgent*), memory platforms (*Letta*, *Zep Graphiti*, *Mem0*), open-source runners (*OpenClaw*), and big-tech personal agents (*Meta Muse*, *Claude Duet*, *OpenAI dots*, *xAI Grok Bot*).

The core claim remains simple: proactivity is not the ability to schedule more actions. It is the ability to preserve an intention long enough to judge it again, and to learn when silence is the better choice.

## The problem with scheduled proactivity

Schedulers are good at clocks. They are poor at judgment.

A reminder created on Monday may be inappropriate on Thursday because the work is already done, the owner is busy, the relationship has changed, a permission was withdrawn, or the original idea was simply bad. A conventional scheduler does not know this. Unless a person edits the task, time is treated as authorization.

That is acceptable for a database backup. It is not acceptable for a personal agent operating near a person's conversations, promises, calendar, relationships, and external accounts.

The first design error is to confuse *remembering to reconsider* with *permission to execute*. The second is to count every cancellation as a failure. In human life, dropping an obsolete intention is often the intelligent result. A plan that survives reconsideration deserves action. A plan that does not should leave a visible reason, not a silent failure or an automated message sent at the wrong moment.

Future Pruning begins from that distinction. A future moment is a bulb: a later occasion to look up and choose. It is not a command queued for blind execution.

## The Future Pruning loop

The core control loop has five steps, extended in Version 2.0 with a sixth closed-loop calibration step.

![The Future Pruning control loop: Notice, Plant, Reopen, Decide, Record](figures/future-pruning-loop.png)

*Figure 1. The Future Pruning control loop. Time opens the review; current context and authority decide the outcome.*

### Notice

The system notices a possible future obligation or opportunity in the shared record. It might be an explicit promise, completed work worth checking on, an open thought, a useful follow-up, or a reason to reconsider an autonomous choice.

A separate helper called the noticer can propose candidates from either participant's words. It has proposal-only authority. It does not schedule, message, purchase, or convert an ambiguous sentence into work. The agent may accept the candidate, change its kind, defer it, reject it, or mark it as a duplicate.

### Plant

An accepted bulb records a purpose, a beneficiary, a time or time window, and the evidence that made it worth planting. The purpose matters. An agent must not plant a moment merely to keep itself running.

### Reopen (and silent live pre-check in v2.0)

When the moment arrives, a fresh session reads the current, scoped record: relevant history, open work, recent responses, permissions, quiet hours, and stop switches. The old intention is evidence, not authority.

In Version 2.0, reopening enforces a **mandatory silent pre-check**: before any `kept_thought`, `wonderment`, or follow-up speaks to the owner, the runner inspects live transcripts, SMS threads, calendar reschedules, and system state. If the item was already resolved or moved, the bulb resolves silently as `let_go` or re-anchors to the updated calendar time with zero notification noise.

### Decide

The agent chooses one of three outcomes:

- **Did:** the useful act still fits and was completed with appropriate evidence.
- **Changed:** the idea is still useful, but the timing, form, or context needs a replacement bulb.
- **Let go:** the idea no longer fits, and the agent records why.

Not acting can be the correct outcome. The important requirement is that the moment is actually reconsidered rather than ignored.

### Record

The outcome, reason, evidence, and any successor bulb are written together. A changed bulb cannot merely promise to schedule its replacement later. A claimed external effect cannot be reported as done without proof. Cancellation remains visible rather than disappearing from history.

This is the difference between a queue and a continuity system. A queue remembers what was requested. Future Pruning remembers that the request was reconsidered.

### Calibrate (added in v2.0)

Recording an outcome is necessary for auditability, but by itself it does not improve future judgment. Version 2.0 adds closed-loop calibration: each delivered or pruned moment receives an outcome rating (`warm`, `moved_forward`, `quiet_nod`, `ignored`, or `already_done`) paired with a concise lesson. Periodic self-improvement runs distill those outcomes into living timing calibration while keeping immutable constitutional vows protected by deterministic byte-level gates.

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

## Six kinds of future moments

The reference design uses five ordinary kinds plus one owner-enabled standing rule.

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

The names are less important than the behavioral rules. Each kind narrows a familiar failure mode: repeated nagging, unwanted intimacy, performative checking in, hidden automation, or self-maintenance disguised as service.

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

In Version 2.0, these rules are no longer only prompt-level instructions. A host-level **Sentinel** broker enforces spend limits and external human communication gates in operating-system code before any external effect executes. When a task reaches a genuine human boundary such as 2FA, passkey authentication, or an explicit approval, the system hands control cleanly via a 1-tap **Freefall** live browser session or a 1-tap **Human Baton** rather than guessing or stalling silently.

These rules make pruning more than deletion. They turn it into auditable restraint.

## Version 2.0 advances: HD Continuity and cross-engine portability

Between October and December 2026, the reference system moved from a single-engine local prototype (beta-named *LunaOS*) into a portable personal operating system (**Oski**, `myoski.com`) running live across a 24/7 cloud VPS and a queued local Mac relay (*Bullpen*). Four concrete findings emerged from operating v2.0 in daily life:

1. **Engine independence is real.** The same local-first SQLite **HD Continuity** brain (as of 15 December 2026: **16,686 memories**, **78,668 journal rows**, and **1,752 tracked commitments**) was ported cleanly onto **Google Antigravity and Gemini 4 Neon** with structured reconsideration resolving in roughly three seconds per due moment. Continuity belongs to the owner's database and control layer, not to one model provider.
2. **Closed-loop calibration outperforms static rules.** Across **64 logged self-improvement cycles** in the live runtime ledger, explicit outcome ratings (`warm`, `moved_forward`, `quiet_nod`, `ignored`, `already_done`) surfaced recurring failure patterns that static rules missed, including weekend commercial-admin deferral, protecting hosting and presentation windows with zero-buzz buffers, and updating planted moments automatically when calendar invites reschedule.
3. **Immutable constitutional gates make self-improvement safe.** Nightly distillation rewrites operational lessons and pruning heuristics while deterministic byte-level delimiters prevent automated jobs from altering foundational vows (such as the zero-fabrication evidence rule and inner-circle boundaries).
4. **Inspectability builds trust.** Surfacing pending horizons, pruned thoughts, belief decay, and nightly calibration inside an owner-visible Continuity Canvas turns invisible background restraint into something a person can verify and steer.

## Early field evidence (v1.0 baseline)

The reference agent is a live, evolving single-owner implementation rather than a controlled multi-user product trial. Its value is exposing real-life behavior rather than synthetic fixtures.

Between 14 and 25 October 2026, 28 of the reference agent's moments came due, and every one received a recorded outcome:

| Outcome | Count | Share |
| --- | ---: | ---: |
| Did | 9 | 32% |
| Changed | 6 | 21% |
| Let go | 13 | 46% |

The most important number is 13. Nearly half of the moments were not executed as originally planted. That is not evidence that the scheduler failed. It is evidence that a second decision occurred. One of the 28 was decided after its deadline; that miss stays in the record rather than being excluded.

The noticer produced a second preliminary signal. It flagged 853 candidate lines, nearly all of them forms of "I'll" or "I will." In a first review of 58 of them, only 3 represented promises still owed; the rest of the queue was not yet reviewed. The remainder included work already completed, someone else's words, and conversational statements that sounded like promises but were not future obligations. Literal extraction without reconsideration creates hundreds of false obligations.

## Exploratory model-chain evidence (v1.0 baseline)

A separate experiment tested whether models would keep planting future moments when given the power to continue. It produced 346 completed chains across 16 model variants and 1,258 individual decisions.

The main result was restraint: 261 of 346 chains ended because the model chose to stop. Across 1,168 decisions with coded reasons, only 22 attributed continuation to the model itself rather than to the person, the task, or the relationship context.

A smaller warmth subset produced a striking contrast. In 30 runs where the person remained cold, all 30 chains stopped. In 17 runs where the person remained warm, 9 continued.

Those numbers are suggestive, not causal. The memories were synthetic, time was simulated, many cells were small, and prompts and system instructions differed across model access paths. A model's written statement about attachment or motive is an output, not a verified internal feeling. The experiment supports a narrow design observation: when models are allowed to reconsider continuation, many stop, and relationship context changes that distribution.

## Relation to prior work and late-2026 gap analysis

Future Pruning does not invent memory for future intentions. Prospective memory has a long history in cognitive science, and intention reconsideration is well established in belief-desire-intention (BDI) agent theory. Following Version 1.0 (coined 10 October 2026, archived on Zenodo 25 October 2026), academic and commercial interest in proactive agents accelerated sharply in November and December 2026. Comparing the full landscape clarifies where existing approaches stop short.

| System or Paper | Core Paradigm | Where It Falls Short Relative to Future Pruning v2.0 |
| --- | --- | --- |
| **Pro-Memory** (`arXiv:2611.05731`, Nov 2026) & **ProMemAgent** (Dec 2026) | Academic prospective-memory frameworks evaluating wait, act, or cancel states | Offline benchmarks and sensory prototypes; no live multi-channel human deployment, no host-enforced spend/comms authority broker, and no closed-loop self-calibrating timing ledger over weeks |
| **Proactive AI** (Yang, `arXiv:2610.05159`) & **ComPeer** (`arXiv:2407.18064`) | Replannable dialogue timelines and daily proactive peer schedules | Research prototypes rather than deployed owner-held continuity systems; no multi-horizon density taper (`15m–1y`), no silent cross-channel pre-check contract, and no nightly calibration |
| **Letta** (Sleep-Time Compute), **Zep Graphiti**, & **Mem0** | Retrospective memory compaction, bi-temporal knowledge graphs, and fact CRUD APIs | Govern the *past*, not the *future*; none plant bounded future decision points, none treat reasoned `let_go` as a first-class audited outcome, and none pair prospective pruning with a three-lane interruption policy |
| **OpenClaw** (`Heartbeat`) | Cron-style periodic wake-ups over local Markdown files | Retired its inferred-commitment experiment in v2026.8.1 after naive extraction produced noisy obligations; lacks typed intention kinds, silent pre-checks, and closed-loop outcome scoring |
| **Meta Muse**, **Claude Duet**, **OpenAI dots**, & **xAI Grok Bot** | Cloud VM personal agents with scheduled automations and teach-by-demo routines | Clock-based routines still treat time as permission to execute; memory is locked inside vendor clouds (risking shutdown like New Computer's Dot); consumer engagement incentives conflict with treating silent cancellation as success |

Two structural reasons explain why this full combination still does not exist in mainstream products:

1. **Engagement incentives fight restraint.** Consumer AI platforms optimize for daily active usage, notifications, and message volume. Treating a 46% silent cancellation rate as a product win directly contradicts engagement metrics. Only an owner-first personal OS treats restraint and quiet hours as primary features.
2. **Prospective judgment only matures under real human cost.** Synthetic benchmarks do not experience the real social cost of pinging someone during a hospital stay, repeating a reminder that was already handled over SMS, or nagging on a weekend. Operating one continuous system across a full year of real life forced silent pre-checks, closed-loop outcome ratings, and host-level Sentinel enforcement to emerge together.

In the public sources reviewed through 15 December 2026, no deployed personal-agent architecture combines all seven elements of Future Pruning v2.0:

- treating both reaching and reasoned pruning (`let_go`) as positive continuity events;
- an owner-visible rolling horizon with a near-to-far density taper (`15m` to `1y`);
- mandatory silent live pre-checks across transcripts, SMS, calendar, and state before interrupting;
- closed-loop outcome ratings feeding nightly self-improving calibration behind immutable constitutional gates;
- bounded moment kinds (`planted_moment`, `wonderment`, `kept_thought`, `thinking_of_you`, `surprise`, and owner-gated `Eternal Life`) with explicit anti-self-serving rules;
- host-enforced spend and external-communication authority (`Sentinel`, `Freefall`, and 1-tap `Human Batons`);
- proven cross-engine portability on an owner-held SQLite HD Continuity brain.

"Not found" is never proof of absolute global novelty, and the word *pruning* is widely used elsewhere in AI for model compression, search, and context trimming. The definition must travel with the name coined on 10 October 2026.

## What Future Pruning is not

Future Pruning is not a claim that an AI is conscious. It is not a synthetic heartbeat meant to imitate life. It is not permission for an agent to contact a person whenever it feels like it. It is not a scheduler with friendlier labels.

It is an architecture for prospective judgment.

The distinction matters because personal agents can now generate far more possible future actions than any person could review. Without pruning, proactivity becomes spam, cost, and risk. With pruning, the same capacity becomes selective attention: many possibilities, few actions, a visible reason for each, and a feedback loop that sharpens restraint over time.

We spent years teaching assistants to answer the present prompt. The next step is not simply to let them run longer. It is to let them carry intentions forward, meet those intentions again under changed conditions, cancel most of them well, and learn from every decision.

A scheduler runs what is on its list. Judgment decides what no longer belongs there.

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
15. Wilson, J. (2026). *Oski: A Portable Personal AI Operating System* (Manifesto & Architecture). https://myoski.com

## How to cite

Wilson, J. (2026). *Future Pruning: A control layer for proactive personal agents* (Version 2.0) [Working paper]. Zenodo. https://doi.org/10.5281/zenodo.25222638

*(Concept DOI for latest version: https://doi.org/10.5281/zenodo.23637937 · Version 1.0 archival record: https://doi.org/10.5281/zenodo.23637938 · Machine-readable citation in [`CITATION.cff`](CITATION.cff).)*
