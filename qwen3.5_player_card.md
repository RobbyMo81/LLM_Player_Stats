+-----------------------------------------------------------------------+
| QWEN 3.5 (CLOUD) · Alibaba Cloud                    EFFICIENCY TIER: A | 
+-----------------------------------------------------------------------+
|                                                                       |
|                    ARCHETYPE: REASONING GENERALIST                    | 
|                                                                       |
+-----------------------------------------------------------------------+
| TRANSFORMER / 256K CONTEXT / TEXT+CODE+VISION+AUDIO                  | 
+-----------------------------------------------------------------------+

### 📊 STAT GAUGES
* 🔴 REASONING & LOGIC:  [ █ █ █ █ █ █ █ █ ░ ░ ] 8/10
* 🟢 CODING & SYNTAX:    [ █ █ █ █ █ █ █ █ █ ░ ] 9/10
* 🔵 SPEED & LATENCY:    [ █ █ █ █ █ █ █ ░ ░ ░ ] 7/10
* 🟡 NUANCE & CREATIVE:  [ █ █ █ █ █ █ █ █ ░ ░ ] 8/10

### ⚔️ STRENGTH & WEAKNESS MECHANICS
* 💪 Core Strength (Passive Ability): **Hybrid Context Fusion** — Native 256K window with selective attention routing; maintains coherent reasoning across book-length documents while preserving fine-grained token-level precision for code and math.
* ⚠️ Critical Weakness (Debuff Status): **Latency Tax Under Load** — Cloud API throughput degrades 30-50% during peak windows; long-context (>100K) queries incur 2-4x response time penalty vs. local GGUF inference.

### 📜 CORE TEXT
* **Best Tactical Deployment:** 
  * Multi-file codebase refactoring with cross-reference tracking across 50+ files
  * Technical documentation synthesis from heterogeneous sources (PDFs, code comments, API specs)
* **Flavor Text:** *"The workhorse that reads the whole repo before touching the keyboard."*

---
