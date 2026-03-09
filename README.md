# Agent Intake Skill

A Claude Code skill that onboards any business owner in ~10 minutes. The agent researches their industry, asks smart questions tailored to their business model, and outputs a structured `business-profile.md` that any AI agent can use to quote, schedule, and operate on their behalf.

## Why

If you're building AI agents for other people, the first problem is always: "How does the agent know the business?" This skill solves that. Install it, run `/intake`, and the agent walks the business owner through a structured discovery session — adapted to their specific industry.

The output file becomes the agent's operating manual for that business.

## Install

Copy the skill into your Claude Code commands directory:

```bash
# From your project root
mkdir -p .claude/commands
curl -o .claude/commands/intake.md https://raw.githubusercontent.com/godswillmedia/agent-intake-skill/main/.claude/commands/intake.md
```

Or clone the repo:

```bash
git clone https://github.com/godswillmedia/agent-intake-skill.git
cp agent-intake-skill/.claude/commands/intake.md your-project/.claude/commands/
```

## Usage

In Claude Code, run:

```
/intake
```

The agent will:

1. **Discover** — Ask what the business does (2-3 questions)
2. **Research** — Silently research the industry to understand pricing models, standard policies, and competitive landscape
3. **Interview** — Ask 3-5 rounds of smart, industry-specific questions (not generic forms)
4. **Confirm** — Play back what it heard and check for corrections
5. **Generate** — Write `business-profile.md` with everything an agent needs to operate

## What It Captures

- Business overview (name, location, services, brand)
- Services & pricing (rates, tiers, packages)
- Equipment/tools/stack
- Policies (deposits, cancellation, revisions, rush fees, travel)
- Client fit (ideal client, boundaries, capacity, availability)
- Pricing rules for agents (how to quote on behalf of the business)
- Growth opportunities (upsells, recurring revenue, expansion ideas)

## What Makes It Different

- **Adaptive** — Questions change based on industry. A photographer gets asked about equipment tiers. A consultant gets asked about billing increments. A caterer gets asked about per-head pricing.
- **Research-backed** — The agent researches the industry before asking questions, so it knows what "normal" looks like and can spot gaps.
- **Agent-ready output** — The profile isn't just a document. It includes explicit pricing rules and decision-making guidelines so other agents can actually USE it.
- **Conversational** — Feels like a discovery call with a sharp business consultant, not a government form.

## Example Output

See [example-profile.md](./examples/example-profile.md) for a sample output from a media production company.

## Adapts To Any Business

Tested across:
- Media production & photography
- Consulting & coaching
- Home services (plumbing, electrical, HVAC)
- Restaurants & catering
- SaaS & tech services
- Legal & accounting
- Real estate services
- Fitness & wellness
- E-commerce & retail

The skill detects the business type and adapts its questions accordingly.

## Contributing

PRs welcome. If you run the intake for a business type and the questions miss something important, open an issue or submit a PR with the improvement.

## License

MIT — use it however you want.

---

Built by [God's Will Media](https://www.gdswillmedia.com)
