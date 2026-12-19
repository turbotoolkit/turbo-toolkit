# Turbo Toolkit — fix late notifications on Xiaomi, Redmi & POCO (HyperOS / MIUI)

**Turbo Toolkit** is an Android app that makes notifications arrive on time on Xiaomi, Redmi and POCO phones running **HyperOS or MIUI — including China ROM** phones. It also includes a set of everyday phone tools (device info, battery, Wi-Fi and more).

- **Get it on Google Play:** https://play.google.com/store/apps/details?id=com.turbotoolkit.app
- **Website:** https://turbotoolkit.app

> This repository holds information and the public issue tracker for Turbo Toolkit. The app's source code is not published here.

---

## What it does

- WhatsApp, Telegram, Messenger, Gmail, bank apps and others show their notifications **right away**, instead of minutes later or only when you open the app.
- A built-in **Notification delay test** shows how fast a test notification reaches your phone, so you can check the result yourself.
- A toolkit of phone utilities in the same app.

## What it needs

- **No root.**
- **No PC.**
- A **one-time setup over Wi-Fi** using Android's **Wireless debugging** (the app guides you step by step).
- Android 11 or newer.

## Real results from testers

Results from the in-app **Notification delay test**, sent by testers (confirmed reports only):

| Phone | Delay after setup |
|---|---|
| Redmi Turbo 5 Max (China ROM) | 0.4 – 0.9 s (27/27 test notifications under 1.5 s over 4.5 hours) |
| Redmi Turbo 4 (China ROM) | 0.4 – 0.5 s |
| Redmi Turbo 4 Pro | 0.3 – 1.0 s |
| Redmi Turbo 3 | 0.4 – 0.5 s |
| Redmi K50 Ultra (China HyperOS) | 0.6 s |
| Redmi K90 | 0.6 s |
| Redmi K90 Ultra | 0.3 s |
| Redmi Note 15 Pro | 0.5 s |
| Redmi Note 14 5G | 0.4 s |
| POCO X7 Pro | 0.5 s |
| Xiaomi 13 Ultra (China ROM) | 0.8 s |
| Xiaomi 14 Pro | 0.4 s |
| Xiaomi 14T Pro | 0.7 s |
| Xiaomi 15 (China HyperOS) | 0.4 s |
| Xiaomi 15 Pro (China HyperOS) | 0.7 s |
| Xiaomi 17 | 0.7 s |
| Xiaomi 17 Pro | 0.4 s |

Your phone isn't listed? Install the app, run the delay test and [open an issue](https://github.com/turbotoolkit/turbo-toolkit/issues/new) with your phone model and result.

## FAQ

**Is it free?**
Yes, it is free with ads. An optional one-time **Pro** purchase is available inside the app.

**Do I need root or a computer?**
No. Everything is done on the phone itself.

**Why does it need Wi-Fi?**
The one-time setup uses Android's Wireless debugging, which only works on Wi-Fi. Mobile data is fine after that.

**Does it work on China ROM phones?**
Yes. Many of the results above are from China ROM phones.

**My bank app complains about Developer options.**
Some bank apps refuse to open while Developer options are on. Turn Developer options off while you use the bank app, then turn them back on and re-apply the fix in Turbo Toolkit.

**How do I check that it works?**
Open Turbo Toolkit → **Notification delay test**. A result around 1 second or less means notifications are on time.

## Report a problem

Found a bug or notifications are still late? Please [open an issue](https://github.com/turbotoolkit/turbo-toolkit/issues/new) and include:

1. Phone model and ROM (Global / China / EEA / India…)
2. HyperOS or MIUI version
3. Your Notification delay test result (a screenshot helps)
4. What you expected and what happened

---

**Links:** [Google Play](https://play.google.com/store/apps/details?id=com.turbotoolkit.app) · [Website](https://turbotoolkit.app)
