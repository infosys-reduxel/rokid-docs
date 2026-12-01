# Rokid Upstream Source Registry

Scout reads this file to know which upstream documentation sources to monitor. Leader and Translator read it for source lookup.

## Schema (per entry)

```
- url: <fully-qualified URL>
  kind: developer-portal | github | release-notes | ota | sdk-maven | other
  covers: cxr-m | cxr-s | cxr-l | yodaos | hardware
  monitor_id: <Firecrawl monitor ID if registered, else empty>
  last_checked: YYYY-MM-DD
  last_known_version: X.Y.Z   # optional
  notes: <one line>
```

## Sources

- url: https://ar.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-12-01
  last_known_version: n/a (redirects to open.rokid.com as of 2026-12-01; see developerdoc.rokid.com for SDK versions)
  notes: |
    React SPA. As of 2026-06-28 the /sdk route now renders the open.rokid.com developer
    homepage (AIUI/AI Agent-focused) rather than the CXR SDK changelog it previously showed.
    Real Sprite/CXR doc surfaces have migrated to open.rokid.com (see new-sources note below).
    ar.rokid.com/sprite still resolves but content is now at open.rokid.com/sprite.
    YodaOS-Master tab remains; skipped (out of scope).

- url: https://developerdoc.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-12-01
  last_known_version: CXR-L 1.1.2 (2026-09-08), CXR-M 1.1.0 (2026-04-01; business-contact only), 眼镜端裸机开发 1.0.0 (2026-06-05)
  notes: |
    2026-12-01: /sdk scraped live (HTTP 200) with all changelog panels expanded. CXR-L card now
    1.1.2 (Android + iOS, changelog V1.1.2 / V1.0.4 / V1.0.3 / V1.0.2 / V1.0.1); bare-metal card
    now 1.0.0. Card data is served from https://ar.rokidcdn.com/developerDoc/prod/SDK/zh-cn.json
    (the SPA falls back to bundled data if that fetch fails). "查看文档" short links:
    CXR-L https://t.rokid.com/rwwiot2x, CXR-M https://t.rokid.com/enfmqud,
    bare-metal https://t.rokid.com/fwgr4uj5. /sprite currently renders the older 4-question
    CXR-M/CXR-S FAQ rather than the CXR-L/bare-metal FAQ in local sprite-overview.md — possibly
    the bundled fallback; not actioned. Earlier notes follow.
    SDK landing page scraped 2026-06-28. /sdk still shows CXR-L 1.0.3 changelog; /sprite
    FAQ content matches local sprite-overview.md exactly — no drift detected. Map returns
    4 URLs: /sdk, /sprite, /sitemap.xml, root. YodaOS-Master tab skipped (out of scope).
    Portal may be the iframe-serve layer still; open.rokid.com is the new public-facing surface.

- url: https://custom.rokid.com/prod/rokid_web/
  kind: release-notes
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-01
  last_known_version: CXR-L doc set 1.1.2 (pages created 2026-09-08), bare-metal doc set 1.0.0 (2026-06-05; two pages revised 2026-08-23 / 2026-08-26), CXR-M doc set 1.1.0
  notes: |
    REACHABLE again as of 2026-12-01 (HTTP 200 via the t.rokid.com short links). Entry pages:
    - CXR-L: 84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html (33 pages)
    - CXR-M: 57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/0ae2153f5e32433e9f7ce43a6b5c922a.html (2 pages)
    - 眼镜端裸机开发: NEW workspace ff28c865a9634876be98cbc293588460/pc/cn/index.html
      (pagePath a38e99d9ab364a13abd506f6cfed2856, 10 pages)
    Page bodies load asynchronously: scrape with a >=10 s wait, or read the backing API
    https://ar-independent-manager.rokid.com/out/catalogue/selectCatalogueTree?pagePath=%2F<pagePath>
    and .../out/document/selectWebDocument/<catalogueId> (Markdown source is in `var markdown`).
    The CXR-L 1.1.2 and bare-metal 1.0.0 sets are NOT yet translated locally (needs human
    review: ~43 pages, CXR-L API re-architecture). Historical note from 2026-06-28 follows.
    Was BROKEN as of 2026-06-28. Both previously valid workspace hashes returned OSS NoSuchKey:
    - 57e35cd3ae294d16b1b8fc8dcbb1b7c7 (CXR-M / CXR-S / 眼镜端裸机开发): NoSuchKey 6A408F766EB57F3436AE9E82
    - 84feb39f8ef141b0ad0326f902ab881f (CXR-L): NoSuchKey 6A408F1CC38F5534389093AE
    The OSS bucket (rokid-ar-platform.oss-cn-hangzhou.aliyuncs.com) no longer contains these
    workspace keys. Detail docs appear to have been migrated. New workspace hashes unknown.
    Root path returns HTTP 415. Monitor candidate removed — source is not reachable.

- url: https://developer.rokid.com
  kind: developer-portal
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-01
  notes: As of 2026-06-29, developer.rokid.com redirects to open.rokid.com (confirmed identical content to ar.rokid.com redirect). Legacy Speech/HomeBase GitBook content may still be at developer.rokid.com/docs/rokid-homebase-docs/v2/. No in-scope Sprite/AR Glasses content surfaced. Low priority.

- url: https://maven.rokid.com/repository/maven-public/
  kind: sdk-maven
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-01
  last_known_version: |
    client-l 1.1.2 (release; latest 1.2.X-SNAPSHOT; metadata lastUpdated 20261105064636 — new since last check: 1.1.0, 1.1.1, 1.1.2; portal also shows 1.1.2)
    client-m 1.2.2 (release; metadata lastUpdated 20261125030915 — release unchanged; portal still 1.1.0)
    cxr-service-bridge 1.10.2 (release; metadata lastUpdated 20261127105337 — new since last check: 1.1 through 1.10.2; undocumented, official docs still pin 1.0-20250519.061355-45; local cxr-s docs NOT updated)
  notes: |
    Public Maven for CXR SDK JARs/AARs. Direct browse path is
    https://maven.rokid.com/service/rest/repository/browse/maven-public/com/rokid/cxr/
    (the /repository/ path returns "not browseable" page; use /service/rest/repository/browse/).
    maven-metadata.xml under each artifact gives <release>, <latest>, <lastUpdated>.
    Versions above verified 2026-12-01 from each artifact's maven-metadata.xml.
    Use Maven as the canonical "what's actually shipped" source.

- url: https://github.com/RokidGlass
  kind: github
  covers: cxr-m, cxr-s, cxr-l, yodaos, hardware
  monitor_id:
  last_checked: 2026-12-01
  notes: Verified org (id 57519491). "Rokid Glass Developer Docs and SDK". Only 2 public repos: UXR-docs (out-of-scope spatial computing SDK) and glass2-docs (out-of-scope Glass 2 / older hardware). No in-scope Sprite/AR Glasses content. No action items.

- url: https://github.com/rokid
  kind: github
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-01
  notes: Verified org (id 19773259). Official "Rokid" org. Checked 2026-06-29 — relevant repos: glass-docs (last commit 2020-07-13, old Glass 1/Glass 2 era content, not Sprite), UXR-docs (out of scope). Mostly Speech/OpenVoice/CloudApp repos. No in-scope Sprite/AR Glasses content found. Low priority.

- url: https://github.com/Rokid-AR
  kind: github
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-01
  notes: Verified org (id 25831739). Map returned empty links array (0 URLs) on 2026-06-29 check. Previously confirmed 2 inactive repos (BroadcastServiceDemo from 2017). No actionable content. May have private repos not visible.

## New sources discovered (pending user approval to add to registry)

- url: https://open.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  status: UNREGISTERED — requires user approval
  notes: |
    Discovered 2026-06-28. ar.rokid.com/sdk now renders a new AIUI-focused homepage that
    links to open.rokid.com/sdk and open.rokid.com/sprite as the canonical developer portal.
    open.rokid.com/sprite?lang=zh was scraped 2026-06-28 — content matches developerdoc.rokid.com/sprite
    exactly (same FAQ, same spec table). open.rokid.com/sdk?lang=zh returns only SPA shell.
    Map returned 4 URLs: root, /sdk?lang=zh, /sprite?lang=zh, /academy.
    /academy hosts the "乐奇学院" (Rokid Academy) learning platform with CXR-L and Glasses
    development courses (in scope) alongside UXR 3.0 (out of scope) and AIUI courses.
    YodaOS-Master content linked from open.rokid.com/master — skipped (out of scope).
    Suggest registering open.rokid.com as the canonical replacement for ar.rokid.com.
