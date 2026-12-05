---
name: reddit-reader
description: Have Claude Code search Reddit and read full threads (with nested replies) through your own logged-in Safari on macOS, in the background with AppleScript. No clicks, no key presses, Safari never comes to the front. Use when you want answers from Reddit threads.
argument-hint: "[what you want to find out]"
disable-model-invocation: true
---

# Reddit reader

Read Reddit through the user's own Safari on macOS, in the background. Claude only sets the URL of a Safari tab and reads the page with AppleScript, so it never takes over the mouse or keyboard. The user can keep working (or keep voice typing) while it runs.

## Before you start

- Safari must be logged into Reddit. If a page says "You've been blocked by network security", the login is gone: stop and ask the user to log in in Safari (they type the password themselves). Don't keep reloading.
- Safari needs one open reddit.com tab. If there isn't one (the functions below fail with `Invalid index (-1719)`), ask the user to open https://www.reddit.com in Safari once.
- The first run may show a macOS prompt asking to let your terminal control Safari. The user allows it once.

## Rules

- Only use AppleScript to set the URL and read the page. No key presses, no clicks, don't change Safari settings, don't turn on "Allow JavaScript from Apple Events".
- Don't read Safari with accessibility-tree or screen-reading tools. When they can't find the page text, they may read the whole menu bar, including the History menu (the user's browsing history).

## Steps

Define these three functions at the start of every Bash call (shell functions don't carry over between calls):

```bash
go(){ osascript -e "tell application \"Safari\" to set URL of (first document whose URL contains \"reddit.com\") to \"$1\"" -e 'delay 6'; }
txt(){ osascript -e 'tell application "Safari" to return text of (first document whose URL contains "reddit.com")'; }
src(){ osascript -e 'tell application "Safari" to return source of (first document whose URL contains "reddit.com")'; }
```

1. **Search**: `go "https://www.reddit.com/r/<subreddit>/search/?q=<word+word>&restrict_sr=1&t=year"`. Only search inside a subreddit: site-wide search (`/search/?q=...`) returns unrelated new posts. Pick subreddits that fit the question. For job hunting: r/csMajors (internships), r/leetcode (interviews), r/cscareerquestions (full-time).
2. **Get post links**: `src | grep -oE '/r/[^/"]+/comments/[a-z0-9]+/[^/"]+/' | sort -u`. `txt` shows each post's title, post time and comment count; use it to pick posts.
3. **Read a post**: `go "https://www.reddit.com<link>"`, then `txt`. The post and nested replies are all in there. Read from "Go to " until "Help lead our community" or "USER FLAIR" (after that is the sidebar). Skip the lines marked "Ad".
4. **Collapsed replies** (rarely needed): in `src`, `comment-count="N"` is the post's total comment count, and the number of `thingId="t1_..."` is how many comments loaded. If they're far apart, the `href` of each `<a>` whose class contains `more-comments-link` (`/r/.../comment/<id>/?force-legacy-sct=1`) is a "More replies" page: `go` to it and read it.
5. **Check focus when done**: `osascript -e 'tell application "System Events" to get name of first process whose frontmost is true'`. It should be whatever app the user is using. If Safari is in front, tell the user.

- 6 seconds per page is enough. If `txt` has no post title yet, wait a few seconds and read again. Don't reload.
- Read several posts in one Bash call with a loop, save the results to a temp file, then read the file. 7 posts take about 1 minute.

## Output

Answer in the user's language. After each point, cite where it came from: (r/subreddit "post title"). Say whether one person said it or several people did. Flag people with a stake, like someone selling a course or a question bank.
