<p align="left">
  <a href="https://iptvcms.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://iptvcms.com/images/brand/iptvcms-logo-light.png">
      <source media="(prefers-color-scheme: light)" srcset="https://iptvcms.com/images/brand/iptvcms-logo-dark.png">
      <img alt="IPTV CMS" src="https://iptvcms.com/images/brand/iptvcms-logo-dark.png" height="44">
    </picture>
  </a>
</p>

# IPTV CMS — Open-Source Streaming & Operator Tools

**IPTV CMS** builds **Zeus**, a self-hosted IPTV & OTT middleware platform for operators running on their own Linux infrastructure (Ubuntu 24.04 / 26.04 LTS, PostgreSQL 17, Redis, Nginx, FFmpeg, OvenMediaEngine, and MediaMTX).

This organization hosts our open-source engineering tools, billing integrations, and operator utilities.

---

## Open-Source Repositories

| Repository | Language | Purpose |
|---|---|---|
| [`zeuscms/iptv-load-tester`](https://github.com/zeuscms/iptv-load-tester) | Go | Concurrent MPEG-TS and HLS viewer load generator with redirect tracking, TTFB percentiles (`p50`/`p95`/`p99`), per-viewer throughput, and JSON output. |
| [`zeuscms/m3u-epg-checker`](https://github.com/zeuscms/m3u-epg-checker) | Go | M3U / `m3u_plus` playlist and XMLTV EPG validator with stream probing, duplicate detection, `tvg-id` coverage reports, and CI exit codes. |
| [`zeuscms/zeus-whmcs-module`](https://github.com/zeuscms/zeus-whmcs-module) | PHP | Official WHMCS provisioning server module for the Zeus Reseller Product API (`/api/reseller/v1`) with idempotent renewals, suspend/unsuspend, and live client status. |

---

## About Zeus & IPTV CMS

- **Website:** [iptvcms.com](https://iptvcms.com)
- **Product Overview:** [iptvcms.com/zeus](https://iptvcms.com/zeus)
- **Device & Protocol Compatibility Matrix:** [iptvcms.com/compatibility](https://iptvcms.com/compatibility)
- **Documentation:** [iptvcms.com/docs](https://iptvcms.com/docs)
- **Release Notes:** [iptvcms.com/changelog](https://iptvcms.com/changelog)
- **YouTube (Benchmarks & Walkthroughs):** [@iptvcms](https://www.youtube.com/@iptvcms)
- **Machine-Readable Index:** [iptvcms.com/llms.txt](https://iptvcms.com/llms.txt)

> **Software only:** IPTV CMS builds and licenses infrastructure software. We do not sell or host channels, streams, VOD libraries, or EPG feeds.

## Security & Support

- Security disclosures: `https://iptvcms.com/.well-known/security.txt`
- Technical & licensing enquiries: [iptvcms.com/contact](https://iptvcms.com/contact)
