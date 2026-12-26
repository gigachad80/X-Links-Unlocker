# 𝕏 Links Unlocker

<a href="https://github.com/gigachad80"><img align="right" src="https://img.shields.io/badge/%40gigachad80-181717?style=flat-square&logo=github&logoColor=white" alt="gigachad80 on GitHub" /></a>

**Skip fake "Follow, Repost, or Step 1 of 5" walls on X-shared pages. Reveal hidden sections, scan inline scripts, and extract every link in one click.**

Many resource links shared on X (formerly Twitter) hide their downloads behind multi-step walls that ask you to follow accounts, repost threads, or paste a post link before showing the real URL. **X Links Unlocker** is a zero-server browser bookmarklet: it reveals hidden elements, scans embedded `<script>` tags for concealed URLs, and lists everything in a clean popup with copy and download options.

---

## 💡 Why I Built This

Built by [@gigachad80](https://github.com/gigachad80) for X users. I'm on X to collect useful links & resources, not to bloat my following list with random spam.

---

<details>
<summary><b>📑 Table of Contents: click to open (Android · Desktop)</b></summary>

- [💡 Why I Built This](#-why-i-built-this)
- [🚀 How to Use](#-how-to-use)
- [💻 Desktop: add the bookmark](#-desktop-setup-chrome-edge-brave-firefox-safari)
- [📱 Android: add the bookmark](#-mobile-setup-android-chrome-ios-safari)
- [📌 Note](#-note)
- [✨ Key Features](#-key-features)
- [⚠️ Known Limitation](#known-limitation-server-loaded-pages)
- [🌐 Compatibility Overview](#-compatibility-overview)
- [🛠️ What's Changed](#whats-changed)

</details>

---

## 🚀 How to Use

1. Open the hosted **X Links Unlocker** website.
2. Copy the bookmarklet script: on mobile tap **Copy Unlocker Script** (on desktop you can drag the **Unlock Links** button to your Bookmarks Bar, or click **Copy Bookmarklet Code**).
3. Add a bookmark: set its name to `Unlock` and paste the copied script as its URL.
4. On any locked page, open that bookmark. On mobile: tap the address bar, type `Unlock`, and tap the **bookmark suggestion named Unlock** in the dropdown. Don't press Enter/Search, otherwise the browser will just run a web search.

---

## 💻 Desktop Setup (Chrome, Edge, Brave, Firefox, Safari)

1. **Show your Bookmarks Bar:** press `Ctrl + Shift + B` on Windows/Linux (Mac: `Cmd + Shift + B`).
2. **Drag & drop the shortcut:** open **X Links Unlocker**, click and hold the **Unlock Links** button, and drag it into your **Bookmarks Bar**. (Or click **Copy Bookmarklet Code** and paste it into a new bookmark's URL.)

### How to use on desktop

* On any gated link from X, click **Unlock Links** in your Bookmarks Bar.
* Hidden sections appear immediately and the popup opens at the bottom-right: click a link directly, or use **Copy All Links** / **Download .txt**.

---

## 📱 Mobile Setup (Android Chrome, iOS Safari)

### Part 1: One-time setup (about 30 seconds)

1. **Copy the script:** open **X Links Unlocker** in your mobile browser and tap **Copy Unlocker Script**.
   * Before copying, clear old clipboard items: keyboard → clipboard icon → **Clear all** (in Gboard: Settings → Clipboard → "Auto-delete after 1 hour"). The newest copy is always at the top, so long-press → **Paste** picks it.
2. **Bookmark the page:** Chrome Android: tap **⋮** and then the **star ⭐ icon** in the top row of the menu. Safari iPhone: **Share → Add Bookmark**.
   * Do **not** create a folder. You need the bookmark itself. Save it in **Mobile bookmarks**.
3. **Replace the URL with the script:** open **Bookmarks → Mobile bookmarks**, tap **⋮** on the saved bookmark → **Edit**:
   * **Name:** `Unlock`
   * **URL:** select the whole address, then **Paste** the copied script (it must start with `javascript:`).
   * Tap **Save**.

### Part 2: Using it on a locked page

1. Open the gated link in your main browser.
2. Tap the address bar and type **`Unlock`** and do not press Search (Enter).
3. In the dropdown, tap the **bookmark suggestion named Unlock** (it shows `javascript:(function(){…`). Tapping it runs the script. Pressing Search instead just searches the web.
4. Hidden content appears and the popup lists all links. Use **Copy All Links** or **Download .txt**. The file goes to your phone's Downloads folder.

---

## 📌 Note

> **Note:** The main link is usually the last one in the list. If you don't see it, look for the site name.

> **Tip:** Using the X (Twitter) app? Open the link in your browser first (tap **⋮ → Open in browser**), then type `Unlock` in the address bar.

### Which link is relevant?

The popup lists every link it finds. Not all of them are relevant. Which one is the real link depends on the post. Match the list against the post and pick the link that fits what the post promised.

---

## ✨ Key Features

* **Universal step & gate bypass**: unhides `hidden`, `d-none`, `display:none`, `visibility:hidden` and `opacity:0` sections (multi-step cards, `s1`–`s10`) and re-enables disabled buttons.
* **Deep URL extraction**: collects links from normal `<a href>` tags and from URLs written inside inline `<script>` code, where the destination is often hidden.
* **Popup with Copy & Download**: a floating dark panel lists every link; **Copy All Links** copies them to the clipboard, **Download .txt** saves them to `unlocked-links.txt`.
* **Always on top**: the popup stays above the page's own gate overlay.
* **Zero server, 100% private**: runs entirely inside your browser; nothing is sent anywhere.

---

## Known Limitation: Server-loaded pages

Some sites don't keep their content in the page at all. They load it from their own server only after you complete the gate. Example: **onlyprompts.site** fetches its prompts from its API (`/api/unlock`) after the 3 steps.

On pages like this the unlocker can't reveal anything useful. The popup will show only a few links (the profile, the post link, maybe the site's preview image), and sometimes framework noise like `nextjs.org` or `react.dev`.

If the popup shows no useful links, the page is loading its content from a server, and no browser bookmarklet can unlock it.

---

## 🌐 Compatibility Overview

| Platform | Supported? | Notes |
| :--- | :---: | :--- |
| **Desktop browsers** (Chrome, Edge, Firefox, Safari) | ✅ Yes | Works via the Bookmarks Bar. |
| **Android Chrome** | ✅ Yes | Works via the address bar after saving the bookmarklet. |
| **iOS Safari** | ✅ Yes | Same method. |
| **Brave on Android** | ⚠️ May vary | Some versions block `javascript:` bookmarks. |

---

## What's Changed

A short history of the updates and fixes made to the bookmarklet:

| Update | What changed |
| :--- | :--- |
| **Popup visibility** | Popup z-index raised to `2147483647` so it shows above gate overlays (it used to sit behind the overlay). |
| **Hidden-opacity fix** | Hidden check now uses `parseFloat(opacity) < 0.05` instead of `=== '0'`, so cards hidden with `opacity:0.001` are revealed. |
| **Inline script scan** | URLs written inside inline `<script>` code are collected too. |
| **External script scan** | Fetches `<script src>` files and scans them for URLs (with a 4 second timeout). |
| **Relative links** | Reads all `a[href]` and resolves them, so relative links like `/quant/site/` are included. |
| **Backslash fix** | URL regex stops at a backslash and strips trailing punctuation, so links no longer get glued to code text. |
| **Hostname filter** | Drops invalid hosts (`localhost`, `.local`, no dot) and blocklisted domains (nextjs.org, react.dev, vercel.live, cloudflareinsights.com, fonts.googleapis.com, fonts.gstatic.com, w3.org, schema.org). |
| **Placeholder filter** | Drops placeholder links like `/username/`, `/status/` and bare `x.com` / `twitter.com` roots. |
| **Download .txt** | Added a **Download .txt** button that saves `unlocked-links.txt`. |
| **Design and branding** | X-style dark redesign, GitHub corner with octocat and gigachad80, Why I Built This section, mobile guide text, em dashes removed. |

---

<sub>we're here for the links, not the follow button. 🔗<br>
no follow-spam in our following list. Just a clean collection of useful links.<br>
made by <a href="https://github.com/gigachad80"><b>@gigachad80</b></a></sub>
