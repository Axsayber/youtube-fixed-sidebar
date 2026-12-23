# Youtube Fixed Sidebar

![How it works](docs/yfs-how-it-works.png)

A tiny UserCSS that keeps the YouTube watch-page sidebar (`#secondary-inner`) fixed at its natural position with full height, so related videos stay visible while scrolling.

**Works only on `youtube.com`** — all rules are wrapped in `@-moz-document domain("youtube.com")`, so no other site is affected. Uses `!important` and an elevated selector to win against YouTube's split-scroll layout.

## Install (Stylus)

1. Install [Stylus](https://add0n.com/stylus.html) for your Firefox-based browser.
2. Easiest: open the published style and click **Install**:
   https://userstyles.world/style/32188/youtube-fixed-sidebar
3. Or install from the raw file below (Stylus detects UserCSS automatically):
   `https://raw.githubusercontent.com/Axsayber/youtube-fixed-sidebar/main/youtube-fixed-sidebar.user.css`

## Install (Sine / userContent.css)

Copy the contents of `youtube-fixed-sidebar.user.css` into your content CSS and restart the browser. Note: `@-moz-document` is only processed by Stylus; in plain `userContent.css` keep the wrapper but scope manually if needed.

## What it does

| Property | Value |
|---|---|
| Selector | `ytd-watch-flexy #secondary-inner`, `#secondary-inner.ytd-watch-flexy`, `#secondary-inner` |
| Position | fixed, left edge, full viewport height (`!important`) |
| Width | 28vw, own scrollbar (`overflow-y: auto`) |

## Changelog

- **1.0.7** — sidebar now stays at its natural position (`left/top: auto`) instead of being pinned to the corner; keeps fixed height and own scrollbar
- **1.0.6** — `!important` + specificity to beat YouTube split-scroll layout; single clean UserCSS header (fixes global application bug)
- **1.0.5** — fixed namespace
- **1.0.3** — scoped strictly to youtube.com

## License

MIT © Axsayber
