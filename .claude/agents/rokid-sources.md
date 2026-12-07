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
  last_checked: 2026-12-07
  last_known_version: n/a (redirects to open.rokid.com homepage; see developerdoc.rokid.com entry)
  notes: |
    2026-12-07: scrape of /sdk again returned HTTP 200 with final URL https://open.rokid.com/
    (unchanged behaviour).
    2026-12-04: map returned 0 links; scrape of /sdk returned HTTP 200 with final URL
    https://open.rokid.com/ (AIUI-focused homepage, no SDK changelog).
    React SPA. As of 2026-06-28 the /sdk route now renders the open.rokid.com developer
    homepage (AIUI/AI Agent-focused) rather than the CXR SDK changelog it previously showed.
    Real Sprite/CXR doc surfaces have migrated to open.rokid.com (see new-sources note below).
    ar.rokid.com/sprite still resolves but content is now at open.rokid.com/sprite.
    YodaOS-Master tab remains; skipped (out of scope).

- url: https://developerdoc.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-12-07
  last_known_version: CXR-L 1.1.2 (2026-09-08), CXR-M 1.1.0 (2026-04-01, business-contact only; Maven 1.2.2), 眼镜端裸机开发 1.0.0 (2026-06-05)
  notes: |
    2026-12-07: /sdk?lang=zh and /sprite?lang=zh re-scraped live (HTTP 200). SDK cards,
    versions, dates and changelog text identical to the 2026-12-04 read. On /sprite the
    CXR-L toolkit card text differs from the older local wording (local updated), and the
    page shows cards for CXR-L, CXR-M and bare-metal only. The t.rokid.com short links
    below were not re-resolved on 2026-12-07.
    2026-12-04: /sdk?lang=zh scraped live. Cards are collapsed by default: the quick-start
    panel opens via button[class*=quickstart_toggle], the changelog via
    button[class*=changelog_toggle] (use a Firecrawl executeJavascript action to click).
    "查看文档" buttons call window.open with short links: CXR-L https://t.rokid.com/rwwiot2x,
    CXR-M https://t.rokid.com/enfmqud, bare-metal https://t.rokid.com/fwgr4uj5 (these
    redirect to the custom.rokid.com workspaces listed below).
    /sprite?lang=zh scraped live: About text and spec table unchanged; FAQ now renders four
    CXR-M/CXR-S questions (local sprite-overview.md keeps the 2026-06-08 eight-question set).
    Older notes follow.
    SDK landing page scraped 2026-06-28. /sdk still shows CXR-L 1.0.3 changelog; /sprite
    FAQ content matches local sprite-overview.md exactly — no drift detected. Map returns
    4 URLs: /sdk, /sprite, /sitemap.xml, root. YodaOS-Master tab skipped (out of scope).
    Portal may be the iframe-serve layer still; open.rokid.com is the new public-facing surface.

- url: https://custom.rokid.com/prod/rokid_web/
  kind: release-notes
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-07
  last_known_version: CXR-L docs 1.1.2, CXR-M docs 1.1.0, bare-metal docs 1.0.0
  notes: |
    2026-12-07: re-scraped live (HTTP 200): CXR-L intro, version history, Android and
    glasses-side "SDK 导入" chapters, CXR-M intro, bare-metal intro; chapter trees
    re-enumerated (CXR-L 38 nodes / 33 leaves, bare-metal 10 chapters). No change versus
    the 2026-12-04 read. Leaf-only enumeration works best: expand every
    .ant-tree-switcher_close first, then click only nodes with .ant-tree-switcher-noop.
    REACHABLE again as of 2026-12-04 (HTTP 200 via Firecrawl scrape, --wait-for 12000).
    Workspaces and entry pages:
    - CXR-L (+ glasses-side CXR-S chapters): 84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html
      (38 tree nodes / 33 leaf chapters: intro, quick start, flow + state machine, glossary,
      Android x10, iOS x9, glasses-side x9, version history)
    - CXR-M: 57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/0ae2153f5e32433e9f7ce43a6b5c922a.html
      (only 2 chapters remain: 简介, 历史版本; SDK is business-contact only)
    - Bare-metal (NEW workspace): ff28c865a9634876be98cbc293588460/pc/cn/index.html
      (10 chapters; v1.0.0)
    The site is an SPA: chapters are addressed as <entry>.html?documentId=<id>. The left
    tree is an ant-tree with no <a> links, so map/crawl find nothing; enumerate chapters by
    clicking .ant-tree-node-content-wrapper nodes in an executeJavascript action and reading
    location.href, then scrape each ?documentId= URL directly.
    Historical note — BROKEN as of 2026-06-28. Both previously valid workspace hashes returned OSS NoSuchKey:
    - 57e35cd3ae294d16b1b8fc8dcbb1b7c7 (CXR-M / CXR-S / 眼镜端裸机开发): NoSuchKey 6A408F766EB57F3436AE9E82
    - 84feb39f8ef141b0ad0326f902ab881f (CXR-L): NoSuchKey 6A408F1CC38F5534389093AE
    The OSS bucket (rokid-ar-platform.oss-cn-hangzhou.aliyuncs.com) no longer contains these
    workspace keys. Detail docs appear to have been migrated. New workspace hashes unknown.
    Root path returns HTTP 415. Monitor candidate removed — source is not reachable.

- url: https://developer.rokid.com
  kind: developer-portal
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-07
  notes: 2026-12-07 scrape returned HTTP 200 with final URL https://open.rokid.com/ (unchanged). As of 2026-06-29, developer.rokid.com redirects to open.rokid.com (confirmed identical content to ar.rokid.com redirect). Legacy Speech/HomeBase GitBook content may still be at developer.rokid.com/docs/rokid-homebase-docs/v2/. No in-scope Sprite/AR Glasses content surfaced. Low priority.

- url: https://maven.rokid.com/repository/maven-public/
  kind: sdk-maven
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-07
  last_known_version: |
    client-l 1.1.2 (release; latest 1.2.X-SNAPSHOT; metadata lastUpdated 20261105064636; releases 1.1.0, 1.1.1, 1.1.2 added since 1.0.4; portal documents 1.1.2)
    client-m 1.2.2 (release; metadata lastUpdated 20261125030915 — release list unchanged)
    cxr-service-bridge 1.11 (release; metadata lastUpdated 20261203120133; 1.11 is new since the 2026-12-04 read, which saw 1.10.4; releases 1.1 through 1.11 added since 1.0; no changelog found on the portal)
  notes: |
    Public Maven for CXR SDK JARs/AARs. Direct browse path is
    https://maven.rokid.com/service/rest/repository/browse/maven-public/com/rokid/cxr/
    (the /repository/ path returns "not browseable" page; use /service/rest/repository/browse/).
    maven-metadata.xml under each artifact gives <release>, <latest>, <lastUpdated>.
    client-l: 1.0.4 is the new release (verified 2026-06-28 from maven-metadata.xml
    lastUpdated 20260625070819). Portal still shows 1.0.3 changelog. Official changelog pending.
    client-m: 1.2.2 unchanged since 2026-06-09. Portal still on 1.1.0.
    cxr-service-bridge: 1.0 unchanged since 2026-05-22.
    Use Maven as the canonical "what's actually shipped" source.
    2026-12-04: the three lines above (client-l 1.0.4 / client-m / cxr-service-bridge 1.0)
    are historical; current values are in last_known_version. client-l 1.1.1 and 1.1.2 POMs
    depend on cxr-service-bridge 1.0-20260715.121510-107, kotlin-stdlib 1.9.0, gson 2.10.1,
    kotlinx-coroutines-android 1.9.0. maven-metadata.xml and .pom files scrape cleanly with
    `firecrawl scrape <url> --format rawHtml`.
    2026-12-07: client-l and client-m metadata unchanged (lastUpdated 20261105064636 and
    20261125030915). cxr-service-bridge 1.11 published: POM declares aar packaging and no
    dependencies; browse index lists cxr-service-bridge-1.11.aar at 1151003 bytes. The AAR
    has not been downloaded or examined.

- url: https://github.com/RokidGlass
  kind: github
  covers: cxr-m, cxr-s, cxr-l, yodaos, hardware
  monitor_id:
  last_checked: 2026-12-07
  notes: Re-checked 2026-12-07 (repository list scraped, still 2 repos, both out of scope). Verified org (id 57519491). "Rokid Glass Developer Docs and SDK". Only 2 public repos: UXR-docs (out-of-scope spatial computing SDK) and glass2-docs (out-of-scope Glass 2 / older hardware). No in-scope Sprite/AR Glasses content. No action items.

- url: https://github.com/rokid
  kind: github
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-07
  notes: Re-checked 2026-12-07 (repository list scraped, 73 repos; most recently updated are armazpro-module-sdk-sample on 2026-08-14 and docs on 2026-03-28, neither examined and neither identified as Sprite content). Verified org (id 19773259). Official "Rokid" org. Checked 2026-06-29 — relevant repos: glass-docs (last commit 2020-07-13, old Glass 1/Glass 2 era content, not Sprite), UXR-docs (out of scope). Mostly Speech/OpenVoice/CloudApp repos. No in-scope Sprite/AR Glasses content found. Low priority.

- url: https://github.com/Rokid-AR
  kind: github
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-07
  notes: Re-checked 2026-12-07 (repository list scraped, 2 repos, last updated 2017). Verified org (id 25831739). Map returned empty links array (0 URLs) on 2026-06-29 check. Previously confirmed 2 inactive repos (BroadcastServiceDemo from 2017). No actionable content. May have private repos not visible.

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
