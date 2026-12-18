# Slai

**Human direction. AI execution. Verifiable outcomes.**

I’m building Slai, a general-purpose AI agent runtime for work that can take hours or days. The question behind it is personal: **How far can I take a project by describing what I want in everyday language?**

[**290+ merged pull requests**](https://github.com/pulls?q=is%3Apr+is%3Amerged+is%3Apublic+author%3Ahuong8373tt-beep+-user%3Ahuong8373tt-beep) in public repositories outside this account · [Evaluation runs](https://hub.harborframework.com/users/huong8373tt-beep/jobs) · [Website](https://www.slai.life)

## How a benchmark led to an upstream fix

I started by using SWE-bench-Live to evaluate Slai. Along the way, we found a problem in the evaluator itself: how it handled pytest’s `XFAIL` result, which means a test was expected to fail. The fix became [microsoft/SWE-bench-Live #54](https://github.com/microsoft/SWE-bench-Live/pull/54).

That’s why I share pull requests alongside benchmark runs. A score tells you how a run went. A pull request lets you read the patch, see what reviewers questioned, and check what maintainers ultimately merged.

## Selected contributions

I use Slai to investigate issues, write and test changes, and respond to review feedback. These contributions are AI-assisted, with human direction and oversight.

| Project | What changed |
| :--- | :--- |
| [cert-manager #9547](https://github.com/cert-manager/cert-manager/pull/9547) | Removed Helm’s `keep` annotation from static custom resource definitions. |
| [Microsoft PyRIT #4064](https://github.com/microsoft/PyRIT/pull/4064) | Preserved subclass types in configuration handling. |
| [AMD GAIA #7002](https://github.com/amd/gaia/pull/7002) | Updated handling of cloud models discovered at runtime. |
| [Kubernetes SIGs · MCP Lifecycle Operator #528](https://github.com/kubernetes-sigs/mcp-lifecycle-operator/pull/528) | Added support for custom Kubernetes cluster domains. |
| [Azure Developer CLI #10803](https://github.com/Azure/azure-dev/pull/10803) | Corrected how the CLI identifies Azure AI Studio resources. |

AMD GAIA’s release notes also credit this account in [v0.25.2](https://github.com/amd/gaia/releases/tag/v0.25.2), [v0.25.3](https://github.com/amd/gaia/releases/tag/v0.25.3), [v0.25.4](https://github.com/amd/gaia/releases/tag/v0.25.4), and [v0.26.0](https://github.com/amd/gaia/releases/tag/v0.26.0).

## Public evaluations and benchmark records

Public run records and submissions:

- **All run records:** [Harbor Hub](https://hub.harborframework.com/users/huong8373tt-beep/jobs)
- **Terminal-Bench 2.1:** [submission / evaluation record](https://github.com/harbor-framework/terminal-bench-2-1/pull/216)
- **SWE-bench-Live — C++:** [submission](https://github.com/SWE-bench-Live/submission/pull/63)
- **SWE-bench-Live — Go:** [submission](https://github.com/SWE-bench-Live/submission/pull/75)
- **SWE-bench-Live — Python Lite:** [submission](https://github.com/SWE-bench-Live/submission/pull/66)
- **SWE-bench-Live evaluator fix:** [microsoft/SWE-bench-Live #54](https://github.com/microsoft/SWE-bench-Live/pull/54)

These links document public experiments, submissions, and evaluator engineering work. They are not presented as independently audited rankings.

## About

I develop Slai independently in Shenzhen, China. The runtime is closed-source and currently uses external foundation models for engineering work. My broader goal is to make complex digital work accessible to people who can describe what they need but may not know how to program it.

[Slai Model Lab](https://github.com/huong8373tt-beep/slai.life-model-lab-docs) is a separate research project exploring personal AI models.

[slai.life](https://www.slai.life) · [wlyo@outlook.com](mailto:wlyo@outlook.com)
