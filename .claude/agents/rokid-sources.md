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
  last_checked: 2026-12-20
  last_known_version: CXR-L 1.1.2 (per developerdoc.rokid.com/sdk, read 2026-12-20)
  notes: |
    2026-12-20: map returns 0 links; root and /sdk both render the open.rokid.com developer
    homepage (Spatial Joy 2026 banner, AIUI Studio). The YodaOS-Sprite card links to
    open.rokid.com/sprite, CXR-L (t.rokid.com short link), CXR-S (custom.rokid.com workspace
    57e35cd3...) and BMP / bare-metal (custom.rokid.com workspace ff28c865a9634876be98cbc293588460).
    YodaOS-Master card and its SDK links skipped (out of scope).

- url: https://developerdoc.rokid.com
  kind: developer-portal
  covers: cxr-m, cxr-s, cxr-l, yodaos
  monitor_id:
  last_checked: 2026-12-20
  last_known_version: CXR-L 1.1.2 (updated 2026.09.08), CXR-M 1.1.0 (updated 2026.04.01, business-contact only), 眼镜端裸机开发 1.0.0 (updated 2026.06.05)
  notes: |
    2026-12-20: map returns /sdk, /sprite and their ?lang=en variants. /sdk is now an
    "SDK 选型速览" comparison (CXR-L / CXR-M / 眼镜端裸机开发) and no longer carries an inline
    changelog. /sprite FAQ has reverted to four CXR-M / CXR-S questions; the CXR-L and
    bare-metal Q&As that local yodaos/docs/sprite-overview.md carries are gone upstream.
    YodaOS-Master tab skipped (out of scope).
    DETECTED BUT NOT YET ACTIONED (2026-12-20 cycle stopped for human review): local docs
    still pin CXR-L 1.0.4 and bare-metal 0.0.1.

- url: https://custom.rokid.com/prod/rokid_web/
  kind: release-notes
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-20
  last_known_version: CXR-L docs 1.1.2 (Android client-l 1.1.2 recommended, doc baseline 1.1.0; iOS RGCxrClient 1.1.1.1), bare-metal docs 1.0.0
  notes: |
    REACHABLE again as of 2026-12-20 (was NoSuchKey on 2026-06-28).
    - CXR-L workspace 84feb39f8ef141b0ad0326f902ab881f. Version selector: 1.0.1 (page
      9adcfb07939846e5945e79dfbd923f63), 1.0.3, 1.0.4, 1.1.2 (page
      fa92e9303bc848e6b4a20c062f2c792b, title "CXR-L(CN)-112", 33 documents incl. Android,
      iOS and 眼镜端 chapters plus 版本历史). Local cxr-l/ covers only the intro page.
    - Bare-metal workspace ff28c865a9634876be98cbc293588460 (new), page
      a38e99d9ab364a13abd506f6cfed2856, title "Bare-CN-PC", doc version 1.0.0, 10 documents.
      Local cxr-baremetal/ is still the 0.0.1 set from the old shared workspace.
    - CXR-M / CXR-S workspace 57e35cd3ae294d16b1b8fc8dcbb1b7c7: /pc/cn/index.html resolves
      (shows "版本0.0.5"); not re-crawled in depth, CXR-M is business-contact only.
    Sub-pages are addressed as <page>.html?documentId=<id>; the sidebar is JS-only, so
    map/links return nothing. The document tree comes from the CMS API
    ar-independent-manager.rokid.com/out/catalogue/selectCatalogueTree?pagePath=%2F<page>
    and the version list from .../out/pageInfo/navigationList?pagePath=%2F<page>.
    window.relatedVersion ("1.0.6") is identical across workspaces, so it is the CMS
    front-end version, not an SDK content version (cxr-l/intro.md cites it as the latter).

- url: https://developer.rokid.com
  kind: developer-portal
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-20
  notes: 2026-12-20 map returned 7 URLs, all legacy Kamino18 BSP / voice SDK GitBook pages. No in-scope Sprite/AR Glasses content. Low priority.

- url: https://maven.rokid.com/repository/maven-public/
  kind: sdk-maven
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-20
  last_known_version: |
    client-l 1.1.2 (release; latest 1.2.X-SNAPSHOT; versions add 1.1.0, 1.1.1, 1.1.2; metadata lastUpdated 20261105064636)
    client-m 1.2.2 (release and latest; no new versions; metadata lastUpdated 20261125030915)
    cxr-service-bridge 1.13 (release and latest; versions 1.1 through 1.13 added since 1.0; metadata lastUpdated 20261214070021)
  notes: |
    Public Maven for CXR SDK JARs/AARs. Direct browse path is
    https://maven.rokid.com/service/rest/repository/browse/maven-public/com/rokid/cxr/
    (the /repository/ path returns "not browseable" page; use /service/rest/repository/browse/).
    maven-metadata.xml under each artifact gives <release>, <latest>, <lastUpdated>.
    2026-12-20: client-l 1.1.2 matches the portal and the official changelog.
    cxr-service-bridge 1.1 to 1.13 have no official changelog that was found this run.
    The browse index also lists com.rokid.cxr artifacts client, client-extend and sdk (not inspected).
    Use Maven as the canonical "what's actually shipped" source.

- url: https://github.com/RokidGlass
  kind: github
  covers: cxr-m, cxr-s, cxr-l, yodaos, hardware
  monitor_id:
  last_checked: 2026-12-20
  notes: Verified org (id 57519491). 2026-12-20 map shows the same 2 public repos, UXR-docs and glass2-docs, both out of scope. No action items.

- url: https://github.com/rokid
  kind: github
  covers: yodaos, hardware
  monitor_id:
  last_checked: 2026-12-20
  notes: Verified org (id 19773259). 2026-12-20 map surfaced NextForum, RokidVoiceAIDemo, RokidVoiceAISDK, armazpro-module-sdk-sample, blacksiren, docs, mingutils, rokidos-cli. No in-scope Sprite/AR Glasses content. Low priority.

- url: https://github.com/Rokid-AR
  kind: github
  covers: cxr-m, cxr-s, cxr-l
  monitor_id:
  last_checked: 2026-12-20
  notes: Verified org (id 25831739). 2026-12-20 map returned 1 link and no repositories. No actionable content.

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
    Not crawled on 2026-12-20 (still unregistered).

- url: https://ar-independent-manager.rokid.com/out/
  kind: other
  covers: cxr-m, cxr-s, cxr-l
  status: UNREGISTERED — requires user approval
  notes: |
    Discovered 2026-12-20. JSON API behind the custom.rokid.com doc CMS (catalogue tree,
    version list, document bodies). Read on 2026-12-20 only to resolve document IDs for the
    registered custom.rokid.com workspaces. Also seen: t.rokid.com short links used by the
    portal for doc versions (CXR-L 1.1.2 = https://t.rokid.com/rwwiot2x).
