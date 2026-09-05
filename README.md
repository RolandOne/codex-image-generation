# codex-image-bridge

Production-grade Codex `image_gen` bridge for Claude Code. Claude writes the prompt spec, Codex generates. Sandbox-correct, opinionated about quality, and immune to the silent stdin-hang that breaks naive `codex exec` wrappers.

## What this is

Claude Code has no first-party image generation. Codex CLI does — it ships a headless `image_gen` tool that uses `gpt-image-2`. This plugin wires that tool into Claude Code as a skill, so when you ask Claude to "generate a hero image" or "make a transparent sprite," Claude first rewrites your brief into a production prompt spec (subject, composition, lighting, palette, exact text, constraints, avoid-list), then shells out to `codex exec` and hands you back the saved file path. The spec is saved beside the image as `<name>.spec.md`.

There is already at least one community skill that bridges Codex `image_gen` into Claude Code. This one is opinionated differently:

- **Claude writes the spec.** The brief never goes to Codex verbatim. A reasoning model in front of the image model is the product; see the benchmark below.
- **No `--yolo`.** Runs with `--sandbox workspace-write` and explicit `--add-dir` extensions for the destination and Codex's image cache. The sandbox stays on. (`--full-auto` was removed from `codex exec` in Codex 0.147.)
- **`gpt-image-2` only.** No silent fallback to `gpt-image-1.5`. No fallback to the `scripts/image_gen.py` CLI path. Transparency uses `image_gen`'s native alpha (Codex 0.148+); if it comes back without alpha, the skill stops and reports rather than degrading model quality.
- **Strict output contract.** The skill replies with `Generated N image(s):` and the absolute paths. Nothing else. Predictable for downstream automation. The spec file sits beside the image but is not listed.
- **Documented gotchas.** Two failure modes that silently break the naive version are spelled out in `SKILL.md`:
  - `codex exec` hangs forever on `Reading additional input from stdin...` if stdin is a non-tty pipe. The skill closes stdin with `</dev/null` and forbids heredoc prompt construction.
  - `$$` in temp-file paths does not survive between Claude Code Bash tool calls (each call spawns a fresh subprocess). The skill uses `mktemp` and threads the literal path through both calls.
- **Portable.** No hardcoded usernames or project paths. Resolves output via cwd / git-repo / `~/Downloads` fallback. Works on macOS and Linux out of the box; Windows via WSL.

## Install

Add this repo as a marketplace, then install the plugin:

```
/plugin marketplace add RolandOne/codex-image-generation
/plugin install codex-image-bridge@codex-image-bridge-marketplace
```

After install, run `/reload-plugins` to activate.

## Prerequisites

- Codex CLI installed and `codex login` completed at least once. No `OPENAI_API_KEY` needed — auth is Codex's.
- Codex's bundled `imagegen` system skill, which ships at `${CODEX_HOME:-$HOME/.codex}/skills/.system/imagegen/SKILL.md` in recent Codex releases. If you don't have it, upgrade Codex. Codex 0.148 or newer is recommended for native transparency.
- Optional: OpenAI's Codex plugin for Claude Code (`/plugin install codex@openai-codex`). If present, `/codex:setup` diagnoses Codex problems; this plugin does not depend on it.
- POSIX shell (bash/zsh). Windows users: run from WSL.

## Usage

Just ask. The skill activates on raster-image requests:

```
"generate a 1024x1024 illustration of a foggy mountain pass at sunrise, save to ./assets/"
"draw me a transparent sprite of a coffee cup, 512x512"
"make a hero image for a fintech landing page using @reference.png as style"
```

It deliberately does **not** activate for SVG, vector, icon-system extensions, or HTML/CSS/canvas drawings.

## Costs

Each image costs you twice:

- The `gpt-image-2` generation (billed per image by OpenAI/Codex).
- The Codex agent tokens that drive the call. Roughly **20–25k agent tokens per image** at Codex's default reasoning effort, more for batches. These count against your Codex usage limit. Do not raise Codex's reasoning effort for this skill; `xhigh` costs about 40% more time and changed no outcome in the benchmark.

For batches, prefer one Codex run with a count instruction over N separate runs — per-run agent overhead dominates.

## Hard limits

- **Will not** send your brief to Codex verbatim, and **will not** invent factual copy (prices, dates, names, claims); it asks once instead.
- **Will not** use `gpt-image-1.5`. Ever. Including for transparency, including on explicit user request.
- **Will not** call the OpenAI Images API directly.
- **Will not** retry automatically on failure. Surfaces Codex's error verbatim and stops.
- **Will not** modify files under `$CODEX_HOME/skills/.system/imagegen/`.

## Why these choices

The opinionation is the product. If you want a permissive "just generate something, fall back to anything" wrapper, this isn't it — use a different skill. If you want a generation step you can put in a pipeline and trust to either return a `gpt-image-2` PNG at the path you asked for or fail loudly, this is it.

## Benchmark: bare prompt vs Fable-authored spec

The reason to route image generation through Claude Code instead of typing into Codex directly is not the plumbing. It is that a reasoning model sits in front of the image model, so what Codex receives is a production spec rather than a one-line brief. To check that this is worth the extra tokens, ten briefs were generated twice on 2026-09-02 through the exact same `codex exec` path:

- **A · Basic:** the brief as a person would type it. Codex's bundled `imagegen` skill was free to augment it, as it does for any user.
- **B · Fable spec:** Claude Fable 5.1 rewrote the same brief into the imagegen skill's own prompt schema (use case, asset type, subject, composition, lighting, palette, exact text, constraints, avoid-list). Codex was told to normalize formatting only.

Held constant: Codex CLI 0.148.0, agent model `gpt-5.6-sol` at medium reasoning, the built-in `image_gen` tool (gpt-image-2; size, quality and background are fixed to `auto` by the tool, so aspect ratio can only be steered through prompt text), the same sandbox flags, the same save contract, one run each, no retries, no cherry-picking. The runs used `--sandbox workspace-write`, which is what the skill uses as of v0.2.0 (Codex 0.147 removed `codex exec --full-auto`).

### Results

| # | Brief | Result | What decided it |
|---|---|---|---|
| 1 | Landing-page hero | **Fable** | Negative space for copy, one ball, no HUD clutter |
| 2 | Transparent game sprite | **Tie** | Both excellent with real alpha; the spec got the described object |
| 3 | Explainer infographic | **Fable** | Correct captions, exact title and footer, color-coded loop |
| 4 | iOS app screen mockup | **Fable** | Every label and streak exact, screen-only, consistent state |
| 5 | E-commerce product photo | **Tie** | Both clean; the spec only adds the specific SKU |
| 6 | Coffee roastery logo | **Fable** | Two-color lockup vs a cluttered badge with fringed alpha |
| 7 | Editorial cafe photo | **Fable** | Candid window moment vs a stock pose |
| 8 | Classroom water-cycle poster | **Tie** | The model already knows the canonical diagram |
| 9 | Pixel-art walk cycle | **Fable** | Exactly six frames, plume, shield, consistent scale |
| 10 | Instagram sale post | **Fable** | Offer, dates and button, all spelled exactly |

Median generation time: 78 s for A, 93 s for B. Prompt length: about 9 words for A, about 229 words for B.

Across ten briefs the spec won seven and tied three. It wins wherever the image has to carry content or obey constraints: exact labels and captions on the infographic, exact strings and consistent state on the app screen, the offer, dates and call to action on the sale post, six frames and a plume on the sprite sheet, a two-color lockup instead of a badge, negative space and a single ball on the hero, a candid editorial moment instead of a stock pose. It ties where the model's defaults are already strong and the brief is a single well-known object: the treasure chest, the mug and the water-cycle poster. There the spec buys specificity, not quality.

Caveats: the specs were written and judged by the same model, so read the picks as a labeled opinion and judge the frames yourself. One infographic came back 2:3 instead of the requested 3:4, a direct consequence of `size: auto`.

### Frames

Left: A, basic prompt. Right: B, Fable spec. Downscaled copies; the originals are 1.0–2.3 MB PNGs. The exact prompts handed to `codex exec` are in [`docs/benchmark/prompts/`](docs/benchmark/prompts/).

<table>
<tr><th colspan="2" align="left">1. Landing-page hero — brief: <em>“hero image for a pickleball video analytics app landing page”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/1-basic.jpg" width="380" alt="Landing-page hero, basic prompt"><br><sub>A · basic prompt · 1m 18s</sub></td><td align="center" width="50%"><img src="docs/benchmark/1-fable.jpg" width="380" alt="Landing-page hero, Fable spec"><br><sub>B · Fable spec · 1m 25s · <a href="docs/benchmark/prompts/1-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">2. Transparent game sprite — brief: <em>“transparent sprite of a treasure chest for a 2D game”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/2-basic.png" width="380" alt="Transparent game sprite, basic prompt"><br><sub>A · basic prompt · 1m 24s</sub></td><td align="center" width="50%"><img src="docs/benchmark/2-fable.png" width="380" alt="Transparent game sprite, Fable spec"><br><sub>B · Fable spec · 2m 26s · <a href="docs/benchmark/prompts/2-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">3. Explainer infographic — brief: <em>“infographic showing how a heat pump works”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/3-basic.jpg" width="380" alt="Explainer infographic, basic prompt"><br><sub>A · basic prompt · 2m 31s</sub></td><td align="center" width="50%"><img src="docs/benchmark/3-fable.jpg" width="380" alt="Explainer infographic, Fable spec"><br><sub>B · Fable spec · 1m 56s · <a href="docs/benchmark/prompts/3-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">4. iOS app screen mockup — brief: <em>“mobile app screen mockup for a habit tracker”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/4-basic.jpg" width="380" alt="iOS app screen mockup, basic prompt"><br><sub>A · basic prompt · 1m 24s</sub></td><td align="center" width="50%"><img src="docs/benchmark/4-fable.jpg" width="380" alt="iOS app screen mockup, Fable spec"><br><sub>B · Fable spec · 1m 35s · <a href="docs/benchmark/prompts/4-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">5. E-commerce product photo — brief: <em>“product photo of a ceramic coffee mug for an online store”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/5-basic.jpg" width="380" alt="E-commerce product photo, basic prompt"><br><sub>A · basic prompt · 1m 01s</sub></td><td align="center" width="50%"><img src="docs/benchmark/5-fable.jpg" width="380" alt="E-commerce product photo, Fable spec"><br><sub>B · Fable spec · 1m 04s · <a href="docs/benchmark/prompts/5-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">6. Coffee roastery logo — brief: <em>“logo for a coffee roastery called Northwind Roasters”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/6-basic.png" width="380" alt="Coffee roastery logo, basic prompt"><br><sub>A · basic prompt · 1m 18s</sub></td><td align="center" width="50%"><img src="docs/benchmark/6-fable.png" width="380" alt="Coffee roastery logo, Fable spec"><br><sub>B · Fable spec · 1m 48s · <a href="docs/benchmark/prompts/6-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">7. Editorial cafe photo — brief: <em>“photo of a woman working on a laptop in a cafe”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/7-basic.jpg" width="380" alt="Editorial cafe photo, basic prompt"><br><sub>A · basic prompt · 1m 06s</sub></td><td align="center" width="50%"><img src="docs/benchmark/7-fable.jpg" width="380" alt="Editorial cafe photo, Fable spec"><br><sub>B · Fable spec · 1m 32s · <a href="docs/benchmark/prompts/7-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">8. Classroom water-cycle poster — brief: <em>“diagram of the water cycle for a 5th grade classroom”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/8-basic.jpg" width="380" alt="Classroom water-cycle poster, basic prompt"><br><sub>A · basic prompt · 1m 22s</sub></td><td align="center" width="50%"><img src="docs/benchmark/8-fable.jpg" width="380" alt="Classroom water-cycle poster, Fable spec"><br><sub>B · Fable spec · 1m 37s · <a href="docs/benchmark/prompts/8-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">9. Pixel-art walk cycle — brief: <em>“pixel art sprite sheet of a knight walking”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/9-basic.png" width="380" alt="Pixel-art walk cycle, basic prompt"><br><sub>A · basic prompt · 1m 15s</sub></td><td align="center" width="50%"><img src="docs/benchmark/9-fable.png" width="380" alt="Pixel-art walk cycle, Fable spec"><br><sub>B · Fable spec · 1m 21s · <a href="docs/benchmark/prompts/9-fable.txt">spec</a></sub></td></tr>
<tr><th colspan="2" align="left">10. Instagram sale post — brief: <em>“instagram post for a summer sale at a sneaker store”</em></th></tr>
<tr><td align="center" width="50%"><img src="docs/benchmark/10-basic.jpg" width="380" alt="Instagram sale post, basic prompt"><br><sub>A · basic prompt · 1m 11s</sub></td><td align="center" width="50%"><img src="docs/benchmark/10-fable.jpg" width="380" alt="Instagram sale post, Fable spec"><br><sub>B · Fable spec · 1m 31s · <a href="docs/benchmark/prompts/10-fable.txt">spec</a></sub></td></tr>
</table>

### What this means for the skill

v0.1.0 told Claude to pass the user's prompt verbatim, which produces column A. As of v0.2.0 the skill authors the spec before calling `codex exec`, which is column B. A follow-up run of all ten briefs with Codex's reasoning effort raised to `xhigh` changed no pick (still 7 wins, 3 ties) and cost about 40% more time per frame, so the skill leaves reasoning effort at the user's Codex default.

## Architecture

```
codex-image-bridge/
├── .claude-plugin/
│   ├── plugin.json          # Plugin manifest
│   └── marketplace.json     # Marketplace catalog (single-plugin)
└── skills/
    └── image-generation/
        └── SKILL.md         # The skill itself
```

The skill is pure SKILL.md — no Node wrapper, no Python helpers, no companion scripts. Claude Code reads SKILL.md, writes the spec, builds the `codex exec` invocation per the documented contract, runs it, parses the captured last-message file, and replies. All implementation lives in the prose; the prose is the program.

## Contributing

Issues and PRs welcome. Two things in particular:

- If you find another silent failure mode in `codex exec` (something that hangs, returns success-but-wrong, or sandbox-blocks unexpectedly), please document it in SKILL.md the way the stdin-hang and `$$` issues are documented.
- If `gpt-image-2` is superseded, the model lock will need to be parameterized rather than just bumped — happy to discuss the design.

## License

MIT. See `LICENSE`.
