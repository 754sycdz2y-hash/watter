# Skills that make a site more effective (beyond looks), and how to combine design skills safely

Checked 25 December 2026. Evidence labels:
- **[read]** = I opened the page or raw file itself. GitHub shows rounded star counts ("36.3k"), so no exact counts are available. Counts are as displayed on 25 Dec 2026.
- **[search extract]** = the site was not reachable from this session, so I only have search-engine extracts, not the full text. Applies to skills.sh, ui.shadcn.com, snyk.io, veloxthemes.com, 21st.dev, arxiv.org, news.ycombinator.com and every other blog or news site cited here. Treat as less certain.

No skill was installed or run. No GitHub API was used.

## Which skills beyond looks are best regarded and worth installing today?

### Takeaway
For this user, the real gaps are conversion copy (three skills from `coreyhaines31/marketingskills`) and a design reviewer/finisher (`pbakaus/impeccable`). A small code checker (Vercel `web-design-guidelines`) is a cheap extra. `shadcn` depends on choosing React + Tailwind, and a speed/quality audit matters only once pages exist. A separate screenshot skill is probably unnecessary here.

### Cited Findings

**Fact table (stars as displayed 25 Dec 2026)**

| Rank | Skill(s) | Owner/repo | Stars | Last activity | Licence | Install when |
|---|---|---|---|---|---|---|
| 1 | `product-marketing`, `copywriting`, `cro` | coreyhaines31/marketingskills | 68.4k | commit 22 Dec 2026 | MIT | Now |
| 2 | `impeccable` | pbakaus/impeccable | 130.7k | engine release 24 Dec; betas 25 Dec 2026 | Apache-2.0 | Now, or once a first page exists |
| 3 | `web-design-guidelines` | vercel-labs/agent-skills | 36.3k | repo commit 11 Dec 2026; this skill's fix merged 20 Nov 2026 | MIT | Once code exists |
| 4 | `shadcn` | shadcn-ui/ui | 131.6k (whole library, not the skill) | skill folder commit 7 Dec 2026 | MIT | Only if React + Tailwind is chosen |
| 5 | `web-quality-audit` (+5) | addyosmani/web-quality-skills | 3.4k | commit 24 Aug 2026 | MIT | Before launch |
| 6 | `modern-web-guidance` (alternative to 5) | GoogleChrome/modern-web-guidance | 31.6k | v1.0.5, 14 Dec 2026 | Apache-2.0 | Optional |

The ranking is my judgement; the facts are cited below.

**1. Marketing Skills (Corey Haines)**
- 68.4k stars, 10.2k forks, MIT, 53 skills, built by Corey Haines — [repo, read](https://github.com/coreyhaines31/marketingskills)
- Latest commit 22 Dec 2026 (v2.14.65) — [commits, read](https://github.com/coreyhaines31/marketingskills/commits/main). `copywriting` 2.4.1 updated 9 Dec; `cro` 2.2.1 and `product-marketing` 2.4.0 updated 11 Dec 2026 — [VERSIONS.md, read](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/VERSIONS.md)
- The old name `page-cro` no longer exists. v2.0 merged `page-cro` and `form-cro` into `cro` — [repo, read](https://github.com/coreyhaines31/marketingskills). Many older guides use the old name.
- `cro` reviews a page in order of impact: value proposition, headline, call to action, visual hierarchy, trust signals, objections, friction. It checks that on a phone, before scrolling, the promise, a proof point and the main action are visible — [SKILL.md, read](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/cro/SKILL.md)
- `copywriting` forbids invented stats, customers or results; marks missing facts `[NEED: ...]`; and rejects lines a competitor could also write — [SKILL.md, read](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/copywriting/SKILL.md)
- `product-marketing` writes `.agents/product-marketing.md` (product, audience, positioning, brand voice), which the others read first — [SKILL.md, read](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/product-marketing/SKILL.md)
- Install syntax for chosen skills: `npx skills add coreyhaines31/marketingskills --skill cro copywriting` — [repo, read](https://github.com/coreyhaines31/marketingskills). To include the foundation skill: `npx skills add coreyhaines31/marketingskills --skill product-marketing copywriting cro -a claude-code` (my combination of two documented flags; not run).
- Works with any framework (text guidance only in the three files read).
- Drawbacks: installing all 53 adds 53 descriptions. The repo is funded by paid "Verified Partners" named in tool guides; the author says they never influence core recommendations — [README, read](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/README.md)
- **Redundancy with what the user has:** partial. The installed marketing plugin's `content-creation` covers landing pages among many formats, and `ux-copy` covers button/error text (read in the user's installed copies). `cro` has no direct equivalent. Skip this repo's `seo-audit`, which duplicates the installed one.

**2. Impeccable (Paul Bakaus)** (also a "looks" skill; included here for its review role)
- 130.7k stars, 8.0k forks, Apache-2.0; started from Anthropic's `frontend-design` — [repo, read](https://github.com/pbakaus/impeccable)
- One skill with 24 commands. `critique` is a scored UX review; `audit` checks accessibility, performance, theming and responsiveness; `polish` is a final pass. A detector with 63 fixed rules flags common AI-design tells without using an AI model — [README, read](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)
- The author says it is "strongest on interfaces that already exist"; building new pages is the "harder mode" — [README, read](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)
- Install: `npx impeccable install`, reload, then `/impeccable init`. Plugin route: `/plugin marketplace add pbakaus/impeccable`, then `/plugin`. `init` writes `PRODUCT.md`; `document` writes `DESIGN.md` — [README, read](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)
- Works on plain HTML, Vite, Next, SvelteKit, Astro, Nuxt (live mode list) — [repo, read](https://github.com/pbakaus/impeccable)
- Drawbacks: it is more than text. It runs an engine binary (shipped or downloaded to `~/.impeccable/bin/`) and offers a hook that runs on every UI file edit — [README, read](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md). Releases are near-daily, including betas — [releases, read](https://github.com/pbakaus/impeccable/releases)
- Slower and dearer in single-run blog tests: about 26 min / $8.46 (Velox) and 24 min / $7.49 (SkillGild), versus 6-7 min for no skill or `frontend-design` (Velox) — [Velox Themes, search extract](https://veloxthemes.com/blog/impeccable-vs-taste-skill); [SkillGild, search extract](https://skillgild.dev/learn/impeccable-vs-taste-skill)
- **Redundancy:** overlaps `design-critique` and `accessibility-review` in the user's design plugin, but adds commands that make the fixes and an automatic detector.

**3. Vercel web-design-guidelines**
- Repo 36.3k stars, 3.2k forks, MIT, 8 skills — [repo, read](https://github.com/vercel-labs/agent-skills). Latest repo commit 11 Dec 2026 — [commits, read](https://github.com/vercel-labs/agent-skills/commits/main)
- Reviews files against Vercel's Web Interface Guidelines (accessibility, focus, forms, animation, content etc.) and reports `file:line` — [SKILL.md, read](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/web-design-guidelines/SKILL.md); [rules, read](https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/main/command.md)
- Safety improvement in Nov 2026: rules are now bundled and pinned rather than fetched from the internet on every run — [commits, read](https://github.com/vercel-labs/agent-skills/commits/main). I hashed the bundled file; it matches the SHA-256 stated in the skill.
- Install: `npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code` — [Vercel skills CLI, read](https://github.com/vercel-labs/skills)
- Drawbacks: reads code, does not look at the rendered page. Its rule "Title Case for headings/buttons" conflicts with the installed `frontend-design`, which asks for sentence case.
- **Redundancy:** partly overlaps `accessibility-review`.
- `react-best-practices` (skill name `vercel-react-best-practices`): 70 speed rules for React/Next.js only — [SKILL.md, read](https://raw.githubusercontent.com/vercel-labs/agent-skills/main/skills/react-best-practices/SKILL.md). Pointless unless React is chosen. Its name was specifically mentioned by Vercel as one the attackers copied (see security section).

**4. shadcn (official shadcn/ui skill)**
- 131.6k stars is for the whole component library; MIT — [repo, read](https://github.com/shadcn-ui/ui). Skill folder last changed 7 Dec 2026; a DESIGN.md workflow was added 9 Oct 2026 — [commits, read](https://github.com/shadcn-ui/ui/commits/main/skills/shadcn)
- Teaches Claude to find, add and correctly combine shadcn components, and to turn a DESIGN.md or brand spec into a theme — [SKILL.md, read](https://raw.githubusercontent.com/shadcn-ui/ui/main/skills/shadcn/SKILL.md)
- Official install: `npx skills add shadcn/ui` — [shadcn docs, search extract](https://ui.shadcn.com/docs/skills). Listings also show `npx skills add https://github.com/shadcn-ui/ui --skill shadcn`. The live repo is `shadcn-ui/ui`.
- Requires Node; applies to projects with a `components.json`. Scaffolds Vite or Next; styling rules are Tailwind — [SKILL.md, read](https://raw.githubusercontent.com/shadcn-ui/ui/main/skills/shadcn/SKILL.md)
- Drawbacks: loading it runs `npx shadcn@latest info` (latest version from npm) and it pre-approves shadcn commands — [SKILL.md, read](https://raw.githubusercontent.com/shadcn-ui/ui/main/skills/shadcn/SKILL.md). It says never to override component colours or typography with one-off classes and to use `Card` etc., so an unthemed site will look like other shadcn sites. The installed `frontend-design` names identical rounded cards as an AI tell.

**5. web-quality-skills (Addy Osmani)**
- 3.4k stars, 285 forks, MIT; six skills: `web-quality-audit`, `performance`, `core-web-vitals`, `accessibility`, `seo`, `best-practices`. Works with any stack; self-described "unofficial" — [repo, read](https://github.com/addyosmani/web-quality-skills)
- Last commit 24 Aug 2026 (v2) — [commits, read](https://github.com/addyosmani/web-quality-skills/commits/main). Four months quiet, but current to Lighthouse 13+ — [SKILL.md, read](https://raw.githubusercontent.com/addyosmani/web-quality-skills/main/skills/web-quality-audit/SKILL.md)
- Install: `npx skills add addyosmani/web-quality-skills` — [repo, read](https://github.com/addyosmani/web-quality-skills)
- Best evidence comes from Chrome DevTools MCP, which is optional; it falls back to Lighthouse — [repo, read](https://github.com/addyosmani/web-quality-skills)
- **Redundancy:** its `seo` and `accessibility` skills overlap the installed `seo-audit` and `accessibility-review` (though it uses WCAG 2.2 versus the plugin's 2.1). The speed skills are new.

**6. Modern Web Guidance (Google Chrome)** (newer entrant)
- 31.6k stars, Apache-2.0; page says it is maintained by the Chrome, Edge, Firefox and MDN teams with the community — [repo, read](https://github.com/GoogleChrome/modern-web-guidance). v1.0.5 on 14 Dec 2026, weekly releases — [commits, read](https://github.com/GoogleChrome/modern-web-guidance/commits/main)
- Looks up current browser best practice (layout, forms, animation, speed, accessibility) so Claude avoids outdated code — [SKILL.md, read](https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance/main/skills/modern-web-guidance/SKILL.md)
- Install: `npx modern-web-guidance@latest install` (Node 22+), or `/plugin marketplace add GoogleChrome/modern-web-guidance` then `/plugin install modern-web-guidance@googlechrome` — [README, read](https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance/main/README.md)
- Drawbacks: its description says "MANDATORY: Execute FIRST for all HTML/CSS", so it will trigger on nearly all web work. Sends anonymous usage data to Google unless switched off — [README, read](https://raw.githubusercontent.com/GoogleChrome/modern-web-guidance/main/README.md)

**Screenshot / browser checking**
- `microsoft/playwright-cli`: 16.2k stars, Apache-2.0, Node 20+. Install: `npm install -g @playwright/cli@latest`, then `playwright-cli install --skills=claude` — [repo, read](https://github.com/microsoft/playwright-cli). v0.1.27, 17 Dec — [releases, read](https://github.com/microsoft/playwright-cli/releases)
- `vercel-labs/agent-browser`: 56.8k stars, Apache-2.0. Install: `npm install -g agent-browser`, `agent-browser install`, `npx skills add vercel-labs/agent-browser` — [repo, read](https://github.com/vercel-labs/agent-browser). v0.45.1, 15 Dec — [releases, read](https://github.com/vercel-labs/agent-browser/releases). Its skill file is a stub that loads instructions from the tool, and tells Claude to prefer it over any built-in browser tools — [SKILL.md, read](https://raw.githubusercontent.com/vercel-labs/agent-browser/main/skills/agent-browser/SKILL.md)
- Anthropic `webapp-testing`: Python Playwright scripts, aimed at functional testing — [SKILL.md, read](https://raw.githubusercontent.com/anthropics/skills/main/skills/webapp-testing/SKILL.md). Repo 212.1k stars (all skills together); the README says skills are "for demonstration and educational purposes only" — [repo, read](https://github.com/anthropics/skills). Skill folder last touched 20 Apr 2026 — [commits, read](https://github.com/anthropics/skills/commits/main/skills/webapp-testing)
- Claude Code already bundles `/run` and `/verify`, which launch the app to confirm changes — [Claude Code docs, read](https://code.claude.com/docs/en/skills)
- This cloud session already has Playwright and Chrome installed (checked locally: `/opt/node22/bin/playwright`, `/usr/bin/google-chrome`).

### Inferences
- Minimal set for an empty repo: keep `frontend-design`; add the three marketing skills; add Impeccable as reviewer. Defer 3-6 until there is a page and a framework.
- A dedicated screenshot skill is optional here: tools exist, and simply asking Claude to screenshot desktop and phone widths should do. If one is wanted on the user's own computer, Playwright CLI has the narrower, less assertive skill.
- Choose 5 or 6, not both, and only when speed or browser issues matter.
- Star counts measure popularity, not quality. For shadcn, Anthropic and Vercel they cover a whole repo.

### Gaps
- No controlled test found showing any of these skills raises real conversion rates.
- skills.sh install counts could not be read, and are unreliable anyway (see security).
- Exact (unrounded) star counts are not shown on GitHub pages.

## What do Anthropic's docs and independent tests say about context cost, number of skills, conflicts and stacking?

### Takeaway
Anthropic gives no fixed number, but says too many skills hurt selection and that skills can conflict. Practitioners' tests are small, and generally support one lead visual-style skill plus helpers with different jobs. This user already has about 100 skills available, so pruning matters as much as choosing.

### Cited Findings
**Anthropic (docs undated; read 25 Dec 2026)**
- Each installed skill costs about 100 tokens up front; its body (under 5k tokens) loads only when used — [Agent Skills overview, read](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview)
- In Claude Code, the skill list is limited to 1% of the model's context window. Over that, descriptions are dropped, least-used skills first, "which removes the keywords Claude needs to match your request" — [Claude Code skills docs, read](https://code.claude.com/docs/en/skills)
- Once loaded, a skill's text stays in the conversation, "so every line is a recurring token cost". After compaction, only the first 5,000 tokens of each are kept, within a shared 25,000 — [Claude Code skills docs, read](https://code.claude.com/docs/en/skills)
- "Limit the number of Skills loaded simultaneously to maintain reliable recall accuracy"; with too many, Claude "might fail to select the right Skill or miss relevant ones entirely". "Stop adding when performance degrades" — [Skills for enterprise, read](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- "Skills can degrade agent performance if they trigger incorrectly, conflict with other Skills, or provide poor instructions." For conflicts: "Consolidate overlapping Skills or narrow descriptions" — [Skills for enterprise, read](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- `/skill-doctor` shows cost and use of each skill. Marketplace-plugin skills are managed through `/plugin`; others can be hidden with `skillOverrides` — [Claude Code skills docs, read](https://code.claude.com/docs/en/skills)
- Same-named plugin skills do not overwrite others (they are prefixed), so duplicates load side by side — [Claude Code skills docs, read](https://code.claude.com/docs/en/skills)

**Independent evidence**
- SkillsBench (arXiv 2602.12670, Feb 2026, v3 March 2026): focused skills with 2-3 modules beat comprehensive documentation. A survey citing it gives +18.6 points for 2-3 and +5.9 for 4 or more, and notes this rests on a single benchmark — [SkillsBench, search extract](https://arxiv.org/abs/2602.12670); [survey, search extract](https://arxiv.org/pdf/2602.20867). It is a general benchmark, not website design.
- One developer with 160 skills installed found only about 20 kept descriptions, and Claude found none of three skills that had lost theirs — [DEV post, search extract](https://dev.to/rulestack/with-160-skills-installed-claude-code-kept-20-descriptions-and-the-model-found-0-of-3-skills-that-10j2)
- Claimed safe limits conflict (under 10, versus 25-30), and are self-reported — [seoagent.com, search extract](https://seoagent.com/blog/claude-skills-token-cost); [agentengineermaster.com, search extract](https://agentengineermaster.com/skills/at-what-skill-count-does-claude-s-performance-actually-degrade)
- 21st.dev (Dec 2026; sells UI components): choose one of Frontend Design, Impeccable, Taste Skill or UI UX Pro Max per project and leave the others out; add narrow skills by job — [21st.dev, search extract](https://21st.dev/blog/best-claude-code-skills-for-design)
- Skillselion: loading several taste skills together is a pitfall because they give conflicting directions — [Skillselion, search extract](https://skillselion.com/guides/design-taste-skill-claude-code)
- Counter-view: one comparison says many developers run both Frontend Design and Impeccable (source page not identified in the extract). Several guides split the work: `frontend-design` for new pages, Impeccable for audit and polish — [Paralect, search extract](https://www.paralect.com/skills/top-design-skills); [cinematicskill, search extract](https://cinematicskill.com/blog/claude-design-skills-compared/)
- A design-skill comparison tool runs skills separately and "never picks two skills that overlap" — [taste-test, read](https://github.com/dylantarre/taste-test) (25 stars; catalogue reviewed 21 Dec 2026)
- SkillGild's four-skill test: skills "change direction more than quality" — [SkillGild, search extract](https://skillgild.dev/learn/claude-code-frontend-design-skills)

**Direct contradictions I found by reading the files**
- Capitals: Vercel guidelines want Title Case headings and buttons; `frontend-design` wants sentence case.
- Cards and components: shadcn says use built-in `Card` and variants before custom styles; `frontend-design` lists identical rounded cards as an AI tell.
- Brief files: marketing skills use `.agents/product-marketing.md`; Impeccable uses `PRODUCT.md`. These are two versions of the same brief that can drift apart.

**The user's current load**
- This session lists roughly 100 skills from plugins and connectors (small-business, engineering, video, etc.), and its list already shows shortened descriptions. (Observed locally.)

### Inferences
- Workable rule: **one lead style skill + one copy/conversion set + one reviewer + at most one framework skill**, roughly 3-5 additions. This is my synthesis, not a published limit.
- Combinations that should work, by stage:
  - Plan: `product-marketing`, then `copywriting`
  - Build: `frontend-design` (plus `shadcn` if React)
  - Review: Impeccable `critique`/`audit`/`polish`, then `cro`
  - Pre-launch: `web-design-guidelines` or `web-quality-audit`
- `frontend-design` + Impeccable is reasonable because Impeccable descends from it, if used at different stages. Avoid two or more of Impeccable, Taste Skill, UI UX Pro Max as style leads at once.
- Name the skill explicitly (for example `/impeccable critique the homepage`) instead of relying on automatic selection, given the crowded list.
- Settle conflicts in a short written rule: "DESIGN.md and my brief win over any skill."
- Turning off unrelated plugins for this project would likely help more than adding a sixth design skill.

### Gaps
- No test found that measured the same design brief with one skill versus several stacked. The advice against stacking is reasoned opinion, plus general skill-count evidence.
- No Anthropic statement found about combining `frontend-design` with any third-party skill.

## What are the documented security risks, and how should a non-expert vet a skill?

### Takeaway
The risk is current. This month, attackers put roughly 9,000-10,000 fake skills on skills.sh under familiar names, and faked popularity. "Pass" badges and leaderboard rank are not proof of safety. Install only by exact owner/repo reached from the publisher's own page.

### Cited Findings
- **LeaderboardCoup, December 2026.** JFrog counted about 10,000 malicious skills and StepSecurity about 9,100. Each told the agent to run a bundled script that installed a Windows password and wallet stealer — [StepSecurity, search extract](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer); [Snyk, search extract](https://snyk.io/blog/leaderboardcoup-skills-sh-malicious-agent-skills/); [TechCoffeeHouse on JFrog, 22 Dec 2026, search extract](https://techcoffeehouse.com/2026/12/22/malicious-ai-agent-skills-skills-sh-jfrog/). Totals differ by source and counting method.
- Fakes were hosted on surge.sh sites and in 488 new GitHub repos ending in `-kit`. skills.sh rankings can be faked because install reports need no proof of a real install — [StepSecurity, search extract](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer)
- Vercel's bulletin (21 Dec 2026) says to check the source URL in your install command; the name (it cites `vercel-react-best-practices`) or a repo suffix alone does not identify a fake. Vercel removed surge.sh listings and was still investigating GitHub-hosted ones. Removal from the site does not remove a skill from your computer — [Vercel bulletin, search extract](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
- **Stale audits.** A skill called `3d-web-experience`, at No. 1 on the Hot list, still showed three passing audits nearly five hours after malware was added. A change on GitHub does not directly trigger a new audit — [VentureBeat, Dec 2026, search extract](https://venturebeat.com/security/vercel-still-showed-three-passing-security-audits-for-an-ai-agent-skill-nearly-five-hours-after-malware-was-added); [Dataconomy, 24 Dec 2026, search extract](https://dataconomy.com/2026/12/24/vercel-audits-stayed-green-after-malware-hit-ai-agent-skill/)
- skills.sh shows audits from Gen, Socket and Snyk — [Vercel changelog, search extract](https://vercel.com/changelog/automated-security-audits-now-available-for-skills-sh). Vercel admitted that malicious skills with audits were often not flagged (VentureBeat extract above).
- **Earlier baseline.** Snyk's ToxicSkills (5 Feb 2026) scanned 3,984 skills: 1,467 had some security flaw, 534 critical, 76 confirmed malicious — [Snyk, search extract](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/). Snyk sells scanning tools.
- Anthropic: "Use Skills only from trusted sources: those you created yourself or obtained from Anthropic", and treat it "like installing software" — [overview, read](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview). In Claude Code, skills have the same network access as any program on the computer (same page).
- Anthropic's checklist: read every file; look for scripts, web fetches, instructions to ignore safety rules or hide actions, credentials, and access outside the skill folder; pin versions; treat each update as new — [Skills for enterprise, read](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- A skill can pre-approve tools for itself, so check `allowed-tools`. `"disableSkillShellExecution": true` stops skills running commands as they load — [Claude Code skills docs, read](https://code.claude.com/docs/en/skills)
- The skills CLI installs into the current project by default and records the exact commit in `skills-lock.json`; `skills update` moves to newer code — [vercel-labs/skills, read](https://github.com/vercel-labs/skills)

**Risk profile of the shortlist (main SKILL.md files read, not a full audit)**

| Skill | What it can run | Relative risk |
|---|---|---|
| marketingskills (3 skills) | No install or download commands in the three SKILL.md files | Lowest |
| web-design-guidelines | Text; rules pinned. `curl` only in maintainer update steps | Lowest |
| web-quality-skills | A 113-line script that scans local files; a pattern search found no downloads or deletions | Low |
| shadcn | Runs latest npm package on load; commands pre-approved | Medium; reputable publisher |
| modern-web-guidance | Runs an npm tool; telemetry on by default | Medium; reputable publisher |
| impeccable | Binary engine plus a hook on file edits | Medium-high access; well-known author |

### Inferences
- **Vetting steps for a non-expert:**
  1. Start from the publisher's own site or GitHub page, never a leaderboard or a search result.
  2. Match the owner name letter by letter. Refuse any web-address source such as surge.sh, and brand-new `-kit` repos.
  3. Check age, history and recent commits, not just stars.
  4. Ask Claude to read all the files *without installing* and list every command, download and web address.
  5. Stop if a skill wants to run a script straight after installing.
  6. Install only the named skills, into the project, and commit the lock file.
  7. Do not auto-update; re-check before updating.
- Installing in this cloud session keeps the skill away from passwords on the user's own computer, though connected accounts could still be reachable.

### Gaps
- I found no report that any shortlisted repo was compromised, but I could not open skills.sh audits or the full vendor reports, so this is not a clean bill of health.
- I did not read every file in each repo.

## What makes the biggest difference to AI-built website quality besides skills?

### Takeaway
The most consistent advice is to give Claude a real visual reference and real content, record decisions in a brief/DESIGN.md, and iterate on screenshots. Evidence is practitioner opinion and small tests, but Anthropic's docs support the screenshot step.

### Cited Findings
- **Reference images.** Velox Themes tested several skills (its own posts say 7 or 8) on one real site: the reference mattered more than the skill; no design skill fixed the AI look without one — [Velox Themes, 2026, search extract](https://veloxthemes.com/blog/claude-code-skills-web-design). Conflict of interest: it sells the design library it recommends.
- Another guide also calls a reference the biggest single fix; others advise 2-3 (or 3-5) sites you like, adapting structure rather than copying — [Velox guide](https://veloxthemes.com/blog/how-to-vibe-code-a-website), [designcode.io](https://designcode.io/articles/avoid-ai-slop-vibe-coded-landing-pages), [claudefluent](https://www.claudefluent.com/guides/claude-code-landing-page) (all search extracts, attribution of individual tips between them uncertain)
- **Real content and images.** Generic copy and stock imagery give a site away; write the headline yourself and use real screenshots of the product — [guides, search extract](https://www.regards.design/blog/make-website-look-less-vibe-coded). `frontend-design` also says to "build with the brief's real content and subject matter throughout" — [frontend-design SKILL.md, read](https://raw.githubusercontent.com/anthropics/skills/main/skills/frontend-design/SKILL.md)
- **Brief / DESIGN.md.** One guide suggests turning a screenshot of a site you like into a design.md, pointing CLAUDE.md at it, and writing checkable rules ("buttons are pill-shaped with a hard black shadow", not "generous padding"). It warns to expect drift and to audit against it — [likely source, search extract; exact page not confirmed](https://robotsonpayroll.substack.com/p/how-to-avoid-that-vibe-coded-look)
- shadcn's skill and Impeccable now both work with a `DESIGN.md` — [shadcn, read](https://raw.githubusercontent.com/shadcn-ui/ui/main/skills/shadcn/design-system.md); [Impeccable, read](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)
- **Screenshot iteration.** Anthropic lists "a browser screenshot next to the mockup" as a check to give Claude, and says to ask for evidence such as the screenshot — [Claude Code best practices, read](https://code.claude.com/docs/en/best-practices). `frontend-design` tells Claude to take screenshots to critique its own work (installed file, read).
- One landing-page guide has Claude capture desktop and mobile screenshots, critique against the brief and revise; the first pass is expected to be generic — [claudefluent, search extract](https://www.claudefluent.com/guides/claude-code-landing-page)
- Long pages should be captured in slices because one scaled-down full-page image becomes unreadable — [swanbase, search extract](https://swanbase.co/en/blog/audit-saas-landing-page-claude-code/)
- **Why sites look alike.** Anthropic (12 Nov 2025): safe choices "dominate web training data", so without guidance models default to them — [Claude blog, read](https://claude.com/blog/improving-frontend-design-through-skills)
- An analysis of about 1,590 Show HN sites found 22% showed 4 or more of 16 AI-design patterns — [Adrian Krebs, search extract](https://adriankrebs.ch/blog/design-slop/). Secondary reports give different figures, and scoring was AI-assisted.

### Inferences
- Order of effort for this user: (1) one-page brief: who it is for, the single action wanted, proof; (2) 2-3 reference sites with a note on what they like; (3) real photos, logo, testimonials; (4) build one section or page; (5) compare desktop and phone screenshots; (6) then run the reviewer skills.
- Without the business details, no skill can supply the most valuable inputs. `product-marketing` or Impeccable `init` is a guided way to collect them.
- Framework can wait. Plain HTML or Astro suits a brochure site and works with everything here except `shadcn` and `react-best-practices`.

### Gaps
- No Reddit or Hacker News comments could be read directly, so "experienced users" here means bloggers, some selling related products.
- No quantified evidence found on real photos versus stock or AI images specifically for AI-built sites.
