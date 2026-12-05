# /reddit-reader

A Claude Code skill that reads Reddit for you through your own logged-in Safari on macOS. It searches inside subreddits, reads whole threads with all the nested replies, and gives you a summary with the source of each point.

It runs in the background with AppleScript: no clicks, no key presses, Safari never comes to the front. You keep working while it reads.

![Reddit's "You've been blocked by network security" page](cover.png)

## Why I made it

Reddit is full of useful info, but reading thread after thread myself takes way too long. And browser extensions like Claude in Chrome can't open Reddit.

So I tried a lot of ways to have AI read it for me:

- Web search and fetch: Reddit blocks them
- Official API: needs an approved key
- Headless browser: blocked ("blocked by network security")
- iPhone Mirroring with computer use: it could read, but every click took over my real mouse and keyboard, and any key press stops my voice typing

What worked was plain Safari. After I logged into Reddit in Safari, Claude could search and read everything in the background.

## How it works

- Claude sets the URL of your reddit.com tab in Safari with AppleScript to run a subreddit search.
- It reads the page text to pick posts, and pulls the post links out of the page source.
- It opens each post and reads the post plus every reply.
- It summarizes, cites (r/subreddit "post title") for each point, and says whether one person or several people said it.
- At the end it checks Safari didn't come to the front.

It's fast and fully async. You don't have to keep your screen on that page.

## Install

```bash
git clone https://github.com/Eriq7/claude-code-reddit-reader.git
mkdir -p ~/.claude/skills/reddit-reader
cp claude-code-reddit-reader/reddit-reader/SKILL.md ~/.claude/skills/reddit-reader/
```

Needs macOS and Safari.

## Use

1. Log into Reddit in Safari and leave one reddit.com tab open.
2. In Claude Code, type `/reddit-reader` followed by what you want to find out.

The first run may ask you to let your terminal control Safari. Allow it once.

It only runs when you type `/reddit-reader` (it's set with `disable-model-invocation: true`).

## 中文版

Chinese version: [zh/reddit-reader/SKILL.md](zh/reddit-reader/SKILL.md). Install it the same way, just copy that file instead.
