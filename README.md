# Milo

Milo is an autonomous software factory powered by AI agents. I use it to
contribute to open-source projects, from choosing an issue to getting a change merged.

Triage and Research scope the work. Build writes the code, Review checks it,
and Testing compares behavior before and after the change. Shepherd watches
CI and reviewer feedback, then starts Repair when a PR needs work.
Recursive self-improvement (RSI) uses recurring failures to improve future runs.

## Dashboard

![Milo dashboard snapshot from December 29, 2026](assets/milo-dashboard.png)

*The dashboard image is a December 29, 2026 snapshot. It showed 42 projects and 373 merges overall; two Brev CLI merges were tracked separately, for 375 merged in the table below. The contribution tables are updated through December 29, 2026.*

## Contributions with Milo

As of December 29, 2026, **375 contributions have merged across 29 Milo-tracked
projects**. The first table lists projects with at least one merged contribution.
The **Additional Projects** table lists projects with zero merged contributions.
Across the Milo tables, **81 GitHub PRs are open**, plus three open Slurm tracker
submissions.

| Project | Contributions | Open | Merged | Merged % |
| --- | ---: | ---: | ---: | ---: |
| <a href="https://github.com/apache/airflow"><img src="https://apache.org/logos/res/airflow/default.png" alt="Apache Airflow logo" height="18"></a> <a href="https://github.com/apache/airflow">Apache Airflow</a> | [42](https://github.com/apache/airflow/pulls/deepujain) | 4 | 15 | 35.7% |
| <a href="https://github.com/apache/hadoop"><img src="https://apache.org/logos/res/hadoop/hadoop.png" alt="Apache Hadoop logo" height="18"></a> <a href="https://github.com/apache/hadoop">Apache Hadoop</a> | [15](https://github.com/apache/hadoop/pulls/deepujain) | 2 | 6 | 40.0% |
| <a href="https://github.com/apache/iceberg"><img src="https://apache.org/logos/res/iceberg/default.png" alt="Apache Iceberg logo" height="18"></a> <a href="https://github.com/apache/iceberg">Apache Iceberg</a> | [5](https://github.com/apache/iceberg/pulls/deepujain) | 4 | 1 | 20.0% |
| <a href="https://github.com/apache/spark"><img src="https://apache.org/logos/res/spark/spark.png" alt="Apache Spark logo" height="18"></a> <a href="https://github.com/apache/spark">Apache Spark</a> | [7](https://github.com/apache/spark/pulls/deepujain) | 0 | 4 | 57.1% |
| <a href="https://github.com/apache/superset"><img src="https://apache.org/logos/res/superset/default.png" alt="Apache Superset logo" height="18"></a> <a href="https://github.com/apache/superset">Apache Superset</a> | [16](https://github.com/apache/superset/pulls/deepujain) | 0 | 16 | 100.0% |
| <a href="https://github.com/brevdev/brev-cli"><img src="https://avatars.githubusercontent.com/u/70683657?v=4" alt="Brev logo" height="18"></a> <a href="https://github.com/brevdev/brev-cli">Brev CLI</a> | [2](https://github.com/brevdev/brev-cli/pulls/deepujain) | 0 | 2 | 100.0% |
| <a href="https://github.com/openclaw/clawhub"><img src="https://raw.githubusercontent.com/openclaw/clawhub/main/public/logo192.png" alt="ClawHub logo" height="18"></a> <a href="https://github.com/openclaw/clawhub">ClawHub</a> | [26](https://github.com/openclaw/clawhub/pulls/deepujain) | 0 | 13 | 50.0% |
| <a href="https://github.com/kubernetes-sigs/gateway-api"><img src="https://avatars.githubusercontent.com/u/36015203?v=4" alt="Kubernetes SIGs logo" height="18"></a> <a href="https://github.com/kubernetes-sigs/gateway-api">Gateway API</a> | [2](https://github.com/kubernetes-sigs/gateway-api/pulls/deepujain) | 1 | 1 | 50.0% |
| <a href="https://github.com/NousResearch/hermes-agent"><img src="https://raw.githubusercontent.com/NousResearch/hermes-agent/main/website/static/img/logo.png" alt="Hermes Agent logo" height="18"></a> <a href="https://github.com/NousResearch/hermes-agent">Hermes Agent</a> | [16](https://github.com/NousResearch/hermes-agent/pulls/deepujain) | 5 | 1 | 6.3% |
| <a href="https://github.com/UKGovernmentBEIS/inspect_ai"><img src="https://raw.githubusercontent.com/UKGovernmentBEIS/inspect_ai/main/docs/images/aisi-logo.svg" alt="AISI logo" height="18"></a> <a href="https://github.com/UKGovernmentBEIS/inspect_ai">Inspect AI</a> | [39](https://github.com/UKGovernmentBEIS/inspect_ai/pulls/deepujain) | 0 | 23 | 59.0% |
| <a href="https://github.com/meridianlabs-ai/inspect_petri"><img src="https://raw.githubusercontent.com/meridianlabs-ai/inspect_petri/main/docs/images/petri.svg" alt="Inspect Petri logo" height="18"></a> <a href="https://github.com/meridianlabs-ai/inspect_petri">Inspect Petri</a> | [7](https://github.com/meridianlabs-ai/inspect_petri/pulls/deepujain) | 1 | 2 | 28.6% |
| <a href="https://github.com/Leaflet/Leaflet"><img src="https://avatars.githubusercontent.com/u/2854298?v=4" alt="Leaflet logo" height="18"></a> <a href="https://github.com/Leaflet/Leaflet">Leaflet</a> | [6](https://github.com/Leaflet/Leaflet/pulls/deepujain) | 0 | 1 | 16.7% |
| <a href="https://github.com/NVIDIA/Megatron-LM"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA/Megatron-LM">Megatron-LM</a> | [9](https://github.com/NVIDIA/Megatron-LM/pulls/deepujain) | 5 | 1 | 11.1% |
| <a href="https://github.com/NVIDIA/NemoClaw"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA/NemoClaw">NemoClaw</a> | [253](https://github.com/NVIDIA/NemoClaw/pulls/deepujain) | 1 | 172 | 68.0% |
| <a href="https://github.com/NVIDIA/NeMo-Agent-Toolkit"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA/NeMo-Agent-Toolkit">NVIDIA NeMo Agent Toolkit</a> | [3](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pulls/deepujain) | 0 | 2 | 66.7% |
| <a href="https://github.com/eBay/nvidiagpubeat"><img src="https://avatars.githubusercontent.com/u/3639281?v=4" alt="eBay Open Source logo" height="18"></a> <a href="https://github.com/eBay/nvidiagpubeat">nvidiagpubeat</a> | [14](https://github.com/eBay/nvidiagpubeat/pulls/deepujain) | 5 | 8 | 57.1% |
| <a href="https://github.com/lefttosolve2/open-math-agents"><img src="https://avatars.githubusercontent.com/u/362255496?v=4" alt="Open Math Agents logo" height="18"></a> <a href="https://github.com/lefttosolve2/open-math-agents">Open Math Agents</a> | [3](https://github.com/lefttosolve2/open-math-agents/pulls/deepujain) | 0 | 3 | 100.0% |
| <a href="https://github.com/openclaw/openclaw"><img src="https://raw.githubusercontent.com/openclaw/openclaw/main/ui/public/favicon.svg" alt="OpenClaw logo" height="18"></a> <a href="https://github.com/openclaw/openclaw">OpenClaw</a> | [45](https://github.com/openclaw/openclaw/pulls/deepujain) | 5 | 12 | 26.7% |
| <a href="https://github.com/storytold/photocraft"><img src="https://avatars.githubusercontent.com/u/76897702?v=4" alt="PhotoCraft logo" height="18"></a> <a href="https://github.com/storytold/photocraft">PhotoCraft</a> | [5](https://github.com/storytold/photocraft/pulls/deepujain) | 0 | 4 | 80.0% |
| <a href="https://github.com/pytorch/pytorch"><img src="https://raw.githubusercontent.com/pytorch/pytorch/main/docs/source/_static/img/pytorch-logo-flame.svg" alt="PyTorch logo" height="18"></a> <a href="https://github.com/pytorch/pytorch">PyTorch</a> | [42](https://github.com/pytorch/pytorch/pulls/deepujain) | 12 | 13 | 31.0% |
| <a href="https://rea.tools"><img src="https://avatars.githubusercontent.com/u/76467478?v=4" alt="REA logo" height="18"></a> <a href="https://github.com/morluto/rea">REA</a> | [12](https://github.com/morluto/rea/pulls/deepujain) | 1 | 5 | 41.7% |
| <a href="https://github.com/NVIDIA/SkillEvaluator"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA/SkillEvaluator">SkillEvaluator</a> | [7](https://github.com/NVIDIA/SkillEvaluator/pulls/deepujain) | 0 | 7 | 100.0% |
| <a href="https://github.com/NVIDIA/SkillSpector"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA/SkillSpector">SkillSpector</a> | [36](https://github.com/NVIDIA/SkillSpector/pulls/deepujain) | 4 | 30 | 83.3% |
| <a href="https://github.com/NVIDIA-NeMo/Switchyard"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA-NeMo/Switchyard">Switchyard</a> | [15](https://github.com/NVIDIA-NeMo/Switchyard/pulls/deepujain) | 4 | 6 | 40.0% |
| <a href="https://github.com/meridianlabs-ai/ts-mono"><img src="https://avatars.githubusercontent.com/u/196480008?v=4" alt="Meridian Labs logo" height="18"></a> <a href="https://github.com/meridianlabs-ai/ts-mono">ts-mono</a> | [20](https://github.com/meridianlabs-ai/ts-mono/pulls/deepujain) | 0 | 16 | 80.0% |
| <a href="https://github.com/ai-dynamo/grove"><img src="https://avatars.githubusercontent.com/u/201626793?v=4" alt="ai-dynamo logo" height="18"></a> <a href="https://github.com/ai-dynamo/grove">Grove</a> | [6](https://github.com/ai-dynamo/grove/pulls/deepujain) | 1 | 5 | 83.3% |
| <a href="https://github.com/dsx-ai-factory/model-streamer"><img src="https://avatars.githubusercontent.com/u/311157577?v=4" alt="dsx-ai-factory logo" height="18"></a> <a href="https://github.com/dsx-ai-factory/model-streamer">Model Streamer</a> | [5](https://github.com/dsx-ai-factory/model-streamer/pulls/deepujain) | 4 | 1 | 20.0% |
| <a href="https://github.com/dsx-ai-factory/workload-map"><img src="https://avatars.githubusercontent.com/u/311157577?v=4" alt="dsx-ai-factory logo" height="18"></a> <a href="https://github.com/dsx-ai-factory/workload-map">Workload Map</a> | [6](https://github.com/dsx-ai-factory/workload-map/pulls/deepujain) | 1 | 4 | 66.7% |
| <a href="https://github.com/ai-dynamo/snapshot"><img src="https://avatars.githubusercontent.com/u/201626793?v=4" alt="ai-dynamo logo" height="18"></a> <a href="https://github.com/ai-dynamo/snapshot">Snapshot</a> | [3](https://github.com/ai-dynamo/snapshot/pulls/deepujain) | 2 | 1 | 33.3% |
| **Total Contributions** | **667** | **62** | **375** | **56.2%** |

GitHub records 357 merged PRs. The other 18 landed through project-specific
workflows, including 13 PyTorch PRs with the
[`Merged` label](https://github.com/pytorch/pytorch/pulls?q=is%3Apr+author%3Adeepujain+is%3Aclosed+label%3AMerged),
four [Apache Spark merges](https://github.com/apache/spark/pulls/deepujain)
confirmed by maintainers and
[one Hermes Agent cherry-pick](https://github.com/NousResearch/hermes-agent/pull/67971).

## Additional Projects

These projects have contributions in progress but do not yet have a merged contribution.

| Project | Contributions | Open | Merged |
| --- | ---: | ---: | ---: |
| <a href="https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent">Deep Researcher Agent (AIQ)</a> | [3](https://github.com/NVIDIA-AI-Blueprints/deep-researcher-agent/pulls/deepujain) | 1 | 0 |
| <a href="https://github.com/kai-scheduler/KAI-Scheduler"><img src="https://avatars.githubusercontent.com/u/263359973?v=4" alt="kai-scheduler logo" height="18"></a> <a href="https://github.com/kai-scheduler/KAI-Scheduler">KAI Scheduler</a> | [4](https://github.com/kai-scheduler/KAI-Scheduler/pulls/deepujain) | 4 | 0 |
| <a href="https://github.com/kubernetes/kubernetes"><img src="https://raw.githubusercontent.com/kubernetes/kubernetes/master/logo/logo.png" alt="Kubernetes logo" height="18"></a> <a href="https://github.com/kubernetes/kubernetes">Kubernetes</a> | [3](https://github.com/kubernetes/kubernetes/pulls/deepujain) | 2 | 0 |
| <a href="https://github.com/BerriAI/litellm"><img src="https://avatars.githubusercontent.com/u/121462774?v=4" alt="LiteLLM logo" height="18"></a> <a href="https://github.com/BerriAI/litellm">LiteLLM</a> | [6](https://github.com/BerriAI/litellm/pulls/deepujain) | 5 | 0 |
| <a href="https://github.com/NVIDIA-NeMo/Speech"><img src="https://avatars.githubusercontent.com/u/1728152?v=4" alt="NVIDIA logo" height="18"></a> <a href="https://github.com/NVIDIA-NeMo/Speech">NeMo Speech</a> | [2](https://github.com/NVIDIA-NeMo/Speech/pulls/deepujain) | 2 | 0 |
| <a href="https://github.com/dsx-ai-factory/run-ai"><img src="https://avatars.githubusercontent.com/u/311157577?v=4" alt="dsx-ai-factory logo" height="18"></a> <a href="https://github.com/dsx-ai-factory/run-ai">NVIDIA Run:ai</a> | [1](https://github.com/dsx-ai-factory/run-ai/pulls/deepujain) | 1 | 0 |
| <a href="https://github.com/ai-openshell/openshell"><img src="https://raw.githubusercontent.com/ai-openshell/openshell/main/docs/brand/assets/favicon.svg" alt="OpenShell logo" height="18"></a> <a href="https://github.com/ai-openshell/openshell">OpenShell</a> | [6](https://github.com/ai-openshell/openshell/pulls/deepujain) | 4 | 0 |
| <a href="https://github.com/pydantic/pydantic-ai"><img src="https://avatars.githubusercontent.com/u/110818415?v=4" alt="Pydantic logo" height="18"></a> <a href="https://github.com/pydantic/pydantic-ai">Pydantic AI</a> | [3](https://github.com/pydantic/pydantic-ai/pulls/deepujain) | 0 | 0 |
| <a href="https://www.schedmd.com/"><img src="https://raw.githubusercontent.com/SchedMD/slurm/master/doc/html/slurm_logo.png" alt="Slurm logo" height="18"></a> <a href="https://www.schedmd.com/">Slurm</a> | [3](https://support.schedmd.com/buglist.cgi?email3=deepujain%40gmail.com&emaillongdesc3=1&emailtype3=substring&list_id=418332&product=Slurm&query_format=advanced&resolution=---) | 3 | 0 |
| **Total Contributions** | **31** | **22** | **0** |

*Slurm requires a tracker login. Its three open submissions were last verified on
December 7, 2026, and are counted separately from GitHub PRs. This status was carried
forward in the December 29 totals; it was not re-verified on that date.*

## Contributions without Milo

| Project | Contributions | Open | Merged | Merged % |
| --- | ---: | ---: | ---: | ---: |
| <a href="https://github.com/apache/avro"><img src="https://apache.org/logos/res/avro/default.png" alt="Apache Avro logo" height="18"></a> <a href="https://github.com/apache/avro">Apache Avro</a> | [1](https://issues.apache.org/jira/browse/AVRO-1419) | 1 | 0 | 0.0% |
| <a href="https://github.com/apache/druid"><img src="https://apache.org/logos/res/druid/default.png" alt="Apache Druid logo" height="18"></a> <a href="https://github.com/apache/druid">Apache Druid</a> | [1](https://github.com/apache/druid/pulls/deepujain) | 0 | 1 | 100.0% |
| <a href="https://github.com/elastic/beats"><img src="https://avatars.githubusercontent.com/u/6764390?v=4" alt="Elastic logo" height="18"></a> <a href="https://github.com/elastic/beats">Elastic Beats</a> | [2](https://github.com/elastic/beats/pulls/deepujain) | 0 | 2 | 100.0% |
| <a href="https://github.com/eBay/oink"><img src="https://avatars.githubusercontent.com/u/3639281?v=4" alt="eBay Open Source logo" height="18"></a> <a href="https://github.com/eBay/oink">eBay Oink</a> | [1](https://github.com/eBay/oink/pulls/deepujain) | 0 | 1 | 100.0% |
| <a href="https://github.com/apache/pig"><img src="https://apache.org/logos/res/pig/default.png" alt="Apache Pig logo" height="18"></a> <a href="https://github.com/apache/pig">Apache Pig</a> | [2](https://issues.apache.org/jira/issues/?jql=key%20in%20(PIG-1885%2C%20PIG-671)) | 0 | 2 | 100.0% |
| <a href="https://github.com/apache/zeppelin"><img src="https://zeppelin.apache.org/assets/themes/zeppelin/img/zepLogo.png" alt="Apache Zeppelin logo" height="18"></a> <a href="https://github.com/apache/zeppelin">Apache Zeppelin</a> | [6](https://github.com/apache/zeppelin/pulls/deepujain) | 0 | 0 | 0.0% |
| <a href="https://github.com/NICTA/scoobi"><img src="https://avatars.githubusercontent.com/u/1151968?v=4" alt="Scoobi logo" height="18"></a> <a href="https://github.com/NICTA/scoobi">Scoobi</a> | [2](https://github.com/NICTA/scoobi/pulls/deepujain) | 0 | 0 | 0.0% |
| <a href="https://github.com/microsoft/FreeHand"><img src="https://avatars.githubusercontent.com/u/6154722?v=4" alt="Microsoft logo" height="18"></a> <a href="https://github.com/microsoft/FreeHand">Microsoft FreeHand</a> | [1](https://github.com/microsoft/FreeHand/pulls/deepujain) | 0 | 0 | 0.0% |
| <a href="https://github.com/neethajainb/FSND">Udacity FSND</a> | [4](https://github.com/neethajainb/FSND/pulls/deepujain) | 0 | 4 | 100.0% |
| **Total Contributions** | **20** | **1** | **10** | **50.0%** |

*The Apache Avro and Apache Pig entries are historical Jira submissions. Udacity FSND is the public Full-Stack Nanodegree project repository.*

## Reusable Skill

The [OSS Contribution README skill](skills/oss-contribution-readme/SKILL.md)
explains how to verify PRs and patches, account for upstream merges, and build
a contribution table with project logos and links.

## Overall totals

Across all three sections, the tracker lists **718 contributions across 47 projects**:
**385 merged**, **85 open**, and the remainder closed without merging. The open total
includes 81 GitHub PRs, three Slurm tracker submissions, and one historical Jira item.
