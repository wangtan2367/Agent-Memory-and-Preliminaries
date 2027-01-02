# Table of Contents


- [Table of Contents](#table-of-contents)
- [Preliminaries](#preliminaries)
  - [Deep learning](#deep-learning)
  - [Transformer](#transformer)
  - [Agent](#agent)
    - [OpenAI Agent tutorial](#openai-agent-tutorial)
    - [Claude Agent tutorial](#claude-agent-tutorial)
  - [Blog worth Reading](#blog-worth-reading)
  - [NEWS](#news)
- [Agent Memory](#agent-memory)
- [Papers that matters](#papers-that-matters)
  - [Recommended Website](#recommended-website)
  - [Recommended Article from the Recommended Website](#recommended-article-from-the-recommended-website)
  - [Benchmark](#benchmark)
    - [classic benchmark](#classic-benchmark)
    - [related benchmark](#related-benchmark)
    - [Others](#others)
- [Persistent Agent](#persistent-agent)
  - [Blog and Awesome](#blog-and-awesome)
  - [paper](#paper)
  - [Group](#group)
- [OpenAI and Anthoropic Ariticle](#openai-and-anthoropic-ariticle)
  - [OpenAI](#openai)
  - [Anthropic](#anthropic)

# Preliminaries
Background knowledge preparation  
## Deep learning
An introduction to deep learning, from perceptrons to sequence models.  
[Dive into Deep Learning by Mu Li and coauthors (Chinese edition)](https://zh-v2.d2l.ai/)  
[CVPR2016:ResNet BLOG](https://zhuanlan.zhihu.com/p/106764370)
## Transformer
An introduction to the Transformer architecture, which underpins large language models (LLMs).  
[The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)  
[Transformers, the tech behind LLMs | Deep Learning Chapter 5](https://www.youtube.com/watch?v=wjZofJX0v4M&t=2s)  
[Attention in transformers, step-by-step | Deep Learning Chapter 6](https://www.youtube.com/watch?v=eMlx5fFNoYc)  
[How might LLMs store facts | Deep Learning Chapter 7](https://www.youtube.com/watch?v=9-Jl0dxWQs8)  

## Agent
Build an agent from scratch. (Agent = LLM + Harness)  
[Build an AI Agent From Scratch in Python: The Agentic Loop](https://realpython.com/agentic-loop/)  
[AI Agent Memory in Python: A Primer](https://realpython.com/ai-agent-memory/)  
[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)  

### OpenAI Agent tutorial
Learn how to call the OpenAI API and build agents.  
[OpenAI API](https://developers.openai.com/api/docs)  
[OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)  
[Build Hour: Agents SDK ](https://www.youtube.com/watch?v=tK32trvj_b4)  

### Claude Agent tutorial
Build agents with Claude Code.  
[Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)  
[Building agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)  
[Getting started with Anthropic Claude Agent SDK — Python](https://aiablog.medium.com/getting-started-with-anthropic-claude-agent-sdk-python-826a2216381d)  

## Blog worth Reading
Technical blogs about AI  
[Lil’Log](https://lilianweng.github.io/)  
[colah Blog](https://colah.github.io/about.html)  

## NEWS
[theaiera](https://www.theaiera.top/)




# Agent Memory

# Papers that matters
Key papers on agent memory - Continuously updated  
[Do Conversational Agents Need Explicit Memory? A Controlled Comparison with Raw-History Retrieval](https://arxiv.org/abs/2610.24671)  
[MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)  
[Leto: Utility-Centric Agent Memory](https://arxiv.org/abs/2611.33005)  

## Recommended Website
Research groups and organizations working on agent memory  

[Letta](https://www.letta.com/)  
[Zep](https://www.getzep.com/blog/)  
[Noeri](https://noeri.ai/blog/)  
[MidBrain](https://www.midbrain.ai/blog)  
[LangChain](https://www.langchain.com/blog)  
[Supermemory](https://supermemory.ai/blog/)  
[Hindsight AI](https://hindsight.ai/)  
[EverMind](https://evermind.ai/)  
[MemTensor](https://memtensor.com/en/blogs)  
[Nous Research](https://hermesagent.com/)  
[Microsoft Research - AI Memory Research Group](https://www.microsoft.com/en-us/research/group/ai-memory-research-group/publications/)  
[Google Research](https://research.google/blog/titans-miras-helping-ai-have-long-term-memory/)  
[AmpUp](https://www.ampup.ai/blog)  
[Cognee](https://www.cognee.ai/blog)  
[RELAI](https://relai.ai/blog)  
[Glen](https://tryglen.com/blog)  
[Hatchery](https://hatchery.build/blog)  
[Patronus AI](https://www.patronus.ai/blog)  
[Trajectory](https://www.trajectory.ai/field-notes)  
[Plastic Labs](https://plasticlabs.ai/blog/)  
[Graphon Labs](https://graphon.ai/blog)  
[Memorable](https://www.memorable.sh/)  
[mem0](https://mem0.ai/blog)  


## Recommended Article from the Recommended Website
Selected articles from these research groups and organizations. This list is updated regularly.  
[hindsight-The bitter lesson of the bitter lesson for agent memory](https://hindsight.ai/oss/blog/2026/12/07/bitter-lesson-of-the-bitter-lesson)  
[hatchery-The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory)

## Benchmark

### classic benchmark

[locomo](https://github.com/snap-research/locomo)  
[LongMemEval](https://github.com/xiaowu0162/LongMemEval)  

### related benchmark

[Frontiermemory](https://www.frontiermemory.com/blog/v1/)  
[longmemeval-v2](https://xiaowu0162.github.io/longmemeval-v2/)  
[DataAgentBench](https://github.com/ucbepic/DataAgentBench)  
[dolphin](https://dolphinbench.ai/)  
[MemoryArena: Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks](https://arxiv.org/pdf/2602.16313)  
[AMA-Bench: Evaluating Long-Horizon Memory for Agentic Applications](https://arxiv.org/pdf/2602.22769)  
[EvoMemBench: Benchmarking Agent Memory from a Self-Evolving Perspective](https://arxiv.org/pdf/2605.18421)  
[MEMTRACK: Evaluating Long-Term Memory and State Tracking in Multi-Platform Dynamic Agent Environments](https://arxiv.org/pdf/2510.01353)  
[MemDev-Bench: Does Memory Help Code Agents? Benchmarking Memory Systems over Real Repository Histories](https://arxiv.org/pdf/2610.27524)  
[DejaVuBench: Do Agents Learn from Experience over Ultra-Long Horizons?](https://arxiv.org/pdf/2612.10884)  

### Others

[ATIF](https://www.cnblogs.com/itech/p/23229285)

# Persistent Agent
Research focus: persistent agents like OpenAI Dot  

## Blog and Awesome
Technical blogs and code repositories  
[Flavio Copes | A deep dive into OpenAI dots](https://flaviocopes.com/openai-dots/)  
[awesome always on personal intelligence](https://github.com/Always-On-Intelligence/awesome-always-on-personal-intelligence)  

## paper
Related research papers  
[Agents in the Large: Perception-Centered Architecture for Persistent Agents](https://arxiv.org/abs/2608.30478)  
[AutoBuddy: Evaluating Proactive, Always-On Agents on Task Discovery and Execution in a Simulated Workplace](https://arxiv.org/pdf/2611.12393)  
[Prospective Memory for Proactive LLM Agents](https://arxiv.org/pdf/2611.05731)  
[MemoProAgent: Toward Memory-Driven Proactive Assistance](https://arxiv.org/pdf/2610.22671)  
[Runtime-Independent Persistent Agents: Preserving Identity, Memory, and Code Across Models, Harnesses, and Servers](https://arxiv.org/pdf/2609.00546)  
[Towards Identity-Preserving LLM Agents under Model Transition](https://arxiv.org/pdf/2611.10628)  

## Group

[agno](https://www.agno.com/blog)  
[openclaw](https://openclaw.ai/blog)  
[mastra](https://mastra.ai/blog)  
[bair.berkeley.edu](https://bair.berkeley.edu/blog/)  
[manus](https://manus.im/zh-cn/blog)  
[screenpipe](https://screenpipe.com/blog)  
[neocognition](https://neocognition.io/research)  
[lindy](https://www.lindy.ai/engineering)  




# OpenAI and Anthoropic Ariticle
Technical articles from two leading AI companies  

## OpenAI

[developers.openai.com/blog](https://developers.openai.com/blog)  

[2026-11-18 Inside the Codex Sandbox](https://openai.com/index/inside-the-codex-sandbox/)  
[2026-08-19 Codex as a Platform: Build on the Open Agent Harness](https://developers.openai.com/blog/codex-as-a-platform)  
[2026-05-12 Agent Improvement Loop](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop)  
[2026-05-01 Building Reliable Agents: Memory and Compaction](https://developers.openai.com/cookbook/examples/agents_sdk/building_reliable_agents_memory_compaction)  
[2026-03-11 Designing Agents to Resist Prompt Injection](https://openai.com/index/designing-agents-to-resist-prompt-injection/)  
[2026-02-23 Run Long Horizon Tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex)  
[2026-02-11 Harness Engineering](https://openai.com/index/harness-engineering/)  
[2026-02-11 Shell + Skills + Compaction: Tips for Long-Running Agents](https://developers.openai.com/blog/skills-shell-tips)  
[2026-01-29 Inside Our In-House Data Agent](https://openai.com/index/inside-our-in-house-data-agent/)  
[2026-01-23 Unrolling the Codex Agent Loop](https://openai.com/index/unrolling-the-codex-agent-loop/)  
[2026-01-22 Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills)  
[2026-01-15 A Practical Guide to Building Agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)  
[2025-09-09 Session Memory](https://developers.openai.com/cookbook/examples/agents_sdk/session_memory)  
[2025-01-23 Computer-Using Agent](https://openai.com/index/computer-using-agent/)  
[2024-10-10 Orchestrating Agents: Routines and Handoffs](https://developers.openai.com/cookbook/examples/orchestrating_agents)  

## Anthropic

[anthropic.com/engineering](https://www.anthropic.com/engineering)  
[code.claude.com/docs/en/best-practices](https://code.claude.com/docs/en/best-practices)

[2026-11-06 Components of Agent Memory](https://www.anthropic.com/research/components-of-agent-memory)⭐   
[2026-04-10 Multi-Agent Coordination Patterns](https://claude.com/resources/articles/multi-agent-coordination-patterns)⭐  
[2026-03-24 Harness Design for Long-Running Apps](https://www.anthropic.com/research/harness-design-long-running-apps)  
[2026-02-18 Measuring Agent Autonomy](https://www.anthropic.com/research/measuring-agent-autonomy)  
[2026-01-23 Building Multi-Agent Systems: When and How to Use Them](https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them)  
[2026-01-09 Demystifying Evals for AI Agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)  
[2025-11-26 Effective Harnesses for Long-Running Agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)  
[2025-11-24 Advanced Tool Use](https://www.anthropic.com/research/advanced-tool-use)  
[2025-11-04 Code Execution with MCP](https://www.anthropic.com/research/code-execution-with-mcp)  
[2025-10-20 Claude Code Sandboxing](https://www.anthropic.com/research/claude-code-sandboxing)  
[2025-10-16 Equipping Agents for the Real World with Agent Skills](https://www.anthropic.com/research/equipping-agents-for-the-real-world-with-agent-skills)  
[2025-09-29 Effective Context Engineering for AI Agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)  
[2025-09-29 Building Agents with the Claude Agent SDK](https://claude.com/resources/articles/building-agents-with-the-claude-agent-sdk)  
[2025-09-11 Writing Tools for Agents](https://www.anthropic.com/research/writing-tools-for-agents)  
[2025-06-20 Agentic Misalignment](https://www.anthropic.com/research/agentic-misalignment)  
[2025-06-13 How We Built Our Multi-Agent Research System](https://www.anthropic.com/research/multi-agent-research-system)  
[2025-03-20 The Think Tool](https://www.anthropic.com/research/claude-think-tool)  
[2024-12-19 Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)  





