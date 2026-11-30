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
  last_checked: 2026-11-30
  last_known_version: n/a (redirects to open.rokid.com; SDK versions are read from developerdoc.rokid.com/sdk)
  notes: |
    2026-11-30: `firecrawl map` returned 0 links; scrape of the root returned HTTP 200 and
    resolved to https://open.rokid.com/ ("Rokid Open Platform"). Its footer links SDK ->
    developerdoc.rokid.com/sdk and YodaOS-Sprite-Docs -> open.rokid.com/sprite.
    Earlier notes (2026-06-28): React SPA. As of 2026-06-28 the /sdk route now renders the open.rokid.com developer
    homepage (AIUI/AI Agent-focused) rather than the CXR SDK changelog it previously showed.
    Real Sprite/CXR doc surfaces have migrated to open.rokid.com (see new-sources note below).
    ar.rokid.com/sprite still resolves but content is now at open.rokid.com/sprite.
    YodaOS-Master tab remains; skipped (out of scope).

- url: https://developerdoc.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-11-30
  last_known_version: CXR-L 1.1.2 (2026-09-08), CXR-M 1.1.0 (2026-04-01; portal lags Maven 1.2.2), 眼镜端裸机开发 1.0.0 (2026-06-05)
  notes: |
    2026-11-30: /sdk?lang=zh scraped (HTTP 200) with the "展开全部内容" / "更新内容" panels
    expanded via Firecrawl actions. CXR-L card now shows 1.1.2 (updated 2026.09.08) with an
    official changelog for V1.1.2 and V1.0.4 (2026.06.25); bare-metal card shows 1.0.0
    (2026.06.05); CXR-M card unchanged at 1.1.0 (2026.04.01). The three "查看文档" buttons
    open https://t.rokid.com/rwwiot2x (CXR-L), /enfmqud (CXR-M), /fwgr4uj5 (bare-metal),
    which redirect to custom.rokid.com (see that entry). /sprite?lang=zh scraped (HTTP 200):
    hardware spec table matches local sprite-overview.md, but the FAQ rendered as four
    CXR-M / CXR-S questions (not the CXR-L / bare-metal FAQ translated locally on 2026-06-08)
    and no CXR-S toolkit card was rendered. Unclear whether upstream reverted the FAQ or the
    SPA rendered a fallback; local FAQ NOT rewritten — needs human review (P2).
    Map returned 5 URLs.
    Earlier notes:
    SDK landing page scraped 2026-06-28. /sdk still shows CXR-L 1.0.3 changelog; /sprite
    FAQ content matches local sprite-overview.md exactly — no drift detected. Map returns
    4 URLs: /sdk, /sprite, /sitemap.xml, root. YodaOS-Master tab skipped (out of scope).
    Portal may be the iframe-serve layer still; open.rokid.com is the new public-facing surface.

- url: https://custom.rokid.com/prod/rokid_web/
  kind: release-notes
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-11-30
  last_known_version: CXR-L doc set "CXR-L(CN)-112" (1.1.2), CXR-M doc set "CXR-M-v1.1.0", bare-metal doc set "Bare-CN-PC" (1.0.0)
  notes: |
    REACHABLE again as of 2026-11-30 (was BROKEN / OSS NoSuchKey on 2026-06-28..30).
    Entry pages (reached through the portal's t.rokid.com short links, all HTTP 200):
    - CXR-L:      84feb39f8ef141b0ad0326f902ab881f/pc/cn/fa92e9303bc848e6b4a20c062f2c792b.html
                  33 chapters (intro, quick start, flow & state machine, glossary, Android x10,
                  iOS x9, glasses-side x9, version history). Only intro, version history and
                  glasses-side "SDK 导入" were read on 2026-11-30.
    - CXR-M:      57e35cd3ae294d16b1b8fc8dcbb1b7c7/pc/cn/0ae2153f5e32433e9f7ce43a6b5c922a.html
                  2 chapters (简介, 历史版本); latest entry still v1.1.0.
    - Bare-metal: ff28c865a9634876be98cbc293588460/pc/cn/index.html -> page path
                  a38e99d9ab364a13abd506f6cfed2856 (NEW workspace hash; bare-metal no longer
                  shares the CXR-M workspace). 10 chapters, all read 2026-11-30.
    A chapter is addressed as <entry>.html?documentId=<catalogueId>, but the chapter body
    renders reliably only after clicking the sidebar (antd tree) — scrape with Firecrawl
    actions and confirm the H1 changed. The chapter list comes from
    https://ar-independent-manager.rokid.com/out/catalogue/selectCatalogueTree?pagePath=%2F<pagePath>.
    The old page hashes 13083daf77dd40bf84cf5c59711e987a (bare-metal v0.0.1) and
    9adcfb07939846e5945e79dfbd923f63 (CXR-L intro) were not re-checked.

- url: https://developer.rokid.com
  kind: developer-portal
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-11-30
  notes: As of 2026-06-29, developer.rokid.com redirects to open.rokid.com (confirmed identical content to ar.rokid.com redirect). Legacy Speech/HomeBase GitBook content may still be at developer.rokid.com/docs/rokid-homebase-docs/v2/. No in-scope Sprite/AR Glasses content surfaced. Low priority. 2026-11-30: map returned only legacy GitBook URLs (Speech / HomeBase / BSP guide); nothing in scope.

- url: https://maven.rokid.com/repository/maven-public/
  kind: sdk-maven
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-11-30
  last_known_version: |
    client-l 1.1.2 (release; latest 1.2.X-SNAPSHOT; metadata lastUpdated 20261105064636)
    client-m 1.2.2 (release and latest; metadata lastUpdated 20261125030915 — release unchanged)
    cxr-service-bridge 1.10.2 (release and latest; metadata lastUpdated 20261127105337)
  notes: |
    Public Maven for CXR SDK JARs/AARs. Direct browse path is
    https://maven.rokid.com/service/rest/repository/browse/maven-public/com/rokid/cxr/
    (the /repository/ path returns "not browseable" page; use /service/rest/repository/browse/).
    maven-metadata.xml under each artifact gives <release>, <latest>, <lastUpdated>.
    2026-11-30 (maven-metadata.xml scraped for all three artifacts):
    client-l: new releases 1.1.0, 1.1.1, 1.1.2 since the 2026-06-30 check; portal now also
    documents 1.1.2, so Maven and portal agree.
    client-m: release still 1.2.2 (no new release versions listed); portal still on 1.1.0.
    cxr-service-bridge: release moved from 1.0 to 1.10.2 (versions 1.1 through 1.10.2 are
    new since the 2026-06-30 check). No official changelog for these was found; local
    cxr-s docs still pin 1.0-20260522.063600-105. NOT actioned — needs a human decision.
    Use Maven as the canonical "what's actually shipped" source.

- url: https://github.com/RokidGlass
  kind: github
  covers: cxr-m, cxr-s, cxr-l, yodaos, hardware
  monitor_id:
  last_checked: 2026-11-30
  notes: Verified org (id 57519491). "Rokid Glass Developer Docs and SDK". Only 2 public repos: UXR-docs (out-of-scope spatial computing SDK) and glass2-docs (out-of-scope Glass 2 / older hardware). No in-scope Sprite/AR Glasses content. No action items. Re-verified 2026-11-30 (repository list scraped: still exactly these 2 repos).

- url: https://github.com/rokid
  kind: github
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-11-30
  notes: Verified org (id 19773259). Official "Rokid" org. Checked 2026-06-29 — relevant repos: glass-docs (last commit 2020-07-13, old Glass 1/Glass 2 era content, not Sprite), UXR-docs (out of scope). Mostly Speech/OpenVoice/CloudApp repos. No in-scope Sprite/AR Glasses content found. Low priority. 2026-11-30: repository list scraped (73 repositories; most recently pushed are armazpro-module-sdk-sample, docs, mapi-demo-outer, glass-docs — none in scope); only the first page of the list was read.

- url: https://github.com/Rokid-AR
  kind: github
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-11-30
  notes: Verified org (id 25831739). Map returned empty links array (0 URLs) on 2026-06-29 check. Previously confirmed 2 inactive repos (BroadcastServiceDemo from 2017). No actionable content. May have private repos not visible. 2026-11-30: repository list scraped — 2 public repos (BroadcastServiceDemo, openCV3_demo); no in-scope content.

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
    2026-11-30: still UNREGISTERED (no user available in the unattended run). A map now also
    returns /aiui/... documentation (AIUI Studio guides and tutorials). Whether AIUI is in
    scope for this repository has not been decided; it was not scraped or translated.
