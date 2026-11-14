<div align="center">

# Riddhima Chaturvedi

**AI/ML Engineer · Student Researcher · IRAI 2026 Author**

*Third-year B.Tech CS (AI/ML) · University of Delhi · Gurugram, India*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/riddhimachaturvedi/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chaturvediriddhima18@gmail.com)

</div>

---

## About

I build language-model systems that have to be right, not just impressive: grounded in sources, evaluated honestly, and safe to use. My work spans LLM research and evaluation, post-training small models, secure tool-using agents, voice AI, and applied ML on messy real-world data. I like taking an idea from a research question to something deployed and measured.

---

## Avenues I have covered

| Avenue | What I have done | Projects |
|---|---|---|
| Reliable, traceable LLM systems | RAG pipelines with sentence-level citations, conflict detection and quality scoring, plus evaluations that report negative results | DocuMind |
| Post-training small language models | LoRA fine-tuning, knowledge distillation and GRPO for tool calling, a fused Triton kernel, significance testing | Distill-and-Align |
| Secure, human-in-the-loop agents | A function-calling agent hardened against prompt injection and SSRF, with spend caps and an eval harness (OWASP LLM Top 10) | Founder Briefing Agent |
| Voice and multimodal AI | Real-time speech-to-text, LLM and text-to-speech pipelines for English, Hindi and Telugu callers; emotion analysis from text and voice | AI Voice Sales Bot, MannMitra |
| Applied ML on real-world data | EDA and modelling on 10,000+ IoT sensor readings; regression and ensemble models for soil nutrients; RAG-based crop advisory | Storax, FasalSetu, NPK research |
| Systems | An experimental Linux CPU scheduler built with eBPF | CoSched |
| Full-stack products | Collaborative task management, QR-based template sharing, React and Firebase apps | PinkNest, VN QR Share, DocuMind, MannMitra |

---

## Projects

**[DocuMind](https://github.com/riddhimachat18/DocuMind-V2)** · [Live demo](https://documind-6c687.web.app/)
An LLM platform that turns unstructured emails, meeting notes and transcripts into IEEE 830-compliant Business Requirements Documents, with sentence-level traceability, conflict detection and quality scoring.
*Gemini · ChromaDB · RAG · Firebase · React · TypeScript · GCP*

**[Distill-and-Align](https://github.com/riddhimachat18/distill-and-align)**
Distills tool calling from Qwen2.5-3B into Qwen2.5-0.5B, then compares LoRA fine-tuning, knowledge distillation and GRPO. LoRA (1.75% of parameters) raised exact-argument accuracy from 0.63 to 0.94 on seen tools and from 0.79 to 0.93 on held-out tools. In a single-seed comparison, distillation matched fine-tuning at twice the cost and GRPO gave no gain. Includes a fused Triton RMSNorm kernel and a LangGraph agent for Kubernetes and OpenShift.
*PyTorch · Hugging Face (Transformers, PEFT, TRL) · Triton · LangGraph · Pydantic*

**[Founder Briefing Agent](https://github.com/riddhimachat18/founder-briefing-agent)** · [Live demo](https://founder-briefing-agent.onrender.com)
A tool-calling agent that triages emails, notes and lead lists into a prioritised brief with reply drafts. Nothing is ever sent without human approval. Defences cover untrusted-content delimiting, SSRF-guarded search, rate limits and spend caps, checked with an injection test suite and an eval harness.
*FastAPI · Pydantic · SQLite · Docker · OWASP LLM Top 10*

**[AI Voice Sales Bot](https://github.com/riddhimachat18/Voice-Sales-Bot)**
A real-time voice agent in the browser: voice activity detection, speech-to-text, an LLM and text-to-speech, for English, Hindi and Telugu callers. Adds call recording, history, and structured call summaries, with silence timeouts, a hallucination filter and per-stage latency logging.
*FastAPI · Groq · edge-tts · SQLite*

**MannMitra** (code private)
A multilingual mental health platform with emotion analysis from text and voice and real-time speech interfaces, deployed with CI/CD on GCP. 3rd place at the Build with Gemini Hackathon 2025.
*Gemini · Firebase · React · Cloud Functions · GCP*

**FasalSetu** (code private)
A multilingual crop advisory chatbot that combines weather, soil and crop data through RAG, with a 3-layer ML pipeline for nutrient prediction and crop disease detection.
*Gemini · RAG · XGBoost · Computer Vision*

**[Storax](https://github.com/riddhimachat18/storax)**
Smart cold storage analytics that predicts food spoilage and shelf life from IoT sensor data. EDA on 10,000+ readings, then classification and regression with XGBoost, Random Forest, 1D CNNs and TabNet transfer learning (0.06% of parameters trainable).
*Python · XGBoost · TabNet · PyTorch*

**[CoSched](https://github.com/riddhimachat18/CoSched)**
An experimental Linux CPU scheduler built with eBPF, with benchmarks. *C · eBPF*

**[PinkNest](https://github.com/riddhimachat18/PinkNest)** · **[VN QR Share](https://github.com/riddhimachat18/vn-template-share)**
A collaborative task management app (TypeScript), and a small Python server that shares video-editing templates through QR codes.

---

## Research

**AI-Native BRD Generation with Traceability, Conflict Detection and Quality Scoring**
Finalist, IEEE IES Generative AI Challenge 2026 · Presented at IEEE IRAI 2026, Melbourne, Australia. I designed the evaluations: few-shot prompting reached 0.846 macro-F1 against 0.404 for a fine-tuned DistilBERT, and I annotated 3,462 sentences to measure requirement recall. I also reported a negative result: the automated quality scorer did not correlate with expert ratings.

**Optimizing Crop Yield via ML-Based Soil Nutrient (NPK) Prediction** *(2025 to present)*
Regression and ensemble models that estimate soil NPK from temperature, humidity, rainfall and pH. Supervised by Dr. Geetanjali Bhola.

---

## Recognition

- Finalist, **IEEE IES Generative AI Challenge 2026** (575+ teams, 57 countries)
- Paper presented at **IEEE IRAI 2026**, Melbourne
- 3rd place, **Build With Bharat 5.0** (CodeVerse, Microsoft Office Gurugram), out of 660 submissions
- 3rd place, **Build with Gemini Hackathon 2025**; Prototype Round Qualifier, Google Gen AI Exchange 2025
- **NITORI Scholar 2026**, University of Delhi, for the highest aggregate in my batch

## Community

- **Women Techmakers Ambassador**, 2026 cohort (512 selected from 1,900+ applications across 130 countries)
- Vice Chairperson, **IEEE Women in Engineering** Student Chapter, Faculty of Technology, University of Delhi
- Public speaker: CityJS New Delhi, college and school events

---

## Toolbox

Python · PyTorch · Hugging Face · scikit-learn · XGBoost · LangGraph · LangChain · ChromaDB · FastAPI · React · Node.js · Firebase · GCP · Docker · Git

---

<div align="center">

*"I'm drawn to problems where the model has to be right, not just impressive."*

Open to AI/ML research and engineering internships. Reach me on [LinkedIn](https://www.linkedin.com/in/riddhimachaturvedi/) or by [email](mailto:chaturvediriddhima18@gmail.com).

</div>
