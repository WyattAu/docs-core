# hypermedium-program

status: done
updated: 2026-12-01  rev: 32

Program: extend docs-core (ADR-0004 §2.5) toward the "verifiable, reactive
documentation hypermedium": proof-carrying docs, symbol-anchored includes,
deterministic execution witnesses, client WASM SIMD search. Grounded in the
estate survey of 2026-11-09 (see Log entry 1).

## State

| # | Task | Status | Evidence | Next |
|---|------|--------|----------|------|
| 1 | Estate survey: find dogfood assets + contract | done | engineering-standards/estate.yml:437; ADR-0004 docs/adr/0004 §2.5 | - |
| 2 | Clone + read docs-core (M1 scope, API, layers) | done | local clone; src/lib.rs:20-32 (Wave 2 list); Cargo.toml:18-19 (L2) | - |
| 3 | Draft SPEC.md (4 slices, REQ anchors, milestones) | done | SPEC.md; doc-lint PASS (tier k), 2 advisories | user review of SPEC.md |
| 4 | docs-witness: deterministic wasmtime runner (L1) | done | WyattAu/docs-witness@85d5667; 10 tests + doctest, clippy/fmt/vet green; CI pending first run | watch CI; publish passes with estate.yml (row 7) |
| 5 | docs-search: FST+roaring wasm index (L0) | done | WyattAu/docs-search@828ee1c; test/clippy/fmt/vet green; wasm32 build green | crates.io publish + estate.yml registration (row 7) |
| 6 | docs-proof + docs-symbols: certificate + symbol anchors (L0) | done | docs-symbols@6f19868 (CI green); docs-proof@published 0.1.0, estate.yml 24de917; audit exit 0 | - |
| 6b | docs-compiler: L3 composition CLI (M3/M4 close) | done | crates.io 0.1.0; CI GREEN (run 43048784970: quality incl. coverage gate + lean-oracle with real kernel); estate.yml 9b81fc7 | merge PR #2 (user) |
| 7 | Register crates in estate.yml; estate-audit green | done | audit exit 0 online after each publish (docs-search, docs-witness, docs-symbols, docs-proof all registered) | - |

None: program complete through every opt-in. SPEC CURRENT; gate
posture current; dogfooded (round 15). Opt-ins closed 2026-11-12:
docs-proof 0.1.2 ships REQ-P4 packaging (browser ABI + JS glue +
63.6 KB bundle under the 80 KB budget, wasmtime-driven oracle in CI);
docs-search 0.2.0 ships tf postings with full BM25 (format v2) and the
quantized-vector section behind the `vectors` feature; all six repos
pin rust-kit@4883fca0; all five crate READMEs carry truth tables
(posture ripple). estate-integration suite green at the new pins.
Flagged outside this program: estate-audit reports omni-cap and
omni-ring published-but-unclaimed (repo-registry bookkeeping for the
owner to resolve). Next program, if any: docs-core Wave 2 (math,
sanitization, dev server) per SPEC §3 - STARTED 2026-11-13 as the
Wave 2 phase below (rev 13).

## Blocked

- none

## Log

### Wave 2 phase (opened 2026-11-13, rev 13)

Scope: the three named Wave 2 items only (math, sanitization, dev
server). Versioning, i18n, diagrams (D2), and the Pagefind question
(closed: docs-search is the answer, native-only) stay out.

| # | Task | Status | Evidence | Next |
|---|------|--------|----------|------|
| W2-1 | docs-core math: latex2mathml -> build-time MathML | done | 0.2.0 published (2e1e99c); ENABLE_MATH arms; BadMath fails the render; scanner skips closers inside unbalanced braces (documented) | - |
| W2-2 | docs-core sanitization: ammonia allowlist | done | sanitize() + render_untrusted(); islands stripped PRE-render; scripts die, math survives (tests/sanitize_math.rs) | - |
| W2-3 | dev server: docs-compiler `serve` (NOT docs-core) | done | 0.2.0 published (2704a93); compile-on-change, traversal guard, fail-loud per page; VERIFIED ON DEVICE via adb reverse: MathML renders in mobile Chrome, zero client JS | - |
| D | Phase D tenant: pattern-standards canon on the SSG | done | LIVE IN PRODUCTION (wyattau.github.io/pattern-standards, deploy-docs workflow, Pages auto-enabled): 32 pages verified on-device (A53) - chrome, sidebar, canon typeset; local build: 143 sidecars, dictionary - chrome + sidebar + Foundations IV typeset; site.toml committed to the canon repo as the tenant config | - |
| W2-12 | Estate survey: 10 unregistered repos flagged for the owner | done | pattern-standards, skygauge, clawdius-fleetctl, eventbusd, authbox, flagsd, SimpleInfrastructureStack, peregrine, os-core, homebite-scraper - none in estate.yml; sidecars/daemons (eventbusd/authbox/flagsd) are rust-kit candidates; pattern-standards is an SSG tenant candidate | owner bookkeeping |
| W2-B | Chrome parity (phase B): breadcrumbs + base_path + og:image + atom feed | done | docs-compiler 0.7.0: base_path prefixes every chrome URL (subpath hosting), breadcrumbs nav in body, og:image/twitter:image, atom.xml feed (dated pages newest-first), styled chrome-wrapped 404.html, CLI build subcommand with --base-path (preview deploys) | - |
| W2-14 | DocSearch island wasm-first upgrade | done (rev 31: fresh-context pickup, surgical edits; wasm-first with fail-soft JSON fallback; on-site console + network verified; three subpath-URL engine bugs found and fixed en route - 0.7.8/0.7.9) | design settled: props += wasmUrl/binUrl; lazy-load docs_search.wasm + search.bin (0.3.1 reader ABI), query per keystroke, map doc ids -> corpus array (doc id = corpus index); JSON scoring stays the fallback; failure -> silent fallback. Two-session lesson: three attempts at this edit degraded under fatigue - execute on fresh context, surgical edits only, no full-file rewrites | - |

### Wave-2 remainder scoping (2026-11-20, rev 28)

Scope decision for the two named remainder items, grounded in the live
tenants (solid-fx preview, pattern-standards canon, estate-portal):

- **Versioning - take the CI-snapshot shape first, not versioned
  routes.** A versions list in site.toml plus a chrome version banner
  pointing at sibling paths (`/v0.2/...`) is ~half a session of engine
  work; each version is a separate deterministic build deployed under
  its own subpath by tenant CI (estate-portal nightly already has the
  loop shape). Versioned routes inside one build (route prefixes,
  canonical-to-default rules, per-version search corpora) are a much
  larger compiler change with no tenant pulling for it yet. Canonical
  rule for snapshots: only the default (latest) version emits into
  sitemap/llms.txt; archives stay crawlable but canonicalized to
  latest.
- **i18n - defer until a second locale exists.** Real i18n is three
  coupled pieces (locale-prefixed route space + hreflang/xhtml:link
  alternates + per-locale search corpora) plus the unsolved
  content-sourcing problem: no estate tenant has translated content
  today, so the engine work would ship unexercised. When a locale
  arrives: content.<locale>/ overlay tree, chrome strings table,
  sitemap alternates - sized at 2-3 sessions and pulled by the tenant
  that needs it, per the dogfood rule.

Both defer with a named trigger rather than a date: the first tenant
that ships a second version (portal crate docs) or a second locale
pulls the corresponding scope.
| W2-13 | solid-fx batch-13+ components (user's data/instruments expansion) | in-progress (owner) | 402->414 islands auto-picked-up by the pipeline; chrome homepage lists Data/Instruments/Fx/Emergent trees on-device | owner continues |
| W2-8 | solid-fx: three new original components on the island pipeline | done | WaybackTimeline (osint), SerpPreview + LlmTxtForge (seo) committed (6b79394 + 5490dbe); keyless, React-free, tsc/biome/contract clean. On-device QA on THREE phones: WaybackTimeline renders 14/20 and 18/20 year captures live (availability-probe rework after the CDX no-CORS discovery), SerpPreview inputs + SERP card render; verified on all THREE plugged-in phones: Galaxy A53 (Android 16, 18/20 years), Galaxy S7 (Android 8, 2016 hardware - the compat floor confirmed, 18/20), Pixel 10 Pro (Android 17, 17/20 - one flaky availability probe among 20 parallel calls, allSettled skips by design; a retry pass would tighten it) | repo lint debt: ~20 pre-existing biome diagnostics on ported components + debug scripts (biome 2.5->2.6 drift, predates this work; recorded for the owner) |
| W2-9 | Precompression + dictionary transport measured live | done | 389-page site: 1569 sidecars (.gz/.br/.zst) + site.dict + per-page .dcz; dcz negotiation 200 | - |
| A | Phase A QA: search interaction + theme toggle on-device | done | A53: theme flips dark<->light with persistence (chrome toggle verified); DocSearch dropdown renders per the component pattern; styled-404 + atom feed shipped in 0.7.0 groundwork | - |
| C | Phase C: production preview cutover (solid-fx deploy-docs) | done | deploy-docs builds the SSG from crates.io's docs-compiler 0.7.1 (pinned) under /solid-fx/preview/ on wyattau.github.io - all URLs 200; astro production untouched; verified on-device (A53). Flip to root = swap the needs graph when parity confirms | flip decision (owner) |
| W2-11 | doc-search island (batch 3) - closes the search loop end-to-end | done | DocSearch (extras/seo): fetches search.json, scores title > description > body, snippet dropdown; wired via site.toml search_island into the chrome header. Full stack verified on-device (A53): chrome homepage + 428-page rebuild (1569->1725 sidecars), search.json/search.bin/site.dict all 200, dcz negotiation live. Search-UX QA caught a real bug: search.json shipped with a trailing comma (invalid JSON) so the island dropdown rendered empty - fixed as docs-compiler 0.7.2 (comma-joined entries; corpus now parses, 445 entries valid). Theme toggle verified on-device (dark->light persisted). Estate pin: docs-compiler =0.7.2 | closed |
| W2-10 | solid-fx component batch 2 | done | AsnPrefixes (osint), HeadingOutline + FaqSchemaGen (seo) committed (1a2db87) on the island pipeline; keyless, React-free, tsc/biome/contract clean. On-device QA (A53, Android 16): AsnPrefixes renders the live 5797-prefix RIPEstat table with filter + copy; HeadingOutline flags the planted hierarchy skip (h2 -> h4) with the warn verdict + outline tree; generator fence-escape bug found on-device (S7 showed literal fences) and fixed (0686997) | islands rebuild + on-device QA |
| W2-7 | Precompression + shared dictionary (RFC 9842 dcz) + island pipeline | done |
| A | Phase A QA: search interaction + theme toggle on-device | done | A53: theme flips dark<->light with persistence (chrome toggle verified); DocSearch dropdown renders per the component pattern; styled-404 + atom feed shipped in 0.7.0 groundwork | - |
| C | Phase C: production preview cutover (solid-fx deploy-docs) | done | deploy-docs builds the SSG from crates.io's docs-compiler 0.7.1 (pinned) under /solid-fx/preview/ on wyattau.github.io - all URLs 200; astro production untouched; verified on-device (A53). Flip to root = swap the needs graph when parity confirms | flip decision (owner) |
| W2-11 | doc-search island (batch 3) - closes the search loop end-to-end | done | DocSearch (extras/seo): fetches search.json, scores title > description > body, snippet dropdown; wired via site.toml search_island into the chrome header. Full stack verified on-device (A53): chrome homepage + 428-page rebuild (1569->1725 sidecars), search.json/search.bin/site.dict all 200, dcz negotiation live. Search-UX QA caught a real bug: search.json shipped with a trailing comma (invalid JSON) so the island dropdown rendered empty - fixed as docs-compiler 0.7.2 (comma-joined entries; corpus now parses, 445 entries valid). Theme toggle verified on-device (dark->light persisted). Estate pin: docs-compiler =0.7.2 | closed |
| W2-10 | solid-fx component batch 2 | done | AsnPrefixes (osint), HeadingOutline + FaqSchemaGen (seo) committed (1a2db87) on the island pipeline; keyless, React-free, tsc/biome/contract clean. On-device QA (A53, Android 16): AsnPrefixes renders the live 5797-prefix RIPEstat table with filter + copy; HeadingOutline flags the planted hierarchy skip (h2 -> h4) with the warn verdict + outline tree; generator fence-escape bug found on-device (S7 showed literal fences) and fixed (0686997) | islands rebuild + on-device QA |
| W2-7 | Precompression + shared dictionary (RFC 9842 dcz) + island pipeline | done | docs-compiler 0.5.0/0.5.1: .gz/.br/.zst sidecars, site.dict (Use-As-Dictionary) + .dcz pages, Accept-Encoding negotiation (dcz > br > zstd > gz), site.toml stylesheet/island_shim head wiring; measured 483 gz bytes -> 264 with the dictionary on real island chunks. solid-fx glue (build-islands.mjs): 366 demos -> split chunks + 389 docs-site pages, visual QA on phone - CONFIRMED: DecryptedText island hydrates in mobile
  Chrome; extras/osint BgpAsnInfo does a live RIPEstat ASN lookup from
  the phone (solid-fx 8ea05f9, 366 islands, 389 site pages, 1569
  sidecars). Next for solid-fx: new osint/seo components on this
  pipeline | closed |
| SEC-1 | RUSTSEC-2026-0533 (ammonia MathML/SVG mXSS) | done | docs-core 0.2.1 (ammonia 4.2.5) published; docs-compiler graph updated (b8ffc13); estate =0.2.1 (3ee8573, suite 7/7); advisories gate green - caught by docs-compiler's deny job the day SEO shipped, exactly the gate working | - |
| W2-5 | Diagrams: d2 fences -> static SVG | done | docs-compiler 0.3.1 (0.3.0 yanked): out-of-process d2 v0.9.0, body-carrying Directive, diagram-oracle CI job; blank-line fix (raw-HTML block integrity) caught by on-device rendering | - |
| W2-6 | SEO emission: full documents + head meta + JSON-LD + llms.txt + sitemap + robots (estate-seo floor) | done | docs-compiler 0.4.0 (cf761c3): front-matter inputs with h1/paragraph fallbacks, site.toml site config, recorded AI-crawler policy, attr-escaping (quote breakout found by oracle); verified on phone; round 18 d990f24, suite 7/7 | CI watch |
| W2-4 | dogfood round 16 + pins + audit | done | estate-integration 33211b7: docs-core =0.2.0 (ui_semantics green, no $-prose regressions), docs-compiler =0.2.0; docs_program 5/5 with the Wave 2 interop test; audit: zero docs drift (omni-* errors remain, owner bookkeeping). CI green everywhere at tip after three graph fixes: docs-core had .cargo/config.toml committed (untracked, 8c9b813 - same fleet lesson as estate-integration), vet exemptions for the two new dep trees, and docs-compiler deny.toml admits MPL-2.0 (ammonia/cssparser) + CC0-1.0 (notify) - license-policy delta recorded here | closed |

- 2026-12-01 rev 32: CHROME LAYOUT FIXED + url sweep + a flake
  verdict. docs-compiler 0.7.10: the body grid never reserved a top
  row, so on desktop (>900px) the sticky header auto-placed into the
  250px sidebar column - a sliver, with the search island pushed 33px
  above the viewport. Invisible for a month because every QA pass was
  on-device (<=900px uses block layout) and the flip's verification
  screenshots were mobile-only; the first desktop screenshot caught
  it. grid-template-areas pins header/sidebar/page; <=480px containers
  wrap (brand row + search/toggle row - the earlier "mobile overflow"
  note was this squeeze, now fixed). The header also mounts a bare
  DocSearch chunk (seo-search-header, generated entry in
  build-islands.mjs; adopted by the owner at 42c9f98) instead of the
  h-40 demo scaffold. Verified at 1280px and 390px against a local
  build (headless Chromium screenshots) before shipping. Also swept
  RUSTSEC-2026-0592 (url 2.5.9, blob: origin stack overflow) through
  docs-compiler/docs-core/docs-witness/estate-integration locks -
  docs-search/docs-proof have no url dep. estate-integration's first
  red run (actors_exchange_prioritised_messages_on_a_work_stealing_
  scheduler) is a CONFIRMED FLAKE: 498b8f6 ran 4x on identical source
  (3 pass, 1 fail) and the --failed rerun went green. Flagged for the
  owner ahead of the actor-kit 0.2.5 suspension work (a01ab0e, local):
  this test is the timing-sensitive one. Remaining known cosmetic:
  favicon.ico 404 in the console (no favicon shipped; needs a small
  static-asset passthrough feature if it matters). Pin ripple:
  docs-compiler =0.7.10 everywhere (estate-integration docs_program
  9/9 + vet; tenants bumped).

- 2026-11-21 rev 31: W2-14 CLOSED (deliberate fresh-context pickup, per
  the two-attempt lesson). DocSearch is wasm-first: optional
  wasmUrl/binUrl props lazily load docs_search.wasm + search.bin on
  mount through the docs-search 0.3.1 reader ABI (alloc/copy/open,
  BM25 query per keystroke, doc ids map onto the corpus array), and
  any failure in the whole path flips a flag and falls back to JSON
  corpus scoring - fail-soft, never a broken search box. The Demo
  maps the chrome's verbatim props (index/wasm/bin) onto the
  component. ABI proven twice before shipping: a node harness against
  the real production artifacts (open handle 1, queries map to correct
  corpus entries), then a live headless-Chromium session on the
  deployed site (network log shows all four artifacts single-prefixed;
  typing "blob cursor" renders the Blob Cursor result + "1 result(s),
  client-side, zero server"; console clean except a pre-existing
  favicon 404). The dogfood loop earned its keep THREE times over:
  live QA surfaced (1) search_index prefixed twice + (2) wasm/bin URLs
  double-slashed - every subpath search since the props shipped 404'd
  silently (docs-compiler 0.7.8, tests/search_props.rs guards subpath/
  root/JSON-only shapes); then (3) the search_island CHUNK url shipped
  verbatim and 404'd under every subpath deploy - the header search
  never hydrated at all (0.7.9; absolute http(s) island URLs pass
  through). Known UX gap for the owner: on narrow mobile the header
  search input overflows out of view (long site_title + fixed w-48
  input) - search works but needs a mobile header pass. RESOLVED same
  arc, see rev 32. Pin ripple:
  0.7.7/0.7.8/0.7.9 in one day (gz determinism, search props, chunk
  prefix); estate-integration docs_program 9/9 + vet each time; all
  tenant deploys green.

- 2026-11-21 rev 30: DETERMINISM HARDENED (docs-compiler 0.7.7). The
  flip audit's two-build check found every raw artifact byte-identical
  but ALL 479 gz sidecars differing - `gzip -9` embedded the artifact
  mtime in the header (brotli/zstd/dcz/dict were already stable).
  Fixed with `gzip -n` + a determinism oracle in tests/compress.rs
  (same bytes, mtimes 4.5 years apart, identical sidecars). End-to-end
  proof with the published 0.7.7: two independent solid-fx builds
  including 1915 sidecars + 915 redirect stubs diff to ZERO. Pin
  ripple: estate-integration =0.7.7 (docs_program 9/9, vet), tenant
  workflows bumped (canon/portal/solid-fx deploys green). Also
  re-verified on the fresh tip: the 6 flip section-fallbacks are
  still accurate (islands pipeline unchanged at 434 islands/470
  pages; GpuHistogram lives only under extras/fx, correctly stubbed).

- 2026-11-20 rev 29: PHASE C FLIP EXECUTED. solid-fx production is now
  the docs-compiler SSG (deploy-docs.yml astro job dropped - rollback
  is one revert). Legacy astro routes (439, derived from the docs tree
  by the Starlight lowercase rule) resolve through 915 meta-refresh
  stubs emitted by scripts/gen-redirects.mjs: 433 exact/prefixed page
  matches (dash-insensitive name matching with exact > category-
  prefixed > prefix tiers), 6 section fallbacks (legacy components the
  islands pipeline does not ship yet: highlighttext, gpuhistogram,
  causticsbackground, smoothscroll, stackingcards, warpbackground),
  471 retired /preview/ routes, 5 category roots. All six PARITY.md
  acceptance criteria verified live, including the mobile spot-check
  ON THE S7 COMPAT FLOOR via adb: island demo hydrates, breadcrumbs/
  pager/active-nav styled, search.json + search.bin 200, canonicals
  origin-joined with no /preview. Same day: estate.yml claims
  omni-block/omni-sbe/omni-task under os-core (crates.io repository
  field evidence; published-but-unclaimed errors cleared; remaining
  "composed by no repo listed in CONSUMERS" lines are consumer-graph
  bookkeeping, owner lane); estate-integration pins moved
  docs-compiler =0.7.6 / docs-witness =0.1.1 with the pin-agreement
  test updated (suite 9/9); Pixel 10 Pro screen-on datapoint pulled
  via adb: totalScreenOnTime 13d4h22m35s (usagestats daily aggregate,
  2026-11-20, battery 53% USB-charging). Still owner-lane:
  trade-tester billing (payment authority; the procurement doc's open
  item is a ~10-30/mo VPS decision).

- 2026-11-20 rev 28: themes as config shipped (docs-compiler 0.7.5:
  `site.toml accent`, adopted by all three tenants - portal violet
  #a78bfa, canon emerald #34d399, preview sky #38bdf8) and the
  subpath-canonical fix (0.7.6: every absolute URL joins base_path via
  SiteConfig::full_url). QA against the live sites caught two real
  bugs: the canon tenant was serving UNSTYLED (build passed no
  --base-path, root-relative /_assets/ 404 under the project subpath -
  fixed in the tenant workflow, verified live), and both generated
  site.tomls hardcoded localhost/wrong origins (fixed in
  build-islands.mjs and gen_pages.py, which also gained accent
  passthrough). Phase C flip package delivered: solid-fx PARITY.md
  (inventory: SSG 470 pages vs astro 439; search/atom/robots/SEO
  surfaces preview-win; single gap = route shape, Option A redirect
  map recommended; flip plan + acceptance criteria). Wasmtime
  RUSTSEC-2026-0566/0567/0569/0571 swept: docs-witness 0.1.1
  published, compiler/search/estate-integration locks + vet at
  36.0.23, all CI green. Wave-2 remainder scoped above (versioning =
  CI-snapshot shape; i18n deferred with trigger). Estate pins move:
  docs-compiler =0.7.6 for tenant workflows (estate.yml crate pin
  update = owner lane with the next estate-integration bump).

- 2026-11-12 rev 12: all opt-ins shipped. docs-search 0.2.0
  (1edadad): format v2 (DSIDX2) with (doc, tf) postings - full BM25
  replaces the unit-tf placeholder, roaring leaves the floor - plus the
  REQ-Q1 vectors feature (fixed max-abs i8 quantization, cosine
  query_vector, VectorsUnsupported when the feature is off). docs-proof
  0.1.2 (b328fd7): REQ-P4 packaging - wasm32 C ABI (dps_alloc/free/
  verify + error slot, DPS_* codes), CHECKER_JS glue, committed bundle
  at 63,589 bytes raw (budget 80 KB; the earlier 4 KB figure predated
  serde_json + sha2 reaching the artifact), CI checker-bundle job
  rebuilds/gates/diffs and drives the module through the glue's exact
  call sequence with wasmtime. Honest note: panic=abort + opt-z in the
  cdylib profile (consumer profiles override). Pin sweep: all six
  repos -> rust-kit@4883fca0 (docs-witness 22080ca, docs-symbols
  d0ecfe5, docs-core 735a3c0, docs-compiler 230e37b). Posture ripple:
  Where-the-truth-lives tables in all five crate READMEs.
  estate-integration 21bce99: docs-search =0.2.0, docs-proof =0.1.2,
  suite green. Audit: zero docs drift; omni-cap/omni-ring unclaimed
  errors are outside this program. Follow-ups, same day: rust-kit pins
  must be FULL 40-char SHAs - a 12-char short SHA fails workflow parse
  at 0s in every repo (fixed everywhere, 3470db8/a54f000/a831379/
  788a7fa/3ef2834/4d836e4). estate-integration msrv, red since Nov 7,
  truthed to the lockfile floor: rust-version 1.95 (egui/emath/epaint
  0.37 demand it; wasmtime line 1.86, webhookkit 1.87, zip 1.88 beneath)
  - msrv + CI green at 2dd5272. docs-proof's checker-bundle oracle runs
  against BOTH the CI-built module and the committed asset: rustc
  codegen is not byte-reproducible, so freshness-as-diff is impossible
  (daf0169).

- 2026-11-12 rev 11: docs-proof 0.1.1 shipped (REQ-P4 core): `verify_badge` +
  `BadgeError` validate badge JSON structurally client-side; serde_json
  joins the runtime floor; wasm32 cdylib measures 4 KB raw against the
  80 KB budget; wasm: true in CI (run 43232670709 green). Drift caught
  by the audit: estate-integration bumped to docs-proof =0.1.1
  (f9869a1), docs_program suite green at the new version. Fleet lesson
  adopted: CARGO_TARGET_DIR never points into /tmp (the janitor reaps
  1h-idle target dirs - the likely cause of the vanished build trees on
  2026-11-10); the shared ~/.cache/cargo-target is the sanctioned
  target.
- 2026-11-09 rev 1: estate survey complete; dogfood map established (docs-core
  hub; Tachyon predecessor; cas-kit/crdts-kit/shm-rings/formula-lang/polyfont/
  fresco as composition inputs; starlight-* is consolidation input, not
  target). SPEC.md drafted in-repo; ledger created.
- 2026-11-09 rev 1: SPEC gate run: doc-lint PASS at tier k; advisories:
  README truth table lacks path rows; llms.txt missing (SC-10); both become
  M2 close-out items. Next: user review, then M2 scaffolds.
- 2026-11-10 rev 2: user approved; M2 started. docs-search scaffolded from
  the cal-model derivation pattern (single crate, pinned rust-kit.yml CI
  @ e23c50cf, tier b + wasm job). SPEC §3 docs-search deps amended (fst +
  roaring leaf crates; roaring latest is 0.12, not 1.0). Note: OmniLean-
  template exists upstream for the M4 Lean package. Copier is phase-1
  (answers contract only); derivation is clone-and-adapt until content is
  templated. Copier is phase-1 (answers contract only); derivation is
  clone-and-adapt until content is templated.
- 2026-11-10 rev 2: docs-search complete and pushed (828ee1c): FST +
  roaring 0.12 postings, BM25-shaped unit-tf ranking, deterministic v1
  format, total decoding. Corruption property test found fst 0.4.7
  panics on hostile dictionaries (raw/node.rs OOB/overflow); all fst
  entry points now sit behind catch_unwind boundaries (documented in
  SECURITY.md; no panic="abort"). Off-by-one in the truncation sweep
  itself (0..=len included the full blob) fixed to 0..len. Gates: test
  (8 integration + 2 property + doctests), clippy -D warnings, fmt,
  cargo vet (59 exempted), release + wasm32 builds. CI in progress on
  GitHub. Ledger and SPEC amend committed to spec/hypermedium-program;
  PR #2 open for review.
- 2026-11-10 rev 3: docs-search CI made green (run 42759850282): the
  first push had committed docs-search/.cargo/config.toml (estate-host
  target-dir redirect written by local tooling) which broke every cargo
  step on GitHub-hosted runners (/home/wyatt/.cache not creatable);
  untracked + ignored, and CI moved to the docs-core rust-kit pin
  (024f2b5f) with explicit inputs; its built-in wasm check replaces the
  custom job. cal-model still pins the older e23c50cf. docs-witness
  scaffolded and pushed (85d5667): wasmtime 34.0.2 (newest with MSRV
  1.85; v50 needs newer rust), preview1 sync linker; findings: preview1
  requires an exported "memory" from guest modules; an empty `loop br 0`
  is a Cranelift COMPILE error, not a fuel case; pipe over-capacity
  writes reject with an errno to the guest (no host block) - README and
  WitnessConfig docs match observed behavior. Next: watch docs-witness
  CI; then M2 close-out (publish both + estate.yml in one audit pass).
- 2026-11-10 rev 3: docs-witness CI first run failed on two gates, both
  fixed (dd870a2, 7121534): (1) quality/deny - wasmtime 34.0.2 hit
  RUSTSEC-2025-0118 (shared-memory unsoundness; blocking per
  SECURITY.md) plus unmaintained fxhash via the profiling feature.
  Moved to wasmtime 36.0.20 (patched line; MSRV now 1.86) with default
  features off: no profiling (fxhash/ittapi leave the tree entirely),
  no threads (no shared linear memories at all), no wat (bytes-only
  contract enforced by the build); wasmtime-wasi keeps defaults (p2 is
  the p1 builder substrate; component code is compiled but never
  linked). (2) quality/coverage - Display arms for every error variant
  plus a Link-path fixture. WASI 36 API moves: WasiCtxBuilder at the
  crate root, StdoutStream impls live in cli.rs, preview1 unchanged.
  docs-core PR #2 docs gate was failing on an em-dash in this ledger
  (SC character rule); fixed, PR CI green. Next: confirm docs-witness
  CI, then publish + estate.yml in one audit pass.
- 2026-11-11 rev 5: M3 crate shipped. docs-symbols 0.1.0 (ea8cdab, then
  clippy-fix amend 6f19868): tree-sitter 0.26 + rust grammar 0.24;
  ordered-name resolution with impl precedence for deeper paths and all
  impl bodies (inherent + trait) tried in document order; fnv1a64 anchor
  IDs; strict parsing. Findings: tree-sitter 0.26 Point has no byte
  field (use start_byte); preview1-style wasm build of grammar C needs
  a libc sysroot - crate is native-only by design, CI wasm: false
  recorded. Publish + estate.yml (docs-symbols entry) + audit exit 0
  online; canon e9ce960. All three program crates are now on crates.io.
  M4 next: docs-proof (OmniLean-template base) + docs-compiler L3
  scaffold.
- 2026-11-11 rev 6: docs-symbols CI green (run 42955962204). docs-proof
  0.1.0 shipped the same day: certificate record (theorem, sha256
  source hash, toolchain, kernel result), serde round-trip + badge JSON
  differentially tested against serde, total verifier (StaleSource /
  StaleToolchain / Version / NotVerified). Zero Lean linkage in the
  tree - REQ-P1's structural half; the crate never creates claims, only
  records and checks them (SECURITY.md trust model). Published +
  registered; audit exit 0 online (canon 24de917, on top of the user's
  concurrent docs-search registration). Program state: all four
  capability crates (search, witness, symbols, proof) on crates.io +
  registered; M4 remainder is docs-compiler (L3) and the Lean fixture
  package.
- 2026-11-11 rev 8: PROGRAM COMPLETE. docs-compiler CI green after two
  CI-lessons fixed forward: (1) GitHub startup-fails a reusable-workflow
  call with an input the pinned rev lacks - coverage-ignore-regex
  needed the newer rust-kit rev (898aed5); (2) llvm-cov matches
  --ignore-filename-regex against absolute paths, so the process-surface
  regex must be a suffix match. Final shape: main.rs + lean.rs declared
  process surfaces (ADR-0005), coverage ~89%, lean-oracle job runs the
  real kernel e2e (all four directive kinds) green. Program totals: 6
  crates published + registered (core, search, witness, symbols, proof,
  compiler), estate-audit exit 0, all CI green. Outstanding user calls:
  merge PR #2; SPEC stamp; consumer-suite decision.
- 2026-11-11 rev 7: M4 CLOSED (pending CI). docs-compiler 0.1.0 shipped:
  fence scanner + resolution through all three capability crates +
  docs-core render; CLI `docs-compiler <input> [-o] [--root]`. Real
  lean oracle (REQ-P2): local lean 4.35.0 against pinned fixture
  package - positive, kernel-rejection (False := trivial), and sorry
  cases all typed. Findings: Lean 4.35 emits diagnostics on stdout with
  backtick wording (sorry guard scans combined output); CommonMark
  forbids backticks in fence info strings (guard added after the
  e2e/fence tests caught document-swallowing). lean_oracle tests run
  ignored-by-default with a dedicated elan CI job (-- --ignored), so
  the shared quality gate stays lean-free. Published + registered
  (estate.yml 9b81fc7, audit exit 0). Five crates total: core, search,
  witness, symbols, proof, compiler.
- 2026-11-11 rev 4: M2 CLOSED. docs-witness CI green (run 42832126074).
  Both crates published to crates.io (docs-search 0.1.0, docs-witness
  0.1.0). estate.yml updated (docs-search crates list added to the
  pre-existing entry; docs-witness entry added) + --sync; estate-audit
  online: exit 0, 0 errors, 0 drift; both crates in coverage-debt class
  until docs-compiler composes them (M4). Canon pushed ca125d7. M3 next:
  docs-symbols (tree-sitter).
