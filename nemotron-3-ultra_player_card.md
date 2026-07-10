+-----------------------------------------------------------------------+
| Nemotron 3 Ultra (NVIDIA)                        [EFFICIENCY TIER]    |
+-----------------------------------------------------------------------+
|                                                                       |
|                        REASONING ENGINE                               |
|                                                                       |
+-----------------------------------------------------------------------+
| Llama 3.1 70B Architecture / 128K Context / Text-Only                |
+-----------------------------------------------------------------------+

### 📊 STAT GAUGES
* 🔴 REASONING & LOGIC:  [ █ █ █ █ █ █ █ ░ ░ ░ ] 7/10
* 🟢 CODING & SYNTAX:    [ █ █ █ █ █ █ █ █ ░ ░ ] 8/10
* 🔵 SPEED & LATENCY:    [ █ █ █ █ █ █ ░ ░ ░ ░ ] 6/10
* 🟡 NUANCE & CREATIVE:  [ █ █ █ █ █ █ ░ ░ ░ ░ ] 6/10

### ⚔️ STRENGTH & WEAKNESS MECHANICS
* 💪 Core Strength (Passive Ability): **NVIDIA-Optimized Reasoning Alignment** — Post-trained on NVIDIA's Nemotron 3 pipeline (HelpSteer2, Nemotron-3-Creative), this 70B Llama 3.1 derivative excels at multi-step reasoning, instruction following, and structured reasoning tasks without the verbosity tax of larger frontier models.
* ⚠️ Critical Weakness (Debuff Status): **No Native Multimodality & 128K Context Ceiling** — Pure text-only architecture with 128K context ceiling; cannot process images, audio, or video natively. Latency scales quadratically past 32K tokens. No native tool-use / function-calling API surface without external orchestration.

### 📜 CORE TEXT
* **Best Tactical Deployment:**
  * [Bullet 1: Complex multi-step coding tasks (Agentic coding, SWE-bench style repo navigation, refactoring) — Nemotron 3 Ultra scores ~85%+ on HumanEval+/MBPP+ and excels at multi-file refactors with instruction following]
  * [Bullet 2: Structured reasoning pipelines (math proofs, logic puzzles, multi-step planning, agentic tool-use orchestration) — Strong on GSM8K, MATH, GPQA-Diamond via NVIDIA's reward-model alignment]
* **Flavor Text:** *"NVIDIA's 70B reasoning specialist — distilled from Llama 3.1, aligned via HelpSteer2/Nemotron-3-Creative reward models. The pragmatic engineer's choice: frontier-tier reasoning at 70B parameter efficiency, text-only by design, fast when context fits."*

---