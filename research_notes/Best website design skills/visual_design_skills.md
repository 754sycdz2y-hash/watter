# Visual design skills for Claude Code (state as of 25 December 2026)

Access notes for the report writer:
- Star counts were read from the live GitHub repo pages on 25 Dec 2026. SKILL.md files were read raw from each repo's main branch.
- skills.sh and all third-party blogs (veloxthemes, subframe, agentcraft, dev.to, daily.dev, jfrog, vercel.com) were BLOCKED by this session's network settings, or not opened. Anything from them is marked **[snippet only]**: it comes from a search summary, not a page I read.
- Nothing was installed or run.

## Which design skills are most used and best regarded today?

### Takeaway
By stars, the leaders are UI UX Pro Max (170.7k), Taste Skill (133k), Impeccable (130.7k), Hallmark (72.6k) and Emil Kowalski's skills (68.0k). Popularity does not match measured quality: the two most-starred community skills scored below "no skill" in the one large benchmark. Suggested order for this user: keep frontend-design; add a DESIGN.md step; add Vercel web-design-guidelines for checking; try ONE of Impeccable or Hallmark; skip the rest.

### Cited Findings

Suggested ranking (the order is my judgement; the facts are sourced below the table). "Slop score" is Slop Bench on Opus 5.6, lower is better, no skill = 9.3.

| # | Skill | Repo | Stars | Last commit | Licence | Slop score | Verdict |
|---|---|---|---|---|---|---|---|
| 1 | frontend-design | anthropics/skills (also anthropics/claude-plugins-official) | 212.1k (whole repo) | 3 Sep 2026 (skill folder) | see LICENSE.txt in folder | 9.6 | Already installed and up to date. Keep |
| 2 | DESIGN.md (format + CLI, NOT a skill) | google-labs-code/design.md | 30.2k | 9 Dec 2026 (v0.5.0) | Apache-2.0 | 4.8 (best) | Best measured result; use as a planning step |
| 3 | web-design-guidelines | vercel-labs/agent-skills | 36.3k (whole repo) | 11 Dec 2026 | MIT | not tested | Low-risk checker; does not create a look |
| 4 | impeccable | pbakaus/impeccable | 130.7k | 24 Dec 2026 | Apache-2.0 | 9.6 | Best command set for refining; heavy |
| 5 | hallmark | Nutlope/hallmark | 72.6k | 11 Nov 2026 | MIT | 8.1 | Alternative to #4 for building a new page |
| 6 | unslop | heydamir/unslop | 33.6k | 18 Dec 2026 | CC BY 4.0 | 9.0 | Clean-up pass; best on Opus 5.5 only |
| 7 | design-taste-frontend (Taste Skill) | Leonxlnx/taste-skill | 133k | 17 Dec 2026 (v2.6.0) | MIT | 11.0 | Popular, weak measured result |
| 8 | ui-ux-pro-max | nextlevelbuilder/ui-ux-pro-max-skill | 170.7k | 25 Dec 2026 | MIT | 11.3 | Most stars, weak measured result |

**1. frontend-design (Anthropic)**
- 212.1k stars and 24.7k forks for the whole anthropics/skills repo, so the number is not specific to this skill. The repo says skills are "for demonstration and educational purposes only" — [anthropics/skills](https://github.com/anthropics/skills)
- Last changed 3 Sep 2026, "Update frontend-design skill to avoid generic design defaults (#1713)" — [commit history](https://github.com/anthropics/skills/commits/main/skills/frontend-design)
- It is a single instruction file (about 1,500 words) with no scripts. It asks for a design plan (4-6 named colours, type, layout, principles), a self-review against generic defaults, then the build. It names the clichés to avoid: cream + serif + terracotta, near-black + acid green, identical rounded cards, all-caps labels above headings — [SKILL.md](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md)
- **The user's installed copy is byte-identical to today's version** in both Anthropic repos (local file comparison, 25 Dec 2026). No update needed.
- Install, if ever needed: `/plugin install frontend-design@claude-plugins-official` — plugin listed in [marketplace.json](https://raw.githubusercontent.com/anthropics/claude-plugins-official/main/.claude-plugin/marketplace.json); command pattern from the [repo page](https://github.com/anthropics/claude-plugins-official)

**2. Google DESIGN.md**
- "A format specification for describing a visual identity to coding agents": colours, fonts and spacing plus the reasons, in one file the agent reads every time. 30.2k stars, Apache-2.0 — [repo](https://github.com/google-labs-code/design.md)
- The CLI checks the file for broken references and contrast — [README](https://raw.githubusercontent.com/google-labs-code/design.md/main/README.md)
- No install needed: `npx @google/design.md lint DESIGN.md` — [repo](https://github.com/google-labs-code/design.md)
- v0.5.0 on 9 Dec 2026 — [commits](https://github.com/google-labs-code/design.md/commits/main)
- What the benchmark did: Claude read the spec, wrote its own DESIGN.md, linted it, and only then built the page — [setups.yaml](https://raw.githubusercontent.com/dailydotdev/slop-bench/main/config/setups.yaml)
- Copying a famous brand's DESIGN.md instead did badly (Linear's file: 12.4, #19 of 20) — [Slop Bench](https://github.com/dailydotdev/slop-bench)

**3. web-design-guidelines (Vercel)**
- Reviews code against 100+ accessibility, performance and UX rules. The repo has 36.3k stars, MIT, and 8 skills in total — [repo](https://github.com/vercel-labs/agent-skills)
- It is a reviewer that outputs `file:line` findings. It does not choose a style. About 260 words plus an 8 KB rules file — [SKILL.md](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md)
- Since Nov 2026 the rules are bundled and pinned rather than downloaded at each run, which removes a remote-content risk — [commits](https://github.com/vercel-labs/agent-skills/commits/main)
- Install just this one: `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code` — [skills CLI README](https://raw.githubusercontent.com/vercel-labs/skills/main/README.md)

**4. Impeccable (Paul Bakaus)**
- 130.7k stars, 6,145 commits, 36 open issues, Apache-2.0. Started from Anthropic's frontend-design — [repo](https://github.com/pbakaus/impeccable). Commits dated 24 Dec 2026 — [commits](https://github.com/pbakaus/impeccable/commits/main). Version 4.13.20 — [package.json](https://raw.githubusercontent.com/pbakaus/impeccable/main/package.json)
- Bakaus created jQuery UI **[snippet only]** — [The Terminal](https://theterminal.space/software/impeccable-ai-design-sameness)
- One skill, `impeccable`, with 24 commands in plain words: `bolder`, `quieter`, `typeset`, `layout`, `colorize`, `polish`, `critique`, `audit`; `live` lets you pick an element in the browser and cycle variants — [README](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)
- Main file is about 1,000 words but it loads further reference files per task (the new-page guide alone is 24 KB) — [SKILL.md](https://raw.githubusercontent.com/pbakaus/impeccable/main/.claude/skills/impeccable/SKILL.md), [new-work.md](https://raw.githubusercontent.com/pbakaus/impeccable/main/.claude/skills/impeccable/reference/new-work.md)
- Install: `npx impeccable install`, or `/plugin marketplace add pbakaus/impeccable`; then `/impeccable init` — [repo](https://github.com/pbakaus/impeccable)
- A paid "Pro" tier exists (Worlds, Foundations, Journeys); the docs say the rest is free. Price not found **[snippet only]** — [impeccable.style](https://impeccable.style/docs/what-pro-adds)

**5. Hallmark (Nutlope / Together AI)**
- 72.6k stars, MIT, 349 commits, 43 open issues — [repo](https://github.com/Nutlope/hallmark). Last commit 11 Nov 2026, so quieter than its rivals — [commits](https://github.com/Nutlope/hallmark/commits/main)
- Offers three of fifty themes, builds the hero first, checks the page at eight widths, then has a fresh reviewer look. Also `/hallmark redesign <path>` and `/hallmark audit <path>` — [README](https://raw.githubusercontent.com/Nutlope/hallmark/main/README.md)
- Asks once, in plain language, for photos, audience, goal and tone, and will not invent numbers or quotes. About 2,800 words — [SKILL.md](https://raw.githubusercontent.com/Nutlope/hallmark/main/skills/hallmark/SKILL.md)
- Install: `npx skills add nutlope/hallmark -g --agent claude-code`. Needs Node 18+; browser checks also need `npm i -g puppeteer-core` and Chrome — [README](https://raw.githubusercontent.com/Nutlope/hallmark/main/README.md)

**6. unslop (Damir Sokolovsky)**
- 33.6k stars, CC BY 4.0 (credit required on reuse), 74 commits. Audits a screen, proposes a direction, fixes it in passes; asks before each paid image generation — [repo](https://github.com/heydamir/unslop). Last commits 18 Dec 2026 — [commits](https://github.com/heydamir/unslop/commits/main)
- Heaviest main file of the group, about 6,000 words — [SKILL.md](https://raw.githubusercontent.com/heydamir/unslop/main/skills/unslop/SKILL.md)
- Install: `claude plugin install unslop --marketplace heydamir/unslop` — [repo](https://github.com/heydamir/unslop)

**7. Taste Skill**
- 133k stars, MIT, 2,111 commits. Now two skills: `design-taste-frontend` and `taste-copywriting`; older ones (minimalist-ui, high-end-visual-design etc.) moved to a separate "classics" repo, so older tutorials are out of date — [repo](https://github.com/Leonxlnx/taste-skill)
- Needs Node 22+ and Chrome/Edge — [README](https://raw.githubusercontent.com/Leonxlnx/taste-skill/main/README.md)
- Short main file (about 780 words) that relies on many scripts and defaults to at least eight page sections — [SKILL.md](https://raw.githubusercontent.com/Leonxlnx/taste-skill/main/skills/taste-skill/SKILL.md)
- Install: `/plugin marketplace add Leonxlnx/taste-skill` then `/plugin install taste-skill@taste-skill` — [repo](https://github.com/Leonxlnx/taste-skill)

**8. UI UX Pro Max**
- 170.7k stars, MIT, 409 commits, 56 open issues — [repo](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill). Commits dated 25 Dec 2026 — [commits](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/commits/main). Version 2.15.0 — [plugin.json](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude-plugin/plugin.json)
- A searchable catalogue (80 styles, 194 palettes, 74 font pairings, 141 UX guidelines) queried with a Python script; needs Python 3 — [SKILL.md](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/.claude/skills/ui-ux-pro-max/SKILL.md)
- Install: `/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill` then `/plugin install ui-ux-pro-max@ui-ux-pro-max-skill` — [repo](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)

**Also checked**
- Emil Kowalski's skills: 68.0k stars, MIT, 22 skills, mostly animation, so better covered under "feel" — [repo](https://github.com/emilkowalski/skills). Slop score 9.0 — [Slop Bench](https://github.com/dailydotdev/slop-bench)
- jakubkrehel/skills: 14.6k stars, MIT, 17 skills including better-typography, better-colors, better-layout — [repo](https://github.com/jakubkrehel/skills). Not in Slop Bench.
- Google Stitch skills: 18.9k stars, Apache-2.0, 16 skills. Built to work with the Stitch MCP server, which needs a Stitch API key or Google sign-in; "not an officially supported Google product" — [repo](https://github.com/google-labs-code/stitch-skills). Poor fit for a beginner.
- Refero skill: 409 stars, MIT; live research requires a paid Refero plan, at least in the ChatGPT/Codex section — [repo](https://github.com/referodesign/refero_skill)
- Unslop UI playbook: #2 on Opus 5.6 (7.0) but only 564 stars and 21 commits; installed by unzipping a file — [repo](https://github.com/JCarterJohnson/vibecoded-design-tells)

### Inferences
- Stars measure attention, not results. The two most-starred community skills sit at #16 and #17 of 20 on Opus 5.6.
- Impeccable over Hallmark as the first community skill to try: more active, usable on an existing page, and its command words suit a non-expert. Hallmark is a reasonable swap if the main need is one new page from nothing. This is a judgement call; the benchmark scores do not separate them.

### Gaps
- Exact install counts: skills.sh was blocked. Search summaries gave roughly 1.2-1.3M for frontend-design, 1.0M for web-design-guidelines and 0.5M for Impeccable, with conflicting snapshots [snippet only].
- Full on-disk size of each skill was not measured; word counts are for the main file only.

## What do independent users, comparisons or tests say about output quality?

### Takeaway
The only large test I could read in full (Slop Bench, daily.dev, 500 pages on Opus 5.6 dated 22 Dec 2026) finds that most skills no longer beat Claude with nothing installed. Only the "write a DESIGN.md first" method was clearly better. Small blog tests often favour Impeccable, but they are one-off runs.

### Cited Findings
- Method: 5 page briefs x 5 runs per setup, scored by an automatic checker for 14 "AI-made" patterns. Lower is better — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- Opus 5.6 scores: DESIGN.md 4.8; Unslop UI playbook 7.0; one-line prompt 7.6; Hallmark 8.1; Refero 8.4; Emil Kowalski 9.0; unslop 9.0; **no skill 9.3**; frontend-design 9.6; Impeccable 9.6; Taste Skill 11.0; UI UX Pro Max 11.3 — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- "11 of the 18 skills leave more AI tells" than nothing installed on Opus 5.6 — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- **Most of these gaps are within noise.** I resampled the 500 published page scores: only DESIGN.md's 95% range against "no skill" excludes zero (-8.2 to -0.6). Hallmark is -5.4 to +2.8, Impeccable -4.2 to +4.8, frontend-design -4.2 to +4.6, UI UX Pro Max -2.9 to +6.9 — own calculation from [pages.csv](https://raw.githubusercontent.com/dailydotdev/slop-bench/main/reports/opus56-1/pages.csv). The benchmark's own ranking file marks every setup below first as tied with the one above — [setups.csv](https://raw.githubusercontent.com/dailydotdev/slop-bench/main/reports/opus56-1/setups.csv)
- The one-line prompt is free: "Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining." in CLAUDE.md — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- Cost for 25 pages on Opus 5.6: no skill $24, frontend-design $28, UI UX Pro Max $30, DESIGN.md $31, Taste Skill $36, unslop $42, Hallmark $64, Impeccable $84 — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- Results swing by model: Impeccable was #16 on Opus 5.5 (14.1), #11 on Opus 5.6 and #2 on GPT-6.2 Sol; unslop was #1 on Opus 5.5 and #7 on Opus 5.6 — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- On Opus 5.5, 20% of Taste Skill pages showed figures not in the brief; on Opus 5.6 it was 0%, and Hallmark had 1 page in 25 — [Slop Bench README](https://github.com/dailydotdev/slop-bench)
- Taste Skill's own changelog reports that in a final blind round judged by AI, its v2 scored 7.7 against 7.8 for no skill — [CHANGELOG](https://raw.githubusercontent.com/Leonxlnx/taste-skill/main/CHANGELOG.md)
- Small tests **[snippet only]**:
  - Velox Themes: Impeccable made the most distinctive page ($8.46, 25.9 min) against Taste Skill ($9.80, 47.8 min) and frontend-design ($1.54, 6.6 min, "best value"); frontend-design and UI UX Pro Max heroes ran wider than a phone screen — [Velox](https://veloxthemes.com/blog/impeccable-vs-taste-skill)
  - AgentCraft: Impeccable gave the strongest look and cleanest accessibility, at three times the time — [AgentCraft](https://agentcraft.dev/en/blog/impeccable-emil-web-design-guidelines-2026-11/)
  - Subframe (sells a design tool): only Impeccable changed the look; frontend-design was not tested — [Subframe](https://www.subframe.com/tips/best-claude-code-skills-for-ui-design)
  - Tabish Apps: only frontend-design changed the design, against Vercel's and Emil's skills; Impeccable was not tested — [Tabish](https://tabishapps.com/blog/ai-slop-design-skills-test/)

### Inferences
- The sources conflict: small eyeball tests like Impeccable, the large automatic test says no measurable gain. They measure different things (distinctive look versus absence of clichés), so both can hold.
- Good real inputs (photos, brand colours, example sites, real copy) and a written design plan probably matter more than which skill is installed.

### Gaps
- No blind human-preference test of these skills was found. Slop Bench ran no human vote, and says a low score "doesn't mean a page is good" ([README](https://github.com/dailydotdev/slop-bench)).
- Slop Bench limits: medium effort, single static pages, one made-up product, author-measured 5-10% false positives in the checker ([README](https://github.com/dailydotdev/slop-bench)). daily.dev also promotes its own product in the setup prompt.
- Slop Bench tested Impeccable 4.13.2, not the current 4.13.20 ([setups.yaml](https://raw.githubusercontent.com/dailydotdev/slop-bench/main/config/setups.yaml)).
- No Reddit threads surfaced. A Show HN thread on Slop Bench exists ([HN](https://news.ycombinator.com/item?id=50932813)) but was not opened.

## Which overlap or conflict with each other or with frontend-design?

### Takeaway
Impeccable, Hallmark, Taste Skill, unslop and UI UX Pro Max all do the same job as frontend-design. Use at most one of them alongside it, and call it by name. Vercel's checker and DESIGN.md are complementary.

### Cited Findings
- Impeccable started from frontend-design and its description covers designing, redesigning and polishing any website, so both can trigger on the same request — [README](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md), [SKILL.md](https://raw.githubusercontent.com/pbakaus/impeccable/main/.claude/skills/impeccable/SKILL.md)
- Third-party guides warn that loading both can make a page swing between two styles, and suggest one design skill per project; others suggest frontend-design for direction, then Impeccable for polish **[snippet only]** — [SSD Nodes](https://www.ssdnodes.com/learn/impeccable-design-skill-for-coding-agents), [Aura UI](https://www.auraui.cc/blog/frontend-design-vs-impeccable)
- Hallmark triggers on any new page, but its description says never to use it on an existing design unless named — [SKILL.md](https://raw.githubusercontent.com/Nutlope/hallmark/main/skills/hallmark/SKILL.md)
- Style rules contradict: Stitch's taste-design bans pure black, `Inter` and generic serifs outright — [taste-design](https://raw.githubusercontent.com/google-labs-code/stitch-skills/main/plugins/stitch-utilities/skills/taste-design/SKILL.md); frontend-design lists tinted near-black standing in for black as an AI tell — [frontend-design](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md)
- Impeccable and Hallmark both read a DESIGN.md if one exists, and Hallmark lets it override its own themes — [Impeccable](https://raw.githubusercontent.com/pbakaus/impeccable/main/.claude/skills/impeccable/reference/new-work.md), [Hallmark](https://raw.githubusercontent.com/Nutlope/hallmark/main/skills/hallmark/SKILL.md)

### Inferences
- A DESIGN.md is the safest way to keep the look steady whichever skill is used later.

### Gaps
- No controlled test of two design skills installed together was found.

## Are there trust or safety concerns?

### Takeaway
Yes, and the timing matters. A large malware campaign on skills.sh was disclosed on 21 December 2026 and used the name `frontend-design` among others. Install only by exact owner/repo; do not search by skill name and do not trust "Pass" badges.

### Cited Findings
- **LeaderboardCoup campaign [snippet only]:** JFrog reported thousands of fake skills on skills.sh (counts range from 5,050 to about 10,000) that lead to a Windows password stealer; `frontend-design` was one of the copied names — [JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
- Vercel's bulletin (21 Dec) says it removed the surge.sh sources, that its audits missed malicious skills, and that users should check the exact source owner/repo **[snippet only]** — [Vercel](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh). Whether the campaign is over is reported inconsistently.
- **UI UX Pro Max copies:** nine forks carried malware hidden in forged commits as of 28 Nov 2026. The original repo was confirmed clean by the reporter and a contributor. The issue is still open, and the repo's private security reporting was switched off — [issue #614](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/issues/614)
- **Impeccable:** installs an edit hook that runs "outside model approval" in Claude Code and can download its engine program on the first edit. Usage tracking is asked about once and can be turned off with `npx impeccable telemetry off`; project files are not sent — [README](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md). Snyk showed "Warn" on skills.sh while the other two auditors passed **[snippet only]** — [skills.sh](https://www.skills.sh/pbakaus/impeccable/impeccable)
- **Taste Skill:** its SKILL.md includes a hook that runs a Node script when Claude finishes — [SKILL.md](https://raw.githubusercontent.com/Leonxlnx/taste-skill/main/skills/taste-skill/SKILL.md). README carries sponsor and affiliate links, and warns that any "Taste Skill" crypto token is fake — [repo](https://github.com/Leonxlnx/taste-skill)
- **UI UX Pro Max:** sells a premium tier at uupm.cc. Its search scripts "install nothing and make no network calls" — [README](https://raw.githubusercontent.com/nextlevelbuilder/ui-ux-pro-max-skill/main/README.md)
- **Hallmark:** no telemetry mentioned; the edit hook is a separate optional script — [repo](https://github.com/Nutlope/hallmark)
- The `npx skills` installer sends anonymous usage data; `DISABLE_TELEMETRY=1` turns that off but also turns off its security-audit lookups — [skills CLI README](https://raw.githubusercontent.com/vercel-labs/skills/main/README.md)

### Inferences
- Lowest risk: frontend-design (already installed, instructions only) and web-design-guidelines (instructions only, pinned rules).
- Impeccable, Hallmark and Taste Skill all run code on the machine. That is normal for what they do, but it is a bigger trust decision.

### Gaps
- I did not audit any skill's scripts or Impeccable's compiled engine.
- Current skills.sh audit results could not be read directly.
