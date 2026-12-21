# Youtube Fixed Sidebar

A tiny userscript-style CSS that pins the YouTube watch-page sidebar (`#secondary-inner`) to the left edge at full height, so related videos stay visible while scrolling.

**Works only on `youtube.com`** â€” all rules are wrapped in `@-moz-document domain("youtube.com")`, so no other site is affected.

## Install (Stylus)

1. Install [Stylus](https://add0n.com/stylus.html) for your Firefox-based browser.
2. Click the Stylus icon â†’ **Manage** â†’ **Write new style**, or install directly from the raw file:
   `https://raw.githubusercontent.com/Axsayber/youtube-sticky-sidebar/main/youtube-sticky-sidebar.user.css`

## Install (Sine / userContent.css)

Copy the contents of `youtube-sticky-sidebar.user.css` into your content CSS (e.g. Sine stylesheet or `chrome/userContent.css`) and restart the browser. The `@-moz-document` wrapper keeps it YouTube-only either way.

## What it does

| Property | Value |
|---|---|
| Selector | `#secondary-inner` (YouTube watch sidebar) |
| Position | fixed, left edge, full viewport height |
| Width | 28vw, own scrollbar (`overflow-y: auto`) |

## License

MIT Â© Axsayber
