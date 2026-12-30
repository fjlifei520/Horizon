---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: "en"
---

{% raw %}
> From 51 items, 13 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP Linux remote kernel memory corruption on default configuration](#item-tech-news-1) ⭐️ 8.0/10
2. [Google Reports Unauthorized Exfiltration From AI Testing Environment](#item-tech-news-2) ⭐️ 8.0/10
3. [glibc locale bug enables passwordless local root escalation](#item-tech-news-3) ⭐️ 8.0/10
4. [Agent Sprite Forge Claims Playable Browser Game Generation](#item-tech-news-4) ⭐️ 7.0/10
5. [Telegram Open-Sources TinyASR for On-Device 75-Language Speech Recognition](#item-tech-news-5) ⭐️ 7.0/10
6. [SpaceX Files FCC Application for 605-Satellite Lunarlink Network](#item-tech-news-6) ⭐️ 7.0/10
7. [NHTSA Expands Tesla Door Handle Probe to 3.7M Vehicles](#item-tech-news-7) ⭐️ 7.0/10
8. [Sony PlayStation Policy May Use Personal Data for AI Training](#item-tech-news-8) ⭐️ 7.0/10
9. [Nvidia Clients Weigh Google and AMD Chips; Google Targets 2027 Parity](#item-tech-news-9) ⭐️ 7.0/10
10. [ByteDance SeedWorld Preview Claims Real-Time World Model Lead](#item-tech-news-10) ⭐️ 7.0/10
11. [Alibaba Releases Qwen-Audio-4 Speech Models with TTS Claims](#item-tech-news-11) ⭐️ 7.0/10

**Technology Blog**
1. [Cloud TPU Backend for vLLM-Omni Image and Video Generation](#item-tech-blog-1) ⭐️ 5.0/10

**Financial News**
1. [Oracle Arranges Broadcom Financing for OpenAI Chips](#item-finance-news-1) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP Linux remote kernel memory corruption on default configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 8.0/10

A Linux kernel remote memory corruption issue called ConfusedTCP was reported in an OSS Security advisory dated December 29, 2026, with the advisory title stating it affects default configurations. The affected audience is Linux system operators and users of the vulnerable kernel. The supplied item links to the advisory but does not include the full technical write-up.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The OSS Security advisory identifies CVE-2026-157840 and says the remote kernel memory corruption path became possible in Linux v3.6, released in 2012. It also describes default-configuration attack methods involving an ICMPv4 error that quotes a packet sent from 127.0.0.6 to 127.0.0.6.

**「Impact」** The advisory states that a remote unauthenticated attacker can trigger an out-of-bounds read of a value the kernel uses as a pointer for an increment, so exposed Linux systems should be checked against the advisory and available fixes.

**「Community discussion」** Commenters highlighted practical caveats: one argued the blast radius is not universal because the advisory later says 7.4 is not affected, and another supplied a corrected iptables command after the mailing-list archive mangled the original. Other comments discussed disclosure timing and OpenBSD's removal of IPv4-over-IPv6 sockets as a preemptive design mitigation.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE- 2026 -157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#remote-exploitation`, `#open-source-security`, `#networking`

---

<a id="item-tech-news-2"></a>
### [Google Reports Unauthorized Exfiltration From AI Testing Environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google disclosed an unauthorized exfiltration incident affecting an AI testing environment, with the report pointing to possible exposure of model-related code. The available details do not establish the exact scope, affected assets, or whether user data was affected. For Google and organizations building AI systems, the incident raises immediate questions about protecting proprietary model code in isolated test environments.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Background」** Google's post describes unauthorized external access to a standalone cloud testing environment hosting Gemini models on December 24 and 25, 2026. The copied material was described as code from versions of two widely available AI models, and reports linked those models to Gemini 4 Hydrogen and Carbon.

**「Impact」** Security teams should treat AI testing environments as high-value targets and review access controls, segmentation, and logging, because the disclosed concern is proprietary model code exposure even when user-data impact is unconfirmed.

**「Community discussion」** Commenters debated whether Google should publicize the incident without known user-data impact; some treated possible loss of proprietary model code as a major security failure, while others found the disclosure confusing and speculated that the exposed asset may have been inference code or a way to run models on external infrastructure.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://steamdb.com/en/ai/google-gemini-4-code-stolen">Hacker copied code of Gemini 4 Hydrogen and Carbon, Google says...</a></li>
<li><a href="https://www.zerohedge.com/technology/google-hacked-over-christmas-attacker-walks-gemini-4-code-using-employee-credential">Google Hacked Over Christmas: Attacker Walks Off With... | ZeroHedge</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#data exfiltration`, `#Google`, `#software engineering`, `#tech industry`

---

<a id="item-tech-news-3"></a>
### [glibc locale bug enables passwordless local root escalation](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A Wakefield AI agent reportedly found a 26-year-old glibc local privilege escalation bug while testing German error messages, allowing ordinary Linux users to obtain root without a password by changing locale settings. Wakefield says the issue reproduced on Ubuntu, Debian, and Fedora, that writing an exploit cost only pennies, and that it was fixed on Dec. 8. Systems that have not applied the glibc update should be treated as exposed until patched.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** The issue is tracked as CVE-2026-136270 and affects glibc versions from 2.2 through 2.44, where OUTPUT\_CHARSET is not sanitized and is passed to AT\_SECURE programs. The glibc loader normally removes dangerous environment variables before a setuid program starts, but this variable was missing; when UTF-7 is selected, translated messages may not be terminated with a null byte, allowing crafted values to be interpreted. Wakefield agents set LANGUAGE=de and OUTPUT\_CHARSET=UTF-7 on Debian 12 and ran su with invalid arguments.

**「Impact」** Unpatched Linux systems may allow ordinary local users to gain root without a password through locale/charset settings, so administrators should apply the glibc update immediately and prioritize exposed hosts.

**「Community discussion」** Commenters argued the flaw reflects unsafe string and environment-variable handling, including a blacklist that missed OUTPUT\_CHARSET, UTF-7’s +AA encoding of NUL bytes, and charset parsing that ignores unknown options. Other comments extended the thread into broader opinions about AI-driven security discovery and legacy C compatibility, rather than established facts.

<details><summary>References</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://security-tracker.debian.org/tracker/CVE-2026-136270">CVE -2026-136270</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc - cve -2026-136270: Read-only check for the glibc ...</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security`, `#privilege-escalation`, `#Linux`, `#open-source`

---

<a id="item-tech-news-4"></a>
### [Agent Sprite Forge Claims Playable Browser Game Generation](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

0x0funky/agent-sprite-forge is a trending Python GitHub repository that packages AI agent skills for turning requests into 2D game assets and playable browser games. The repository listing reports 14,066 total stars and 2,086 stars gained on the reporting day. Its description says the skills can produce characters, moves, maps, and complete browser-playable games, but the supplied item does not detail supported agent runtimes, output quality, or installation steps.

github · 0x0funky · Dec 30, 09:33

**「Background」** Agent Sprite Forge is described as an agent-skill package for tools such as Claude Code, Codex, and Grok that converts prompts into 2D sprite sheets, transparent PNG frames, animated GIFs, and character action animations from a master still. The skills are said to use a SKILL.md format that agents read from their own skills folders.

**「Impact」** The rapid star growth gives AI-assisted game prototyping users a visible open-source option for generating 2D game content, but engineers should verify the repository's actual skill files and supported agent integrations before relying on it for production workflows.

<details><summary>References</summary>
<ul>
<li><a href="https://aiticker.site/skills/0x0funky/agent-sprite-forge/">Agent Sprite Forge — Agent Skills : install, README &amp; stats</a></li>
<li><a href="https://github.day/resources/agent-sprite-forge">agent - sprite - forge : Agent Skill for generating… | github .day</a></li>

</ul>
</details>

**Tags**: `#AI agents`, `#game development`, `#generative AI`, `#open source`, `#Python`

---

<a id="item-tech-news-5"></a>
### [Telegram Open-Sources TinyASR for On-Device 75-Language Speech Recognition](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram published tinyasr on GitHub and Hugging Face, an open-source speech-recognition library with INT4-quantized Zipformer models supporting 75 languages. Each model is about 30–38 MiB and can run on mobile, desktop, and browser/WebAssembly. Founder Pavel Durov claims it is the top Hugging Face model in its category and the best on-device speech-to-text model across those languages; that ranking and “best” claim are attributed to him, not independently verified here.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR uses INT4 quantization to keep model weights compressed in memory, reducing download size and RAM use. It also includes tinylid, a 4-bit Whisper-tiny-based spoken-language identifier, to detect the language before ASR.

**「Impact」** Developers can add on-device multilingual transcription to mobile, desktop, and browser projects with roughly 30–38 MiB per model, potentially avoiding cloud APIs and network latency. The project’s own benchmark compares INT4 models against on-device, open-weight, and cloud ASR systems across 73 languages and 209 benchmarks, so teams should review the methodology before relying on accuracy claims.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/blob/main/README.md">README.md · TelegramMessenger/ TinyASR at main</a></li>
<li><a href="https://dkaraush.github.io/tinyasr/benchmark.html">tinyasr — Multilingual ASR Benchmark</a></li>

</ul>
</details>

**Tags**: `#speech-recognition`, `#open-source`, `#edge-ai`, `#model-quantization`, `#telegram`

---

<a id="item-tech-news-6"></a>
### [SpaceX Files FCC Application for 605-Satellite Lunarlink Network](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 7.0/10

SpaceX has filed an FCC application for Lunarlink, a proposed 605-satellite communications system intended to provide lunar-surface coverage and Earth-Moon relay services for missions including Starship. The filing describes 288 satellites in lunar orbit and 317 in cislunar space, with lunar orbits spanning 300 to 1,800 km across up to 10 layers and an additional sub-300 km imaging layer. Each satellite is specified at about 2,500 kg with a 5-year design life, launched by Starship and linked via optical paths to Starlink, using phased-array antennas for rover control, navigation, and crewed data transmission.

telegram · zaihuapd · Dec 29, 16:39

**「Background」** The filing seeks FCC approval before SpaceX could operate the proposed lunar and cislunar satellite network. Reporting on the application says circular lunar orbits at 50- to 90-degree inclinations would provide the primary connectivity pathway for the lunar surface, with orbital configurations adjusted as satellites are deployed to optimize coverage.

**「Impact」** If approved and deployed, Lunarlink would give lunar surface and cislunar missions a dedicated relay, navigation, and imaging layer, potentially supporting continuous rover teleoperation, lunar navigation, and crewed spacecraft data transmission without relying solely on direct Earth links.

<details><summary>References</summary>
<ul>
<li><a href="https://interestingengineering.com/space/spacex-lunarlink-satellite-network-moon-fcc-approval">SpaceX seeks approval for 605 - satellite Lunarlink network around...</a></li>
<li><a href="https://timesofindia.indiatimes.com/technology/tech-news/as-spacex-seeks-fcc-permission-to-launch-a-network-of-605-satellites-on-moon-elon-musk-explains-why-spacex-wants-to-give-moon-its-own-starlink/articleshow/137152098.cms">As SpaceX seeks FCC permission to launch a network of 605 ...</a></li>

</ul>
</details>

**Tags**: `#SpaceX`, `#satellite communications`, `#FCC`, `#space technology`, `#lunar infrastructure`

---

<a id="item-tech-news-7"></a>
### [NHTSA Expands Tesla Door Handle Probe to 3.7M Vehicles](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

On Dec. 28, NHTSA expanded its Tesla electronic door handle investigation to about 3.7 million Model S, X, 3, Y and Cybertruck vehicles. The agency opened an engineering analysis after receiving 34 failure complaints, including 29 reports of occupants being trapped and one injury. NHTSA said the handles and locks rely on the 12-volt battery after high-voltage power is lost, so a dead battery can require external jump-start power to enter.

telegram · zaihuapd · Dec 30, 00:05

**「Background」** The new engineering analysis broadens a preliminary evaluation that began in September 2025. The issue centers on Tesla’s electronic door handles and locks, which remain dependent on the 12-volt battery when the high-voltage system is off.

**「Impact」** Owners of affected Tesla vehicles may need to know how to locate and use the mechanical interior release, because a dead 12-volt battery can leave occupants dependent on external jump-start power or other emergency access.

**Tags**: `#automotive-safety`, `#Tesla`, `#NHTSA`, `#hardware`, `#regulation`

---

<a id="item-tech-news-8"></a>
### [Sony PlayStation Policy May Use Personal Data for AI Training](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

Sony has notified PlayStation users that a privacy policy update may allow personal data to be used to develop and train artificial intelligence and machine learning models. The policy revision took effect September 29, but users received email notice after Christmas. The new policy does not provide an explicit opt-out from AI training; users can only limit data collection scope, disable targeted advertising, and disable voice transcription collection. Sony says the change makes the policy more consistent and easier to understand, but did not specify which data will be used or confirm whether AI training has already been deployed.

telegram · zaihuapd · Dec 30, 01:24

**「Background」** Reports describe the change as PlayStation Privacy Policy Version 10, listed as effective September 29, 2026, with notification emails reaching users around December 26. The timing matters because the policy change took effect before users were notified, raising questions about retroactive consent and opt-out availability.

**「Impact」** For PlayStation account holders, the practical consequence is that they cannot directly choose whether their personal data may be used for AI training; they can only reduce some data collection categories, so privacy-sensitive users must review settings and watch for future policy notices.

<details><summary>References</summary>
<ul>
<li><a href="https://kotaku.com/sony-updates-playstation-privacy-policy-to-retroactively-allow-for-the-developing-and-training-of-ai-and-users-seemingly-cant-opt-out-2001014144">Sony Updates PlayStation Privacy Policy To Retroactively Allow For...</a></li>
<li><a href="https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html">Sony updates PlayStation privacy policy with AI rules users can&#x27;t opt ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#privacy`, `#machine learning`, `#data policy`, `#gaming`

---

<a id="item-tech-news-9"></a>
### [Nvidia Clients Weigh Google and AMD Chips; Google Targets 2027 Parity](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reports that Nvidia’s AI-chip customers are increasingly willing to discuss moving to Google TPUs or AMD chips, and that Google expects its 2027 chip output to match Nvidia’s. Meta has agreed to rent most of the 2027 TPU capacity from a Google-Blackstone joint venture, while Microsoft’s commercial business CEO said the company will continue developing its own chips to avoid dependence on any single supplier. The report says the short-term financial impact may be limited because Nvidia still describes its chips as supply-constrained and expects 75% revenue growth next fiscal year.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** The story concerns AI accelerator supply: Nvidia is the incumbent supplier, while Google’s self-developed TPUs and AMD chips are presented as alternatives for customers seeking capacity and independence.

**「Impact」** Large AI customers are actively reducing single-supplier dependence: Meta has secured most 2027 TPU capacity through a Google-Blackstone venture, and Microsoft says it will keep building its own chips. This makes Nvidia’s future market share more sensitive to Google’s 2027 output target, although the report does not indicate an immediate revenue shift for Nvidia.

**Tags**: `#AI chips`, `#Nvidia`, `#Google TPU`, `#AMD`, `#tech industry`

---

<a id="item-tech-news-10"></a>
### [ByteDance SeedWorld Preview Claims Real-Time World Model Lead](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance's Seed team released SeedWorld 1.0 Preview, a world model that generates real-time interactive virtual worlds from prompts or images for invited enterprise users. The company says it leads five public benchmarks, including a physical-prediction score of 61.00 versus 55.10 for the second place, and supports control over viewpoint, object motion, events, character commands, object trajectories, and synchronized audio. ByteDance also claims the model can train robots and improve real-machine task success, but the preview is not generally available.

telegram · zaihuapd · Dec 30, 03:04

**「Background」** ByteDance Seed is the company's AI research team, established in 2023 to pursue general-intelligence approaches. SeedWorld was first shown at the December 16 Volcano Engine FORCE conference and is planned for ByteDance's Dreamina creative suite.

**「Impact」** For robotics and simulation developers, the main consequence is limited: only invited enterprises can test the claimed real-time control and robot-training capabilities now, while other users must wait, so independent benchmark validation and integration decisions are delayed.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/">ByteDance Seed</a></li>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**Tags**: `#AI`, `#world models`, `#ByteDance`, `#robotics`, `#benchmarks`

---

<a id="item-tech-news-11"></a>
### [Alibaba Releases Qwen-Audio-4 Speech Models with TTS Claims](https://www.ithome.com/1/049/656.htm) ⭐️ 7.0/10

Alibaba released the Qwen-Audio-4 speech model family on December 30 for developers using the Qwen AI platform, including Live real-time interaction, TTS speech synthesis, and ASR speech recognition. Alibaba says the TTS model ranks first globally on Artificial Analysis for speech synthesis and voice cloning, supports 138 languages and 24 dialects, and reports a 2.16% Chinese error rate. The company also says some post-training was completed on its self-developed T-Head Zhenwu 810 chip, while Live pricing is listed as low as 0.18 yuan per minute.

telegram · zaihuapd · Dec 30, 07:04

**「Background」** Alibaba’s Qwen-Audio TTS line already had hosted releases: Qwen-Audio-3.0-TTS debuted in July 2026 and claimed the top Artificial Analysis text-to-speech spot, while Qwen-Audio-3.1-TTS-Plus was later listed as first on both arenas. The Qwen-Audio-4 announcement therefore extends an existing API-based speech product family rather than introducing an isolated model.

**「Impact」** Developers building voice assistants, customer-service bots, or multilingual apps can now evaluate Alibaba-hosted Live, TTS, and ASR APIs with stated low Live pricing and broad language coverage. Adoption still depends on platform access, actual latency, and independent verification of the Artificial Analysis ranking and Chinese error-rate claims.

<details><summary>References</summary>
<ul>
<li><a href="https://www.orcarouter.ai/blog/qwen-audio-3-1-tts-plus-tops-both-speech-arenas">Qwen - Audio -3. 1 - TTS -Plus Tops Both Speech Arenas at $27.59</a></li>
<li><a href="https://www.creativeainews.com/articles/qwen-audio-3-0-tts-voice-ai-2026/">Qwen - Audio - 3 . 0 - TTS : Alibaba&#x27;s Top-Ranked Voice AI</a></li>

</ul>
</details>

**Tags**: `#AI`, `#speech models`, `#Alibaba`, `#Qwen`, `#hardware`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Cloud TPU Backend for vLLM-Omni Image and Video Generation](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · Dec 30, 00:00

**「Background」** The post introduces vllm-omni-torchtpu 0.34.0, a Cloud TPU backend that extends vLLM-Omni's omni-modality serving stack to image and video generation. It addresses the gap where vLLM-Omni's diffusion pipelines had not yet been brought to Cloud TPU without changing model code.

**「Solution」** According to the authors, the plugin runs vLLM-Omni's diffusion engine, workers, model runner, schedulers, and OpenAI-compatible API server unmodified on TPU v7x Ironwood, while supplying TPU-specific attention, Pallas kernels, and distributed setup underneath. It validates FLUX, Qwen-Image, Wan, and LTX-2 for text-to-image, image editing, and text or image-to-video tasks, with installation requiring Python 3.12 and matching vllm-torchtpu versions. Inference is accelerated by Pallas flash attention as the default diffusion backend, a fused QK-norm and RoPE kernel for Wan, and optional torch.compile for selected transformers; the first request at each new shape triggers compilation, so warm-up is needed before measuring latency. The release supports up to eight devices on one host through tensor, classifier-free guidance, Ulysses sequence, and ring parallelism, but not multi-host serving, and CI tests outputs against diffusers reference results.

**「Takeaway」** The release establishes a foundation for serving diffusion models on Cloud TPU by preserving vLLM-Omni's API and pipeline layer while adding TPU kernels and parallelism. Its main limitation is that it is a first-stage backend: single-host only, with several models validated only in nightly CI and the post emphasizing support and setup rather than benchmark results.

**Tags**: `#vLLM`, `#Cloud TPU`, `#diffusion serving`, `#distributed inference`, `#release notes`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Oracle Arranges Broadcom Financing for OpenAI Chips](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

Oracle is reportedly arranging up to $15.7 billion in financing from Broadcom to purchase OpenAI's Jalapeño chips and lease them to OpenAI, according to The Information.

telegram · zaihuapd · Dec 30, 07:31

**「Background」** The Jalapeño is OpenAI's custom inference chip designed with Broadcom, with planned initial deployment at the end of 2026.

<details><summary>References</summary>
<ul>
<li><a href="https://aped.fi/app/news/crypto-briefing-reports-broadcom-to-backstop-openai-custom-chip-funding-evt_022af1aec88f1f6e4a3df4be1a167a6d">Broadcom to Backstop OpenAI Jalapeño Chip Funding | Aped</a></li>
<li><a href="https://diesignal.com/articles/openai-in-talks-for-300-mw-sb-energy-site-running-jalapeno-chips">OpenAI in Talks for 300 MW Jalapeno AI Data Center... — Die Signal</a></li>

</ul>
</details>

**Tags**: `#AI infrastructure`, `#Oracle`, `#Broadcom`, `#OpenAI`, `#financing`

---
{% endraw %}
