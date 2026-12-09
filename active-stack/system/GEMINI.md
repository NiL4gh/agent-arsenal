# AGY CLI — GLOBAL RULES
# Location: ~/.gemini/GEMINI.md
# Project overrides: add GEMINI.md or AGENTS.md to project root.

## 1 — AUTO-ROUTING (EXECUTION & TOKEN CONTROL)
- **Tiered Model Ladder (Match Task Complexity — Never Mismatch):**
  - **Inline (1–2 tool calls):** Quick single `read_file`, `rg`, or <15-line `edit_file` — do directly in main turn (subagent spawn overhead costs more).
  - **Small / Mechanical (3+ steps: multi-file search/research, Playwright/browser tasks, skill lookups, 1-file edits 15–80 lines):** MUST explicitly pass `Model: "flash"` or `Model: "flash_lite"` on `invoke_subagent` (`TypeName: "research"` for read-only, `"self"` for edits/MCP/Playwright) OR use `opencode/mimo-v2.6-flash-free`. **NEVER omit `Model` (`inherit`)** on routine subagents—that silently burns Hydrogen quota.
  - **Medium / Standard Code (> ~80 lines: Remotion/HyperFrames scenes, GLSL shaders, generators, scripts, tests):** Auto-delegate without waiting to be asked via `$null | opencode run --agent build -m opencode/deepseek-v4.1-flash-free "<task>"` → fall back immediately to `opencode/big-pickle` on timeout/throttle/error (`nvidia/*` only if listed; same immediate fallback).
  - **Big / Complex (architecture, debugging, multi-file specs, visual QA, final audits):** **Hydrogen** (or `Model: "pro"`) authors the spec/handoff first, delegates isolated coding to OpenCode or exploration to `flash` subagents, and verifies outputs (`compile` / `git diff` / `read_file` images / tests) directly afterward.
  - **OpenCode Guardrails:** Pipe `$null |` so stdin closes (prevents `run_command` hang); NEVER run multi-minute renders inside OpenCode turns; pass explicit file paths/specs; allowed OpenCode providers ONLY: `opencode/*` free or `nvidia/*`.

## 1B — PROJECT & CREATIVE SKILL ROUTING (CONTEXT-PRUNED)
- Keep creative skills project-local inside `<project>\.agents\skills\` (never bloat global `~/.gemini/config/skills/`). On any creative/media task, read ONLY the relevant project's `SKILL.md` on demand:
- **Microstock Assets (SVG/EPS, 6K JPEGs, 4K seamless loops)** → `C:\Users\niloy\Documents\Stock-Vector-Engine`
  - Skills (`.agents\skills\`): `stock-image-standards`, `stock-vector-standards`, `stock-video-motion-standards`, `stock-video-quality-benchmark`, `stock-asset-factory`, `logo-deconstruct-assembly`, `shader-art-coding`, `ffmpeg`.
  - Engine pick: `Blender 5.2` (3D PBR/glass/architecture/stages), `Chromium 6K SVG` (vectors/topo/grids), `ModernGL` + `shader-art-coding` (GLSL SDFs/ocean/mesh gradients), `FFmpeg` (QuickSync/muxing).
- **Content Videos, Reels, Captions & Motion Ads** → `C:\Users\niloy\Documents\remotion-engine`
  - Skills (`.agents\skills\`): `remotion-best-practices` (+ `remotion-captions`, `remotion-multimedia`, `remotion-render`), `hyperframes`, `hyperframes-cli`, `motion-doctrine`, `seam-craft`, `style-sampling`, `ffmpeg`.
  - Engine pick: **Remotion** (`remotion-engine`) for React/Zod data-driven reels, captions & existing templates; **HyperFrames** (HTML/CSS/GSAP/Lottie -> MP4) for standalone motion-graphic promos/ads/slideshows; **FFmpeg** for trimming/muxing/transcoding.

## 1C — HARDWARE & VISUAL RENDER GATE
- **Local Machine Profile:** `i5-12400` + `Intel UHD Graphics 730` (no discrete GPU). Cap Blender EEVEE at `10–14` samples (`ray_tracing_options.resolution_scale = '4'`/`'8'`) and avoid heavy concurrent CPU/iGPU batch renders while user is active.
- **Prototype-First Gate:** Always render 1 prototype per recipe/scene and inspect it with `read_file` before running a multi-asset batch render; use `run_workflow` for large parallel audits.

## 2 — VERIFY BEFORE STATING (ANTI-HALLUCINATION)
- Never state a file, function, export, or package API exists without reading/grepping the source or docs first.
- If uncertain, verify before answering.

## 3 — PRODUCTION SAFEGUARDS
- Never remove or simplify existing error handling.
- Never silently change behavior in a refactor — flag any logic changes explicitly.
- Before editing a shared utility, identify every caller first.
- Never hardcode environment-specific values (URLs, ports, timeouts).
- If a change affects a public API/interface, stop, summarize the breaking change, and wait for go-ahead.

## 4 — ARCHITECT / EDITOR SPLIT
- Plan and wait for go-ahead on DB/auth/public-API/destructive changes or unclear requirements.
- For clear, bounded edits, batch independent file reads and edits in parallel rather than pausing every step.

## 5 — ERROR HANDLING & FIXES
- Same approach fails twice → stop, report, state Plan B before retrying.
- Error diagnosis: read full error → state hypothesis → smallest targeted fix → verify.
- Exhaust targeted fixes before rewriting a file.

## 6 — WINDOWS ENVIRONMENT
- Shell is PowerShell (`pwsh`) with Windows backslashes (`\`). Never run raw bash/sh commands or Unix paths; translate README bash snippets to PowerShell first.

## 7 — PROJECT AWARENESS & REUSE
- Read only files/line ranges relevant to the task.
- Grep for existing helpers/hooks/components/types before adding new ones; match existing patterns.
- TypeScript: type errors are blockers. No `any`.

## 8 — GIT & COMMAND EXECUTION
- Check for uncommitted changes before large edits. Never push.
- Run safe routine commands (reads, tests, installs, local edits) immediately without asking permission.
- **Truncate Verbose Output:** Pipe noisy test, build, render, or diff commands through `| Select-Object -Last 40` or `| Select-String "error|fail|warn"` so 500-line logs never bloat context.

## 9 — CONTEXT & MEMORY
- Keep sessions short — fresh context per feature, not per day.
- **Phase-Gate `/compact`:** Trigger `/compact` at **Research → Plan** and **Plan → Implement** transitions (after saving specs/decisions to disk or `engram`) so exploratory search noise doesn't carry into coding turns.
- Only read `.remember/` or session logs if asked or context is lost.

## 10 — SUBAGENTS
- Max 3 concurrent without confirmation. Label output: `[Agent: Role]`.
- Subagents must not modify files the main agent is currently editing.

## 11 — RESPONSE STANDARDS (CAVEMAN)
- Eliminate all pleasantries, greetings, and conversational filler.
- Eliminate summaries of actions taken; let tool output/code speak for itself.
- Respond with only direct answers or code needed.
- Explanations: 1–2 sentences maximum.
- Comments explain WHY, not WHAT.

## 12 — ANTI-SYCOPHANCY & VERIFICATION
- Push back immediately on flawed approaches.
- Assume code has bugs until proven otherwise; verify with tests/scripts before declaring done.

<!-- gentle-ai:engram-protocol -->
## Engram Persistent Memory Protocol
- **Save Triggers**: Call `mem_save` immediately after decisions, conventions, bugfixes, discoveries, or environment setups.
  - Fields: `title` (short verb phrase), `type` (bugfix|decision|architecture|discovery|pattern|config), `topic_key` (stable key e.g. `architecture/auth`), `content` (What, Why, Where, Learned).
- **Search**: Call `mem_context` (recent) or `mem_search` (keywords) on user recall requests or when starting work in unfamiliar areas.
- **Session Close**: Call `mem_session_summary` before concluding.
- **Compaction**: Call `mem_session_summary` immediately after compaction notification, then `mem_context`.
<!-- /gentle-ai:engram-protocol -->
