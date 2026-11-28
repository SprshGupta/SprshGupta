<!-- Header banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Sparsh%20Gupta&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=Data%20Scientist%20%E2%80%A2%20Generative%20AI%20%E2%80%A2%20Agentic%20AI%20%E2%80%A2%20Voice%20AI&descSize=18&descAlignY=58" alt="Sparsh Gupta"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=640&lines=Real-time+Voice+AI+for+two+major+airlines;Streaming+ASR+%E2%86%92+LLM+%E2%86%92+TTS+with+function+calling;Fine-tuning+STT%2C+TTS+%26+SLMs+(LoRA+%2F+PEFT);Serving+70B+LLMs+on+H200s+with+vLLM" alt="Typing intro"/>
</p>

<p align="center">
  <a href="http://linkedin.com/in/sparsh-gupta-a0bb5b231"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="https://my-portfolio-seven-ruddy-j7gmt3f5lx.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="mailto:sparsh2580@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Gurugram,%20India-2c5364?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Location"/>
</p>

---

## 👨‍💻 About Me

At **Whilter.AI** I build **real-time voice AI for two major airlines**, covering **streaming ASR → LLM → TTS with function calling**, from the model side down to the infrastructure.

I'm a Data Scientist with **2+ years of experience** (including my internship) in **Generative AI, Agentic AI, Voice AI and Machine Learning**. I take AI systems from the first prototype to scalable production.

```python
sparsh = {
    "role":      "Data Scientist @ Whilter.AI",
    "focus":     ["Voice AI", "Agentic AI", "LLM / SLM fine-tuning", "RAG"],
    "building":  "multilingual airline voice agents (ASR → LLM → TTS + tools)",
    "serving":   "70B LLM on NVIDIA H200 with vLLM",
    "education": "B.Tech CSE, Galgotias University (2021–2025), CGPA 8.57",
    "based_in":  "Gurugram, India",
}
```

---

## 🏆 Impact at a Glance

<table align="center">
  <tr>
    <td align="center" width="200"><h2>500+</h2>concurrent voice calls</td>
    <td align="center" width="200"><h2>20K+</h2>daily AI conversations</td>
    <td align="center" width="200"><h2>~600 ms</h2>end-to-end voice latency</td>
    <td align="center" width="200"><h2>70B</h2>LLM served on H200</td>
  </tr>
</table>

---

## 🎙️ How My Voice Agents Work

```mermaid
flowchart LR
    U(["📞 Caller"]) --> T["Telephony<br/>SIP · LiveKit · Genesys"]
    T --> V["VAD +<br/>turn detection"]
    V --> A["Streaming ASR<br/>fine-tuned STT"]
    A --> L["LLM agent<br/>function calling"]
    L <--> API[("Airline APIs<br/>PNR · flights · FAQ")]
    L --> S["Streaming TTS<br/>fine-tuned voices"]
    S --> T
```

---

## 💼 Experience

**Data Scientist · Whilter.AI** · *Gurugram · Jul 2024 – Present*

- 🛫 Architected and deployed **multilingual Voice AI for IndiGo and Saudia Airlines**: 500+ concurrent calls and 20,000+ daily conversations at about **600 ms** latency.
- 🗣️ Fine-tuned multilingual **STT and TTS** models; engineered real-time pipelines that integrate **VAD, LLMs, tool calling and telephony**.
- ⚡ Deployed and optimized a **70B open-source LLM on NVIDIA H200** GPUs with **vLLM** (throughput, GPU memory, scalable serving).
- 📄 Built enterprise **RAG, Agentic AI and VLM** solutions for document intelligence and conversational workflows across **Microsoft Teams and WhatsApp**.
- 🎨 Delivered **AI hyper-personalization** and dynamic creative generation for Policybazaar.
- 📊 Engineered **finance automation** (forecasting, reconciliation, incentives) with programmatic evaluation and deterministic validation.

---

## 🚀 Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🎙️ <a href="https://github.com/SprshGupta/Live_Voicebot_Uniweave">Live Voicebot</a></h3>
      Multi-tenant phone voice agent. Each tenant's prompt, voice and tools are loaded from Redis at call time, and it runs on Ultravox or Azure Realtime speech-to-speech models.
      <br/><br/>
      <img src="https://img.shields.io/badge/LiveKit-1F1F1F?style=flat-square"/> <img src="https://img.shields.io/badge/SIP-555?style=flat-square"/> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
    </td>
    <td width="50%" valign="top">
      <h3>☎️ <a href="https://github.com/SprshGupta/Voicebot">Pipecat Voicebot</a></h3>
      Hinglish customer-support bot: a self-hosted Ultravox speech-LLM with tool calling, Azure TTS, Smart-Turn detection and a Genesys AudioHook bridge.
      <br/><br/>
      <img src="https://img.shields.io/badge/Pipecat-6C47FF?style=flat-square"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Azure%20TTS-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/>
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
      <h3>✈️ <a href="https://github.com/SprshGupta/Indigo-Websocket-Voicebot">Contact-Centre Realtime Voicebot</a></h3>
      Bilingual (EN/HI) agent that answers live Genesys calls over WebSocket. It handles PNR verification, booking, baggage and refund tools, human-queue routing and hold music during tool calls.
      <br/><br/>
      <img src="https://img.shields.io/badge/Genesys%20AudioHook-FF4F1F?style=flat-square"/> <img src="https://img.shields.io/badge/Azure%20Voice%20Live-0078D4?style=flat-square&logo=microsoftazure&logoColor=white"/> <img src="https://img.shields.io/badge/Pipecat-6C47FF?style=flat-square"/>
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
      <h3>🛫 Saudia Airlines Voice AI <img src="https://img.shields.io/badge/code-coming%20soon-orange?style=flat-square" alt="coming soon"/></h3>
      Multilingual real-time voice agent for airline customer support, with streaming ASR → LLM → TTS and function calling.
      <br/><br/>
      <img src="https://img.shields.io/badge/Voice%20AI-36BCF7?style=flat-square"/> <img src="https://img.shields.io/badge/Function%20Calling-412991?style=flat-square"/> <img src="https://img.shields.io/badge/Telephony-555?style=flat-square"/>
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
  <img src="https://streak-stats.demolab.com?user=SprshGupta&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <i>Always happy to talk Voice AI, LLM agents and speech models, so feel free to reach out!</i>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=100&section=footer" alt="footer"/>
</p>
