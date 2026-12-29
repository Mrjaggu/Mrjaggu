# Ajay Jangid

**AI Architect · AVP, AI & GenAI Engineering at Axis Bank · Mumbai**

I design and ship production AI for banking: voice analytics, retrieval and agents, running on self-hosted GPUs inside an air-gapped network. I have been putting machine learning into production since 2018.

[Portfolio](https://mrjaggu.github.io/about_me/) · [LinkedIn](https://www.linkedin.com/in/ajayjangid21/) · [Medium](https://medium.com/@jangidajay271) · [Email](mailto:jangidajay271@gmail.com)

## In production

**Call Analytics Intelligence Platform, Axis Bank.** Turns every contact-centre call into intent, sentiment, compliance flags and a 20-parameter quality score.

- **Scale:** 1.2M+ calls a month, 18,000+ agents, 60K+ inference requests a day, 99.9% SLA
- **Architecture:** a config-driven router puts self-hosted and API models behind one interface, with fallback chains for both speech and LLMs
- **Quality gate:** scoring changes ship only after a Cohen's κ check against human auditors

The code is private. The [portfolio](https://mrjaggu.github.io/about_me/#systems) walks through the design.

## Open source

| Project | What it does | Proof |
|---|---|---|
| **[IR-Agentic-Scanner](https://github.com/Mrjaggu/IR-Agentic-Scanner)**<br>[Live demo](https://ir-agentic-scanner.vercel.app/) | LangGraph agents that forecast what analysts will ask on a bank's earnings call, with cited evidence from past transcripts | Walk-forward backtest over 17 Axis Bank quarters: 81% topic recall, against 77% for a most-asked-topics baseline. Covers three banks |
| **[Agentic AI Architect](https://github.com/Mrjaggu/agentic-ai-architect-learning)**<br>[Read it](https://mrjaggu.github.io/agentic-ai-architect-learning/) | A free course on designing, securing and evaluating enterprise agent platforms | 43 chapters, plus a [banking agent](https://github.com/Mrjaggu/agentic-ai-architect-learning/tree/main/bank-agent) you build and test. Its revised router passes 39 of 41 synthetic cases, up from 25 |
| **[The RAG Architect's Handbook](https://github.com/Mrjaggu/RAG-learning)**<br>[Read it](https://mrjaggu.github.io/RAG-learning/) | Retrieval-augmented generation from first principles to production | 28 lessons, including a production case study on AWS |

## Recent writing

- [Agent Governance & Control: The Real Bottleneck in Agentic AI's Next Phase](https://medium.com/@jangidajay271/agent-governance-control-the-real-bottleneck-in-agentic-ais-next-phase-7319818a0cf1)
- [Sovereign AI: Why "Where Your Model Runs" Became a Boardroom Question](https://medium.com/@jangidajay271/sovereign-ai-why-where-your-model-runs-became-a-boardroom-question-c87080f33997)
- [Under the Hood: What Actually Made an AI-Powered IR System Work](https://medium.com/@jangidajay271/under-the-hood-what-actually-made-an-ai-powered-ir-system-work-part-2-of-2-ab371ff9b2f5)

## Stack

**Agents and retrieval:** LangGraph, CrewAI, LangChain, hybrid search, reranking, knowledge graphs<br>
**Inference and speech:** vLLM, Triton, quantization, prefix caching, Whisper and Indic speech recognition<br>
**Platform:** Python, FastAPI, PyTorch, Kubernetes, SageMaker, MLflow, Kafka

## Work with me

I take on a small number of consulting and freelance projects in GenAI, RAG, agents and voice AI. [Book a call](https://topmate.io/ajay_jangid14/) or [email me](mailto:jangidajay271@gmail.com).
