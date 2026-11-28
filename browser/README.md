# Privacy Through Being Average: A Rational Guide to Firefox

Most browser hardening guides turn you into a digital outlier. By tweaking hundreds of hidden settings, installing dozens of niche extensions, and spoofing user agents, you don't actually hide—you create a rare, brittle fingerprint that stands out like a neon sign.

True everyday browser privacy isn't about building an impenetrable fortress; **it’s about blending into a large crowd while blocking the worst trackers.** This guide outlines a minimalist approach: minimizing uniqueness while maximizing real-world privacy with minimal friction.

---

## The Core Philosophy: Blend In

When it comes to tracking, **uniqueness is your enemy.** If your browser looks like millions of other standard installations, tracking scripts have far fewer quirks to latch onto across websites.

Instead of fighting the web with endless tweaks, focus on three high-impact defaults that keep your setup normal, fast, and easy to maintain.

---

## The 3-Step Setup

### 1. Avoid `about:config` Rabbit Holes
Leave deep internal flags alone unless you understand their exact trade-offs. Modifying obscure preferences can create subtle timing differences, broken site features, and unique fingerprint signals—while leaving you with settings you have to troubleshoot after every update.

### 2. Enable Strict Enhanced Tracking Protection
Firefox’s built-in protections do most of the heavy lifting without turning your browser into an anomaly.
1. Open Firefox **Settings**.
2. Go to **Privacy & Security**.
3. Under *Enhanced Tracking Protection*, select **Strict**.

*Why this works:* Strict mode blocks known third-party trackers, isolates cross-site cookies and storage via Total Cookie Protection, blocks known fingerprinting scripts, and applies baseline fingerprinting protections—all within a large, mainstream user pool.

### 3. Install uBlock Origin
The cleanest defense against tracking is stopping tracking scripts from loading at all. If a script never executes, it cannot measure your browser.
- Install the official extension from [uBlock Origin](https://ublockorigin.com).
- Keep its default filter lists. Stacking dozens of niche filter lists creates distinctive network blocking patterns and increases site breakage.

---

## Cosmetic Customization & Bloat

A common misconception is that cleaning up Firefox’s interface changes your web fingerprint. **It does not.**

Websites cannot see your toolbar layout, theme, or new-tab settings. Strip away whatever visual clutter you don't want:

- ✅ **Safe to change:** Disabling Pocket, removing Sponsored Shortcuts, turning off new-tab recommendations, and hiding the bookmarks bar.
- ✅ **Safe to change:** Switching between Light, Dark, or custom color themes.
- ⚠️ **Keep window sizing normal:** Websites *can* read your viewport dimensions (`innerWidth` and `innerHeight`) and display metrics via JavaScript. Using a maximized window or standard window sizes avoids standing out with unusual dimensions.

---

## What to Avoid

- **Extension Bloat:** Do not stack multiple ad blockers, script blockers, or "anti-tracking" badges. Extensions leave measurable side effects in page behavior and network requests. Stick to uBlock Origin alone.
- **Full `resistFingerprinting` (`privacy.resistFingerprinting`):** Unlike Strict Enhanced Tracking Protection, enabling full `resistFingerprinting` enforces aggressive countermeasures—such as letterboxing your viewport, locking your timezone to UTC, and spoofing hardware traits. While useful in high-risk contexts, it breaks many everyday sites and immediately marks your traffic as an extreme privacy outlier.

---

## Know Your Threat Model

This setup is built for **everyday privacy**: stopping ad networks, data brokers, cross-site trackers, and routine browser fingerprinting without breaking modern websites.

It is **not** designed for anonymity against targeted surveillance, network-level tracking (which still sees your IP address unless you use a VPN or Tor), or high-risk browsing. If your threat model requires strong anonymity or strict compartmentalization, use **Tor Browser** rather than trying to turn standard Firefox into something it isn't.

---

## Summary

| Action | Privacy Benefit | Fingerprint Impact |
| :--- | :--- | :--- |
| **Skip `about:config` Tweaks** | 🟢 Prevents breakage & drift | 🟢 Keeps behavior standard |
| **ETP Strict Mode** | 🟢 High tracker & cookie isolation | 🟢 Common Firefox baseline |
| **uBlock Origin (Default Lists)** | 🟢 Blocks trackers before execution | 🟢 Standard blocklist profile |
| **Removing UI & Home Clutter** | ⚪ Visual/workflow only | ⚪ Invisible to websites |
| **Multiple Privacy Extensions** | 🔴 Diminishing returns | 🔴 Creates distinctive quirks |

Do less, break less, and disappear into the crowd.