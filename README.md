# Taha Bagatur

Platform engineer (DevOps / MLOps). I run AI in production and keep it honest: I find why it is slow, failing or easy to fool, and show the numbers.

I started by training the models and moved to the platform they run on. I work on the part after the model answers: what each answer costs, how the system fails under load or attack, and how to roll back a bad change. The repos below are tools I built on my own time and run on my own machines.

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=kubernetes,terraform,docker,prometheus,grafana,githubactions,aws,linux,py&theme=dark">
  <img src="https://skillicons.dev/icons?i=kubernetes,terraform,docker,prometheus,grafana,githubactions,aws,linux,py&theme=light" alt="Kubernetes, Terraform, Docker, Prometheus, Grafana, GitHub Actions, AWS, Linux, Python">
</picture>
</p>

## Start here

| If you want to know | Look at |
|---|---|
| whether a chatbot can be talked into something | [redteam-check](https://github.com/mtbagatur/redteam-check): 40 attacks, one report |
| why an LLM is slow | [the case](https://tahabagatur.com/work/slow-llm-prefill) and [llm-serving-loadlab](https://github.com/mtbagatur/llm-serving-loadlab) |
| what an incident report should prove | [nobetci](https://github.com/mtbagatur/nobetci): 30 failed logins, report in 23 seconds |

## How I work

- **Measure before deciding.** Slow LLM? First find out whether it is load or prompt length, then pick the fix. See [llm-serving-loadlab](https://github.com/mtbagatur/llm-serving-loadlab#what-id-tell-the-customer)
- **Publish the failures too.** I attacked my own RAG bot and wrote up the attacks that got through along with the blocked ones: [I attacked my own RAG bot](https://tahabagatur.com/notes/red-team-my-own-rag-bot)
- **Fail closed, fix in the open.** A broken rule in my agent guard asks instead of allowing. When a bypass was found, the release notes list every case: [bekci, changes](https://github.com/mtbagatur/bekci#changes)

## Tools, in one line each

| Repo | What it answers |
|---|---|
| [redteam-check](https://github.com/mtbagatur/redteam-check) | Does my chatbot leak its prompt, follow injected orders or promise things it shouldn't? Black-box attacks with a JUnit gate for CI. |
| [llm-prod-readiness-kit](https://github.com/mtbagatur/llm-prod-readiness-kit) | What does a small RAG service need before real users: tracing, eval gate, fallbacks, safety, cost per answer. |
| [nobetci](https://github.com/mtbagatur/nobetci) | What actually happened when the alert fired? A real login server, broken on purpose, and incident reports where every statement points at its evidence. |
| [llm-serving-loadlab](https://github.com/mtbagatur/llm-serving-loadlab) | Is the model slow because of load or prompt length? Real runs on Docker and kind, ending in a one-page decision memo. |
| [bekci](https://github.com/mtbagatur/bekci) | What can my coding agent do without asking me? Read-only audit plus a guard hook. On PyPI as `bekci-guard`. |
| [open-ops-lab](https://github.com/mtbagatur/open-ops-lab) | An always-on ops lab on AWS (Terraform, k3s, Prometheus/Grafana) with an alert correlator and a read-only Prometheus MCP server. |
| [ulak](https://github.com/mtbagatur/ulak) | Can I answer my coding agents from my phone without a relay or an account? It checks the screen again before it sends your yes. |

Also: a [Turkish red-team set](https://huggingface.co/datasets/mtbagatur/tr-chatbot-redteam) for support bots that can call tools ([GitHub](https://github.com/mtbagatur/tr-chatbot-redteam)), and [Alert Ledger](https://devpost.com/software/alert-ledger), a Jira app that counts which alert rules wake people for nothing.

## Talks and papers

- **Preprocessing Optimization for Enhanced Real-Time Detection and Tracking in Vision Systems.** ICAIS 2024, Istanbul, Nov 2024. Speaker. [Abstract book DOI](https://doi.org/10.61150/gedikyay.2401) · [paper](https://www.researchgate.net/publication/387802832_Preprocessing_Optimization_for_Enhanced_Real-Time_Detection_and_Tracking_in_Vision_Systems)
- **Design and Performance Analysis of Deep Learning-Based People Detection from Top-View Images.** ICOLES 2023, Antalya, Nov 2023. Speaker. [paper](https://www.researchgate.net/publication/374166581_Design_and_Performance_Analysis_of_Deep_Learning-Based_People_Detection_from_Top-View_Images)
- **An Efficient Framework for Real-Time Age and Gender Detection Using Deep Learning Techniques.** ICOLES 2023, Antalya, Nov 2023. Co-author. [paper](https://www.researchgate.net/publication/376237600_An_Efficient_Framework_for_Real-Time_Age_and_Gender_Detection_Using_Deep_Learning_Techniques)

Session chair at ICOLES 2023.

## Writing

- [The chatbot that refused everything passed all of my attacks](https://mtbagatur.medium.com/the-chatbot-that-refused-everything-passed-all-172-of-my-attacks-f69ce3d3a758)
- [I attacked my own RAG bot](https://tahabagatur.com/notes/red-team-my-own-rag-bot)
- [My coding agents triggered 223 safety decisions in 8 days](https://tahabagatur.com/notes/bekci-agent-security)
- [Building a Production-Shaped MLOps Reference Setup from Scratch](https://medium.com/@mtbagatur/building-a-production-ready-mlops-system-from-scratch-4d91f75be673)

## Elsewhere

[tahabagatur.com](https://tahabagatur.com) · [LinkedIn](https://www.linkedin.com/in/mtbagatur) · [Medium](https://medium.com/@mtbagatur) · [X](https://x.com/mtbagatur) · [Hugging Face](https://huggingface.co/mtbagatur) · [Kaggle](https://www.kaggle.com/mtbagatur)
