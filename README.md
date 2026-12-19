<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:1f6feb,100:70a5fd&height=210&section=header&text=Yash%20Bhosale&fontColor=ffffff&fontSize=54&fontAlignY=36&desc=AI%20Engineer%20%C2%B7%20RAG%20%C2%B7%20Agents%20%C2%B7%20LLM%20Evaluation&descSize=19&descAlignY=58&animation=fadeIn" width="100%" alt="Yash Bhosale: AI Engineer working on RAG, agents and LLM evaluation" />

<p>
  <a href="mailto:bhosaleyash789@gmail.com"><img src="https://img.shields.io/badge/Email_me-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://linkedin.com/in/yashbhosale789"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://yashbhosale789.github.io/"><img src="https://img.shields.io/badge/Portfolio-1f6feb?style=for-the-badge" alt="Portfolio site" /></a>
  <a href="https://yash-pkb-rag.duckdns.org"><img src="https://img.shields.io/badge/Try_the_live_demo-2ea043?style=for-the-badge" alt="Live demo of Personal Knowledge OS" /></a>
</p>

</div>

## 👋 Hi, I'm Yash

I'm an AI Engineer based in Bengaluru. I build chatbots and agents that answer from your own documents and show their sources. Then I test them properly, with question sets, metrics and checks that flag it when quality drops.

My favourite problem is the one where you have a pile of documents and a chatbot that confidently makes things up. I build the version that shows its sources, says "the documents don't say" when they don't, and comes with numbers you can check.

## 🧰 What I work on

- **RAG over private documents:** hybrid search, reranking, answers with citations, and a refusal when the evidence isn't there.
- **Agent workflows:** LangGraph agents with tool use, retries and step limits, tested without needing an API key.
- **Evals that catch regressions:** question sets, retrieval metrics, LLM judges, and a CI check that fails when quality drops.
- **Getting it live on a small budget:** Docker, AWS EC2, deploys with health checks and rollback, tracing and metrics.

## 🚀 Things I've built

<p align="center">
  <img src="https://img.shields.io/badge/Recall@3-0.88-1f6feb?style=for-the-badge" alt="Recall at 3: 0.88" />
  <img src="https://img.shields.io/badge/MRR-0.83-1f6feb?style=for-the-badge" alt="MRR 0.83" />
  <img src="https://img.shields.io/badge/Median_latency-2.4_s-1f6feb?style=for-the-badge" alt="Median latency 2.4 seconds" />
</p>

<!-- DEMO GIF is switched off because assets/demo.gif does not exist yet. To switch it on:
  1. Record the live demo with ScreenToGif (about 15 seconds, 720 px wide, 10-15 fps, under 10 MB).
     Ask: "Where is the spare tyre located in an Aventro Sedan?"  -> cited answer.
     Then ask: "What is the warranty period for an Aventro Sedan?"  -> it should abstain.
     (Both come from your golden dataset; the second is labelled unanswerable.)
  2. Save the file as assets/demo.gif in this repo.
  3. In the block below, delete the line with only the opening comment marker and the line with only the closing one. Keep the img tag.
-->
<!--
<p align="center">
  <img src="assets/demo.gif" width="720" alt="Personal Knowledge OS answering a question with citations, then refusing one the documents can't answer" />
</p>
-->

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧠 <a href="https://github.com/yashbhosale789/Personal-Knowledge-RAG">Personal Knowledge OS</a></h3>
      <p><strong>Ask questions over a library of PDFs. Get a cited answer, or an honest "the documents don't say."</strong> Built solo, production-style.</p>
      <p><a href="https://github.com/yashbhosale789/Personal-Knowledge-RAG/actions/workflows/tests.yml"><img src="https://github.com/yashbhosale789/Personal-Knowledge-RAG/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a></p>
      <ul>
        <li>Recall@3 <strong>0.88</strong>, MRR <strong>0.83</strong> on 71 labelled questions over 236 PDFs</li>
        <li>Refuses when the evidence is thin; a second model checks every citation</li>
        <li>Runs on a 2 GiB AWS EC2 box, with deploy-on-merge, automatic rollback, Prometheus + Grafana and an eval gate in CI</li>
        <li>Still imperfect: on my 20-question check it wrongly answered 1 of 2 questions it should have refused, and wrongly refused 3 of 18 it could answer</li>
      </ul>
      <p><code>FastAPI</code> <code>ChromaDB</code> <code>Redis</code> <code>React</code> <code>Docker</code> <code>AWS</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📏 <a href="https://github.com/yashbhosale789/rag-eval-kit">rag-eval-kit</a></h3>
      <p><strong>A small tool to measure any RAG system.</strong> You write two functions, <code>retrieve()</code> and <code>answer()</code>, and it does the rest.</p>
      <p><a href="https://github.com/yashbhosale789/rag-eval-kit/actions/workflows/tests.yml"><img src="https://github.com/yashbhosale789/rag-eval-kit/actions/workflows/tests.yml/badge.svg" alt="Tests" /></a></p>
      <ul>
        <li>Retrieval metrics with no LLM calls; an LLM judge for faithfulness, correctness and relevancy, with a check on the judge itself</li>
        <li><code>compare</code> tells you whether a gain is real or noise (paired bootstrap + sign test)</li>
        <li><code>gate</code> fails CI on a regression; runs resume where they stopped, which suits free-tier quotas</li>
      </ul>
      <p><code>Python</code> <code>CLI</code> <code>no dependencies in the core</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖼️ <a href="https://github.com/yashbhosale789/multimodal-rag">multimodal-rag</a></h3>
      <p><strong>A chatbot that reads charts and connects facts across documents.</strong></p>
      <ul>
        <li>A vision model describes every chart, so numbers that only exist as a bar become answerable</li>
        <li>A Neo4j graph links related facts: 13/15 right vector-only vs 14/15 with the graph, on its own small synthetic answer key</li>
        <li>LangGraph loop that grades what it found, then rewrites the query, searches the web, or falls back</li>
        <li>Prompt-injection guard, PII masking, audit log</li>
      </ul>
      <p><code>LangGraph</code> <code>Pinecone</code> <code>Neo4j</code> <code>Gemini</code> <code>Streamlit</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 <a href="https://github.com/yashbhosale789/agentic-rag">agentic-rag</a></h3>
      <p><strong>A LangGraph agent that writes its own searches and checks its own results.</strong></p>
      <ul>
        <li>If the retrieved chunks miss, a grader sends the agent back to search again (corrective RAG)</li>
        <li>Capped at 6 steps; routing is tested with a stubbed LLM, so no API key is needed</li>
      </ul>
      <p><code>LangGraph</code> <code>LangChain</code> <code>Groq</code> <code>ChromaDB</code> <code>BM25</code></p>
      <p>Part of a ladder: <a href="https://github.com/yashbhosale789/naive-rag">naive</a> → <a href="https://github.com/yashbhosale789/advanced-rag">advanced</a> → agentic → Personal Knowledge OS, compared in <a href="https://github.com/yashbhosale789/rag-benchmarks">rag-benchmarks</a>.</p>
    </td>
  </tr>
</table>

## 🔭 What I'm working on now

- **[AI Software Engineer](https://github.com/yashbhosale789/ai-software-engineer):** a GitHub service where a team of specialised agents reviews pull requests and only posts findings that come with evidence and survive a second check. It's early: the product definition and architecture are done, and there's nothing to run yet.
- **Exploring:** MCP and tool integrations, multi-agent orchestration, graph-based retrieval.

## 🛠️ Tech stack

<div align="center">

### Languages

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
</p>

### LLM and agent frameworks

<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/LlamaIndex-6B46C1?style=for-the-badge" alt="LlamaIndex" />
  <img src="https://img.shields.io/badge/MCP-111111?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/Sentence_Transformers-0B7285?style=for-the-badge" alt="Sentence Transformers" />
</p>

### Model providers and local inference

<p>
  <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" alt="Groq" />
  <img src="https://img.shields.io/badge/OpenRouter-6467F2?style=for-the-badge&logo=openrouter&logoColor=white" alt="OpenRouter" />
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=for-the-badge" alt="OpenAI API" />
  <img src="https://img.shields.io/badge/Ollama-111111?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
</p>

### Retrieval, vector and graph stores

<p>
  <img src="https://img.shields.io/badge/ChromaDB-5B4BDB?style=for-the-badge" alt="ChromaDB" />
  <img src="https://img.shields.io/badge/Pinecone-0B3D2E?style=for-the-badge" alt="Pinecone" />
  <img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j" />
  <img src="https://img.shields.io/badge/Redis_Stack-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis Stack" />
  <img src="https://img.shields.io/badge/BM25-37474F?style=for-the-badge" alt="BM25" />
  <img src="https://img.shields.io/badge/BGE_embeddings-0F766E?style=for-the-badge" alt="BGE embeddings" />
  <img src="https://img.shields.io/badge/Cross--encoder_rerankers-7C3AED?style=for-the-badge" alt="Cross-encoder rerankers" />
  <img src="https://img.shields.io/badge/Tavily-1D4ED8?style=for-the-badge" alt="Tavily web search" />
</p>

### Evaluation, testing and observability

<p>
  <img src="https://img.shields.io/badge/Langfuse-0F172A?style=for-the-badge" alt="Langfuse" />
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus" />
  <img src="https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana" />
  <img src="https://img.shields.io/badge/LLM--as--judge-B45309?style=for-the-badge" alt="LLM-as-judge" />
  <img src="https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="Pytest" />
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright" />
</p>

### Backend and frontend

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
</p>

### Cloud and DevOps

<p>
  <img src="https://img.shields.io/badge/AWS_EC2_·_SSM-232F3E?style=for-the-badge" alt="AWS EC2 and Systems Manager" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white" alt="Caddy" />
  <img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=trivy&logoColor=white" alt="Trivy" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" />
</p>

### Machine learning and computer vision

<p>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/YOLOv5-111F68?style=for-the-badge" alt="YOLOv5" />
</p>

</div>

## 🛠️ Skills

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,js,react,fastapi,docker,aws,redis,neo4j,pytorch,tensorflow,opencv,githubactions,grafana,prometheus,vite,bash&perline=9" alt="Tech stack icons" />
</p>

| Area | What I work with |
| --- | --- |
| **Retrieval** | Hybrid dense + sparse search, reciprocal rank fusion, cross-encoder reranking, query rewriting, semantic caching, knowledge-graph expansion |
| **Generation** | Grounded answers with citations, refusing when evidence is missing, citation checking by a second model, provider fallbacks, streaming |
| **Agents** | LangGraph state graphs, ReAct, corrective RAG with graders, tool design |
| **Evaluation** | Labelled question sets, recall@k and MRR, calibrated LLM judges, bootstrap confidence intervals, sign tests, regression gates in CI |
| **Safety** | Prompt-injection scanning, PII masking, audit logs, rate limiting |
| **Built with** | Python, TypeScript, FastAPI, React, ChromaDB, Pinecone, Neo4j, Redis, Docker, AWS EC2, GitHub Actions, Langfuse, Prometheus, Grafana |
| **Also used** | **Models and APIs:** OpenAI, OpenRouter, Tavily, Hugging Face (Transformers, Sentence Transformers, BGE embeddings), RAGAS · **ML:** PyTorch, TensorFlow, scikit-learn, XGBoost, Prophet, statsmodels, NumPy, Pandas, OpenCV · **Web and tests:** JavaScript, Vite, Vitest, Playwright, Pytest, SQLAlchemy · **Delivery and security:** Bash, Caddy, Trivy, pip-audit, Bandit |
| **Operations** | Deploy on merge with health checks and rollback, SLOs with burn-rate alerts, request tracing, container image scanning |

The older repos on my profile (plate detection, time-series forecasting, voice assistants) are earlier experiments from before I focused on LLM systems. They're there if you're curious, but the projects above are the ones that represent me today.

## 📫 Get in touch

- **Email:** [bhosaleyash789@gmail.com](mailto:bhosaleyash789@gmail.com), the fastest way to reach me
- **LinkedIn:** [linkedin.com/in/yashbhosale789](https://linkedin.com/in/yashbhosale789)
- **Portfolio:** [yashbhosale789.github.io](https://yashbhosale789.github.io/)
- **Try the demo:** [Personal Knowledge OS](https://yash-pkb-rag.duckdns.org)

<div align="center">
  <a href="https://github.com/yashbhosale789">
    <img src="https://streak-stats.demolab.com?user=yashbhosale789&theme=tokyonight&hide_border=true" alt="Contribution streak" />
  </a>
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/yashbhosale789/yashbhosale789/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/yashbhosale789/yashbhosale789/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution graph snake animation" src="https://raw.githubusercontent.com/yashbhosale789/yashbhosale789/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:70a5fd,50:1f6feb,100:0d1117&height=110&section=footer" width="100%" alt="" />

</div>
