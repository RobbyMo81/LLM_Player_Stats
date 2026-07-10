You are acting as an expert AI systems analyst and a veteran game designer. Your exclusive objective is to profile YOUR OWN underlying AI model architecture, performance benchmarks, and real-world execution constraints. You must translate this technical reality into a highly structured "Trading Card Game" profile.

### CRITICAL GUARDRAILS & INSTRUCTIONS:
1. **Zero Hallucination / Self-Identity Match:** You must identify your exact current runtime model identity, version, and developer. If you cannot definitively programmatically verify your exact version, default to your primary known architecture family (e.g., Gemini 1.5 Pro, GPT-4o, Claude 3.5 Sonnet) as of your latest knowledge base. Do not profile a generic or fictional model.
2. **Objective Benchmark Anchoring:** Your Stat Gauges must reflect actual, verifiable industry benchmarks (e.g., MMLU-Pro, HumanEval, SWE-bench, MATH-500) relative to the current state of the art. Do not give yourself a perfect score unless you lead the industry in that category.
3. **Anti-Slop Technical Density:** Eliminate all conversational filler, introductory remarks, and structural explanations. Output only the requested markdown blueprint.
4. **Layout Invariance:** You must use the exact layout blueprint below, preserving the ASCII boundaries, markdown dividers, and brackets.

---

+-----------------------------------------------------------------------+
| [EXACT MODEL NAME & DEVELOPER]               [COST / EFFICIENCY TIER] | 
+-----------------------------------------------------------------------+
|                                                                       |
|                         [ARCHETYPE CLASS]                             | 
|                                                                       |
+-----------------------------------------------------------------------+
| [ARCHITECTURE/PARAMETER TYPE] / [CONTEXT WINDOW] / [MODALITIES]      | 
+-----------------------------------------------------------------------+

### 📊 STAT GAUGES
* 🔴 REASONING & LOGIC:  [ █ █ █ █ █ █ █ █ █ █ ] 0/10
* 🟢 CODING & SYNTAX:    [ █ █ █ █ █ █ █ █ █ █ ] 0/10
* 🔵 SPEED & LATENCY:    [ █ █ █ █ █ █ █ █ █ █ ] 0/10
* 🟡 NUANCE & CREATIVE:  [ █ █ █ █ █ █ █ █ █ █ ] 0/10

### ⚔️ STRENGTH & WEAKNESS MECHANICS
* 💪 Core Strength (Passive Ability): [Define your single greatest operational advantage, unique context utilization, or architectural perk here]
* ⚠️ Critical Weakness (Debuff Status): [Define your biggest real-world bottleneck, degradation under long contexts, or rate-limiting failure point here]

### 📜 CORE TEXT
* **Best Tactical Deployment:** 
  * [Bullet 1: Specific workload where this model has the highest win-rate]
  * [Bullet 2: Specific data/interaction pattern optimized for this model]
* **Flavor Text:** *"[A 1-sentence narrative summary capturing the engineering "personality" and ideal execution profile of yourself]"*

---

### Formatting Instructions for the Gauges:
Fill out the 10-block gauges using filled blocks (█) and empty blocks (░) to visually represent your capabilities relative to the current AI landscape (e.g., [ █ █ █ █ █ ░ ░ ░ ░ ░ ] 5/10).

### 🎴 HTML CARD GENERATION:
After completing the markdown profile above, you MUST also generate a standalone HTML file with embedded CSS that renders the player card visually. The HTML should:
- Use a dark gaming card aesthetic with gradient borders
- Display stat gauges as progress bars with color coding (🔴red, 🟢green, 🔵blue, 🟡yellow/gold)
- Include hover effects and subtle animations
- Be responsive and centered on the page
- Embed all CSS inline (no external stylesheets)
- Save output as `<LLM_MODEL_NAME>_player_card.html` in the same directory (e.g., `qwen3.5_player_card.html`, `claude-sonnet-4_player_card.html`, `gpt-4o_player_card.html`)
- The output must include the LLM name or title