# Awesome Web Scraping & Proxy Engineering Tools

A clean, affiliate-free curated list of open-source web scraping frameworks, headless/stealth browsers, HTTP clients, and proxy diagnostic tools.

## Contents

- [Python Scraping Frameworks](#python-scraping-frameworks)
- [JavaScript / TypeScript Scraping](#javascript--typescript-scraping)
- [Stealth & Antidetect Automation](#stealth--antidetect-automation)
- [Proxy Testing, Diagnostics & Management](#proxy-testing-diagnostics--management)
- [Residential Proxy Networks](#residential-proxy-networks)
- [Integration Guides](#integration-guides)

## Python Scraping Frameworks

- [Scrapy](https://github.com/scrapy/scrapy) — Fast high-level web crawling & scraping framework for Python.
- [curl_cffi](https://github.com/lexiforest/curl_cffi) — Python binding for curl-impersonate supporting browser TLS/JA3 & HTTP/2 fingerprints.
- [Beautiful Soup](https://www.crummy.com/software/BeautifulSoup/) — Classic HTML/XML parser for Python.
- [Selectolax](https://github.com/rushter/selectolax) — Ultra-fast HTML5 parser using Modest and Lexbor engines.
- [serp-geo-rank-tracker](https://github.com/voltYazilim/serp-geo-rank-tracker) — Multi-country & city-targeted localized page and SERP verifier.

## JavaScript / TypeScript Scraping

- [Crawlee](https://github.com/apify/crawlee) — Reliable web scraping and browser automation library for Node.js.
- [Playwright](https://github.com/microsoft/playwright) — Cross-browser automation for Chromium, Firefox, and WebKit.
- [Puppeteer](https://github.com/puppeteer/puppeteer) — Node.js API to control Chrome/Chromium over DevTools Protocol.
- [Cheerio](https://github.com/cheeriojs/cheerio) — Fast, flexible jQuery-style HTML parser for Node.js.
- [playwright-residential-proxy-starter](https://github.com/voltYazilim/playwright-residential-proxy-starter) — Sticky/rotating Playwright & Scrapy templates with 60–80% media bandwidth blocking.

## Stealth & Antidetect Automation

- [nodriver](https://github.com/ultrafunkamsterdam/nodriver) — Async CDP-native Chromium automation without Selenium/WebDriver flags.
- [Camoufox](https://github.com/daijro/camoufox) — Open-source anti-detect Firefox build with C++-level fingerprint spoofing.
- [nodriver-stealth-scraper](https://github.com/voltYazilim/nodriver-stealth-scraper) — Geo-aligned stealth Playwright/nodriver starter with WebRTC leak protection.
- [antidetect-proxy-manager](https://github.com/voltYazilim/antidetect-proxy-manager) — Bulk unique-session sticky SOCKS5 list generator for Octo Browser, AdsPower, Dolphin{anty}, GoLogin & Multilogin.

## Proxy Testing, Diagnostics & Management

- [HasProxy Globe IP Changer](https://github.com/voltYazilim/globe-ip-changer-extension) — Open-source Chrome & Firefox MV3 proxy switcher with interactive 3D Earth globe, 200+ countries, sticky sessions, auto port rotation, and WebRTC leak guard.
- [HasProxy Switcher & WebRTC Guard](https://github.com/voltYazilim/hasproxy-browser-extension) — Multi-profile Chrome/Edge/Firefox MV3 HTTP(S)/SOCKS5 switcher ([Firefox AMO](https://addons.mozilla.org/en-US/firefox/addon/hasproxy-switcher-webrtc-guard/)).
- [HasProxy MCP Server](https://github.com/voltYazilim/hasproxy-mcp) — Zero-dependency stdio MCP server (`npx -y hasproxy-mcp`, [Verified Official on Glama.ai](https://glama.ai/mcp/servers/voltYazilim/hasproxy-mcp)) for Claude Desktop and Cursor.
- [proxy-string-kit](https://github.com/voltYazilim/proxy-string-kit) ([JS/TS](https://github.com/voltYazilim/proxy-string-kit-js)) — Zero-dependency Python & Node.js proxy format parser, normalizer, and geo/sticky generator.

- [socks5-udp-checker](https://github.com/voltYazilim/socks5-udp-checker) — Zero-dependency RFC 1928 SOCKS5 TCP + UDP proxy checker (WebRTC STUN `:19302`, QUIC/HTTP3 `:443`, UDP DNS `:53`).
- [proxy-checker-cli](https://github.com/voltYazilim/proxy-checker-cli) — Concurrent Python & Node.js HTTP(S)/SOCKS5 proxy checker and latency tester.
- [HasProxy Online Proxy Checker](https://hasproxy.com/en/tools/proxy-checker) — Free browser-based bulk checker (up to 200 proxies, no login).
- [HasProxy HTTP Header Leak Checker](https://hasproxy.com/en/tools/header-checker) — Inspect proxy anonymity and forwarded header leaks.
- [HasProxy IP Rotation Test](https://hasproxy.com/en/tools/rotation-test) — Verify rotating vs sticky IP sessions.
- [HasProxy IP & ASN Lookup](https://hasproxy.com/en/tools/ip-lookup) — Check ASN, ISP, geolocation, and IP type.

## Residential Proxy Networks

- [HasProxy](https://hasproxy.com) — Residential (`$1/GB`, SOCKS5 UDP + US state/city/ASN), Premium Residential (`$3/GB`, 60M+ pool, up to 7-day sticky), and Unlimited Residential (`5 Mbps–1 Gbps`, SOCKS5 UDP on `:32123`), never-expiring GB, no KYC, card & crypto (+5% bonus).
- [FlashIP](https://www.flaship.com/?r=market) — 90M+ real exclusive IPs across 195+ countries and regions (99.9% uptime): static residential, static datacenter, dynamic residential and dynamic mobile proxies for scraping, QA and market research.

## Integration Guides

- [Octo Browser](https://hasproxy.com/en/integrations/octo-browser) · [Nodriver](https://hasproxy.com/en/integrations/nodriver) · [Playwright](https://hasproxy.com/en/integrations/playwright) · [Scrapy](https://hasproxy.com/en/integrations/scrapy) · [AdsPower](https://hasproxy.com/en/integrations/adspower) · [Dolphin{anty}](https://hasproxy.com/en/integrations/dolphin-anty) · [GoLogin](https://hasproxy.com/en/integrations/gologin) · [Multilogin](https://hasproxy.com/en/integrations/multilogin) · [SOCKS5 UDP & Protocols Reference](https://hasproxy.com/en/protocols)
