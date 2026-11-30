<!-- Header banner -->
<p align="center">
  <img src="assets/banner.svg" alt="Sparsh Gupta, Data Scientist, Generative AI, Voice AI" width="100%"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=7F5AF0&center=true&vCenter=true&width=680&lines=Voice+AI+in+production+for+airlines;500%2B+concurrent+calls+%C2%B7+20K%2B+conversations+a+day;Streaming+ASR+%E2%86%92+LLM+%E2%86%92+TTS+with+function+calling;Fine-tuning+STT%2C+TTS+%26+SLMs+%C2%B7+serving+70B+LLMs+on+H200" alt=""/>
</p>

<p align="center">
  <a href="http://linkedin.com/in/sparsh-gupta-a0bb5b231"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://my-portfolio-seven-ruddy-j7gmt3f5lx.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:sparsh2580@gmail.com"><img src="https://img.shields.io/badge/sparsh2580@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Gurugram,%20India-5B2EFF?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

<p align="center">📫 <b>sparsh2580@gmail.com</b></p>

---

## 👨‍💻 About Me

**Data Scientist at Whilter.AI** with **2+ years** of industry experience in **Machine Learning, Generative AI and Voice AI**. Experienced in architecting scalable AI systems, developing intelligent agents and real-time conversational platforms, fine-tuning language and speech models, and optimizing inference for enterprise-grade applications.

- 🛫 **Voice AI**: real-time voice agents that answer live phone calls end to end. Streaming ASR → LLM → TTS with function calling, VAD, semantic turn detection and barge-in, multilingual (English and Hindi) conversations, SIP / Genesys / LiveKit telephony, and smooth hand-off to human agents.
- 🤖 **Agentic AI & RAG**: LLM agents that plan, call tools and APIs, and hand off between steps (LangGraph, function calling). Multimodal document intelligence with Vision-Language Models, hybrid retrieval (BM25 + dense vectors) with reranking, and assistants on Microsoft Teams and WhatsApp.
- 🧪 **Fine-tuning**: multilingual STT and TTS models (XTTS v2, F5-TTS, Fish Speech) trained on 100+ hours of curated speech, domain-specific SLMs with LoRA / QLoRA / PEFT, and knowledge distillation from larger LLMs to cut GPU cost in production.
- ⚡ **Serving at scale**: a 70B open-source LLM on NVIDIA H200 GPUs with vLLM, tuned for throughput and GPU memory. Production voice agents handle 500+ concurrent calls at about 600 ms response time, deployed with Docker and ONNX Runtime.
- 📊 **Machine Learning**: forecasting, reconciliation and incentive automation for finance, recommender systems and feature engineering with XGBoost / LightGBM, backed by programmatic evaluation and deterministic validation.

```python
sparsh = {
    "role":      "Data Scientist @ Whilter.AI",
    "flagship":  "real-time voice agents for airlines",
    "focus":     ["Voice AI", "Agentic AI", "LLM / SLM fine-tuning", "RAG"],
    "serving":   "70B LLM on NVIDIA H200 with vLLM",
    "education": "B.Tech CSE, Galgotias University (2021–2025), CGPA 8.57",
    "based_in":  "Gurugram, India",
}
```

---

## ✈️ Flagship Work: Airline Voice AI

Real-time voice agents in production for **two major airlines**, handling **500+ concurrent calls** and **20,000+ conversations a day** at about **600 ms** from the caller finishing to the agent replying.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Airline contact-centre agent</h3>
      Bilingual (English / Hindi) voice agent for an airline's contact centre, answering live calls over Genesys AudioHook.
      <ul>
        <li>Identifies the caller and pre-fetches their bookings</li>
        <li>Verifies the PNR and last name, then answers booking, flight-status, baggage and refund questions with tool calls</li>
        <li>Hands off to the right human desk when needed</li>
      </ul>
      <sub>Genesys AudioHook · Realtime model · Pipecat · FastAPI · Redis · Kafka</sub>
    </td>
    <td width="50%" valign="top">
      <h3>Airline customer-support agent</h3>
      Multilingual voice agent for an airline's customer support, built as a real-time pipeline that listens, reasons and replies on live calls.
      <ul>
        <li>Streaming ASR → LLM → TTS with function calling into airline systems</li>
        <li>Fine-tuned speech models for natural, multilingual replies</li>
        <li>Semantic turn detection, DTMF and telephony integration</li>
      </ul>
      <sub>LiveKit · Function calling · TTS · Telephony</sub>
    </td>
  </tr>
</table>

### How the airline agent works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/airline-voice-agent-dark.svg">
  <img src="assets/airline-voice-agent-light.svg" alt="Airline voice agent architecture: caller, Genesys Cloud, voice server, realtime speech model, tools, hand-off, monitoring and post-call steps" width="100%">
</picture>


---

## 💼 Experience

**Data Scientist · Whilter.AI** · *Gurugram · Jul 2024 – Present*

- 🛫 Architected and deployed **multilingual Voice AI for two major airlines**: 500+ concurrent calls and 20,000+ daily conversations at about **600 ms** latency.
- 🗣️ Fine-tuned multilingual **STT and TTS** models; engineered real-time pipelines that integrate **VAD, LLMs, tool calling and telephony**.
- ⚡ Deployed and optimized a **70B open-source LLM on NVIDIA H200** GPUs with **vLLM** (throughput, GPU memory, scalable serving).
- 📄 Built enterprise **RAG, Agentic AI and VLM** solutions for document intelligence and conversational workflows across **Microsoft Teams and WhatsApp**.
- 🎨 Delivered **AI hyper-personalization** and dynamic creative generation for Policybazaar.
- 📊 Engineered **finance automation** (forecasting, reconciliation, incentives) with programmatic evaluation and deterministic validation.

---

## 🚀 More Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ <a href="https://github.com/SprshGupta/Live_Voicebot_Uniweave">Live Voicebot</a></h3>
      Multi-tenant phone voice agent. Each tenant's prompt, voice and tools are loaded from Redis at call time, and it runs on Ultravox or other realtime speech-to-speech models.
      <br/><br/>
      <img src="https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square"/> <img src="https://img.shields.io/badge/SIP-555?style=flat-square"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3>☎️ <a href="https://github.com/SprshGupta/Voicebot">Pipecat Voicebot</a></h3>
      Hinglish customer-support bot: a self-hosted Ultravox speech-LLM with tool calling, TTS, Smart-Turn detection and a Genesys AudioHook bridge.
      <br/><br/>
      <img src="https://img.shields.io/badge/Pipecat-6C47FF?style=flat-square"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/TTS-0078D4?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔊 <a href="https://github.com/SprshGupta/XTTS_Finetuning">XTTS v2 Fine-Tuning</a></h3>
      Bilingual (English + Hindi) fine-tuning of XTTS v2, served through a FastAPI <code>/synthesize</code> endpoint with silence trimming and speed control.
      <br/><br/>
      <img src="https://img.shields.io/badge/Coqui%20TTS-222?style=flat-square"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/DeepSpeed-0A66C2?style=flat-square"/>
    </td>
    <td width="50%" valign="top">
      <h3>🧪 <a href="https://github.com/SprshGupta/llm-finetuning">LLM Fine-Tuning</a></h3>
      Domain-specific small language models fine-tuned with LoRA and PEFT, with distillation from larger LLMs to cut GPU cost in production.
      <br/><br/>
      <img src="https://img.shields.io/badge/LoRA%20%7C%20PEFT-8A2BE2?style=flat-square"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/> <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🐟 <a href="https://github.com/SprshGupta/Fish_Speech">Fish Speech Hindi LoRA</a></h3>
      LoRA fine-tuning of Fish Speech 1.5 on Hindi speech, plus a FastAPI voice-cloning TTS service that loads its checkpoints from S3.
      <br/><br/>
      <img src="https://img.shields.io/badge/Fish%20Speech-1F6FEB?style=flat-square"/> <img src="https://img.shields.io/badge/LoRA-8A2BE2?style=flat-square"/> <img src="https://img.shields.io/badge/AWS%20S3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://github.com/SprshGupta/ozark-rag">Ozark RAG</a></h3>
      Multi-tenant, multi-agent RAG platform: pluggable ingestion, ChromaDB / Pinecone / Weaviate, reranking, MCP tools and cost and latency tracking.
      <br/><br/>
      <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/> <img src="https://img.shields.io/badge/MCP-1F1F1F?style=flat-square"/>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <h3>🩺 Clinical Acuity Prediction System</h3>
      A two-stage ML system that scores how acutely ill patients are from electronic health records. Each encounter becomes a ~987-column feature row, a label-free Stage 1 score is validated against 365-day mortality, and LightGBM models sort patients into five acuity tiers that clinicians review in a web portal.
      <br/><br/>
      <img src="https://img.shields.io/badge/LightGBM-2E8B57?style=flat-square"/> <img src="https://img.shields.io/badge/Azure%20ML-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
      <br/>
      <sub>🔒 Client work, code is private</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>🔬 More of what I build</b></summary>
<br/>

| Area | Work |
|---|---|
| 📄 **Multimodal Document Intelligence** | Agentic RAG with Vision-Language Models, hybrid retrieval (vector + BM25), tool-calling agents and structured outputs |
| 🧪 **LLM Fine-Tuning & Inference** | LoRA / QLoRA / PEFT fine-tuning of domain SLMs; vLLM serving with tensor parallelism on H200 GPUs |
| 🔊 **Speech Synthesis & Voice Cloning** | XTTS v2, F5-TTS and Fish Speech trained on 100+ hours of curated speech; RVC voice conversion; streaming inference |
| 🎬 **Generative Media** | Template-driven personalized video and image generation, face swap and talking-avatar pipelines |
| 🌐 **Web** | [Personal portfolio](https://github.com/SprshGupta/My-Portfolio): React, Vite, Tailwind, Framer Motion |

</details>

---

## 🛠️ Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,tensorflow,sklearn,opencv,fastapi,docker,kubernetes,linux,git&perline=10" alt="Core stack"/>
  <br/><br/>
  <img src="https://skillicons.dev/icons?i=aws,gcp,azure,postgres,mongodb,redis,kafka,react,ts,vercel&perline=10" alt="Cloud and data"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white"/>
  <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square"/>
  <img src="https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square"/>
  <img src="https://img.shields.io/badge/Pipecat-6C47FF?style=flat-square"/>
  <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/LoRA%20%7C%20QLoRA%20%7C%20PEFT-8A2BE2?style=flat-square"/>
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square"/>
  <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white"/>
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/>
  <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
  <img src="https://img.shields.io/badge/Azure%20AI%20Foundry-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost%20%7C%20LightGBM-2E8B57?style=flat-square"/>
</p>

---

<p align="center">
  <i>Always happy to talk Voice AI, LLM agents and speech models, so feel free to reach out!</i>
</p>

<p align="center">
  <img src="assets/footer.svg" alt="" width="100%"/>
</p>
