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
  last_checked: 2026-12-24
  last_known_version: CXR-L 1.1.2 (as rendered at open.rokid.com/sdk?lang=zh on 2026-12-24)
  notes: |
    2026-12-24: ar.rokid.com returns HTTP 301 to https://open.rokid.com/. Scraped ar.rokid.com/sdk via
    Firecrawl: renders the open.rokid.com homepage (Spatial Joy 2026 banner, Products, Operating
    Systems, AIUI Studio). Homepage YodaOS-Sprite block links CXR-L (t.rokid.com/uwxdzi51), CXR-S
    (custom.rokid.com 57e35cd3.../pc/us/3fe1c87b945245bf8b6c50393f4da7b6.html, "Version 1.0", brief
    matches local cxr-s/brief.md) and bare-metal (ff28c865.../pc/us/index.html). YodaOS-Master block
    skipped (out of scope). Earlier notes follow.
    React SPA. As of 2026-06-28 the /sdk route now renders the open.rokid.com developer
    homepage (AIUI/AI Agent-focused) rather than the CXR SDK changelog it previously showed.
    Real Sprite/CXR doc surfaces have migrated to open.rokid.com (see new-sources note below).
    ar.rokid.com/sprite still resolves but content is now at open.rokid.com/sprite.
    YodaOS-Master tab remains; skipped (out of scope).

- url: https://developerdoc.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-12-24
  last_known_version: CXR-L 1.1.2 (2026-09-08), CXR-M 1.1.0 (2026-04-01; portal lags Maven 1.2.2), 眼镜端裸机开发 1.0.0 (2026-06-05)
  notes: |
    2026-12-24: /sdk re-scraped (npx firecrawl-cli; changelogs left collapsed) — card versions and
    dates unchanged from 2026-12-17. /sprite re-scraped and diffed against yodaos/docs/sprite-overview.md:
    spec table unchanged; CXR-L card wording changed; toolkit cards are CXR-L, CXR-M, bare-metal (no
    CXR-S card); FAQ now shows 4 CXR-M / CXR-S questions instead of the 8 CXR-L / bare-metal questions
    captured 2026-06-08 (same result at open.rokid.com/sprite?lang=zh). Local file updated.
    2026-12-17: /sdk scraped live (collapsed changelogs expanded via Firecrawl actions). CXR-L card
    now 1.1.2 with changelog entries V1.1.2 (2026.09.08) and V1.0.4 (2026.06.25); bare-metal card now
    1.0.0 (2026.06.05); CXR-M unchanged at 1.1.0 and marked business-contact only. The three
    "查看文档" buttons open t.rokid.com short links: rwwiot2x (CXR-L), enfmqud (CXR-M),
    fwgr4uj5 (bare-metal), which redirect to custom.rokid.com. /sprite scraped; not diffed in detail.
    Earlier notes follow.
    SDK landing page scraped 2026-06-28. /sdk still shows CXR-L 1.0.3 changelog; /sprite
    FAQ content matches local sprite-overview.md exactly — no drift detected. Map returns
    4 URLs: /sdk, /sprite, /sitemap.xml, root. YodaOS-Master tab skipped (out of scope).
    Portal may be the iframe-serve layer still; open.rokid.com is the new public-facing surface.

- url: https://custom.rokid.com/prod/rokid_web/
  kind: release-notes
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-24
  notes: |
    2026-12-24: the three landing pages below re-scraped via Firecrawl — versions (CXR-L 1.1.2,
    CXR-M 1.1.0, bare-metal 1.0.0), chapter lists and landing content unchanged from 2026-12-17.
    Sub-chapters still NOT scraped. The page shell's window.relatedVersion ("1.0.6") is the CMS
    shell version, not an SDK version. t.rokid.com short links are not reachable from the run
    environment (proxy 403); the custom.rokid.com URLs were used directly.
    REACHABLE again as of 2026-12-17 (HTTP 200 via the portal's t.rokid.com short links):
    - CXR-L v1.1.2: 84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html
    - CXR-M v1.1.0: 57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/0ae2153f5e32433e9f7ce43a6b5c922a.html
    - 眼镜端裸机开发 v1.0.0: NEW workspace ff28c865a9634876be98cbc293588460/pc/cn/index.html
    Only the three landing pages were read; sub-chapters (CXR-L: quick start, flow and state
    machine, glossary, feature development, version history; bare-metal: quick start, sample,
    UI design spec, feature development) were NOT scraped and are not yet reflected locally.
    Historical note from 2026-06-28 follows.
    BROKEN as of 2026-06-28. Both previously valid workspace hashes return OSS NoSuchKey:
    - 57e35cd3ae294d16b1b8fc8dcbb1b7c7 (CXR-M / CXR-S / 眼镜端裸机开发): NoSuchKey 6A408F766EB57F3436AE9E82
    - 84feb39f8ef141b0ad0326f902ab881f (CXR-L): NoSuchKey 6A408F1CC38F5534389093AE
    The OSS bucket (rokid-ar-platform.oss-cn-hangzhou.aliyuncs.com) no longer contains these
    workspace keys. Detail docs appear to have been migrated. New workspace hashes unknown.
    Root path returns HTTP 415. Monitor candidate removed — source is not reachable.

- url: https://developer.rokid.com
  kind: developer-portal
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-24
  notes: 2026-12-24 — scraped via Firecrawl; renders the same open.rokid.com homepage as ar.rokid.com/sdk (byte-identical markdown). No new in-scope pages. As of 2026-06-29, developer.rokid.com redirects to open.rokid.com (confirmed identical content to ar.rokid.com redirect). Legacy Speech/HomeBase GitBook content may still be at developer.rokid.com/docs/rokid-homebase-docs/v2/. No in-scope Sprite/AR Glasses content surfaced. Low priority.

- url: https://maven.rokid.com/repository/maven-public/
  kind: sdk-maven
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-24
  last_known_version: |
    client-l 1.1.2 (release; latest 1.2.X-SNAPSHOT; metadata lastUpdated 20261105064636; 1.1.0 and 1.1.1 also listed; portal changelog covers 1.1.2 only)
    client-m 1.2.2 (release; metadata lastUpdated 20261125030915 — release unchanged)
    cxr-service-bridge 1.13 (release; metadata lastUpdated 20261214070021; versions 1.1 through 1.13 now listed)
  notes: |
    2026-12-24: all three maven-metadata.xml files re-read (HTTP 200); release, latest, version lists
    and lastUpdated values identical to 2026-12-17.
    2026-12-17: all three maven-metadata.xml files and client-l-1.1.2.pom read live. client-l 1.1.2
    depends on cxr-service-bridge:1.0-20260715.121510-107, kotlin-stdlib 1.9.0, gson 2.10.1,
    kotlinx-coroutines-android 1.9.0. Earlier notes follow.
    Public Maven for CXR SDK JARs/AARs. Direct browse path is
    https://maven.rokid.com/service/rest/repository/browse/maven-public/com/rokid/cxr/
    (the /repository/ path returns "not browseable" page; use /service/rest/repository/browse/).
    maven-metadata.xml under each artifact gives <release>, <latest>, <lastUpdated>.
    client-l: 1.0.4 is the new release (verified 2026-06-28 from maven-metadata.xml
    lastUpdated 20260625070819). Portal still shows 1.0.3 changelog. Official changelog pending.
    client-m: 1.2.2 unchanged since 2026-06-09. Portal still on 1.1.0.
    cxr-service-bridge: 1.0 unchanged since 2026-05-22.
    Use Maven as the canonical "what's actually shipped" source.

- url: https://github.com/RokidGlass
  kind: github
  covers: cxr-m, cxr-s, cxr-l, yodaos, hardware
  monitor_id:
  last_checked: 2026-12-24
  notes: 2026-12-24 — repo list scraped; still 2 public repos (glass2-docs updated 2023-05-07, UXR-docs archived, 2021-09-09), both out of scope. Verified org (id 57519491). "Rokid Glass Developer Docs and SDK". Only 2 public repos: UXR-docs (out-of-scope spatial computing SDK) and glass2-docs (out-of-scope Glass 2 / older hardware). No in-scope Sprite/AR Glasses content. No action items.

- url: https://github.com/rokid
  kind: github
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-24
  notes: 2026-12-24 — repo list scraped (74 repos). Only repo pushed since the last check is halo (2026-12-21), an open-source remote-control project for the 2015 Rokid Alien speaker; armazpro-module-sdk-sample updated 2026-08-14. Neither is Sprite / Rokid Glasses content. Verified org (id 19773259). Official "Rokid" org. Checked 2026-06-29 — relevant repos: glass-docs (last commit 2020-07-13, old Glass 1/Glass 2 era content, not Sprite), UXR-docs (out of scope). Mostly Speech/OpenVoice/CloudApp repos. No in-scope Sprite/AR Glasses content found. Low priority.

- url: https://github.com/Rokid-AR
  kind: github
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-24
  notes: 2026-12-24 — repo list scraped; 2 public repos (BroadcastServiceDemo 2017-06-19, openCV3_demo 2017-02-17), inactive. Verified org (id 25831739). Map returned empty links array (0 URLs) on 2026-06-29 check. Previously confirmed 2 inactive repos (BroadcastServiceDemo from 2017). No actionable content. May have private repos not visible.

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
    2026-12-24: open.rokid.com/sdk?lang=zh now renders the full SDK page (same cards and versions as
    developerdoc.rokid.com/sdk); open.rokid.com/sprite?lang=zh matches developerdoc.rokid.com/sprite.
    Still unregistered.
