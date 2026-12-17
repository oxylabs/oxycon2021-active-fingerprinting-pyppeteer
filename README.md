OxyCon 2021 Active Fingerprinting With Pyppeteer Code Samples
==

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/84-fingerprinting-pyppeteer.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

- [What is active fingerprinting?](#what-is-active-fingerprinting)
- [Setup](#setup)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is active fingerprinting?

A browser reveals a great deal about itself before a page is finished loading: screen and viewport size, the fonts and plugins available, the WebGL renderer string, the time zone, the `navigator` properties, how canvas and audio APIs round their output. Active fingerprinting is the practice of reading those surfaces from JavaScript and turning them into an identifier for the client.

These are the code samples from the OxyCon 2021 talk on the subject. They use [Pyppeteer](https://pyppeteer.github.io/pyppeteer/), the Python port of Puppeteer, to drive Chromium and show how each of those surfaces can be read — and how browser parameters such as the time zone are configured when an automated browser should present a coherent, consistent environment.

The samples are a teaching aid rather than a library: short scripts, one idea each, pinned to the Chromium revision the talk used.

## Setup

Tested with python3.8

Requirements:
```
pip install -r requirements.txt
```

Timezone mocking will not work with the default chromium revision, so you need
to export this environment variable:
```
PYPPETEER_CHROMIUM_REVISION=747023
```

Proxy authentication info is contained in `proxy_auth.py` files:
```python
PROXY_URL = "http://pr.oxylabs.io:8000"
PROXY_USERNAME = "user"
PROXY_PASSWORD = "password"
```
Change these constants to your credentials.

## Practical use cases

| Use case | What the samples show |
| --- | --- |
| Reading the navigator surface | The properties a page can query before any interaction |
| Screen and viewport | How window geometry differs between headless and headful runs |
| Time zone configuration | Why the pinned Chromium revision is needed for time zone mocking |
| Canvas and WebGL surfaces | Where rendering differences come from across machines |
| Driving Chromium from Python | Pyppeteer's API for launching a browser and evaluating JavaScript |
| Routing through a proxy | Credentials supplied through `proxy_auth.py` |

## Why choose Oxylabs?

- **One of the largest proxy pools on the market:** 175M+ residential IPs across 195 countries, with country, city, state, ZIP, ASN and coordinate-level targeting.
- **Protocols you already use:** HTTP, HTTPS, SOCKS5 over TCP and UDP, and HTTP/3 over MASQUE, authenticated with a username and password or by whitelisting your IP.
- **Stability you can plan around:** an average 99.95% success rate on residential traffic, with 24/7 system maintenance by in-house engineers.
- **Ethically sourced:** the residential pool is built from informed, consenting participants, and Oxylabs is a founding member of the Ethical Web Data Collection Initiative.
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What is the difference between active and passive fingerprinting?

Passive fingerprinting uses what the client sends anyway — headers, TLS handshake details, IP address. Active fingerprinting runs code in the page to measure things the client never volunteered, such as canvas output or the font list.

### Why is a specific Chromium revision pinned?

Because time zone mocking does not work with the revision Pyppeteer downloads by default. Exporting `PYPPETEER_CHROMIUM_REVISION=747023` gets the build the samples were written against.

### Is Pyppeteer still the right choice today?

For reproducing this 2021 talk, yes — the samples are written for it. For new work, Playwright for Python is maintained more actively and covers the same ground.

### Where do the proxy credentials go?

Into `proxy_auth.py`, as the constants shown above. They are read by the samples that route traffic through a proxy; the rest run against your own connection.

### How does this relate to Oxylabs products?

The samples are educational. In production, the browser environment and the exit nodes are what [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877) and [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877) provide as a managed service.

## Learn more

- [Agent Browser](https://oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877) — managed browser sessions, and its [documentation](https://developers.oxylabs.io/products/agent-browser?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877)
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877) — exit nodes, session control and location targeting
- [fingerprinting_tactics_webinar](https://github.com/oxylabs/fingerprinting_tactics_webinar) — the follow-up samples, with Playwright alongside Pyppeteer
- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877) — managed fetching and rendering, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877)
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=oxycon2021-active-fingerprinting-pyppeteer&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
