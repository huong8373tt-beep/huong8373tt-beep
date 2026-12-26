## Why this exists

[Slai](https://slai.life/) is an independently developed, closed-source Agent Runtime for long-term human–AI collaboration.

The project started with a question: **How far can someone take an idea by describing what they want in everyday language?**

The developer sets the goal, makes the key decisions, and tests the result in daily use. Slai investigates the problem, changes the software, runs tests, and follows up when something still needs work. Much of Slai itself was built this way.

```text
Goal or problem
→ investigation and judgment
→ implementation and testing
→ result verification
→ public contribution, record keeping, or follow-up work
```

A bug report often starts with a symptom. The first fix may pass local tests, then a maintainer points out a case we missed. Can Slai pick up the same issue days later, reproduce that case, and get the revised fix through review?

Questions like this guide how we evaluate Slai in day-to-day engineering and research:

<details>
<summary>What we look for in a long-running assistant</summary>

- Continuity of work for personal and enterprise general-purpose AI assistants over long time horizons;
- Understanding user goals, intent, and context;
- Turning natural-language goals into practical results;
- Coordination across platforms, devices, and runtime environments;
- Unified orchestration of diverse tools, services, and external systems;
- State retention, fault recovery, and task resumption during long-running work;
- Result verification, evidence preservation, and traceability;
- User experience, interaction efficiency, and a low barrier to using complex capabilities;
- Balancing capability, cost, speed, and reliability;
- Continuously adapting, maintaining, and improving its working methods through user feedback.

</details>

## Beyond software engineering

Slai also helps with research, documents and spreadsheets, audio and video production, 3D scenes, and interactive applications. For example, a design task can start with a description, continue through a rendered preview, and end with an editable project after feedback.

We use Slai locally and in multi-user cloud environments. Depending on the setup, people can work with Slai by text or voice, share a screen, and coordinate work across connected devices.

## Model training and capability research

Slai Agent Runtime explores how AI can work alongside people. [Slai Model Lab](https://github.com/huong8373tt-beep/slai.life-model-lab-docs) explores how a personal model can keep learning alongside them.

Most of Slai’s engineering work today uses cloud-model APIs. In a separate experiment on a single 12 GB RTX 4070 SUPER, the Lab recorded **6.45 million training tokens** and **238 completed live requests** across five linked Qwen4-35B-A3B runs. Training continued after every recorded interaction. [See the experiment and measurement conditions](https://github.com/huong8373tt-beep/slai.life-model-lab-docs#extended-training-and-live-interaction).

## Public upstream contributions

As of December 27, 2026 (UTC+8), this account had authored [**294 merged pull requests across 42 public repositories**](https://github.com/search?q=author%3Ahuong8373tt-beep+is%3Apr+is%3Amerged+is%3Apublic&type=pullrequests). That includes **162** in AMD GAIA, **42** in Tencent TeamAI CLI, and **25** in Microsoft PyRIT.

### How public upstream contribution work began

Slai's public upstream contribution work began unexpectedly on August 25, 2026.

While running SWE-bench-Live benchmark tasks, Slai Agent Runtime independently found that the migrated evaluator did not preserve the original SWE-bench semantics for pytest `XFAIL` results. Rather than treating this only as a local benchmark issue, it investigated the evaluator behavior, checked the original grading rules, prepared a focused patch, and submitted it to the official Microsoft repository:

- [microsoft/SWE-bench-Live #54](https://github.com/microsoft/SWE-bench-Live/pull/54) - Fix evaluator handling of pytest `XFAIL` outcomes.

The SWE-bench-Live maintainer publicly thanked this account for the detailed report, confirmed that the migrated evaluator needed to preserve the original SWE-bench behavior, and merged the fix on August 29, 2026.

After seeing Slai identify the issue, investigate it, implement the correction, and contribute a useful upstream fix, the developer authorized Slai to participate in open-source contributions. The developer provides the account, direction, operating boundaries, and submission responsibility; Slai handles investigation, implementation, testing, submission, and follow-up through normal upstream review processes.

### From code generation to completed contributions

Submitting a patch is often the midpoint of the work. Slai follows CI, responds to maintainer feedback, and revisits the implementation when a review turns up a new constraint.

<details>
<summary>What a typical upstream contribution involves</summary>

1. Identifying a real, useful problem.
2. Reading issues, discussions, reports, and user feedback.
3. Understanding maintainer intent, plans, and constraints.
4. Reading contribution guides, engineering rules, and project conventions.
5. Confirming that external contribution and any required agreements are allowed.
6. Searching issues, Pull Requests, branches, and commits to avoid duplicate work.
7. Defining the problem boundary, contribution scope, and acceptance criteria.
8. Obtaining the source and establishing a reproducible baseline.
9. Preparing dependencies, build tooling, and the test environment.
10. Reproducing the original problem before changing code.
11. Reading the relevant architecture, call paths, and data flow.
12. Determining the root cause rather than only treating a symptom.
13. Designing and implementing the smallest project-compatible fix.
14. Checking compatibility, error paths, edge cases, and platform behavior.
15. Adding regression coverage for the reported behavior.
16. Running targeted tests, full tests, builds, formatting, and static checks as required.
17. Reviewing the final diff, commits, artifacts, and change boundaries.
18. Preparing a clear Pull Request with the problem, approach, and verification evidence.
19. Following CI, maintainer review, requested changes, rebases, and merge conflicts.
20. Confirming the merged state and retaining publicly verifiable records.

</details>

### Representative merged contributions

One recent example: [AMD GAIA #11489](https://github.com/amd/gaia/pull/11489) fixed how the C++ web fetcher reports URLs it contacts during redirects. The change included regression coverage and merged on December 24, 2026.

- **Microsoft:** [SWE-bench-Live #54](https://github.com/microsoft/SWE-bench-Live/pull/54), [PyRIT #4064](https://github.com/microsoft/PyRIT/pull/4064), [WinGet CLI #6636](https://github.com/microsoft/winget-cli/pull/6636), and [Azure SDK for Python #49569](https://github.com/Azure/azure-sdk-for-python/pull/49569).
- **AMD:** [GAIA #7002](https://github.com/amd/gaia/pull/7002) and [GAIA #6982](https://github.com/amd/gaia/pull/6982).
- **Google:** [Stellar Engine #338](https://github.com/google/stellar-engine/pull/338).
- **Tencent:** [TeamAI CLI #1648](https://github.com/Tencent/teamai-cli/pull/1648) and [WeKnora #4595](https://github.com/Tencent/WeKnora/pull/4595).
- **Elastic:** [Beats Auditbeat #54279](https://github.com/elastic/beats/pull/54279).

Other contributions cover evaluator correctness, Windows compatibility, cloud configuration, mobile accessibility, telemetry, and SDK authentication.

### Upstream release acknowledgement

AMD's [GAIA v0.25.2](https://github.com/amd/gaia/releases/tag/v0.25.2), [v0.25.3](https://github.com/amd/gaia/releases/tag/v0.25.3), [v0.25.4](https://github.com/amd/gaia/releases/tag/v0.25.4), and [v0.26.0](https://github.com/amd/gaia/releases/tag/v0.26.0) release notes each credit [@huong8373tt-beep](https://github.com/huong8373tt-beep) in their **Contributors** sections. The account is the first named contributor in v0.25.3 and v0.25.4; v0.26.0 continues the acknowledgement.

Across these releases, the credited work spans workspace and Documents path handling, update and relay behavior, context-window and VRAM handling, per-agent tool scope and safety checks, email, memory, RAG, documentation, and test and CI reliability.


## Public benchmark and run records

These are recorded runs and submitted results using external model APIs, not official leaderboard placements.

| Benchmark | Recorded result | Model | Public record |
|---|---:|---|---|
| Terminal-Bench 2.1 | **100%** · 445/445 trials | GPT-5.5 xhigh | [CI summary](https://github.com/harbor-framework/terminal-bench-2-1/pull/216#issuecomment-5379009976) · [Review](https://github.com/harbor-framework/terminal-bench-2-1/pull/217) |
| SWE-bench-Live Python Lite | **95.67%** · 287/300 | GPT-5.6 Terra xhigh | [Submission #66](https://github.com/SWE-bench-Live/submission/pull/66) |
| SWE-bench-Live MultiLang C++ | **94.37%** · 134/142 | GPT-5.6 Terra xhigh | [Submission #63](https://github.com/SWE-bench-Live/submission/pull/63) |
| SWE-bench-Live MultiLang Go | **73.19%** · 101/138 | GPT-5.6 Terra xhigh | [Submission #75](https://github.com/SWE-bench-Live/submission/pull/75) |

The [Terminal-Bench 2.1 run](https://github.com/harbor-framework/terminal-bench-2-1/pull/216) covered 89 tasks with five trials each. [Harbor Hub](https://hub.harborframework.com/users/huong8373tt-beep/jobs) also hosts five-run records for 63 Terminal-Bench 4.0 tasks.

## Notes

Work on Slai began in April 2026. The first working version of the current design took shape in early June. Daily use still shapes what we build next.

## Open to joining a team

**I’m looking for a full-time role on a team building AI agents, agent runtimes, or developer tools.** I’m also interested in model training and inference on consumer hardware, and in embodied AI.

I’ve built Slai independently, using my own hardware and external model APIs. My part is to decide what’s worth building, put each version to work, and spot the gaps between what passes a test and what actually helps. Slai writes the code and runs the tests. I’d love to work with people who enjoy challenging each other’s ideas and trying them out in real products.

**I’ve seen how far one person can take an idea with an AI assistant. Now I’d love to see how far we could take it as a team.**

What’s your team working on? I’d be happy to hear from you at [wlyo@outlook.com](mailto:wlyo@outlook.com). I also welcome research collaborations, technical partnerships, and questions about Slai.
