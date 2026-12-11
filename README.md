<p align="center"><img src="sabix.png" width="140" alt="Sabix logo"></p>

<h1 align="center">Sabix</h1>

<p align="center"><b>A stealth Chrome for automation and AI agents, on Windows.</b><br>
Bot-detection sites see an ordinary person's browser, not a bot.</p>

<p align="center">
<a href="https://github.com/Kejitsu131223/sabix/releases/latest/download/Sabix.zip"><b>⬇️ Download Sabix for Windows</b></a>
&nbsp;·&nbsp; Free to use &nbsp;·&nbsp; No account needed
</p>

---

## Tested on 61 bot-detection sites

<p align="center"><b>40 passed &nbsp;·&nbsp; 0 failed</b><br>
<sub>2 gave no verdict (the page didn't finish) · 19 only show data, with no pass or fail</sub></p>

| Test | What it said about Sabix |
|---|---|
| Sannysoft | ✅ 11 of 11 checks passed |
| CreepJS | ✅ 0% headless, 0 lies found in 2,395 properties |
| BrowserScan | ✅ score 100 |
| Pixelscan | ✅ "You're Definitely a Human", fingerprint consistent, WebRTC safe |
| Rebrowser | ✅ no `Runtime.enable` leak |
| FingerprintJS BotD | ✅ "You are not a bot" |
| Fingerprint bot detection | ✅ `not_detected` |
| Fingerprint-Scan | ✅ "Looks like a person" |
| Cloudflare challenge (nowsecure.nl) | ✅ passed |
| Google reCAPTCHA v3 | ✅ score 0.9 (out of 1.0; higher looks more human) |
| Whoer | ✅ score 100 |
| FV.pro | ✅ fraud score 2 (lower is better) |
| DeviceAndBrowserInfo | ✅ "You are human!" |

<sub>Full run, December 2026: Windows 11, Google Chrome 159, Sabix's invisible window, no proxy.</sub>

Run the same test yourself on the app's **Detection test** screen. These sites change over time, and results depend on your PC, network and proxy.

## Why it's hard to spot

| | Typical automation (Puppeteer, Selenium, Playwright) | Sabix |
|---|---|---|
| `navigator.webdriver` | set to `true` | never set |
| CDP "Runtime.enable" leak | sent | never sent |
| Timezone, language, screen | JavaScript patches a site can find | set through Chrome's own settings |
| Mouse and typing | instant jumps, perfect timing | curved mouse paths, human typing rhythm |
| Proxy | timezone and language give it away | match the proxy's country; WebRTC locked to the proxy |
| Browser | often a separate test build of Chrome | your own installed Google Chrome |

## What you can do with it

- **Give your AI a real browser.** Claude, Cursor and other MCP apps get 62 browser tools: click, type, fill forms, read pages, take screenshots, download files.
- **Stay logged in.** Each profile keeps its own cookies, logins and identity. Log in by hand once, then let a script or an AI carry on in that same window.
- **Work in the background.** The browser can run in a real but invisible window that never steals your keyboard, so you keep using your PC. When a site needs you (a CAPTCHA or a 2FA code) the window pops up, you do it, and it hides again.
- **Proxies done properly.** HTTP and SOCKS5 with passwords. Timezone, language and WebRTC follow the proxy, so they don't give you away.
- **Pull data out.** Turn pages into Markdown, pick out fields with CSS or XPath, crawl whole sites (it respects robots.txt), or fetch a page in about a second without opening the browser.
- **Network control.** Watch every request, block ads and trackers, mock responses, set headers.

## Install

1. Download **[Sabix.zip](https://github.com/Kejitsu131223/sabix/releases/latest/download/Sabix.zip)** (or pick a version from [Releases](https://github.com/Kejitsu131223/sabix/releases)).
2. Unzip it anywhere and run **Sabix**. You need Google Chrome installed.
3. If Windows says **"Windows protected your PC"**, click **More info**, then **Run anyway**. Sabix isn't code-signed yet, so Windows doesn't recognise it.

## Free and Premium

One download for everyone. Everything works in Free.

| | Free | Premium |
|---|---|---|
| Browsers at once | 1 | Unlimited |
| Crawls at once | 1 | 3 |
| Account | None | Log in inside the app |

Premium is sold in the Sabix Discord server (USDC on Solana, or a voucher).

## Good to know

- **Sabix never solves CAPTCHAs.** When one appears, it hands the window to you.
- It drives your real Chrome without changing it, so canvas, WebGL and font fingerprints are your PC's own.
- Use Sabix only on sites and accounts you're allowed to automate, and follow each site's rules.
- Sabix is free to use but not open source. This repository holds the downloads only.

## Help

Email **SabixSupport@proton.me**, or open a ticket in the Sabix Discord server.
