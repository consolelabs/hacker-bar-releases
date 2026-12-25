# Hacker Bar

You asked something on Hacker News, closed the tab and went back to work.

**Four hours later, somebody answered.**

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/answered-dark.png">
  <img src="images/answered-light.png" width="620" alt="The Mac menu bar with a dot on the Hacker Bar icon. In the open panel, above the front page, a card says: ferncliff replied, Show HN.">
</picture>
</p>

Hacker News will not tell you. Neither will the tab you left open. Hacker Bar lives in your Mac's menu bar: a dot appears on its icon, and the reply sits on top of the front page.

<a href="https://apps.apple.com/us/app/hacker-bar/id6813799530?mt=12"><img src="images/mac-app-store.svg" height="44" alt="Download on the Mac App Store"></a>

$14.99, once. macOS 13 or later.

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/reply-dark.png">
  <img src="images/reply-light.png" align="right" width="350" alt="The reply page in Hacker Bar, with the parts: they said, you said, thread.">
</picture>

### What they said, what you said

By the time an answer comes, you may have forgotten the question. So Hacker Bar shows both, one under the other. Press <kbd>↩</kbd> to answer on Hacker News.

**It asks for your username, never a password.** Replies are public. Every five minutes it looks at your latest 30 posts and comments.

**It stays quiet.** You get a dot. Banners are off until you turn them on.

**It is not a second Hacker News.** You vote, post and answer in the browser. Replies on other sites are not watched.

<br clear="both">

### On the days nobody answers

It is the front page, one click away: Hacker News, lobste.rs, and any RSS or Atom feed, Tildes group or subreddit you add. What you have read fades.

Press <kbd>Space</kbd> on a headline and the article opens beside the list, before you decide it deserves a tab.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/space-dark.png">
  <img src="images/space-light.png" width="760" alt="The story list with an article open beside it.">
</picture>
</p>

<kbd>S</kbd> keeps a story for later, with a note if you like. <kbd>⌘</kbd> <kbd>F</kbd> filters the list. <kbd>?</kbd> shows every other key.

### Your agent can read it too

```bash
claude mcp add hackerbar -- "/Applications/Hacker Bar.app/Contents/Helpers/hackerbar" mcp
```

Then ask Claude Code what is on your front page. It can only read. To stop it, turn off Agents in Settings, Advanced.

### What it knows about you

There is no account, no tracking and no analytics. Hacker Bar talks to the sites you read and, if you turn on sync, to your own iCloud.

---

**Need help?** Open an [issue](https://github.com/consolelabs/hacker-bar-releases/issues) or see [support](https://hackerbar.console.so/support/).

**Here for the free download?** [2.0.1](https://github.com/consolelabs/hacker-bar-releases/releases/latest) from September 2026 reads Hacker News and lobste.rs. It does not know about replies and will not update to the store version.

Made by [Console Labs](https://console.so). The source code is private.
