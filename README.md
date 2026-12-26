# Nilesh S. Patil

**Research Intern at PACE Lab, IIT Madras | Applied AI Engineer | Open Source Contributor**

Final-year B.E. AI & Data Science student at S.G. Balekundari Institute of Technology, Belgaum. Research Intern at PACE Lab, IIT Madras (Sep to Dec 2026). Building and shipping since 2023.

I train speech and language models from scratch (a Hindi/Hinglish text-to-speech system, a 169M-parameter code LLM), build LLM agents with honest evaluation harnesses, and ship products people use.

I find real bugs by reading unfamiliar production code. **27 pull requests merged** into projects from Google, Microsoft, Meta, Apple, Uber, OpenAI, Netflix, Cloudflare, LinkedIn, Hugging Face and SciPy, each one a defect reduced to a minimal fix with a regression test that fails before and passes after.

---

## Flagship

### [Keepi](https://play.google.com/store/apps/details?id=com.keepi.orangexlab) — AI second brain on Google Play and the App Store
**500+ installs and 4.7 stars on Google Play.** A free voice-first notes app in 7 languages. You capture by voice, text, photo or link; AI transcribes voice notes, writes titles and summaries, pulls reminders out of plain speech ("remind me to call Sam at 6") and answers questions from your own notes using embedding retrieval. Includes a live voice assistant, a lockable journal and shared spaces. Chat latency was cut from about 4 s to 1.5 s, and reminders were moved to alarm scheduling after they were dropped on budget Android phones. Supported by AWS Activate startup credits ($5K).
`Flutter` `Supabase` `LLM APIs` `embeddings` · [keepiai.com](https://keepiai.com)

### Varna — Hindi, Hinglish and English text-to-speech, trained from scratch
A research prototype built from random init, with no fine-tuning of anyone else's model. I wrote the phoneme front end (with code-switching), the aligner, the data pipeline over about 124 hours of licensed Indic speech, a 43M-parameter flow-matching acoustic model and a GAN vocoder with inline emotion tags. Side by side with a commercial TTS it is still behind, so I ran stage-isolation tests (real recording vs vocoder-only vs full system) that showed the vocoder is near-transparent and the gap sits in the acoustic model. That is what the next version targets.
`PyTorch` `flow matching` `GAN vocoder` `AWS EC2`

### aicompiler — a code LLM trained from scratch, deployed as an English-to-Python editor
Pretrained a 169M-parameter decoder (GQA, RoPE, SwiGLU) from a 4.0B-token curated corpus (MinHash dedup, benchmark decontamination, quality filter) at 353K tokens/s on one H100, then fine-tuned it into an editor that fails closed: when the request is ambiguous it abstains instead of guessing. On 366 learner prompts it passes 51%, is wrong on 13% and abstains on 36%.
`PyTorch` `GCP H100` `AWS SageMaker` `EC2`

### [Understudy](https://github.com/nileshpatil6/understudy) — a self-improving agent with an eval harness that catches cheating
An agent that learns a user's triage decisions through a self-reflection loop that writes rules, tests them on unseen data and prunes them. The eval harness has a held-out split and a leakage unit test that caught a 99% "cheating" run. Macro-F1 rose from 17.4% to 40.0%, bootstrap 95% CI on the gain [11.0, 33.2].
`TypeScript` `LLM agents` `evals`

### [GNSS-Denied Autonomous Drone](https://github.com/nileshpatil6/ISRODRone) — ISRO IRoC-U, top 30 in India
Six months building a GPS-denied navigation stack from scratch, deliberately without ROS or ORB-SLAM so it would run on a Raspberry Pi companion computer. A RealSense D435i feeds an RGB-D visual-inertial odometry pipeline I wrote myself: corner features anchored to metric depth, frame-to-keyframe KLT tracking with a forward-backward consistency check, and pose recovery by PnP with RANSAC so depth noise enters the estimate once instead of being squared. An IMU complementary filter supplies a drift-free tilt reference, and the pose is streamed to a Pixhawk as `VISION_POSITION_ESTIMATE` so ArduPilot's EKF holds position indoors with no GPS. Includes autonomous patrol, ArUco precision landing, and YOLOv8 with SAM2 tracking.
`Python` `OpenCV` `RealSense` `ArduPilot` `MAVLink`

### [Aura](https://github.com/nileshpatil6/Aura) — the real-world Jarvis for your PC
A voice agent that uses the computer instead of talking about it. It sees the screen, plans three to eight steps, then moves the mouse and types the keys to finish the job, pausing for confirmation before anything irreversible.
`Electron` `Gemini` `computer use`

### [telegram-slack-mcp](https://github.com/nileshpatil6/telegram-slack-mcp) — published on npm and PyPI
Two MCP servers that give an AI assistant your actual chats: personal Telegram and Slack accounts, real DMs, groups and channels, not a bot inbox. **848 npm downloads in the first week.**
```bash
npx -y telegram-slack-mcp telegram
```

### [AgentRAG](https://github.com/nileshpatil6/Multiagent-Council-RAG) — long-context retrieval without one oversized prompt
Standard RAG concatenates every retrieved chunk into a single call, where attention cost grows superlinearly and the model averages its sources instead of reasoning over each. AgentRAG gives every chunk its own agent with an isolated context window, runs them in parallel, has an orchestrator cross-examine their findings, then a synthesis agent produces the final cited answer. Total evidence exceeds any single context window while each call stays short.
`Python` `Gemini 2.5 Flash` `ChromaDB` `asyncio`

---

## Open Source

27 merged pull requests in production codebases.

| Project | PR | What it fixed |
|---|---|---|
| **Apple** ml-explore/mlx | [#4173](https://github.com/ml-explore/mlx/pull/4173) | Python floats were rounded through float32 before landing in a float64 array, so float64 math silently lost precision and saturated to inf or zero at the extremes. C++ core. |
| **Uber** uber/h3 | [#1224](https://github.com/uber/h3/pull/1224) | Out-of-bounds read in the C core when a face index equalled `NUM_ICOSA_FACES`, reproduced under AddressSanitizer before fixing. |
| **Meta** zstd | [#4741](https://github.com/meta/zstd/pull/4741) | `ZSTD_compressSequencesAndLiterals()` accepted a block that was too large and produced frames that could not be decoded; it is now rejected. |
| **Apple** ml-explore/mlx | [#4441](https://github.com/ml-explore/mlx/pull/4441) | The padding primitive's backward pass indexed pad sizes by axis value instead of position and never normalised negative axes, so gradients through a padded axes subset came back wrong. |
| **Google** grpc/grpc-go | [#9345](https://github.com/grpc/grpc-go/pull/9345) | ALTS credentials silently dropped the bound access token in `Clone()`, so a cloned `TransportCredentials` lost its binding. |
| **Google** go-containerregistry | [#2420](https://github.com/google/go-containerregistry/pull/2420) | `AuthConfig` marshalling overwrote the `Auth` field when username and password were empty, corrupting stored credentials. |
| **Google** osv-scanner | [#2762](https://github.com/google/osv-scanner/pull/2762) | A malformed short commit hash aborted the entire dependency scan; the offending package is now skipped and the scan continues. **+711 LOC** |
| **Google** gson | [#3086](https://github.com/google/gson/pull/3086) | Skipped a repeated accessibility check in `BoundField` once it is known to have passed. |
| **Google** pprof | [#1019](https://github.com/google/pprof/pull/1019) | Unit-suffix stripping counted bytes instead of runes, mangling multibyte units. |
| **Microsoft** garnet | [#2070](https://github.com/microsoft/garnet/pull/2070) | Shutdown race in the Tsavorite object allocator: `Dispose()` cleared the page array before the size tracker's background resizer was stopped, and the resulting `NullReferenceException` escalated to `Environment.FailFast`. |
| **Microsoft** garnet | [#2096](https://github.com/microsoft/garnet/pull/2096) | `SPOP` with a count returned nil instead of an empty set for a missing key. |
| **Microsoft** hcsshim | [#2888](https://github.com/microsoft/hcsshim/pull/2888) | `io.ReadFull` where the code assumed a single `Read` call would fill its buffer when reading the ext4 super block and root hash. |
| **Microsoft** pyright | [#11620](https://github.com/microsoft/pyright/pull/11620) | Closed TypedDicts were not narrowed on a key membership check. |
| **Microsoft** pyright | [#11679](https://github.com/microsoft/pyright/pull/11679) | Two uncovered dataclass `field()` override branches. |
| **OpenAI** openai-agents-python | [#2931](https://github.com/openai/openai-agents-python/pull/2931) | Exceptions raised in the run loop after `stream_events()` completed were swallowed, so failures surfaced as silent truncation. |
| **Netflix** metaflow | [#3342](https://github.com/Netflix/metaflow/pull/3342) | Foreach execution paths were prefix-matched, so `middle:1` also selected `middle:10` and `middle:11`, returning the wrong parent and child tasks. |
| **Cloudflare** workers-sdk | [#15445](https://github.com/cloudflare/workers-sdk/pull/15445) | Route lists were printed unjoined in deploy messages. |
| **LinkedIn** Liger-Kernel | [#1404](https://github.com/linkedin/Liger-Kernel/pull/1404) | `AutoLigerKernelForCausalLM` raised `KeyError` on unsupported model types instead of loading them. |
| **Hugging Face** transformers | [#46006](https://github.com/huggingface/transformers/pull/46006) | The `owned_by` field in `GET /v1/models` returned a list where the OpenAI-compatible schema requires a string. |
| **SciPy** | [#25912](https://github.com/scipy/scipy/pull/25912) | `optimize.dual_annealing` hung indefinitely on `maxiter < 1` instead of rejecting it. |
| **SciPy** | [#25942](https://github.com/scipy/scipy/pull/25942) | An attribute whose value was an empty dict made `OptimizeResult.__repr__` raise from `max()` on an empty sequence. |
| **cel-go** | [#1434](https://github.com/cel-expr/cel-go/pull/1434) | The unparser dropped parentheses around unary operands that would reparse differently. |
| **Hydra** | [#3262](https://github.com/hydra-ecosystem/hydra/pull/3262) | `on_job_end` and `on_run_end` callbacks never fired on `KeyboardInterrupt`, skipping cleanup whenever a run was cancelled. |
| **Hydra** | [#3365](https://github.com/hydra-ecosystem/hydra/pull/3365) | Backslashes in Defaults List paths bypassed the parent-traversal check, letting a config escape its directory on Windows. |
| **SchemaStore** | [#5707](https://github.com/SchemaStore/schemastore/pull/5707) [#5643](https://github.com/SchemaStore/schemastore/pull/5643) [#5593](https://github.com/SchemaStore/schemastore/pull/5593) | Wildcard-only permission args rejected; missing `ES2022.Regexp` and `ES2023.Intl` lib entries; stale `baseUrl` documentation. |

### In review

- **microsoft/pyright** [#11692](https://github.com/microsoft/pyright/pull/11692) — a soundness regression where enum members whose values are not statically known were narrowed to `Never` even though the comparison is true at runtime. Approved.
- **Dao-AILab/flash-attention** [#2791](https://github.com/Dao-AILab/flash-attention/pull/2791) — an unmasked output store in a Triton kernel writing out of bounds on non-tile-aligned shapes.
- **Netflix/metaflow** [#3494](https://github.com/Netflix/metaflow/pull/3494) — `RecursionError` when copying or pickling `MetaflowData`.
- Plus open work at **NVIDIA** (warp), **Microsoft** (DirectXShaderCompiler, hcsshim), **Google** (go-cmp), **LinkedIn** (Liger-Kernel), **Cloudflare** (cloudflared), **Uber** (fx, zap), **Apple** (pkl) and **OpenAI** (whisper).

---

## Achievements

- **10x hackathon winner**: Agamaya CyberTech (Rs. 50,000, 1st), CodeBharat (Rs. 50,000), ONEST (Rs. 25,000), HackGenesis TCS (Rs. 20,000), GDG Best Developer, NASA Space Apps 1st place (local), and four more
- **Top 30 in India**, ISRO IRoC-U autonomous drone challenge
- **Grand Finalist**, Meta x Scaler PyTorch Hackathon 2026
- **Rs. 2 lakh government grant**, NAIN 2.0 Government of Karnataka, for MediAssist AI
- **AWS Activate** startup credits ($5K)
- IIT Bombay Campus Ambassador (2024)

---

## Shipped and live

**Own products** — [keepiai.com](https://keepiai.com) · [triponbuddy.in](https://triponbuddy.in) · [productcompareai.com](https://productcompareai.com)

**Client work** — [sumaimatch.jp](https://sumaimatch.jp) · [unyfiny.com](https://unyfiny.com) · [prasanhom.in](https://www.prasanhom.in) · [cmnservicesindia.com](https://www.cmnservicesindia.com) · [ifuturetech](https://ifuturetech.vercel.app)

---

## Tech Stack

**Languages** — Python, C, C++, Go, C#, TypeScript, JavaScript, Dart, SQL

**AI / ML** — PyTorch, LLM pretraining and fine-tuning (LoRA, GRPO), text-to-speech (flow matching, GAN vocoders), LLM agents and evals, RAG, MCP, OpenAI and Gemini APIs

**Vision / Robotics** — OpenCV, YOLOv8, SAM2, RealSense, visual-inertial odometry, ArduPilot, MAVLink

**Web / Mobile** — Next.js, React, Flutter, Flask, FastAPI, Tailwind CSS

**Data / Infra** — PostgreSQL, Supabase, Prisma, Docker, GitHub Actions, AWS, Google Cloud, Vercel

---

## Contact

technil6436@gmail.com · [nileshpatil6.com](https://nileshpatil6.com) · [linkedin.com/in/nileshpatil6](https://linkedin.com/in/nileshpatil6) · Belgaum, Karnataka, India
