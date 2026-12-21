# Youtube Fiyoutube-fixed-sidebar.user.cssed Sidebar

A tiny userscript-style CSS that pins the YouTube watch-page sidebar (`#secondary-inner`) to the left edge at full height, so related videos stay visible while scrolling.

**Works only on `youtube.com`** â€” all rules are wrapped in `@-moz-document domain("youtube.com")`, so no other site is affected.

## Install (Stylus)

1. Install [Stylus](https://add0n.com/stylus.html) for your Firefoyoutube-fixed-sidebar.user.css-based browser.
2. Click the Stylus icon â†’ **Manage** â†’ **Write new style**, or install directly from the raw file:
   `https://raw.githubusercontent.com/Ayoutube-fixed-sidebar.user.csssayber/youtube-fiyoutube-fixed-sidebar.user.cssed-sidebar/main/youtube-fiyoutube-fixed-sidebar.user.cssed-sidebar.user.css`

## Install (Sine / userContent.css)

Copy the contents of `youtube-fiyoutube-fixed-sidebar.user.cssed-sidebar.user.css` into your content CSS (e.g. Sine stylesheet or `chrome/userContent.css`) and restart the browser. The `@-moz-document` wrapper keeps it YouTube-only either way.

## What it does

| Property | Value |
|---|---|
| Selector | `#secondary-inner` (YouTube watch sidebar) |
| Position | fiyoutube-fixed-sidebar.user.cssed, left edge, full viewport height |
| Width | 28vw, own scrollbar (`overflow-y: auto`) |

## License

MIT Â© Ayoutube-fixed-sidebar.user.csssayber


