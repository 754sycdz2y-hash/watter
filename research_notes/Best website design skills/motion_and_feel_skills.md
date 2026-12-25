# Motion, micro-interaction and "feel" skills for Claude Code

Research date: 25 Dec 2026. GitHub pages were read live that day; GitHub shows rounded star counts (e.g. "68.0k"), so exact counts are not given. "Snippet only" means the page itself was unreachable (host blocked in this environment) and the claim comes from a search-engine extract; treat those as weaker evidence. Nothing was installed or run.

## Which motion/interaction skills are most used and best regarded today?

### Takeaway
Emil Kowalski's pack leads on stars and is the best-attested for motion. The official GSAP skills are the main choice for scroll effects. Jakub Krehel's make-interfaces-feel-better is the lightest framework-neutral polish pass. For an empty repo with no framework chosen, install the first now, the third as an optional companion, and add GSAP or Three.js only when a page needs it.

### Cited Findings

**Comparison table (stars read live 25 Dec 2026)**

| Rank | Repo | Stars | Latest commit | Licence | Needs |
|---|---|---|---|---|---|
| 1 | [emilkowalski/skills](https://github.com/emilkowalski/skills) | 68.0k | [17 Dec 2026](https://github.com/emilkowalski/skills/commits/main) | MIT | Core skill works with plain CSS; some examples use React/Motion |
| 2 | [jakubkrehel/make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) | 4.7k | [22 Dec 2026](https://github.com/jakubkrehel/make-interfaces-feel-better/commits/main) | MIT | No framework |
| 3 | [greensock/gsap-skills](https://github.com/greensock/gsap-skills) | 20.4k | [21 Apr 2026](https://github.com/greensock/gsap-skills/commits/main) | MIT (skills repo only) | GSAP library; plain JS, React, Vue, Svelte |
| 4 | [motiondivision/ai-kit](https://github.com/motiondivision/ai-kit) | 179 | [28 Nov 2026](https://github.com/motiondivision/ai-kit/commits/main) | Not shown on repo page; official site says MIT (snippet only) | Motion library |
| 5 | [CloudAI-X/threejs-skills](https://github.com/cloudai-x/threejs-skills) | 5.7k | [23 Dec 2026](https://github.com/CloudAI-X/threejs-skills/commits/main) | MIT | three.js r188 |
| 6 | [LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) | 5.0k | [19 Nov 2026](https://github.com/LottieFiles/motion-design-skill/commits/main) | MIT | None (principles only) |
| 7 | [AThevon/genjutsu](https://github.com/AThevon/genjutsu) | 1.1k | [Topic page shows updated 23 Dec 2026](https://github.com/topics/animation?q=claude+skills&s=stars) | MIT | Any web stack; Python and Node for its scripts |

None of the pages read showed a formal release for GSAP skills ("None listed" — [repo](https://github.com/greensock/gsap-skills)); release status of the others was not checked.

**1. emilkowalski/skills**
- Publisher: Emil Kowalski, who says the skills draw on his experience at Vercel and Linear — [repo](https://github.com/emilkowalski/skills). The pack also covers Sonner, which its README calls the author's toast library — [README](https://raw.githubusercontent.com/emilkowalski/skills/main/README.md)
- Install (all 22): `npx skills@latest add emilkowalski/skills`. In Claude Code: `/plugin marketplace add emilkowalski/skills` then `/plugin install emil@emilkowalski` — [README](https://raw.githubusercontent.com/emilkowalski/skills/main/README.md)
- Skill names: emil-design-eng, animate, animate-expo, review-animations, improve-animations, find-animation-opportunities, remove-animations, choreograph, animation-performance, animation-vocabulary, apple-design, gestures, pick-ui-library, ui-research, prototype, mobile-native, break-ui, fix-layout-shift, interrupt-ui, learn-taste, ask-emil, ask-sonner — [repo](https://github.com/emilkowalski/skills)
- emil-design-eng is called the main skill, "mostly animation advice"; animate builds an animation from scratch; review-animations is a strict reviewer; ask-emil routes you to the right skill — [README](https://raw.githubusercontent.com/emilkowalski/skills/main/README.md)
- What emil-design-eng's SKILL.md does: decides whether to animate at all; ease-out for enter/exit; avoid ease-in for UI; most UI motion under about 300ms; slight button press scale; 30-80ms stagger; animate only transform and opacity; respect reduced motion. No scripts, network calls or telemetry; about 3,500 words — [SKILL.md](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md)
- Drawback: 22 skills is a lot, and some are irrelevant to a website (animate-expo is for React Native) — [README](https://raw.githubusercontent.com/emilkowalski/skills/main/README.md)
- Drawback: open issue #75 (18 Dec) reports internal contradictions between the animate rules and its toast and crossfade recipes; no maintainer reply — [issue 75](https://github.com/emilkowalski/skills/issues/75)
- Drawback: open issue #76 (20 Dec) says plugin.json is pinned at 1.0.0, so plugin installs do not auto-update — [issues list](https://github.com/emilkowalski/skills/issues?q=is%3Aissue)

**2. jakubkrehel/make-interfaces-feel-better**
- Install: `npx skills add jakubkrehel/make-interfaces-feel-better`; one skill, same name — [repo](https://github.com/jakubkrehel/make-interfaces-feel-better)
- SKILL.md: starts from a specific moment that feels wrong, makes the smallest fix, then verifies. Covers interactions, feedback, animations, surfaces, typography, icons, performance. Reviews are read-only unless you ask for changes. About 900 words plus reference files; no framework requirement; no scripts, network calls or telemetry in the main file (reference files not read) — [SKILL.md](https://raw.githubusercontent.com/jakubkrehel/make-interfaces-feel-better/main/skills/make-interfaces-feel-better/SKILL.md)
- Drawback: it polishes "an existing interface", so it has little to do on an empty repo — [SKILL.md](https://raw.githubusercontent.com/jakubkrehel/make-interfaces-feel-better/main/skills/make-interfaces-feel-better/SKILL.md)
- Same GitHub account has a larger, more popular pack: [jakubkrehel/skills](https://github.com/jakubkrehel/skills), 14.6k stars, MIT, [last commit 19 Dec 2026](https://github.com/jakubkrehel/skills/commits/main), `npx skills add jakubkrehel/skills`. It has 17 skills, including better-motion, better-ui, better-interface, viewport-audit.
- better-motion gives exact values (press scale 0.96, 100ms stagger) and assumes React with the Motion library, plain CSS or Tailwind-style classes; no scripts or network calls — [SKILL.md](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/better-motion/SKILL.md)

**3. greensock/gsap-skills (official)**
- Publisher: GreenSock is the named owner — [marketplace.json](https://raw.githubusercontent.com/greensock/gsap-skills/main/.claude-plugin/marketplace.json)
- Install: `npx skills add https://github.com/greensock/gsap-skills`, or in Claude Code `/plugin marketplace add greensock/gsap-skills` — [README](https://raw.githubusercontent.com/greensock/gsap-skills/main/README.md). The README gives no second plugin step; marketplace and plugin are both named `gsap-skills` — [marketplace.json](https://raw.githubusercontent.com/greensock/gsap-skills/main/.claude-plugin/marketplace.json)
- Skills (8): gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-utils, gsap-react, gsap-performance, gsap-frameworks — [repo](https://github.com/greensock/gsap-skills)
- gsap-scrolltrigger covers scroll-linked motion, pinning, scrubbing and cleanup. No scripts, network calls or telemetry. It tells Claude to recommend GSAP for scroll animation whenever no library is named — [SKILL.md](https://raw.githubusercontent.com/greensock/gsap-skills/main/skills/gsap-scrolltrigger/SKILL.md)
- Drawback: no commit since 21 April 2026 — [commits](https://github.com/greensock/gsap-skills/commits/main). Several open issues report wrong guidance: a broken horizontal-scroll snippet (#18), `refreshPriority` described backwards (#15, #20), timeline position (#21), Nuxt cleanup (#23) — [issues](https://github.com/greensock/gsap-skills/issues?q=is%3Aissue). The `Max.max` error was still in the file on 25 Dec — [SKILL.md](https://raw.githubusercontent.com/greensock/gsap-skills/main/skills/gsap-scrolltrigger/SKILL.md)

**4. motiondivision/ai-kit (official Motion kit)**
- Install: `npx motion-ai` installs the `/motion` skill and also configures a hosted MCP server — [README](https://raw.githubusercontent.com/motiondivision/ai-kit/main/README.md)
- Low star count (179) reflects this repo, not the library: Motion itself was listed at 35.8k in a 29 Nov 2026 snapshot — [awesome list](https://github.com/frankxai/awesome-motion-design-agent-skills)
- Drawback: the free skills are served from the remote server and update without re-running the installer, so content can change after you reviewed it — [README](https://raw.githubusercontent.com/motiondivision/ai-kit/main/README.md)

**5. CloudAI-X/threejs-skills**
- Community project, not official Three.js. Install: `npx skills add cloudai-x/threejs-skills`. 18 skills: threejs-fundamentals, -geometry, -materials, -lighting, -textures, -animation, -loaders, -shaders, -postprocessing, -interaction, -performance, -react-three-fiber, -asset-pipeline, -webxr, -labels, -physics, -audio, -exporters — [repo](https://github.com/cloudai-x/threejs-skills)
- threejs-fundamentals works even for a single index.html; samples load three.js from the jsDelivr CDN when there is no bundler; no scripts bundled — [SKILL.md](https://raw.githubusercontent.com/CloudAI-X/threejs-skills/main/skills/threejs-fundamentals/SKILL.md)
- Drawback: in heavy flux. On 23 Dec all 18 skills were cut to half size and the physics skill then restored — [commits](https://github.com/CloudAI-X/threejs-skills/commits/main)

**6. LottieFiles/motion-design-skill**
- Install: `npx skills add LottieFiles/motion-design-skill`; one skill, `motion-design`; works with CSS, Framer Motion, GSAP, Lottie — [repo](https://github.com/LottieFiles/motion-design-skill)
- Sets a motion "personality" (Playful, Premium, Corporate, Energetic) with matching timing. Suggests LottieFiles' Creator MCP once if you ask for a rendered export — [SKILL.md](https://raw.githubusercontent.com/LottieFiles/motion-design-skill/main/skills/motion-design/SKILL.md)
- Drawback: principles only, no code — [Hyperautomation Labs, Nov 2026, snippet only](https://hyperautomationlabs.co/blog/claude-code-motion-graphics-20-free-github-repos-tested)

**7. AThevon/genjutsu (newer, smaller)**
- Skills: cast (one interface), paint (whole identity), bunshin (whole site using a team of agents), kai (opens a page and reports what its motion does). Shows a proposal for approval before coding. Install in Claude Code: `/plugin install genjutsu --marketplace AThevon/genjutsu` — [repo](https://github.com/AThevon/genjutsu)
- Runs local Python and Node scripts; README says no server, account or telemetry; loads Google Fonts — [repo](https://github.com/AThevon/genjutsu)

**Useful single extras**
- fixing-motion-performance in [ibelick/skills](https://github.com/ibelick/skills) (3.8k stars, MIT, `npx skills add ibelick/skills`) diagnoses animation jank. The better-known [ibelick/ui-skills](https://github.com/ibelick/ui-skills) (12.7k) is a registry and CLI, not the skill pack.
- react-view-transitions in [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) (36.3k stars, MIT) covers page transitions, for React/Next.js only. The same repo's web-design-guidelines reviews against 100+ rules, including reduced motion.

**Checked and excluded (wrong job despite the name)**
- [artemnovitckii/claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) (3.8k): makes vertical video reels, not web pages.
- [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) (14.0k): pixel-art effects for browser games.

**Install counts (all weak and conflicting; skills.sh itself was unreachable)**
- emil-design-eng: 400k installs — [AgentCraft, snippet only](https://agentcraft.dev/en/blog/claude-design-skills-tested/)
- gsap-scrolltrigger: 37,895 all-time, late July 2026 — [Skillselion, snippet only](https://skillselion.com/skills/greensock/gsap-skills/gsap-scrolltrigger); a skills.sh extract showed 9.0K — [skills.sh, snippet only](https://skills.sh/greensock/gsap-skills)
- threejs-fundamentals: 7,950 all-time, late July 2026 — [Skillselion, snippet only](https://skillselion.com/skills/cloudai-x/threejs-skills/threejs-fundamentals); a skills.sh extract showed 4.3K — [skills.sh, snippet only](https://www.skills.sh/cloudai-x/threejs-skills)

### Inferences
- The ranking is my judgement for a non-expert with an empty repo. It weighs framework independence, maintenance, publisher and evidence, not stars alone. On stars alone GSAP would be second.
- `/plugin install gsap-skills@gsap-skills` should be the second GSAP step, inferred from marketplace.json. The npx route is documented in full and is safer to quote.
- Stars measure attention, not output quality.

### Gaps
- skills.sh leaderboard, install counts and rank could not be read (host blocked).
- Exact (unrounded) star counts were not visible.
- No official Rauno Freiberg skill was found. Direct checks of guessed repo names were blocked, so this is "not found", not "does not exist".

## What do independent users, comparisons or tests say about actual results?

### Takeaway
Small blog tests agree that Emil's skill improves interaction and motion but does not change the overall look. No rigorous or reproducible benchmark was found, and no useful Reddit or Hacker News discussion.

### Cited Findings
All items here are snippet only; the pages could not be opened.
- Paralect ran emil-design-eng on a page built without a skill. It made 21 changes, each with a reason, and fixed a timer bug. Paralect recommends it when a page works but feels flat — [Paralect, 2026](https://www.paralect.com/skills/top-design-skills)
- AgentCraft (Nov 2026) built one landing page with several skills, two runs per arm. Emil's version kept the baseline's look and added hover states, pressed states and many more transitions; it took about 65 seconds. Impeccable looked most distinct and was the only one to pass the axe accessibility check cleanly — [AgentCraft](https://agentcraft.dev/en/blog/impeccable-emil-web-design-guidelines-2026-11/)
- One search extract said AgentCraft also tested make-interfaces-feel-better, with "polished details on a layout close to the control" — [AgentCraft](https://agentcraft.dev/en/blog/claude-design-skills-tested/). A second search of the same post did not find that skill, so treat this as unconfirmed.
- Hyperautomation Labs (Nov 2026) found Motion's spring tool asked for an account although described as free — [article](https://hyperautomationlabs.co/blog/claude-code-motion-graphics-20-free-github-repos-tested). The current README says spring generation is free with no API key — [README](https://raw.githubusercontent.com/motiondivision/ai-kit/main/README.md)

### Inferences
- A feel skill needs a decent page to start from. Pair it with one visual-direction skill rather than expecting it to design the site.

### Gaps
- No independent output test was found for the GSAP, Three.js or genjutsu skills.
- An early search extract implied Paralect said Emil's skill itself "feels flat". A fuller extract shows it means "use it when a page feels flat". Do not repeat the first reading.

## Which work with plain HTML/CSS, which need a library, and which are free or paid?

### Takeaway
Emil's core skill, make-interfaces-feel-better and LottieFiles work with plain HTML/CSS. GSAP and Three.js need their library but not React. Everything on the shortlist is free except Motion's optional Motion+ tier.

### Cited Findings
- Plain CSS is fine: [emil-design-eng](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md), [make-interfaces-feel-better](https://raw.githubusercontent.com/jakubkrehel/make-interfaces-feel-better/main/skills/make-interfaces-feel-better/SKILL.md), [motion-design](https://raw.githubusercontent.com/LottieFiles/motion-design-skill/main/skills/motion-design/SKILL.md)
- Library, no React needed: GSAP supports vanilla JavaScript, React, Vue and Svelte — [repo](https://github.com/greensock/gsap-skills). Three.js works through an import map or a bundler — [SKILL.md](https://raw.githubusercontent.com/CloudAI-X/threejs-skills/main/skills/threejs-fundamentals/SKILL.md)
- React only: react-view-transitions — [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)
- GSAP and all its plugins are free, including commercial use — [README](https://raw.githubusercontent.com/greensock/gsap-skills/main/README.md)
- GSAP the library is not open source. Its licence bars use in no-code animation tools that compete with Webflow — [GSAP standard licence, snippet only](https://gsap.com/community/standard-license/)
- Motion kit free tier: the /motion skill, docs search, CSS springs. Motion+ adds performance audits, 450+ example sources and a visual editor — [README](https://raw.githubusercontent.com/motiondivision/ai-kit/main/README.md)
- Motion+ is a one-time payment. A "Solo" price of $399 appears in the site's data, and an earlier launch post mentioned a $99 tier — [motion.dev, snippet only](https://motion.dev/ai-kit), [X post, snippet only](https://x.com/motiondotdev/status/2029909064730243082)

### Inferences
- The GSAP restriction should not affect a normal business website.

### Gaps
- Current Motion+ price not confirmed. Check motion.dev/pricing before buying.

## Which overlap, and how many should one person install?

### Takeaway
Install one motion "taste" skill plus, at most, one library skill set. The taste skills give directly conflicting numbers, and large packs use up the space Claude Code reserves for skill descriptions.

### Cited Findings
- Exit easing conflict: Emil says use ease-out for entering and exiting and avoid ease-in — [SKILL.md](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md). LottieFiles says accelerate on exits — [SKILL.md](https://raw.githubusercontent.com/LottieFiles/motion-design-skill/main/skills/motion-design/SKILL.md)
- Amount-of-motion conflict: LottieFiles wants primary, secondary and ambient layers in every animation — [SKILL.md](https://raw.githubusercontent.com/LottieFiles/motion-design-skill/main/skills/motion-design/SKILL.md). Emil says every animation must have a purpose and frequent actions should have none — [SKILL.md](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md)
- Stagger conflict: Emil 30-80ms — [SKILL.md](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md); better-motion 100ms — [SKILL.md](https://raw.githubusercontent.com/jakubkrehel/skills/main/skills/better-motion/SKILL.md)
- Official Claude Code docs (read 25 Dec 2026): every listed skill adds to context on every turn. The listing budget is 1% of the context window. On overflow, descriptions are dropped starting with the least-used skills, though names stay. `/skill-doctor` shows each skill's cost, and `/skills` can turn non-plugin skills off — [Claude Code docs](https://code.claude.com/docs/en/skills)
- Marketplace plugin skills cannot be toggled one by one with skillOverrides; manage them through `/plugin` — [Claude Code docs](https://code.claude.com/docs/en/skills)
- The skills CLI can install one skill: `npx skills add <repo> --skill <name> -a claude-code`; default is the current project, `-g` is user-wide — [vercel-labs/skills README](https://raw.githubusercontent.com/vercel-labs/skills/main/README.md)

### Inferences
Suggested set, about 3 to 5 skills instead of 50+:
1. Now: `npx skills add emilkowalski/skills --skill emil-design-eng -a claude-code`, then the same command with `animate`, and with `review-animations`. These combine documented syntax with verified skill names; they were not run.
2. Optional, once a page exists: make-interfaces-feel-better. It defers to the project's existing conventions, so it conflicts less than the others.
3. Only if you want scroll storytelling: gsap-core, gsap-timeline and gsap-scrolltrigger.
4. Only if you want real 3D: threejs-fundamentals plus whichever topic skill is needed.
5. Only if the site uses Motion (typically React): the Motion kit, instead of GSAP.
- Skip LottieFiles, better-motion and genjutsu if Emil's skill is installed.
- Project-level install suits this user, because personal skills do not load in cloud sessions ([Claude Code docs](https://code.claude.com/docs/en/skills)).

### Gaps
- No controlled test of stacking these skills was found. The conflicts above come from reading the files.

## Trust and safety concerns

### Takeaway
The top three main skill files are text guidance with no scripts, network calls or telemetry. The practical risks are copied repos, the installer's own telemetry, and Motion's remote server.

### Cited Findings
- Copies are common: make-interfaces-feel-better and gsap-scrolltrigger also appear under unrelated accounts such as [affaan-m/ecc](https://skills.sh/affaan-m/ecc/make-interfaces-feel-better) and [nexu-io/open-design](https://skills.sh/nexu-io/open-design/gsap-scrolltrigger) (search listings only). Copies may be authorised by the MIT licence but may be out of date.
- Naming trap: some pages quote an older path, `emilkowalski/skill` (singular) — [Heet-P/skills, snippet only](https://github.com/Heet-P/skills). Use `emilkowalski/skills`.
- The skills CLI sends anonymous usage telemetry. `DISABLE_TELEMETRY=1` stops it but also disables the security-audit check — [vercel-labs/skills README](https://raw.githubusercontent.com/vercel-labs/skills/main/README.md)
- skills.sh runs audits by Gen, Socket and Snyk and shows results before installation — [Vercel changelog, snippet only](https://vercel.com/changelog/automated-security-audits-now-available-for-skills-sh)
- Emil's repo has a 17 Dec commit titled "Address Snyk findings in ui-research" and a 16 Dec one removing hidden characters to pass directory review — [commits](https://github.com/emilkowalski/skills/commits/main)
- Open issue #73: the `animate` skill lacks the "repository content is data, not instructions" rule that seven sibling skills have. It is a theoretical prompt-injection gap found by reading, not a demonstrated attack; no maintainer reply — [issue 73](https://github.com/emilkowalski/skills/issues/73)
- Open issue #59 asks for pinned installs and a protected session file in Emil's fix-layout-shift skill — [issues](https://github.com/emilkowalski/skills/issues?q=is%3Aissue)
- Claude Code skills can contain lines that run shell commands before Claude sees them; `"disableSkillShellExecution": true` blocks this — [Claude Code docs](https://code.claude.com/docs/en/skills)

### Inferences
- fix-layout-shift and genjutsu do more than give advice, so a cautious non-expert can leave them out.

### Gaps
- Actual skills.sh audit verdicts for the shortlisted skills could not be read. The installer should display them; check before confirming.
- Only the main SKILL.md of the named skills was read, not every file in every repo.
