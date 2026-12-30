# AI Start Here

> New to AI? Plain-English basics, the latest AI models, sourced news, prompts to try and free automations. Every fact links to its source. Updated weekly.

Content is researched with AI assistance and every fact links to the lab's or vendor's own page. If a date or access detail is not on that page, we say so rather than guess.
Canonical page: https://aistarthere.github.io/

## AI 101: what do I need to know first?

_Last updated: 2026-10-26_

### What is AI, really?

**Today's AI tools are software trained on huge numbers of examples (text, images, audio) that produce new text, images or answers from the patterns they learned.** They do not 'know' things the way a person does; they are very good at producing likely, useful-looking output. The free Elements of AI course points out that AI means different things to different people, so it helps to be specific: most people today mean chatbots like ChatGPT or Claude.

Sources: [Elements of AI, chapter 1](https://course.elementsofai.com/1/1)

### What is a chatbot like ChatGPT, Claude or Gemini?

**A chat app that sits on top of a 'model', the trained AI that actually writes the replies.** You type or speak; the model answers. Companies release new models every few weeks, which is why the Latest models table below exists.

Sources: [Latest models table (lab sources)](https://aistarthere.github.io/#models)

### Can AI be wrong?

**Yes. AI can confidently invent facts, links or numbers that sound right.** Treat it like a fast, clever intern: great for drafts and ideas, but check anything important yourself, especially health, money and legal questions. Ask it for links and open them.

### How do I write a good prompt?

**Say who it should act as, what you want, who it is for and what format you need.** Example: 'Act as a friendly tutor. Explain inflation to a 14-year-old in 5 bullet points.' Then reply with 'shorter', 'more examples' or 'now as a table'.

### Is it safe to paste personal information into a chatbot?

**Don't paste passwords, bank details, medical records or other people's private information.** Check each app's settings for whether your chats are used for training. Claude's pricing page, for example, lists model training as opt-out on its consumer plans.

Sources: [Claude plans](https://claude.com/pricing)

### Do I need to pay to use AI?

**No. ChatGPT and Claude both have free plans, with usage limits.** ChatGPT's pricing page says the free version is available to everyone; Claude's Free plan is $0. Upgrade only when you keep hitting a limit doing something genuinely useful.

Sources: [ChatGPT plans](https://chatgpt.com/pricing), [Claude plans](https://claude.com/pricing)

### Which AI chatbot should a beginner start with?

**Start with the free plan of ChatGPT or Claude; both work on web and mobile.** Both pricing pages list free chat on the web and phone apps, plus voice. Pick one, use it for a week on real tasks (an email, a plan, a summary), then try the other on the same task and compare.

Sources: [ChatGPT plans](https://chatgpt.com/pricing), [Claude plans](https://claude.com/pricing)

Go deeper (free): [Elements of AI: free online course for non-experts (University of Helsinki & MinnaLearn)](https://www.elementsofai.com/), [ChatGPT plans (what is free)](https://chatgpt.com/pricing), [Claude plans (what is free)](https://claude.com/pricing)

## What are the latest AI models?

_Last checked: 2026-12-30_

| Company | Model | Released | Good for | Free access? | Sources |
|---|---|---|---|---|---|
| Alibaba (Qwen) | Qwen-Image-3.5 | 2026-12-30 | Making and editing pictures: up to 10 reference images, 100+ rounds of consistent edits, transparent backgrounds and text in dozens of languages | No free access stated. Pay per image on QwenCloud: $0.012 (1K) or $0.024 (2K) per output image, plus $0.008 per input image | [qwencloud.com](https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1) |
| Tencent | Hy4.1 flash | 2026-12-24 | Low-cost everyday knowledge work, front-end web pages and computer use (web navigation, form filling, file organizing); text and image input, 1M-token context | Open weights on Hugging Face under the Tencent Hy License; computer use available in WorkBuddy. Priced the same as Hy4 flash on the API | [huggingface.co](https://huggingface.co/tencent/Hy4.1-flash) |
| Moonshot AI | Kimi K3.2 Flash | 2026-12-22 | Fast, low-cost everyday work: document processing, information extraction, real-time assistants and browser tasks; 1M-token context with image and video input | Available on Kimi.ai, the Kimi app, Kimi Work and Kimi Code (free tier not stated). API coming at $0.30/$1.20 per million input/output tokens; open weights promised in the coming weeks | [kimi.ai](https://www.kimi.ai/blog/kimi-k3-2-flash) |
| OpenAI | GPT-6.2 Cyber | 2026-12-21 | Specialist cybersecurity research: finding exploits and patching bugs, including in compiled software and firmware (not a general chat model) | No (available only to select Daybreak Red security customers, including through Amazon Bedrock) | [openai.com](https://openai.com/index/introducing-gpt-6-2-cyber/) |
| OpenAI | GPT-Ada (via Voyager) | 2026-12-21 | Long-running engineering, design and research problems (early-access partner program, not a general chat model) | No (limited early-access program for selected companies and researchers who register interest; available to partners in Codex, the OpenAI API and partner platforms; no prices stated) | [openai.com](https://openai.com/index/voyager/) |
| Anthropic | Claude Opus 5.6 | 2026-12-21 | Complex coding, deep analysis, visual and spatial work (dense charts, simulations, front-end web work and Claude 3D Builds) | No (Opus is not on Claude's Free plan per claude.com/pricing; available on Pro, Max, Ultra, Team and Enterprise; API is $4/$20 per million input/output tokens; fast mode on Google Cloud is $8/$40) | [anthropic.com](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) [claude.com](https://claude.com/pricing) |
| Anthropic | Claude Sonnet 5.6 | 2026-12-21 | Everyday reports, reviews, bug fixes, coding, agents and Claude 3D Builds; clearer replies than Sonnet 5.5 | Yes: new default model on Claude's Free plan on claude.ai, with limits; API is $2/$10 per million input/output tokens | [anthropic.com](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) [claude.com](https://claude.com/pricing) |
| Google | Gemini Helium | 2026-12-18 | Fast, efficient multi-step everyday tasks (comparing quotes, organizing notes, coding and parallel subagents) with a 1M-token context window | Yes: rolling out globally in the Gemini app for all users (free users get it via auto model selection when appropriate). AI Mode in Search requires Google AI Pro or Ultra; API is $1.50/$7.50 per million input/output tokens | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) |
| OpenAI | GPT-Live-1.2 | 2026-12-18 | Real-time voice conversations that listen, speak and see live camera video or phone screen shares at once (replaces Advanced Voice) | No (default voice model with live video and screen sharing on iOS and Android for Plus, Pro, Business and Enterprise users; also in Codex, Dots and the OpenAI API; prices not listed on the post) | [openai.com](https://openai.com/index/introducing-gpt-live-1-2/) |
| OpenAI | GPT-Live-1.2 Quip | 2026-12-18 | Everyday audio-only voice chats in ChatGPT with improved listening and instruction following (no live video) | Yes: default audio-only voice model for Free and Go users in ChatGPT on web, desktop, iOS and Android, including 15 new voices such as Irish English | [openai.com](https://openai.com/index/introducing-gpt-live-1-2/) [help.openai.com](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| Mistral AI (France) | Mistral 5 Flash | 2026-12-17 | Open-weight reasoning, coding and cyber-defense model (422B parameters, 24B active; built with NVIDIA) | Yes: open-weight preview on Hugging Face under the Mistral Ecosystem Open-Weight 5 license (free except for model hosters or large companies). Preview API is $0.21/$0.60 per million input/output tokens ($0.025 cached input); also on OpenRouter and for paid users in Mistral Vibe | [mistral.ai](https://mistral.ai/news/mistral-5/) |
| Mistral AI (France) | Mistral 5 Nano | 2026-12-17 | Compact open-weight reasoning and cyber-defense model (95B parameters, 7B active; runs on a single NVIDIA Hopper GPU; built with NVIDIA) | Yes: open-weight preview on Hugging Face under the Mistral Ecosystem Open-Weight 5 license (free except for model hosters or large companies). Preview API is $0.105/$0.30 per million input/output tokens ($0.0125 cached input); also on OpenRouter and for paid users in Mistral Vibe | [mistral.ai](https://mistral.ai/news/mistral-5/) |
| Google | Gemini Live 1 | 2026-12-16 | Natural, low-latency spoken conversations and production voice agents in the Gemini app and API | Rolling out in Gemini Live on mobile in the Gemini app (the post does not state whether a paid plan is needed); also in Google AI Studio and the Gemini API (gemini-live-1); prices are not listed on the post | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) |
| Google | Gemini Live Duplex 1 | 2026-12-16 | Full-duplex voice and live video/screen dialogue (can see, listen and talk at the same time) for brainstorming and live feedback | Available to try in Google AI Studio and via the Live Interactions API (gemini-live-duplex-1); no consumer chat app access or prices are stated on the post | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) |
| Google | Gemini Titanium | 2026-12-16 | Specialized frontier cybersecurity model for tough defensive security-testing workflows | No (approved partners only through Google's vetted Fairwind Beacon tier for cyber defense) | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) |
| Google | Lyria 4 | 2026-12-15 | AI music generation and co-production: plans songs, edits single sections or instrument stems, and builds around your own recordings | Rolling out in Google Flow Music, Google AI Studio, the Gemini API, and the Gemini app for eligible Google AI Ultra subscribers (broader access coming; private preview in Gemini for business). Prices are not listed on the post | [blog.google](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/) |
| Google | Gemini Decision 2 | 2026-12-15 | Developers: scoring and checking text, images, audio, video and PDFs very quickly (yes/no, multiple-choice and rubric questions), rather than writing answers | No free access stated. Paid at $0.10 per million input tokens with no charge for output, in Google AI Studio (Gemini Decisions API) and in public preview in Gemini for business (aimed at developers, not a chat app) | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) |
| DeepSeek | DeepSeek-V4.1-Flash-1214 | 2026-12-14 | Longer multi-step tasks, coding projects and computer use (with the right agent setup); finishes tasks faster than the 1017 version | Open weights on Hugging Face and ModelScope; live on DeepSeek's website, app and API (API calls unchanged; the page does not state prices) | [api-docs.deepseek.com](https://api-docs.deepseek.com/news/news261214/) |
| OpenAI | GPT-6.3 Astra | 2026-12-11 | OpenAI's new top model for the hardest work: coding, design and analysis; first Astra that can understand uploaded video and audio directly | No (not on Free or Go per the ChatGPT pricing page; rolling out to Plus, Pro, Business, Edu and Enterprise in ChatGPT and Codex; API is paid at $8/$40 per million input/output tokens) | [openai.com](https://openai.com/index/introducing-gpt-6-3-astra/) [chatgpt.com](https://chatgpt.com/pricing) |
| Google | Gemini Transcribe 1 and Transcribe Live 1 | 2026-12-10 | Turning speech into text: recordings up to 8 hours (Transcribe 1, 93 languages) and live calls and voice agents (Transcribe Live 1, 88 languages) | In the Gemini app and YouTube automatic captions (the page does not say whether a paid plan is needed), rolling out in Chrome; developers via the Gemini API and Google AI Studio, businesses via Gemini for business. The page does not list prices | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) |
| Google | Nano Banana 3 | 2026-12-08 | Creating and editing images: change one object without touching the rest, split images into layers, transparent backgrounds, consistent characters | Yes: rolling out globally to everyone in the Gemini app, Google Search and Gemini Notebook. Google AI Pro, Ultra and AI Pro for Education subscribers also get it in Google Pics and in Docs, Slides and Drive. Developers need the paid Gemini API tier (or a Pro/Ultra subscription in Google AI Studio); prices are not listed on the page | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| Microsoft | MAI Transcribe 2.5 | 2026-12-03 | Turning speech into text (65 languages), including noisy calls and meetings with several speakers | No free access stated. Paid at $0.10 per hour of audio, through Microsoft Foundry, OpenRouter, Microsoft Labs and Vercel (aimed at developers, not a chat app) | [microsoft.ai](https://microsoft.ai/news/mai-transcribe-2-5/) |
| Google | Gemini 4 Live | 2026-12-02 | Faster, more natural voice conversations with Gemini (talking out loud instead of typing) | For everyone in Gemini Live in the Gemini app and Search Live (rolling out), and on Google's new smart glasses (US and Korea first). Developers get it in preview in Antigravity, Google AI Studio and the Gemini Live API; the page does not list prices | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) |
| Google | Gemini 4 Live Translate | 2026-12-02 | Live speech translation across more than 70 languages | Yes: globally in the Google Translate app on Android and iOS (works with any headphones). In Google Meet only for eligible Google AI subscribers and Workspace customers. Developers via the Gemini Live API and Google AI Studio; the page does not list prices | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) |
| Amazon | Amazon Ergo | 2026-12-01 | Fast, low-cost coding and agent work; Amazon's first open-weights model | Open weights, free-of-charge licence (commercial use allowed under Amazon's acceptable use policy). On Amazon Bedrock it is paid at $1/$3 per million input/output tokens; no free consumer chat app is stated | [aboutamazon.com](https://www.aboutamazon.com/amazon-ergo) |
| Google | Gemini 4 Neon | 2026-11-18 | Fast, lower-cost help with complex coding, analysis, documents and research; sits between Hydrogen (everyday) and Carbon (hardest work). Tasks in Gemini can now run on it | No. Google AI Pro and Ultra subscribers in the Gemini app (model drop-down) and Antigravity; paid Gemini API at $3/$15 per million input/output tokens | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) |
| OpenAI | GPT-6.2 Astra | 2026-11-17 | Previous top OpenAI model for the hardest projects (superseded by GPT-6.3 Astra); slides, spreadsheets, documents and code | No (Plus, Pro, Enterprise and Edu in ChatGPT Work and Codex; API is paid at $8/$40 per million input/output tokens) | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/) |
| OpenAI | GPT-6.2 Sol | 2026-11-17 | Everyday work, writing and multi-step tasks; OpenAI says smarter and more efficient than GPT-6.1 Sol | No (Plus, Pro, Enterprise and Edu in ChatGPT Work and Codex; since 14 Dec ChatGPT's separate Chat and Work tabs are merged into one conversation for Plus, Pro and Business; API is paid at $2/$10 per million input/output tokens) | [openai.com](https://openai.com/index/introducing-gpt-6-2-astra-sol/) [help.openai.com](https://help.openai.com/en/articles/6825453-chatgpt-release-notes) |
| Microsoft | MAI Code 2 | 2026-11-17 | Everyday coding: debugging, multi-file changes, dashboards and visual front-end work (not yet tuned for very long or research tasks) | No free access stated. Available in GitHub Copilot (the page does not say which plans or list prices) | [microsoft.ai](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/) |
| Microsoft | MAI Code 2 Flash | 2026-11-17 | High-volume coding help: code explanations, small edits and routine fixes at lower cost | No free access stated. Available in GitHub Copilot and in limited-access preview in Microsoft Foundry (prices not listed) | [microsoft.ai](https://microsoft.ai/news/introducing-mai-code-2-and-mai-code-2-flash/) |
| Alibaba (Qwen) | Qwen4-Max | 2026-11-16 | Coding, agent tasks and visual reasoning for work, creative and research projects | No free access stated. On QwenCloud (Token Plan and API), QwenWork and QwenStudio. The page says smaller open-weight Qwen4 models are coming soon | [alibabacloud.com](https://www.alibabacloud.com/en/press-room/alibaba-unveils-qwen4-max) |
| Tencent | Hy4 flash | 2026-11-16 | Previous low-cost Hy flash model (superseded by Hy4.1 flash, released 24 Dec 2026, at the same price): research, documents, slide decks, simple web pages and computer use | The free WorkBuddy offer and 50% API discount ran until 30 Nov 2026 and have ended; the page does not say what WorkBuddy costs now. Also in Yuanbao, WeCom, QQ, ima and Marvis. API on Tencent Cloud TokenHub about $0.07/$0.28 per million input/output tokens | [tencent.com](https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/) |
| Google | Gemini 4 Hydrogen | 2026-11-12 | Fast everyday coding and agent-style tasks; also used in Google Search | Yes, in the Gemini app (auto-selected for free users when it fits) and in Google Search for all users | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) |
| Google | Gemini 4 Carbon | 2026-11-10 | Google's strongest model for hard coding, long research and cybersecurity work | No. Paid Gemini API (introductory price ended 30 Nov 2026; now $4/$20 per million input/output tokens), and Google AI Ultra subscribers in the Gemini app, AI Mode in Search, and Antigravity | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) |
| Anthropic | Claude Fable 5.2 | 2026-11-09 | The hardest technical work: long coding jobs, science, maths and research | No (not on Claude's Free plan; Pro via usage credits; Max and Ultra include some Fable use) | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2) [claude.com](https://claude.com/pricing) |
| Anthropic | Claude Mythos 5.2 | 2026-11-09 | Same model as Fable 5.2, for vetted cybersecurity and life-sciences organisations | No (Cyber and Life Sciences Verification Programmes only) | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-2) [claude.com](https://claude.com/pricing) |
| Mistral AI (France) | Mistral Large 4 (Le Chonk) | 2026-10-29 | Open-weight European model for coding, documents and defensive security; you can run it yourself | Yes: open weights on Hugging Face (Mistral Ecosystem Open-Weight licence; Model-as-a-Service needs a separate licence). API priced at $0.70/$2.10 per million tokens | [mistral.ai](https://mistral.ai/news/mistral-large-4-oss/) [mistral.ai](https://mistral.ai/news/mistral-large-4/) |
| Moonshot AI | Kimi K3.1 Pro | 2026-10-24 | Coding, 3D creation, financial research | Yes: on Kimi.ai and apps; open weights on Hugging Face (moonshotai/Kimi-K3.1-Pro) | [kimi.ai](https://www.kimi.ai/blog/kimi-k3-1-pro) [huggingface.co](https://huggingface.co/moonshotai/Kimi-K3.1-Pro) |
| DeepSeek | DeepSeek-V4.1-Flash-1017 | 2026-10-17 | Previous version (superseded by V4.1-Flash-1214): building whole projects with code; cheaper, shorter answers than the version before | Open weights on Hugging Face; live on DeepSeek website and app (price not stated) | [api-docs.deepseek.com](https://api-docs.deepseek.com/news/news261017/) |
| Meta | Muse Spark Open | 2026-10-15 | Open-weight model for coding and agents you can run yourself (needs very powerful hardware) | Weights downloadable; Meta says the licence lets many developers use it free | [research.meta.ai](https://research.meta.ai/blog/muse-spark-open) |
| Meta | Muse Wonder | 2026-10-12 | Agent-style tasks, e.g. insurance claims, leases, building an app | API and Muse Code now; Muse consumer rollout first to subscribers (12 Oct post). A 6 Nov post rolled Wonder-trained specialised models to Muse and Meta AI users | [about.fb.com](https://about.fb.com/news/2026/10/introducing-muse-wonder-models/) |
| Anthropic | Claude Haiku 5.5 | 2026-10-07 | Fast, cheap summaries, sorting and high-volume tasks | Haiku is on Claude's Free plan, with limits (version not named) | [anthropic.com](https://www.anthropic.com/claude-haiku-5-5) [claude.com](https://claude.com/pricing) |
| Google | Gemini 4 Argon | 2026-09-30 | Complex software engineering, legal/finance work, cyber defence | No. Paid Gemini API (introductory price ended 30 Nov 2026; now $4/$20 per million input/output tokens), and Google AI Pro/Ultra in the Gemini app and AI Mode in Search (Ultra also in Antigravity); not on the free tier | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/) [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-argon/) |
| OpenAI | GPT-6.1 Sol | 2026-09-29 | Previous Sol release for coding, PDFs/documents and multi-step business tasks (superseded by GPT-6.2 Sol) | No (Plus and above in ChatGPT; API is paid) | [openai.com](https://openai.com/index/introducing-gpt-6-1-sol/) [chatgpt.com](https://chatgpt.com/pricing) |
| Anthropic | Claude Sonnet 5.5 | 2026-09-28 | Previous Sonnet release for everyday tasks, fixing bugs, documents, slides and spreadsheets (superseded by Claude Sonnet 5.6; listed as Legacy on claude.com/pricing) | Superseded on Claude's Free plan by Claude Sonnet 5.6 (21 Dec 2026); listed as Legacy on claude.com/pricing | [anthropic.com](https://www.anthropic.com/claude-sonnet-5-5) [claude.com](https://claude.com/pricing) |
| OpenAI | GPT-6 Luna | 2026-09-22 | Fast, low-cost everyday work | Yes: the ChatGPT pricing page lists GPT-6 Luna on the Free and Go plans (launch post said Free and Go get it in the desktop app) | [openai.com](https://openai.com/index/introducing-gpt-6-sol-and-luna/) [chatgpt.com](https://chatgpt.com/pricing) |
| Anthropic | Claude Opus 5.5 | 2026-09-22 | Previous Opus release for long, complex coding and knowledge work (superseded by Claude Opus 5.6; listed as Legacy on claude.com/pricing) | No (Opus is not on the Free plan) | [anthropic.com](https://www.anthropic.com/claude-opus-5-5) [claude.com](https://claude.com/pricing) |
| SpaceX Super Intelligence (x.ai) | Grok 4.7 | 2026-09-21 | Coding and knowledge work | No free consumer access listed. The announcement names Cursor, Grok Build, the Grok API (from $2/$6 per million tokens), third-party coding harnesses, and model routers and cloud platforms | [x.ai](https://x.ai/news/grok-4-7) |
| Anthropic | Claude Fable 5.1 | 2026-09-15 | Previous Fable release for long-running coding, knowledge work and research (superseded by Fable 5.2) | No (not on Claude's Free plan; Pro via usage credits) | [anthropic.com](https://www.anthropic.com/claude-fable-and-mythos-5-1) [claude.com](https://claude.com/pricing) |
| OpenAI | GPT-6 Astra | 2026-09-03 | Previous top OpenAI model for the hardest work (superseded by GPT-6.2 Astra) | No (ChatGPT Plus, Pro, Business and Enterprise; not on the Free plan) | [openai.com](https://openai.com/index/gpt-6-astra/) [openai.com](https://openai.com/index/safety-overview-gpt-6-astra/) |
| Google | Gemini 3.8 Flash | 2026-09-02 | Low-cost reasoning and coding 'workhorse' | No free consumer access listed. In the Gemini app, AI Mode in Google Search and Gemini in Google Sheets it is for Google AI Pro and Ultra subscribers. Developers can use it in the Gemini API (introductory price $0.75/$3.75 per million input/output tokens until 31 Dec 2026, then $1.50/$7.50) via Google AI Studio, Android Studio and Antigravity | [blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/) |

## What's new in AI this week?

_Last updated: 2026-12-30_

### Anthropic removes a hidden fraud test from Claude Desktop and deletes the data (2026-12-29)

Anthropic said it has turned off a fraud-prevention test that ran in the Claude Desktop app from 15 to 27 December on fewer than 10% of Free, Pro, Max and Ultra accounts. The test collected device details such as hashed hardware IDs, processor and memory, antivirus and disk-encryption status, whether a VPN was in use, and time zone and country. Anthropic says it did not read chats, documents or anything you typed, that it is deleting the collected data, and that the test never ran on Team, Enterprise or API accounts. The Guardian reported that independent researchers found the tool before Anthropic switched it off. Why it matters: If you use the Claude Desktop app, let it update (or download the latest version from claude.ai/download) to remove the leftover code. It is a good reminder that desktop AI apps can see more of your computer than a browser tab can. [Source](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude)

### Google says an attacker copied code for two Gemini models over Christmas (2026-12-29)

Google said that on 24 and 25 December an attacker used a weakness involving an employee credential to get into a standalone cloud testing environment and copy code from versions of two Gemini models, Gemini 4 Hydrogen and Gemini 4 Carbon. Google says there are no signs of access to customer, user or training data, no model tampering, and no access to its unreleased models. Its products are running normally and it is working with law enforcement. Why it matters: Google says your Gemini chats and account data were not touched, so you don't need to do anything. It shows that AI companies are now a major target for hackers. [Source](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)

### Mistral warns some Vibe users that their workspaces were accessed in November (2026-12-24)

Mistral AI started telling affected customers on 24 December that an intruder got into a limited number of the temporary cloud workspaces (sandboxes) behind its Vibe coding and productivity tools on 3 and 4 November. Depending on how people used Vibe, exposed data may include source code, uploaded files and session histories. Mistral says it contained the access within hours and that data sent to Vibe after 4 November was not exposed. It has advised affected users to replace any passwords, keys or other secrets stored there. Why it matters: Only paste passwords or private keys into AI tools when you really have to. If you did, and the company reports a breach, change them straight away. [Source](https://www.securityweek.com/mistral-ai-discloses-security-breach-affecting-vibe-users/)

### Alibaba releases Qwen-Image-3.5 for making and editing pictures (2026-12-30)

Alibaba's Qwen team released Qwen-Image-3.5, a model that creates pictures from text and edits existing ones. Alibaba says it can combine up to 10 reference images in one request, stays consistent through more than 100 rounds of edits, makes images with transparent backgrounds, and writes text in dozens of languages. On Alibaba's QwenCloud it costs $0.012 per 1K picture or $0.024 per 2K picture, plus $0.008 for each image you send in. Why it matters: It is pay-per-picture through Alibaba's cloud for now, so it's aimed at developers rather than casual users. For free picture-making, stick with the image tools inside the chat apps you already use. [Source](https://www.qwencloud.com/models/qwen-image-3.5?region=ap-southeast-1)

## What can I try with AI today?

_Last updated: 2026-10-26_

### Ask it to teach you something (ChatGPT (Free) - Study mode)

Prompt: "I want to understand how mortgages work in Ireland. Teach me step by step, ask me one question at a time, and check I understood before moving on."

Tip: ChatGPT's pricing page lists Study mode on the Free plan. Check anything Ireland-specific with an official source. [Source](https://chatgpt.com/pricing)

### Fix an email you're dreading (Any free chatbot)

Prompt: "Rewrite this email so it is polite but firm, under 120 words, and ends with one clear next step: [paste email]"

Tip: Ask for 3 versions, then say which one you like and why.

### Plan a week of dinners on a budget (Any free chatbot)

Prompt: "Plan 5 weeknight dinners for 2 adults, under 30 minutes each, using ingredients from an Irish supermarket. Give me one combined shopping list grouped by aisle."

Tip: Do not trust its prices. Use it for the plan and the list only.

### Have a spoken conversation (ChatGPT or Claude voice mode (Free, limited))

Prompt: "Let's practise a job interview for a [role]. Ask me one question at a time and give me feedback after each answer."

Tip: Both pricing pages list voice on their free plans (ChatGPT says 'limited'). [Source](https://claude.com/pricing)

### Build a tiny app without coding (Claude (Free) - Artifacts)

Prompt: "Make me a simple interactive tip calculator in euro that splits a bill between friends."

Tip: Claude's Free plan lists 'Create Artifacts'. Then try: 'add a dark mode'. [Source](https://claude.com/pricing)

### Make it show its sources (Claude (Free) - web search)

Prompt: "What changed in the latest AI model releases this month? Give me links to the official announcements for every claim."

Tip: Click the links. If one doesn't support the claim, don't use the claim. [Source](https://claude.com/pricing)

### Turn a photo into notes (ChatGPT (Free) - vision (limited))

Prompt: "Here's a photo of my whiteboard. Turn it into tidy meeting notes with action items and owners."

Tip: Never upload photos of IDs, bank cards or other people's private info. [Source](https://chatgpt.com/pricing)

## Which everyday tasks can I automate for free?

_Last updated: 2026-11-13_

The idea with the most votes becomes the next full guide. We announce it in the weekly newsletter.

Voted for by readers, now a full guide: [How to turn receipt photos into an expenses sheet with AI](https://aistarthere.github.io/receipts-to-expenses-sheet-with-ai/)

### Log important emails to a spreadsheet automatically

Level: Beginner. Time: 20 min. Tools: Zapier (Free), Gmail, Google Sheets.

1. Make a Google Sheet with columns: Date, From, Subject.
2. In Zapier, create a Zap. Trigger: Gmail 'New email matching search' (e.g. from:bank OR subject:invoice).
3. Action: Google Sheets 'Create spreadsheet row' and map Date, From and Subject.
4. Test it, then turn it on. Zapier's free plan allows two-step Zaps, 100 tasks a month and checks every 15 minutes.
5. If a step says 'Premium', it isn't on the free plan. Pick a different app.

Free-plan limits: https://zapier.com/pricing

### Collect feedback with a form and get a weekly AI summary

Level: Beginner. Time: 25 min. Tools: Tally (Free), Google Sheets, ChatGPT or Claude (Free).

1. Build a short feedback form in Tally (3 to 5 questions).
2. In the form's Integrations tab, connect Google Sheets. Every response becomes a new row (free on all Tally plans).
3. Once a week, copy the new rows and paste them into a chatbot with: 'Summarise the top 3 themes, the most common complaint, and one quick fix.'
4. Add the summary to a 'Weekly notes' tab so you can see trends.

Free-plan limits: https://tally.so/help/google-sheets-integration

### A reusable 'meeting notes to action items' assistant

Level: Beginner. Time: 15 min. Tools: Claude (Free) - Projects.

1. In Claude, create a Project called 'Meeting notes'. The Free plan allows up to 5 Projects.
2. Add these instructions: 'When I paste notes or a transcript, return: 1) 3-line summary, 2) decisions, 3) action items as a table (owner, task, due date), 4) open questions.'
3. After each meeting, paste your rough notes into a new chat inside the Project.
4. Copy the action-item table into your to-do app or email.

Free-plan limits: https://claude.com/pricing

### Build your own weekly news digest

Level: Intermediate. Time: 40 min. Tools: Make (Free), Google Sheets, Any free chatbot.

1. Pick 3 to 5 sites you trust that have an RSS feed.
2. In Make, create a scenario: an RSS 'Watch RSS Feed Items' module, then a Google Sheets 'Add a Row' module (map title, link and date). Those are the module names in Make's help for RSS and Google Sheets.
3. Schedule it to run once a day. Make's free plan gives 1,000 credits a month, and most actions use 1 credit.
4. On Fridays, paste the week's rows into a chatbot: 'Group these into themes and write a 5-bullet digest with the links.'

Free-plan limits: https://www.make.com/en/pricing

### A personal FAQ helper for your small business or club

Level: Beginner. Time: 30 min. Tools: ChatGPT (Free) - Projects.

1. Write your opening hours, prices, policies and common answers into one document.
2. In ChatGPT, create a Project (listed on the Free plan) and add the document.
3. Instruction: 'Answer customer questions using only this document. If the answer isn't there, say so and suggest they contact us.'
4. Paste a customer's question in, review the draft, then send it yourself. Don't let it reply unsupervised.

Free-plan limits: https://chatgpt.com/pricing

### Turn a job advert into a tailored application checklist

Level: Beginner. Time: 15 min. Tools: ChatGPT or Gemini (Free).

1. Copy the job advert (or just the requirements section) into a new chat in ChatGPT or Gemini.
2. Underneath, add a short list of your relevant experience. Leave out private details: no PPS number, address, phone number or exact current salary unless you would be happy for a stranger at that company to see them.
3. Use this prompt: 'Here is a job advert and a short list of my experience. Give me: 1) a checklist of the main requirements, marked as "I have this", "I can show something close", or "I don't have this" based only on what I wrote, 2) five things I should mention in an application, 3) five likely interview questions. If the advert doesn't mention something, say so rather than guessing.'
4. Check every tick against the advert and your own experience before you use it.

Free-plan limits: https://chatgpt.com/pricing

## How do I get the weekly AI Start Here email?

A free email every Monday: one practical AI task to try, plus what changed that week. Subscribe: https://aistarthere-newsletter.beehiiv.com/

Free starter guide: [Your first 5 things to try with AI](https://aistarthere.github.io/starter-guide/) ([PDF](https://aistarthere.github.io/starter-guide/ai-start-here-starter-guide.pdf))

## Built by our founder: Vaultin Filer (not a paid ad)

Our founder used AI tools to build and launch a real Android app, Vaultin Filer – Your Files Sorted, now live on Google Play.

It's a personal vault for everyday household paperwork — receipts, warranties, insurance policies, manuals, and family documents — with on-device text recognition, automatic renewal reminders, tap-to-dial car insurance breakdown and claims numbers, and no ads or analytics. (Android only for now; iPhone planned.)

- **Try it free on Google Play:** [Vaultin Filer on Google Play](https://play.google.com/store/apps/details?id=com.sortedfiler.app)
- **Website:** [getvaultin.com](https://getvaultin.com) | **40-second walkthrough:** [watch on YouTube](https://www.youtube.com/watch?v=o8ggKs2FtQA)
- **Reader perk:** enter `LAUNCH50` in **Settings → Promo code** to expand the Free plan to 50 items, up to 50 MB per file, and 100 MB total storage (valid until 31 March 2027). Optional paid plans start from €1/month or €10/year.

