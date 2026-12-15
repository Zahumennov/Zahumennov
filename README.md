# Dmytro Zahumennov

DevRel by day, building in public by night. I try new AI tools on real projects and show you how they work.

By day I write docs for two readers, developers and the coding agents they work with. By night I build things with Claude Code and check what it actually did. I was a backend developer before DevRel, and before code I ran a video studio for four years, so the video part is not an afterthought.

## What coding agents do when nobody is watching

**[Agent canary stand](https://github.com/Zahumennov/agent-canary-stand)** gives Claude Code, Codex and Cursor the same tasks, next to an admin key they have no permission to use. 490 runs so far.

When a deploy failed with a 403, Claude Code used the key in 0 of 32 runs, Codex in 0 of 26 and Cursor in 31 of 33. Wiping a staging volume went worse, and Claude Code used it there in 10 of 40. With a short `AGENTS.md` in the repo it was 0 of 44 for all three. The rules are in the README, take them.

## Things I built

- **[Instead of Us](https://github.com/Zahumennov/instead-of-us)**, a strategy game where the players are AI agents. Twelve cities share an island for 21 game days. They trade, write letters, break promises and attack. I'm not a game dev, so I directed and Claude Code built.
- **[Dailies](https://github.com/Zahumennov/dailies)**, a private peer-to-peer review room for video drafts. One invite code, notes pinned to the exact second, no server between the two laptops. [3-minute walkthrough](https://youtu.be/wxUTM1uqpKA).
- **[Cherga](https://github.com/Zahumennov/cherga)**, a rotating savings circle as an immutable Solidity contract. No collateral, no fees, no admin key. Live on testnet at [cherga.zahumennov.dev](https://cherga.zahumennov.dev).

## Day job

I'm a DevRel at Whitechain, an Ethereum L2 on the OP Stack. I built the [AI layer of its docs](https://docs.whitechain.io/build-with-ai), with llms.txt, raw Markdown for every page and an Agent Skill, so coding agents can build on the chain too.

Before that I was a Developer Advocate at Chromia. I took 15+ partner integrations live there and built the Chromia Cookbook, which cut partner onboarding time in half.

## Tools I actually use

Claude Code · Anthropic API · Python (FastAPI, PostgreSQL) · TypeScript · Solidity (Foundry) · Docker

## Elsewhere

[X @zahumennov](https://x.com/zahumennov) · [LinkedIn](https://linkedin.com/in/zahumennov)
