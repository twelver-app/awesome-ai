# 🧡 Awesome Multimodal AI

> A curated list of AI platforms, tools, and models across all modalities — chat, images, video, audio, music, research, agents, and more. Organized by category with quick comparisons.

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

---

## 📑 Contents

- [Chat & LLM Platforms](#chat--llm-platforms)
- [Image Generation](#image-generation)
- [Video Generation](#video-generation)
- [Text-to-Speech & Voice](#text-to-speech--voice)
- [Music Generation](#music-generation)
- [Speech-to-Text](#speech-to-text)
- [Web Search & Research](#web-search--research)
- [Document & Code Generation](#document--code-generation)
- [Media Manipulation](#media-manipulation)
- [AI Agents & Memory](#ai-agents--memory)
- [All-in-One Platforms](#all-in-one-platforms)
- [Pricing Comparison](#pricing-comparison)
- [Choosing the Right Tool](#choosing-the-right-tool)

---

## Chat & LLM Platforms

Platforms focused on conversational AI and large language model access.

| Platform | Models / Series | Multimodal in chat | Switch models in-session | Standout feature |
|---|---|---|---|---|
| **[ChatGPT](https://chat.openai.com)** | GPT series, o-series reasoning | ✅ Image generation inline | ❌ | Most polished UX, widest adoption |
| **[Claude](https://claude.ai)** | Claude Opus/Sonnet series | ✅ Image analysis, Artifacts | ❌ | Best long-form writing, Artifacts |
| **[Gemini](https://gemini.google.com)** | Gemini Pro/Flash series | ✅ Image/video analysis | ❌ | Deep research, Google integration |
| **[Grok](https://grok.x.ai)** | Grok series | ✅ Image generation, web search | ❌ | Real-time X/Twitter data |
| **[DeepSeek](https://chat.deepseek.com)** | DeepSeek V/R series | ⚠️ Limited | ❌ | Strong reasoning, open weights |
| **[Poe](https://poe.com)** | 20+ models from all providers | ⚠️ Depends on bot | ✅ | Access to rare and niche models |
| **[Twelver](https://twelver.app)** | Qwen, Grok, GLM, MiMo, MiniMax series | ✅ Generate images/video/audio inline | ✅ | 6+ model families in one chat |
| **[HuggingChat](https://huggingface.co/chat)** | Open-source LLMs (Llama, Mistral, etc.) | ⚠️ Limited | ✅ | Free, open-source models |

> **💡 Tip**: If you need to compare outputs from multiple models side-by-side, Poe and Twelver allow in-session switching. For a single best model experience, ChatGPT or Claude lead in polish.

---

## Image Generation

| Platform | Engine / Series | Text→Image | Image→Image | Multi-image blend | Resolution range | Price tier |
|---|---|---|---|---|---|---|
| **[Midjourney](https://midjourney.com)** | MJ series | ✅ | ⚠️ Variations only | ❌ | Up to 4K | $10–$60/mo |
| **[ChatGPT / DALL-E](https://chat.openai.com)** | DALL-E / GPT-Image series | ✅ | ✅ Region edit | ⚠️ Limited | 1024×1024 default | Included in Plus ($20/mo) |
| **[Stable Diffusion](https://github.com/Stability-AI/stablediffusion)** | SD series | ✅ | ✅ img2img | ✅ ControlNet | Unlimited (local) | Free (local) |
| **[Leonardo](https://leonardo.ai)** | Multiple | ✅ | ✅ | ✅ | Up to 4K | Free tier + paid |
| **[Ideogram](https://ideogram.ai)** | Ideogram series | ✅ | ✅ | ❌ | Up to 4K | Free tier + paid |
| **[Flux (via Fal.ai)](https://fal.ai)** | Flux series | ✅ | ✅ | ❌ | Up to 4K | Pay-per-use |
| **[Replicate](https://replicate.com)** | ~1000 models | ✅ | ✅ | ✅ | Varies | Pay-per-use |
| **[Twelver](https://twelver.app)** | 5 engines (default, Grok, Seedream, +2) | ✅ | ✅ Upscale/refine | ✅ | 512px–4K | $0.02–$0.15/img |
| **[Kling](https://klingai.com)** | Kling series | ✅ | ✅ | ⚠️ | Up to 4K | $7–$26/mo |

> **💡 Tip**: For artistic quality, Midjourney still leads. For full control and privacy, Stable Diffusion (local). For cheapest per-image with multiple style options, Twelver. For maximum model diversity, Replicate.

---

## Video Generation

| Platform | Engine / Series | Text→Video | Image→Video | Video editing | Video extension | Multimodal input | Duration | Price tier |
|---|---|---|---|---|---|---|---|---|
| **[Runway](https://runwayml.com)** | Gen series | ✅ | ✅ | ✅ | ✅ | ❌ | 5–16s | $12–$76/mo |
| **[Pika](https://pika.art)** | Pika series | ✅ | ✅ | ❌ | ❌ | ❌ | ~5s | $8–$28/mo |
| **[Kling](https://klingai.com)** | Kling series | ✅ | ✅ | ✅ | ✅ | ✅ Reference | 2–10s | $7–$26/mo |
| **[ImagineClip](https://imagineclip.com)** | Prompt, image, and effects workflows | ✅ | ✅ | ✅ | ❌ | ✅ Images+effects | Short clips | Free tier + paid |
| **[Hailuo / MiniMax](https://hailuoai.video)** | Hailuo series | ✅ | ✅ | ❌ | ❌ | ❌ | 6–10s | Free tier + paid |
| **[Luma](https://lumalabs.ai)** | Dream Machine series | ✅ | ✅ | ❌ | ❌ | ❌ | ~5s | Free tier + paid |
| **[Google Veo](https://deepmind.google/technologies/veo/)** | Veo series | ✅ | ✅ | ⚠️ | ⚠️ | ⚠️ | 4–15s | Via Google AI Studio |
| **[Twelver](https://twelver.app)** | Seedance, Hailuo, Grok, DashScope, Veo | ✅ | ✅ | ✅ | ✅ | ✅ Images+video+audio | 4–15s | $0.10–$5/video |
| **[Sora (OpenAI)](https://openai.com/sora)** | Sora series | ✅ | ✅ | ⚠️ | ⚠️ | ❌ | Up to 20s | Included in Plus ($20/mo) |
| **[Fal.ai](https://fal.ai)** | Multiple via API | ✅ | ✅ | ❌ | ❌ | ❌ | Varies | Pay-per-use |

> **💡 Tip**: Twelver is the only consumer platform offering **5 video engines** with editing, extension, and multimodal input. Runway leads in production quality (Gen-4). Kling excels for Chinese-language content. For cheapest quick video, Twelver's Hailuo Lite tier starts at ~$0.10/video.

---

## Text-to-Speech & Voice

| Platform | Built-in voices | Voice cloning | Voice design (from text) | Languages | Instruct/style control | Price |
|---|---|---|---|---|---|---|
| **[ElevenLabs](https://elevenlabs.io)** | 100+ | ✅ Professional | ❌ | 32 | ✅ Limited | Free tier + $5–$99/mo |
| **[OpenAI TTS](https://platform.openai.com/docs/guides/text-to-speech)** | 6 | ❌ | ❌ | ~50 | ❌ | ~$0.015/1K chars (API) |
| **[Google Cloud TTS](https://cloud.google.com/text-to-speech)** | 100+ | ⚠️ Limited | ❌ | 50+ | ❌ | ~$4/1M chars (API) |
| **[Twelver](https://twelver.app)** | 40+ | ✅ From 10–20s sample | ✅ **Unique** | 12+ | ✅ Natural language | ~$0.01/char (Qwen), ~$0.10/char (Google) |
| **[Azure TTS](https://azure.microsoft.com/en-us/services/cognitive-services/text-to-speech/)** | 400+ | ❌ | ❌ | 140+ | ✅ SSML | Pay-per-use |
| **[Fish Audio](https://fish.audio)** | Multiple | ✅ | ❌ | 12+ | ⚠️ | Free tier + paid |
| **[Smallest.ai](https://smallest.ai)** | Multiple | ✅ | ❌ | Limited | ⚠️ | ~$0.03/min |

> **💡 Tip**: **Voice design from text description** is unique to Twelver — you describe a voice ("deep, calm, 40-year-old male news anchor") and it gets synthesized. For professional studio-quality voiceover with emotional range, ElevenLabs leads. For simplicity and cheap API access, OpenAI TTS.

---

## Music Generation

| Platform | Text→Music | Cover/remix | Clip length | Quality | Price |
|---|---|---|---|---|---|
| **[Suno](https://suno.com)** | ✅ | ❌ | Up to 4 min | Excellent | Free tier + $10/mo |
| **[Udio](https://udio.com)** | ✅ | ⚠️ Limited | Up to 4 min | Excellent | Free tier + $10/mo |
| **[Stable Audio](https://stableaudio.com)** | ✅ | ❌ | Up to 3 min | Good | Free tier + API |
| **[Twelver](https://twelver.app)** | ✅ (2 engines: Google + MiniMax) | ✅ MiniMax cover | Short clips + longer | Good | ~$0.04–$0.08/clip (Google), ~$0.15/track (MiniMax) |
| **[AIVA](https://aiva.ai)** | ✅ | ❌ | Up to 3 min | Good | Free tier + paid |

> **💡 Tip**: For full-song composition (2–4 min), Suno and Udio lead. For cheapest per-clip generation and music covers/remixes, Twelver. For API integration, Stable Audio.

---

## Speech-to-Text

| Platform | Languages | Russian | Speaker diarization | Price |
|---|---|---|---|---|
| **[OpenAI Whisper](https://platform.openai.com/docs/guides/speech-to-text)** | 99+ | ✅ | ❌ | ~$0.006/min (API) |
| **[Google Speech-to-Text](https://cloud.google.com/speech-to-text)** | 125+ | ✅ | ✅ | ~$0.006–$0.016/min |
| **[AssemblyAI](https://assemblyai.com)** | 15+ | ✅ | ✅ | ~$0.002/min |
| **[Twelver](https://twelver.app)** | 99+ | ✅ | ❌ | ~$0.002/MB (Whisper engine), ~$0.003/MB (Qwen engine) |
| **[Deepgram](https://deepgram.com)** | 36+ | ✅ | ✅ | ~$0.004/min |

> **💡 Tip**: For transcription integrated into a multimodal workflow (transcribe → translate → generate), Twelver. For speaker diarization and advanced analytics, AssemblyAI or Deepgram.

---

## Web Search & Research

| Platform | Web search | Page crawl / deep read | Source links | Pro / deep reasoning | Price |
|---|---|---|---|---|---|
| **[Perplexity](https://perplexity.ai)** | ✅ | ✅ | ✅ | ✅ Pro Search | Free tier + $20/mo |
| **[ChatGPT Search](https://chat.openai.com)** | ✅ | ❌ | ✅ | ❌ | Included in Plus |
| **[Kagi](https://kagi.com)** | ✅ | ✅ | ✅ | ❌ | $10/mo |
| **[Twelver](https://twelver.app)** | ✅ | ✅ | ✅ | ⚠️ Via agents | ~$0.0025/search, ~$0.01/crawl |
| **[Google](https://google.com)** | ✅ | ❌ | — | ❌ | Free |

> **💡 Tip**: For dedicated research UX with multi-step reasoning, Perplexity. For cheapest per-query search integrated with generation, Twelver. For ad-free premium search, Kagi.

---

## Document & Code Generation

| Platform | Markdown docs | Spreadsheets | Presentations | Web apps | Code | Price |
|---|---|---|---|---|---|---|
| **[ChatGPT](https://chat.openai.com)** | ✅ | ❌ | ❌ | ❌ | ✅ | Included |
| **[Claude](https://claude.ai)** | ✅ | ✅ Artifacts | ✅ Artifacts | ✅ Artifacts | ✅ | Included |
| **[Twelver](https://twelver.app)** | ✅ | ✅ | ✅ HTML slides | ✅ Sandboxed HTML+CSS+JS | ✅ | ~$0.002/doc |
| **[v0](https://v0.dev)** | ❌ | ❌ | ❌ | ✅ | ✅ UI-focused | Free tier + paid |
| **[Google Docs AI](https://docs.google.com)** | ❌ | ✅ | ✅ | ❌ | ❌ | Included in Workspace |

> **💡 Tip**: Claude Artifacts for interactive previews in a polished UX. Twelver for 5 document types (including webapps and presentations) at the lowest per-doc cost. v0 for frontend/UI code generation.

---

## Media Manipulation

Post-generation editing: trim, crop, stitch, extract, resize, and more.

| Platform | Video trim | Video crop/resize | Video stitch | Audio trim/stitch | Frame/audio extraction | Add audio to video | Price |
|---|---|---|---|---|---|---|---|
| **[Twelver](https://twelver.app)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ (replace or mix) | **Free** |
| **[Runway](https://runwayml.com)** | ✅ | ⚠️ | ✅ | ❌ | ✅ | ✅ | Included in subscription |
| **[Descript](https://descript.com)** | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | $24–$40/mo |
| **[FFmpeg](https://ffmpeg.org)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Free (CLI) |
| **[CapCut](https://capcut.com)** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | Free tier + paid |

> **💡 Tip**: Twelver is the only AI chat platform with **built-in, free media manipulation** — no external tools needed. For professional video editing UX, Descript or CapCut. For maximum control, FFmpeg.

---

## AI Agents & Memory

| Platform | Sub-agent delegation | Persistent cross-session memory | Artifact archive | Code-specific agents | Price |
|---|---|---|---|---|---|
| **[Twelver](https://twelver.app)** | ✅ | ✅ "Soul" document | ✅ | ⚠️ General | **Free** |
| **[ChatGPT](https://chat.openai.com)** | ⚠️ GPTs (limited) | ⚠️ Opt-in, limited | ❌ | ⚠️ | Included |
| **[Claude](https://claude.ai)** | ❌ | ✅ Projects | ✅ Artifacts | ⚠️ | Included |
| **[Cursor](https://cursor.sh)** | ✅ | ✅ Context | ✅ | ✅ Code-specific | $20/mo |
| **[Windsurf](https://codeium.com/windsurf)** | ✅ | ✅ | ✅ | ✅ Code-specific | Free tier + paid |
| **[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)** | ✅ | ❌ | ❌ | ✅ | Free (SDK) |
| **[LangChain/LangGraph](https://langchain.com)** | ✅ | ✅ | ❌ | ✅ | Free (framework) |

> **💡 Tip**: For code-specific agent workflows, Cursor or Windsurf. For persistent personality/memory across sessions in a general AI assistant, Twelver's Soul. For building custom agent systems, LangChain or OpenAI Agents SDK.

---

## All-in-One Platforms

Platforms that bundle multiple AI modalities (chat + images + video + audio + more) under one interface and one subscription.

| Platform | LLMs | Image | Video | TTS/Voice | Music | Search | Media edit | Docs | Agents | Memory | Price |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **[Twelver](https://twelver.app)** | 6+ families | 5 engines | 5 engines | 2 engines + clone + design | 2 engines | ✅ + crawl | ✅ Free | ✅ 5 types | ✅ | ✅ Soul | $1.5–$25/mo |
| **[ChatGPT](https://chat.openai.com)** | GPT family | DALL-E / GPT-Image | Sora (limited) | ⚠️ | ❌ | ⚠️ | ❌ | ⚠️ | ⚠️ | ⚠️ | $20/mo |
| **[Gemini](https://gemini.google.com)** | Gemini family | Imagen (limited) | Veo (limited) | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | $20/mo |
| **[Poe](https://poe.com)** | 20+ | ⚠️ Via bots | ⚠️ Limited | ⚠️ | ❌ | ⚠️ | ❌ | ❌ | ❌ | ❌ | $5–$50/mo |
| **[Microsoft Copilot](https://copilot.microsoft.com)** | GPT family | DALL-E | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | Free + $20/mo |

> **💡 Tip**: Twelver is currently the **most comprehensive all-in-one** — the only platform combining 5 video engines, voice design, free media manipulation, persistent memory, and document generation (including webapps) under a single subscription. ChatGPT and Gemini are strong in chat quality but limited in generation diversity. Poe gives model access but lacks generation depth.

---

## Pricing Comparison

### Platform Subscriptions (monthly)

| Platform | Price | What you get | Value density |
|---|---|---|---|
| **ChatGPT Plus** | $20/mo | GPT chat, ~40 images, limited search, Sora (limited) | 🟡 Moderate |
| **ChatGPT Pro** | $200/mo | o-series Pro, unlimited, deep research | 🔴 Expensive |
| **Claude Pro** | $20/mo | Claude chat, Artifacts, Projects | 🟡 Moderate |
| **Gemini Advanced** | $20/mo | Gemini chat, limited generation | 🟡 Moderate |
| **Midjourney** | $10–$60/mo | Image generation only | 🟡 Moderate |
| **Runway** | $12–$76/mo | Video generation only | 🟡 Moderate |
| **Poe Standard** | $20/mo | Multi-model chat, limited generation | 🟢 Good |
| **Perplexity Pro** | $20/mo | Research only, no generation | 🟡 Moderate |
| **ElevenLabs Creator** | $5/mo | TTS only, 30min/mo | 🟢 Good |
| **Suno Pro** | $10/mo | Music only, ~500 songs | 🟢 Good |
| **Twelver Pro** | **$10/mo** | 6+ LLMs + 5 image + 5 video + 2 TTS + 2 music + search + docs + media edit + agents + memory | 🟢🟢 **Best** |

### Per-generation cost

| Generation type | Twelver | Cheapest alternative | Difference |
|---|---|---|---|
| Image (1K resolution) | ~$0.07 | ~$0.50 (DALL-E via API) | 7x cheaper |
| Video (5s, budget tier) | ~$0.10 | ~$0.35 (Kling API) | 3.5x cheaper |
| Video (5s, standard tier) | ~$0.76 | ~$1.20 (Kling Standard) | 1.6x cheaper |
| TTS per character | ~$0.01 | ~$0.015 (ElevenLabs) | 1.5x cheaper |
| Music clip | ~$0.04 | ~$0.15 (Suno per-track) | 3.8x cheaper |
| Web search query | ~$0.0025 | ~$0.08 (Perplexity per-query) | 32x cheaper |
| Media manipulation | **Free** | $12+ (Runway subscription) | ♾️ |

> **💡 Note**: Per-generation prices reflect Twelver's token+per-request model. Subscription-based platforms amortize differently — cheaper for heavy use of one modality, but add up fast when you need multiple.

---

## Choosing the Right Tool

### ✅ Pick Twelver if you need:

- **Multiple AI capabilities in one place** — one subscription for chat, images, video, voice, music, search, docs, editing
- **Budget efficiency** — $10/mo covers what costs $80+ across separate subscriptions
- **Model diversity** — 6+ LLM families, 5 image engines, 5 video engines to compare and choose
- **Voice design from text** — describe a voice character and get it synthesized (unique feature)
- **Free media manipulation** — trim, crop, stitch, extract without paying extra
- **Multimodal workflows** — generate image → animate to video → add voiceover → stitch clips, all in one chat
- **Persistent cross-session memory** — long-term context and personality preservation
- **Token-based transparency** — see exactly what you pay for, no opaque "credit" systems

### ✅ Pick ChatGPT if you need:

- **Most polished general chat experience**
- **Widest ecosystem integration** (plugins, GPTs, API)
- **Single best-in-class model** for general tasks

### ✅ Pick Claude if you need:

- **Best long-form writing quality**
- **Interactive Artifacts** (code, docs, webapps rendered inline)
- **Project-based knowledge management**

### ✅ Pick Midjourney if you need:

- **Highest artistic image quality**
- **Community-driven aesthetic exploration**

### ✅ Pick Runway if you need:

- **Best video production quality** (Gen-4)
- **Professional video editing workflows**

### ✅ Pick ElevenLabs if you need:

- **Professional-grade voiceover production**
- **Highest emotional range in TTS**

### ✅ Pick Suno/Udio if you need:

- **Full-length song composition** (2–4 min)
- **Community sharing and discovery**

### ✅ Pick Perplexity if you need:

- **Deep multi-step academic research**
- **Dedicated research UX with citations**

### ✅ Pick Cursor/Windsurf if you need:

- **Code-specific AI agent workflows**
- **IDE-integrated development assistance**

### ✅ Pick Replicate if you need:

- **Maximum model diversity** (800K+ models)
- **API-first deployment and scaling**

### ✅ Pick Stable Diffusion (local) if you need:

- **Full local control and privacy**
- **Unlimited customization** (LoRAs, ControlNet, custom checkpoints)
