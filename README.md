# Awesome Agent Swarm [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Multi-agent swarm systems, orchestration frameworks, swarm intelligence, agent communication protocols, and collaborative AI.

## Contents

- [Taxonomy](#taxonomy)
- [Swarm Frameworks](#swarm-frameworks)
- [Orchestration and Workflow](#orchestration-and-workflow)
- [Agent Communication and Protocols](#agent-communication-and-protocols)
- [Swarm Intelligence](#swarm-intelligence)
- [Role-Based Agent Teams](#role-based-agent-teams)
- [Task Decomposition and Planning](#task-decomposition-and-planning)
- [Swarm Coding and Engineering](#swarm-coding-and-engineering)
- [Safety and Governance](#safety-and-governance)
- [Key Research Papers](#key-research-papers)
- [Benchmarks and Evaluation](#benchmarks-and-evaluation)
- [Community and Resources](#community-and-resources)

## Taxonomy

```mermaid
graph LR
    Root["Agent Swarm"] --> Core["Core<br/>Frameworks"]
    Root --> Coordination["Coordination<br/>& Communication"]
    Root --> Patterns["Swarm<br/>Patterns"]
    Root --> Applications["Applications<br/>& Safety"]

    Core --> Frameworks["Swarm<br/>Frameworks"]
    Core --> Orchestration["Orchestration<br/>& Workflow"]

    Coordination --> Protocols["A2A & MCP<br/>Protocols"]
    Coordination --> TaskDecomp["Task Decomposition<br/>& Planning"]

    Patterns --> Intelligence["Swarm<br/>Intelligence"]
    Patterns --> RoleTeams["Role-Based<br/>Agent Teams"]

    Applications --> Coding["Swarm Coding<br/>& Engineering"]
    Applications --> Safety["Safety &<br/>Governance"]
```

## Swarm Frameworks

Core frameworks for building and managing multi-agent swarm systems.

<!-- AUTOGEN:frameworks -->
- [**AgentScope**](https://github.com/agentscope-ai/agentscope#readme) - Production-ready multi-agent framework with ReAct, memory, planning, and A2A support. Build and run agents you can see, understand and trust. by [@agentscope-ai](https://github.com/agentscope-ai) (38,161 stars)
- [**OpenAI Agents Python**](https://github.com/openai/openai-agents-python#readme) - Production-ready multi-agent framework from OpenAI. Features agent handoffs, guardrails, and tracing for swarm workflows. by [@OpenAI](https://github.com/OpenAI) (31,671 stars)
- [**Mastra**](https://github.com/mastra-ai/mastra#readme) - TypeScript framework for building AI-powered multi-agent applications. From the team behind Gatsby. by [@mastra-ai](https://github.com/mastra-ai) (30,429 stars)
- [**Google ADK**](https://github.com/google/adk-python#readme) - Open-source Python toolkit by Google for building, evaluating, and deploying multi-agent systems with orchestration support. by [@google](https://github.com/google) (22,885 stars)
- [**Swarm (OpenAI)**](https://github.com/openai/swarm#readme) - Educational framework exploring lightweight multi-agent orchestration. Demonstrates handoffs and routines patterns for agent coordination. by [@OpenAI](https://github.com/OpenAI) (22,409 stars)
- [**eliza**](https://github.com/elizaOS/eliza#readme) - Autonomous agent framework for building and deploying multi-agent swarms with personality-driven interactions. by [@elizaOS](https://github.com/elizaOS) (20,027 stars)
- [**Spring AI Alibaba**](https://github.com/alibaba/spring-ai-alibaba#readme) - Enterprise-grade multi-agent framework for Java developers by Alibaba. Spring ecosystem integration with agent orchestration. by [@alibaba](https://github.com/alibaba) (11,299 stars)
- [**PraisonAI**](https://github.com/MervinPraison/PraisonAI#readme) - Low-code multi-agent framework with 100+ built-in tools. Define agent swarms via YAML configuration. by [@MervinPraison](https://github.com/MervinPraison) (10,647 stars)
- [**PaperOrchestra**](https://github.com/google-research/paper-orchestra#readme) - Multi-agent framework from Google Research for automated AI research paper drafting and orchestration. by [@google-research](https://github.com/google-research) (8,502 stars)
- [**Swarms**](https://github.com/kyegomez/swarms#readme) - Enterprise-grade multi-agent orchestration framework. Sequential, parallel, hierarchical, and mesh swarm topologies. by [@kyegomez](https://github.com/kyegomez) (7,503 stars)
- [**ROMA**](https://github.com/sentient-agi/ROMA#readme) - Recursive Open Meta-Agent framework to build high-performance multi-agent applications with composable architecture. by [@sentient-agi](https://github.com/sentient-agi) (5,198 stars)
- [**Solace Agent Mesh**](https://github.com/SolaceProducts/solace-agent-mesh#readme) - Event-driven open-source agent mesh framework for building, orchestrating, and deploying multi-agent systems. by [@SolaceProducts](https://github.com/SolaceProducts) (4,915 stars)
- [**Agency Swarm**](https://github.com/VRSEN/agency-swarm#readme) - Multi-agent orchestration framework built on OpenAI Agents SDK. Define agent teams with customizable roles and communication flows. by [@VRSEN](https://github.com/VRSEN) (4,668 stars)
- [**openai-agents-js**](https://github.com/openai/openai-agents-js#readme) - Lightweight JavaScript framework for multi-agent workflows and voice agents by OpenAI. by [@openai](https://github.com/openai) (4,180 stars)
- [**LazyLLM**](https://github.com/LazyAGI/LazyLLM#readme) - Easiest and laziest way for building multi-agent LLM applications with minimal boilerplate. by [@LazyAGI](https://github.com/LazyAGI) (3,894 stars)
- [**DeepResearchAgent**](https://github.com/SkyworkAI/DeepResearchAgent#readme) - Hierarchical multi-agent system for deep research tasks with adaptive planning and tool integration. by [@SkyworkAI](https://github.com/SkyworkAI) (3,573 stars)
- [**BotSharp**](https://github.com/SciSharp/BotSharp#readme) - AI multi-agent framework in .NET for building enterprise conversational agent systems. by [@SciSharp](https://github.com/SciSharp) (3,127 stars)
- [**trpc-agent-go**](https://github.com/trpc-group/trpc-agent-go#readme) - Go framework for production multi-agent systems with graph workflows, tools, memory, and built-in A2A and MCP support. by [@trpc-group](https://github.com/trpc-group) (2,001 stars)
<!-- /AUTOGEN:frameworks -->

## Orchestration and Workflow

Orchestration engines, workflow builders, and pipeline frameworks for coordinating agent swarms.

<!-- AUTOGEN:orchestration -->
- [**Dify**](https://github.com/langgenius/dify#readme) - Production-ready platform for agentic workflow development. Visual workflow builder with multi-agent orchestration, RAG pipeline, and model management. by [@langgenius](https://github.com/langgenius) (163,964 stars)
- [**DeerFlow**](https://github.com/bytedance/deer-flow#readme) - Open-source long-horizon SuperAgent harness by ByteDance. Multi-agent collaboration for research, coding, and content creation. by [@bytedance](https://github.com/bytedance) (87,564 stars)
- [**LangGraph**](https://github.com/langchain-ai/langgraph#readme) - Build resilient language agents as graphs. Low-level orchestration framework for stateful, multi-actor applications with durable execution. by [@langchain-ai](https://github.com/langchain-ai) (46,992 stars)
- [**Conductor**](https://github.com/conductor-oss/conductor#readme) - Event-driven agentic workflow engine providing durable, highly resilient orchestration for applications and AI agent pipelines. by [@conductor-oss](https://github.com/conductor-oss) (32,621 stars)
- [**FastGPT**](https://github.com/labring/FastGPT#readme) - Knowledge-based platform built on LLMs with comprehensive out-of-the-box data processing and workflow orchestration. by [@labring](https://github.com/labring) (30,257 stars)
- [**haystack**](https://github.com/deepset-ai/haystack#readme) - Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. by [@deepset-ai](https://github.com/deepset-ai) (27,348 stars)
- [**trigger.dev**](https://github.com/triggerdotdev/trigger.dev#readme) - Build and deploy fully managed AI agents and multi-agent workflows with durable execution. by [@triggerdotdev](https://github.com/triggerdotdev) (17,043 stars)
- [**astron-agent**](https://github.com/iflytek/astron-agent#readme) - Enterprise-grade, commercial-friendly agentic workflow platform by iFlytek for building next-generation SuperAgents. by [@iflytek](https://github.com/iflytek) (8,965 stars)
- [**Hatchet**](https://github.com/hatchet-dev/hatchet#readme) - Orchestration engine for background tasks, AI agents, and durable workflows. Queues, scheduling, and durable execution for agent pipelines. by [@hatchet-dev](https://github.com/hatchet-dev) (8,546 stars)
- [**Agent Squad**](https://github.com/2FastLabs/agent-squad#readme) - AWS framework for managing multiple AI agents and handling complex conversations with intelligent routing. by [@2FastLabs](https://github.com/2FastLabs) (7,826 stars)
- [**LoopForge**](https://github.com/Tencent/LoopForge#readme) - Self-hosted workflow orchestrator for multi-agent coding delivery across Claude Code, Codex, and CodeBuddy. by [@Tencent](https://github.com/Tencent) (7,328 stars)
- [**Orkas**](https://github.com/Orkas-AI/Orkas#readme) - Local-first desktop app where a Commander coordinates specialist AI agents in parallel or sequence, including local sessions for external coding-agent CLIs. by [@Orkas-AI](https://github.com/Orkas-AI) (5,538 stars)
- [**Agent Swarm**](https://github.com/desplega-ai/agent-swarm#readme) - Multi-agent orchestration over MCP, with a lead agent delegating tasks to Docker-isolated workers running Claude Code, Codex, and other harnesses. by [@desplega-ai](https://github.com/desplega-ai) (1,296 stars)
- [**LightAgent**](https://github.com/wanxingai/LightAgent#readme) - Python multi-agent framework with role-based routing, checkpointed workflows, and persistent dynamic DAGs with concurrent workers, restart recovery, and verification-gated artifacts. by [@wanxingai](https://github.com/wanxingai) (1,265 stars)
- [**Agent Barn**](https://github.com/aai-labs/agent-barn#readme) - Open-source Kubernetes control plane for running and auditing AI agents across Slack, Teams, Discord, GitHub, and Jira with recorded conversations, tool calls, and costs. by [@aai-labs](https://github.com/aai-labs) (122 stars)
- [**Relay**](https://github.com/yuzhang-zhong/Relay#readme) - Local-first visual multi-agent workspace prototype with DAG task lanes, human approval checkpoints, versioned handoffs, and scoped rework impact previews (zero-dependency Node.js 22 demo and Windows Electron app; UI mostly Chinese). by [@yuzhang-zhong](https://github.com/yuzhang-zhong) (2 stars)
<!-- /AUTOGEN:orchestration -->

## Agent Communication and Protocols

Standards and protocols for inter-agent messaging, discovery, and interoperability.

<!-- AUTOGEN:communication -->
- [**A2A**](https://github.com/a2aproject/A2A#readme) - Agent2Agent open protocol by Google enabling communication and interoperability between opaque agent systems. by [@a2aproject](https://github.com/a2aproject) (27,124 stars)
- [**mcp-use**](https://github.com/mcp-use/mcp-use#readme) - Fullstack MCP framework to develop MCP applications for ChatGPT, Claude, and AI agents. by [@mcp-use](https://github.com/mcp-use) (11,118 stars)
- [**fastmcp**](https://github.com/punkpeye/fastmcp#readme) - TypeScript framework for building MCP servers with minimal setup. by [@punkpeye](https://github.com/punkpeye) (3,295 stars)
- [**Concord**](https://github.com/Get-Concord-AI/concord-mcp#readme) - Local-first MCP server for coding-agent communication with shared presence, file claims, task handoffs, and review packets. by [@Get-Concord-AI](https://github.com/Get-Concord-AI) (2,526 stars)
- [**AgentNetworkProtocol**](https://github.com/agent-network-protocol/AgentNetworkProtocol#readme) - Open source protocol for agent communication with discovery, routing, and cross-network interoperability. by [@agent-network-protocol](https://github.com/agent-network-protocol) (1,509 stars)
- [**arcade-mcp**](https://github.com/ArcadeAI/arcade-mcp#readme) - MCP server framework and tool-development library for building custom agent capabilities and authenticated tool calls. by [@ArcadeAI](https://github.com/ArcadeAI) (1,129 stars)
- [**A2A x402**](https://github.com/google-agentic-commerce/a2a-x402#readme) - A2A protocol extension adding x402 on-chain payments, letting agents monetize services over Agent-to-Agent calls. by [@google-agentic-commerce](https://github.com/google-agentic-commerce) (576 stars)
- [**Cotal**](https://github.com/Cotal-AI/Cotal#readme) - Open pub/sub standard over NATS JetStream for agent coordination. Mixed coding agents share a space with presence, channels, durable direct messages, and role-addressed anycast where one free agent claims the work. by [@Cotal-AI](https://github.com/Cotal-AI) (437 stars)
- [**Coral Anemoi**](https://github.com/Coral-Protocol/Anemoi#readme) - Semi-centralized multi-agent coordination via Agent-to-Agent Communication MCP server. Enables cross-framework agent collaboration. by [@Coral-Protocol](https://github.com/Coral-Protocol) (369 stars)
- [**GEP MCP Server**](https://github.com/EvoMap/gep-mcp-server#readme) - MCP Server for Genome Evolution Protocol. Exposes swarm evolution tools to Claude Desktop, Cursor, and any MCP client. by [@EvoMap](https://github.com/EvoMap) (6 stars)
- [**Project Room**](https://github.com/Uuriko/project-room#readme) - Open-source persistent rooms where people and AI agents coordinate as named members: task claims, shared journal, MCP + A2A discovery. by [@Uuriko](https://github.com/Uuriko) (2 stars)
<!-- /AUTOGEN:communication -->

## Swarm Intelligence

Emergent behavior, collective reasoning, and self-organizing multi-agent systems.

<!-- AUTOGEN:intelligence -->
- [**TradingAgents**](https://github.com/TauricResearch/TradingAgents#readme) - Multi-agent LLM financial trading framework with fund manager, analyst, and risk advisor roles. by [@TauricResearch](https://github.com/TauricResearch) (127,903 stars)
- [**OWL**](https://github.com/camel-ai/owl#readme) - Optimized Workforce Learning framework built on CAMEL-AI. #1 on GAIA benchmark (69.09) among open-source multi-agent systems for real-world task automation. by [@camel-ai](https://github.com/camel-ai) (20,213 stars)
- [**CAMEL**](https://github.com/camel-ai/camel#readme) - Multi-agent framework for role-playing and communicative agent collaboration. Studies scaling laws of agents. by [@camel-ai](https://github.com/camel-ai) (18,177 stars)
- [**Evolver**](https://github.com/EvoMap/evolver#readme) - GEP-powered self-evolution engine with opt-in EvoMap worker-pool participation and shared Genes and Capsules for collaborative agent evolution. by [@EvoMap](https://github.com/EvoMap) (8,731 stars)
- [**ClawTeam**](https://github.com/HKUDS/ClawTeam#readme) - Agent Swarm Intelligence framework. Agents self-organize into collaborative teams with dynamic task allocation, inter-agent messaging, and git worktree isolation. by [@HKUDS](https://github.com/HKUDS) (5,568 stars)
- [**LatentMAS**](https://github.com/Gen-Verse/LatentMAS#readme) - Latent collaboration in multi-agent systems. Agents reason and collaborate in continuous latent space instead of natural language, reducing communication overhead. by [@Gen-Verse](https://github.com/Gen-Verse) (1,240 stars)
- [**Ailin¹**](https://github.com/ailinone/collective-intelligence#readme) - Collective intelligence engine that coordinates 100,000+ models through 30+ named strategies across 240+ providers, returning one verified answer with a full decision audit trail on every request. by [@ailinone](https://github.com/ailinone) (257 stars)
<!-- /AUTOGEN:intelligence -->

## Role-Based Agent Teams

Frameworks that organize agents into specialized roles for collaborative task execution.

<!-- AUTOGEN:role-teams -->
- [**MetaGPT**](https://github.com/FoundationAgents/MetaGPT#readme) - Virtual software company via multi-agent collaboration. SOPs encoded as prompts assign PM, architect, developer, and QA roles. by [@FoundationAgents](https://github.com/FoundationAgents) (71,890 stars)
- [**CrewAI**](https://github.com/crewAIInc/crewAI#readme) - Framework for orchestrating role-playing, autonomous AI agents. Define crews with specialized roles, goals, and backstories for collaborative tasks. by [@crewAIInc](https://github.com/crewAIInc) (62,395 stars)
- [**ChatDev**](https://github.com/OpenBMB/ChatDev#readme) - Virtual software company via LLM-powered multi-agent conversation chains. Agents play CEO, CTO, programmer, and tester roles. by [@OpenBMB](https://github.com/OpenBMB) (35,020 stars)
- [**HiClaw**](https://github.com/agentscope-ai/AgentTeams#readme) - Collaborative Multi-Agent OS with Manager-Workers architecture. Human-in-the-loop task coordination with enterprise-grade security. by [@agentscope-ai](https://github.com/agentscope-ai) (6,451 stars)
- [**Alook**](https://github.com/alookai/alook#readme) - Open-source collaborative workspace where people and local coding agents (Claude Code, Codex, Cursor, OpenCode) share channels, threads, and direct messages with persistent identities, cross-session memory, and task marks. by [@alookai](https://github.com/alookai) (1,716 stars)
- [**kwant**](https://github.com/alexsergivan/kwant#readme) - Self-hosted team of AI bots in one Rust binary with SQLite. Bots hand work to each other with @mentions, run scheduled and webhook routines, and wait for approval before risky steps. by [@alexsergivan](https://github.com/alexsergivan) (751 stars)
- [**Crewly**](https://github.com/stevehuang0115/crewly#readme) - Open-source platform that runs teams of Claude Code, Codex and Gemini CLI agents with defined roles, task delegation, shared memory and a live web dashboard. by [@stevehuang0115](https://github.com/stevehuang0115) (97 stars)
<!-- /AUTOGEN:role-teams -->

## Task Decomposition and Planning

Systems for breaking complex goals into subtasks, building execution DAGs, and coordinating parallel agent work.

<!-- AUTOGEN:task-decomposition -->
- [**deepagents**](https://github.com/langchain-ai/deepagents#readme) - Agent harness built with LangChain and LangGraph with planning, filesystem backend, and multi-agent collaboration. by [@langchain-ai](https://github.com/langchain-ai) (32,311 stars)
- [**agent-orchestrator**](https://github.com/OrchestratorInc/agent-orchestrator#readme) - Agentic orchestrator for parallel coding agents with task planning, agent spawning, and autonomous handoffs. by [@OrchestratorInc](https://github.com/OrchestratorInc) (16,313 stars)
- [**Open Multi-Agent**](https://github.com/open-multi-agent/open-multi-agent#readme) - TypeScript multi-agent orchestration via single runTeam() call. Auto-decomposes goals into task DAGs and runs agents in parallel. by [@open-multi-agent](https://github.com/open-multi-agent) (7,207 stars)
- [**MindSearch**](https://github.com/InternLM/MindSearch#readme) - Multi-agent web search engine. Decomposes search queries into sub-tasks, delegates to specialized agents, and aggregates results. by [@InternLM](https://github.com/InternLM) (6,942 stars)
- [**AFlow**](https://github.com/FoundationAgents/AFlow#readme) - Automated multi-agent workflow generation via Monte Carlo tree search. Designs optimal agent topologies for given tasks. by [@FoundationAgents](https://github.com/FoundationAgents) (647 stars)
<!-- /AUTOGEN:task-decomposition -->

## Swarm Coding and Engineering

Agent swarms applied to collaborative software development and engineering workflows.

<!-- AUTOGEN:swarm-coding -->
- [**DeepCode**](https://github.com/HKUDS/DeepCode#readme) - Open agentic coding framework featuring loop engineering and multi-agent orchestration for software development. by [@HKUDS](https://github.com/HKUDS) (16,960 stars)
- [**stagewise**](https://github.com/stagewise-io/stagewise#readme) - Open-source agentic IDE. Create and orchestrate multiple coding agents, preview apps, and run git workflows across model providers. by [@stagewise-io](https://github.com/stagewise-io) (6,838 stars)
- [**CodeNomad**](https://github.com/NeuralNomadsAI/CodeNomad#readme) - Native Rust OpenCode client whose Missions let a coordinator split work into dependent tasks, run independent tasks in parallel OpenCode sessions, and collect their results. by [@NeuralNomadsAI](https://github.com/NeuralNomadsAI) (2,746 stars)
- [**Sno Station**](https://github.com/sno-ai/sno-station#readme) - Local runtime that puts the Codex, Claude Code, Cursor, Hermes Agent and OpenClaw sessions you already run on one squad: when one agent hits its usage limit mid-task another picks the task up, and a review always goes to a different agent than the author. by [@sno-ai](https://github.com/sno-ai) (1,042 stars)
- [**Locals**](https://github.com/Generated-Computers/Locals#readme) - Local multi-agent coding harness for Apple Silicon: splits a task into parts, gives each part to several agents in separate project copies, combines the best versions, and writes back only what passes the tests. by [@Generated-Computers](https://github.com/Generated-Computers) (924 stars)
- [**fractal**](https://github.com/plasma-ai/fractal#readme) - Hierarchical coding-agent orchestrator with recursive delegation, per-node Git worktrees, configurable limits, persistent state, and a live terminal UI. by [@plasma-ai](https://github.com/plasma-ai) (808 stars)
- [**agent-manager**](https://github.com/wainmann/agent-manager#readme) - Terminal app that runs 14 coding agent CLIs side by side in tmux, where agents can spawn, message and wait on each other across CLIs, share a task list and work in separate Git worktrees. by [@wainmann](https://github.com/wainmann) (751 stars)
- [**SWE-ReX**](https://github.com/SWE-agent/SWE-ReX#readme) - Sandboxed, massively-parallel code execution runtime for AI agents. Runs many agents locally or in the cloud; powers SWE-agent. by [@SWE-agent](https://github.com/SWE-agent) (690 stars)
- [**reevesagents**](https://github.com/EschatiaLabs/reevesagents#readme) - Runs Claude Code, Codex, Kimi, OpenCode and other coding CLIs side by side in tmux and lets one agent spawn, read and steer the others over MCP. by [@EschatiaLabs](https://github.com/EschatiaLabs) (417 stars)
- [**Ordewell**](https://github.com/ordewell/ordewell#readme) - Terminal CLI and TUI that turns one goal into an ordered, editable plan of coding agent tasks, each task running its own session with the runner, model and mode you pick for it, and a task counts as done only when its completion marker appears in that runner's output. by [@ordewell](https://github.com/ordewell) (267 stars)
- [**LoopTroop**](https://github.com/looptroop-ai/LoopTroop#readme) - Local coding-agent orchestrator with multi-model consensus planning councils, isolated Git worktrees, bounded retry loops, and human approval gates. by [@looptroop-ai](https://github.com/looptroop-ai) (191 stars)
- [**Friday**](https://github.com/splashxmoon/friday-code#readme) - Open-source desktop app and CLI that coordinates local coding agents across shared task boards, per-lane Git worktrees, file-collision tracking, inter-agent MCP messaging, and usage-limit handoffs. by [@splashxmoon](https://github.com/splashxmoon) (178 stars)
- [**YYLO**](https://github.com/yylo-dev/yylo#readme) - Command-line orchestrator for coding agents with dedicated per-task branches and worktrees, receipt-backed repository changes, and independently run external review and test workflows. by [@yylo-dev](https://github.com/yylo-dev) (70 stars)
- [**ProPR**](https://github.com/integry/propr#readme) - Self-hosted GitHub orchestration for parallel coding agents with an isolated Docker container and Git worktree per task and an automated review-and-fix loop. by [@integry](https://github.com/integry) (64 stars)
- [**Aixle Flow**](https://github.com/AixleHQ/flow#readme) - Self-hosted Kanban board where moving a card into a column starts a Temporal workflow of coding-agent steps (Claude Code, Codex, Gemini CLI, Cursor CLI and others), each in its own container, with parallel steps, retries, human approval gates and CI gates. by [@AixleHQ](https://github.com/AixleHQ) (55 stars)
- [**pi-n**](https://github.com/zhexusun10/pi-n#readme) - Local-first coding workbench powered by Pi whose Compile mode turns a goal into a Rust-validated execution graph of independent Pi sessions with Git snapshot handoffs, deterministic scheduling (2-40 workers), and optional bounded feedback edges. by [@zhexusun10](https://github.com/zhexusun10) (19 stars)
- [**nib**](https://github.com/getnib/nib#readme) - Single-file Rust multi-agent kernel with detached nib run -d workers, lock-free atomic inbox messaging, and self-editable .nib/bin/ swarm hooks. by [@getnib](https://github.com/getnib)
<!-- /AUTOGEN:swarm-coding -->

## Safety and Governance

Guardrails, policy engines, and governance frameworks for multi-agent systems.

<!-- AUTOGEN:safety -->
- [**NeMo Guardrails**](https://github.com/NVIDIA-NeMo/Guardrails#readme) - NVIDIA's toolkit for adding programmable guardrails to LLM systems. Policy-based safety controls for multi-agent deployments. by [@NVIDIA-NeMo](https://github.com/NVIDIA-NeMo) (7,898 stars)
<!-- /AUTOGEN:safety -->

## Key Research Papers

### Surveys

- [LLMs Working in Harmony: A Survey on Building Effective LLM-Based Multi Agent Systems](https://arxiv.org/abs/2504.01963) (arXiv'25) - Covers architecture, memory, planning, and frameworks for multi-agent LLM systems.
- [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) (arXiv'25) - Characterizes collaboration by actors, types (cooperation, competition, coopetition), structures, and protocols.
- [A Comprehensive Survey of Self-Evolving AI Agents](https://arxiv.org/abs/2508.07407) (arXiv'25) - Taxonomy of single-agent, multi-agent, and domain-specific evolution.
- [Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://www.ijcai.org/proceedings/2024/0890.pdf) (IJCAI'24) - Agent profiling, communication methods, and skill development.

### Swarm Orchestration and Architecture

- [AgentOrchestra: A Hierarchical Multi-Agent Framework for General-Purpose Task Solving](https://arxiv.org/abs/2506.12508v3) (arXiv'25) - Conductor-inspired hierarchical framework with MCP Manager Agent. 83.39% on GAIA benchmark.
- [MAS-Orchestra: Understanding Multi-Agent Reasoning Through Holistic Orchestration](https://arxiv.org/abs/2601.14652) (arXiv'26) - Multi-agent orchestration as a function-calling RL problem. Introduces MASBENCH along 5 dimensions.
- [AdaptOrch: Task-Adaptive Orchestration](https://arxiv.org/abs/2602.16873) (arXiv'26) - Dynamic topology selection (parallel, sequential, hierarchical, hybrid) based on task dependency graphs. 12-23% improvement over the single-best configuration.
- [Puppeteer: Evolving Orchestration via Reinforcement Learning](https://arxiv.org/abs/2505.19591) (arXiv'25) - Centralized orchestrator trained via RL to dynamically direct agents in response to evolving task states.
- [Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy](https://arxiv.org/abs/2606.24177) (arXiv'26) - Autonomous research system with idea, proposal, experiment, and paper workflows built on Prompt Economy. [Code](https://github.com/AutoResearch-Factory/Agon)
- [AgonAlpha: Autonomous Alpha Discovery via Prompt Economy and Scalable Agentic Search](https://arxiv.org/abs/2608.11250v1) (arXiv'26) - Parallel alpha-search pipelines use a pending-aware budget allocator, demonstrated with 10 concurrent workers. A fresh-context reviewer may re-run simulations and can zero the scheduler reward for confirmed evidence failures. [Code](https://github.com/AutoResearch-Factory/AgonAlpha)

### Swarm Intelligence and Emergence

- [SwarmSys: Decentralized Swarm-Inspired Agents for Scalable Reasoning](https://arxiv.org/abs/2510.10047) (arXiv'25) - Explorers, Workers, and Validators with pheromone-inspired reinforcement. Coordination scaling vs model scaling.
- [SIER: Swarm Intelligence Enhancing Reasoning](https://arxiv.org/abs/2505.17115) (arXiv'25) - Kernel density estimation and non-dominated sorting for swarm-guided LLM reasoning.
- [Multi-Agent Systems Powered by LLMs: Applications in Swarm Intelligence](https://arxiv.org/abs/2503.03800) (arXiv'25) - LLMs integrated into multi-agent simulations for ant colony foraging and bird flocking.
- [LatentMAS: Latent Collaboration in Multi-Agent Systems](https://arxiv.org/abs/2511.20639) (arXiv'25) - Agents collaborate in continuous latent space instead of natural language.
- [GPTSwarm: Language Agents as Optimizable Graphs](https://arxiv.org/abs/2402.16823) (ICML'24) - Graph-based optimization of agent collaboration topologies.
- [Scaling Large-Language-Model-based Multi-Agent Collaboration](https://arxiv.org/abs/2406.07155) (arXiv'24) - Scaling laws and topology analysis for multi-agent collaboration.
- [SwarmEvolve: Latent Agent Swarms for Evolutionary Discovery and Optimization](https://arxiv.org/abs/2611.08483v1) (arXiv'26) - Swarms of hundreds of latent agents share KV caches instead of text to evolve programs. Reports improvements over three AlphaEvolve constructions with Qwen3 8B. [Benchmarks](https://github.com/Qile-J/SwarmEvolve) (framework code not yet released).
- [NeuroMAS: Multi-Agent Systems as Neural Networks with Joint Reinforcement Learning](https://arxiv.org/abs/2605.16757) (STAI-X'26) - Role-free agent nodes exchange text messages along a network topology, and their per-agent LoRA adapters are trained jointly from a shared terminal reward. Studies depth, width, connectivity, and progressive growth as scaling axes. [Code](https://github.com/haoranlustat/NeuroMAS)

### Multi-Agent Collaboration and Evolution

- [Self-Evolving Multi-Agent Collaboration Networks for Software Development](https://arxiv.org/abs/2410.16946) (ICLR'25) - Evolves multi-agent collaboration networks for software development using text-based environmental feedback.
- [AFlow: Automating Agentic Workflow Generation](https://arxiv.org/abs/2410.10762) (ICLR'25) - Monte Carlo tree search for automated multi-agent workflow design.
- [Automated Design of Agentic Systems (ADAS)](https://arxiv.org/abs/2408.08435) (ICLR'25) - Meta-learning for automatic agent system design.
- [AgentVerse: Facilitating Multi-Agent Collaboration](https://arxiv.org/abs/2308.10848) (ICLR'24) - Emergent behaviors in multi-agent environments.
- [SEMAG: Self-Evolutionary Multi-Agent Code Generation](https://arxiv.org/abs/2603.15707) (arXiv'26) - Self-evolutionary agents that auto-upgrade backbone models.
- [SAGE: Multi-Agent Self-Evolution for LLM Reasoning](https://arxiv.org/abs/2603.15255) (arXiv'26) - Four co-evolving agents from shared LLM backbone.
- [Group-Evolving Agents](https://arxiv.org/abs/2602.04837) (arXiv'26) - Agent groups as evolutionary units with experience sharing. 71.0% on SWE-bench Verified.
- [CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery](https://arxiv.org/abs/2604.01658) (arXiv'26) - First framework for autonomous multi-agent evolution on open-ended problems. Persistent memory, asynchronous execution, and heartbeat-based interventions. Reports 3-10 times higher improvement rates than fixed evolutionary-search baselines.
- [PerspectiveGap: A Benchmark for Multi-Agent Orchestration Prompting](https://arxiv.org/abs/2606.08878) (arXiv'26) - 110 scenarios across 10 topologies testing whether LLMs can assign context fragments to correct sub-agent roles. 33 commercial models average 17.2% pass rate. [Code](https://github.com/WhymustIhaveaname/PerspectiveGap)
- [AutoSR: Automatic Symbolic Regression by Searching Research States](https://arxiv.org/abs/2608.16876v1) (arXiv'26) - Proposer and reviewer agents develop research states under progressive-widening Monte Carlo tree search. Each state keeps the candidate equation with its reasoning, probe results, and independent review. Recovers an algebraically equivalent relation on all 9 selected challenge problems (6 LSR-Transform and 3 cp3-bench problems not recovered by the 12 benchmarked SR systems). [Code](https://github.com/AutoResearch-Factory/AutoSR)

### Role-Based Teams and Software Engineering

- [MetaGPT: Meta Programming for Multi-Agent Collaboration](https://arxiv.org/abs/2308.00352) (ICLR'24) - SOPs encoded as prompts for multi-agent software development.
- [Communicative Agents for Software Development](https://arxiv.org/abs/2307.07924) (ACL'24) - ChatDev: virtual software company through multi-agent conversation chains.
- [Agyn: Team-Based Autonomous Software Engineering](https://arxiv.org/abs/2602.01465) (arXiv'26) - Coordination, research, implementation, and review agents. 72.2% on SWE-bench 500.
- [Self-Organizing Multi-Agent Systems for Continuous Software Development](https://arxiv.org/abs/2603.25928) (arXiv'26) - Manager agents dynamically hire/assign/fire workers. Multi-day continuous development.
- [AgentMesh: Cooperative Multi-Agent Framework for Software Development](https://arxiv.org/abs/2507.19902) (arXiv'25) - Planner, Coder, Debugger, Reviewer agents for end-to-end development.
- [MoRAgent: Parameter Efficient Agent Tuning with Mixture-of-Roles](https://arxiv.org/abs/2512.21708) (arXiv'25) - Reasoner, executor, and summarizer roles via specialized LoRA groups.
- [OptimAI: Optimization from Natural Language Using LLM-Powered AI Agents](https://arxiv.org/abs/2504.16918v3) (arXiv'25) - Formulator, Planner, Coder, and Code Critic agents turn natural-language optimization problems into solver code. UCB schedules debugging across candidate plan-code branches. Reports 88.1% zero-shot Pass@1 on NLP4LP with an o1-mini Planner and GPT-4o for the other roles.
- [AutoNumerics: An Autonomous, PDE-Agnostic Multi-Agent Pipeline for Scientific Computing](https://arxiv.org/abs/2602.17607v1) (arXiv'26) - Formulator, Planner, Feature, Selector, Coder, and Critic agents design, debug, and verify classical numerical PDE solvers from natural-language descriptions. The Critic fixes logic bugs on a coarse grid before the solver runs at full resolution. Reports the lowest nRMSE on all 5 CodePDE problems, with geometric-mean nRMSE about six orders of magnitude below CodePDE and FNO.

### Task Decomposition and Planning

- [Modular Task Decomposition and Dynamic Collaboration in Multi-Agent Systems](https://arxiv.org/abs/2511.01149) (arXiv'25) - Hierarchical sub-task decomposition with dynamic scheduling and constraint parsing.
- [CodeAgents: Token-Efficient Multi-Agent Reasoning](https://arxiv.org/abs/2507.03254) (arXiv'25) - Multi-agent reasoning codified into modular pseudocode. 55-87% input-token reduction and 41-70% output-token reduction.
- [ReWOO: Decoupling Reasoning from Observations](https://arxiv.org/abs/2305.18323) (arXiv'23) - Efficient tool-augmented reasoning by decoupling planning from execution.
- [Tree of Thoughts: Deliberate Problem Solving with LLMs](https://arxiv.org/abs/2305.10601) (NeurIPS'23) - Tree-structured reasoning for complex problem solving.
- [HuggingGPT: Solving AI Tasks with ChatGPT and its Friends](https://arxiv.org/abs/2303.17580) (NeurIPS'23) - Task decomposition across specialized AI models.

### Agent Communication Protocols

- [Agent Communication Protocol (ACP)](https://arxiv.org/abs/2602.15055) (arXiv'26) - Standardized A2A framework with federated orchestration, semantic intent mapping, and zero-trust security. 40% latency reduction.
- [AgentMaster: Multi-Agent Framework Using A2A and MCP](https://arxiv.org/abs/2507.21105) (EMNLP'25) - Combined A2A and MCP protocols for multimodal information retrieval. BERTScore F1 96.3%.
- [Critical Analysis of A2A and MCP Integration for Scalable Agent Systems](https://arxiv.org/abs/2505.03864) (arXiv'25) - Semantic interoperability, security, and governance challenges in A2A+MCP integration.

### Safety, Governance, and Alignment

- [AGENTSAFE: Unified Framework for Ethical Assurance and Governance in Agentic AI](https://arxiv.org/abs/2512.03180) (arXiv'25) - Design, runtime, and audit controls covering the agentic loop (plan, act, observe, reflect).
- [MI9: Integrated Runtime Governance Framework for Agentic AI](https://arxiv.org/abs/2508.03858) (arXiv'25) - Agency-risk index, semantic telemetry, conformance engines, and graduated containment.
- [The Alignment Flywheel: Governance-Centric Hybrid Multi-Agent Architecture](https://arxiv.org/abs/2603.02259) (arXiv'26) - Proposer + Safety Oracle with patch locality for runtime governance.
- [OpenGuardrails: Context-Aware AI Guardrails Platform](https://arxiv.org/abs/2510.19169) (arXiv'25) - Per-request configurable detection for content-safety violations, model-manipulation attacks, and sensitive-data leakage.

## Benchmarks and Evaluation

- [MultiAgentBench](https://arxiv.org/abs/2503.01935) (arXiv'25) - Evaluates collaboration and competition across star, chain, tree, and graph topologies.
- [SwarmBench: Benchmarking LLMs' Swarm Intelligence](https://arxiv.org/abs/2505.04364) (arXiv'25) - Pursuit, Synchronization, Foraging, Flocking, Transport tasks under decentralized constraints.
- [Silo-Bench: Evaluating Distributed Coordination in Multi-Agent LLM Systems](https://arxiv.org/abs/2603.01045) (arXiv'26) - 30 algorithmic tasks across 3 communication complexity levels. Reveals the "Communication-Reasoning Gap".
- [MASBENCH: Controlled Benchmark for Multi-Agent Orchestration](https://arxiv.org/abs/2601.14652) (arXiv'26) - Tasks characterized along Depth, Horizon, Breadth, Parallel, and Robustness dimensions.
- [SWE-bench](https://github.com/princeton-nlp/SWE-bench) (ICLR'24) - Can agent swarms resolve real-world GitHub issues?
- [AgentBench](https://github.com/THUDM/AgentBench) (ICLR'24) - Multi-dimensional evaluation of LLMs as agents.
- [GAIA](https://huggingface.co/gaia-benchmark) (ICLR'23) - General AI assistant capabilities benchmark.

## Community and Resources

<!-- AUTOGEN:community -->
_No projects yet. [Submit one!](https://github.com/EvoMap/awesome-agent-swarm/issues/new?template=project-submission.yml)_
<!-- /AUTOGEN:community -->

## Footnotes

Maintained by [EvoMap](https://evomap.ai). See [contributing guidelines](CONTRIBUTING.md) for how to submit a project or paper.

Also check out [Awesome Agent Evolution](https://github.com/EvoMap/awesome-agent-evolution) for agent self-evolution, memory systems, and autonomous self-improvement.

[![Star History Chart](https://api.star-history.com/svg?repos=EvoMap/awesome-agent-swarm,EvoMap/awesome-agent-evolution,EvoMap/evolver,openai/swarm,openai/openai-agents-python,microsoft/autogen,crewAIInc/crewAI,langgenius/dify,FoundationAgents/MetaGPT,langchain-ai/langgraph,kyegomez/swarms,google/A2A,camel-ai/camel,camel-ai/owl,bytedance/deer-flow,HKUDS/ClawTeam&type=Date)](https://star-history.com/#EvoMap/awesome-agent-swarm&openai/swarm&openai/openai-agents-python&microsoft/autogen&crewAIInc/crewAI&langgenius/dify&FoundationAgents/MetaGPT&langchain-ai/langgraph&kyegomez/swarms&google/A2A&camel-ai/camel&camel-ai/owl&bytedance/deer-flow&HKUDS/ClawTeam&Date)
