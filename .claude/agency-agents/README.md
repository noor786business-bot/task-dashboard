# The Agency: Claude Code subagents

The 283 agent files in `.claude/agents/` come from
[msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents)
(commit `8ae6164`), MIT licensed (see `LICENSE` here).

They were installed with the upstream script:

```bash
./scripts/install.sh --tool claude-code --path <repo>/.claude/agents
```

Because they live in this repo, Claude Code loads them automatically for anyone
working in it. Run `/agents` to list them, or ask for one by name, for example
"Use the sales-outbound-strategist agent to draft a prospecting plan."

Agents most relevant to frozen-food / FMCG distribution in the UAE:

| Need | Agents |
| --- | --- |
| Prospecting and outreach | sales-outbound-strategist, sales-outreach, sales-offer-lead-gen-strategist |
| Closing deals | sales-discovery-coach, sales-deal-strategist, sales-proposal-strategist, sales-coach |
| Key accounts | sales-account-strategist, sales-pipeline-analyst |
| Purchasing and supply | supply-chain-strategist |
| Pricing and margin | specialized-pricing-analyst |

To update, re-clone upstream and re-run the install command above.
