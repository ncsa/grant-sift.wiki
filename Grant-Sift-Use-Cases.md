There are two ways to use Grant Sift. Both read the same catalogue of open funding calls.

- **The dashboard** is the web page. Its AI features (Idea match, Ask about this call) run on **Lumen**, NCSA's own AI service.
- **Claude through MCP** connects Grant Sift to your own assistant: Claude Code or Claude Desktop, and later ChatGPT. Your assistant searches and reads the calls and does the thinking on **your own plan**. Setup: [Grant Sift in Claude](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-in-Claude:-setup).

In short: **the dashboard finds the calls that fit, and Claude helps you act on them.**

## At a glance

| | Dashboard | Claude through MCP |
|---|---|---|
| **Best at** | Reading the whole catalogue and finding what fits | Going deep on a few calls: comparing, deciding, drafting |
| **Setup** | None. Open the page and sign in | Add the connector once and sign in ([setup](https://github.com/ncsa/grant-sift/wiki/Grant-Sift-in-Claude:-setup)) |
| **Who pays** | NCSA's shared Lumen allowance, almost nothing per use | Your own Claude or ChatGPT plan |
| **Where your idea goes** | Stays at NCSA and is never stored | To your AI provider (Anthropic or OpenAI), because you typed it there |
| **AI model** | A mid-size open model (gemma, 31B) | A frontier model: stronger reasoning and writing |
| **Speed** | About 1.5 minutes per Idea match, on shared GPUs | Depends on the conversation; you can keep asking |
| **Answers** | Same for everyone with the same idea | Depends on how you ask |
| **Idea match** | Yes: reads every open call | Not yet ([#75](https://github.com/ncsa/grant-sift/issues/75)). Today it searches by keyword |

## Scenarios

**1. "I have a one-page summary of a project idea. Which open calls fit it?"**
→ **Dashboard, Idea match.** Upload the file or paste the idea. It reads all ~1,000 open calls, ranks the ones that fit, and recommends one to go for. It's free to you and the idea stays at NCSA.

**2. "Idea match picked two calls. Which one should I write for, and who should I talk to?"**
→ **Claude.** Ask it to compare the two calls and draft an introduction to the closest contact (`get_intro_brief`). This is reasoning and writing about a few calls, which a frontier model does best.

**3. "My idea is unpublished and sensitive."**
→ **Dashboard.** Lumen runs at NCSA and Grant Sift stores nothing about the idea. In Claude, the idea goes to Anthropic under your plan's terms.

**4. "Any NSF calls on scientific workflows closing before March?"**
→ **Either one.** It's a filtered search, not a match. Use the dashboard filters, or ask Claude, which runs the same search. It costs little either way.

**5. "I'm writing in Claude and want matches without switching windows."**
→ **Claude, once [#75](https://github.com/ncsa/grant-sift/issues/75) ships.** By default it scans titles first (about 40k tokens of your plan). A full scan matching the dashboard's coverage is about 100k tokens, and Claude will ask before running one. Until then, run Idea match on the dashboard and bring the results into Claude.

**6. "Which calls suit our group in general, with no particular idea?"**
→ **Dashboard**, sorted by relevance score, or the weekly digest. This isn't Idea match: every call is already scored for research software fit.

## Why the dashboard can afford to read everything

One full Idea match reads about 100k tokens, roughly a 250-page book.

- **On Lumen that costs almost nothing.** NCSA already runs the GPUs, the model is mid-size, and the catalogue part of the request is cached and shared by every user.
- **On a $20/month Claude or ChatGPT plan it's a big share of your usage.** About 20–50 ordinary messages' worth, and every follow-up in the same chat reads it again.

That's why the dashboard does the wide search and Claude does the deep work.

The tradeoff runs the other way for speed and quality. The shared GPUs mean waiting in line, and the mid-size model is good but not the best. Claude is quicker to answer and better at judgment and writing.

## Decision guide

```
Do you have an idea and need calls that fit it?
├── yes → Dashboard, Idea match
│         └── then for comparing, deciding or drafting → Claude
└── no
    ├── a filtered search (funder, deadline, topic) → either one
    ├── one call: explain it, who to contact, draft an email → Claude
    └── what suits our group in general → Dashboard, or the weekly digest
```
