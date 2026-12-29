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

- [AI Agent Memory: What to Remember, What to Forget, and What Never to Store](https://medium.com/@jangidajay271/ai-agent-memory-what-to-remember-what-to-forget-and-what-never-to-store-cf3006fe4efd)
- [Agentic RAG, Explained: Let the AI Agent Choose How to Retrieve](https://medium.com/@jangidajay271/agentic-rag-explained-let-the-ai-agent-choose-how-to-retrieve-c8850c225679)
- [Why Banks Can't Deploy AI Agents Like Startups](https://medium.com/@jangidajay271/why-banks-cant-deploy-ai-agents-like-startups-adfc0aec0c38)

## Stack

**Agents and retrieval:** LangGraph, CrewAI, LangChain, hybrid search, reranking, knowledge graphs<br>
**Inference and speech:** vLLM, Triton, quantization, prefix caching, Whisper and Indic speech recognition<br>
**Platform:** Python, FastAPI, PyTorch, Kubernetes, SageMaker, MLflow, Kafka

## Work with me

I take on a small number of consulting and freelance projects in GenAI, RAG, agents and voice AI. [Book a call](https://topmate.io/ajay_jangid14/) or [email me](mailto:jangidajay271@gmail.com).
