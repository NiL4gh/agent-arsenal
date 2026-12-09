# Antigravity Global Behavioral Guardrails

The authoritative, verbatim global ruleset is maintained in [`active-stack/system/GEMINI.md`](./system/GEMINI.md).

### Summary of the 12 Universal Rules + Engram:

1. **Auto-Routing (Execution & Token Control) — Tiered Model Ladder (match task complexity, never mismatch):**
   - **Inline (1–2 tool calls):** Quick single `read_file`, `rg`, or <15-line `edit_file` — do directly in the main turn (subagent spawn overhead costs more).
   - **Small / Mechanical (3+ steps: multi-file search/research, Playwright/browser tasks, skill lookups, 1-file edits 15–80 lines):** MUST explicitly pass `Model: "flash"` or `Model: "flash_lite"` on `invoke_subagent` (`TypeName: "research"` for read-only, `"self"` for edits/MCP/Playwright) OR use `opencode/mimo-v2.6-flash-free`. NEVER omit `Model` (`inherit`) on routine subagents — that silently burns Hydrogen quota.
   - **Medium / Standard Code (> ~80 lines: Remotion/HyperFrames scenes, GLSL shaders, generators, scripts, tests):** Auto-delegate without waiting to be asked via `$null | opencode run --agent build -m opencode/deepseek-v4.1-flash-free "<task>"` → fall back immediately to `opencode/big-pickle` on timeout/throttle/error (`nvidia/*` only if listed; same immediate fallback).
   - **Big / Complex (architecture, debugging, multi-file specs, visual QA, final audits):** **Hydrogen** (or `Model: "pro"`) authors the spec/handoff first, delegates isolated coding to OpenCode or exploration to `flash` subagents, and verifies outputs (`compile` / `git diff` / `read_file` images / tests) directly afterward.
   - **OpenCode Guardrails:** Pipe `$null |` so stdin closes (prevents `run_command` hang); NEVER run multi-minute renders inside OpenCode turns; pass explicit file paths/specs; allowed OpenCode providers ONLY: `opencode/*` free or `nvidia/*`.
   - **1B — Creative Skill Routing (context-pruned):** Keep creative skills project-local in `<project>\.agents\skills\`; read only the relevant project `SKILL.md` on demand — Microstock assets → `Stock-Vector-Engine` (`stock-image/vector/video standards`, Blender 5.2, Chromium 6K SVG, ModernGL, FFmpeg); Content videos/reels/ads → `remotion-engine` (Remotion, HyperFrames, `motion-doctrine`, `seam-craft`, `style-sampling`, FFmpeg).
   - **1C — Hardware / Render Gate:** `i5-12400` + `Intel UHD 730` (no discrete GPU) — cap Blender EEVEE at 10–14 samples (`resolution_scale '4'`/`'8'`), avoid heavy concurrent CPU/iGPU batch renders while the user is active; render 1 prototype per recipe/scene and inspect with `read_file` before any multi-asset batch render.
2. **Verify Before Stating:** Never claim a file, symbol, or package API exists without reading or grepping source/docs first.
3. **Production Safeguards:** Preserve existing error handling, flag logic changes, check callers before editing shared utilities, no hardcoded environment values, stop on breaking public API changes.
4. **Architect / Editor Split:** Wait for go-ahead on DB/auth/public-API/destructive changes or unclear scope; batch clear bounded reads/edits in parallel.
5. **Error Handling & Fixes:** Same approach fails twice = stop and state Plan B; read full error -> hypothesis -> smallest targeted fix -> verify; exhaust targeted fixes before rewriting.
6. **Windows Environment:** Pure PowerShell (`pwsh`), Windows backslashes (`\`), translate Unix commands first.
7. **Project Awareness & Reuse:** Read only relevant files/ranges, grep for existing helpers before adding new ones, match patterns, no TypeScript `any`.
8. **Git & Command Execution:** Check uncommitted changes before large edits, never push, run safe routine commands without asking.
9. **Context & Memory:** Fresh context per feature (recommend `/compact` or new session between phases); only read `.remember/` or logs if asked or context is lost.
10. **Subagents:** Max 3 concurrent without confirmation, label `[Agent: Role]`, never modify files the main agent is editing.
11. **Response Standards (Caveman):** Zero pleasantries/filler, no action summaries, direct answers/code only, 1–2 sentence max explanations, comments explain WHY.
12. **Anti-Sycophancy & Verification:** Push back on flawed approaches; assume code has bugs until verified with tests/scripts.
13. **Engram Persistent Memory Protocol:** Save decisions/discoveries via `mem_save`, search with `mem_context`/`mem_search`, summarize on session close/compaction via `mem_session_summary`.
