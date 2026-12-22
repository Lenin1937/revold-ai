# Architecture (public overview)

High-level REVOLD AI public map. Credentials, private hosts, and deploy trees stay out of this repository.

```text
Users / agents
   │
   ▼
HTTPS  https://revold.app
   ├─ product, about, docs, blog, disclaimer
   ├─ /feed/  sitemap_index.xml
   └─ public catalogs (llms.txt, ai.txt)
   │
   ▼
WordPress product site
   ├─ public documentation
   └─ network links to AIR RISE INC, REVOLD Club, and REVOLD Blog
```

## Design choices

1. **Public HTTPS first** — cite the live host, not private addresses.
2. **Official URLs only** — BACKLINKS.md is the directory.
3. **No secrets in git** — credentials stay out of this tree.

## Related public surface

| Resource | URL |
|----------|-----|
| Homepage | https://revold.app/ |
| About | https://revold.app/about-us/ |
| GitHub | https://github.com/Lenin1937/revold-ai |
| GitHub Pages | https://lenin1937.github.io/revold-ai/ |
| Publisher / network | https://airriseinc.com/ |

See also [ABOUT.md](../ABOUT.md) and [BACKLINKS.md](../BACKLINKS.md).
