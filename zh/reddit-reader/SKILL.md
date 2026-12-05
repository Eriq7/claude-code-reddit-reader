---
name: reddit-reader
description: 让 Claude Code 用你自己 Mac 上已登录的 Safari，在后台用 AppleScript 搜 Reddit、读原帖和楼中楼。不点击、不按键，Safari 不会跑到前面来。想从 Reddit 帖子里找答案时使用。
argument-hint: "[想查的问题]"
disable-model-invocation: true
---

# Reddit 阅读器

用用户自己 Mac 上的 Safari 在后台读 Reddit。Claude 只用 AppleScript 改 Safari 标签的网址、读页面，不抢鼠标键盘，用户可以接着干活（或接着语音输入）。

## 开始前

- Safari 里要登录 Reddit。读到 "You've been blocked by network security" 就是掉登录了：停下，请用户在 Safari 里登录（密码用户自己输），别反复刷新。
- Safari 里要开着一个 reddit.com 的标签。没有的话（下面的函数会报 `Invalid index (-1719)`），请用户在 Safari 里打开一次 https://www.reddit.com 。
- 第一次跑时 macOS 可能弹窗问是否允许终端控制 Safari，用户点允许一次就行。

## 红线

- 只用 AppleScript 改网址、读页面。不发按键、不点击、不改 Safari 设置、不开 "Allow JavaScript from Apple Events"。
- 别用读辅助功能树、读屏幕的工具读 Safari：读不到正文时它们可能读整个菜单栏，把 History 菜单里用户的浏览记录也读进来。

## 步骤

每次 Bash 调用开头先定义这三个函数（shell 函数不跨调用保留）：

```bash
go(){ osascript -e "tell application \"Safari\" to set URL of (first document whose URL contains \"reddit.com\") to \"$1\"" -e 'delay 6'; }
txt(){ osascript -e 'tell application "Safari" to return text of (first document whose URL contains "reddit.com")'; }
src(){ osascript -e 'tell application "Safari" to return source of (first document whose URL contains "reddit.com")'; }
```

1. **搜索**：`go "https://www.reddit.com/r/<版块>/search/?q=<词+词>&restrict_sr=1&t=year"`。只用版块内搜索，全站搜索（`/search/?q=...`）返回的是无关的新帖。按问题挑版块，求职类先搜 r/csMajors（实习）、r/leetcode（面试）、r/cscareerquestions（全职）。
2. **拿帖子链接**：`src | grep -oE '/r/[^/"]+/comments/[a-z0-9]+/[^/"]+/' | sort -u`。`txt` 读到的是标题、发帖时间和评论数，用来挑帖子。
3. **读帖子**：`go "https://www.reddit.com<链接>"` 后 `txt`。正文和楼中楼都在里面。从 "Go to " 开始读，到 "Help lead our community" 或 "USER FLAIR" 截止，后面是侧边栏；中间带 "Ad" 的几行是广告，跳过。
4. **折叠的回复**（一般不用）：`src` 里的 `comment-count="N"` 是帖子总评论数，`thingId="t1_..."` 的个数是页面上已加载的评论数。差得多时，`src` 里 class 带 `more-comments-link` 的 `<a>` 的 href（`/r/.../comment/<id>/?force-legacy-sct=1`）就是 "More replies"，`go` 打开再读。
5. **跑完查一次焦点**：`osascript -e 'tell application "System Events" to get name of first process whose frontmost is true'`。应该是用户正在用的 App，Safari 跑到最前面就告诉用户。

- 每个页面等 6 秒够用。`txt` 里没有帖子标题，就再等几秒重读，别刷新。
- 多个帖子放在同一次 Bash 调用里循环读，结果先存到临时文件再看。7 个帖子大约 1 分钟。

## 输出

用用户的语言出结论，每条后面标出处（r/版块 "帖子标题"）；区分一个人说的和多个人说的；自称卖课、卖题库这类有利益关系的人说的，标出来。
