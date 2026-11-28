<h1 align="center">Hi, I'm Sparsh Gupta 👋</h1>
<h3 align="center">Data Scientist · Voice AI · NLP &amp; Generative AI</h3>

<p align="center">
  I build real-time <b>voice agents</b>, fine-tune <b>speech &amp; language models</b>, and ship them as production services.
</p>

<p align="center">
  <!-- TODO: replace with your real LinkedIn / portfolio URLs -->
  <a href="https://linkedin.com/in/your-handle"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://your-portfolio-url"><img src="https://img.shields.io/badge/Portfolio-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <img src="https://img.shields.io/badge/Gurugram,%20India-555?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

---

## 🧑‍💻 About Me

- 🎙️ **Data Scientist at Whilter.AI** (Jul 2024 – present). I work on conversational voice AI, text-to-speech fine-tuning and LLM agents.
- 🗣️ I've built a **production voice bot for airline customer support**, covering streaming STT, LLM tool-calling and TTS at ~600 ms latency.
- 🧪 I fine-tune **TTS models** (XTTS v2, F5-TTS) and **voice conversion** (RVC) for Hindi–English speech.
- 📚 B.Tech in Computer Science & Engineering, Galgotias University (2021–2025).
- 🌱 Currently exploring **agentic AI**, **speech-to-speech models** and **small-LLM fine-tuning**.

## 🧭 What I Work On

```mermaid
flowchart LR
    A["🎤 Speech In"] --> B["STT / Speech-LLM<br/>Whisper · Ultravox"]
    B --> C["🧠 LLM Agent<br/>tools · RAG · LangGraph"]
    C --> D["🔊 TTS<br/>XTTS · F5-TTS · Azure"]
    D --> E["📞 Phone / Web<br/>LiveKit · Pipecat · SIP"]
    F["🛠️ Fine-tuning<br/>TTS · RVC · SLM / LoRA"] -.-> B & C & D
```

## 🚀 Featured Projects

### 🎙️ Voice AI

| Project | What it is | Stack |
|---|---|---|
| [**Live_Voicebot_Uniweave**](https://github.com/SprshGupta/Live_Voicebot_Uniweave) | Multi-tenant phone voice agent; per-tenant prompts and tools from Redis; Ultravox / Azure Realtime | LiveKit Agents · SIP · Redis |
| [**Voicebot**](https://github.com/SprshGupta/Voicebot) | Hinglish support bot with tool calling and a Genesys AudioHook bridge | Pipecat · Ultravox · Azure TTS |
| [**Indigo-Websocket-Voicebot**](https://github.com/SprshGupta/Indigo-Websocket-Voicebot) | Real-time WebSocket voice bot for airline queries | Python · WebSockets |
| [**Candex_AI_Livekit_Agent**](https://github.com/SprshGupta/Candex_AI_Livekit_Agent) | Inbound and outbound SIP sales agent | LiveKit · Deepgram · Gemini · Cartesia |
| [**Candex_AI**](https://github.com/SprshGupta/Candex_AI) | Outbound AI phone agent (Twilio dial-out) | Pipecat · FastAPI · Twilio |

### 🔊 Speech Models &amp; Fine-Tuning

| Project | What it is | Stack |
|---|---|---|
| [**XTTS_Finetuning**](https://github.com/SprshGupta/XTTS_Finetuning) | Bilingual (EN + HI) XTTS v2 fine-tuning, served through a FastAPI TTS endpoint | Coqui TTS · PyTorch · FastAPI |
| [**f5-tts**](https://github.com/SprshGupta/f5-tts) | F5-TTS as a Kafka microservice with OpenTelemetry, plus fine-tuning tools | F5-TTS · Kafka · OTel · Docker |
| [**voice-cloning**](https://github.com/SprshGupta/voice-cloning) | RVC-based voice conversion inference service | RVC · PyTorch · Kafka |
| [**SLM_DEV**](https://github.com/SprshGupta/SLM_DEV) | Small-language-model LoRA fine-tuning, merging and inference | Transformers · PEFT · Docker |

### 🧠 LLM, RAG &amp; Data

| Project | What it is | Stack |
|---|---|---|
| [**ozark-rag**](https://github.com/SprshGupta/ozark-rag) | Multi-tenant, multi-agent RAG platform with Slack, Teams and MCP integrations | FastAPI · Celery · ChromaDB · OpenAI |
| [**feature-pipeline**](https://github.com/SprshGupta/feature-pipeline) | Deterministic feature-engineering pipeline for recommender data | Python · pandas · pytest |
| [**Movie_Recomendation_System**](https://github.com/SprshGupta/Movie_Recomendation_System) | Content-based movie recommender (fork) | Django · scikit-learn |

### 🎬 Vision &amp; Video

| Project | What it is | Stack |
|---|---|---|
| [**Video-Avatar**](https://github.com/SprshGupta/Video-Avatar) | AI video-avatar app: LLM conversation with a talking avatar | Backend + frontend · Docker · K8s |
| [**face-swap**](https://github.com/SprshGupta/face-swap) | Face and head swap for images and video, with Cloud Run and Modal deployments | Python · ONNX · Docker |
| [**personalized-video-studio**](https://github.com/SprshGupta/personalized-video-studio) | Programmatic video templates plus a render API | Remotion · React · K8s |
| [**Avatar**](https://github.com/SprshGupta/Avatar) | Portrait animation built on LivePortrait | PyTorch · Gradio |

### 🌐 Web

| Project | What it is | Stack |
|---|---|---|
| [**My-Portfolio**](https://github.com/SprshGupta/My-Portfolio) | My personal portfolio site | React · Vite · Tailwind · Framer Motion |

## 🛠️ Tech Stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**ML / AI**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)

**Voice AI**<br/>
![LiveKit](https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square)
![Pipecat](https://img.shields.io/badge/Pipecat-6C47FF?style=flat-square)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![Coqui TTS](https://img.shields.io/badge/XTTS%20%7C%20F5--TTS-222?style=flat-square)

**Backend &amp; Infra**<br/>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

## 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SprshGupta&show_icons=true&hide_border=true&count_private=true" alt="GitHub stats"/>
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SprshGupta&layout=compact&hide_border=true" alt="Top languages"/>
</p>

---

<p align="center"><i>Open to collaborating on voice AI, speech models and LLM agents. Feel free to reach out!</i></p>
