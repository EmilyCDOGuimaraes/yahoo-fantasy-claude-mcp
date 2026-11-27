# Yahoo Fantasy + Claude

I'm not a developer. I play in two fantasy hockey leagues on Yahoo and I'm getting ready for a baseball draft, and I was tired of sending Claude screenshots of my roster every day. So I set up a way for Claude to read my leagues directly.

The code isn't mine. It's Matt Spilchen's open-source [yahoo_fantasy_mcp](https://github.com/spilchen/yahoo_fantasy_mcp) (MIT licence), and everything in `yahoo_fantasy_mcp/` and `tests/` is his. What I did was choose it, get it running on my Mac, connect it to Claude Desktop, and work out how to use it week to week.

## What I set up

- One connection per league (two NHL, one MLB), all running from the same Python environment on my laptop.
- Yahoo login that renews itself. Yahoo's access expires every hour, and I checked that it refreshes on its own.
- Read-only on purpose. Claude can look at rosters, free agents and matchups, but it can't add, drop or change a lineup. I make every move myself.
- My login file stays on my computer and isn't in this repo.

## The main decision

There was a faster option: a hosted connector that would have worked straight away. I chose to build and run it locally on my Mac instead, and to request Yahoo's developer approval at the same time rather than wait for it.

Why:

- **I wanted to understand how it works,** not just use something someone else runs.
- **My Yahoo login stays on my own computer,** and I decide what the tool can and can't do (read-only).
- **I didn't want to take the shortcut.** The easy route would have worked, but I wouldn't have learned anything from it.

The trade-off was time. I'm still waiting on Yahoo's approval, but everything else was built and tested while I waited, so nothing sat idle.

## What went wrong

The first projects I tried only really worked for football, so I switched to this one because it handles hockey and baseball.

Then Yahoo blocked new developer apps with a 403 error. I asked Yahoo's developer support for single-user access and set up everything else while I waited. As of late November 2026 I'm still waiting. Yahoo says approval takes one to two weeks.

## How I use it

The two prompts I use most are in [docs/03-prompt-playbook.md](docs/03-prompt-playbook.md). The most useful lesson came from the season itself: I was losing weeks because I didn't have enough goalie starts, not because my players were bad. So now that's the first thing I check.

## If I did it again

I'd check that the API was open to me before building anything, and make sure everything on my Mac was up to date first. Otherwise the setup went smoothly. I'll know more once Yahoo approves access and I can use it for real.

More detail: [how I planned it](docs/01-project-brief.md) and [problems and fixes](docs/02-raid-log.md).
