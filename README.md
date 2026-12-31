<p align="center">
  <img src="screenshots/logo.png" width="110" alt="Corvex Browser logo">
</p>

<h1 align="center">Corvex Browser</h1>

<p align="center">
  <b>A small, quiet web browser for Windows in the look of Corvex</b><br>
  <a href="https://github.com/BoingooTV/CorvexBrowser/releases">Download the latest version</a>
</p>

> [!WARNING]
> **This is an early test version.** It passed its own tests, but nobody has used it day to day yet. Keep your current browser installed.

![New tab page](screenshots/newtab.png)

## What it does

- Uses little memory while you don't look at a page. Tabs you leave are paused after 5 minutes and unloaded after 10
- Opens fast, because the window is native code and the web engine only starts with the first page
- Doesn't load most scripts and frames from known ad and tracking hosts, and stops pop-ups
- Tabs with pinning, muting and split view, private windows, bookmarks, history and find on page
- One field for addresses and searches
- A Memory page that shows what each tab costs
- Three themes, with the moving contour lines of Corvex on the new tab page

It is an app of its own. You don't need Corvex for it.

In our test on one PC, the new tab page took 4 MB of memory, one simple page 80 MB, and ten tabs with nine of them unloaded about 200 MB. Your numbers depend on the pages you open.

![Memory page with paused tabs](screenshots/memory.png)

## What it doesn't do yet

- It doesn't update itself. Look here for new versions
- No extensions, no sync and no import from other browsers
- It isn't a complete ad blocker. Ads that come from the site itself stay, and so do some in nested frames
- Pages don't load faster than in Edge, because both use the same engine
- An unloaded tab loads again when you come back to it. Choose Keep awake in the tab's menu to prevent that
- Clearing everything still leaves names of sites you visited in three files of the web engine
- Saved passwords can be deleted, but not shown

## Install

You need Windows 11, or Windows 10 with the Microsoft Edge WebView2 Runtime. The browser was only tested on Windows 11.

1. Download the setup file from the [releases page](https://github.com/BoingooTV/CorvexBrowser/releases).
2. Windows may show a blue SmartScreen warning, because the file isn't signed. Compare its SHA-256 with the one in the release notes before you choose More info and Run anyway.
3. It installs for your Windows account only and asks for no administrator rights.

To check the file in PowerShell:

```powershell
Get-FileHash .\CorvexBrowser-Setup-0.1.0.exe
```

## Privacy

Corvex Browser sends no usage data to us. Web pages are shown by Microsoft's WebView2, which follows Microsoft's own privacy terms.

## Help

Tell us what doesn't work on the [Corvex Discord](https://discord.gg/aX9kfpdDUn).

The browser contains open source parts. Their licenses are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
