# Install four skills, then plan first

**Install four small skills now: Emil Kowalski's `emil-design-eng` for how the site feels, and Corey Haines's `product-marketing`, `copywriting` and `cro` for what it says and whether visitors act.** Keep the `frontend-design` skill you already have as your only "look" skill. Before building, have Claude write a one-page design plan called DESIGN.md. In the largest test we found, that step did more for the look than any skill, and most design skills did no better than Claude with nothing installed ([Slop Bench](https://github.com/dailydotdev/slop-bench)). Skip the two most-starred design skills, UI UX Pro Max and Taste Skill, and treat Impeccable as an optional later experiment. Install only from the exact addresses below, because thousands of fake skills appeared on the skills.sh directory this month. One correction to your current setup: **HyperFrames makes videos, not websites**. It is useful for a promo clip, but it will not improve your pages.

*Checked 25 December 2026. Nothing was installed or run. "Summary only" means we could read a search summary but not the page itself, so treat it as weaker evidence. Commands follow the publishers' documented format but are untested here.*

## What to install now, add later and skip

| When | Skill and exact source | What it does for you |
|---|---|---|
| **Now** | `emil-design-eng` from `emilkowalski/skills` | Button feedback, hover states, smooth and restrained animation |
| **Now** | `product-marketing`, `copywriting`, `cro` from `coreyhaines31/marketingskills` | Writes a business brief, writes page copy, then reviews whether the page persuades |
| **Later:** first page exists | `web-design-guidelines` from `vercel-labs/agent-skills` | Checks the code for usability and accessibility mistakes |
| **Later:** only if you choose React and Tailwind | `shadcn` from `shadcn-ui/ui` | Uses ready-made components correctly |
| **Later:** only if you want scroll effects | `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger` from `greensock/gsap-skills` | Scroll-driven animation |
| **Later:** before launch | `web-quality-audit` from `addyosmani/web-quality-skills` | Speed and quality check |
| **Optional:** page still looks bland | `impeccable` from `pbakaus/impeccable` | Critique and polish commands (see below) |
| **Skip** | UI UX Pro Max, Taste Skill, Hallmark, unslop | Same job as `frontend-design`; no clear gain |
| **Skip** | The other 21 Emil skills and other motion packs | Extra clutter, and some give conflicting advice |

Run these from your project folder:

```
npx skills add emilkowalski/skills --skill emil-design-eng -a claude-code
npx skills add coreyhaines31/marketingskills --skill product-marketing copywriting cro -a claude-code
```

Once a first page exists:

```
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code
```

These install into the project by default ([skills installer](https://github.com/vercel-labs/skills)). That suits you, because skills saved only in your computer's personal folder do not load in cloud sessions ([Claude Code docs](https://code.claude.com/docs/en/skills)). The later `shadcn`, GSAP and `web-quality-audit` installs use the same pattern with the names in the table.

## Why these four earn a place

**Emil's skill covers "feel".** It decides whether something should animate at all, keeps most movement under about 300 milliseconds and respects visitors who turn motion off ([skill file](https://raw.githubusercontent.com/emilkowalski/skills/main/skills/emil-design-eng/SKILL.md)). It works with plain web pages. Two small blog tests found it added useful polish, and one noted that the overall look stayed the same ([Paralect](https://www.paralect.com/skills/top-design-skills), [AgentCraft](https://agentcraft.dev/en/blog/impeccable-emil-web-design-guidelines-2026-11/); summary only).

**The marketing trio covers "appealing".** `product-marketing` records who you serve and why they should choose you, and the other two read that brief first. `copywriting` refuses to invent customers or statistics ([skill file](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/copywriting/SKILL.md)). `cro` (conversion rate optimisation) checks the headline, main button, trust signals and friction ([skill file](https://raw.githubusercontent.com/coreyhaines31/marketingskills/main/skills/cro/SKILL.md)). `copywriting` partly overlaps your `content-creation` and `ux-copy`; nothing you have directly replaces `cro`. We found no controlled proof that any of these skills raises sales.

**More is not better.** Claude Code reserves only about 1% of its working memory for the skill list and drops descriptions when it overflows, so skills can be missed ([docs](https://code.claude.com/docs/en/skills)). Your session already lists roughly 100 skills. Turn off plugins this project does not need through `/plugin`, and ask for skills by name.

## Planning beat popularity in the biggest test

Slop Bench built 25 pages per setup on Claude Opus 5.6 and counted 14 signs of an "AI-made" look. **Lower is better.**

| Setup | Score | Cost for 25 pages | GitHub stars |
|---|---:|---:|---:|
| Write a DESIGN.md first | **4.8** | $31 | 30.2k |
| One-line instruction (below) | 7.6 | $20 | n/a |
| Emil Kowalski's skills | 9.0 | $31 | 68.0k |
| Nothing installed | 9.3 | $24 | n/a |
| `frontend-design` | 9.6 | $28 | 212.1k (whole collection) |
| Impeccable | 9.6 | $84 | 130.7k |
| Taste Skill | 11.0 | $36 | 133k |
| UI UX Pro Max | 11.3 | $30 | 170.7k |

Scores and costs come from [Slop Bench](https://github.com/dailydotdev/slop-bench). Our recalculation from its [page data](https://raw.githubusercontent.com/dailydotdev/slop-bench/main/reports/opus56-1/pages.csv) found that, of the setups shown, **only DESIGN.md was clearly better than nothing installed**; the other gaps could be chance.

Three limits matter. The test counts clichés, not beauty, and no people voted. DESIGN.md barely helped on the older Opus 5.5 (11.6 against 12.5). On landing pages alone, its Opus 5.6 lead was small (12.6 against 14.0, from five pages each). It is still a cheap step, and the file keeps later pages consistent.

### Why Impeccable is not in the "now" list

The sources disagree. Small blog tests praised its distinctive look ([Velox](https://veloxthemes.com/blog/impeccable-vs-taste-skill), [AgentCraft](https://agentcraft.dev/en/blog/impeccable-emil-web-design-guidelines-2026-11/); summary only). Slop Bench scored it level with `frontend-design` at three times the cost. Both can be true: a page can be distinctive and still contain clichés.

It also needs more trust. It runs its own program on your machine and offers a "hook", an automatic check after each interface edit. The hook is optional at install, but once added it **runs outside Claude's normal approval step** ([README](https://raw.githubusercontent.com/pbakaus/impeccable/main/README.md)). The author recommends accepting it; as a beginner, decline it.

Our verdict is to try Impeccable only if a finished page still looks bland. Its author says it is strongest on interfaces that already exist. Run `npx impeccable install`, then use only its `critique` and `polish` commands so it does not compete with `frontend-design`.

## Start with your brief, not the code

Your own material matters most: two or three websites you like and why, real photos, your logo, true customer quotes, and the one action you want visitors to take. Several practitioner guides rank a visual reference above the choice of skill, although some of them sell design products ([Velox](https://veloxthemes.com/blog/claude-code-skills-web-design); summary only).

After installing, paste this first:

> Use product-marketing to interview me and write our brief. Then run `npx @google/design.md spec`, and write a DESIGN.md for this site from the brief and my reference sites. Check it with `npx @google/design.md lint DESIGN.md` and fix any problems. Do not build yet.

This runs a small Google tool and mirrors the tested method. Do not copy a famous brand's DESIGN.md: that scored worse than nothing installed (12.4). Next, ask Claude to add these rules to the project's CLAUDE.md file:

> DESIGN.md and our brief override any skill. Use sentence case for headings and buttons. Never invent testimonials, logos or statistics. Avoid unnecessary secondary labels and descriptions. Let the layout do the explaining.

The last two sentences are the one-line instruction from the test. The sentence-case rule settles a real conflict, because Vercel's checker asks for Title Case and `frontend-design` does not. Nobody has tested this exact combination.

Then build one page with `frontend-design`, and polish it with `emil-design-eng`. Have Claude compare desktop and phone screenshots against DESIGN.md. Finish with `cro` and your existing `design-critique` and `accessibility-review`. You can postpone choosing a framework; only `shadcn` depends on it.

## Fake skills make the exact address essential

**This month attackers put roughly 9,000 to 10,000 fake skills on skills.sh.** They led to a program that steals Windows passwords and crypto wallets ([StepSecurity](https://www.stepsecurity.io/blog/fake-ai-agent-skills-topped-skills-sh-and-dropped-a-windows-infostealer); summary only). `frontend-design` was one of the copied names ([JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/); summary only). Rankings were faked, and one skill still showed passing security checks nearly five hours after malware was added ([VentureBeat](https://venturebeat.com/security/vercel-still-showed-three-passing-security-audits-for-an-ai-agent-skill-nearly-five-hours-after-malware-was-added); summary only). Reports conflict on whether the campaign is over.

Never install by searching for a name. Match the owner and repository letter by letter, and refuse `surge.sh` addresses and unfamiliar repositories ending in `-kit`. Before each install, ask Claude: "Read every file in this skill without installing it, and list any scripts, downloads, web addresses or hooks." Stop if a skill wants to run something immediately after installing.

Afterwards, check that the `source` entries in `skills-lock.json` match the addresses above. Do not run updates automatically, because new code needs a fresh check. Delisting a fake skill does not remove it from a computer that already has it ([Vercel](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh); summary only).

The main files of the four "now" skills contain written guidance, with no install or download commands. We did not audit every file in those repositories, and we could not open their skills.sh security results. We found no report that any recommended repository was compromised.

## Conclusion

Skills now matter less than they did: on the newest model tested, most design skills added cost without a measurable gain. What a skill cannot supply is your taste, your proof and your customer. So the useful next step is not a fifth skill. It is telling Claude what the business does and which two or three sites you admire.

Judge any later addition by one test: build the same page with and without it, and keep it only if you prefer the result.
