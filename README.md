<p align="center">
  <img src="assets/banner.svg" alt="Rivetrail — from business friction to a stack you can own" width="100%" />
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square" alt="MIT license"></a>
  <a href="skills/rivetrail/SKILL.md"><img src="https://img.shields.io/badge/format-Agent%20Skill-22d3ee?style=flat-square" alt="Agent Skill"></a>
  <a href="#install"><img src="https://img.shields.io/badge/focus-self--hosting-38bdf8?style=flat-square" alt="Self-hosting focus"></a>
</p>

<h1 align="center">Rivetrail</h1>
<h3 align="center">Your business has a bottleneck. Start there.</h3>
<p align="center">Rivetrail is an open agent skill for turning messy, manual work into a clear plan for software and automation you can run yourself.</p>

<p align="center"><a href="#start-with-a-problem"><strong>See it in action</strong></a> &nbsp; • &nbsp; <a href="#install">Install</a> &nbsp; • &nbsp; <a href="#what-you-get">What you get</a></p>

---

## Start with a problem

> “We run a small hotel. Booking enquiries arrive on WhatsApp, staff copy them into a spreadsheet, and follow-ups get missed. What could we improve and host ourselves?”

Rivetrail guides your agent through the business context, possible approaches, the human decisions that should stay in the loop, and the practical realities of running a solution. Depending on your request and available tools, the outcome can be an idea shortlist, a comparison, a deployment plan, or an implementation.

```mermaid
flowchart LR
    A[Business need] --> B[Discover]
    B --> C[Compare options]
    C --> D[Design solution]
    D --> E[Build and test]
    E --> F[Operate and improve]
```

## What you get

| Starting point | Rivetrail helps you produce |
| :--- | :--- |
| “We waste time on this task.” | A prioritized set of opportunities and assumptions to validate. |
| “Which tool fits us?” | A comparison covering license, hosting, costs, support, and maintenance. |
| “We want to host it ourselves.” | An architecture and operating plan covering access, updates, backups, and recovery. |
| “Let's build it.” | Implementation and test guidance suited to the tools and permissions available. |

### More prompts to try

```text
We track leads in spreadsheets and miss follow-ups. Suggest three improvements,
including a self-hosted option and the work needed to maintain it.
```

```text
We have a VPS. Compare approaches for a small support inbox, including costs,
licensing, data ownership, and a staged deployment plan.
```

## Install

Clone this repository:

```bash
git clone https://github.com/Ryuki0x1/rivetrail.git
```

Copy the complete `skills/rivetrail` folder into the project skill directory supported by your agent:

| Agent | Project skill directory |
| :--- | :--- |
| Codex | `.agents/skills/rivetrail/` |
| Claude Code | `.claude/skills/rivetrail/` |

Start a new agent session and ask it to use **Rivetrail**. Agent installation and discovery can change; consult your agent's current documentation.

## Inside the repo

```text
skills/rivetrail/
├── SKILL.md                    # Discovery, decisions and delivery
└── references/self-hosting.md  # Deployment and operations guidance
```

## What this is

Rivetrail is an **instruction-based skill**. It helps a compatible AI agent reason through a project; it is not a hosting provider, a prebuilt automation, or a guarantee of production readiness. Live integrations and deployment require appropriate tools, access, authorization, and testing. Self-hosting also has ongoing costs and maintenance responsibilities.

## License

[MIT](LICENSE) · Built for people who want to understand and own more of their stack.

<p align="center"><a href="#rivetrail"><img src="assets/footer.svg" alt="Rivetrail — back to the top" width="100%" /></a></p>
