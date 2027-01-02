# EasyMeet AI — CI Runner

This public repository contains CI workflows only for the private application repository [EasyMeet_AI](https://github.com/arkaprovomajhi007-AI/EasyMeet_AI).

## Run validation
1. Keep the fine-grained, read-only source token in repository secret `SOURCE_REPO_READ_TOKEN`, scoped to the private application repository with Contents: Read-only permission.
2. Open Actions → EasyMeet source validation.
3. Select target `phase6`; use the optional source ref for a review branch.

Pinned sources:
- phase3 → `phase-3/final-consolidated`
- phase4 → `phase-4/ai-meeting-intelligence`
- phase5 → `phase-5/workflow-automation`
- phase6 → `phase-6/final-readiness`

The workflow runs frontend type-check/regressions/builds, Firestore Emulator tests, server type-check/build and Docker build.

## Release boundaries
A green run validates only the exact source ref checked out by that run. Staging/browser acceptance, organisation provider acceptance, Firebase index/rules deployment and production deployment remain separate release gates. Never add private application source or secrets to this repository.

**CI trigger marker:** `2026-12-31 — Validate final Phase 6 provider settings retry and stale-state protection [phase6-only] [source-ref=phase-6/webex-ui-cleanup-rebased]`

**CI trigger marker:** `2026-12-31 — Validate transcript retention and stable provider probe identity [phase6-only] [source-ref=phase-6/webex-ui-cleanup-rebased]`

<!-- prior history retained in git commit history; this file now carries the current trigger marker -->
**CI trigger marker:** `2026-12-31 — Validate stable Firebase user identity across provider and transcript refresh effects [phase6-only] [source-ref=phase-6/webex-ui-cleanup-rebased]`

**CI trigger marker:** `2027-01-01 — TDD red check for expired MoM outbox leases at 1a51552b34df9516b9a0ca15c58941132a906da5 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — TDD red re-run after isolating expired outbox lease emulator fixtures at 54f7d939b478157d7d7b61b633e16368d7d7cb07 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation of expired MoM outbox lease fencing at bc496660209413b2274bfa1e7d538e16574b9f15 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — TDD red for approved-MoM share idempotency at 8bb11bdb1f3341e63ba1770d23ad107ff255812b [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head verification of approved-MoM share idempotency at 2e29a721327578bae025e23c1d54835a78fb219a [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Revalidate approved-MoM share idempotency after frontend syntax correction at c84b0c7d34573e0c67b5faa8b2fe092a3b86f63c [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Revalidate approved-MoM replay after updating existing server and route fixtures at fb2caff002db3408b580e59699f93f97410f34a6 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — TDD red for vendor-neutral MoM outbox operations port at 71e60d36d6a58297e784cbb04607822d2f404dde [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation of vendor-neutral MoM outbox worker port at cc7ff0a0cf9aa7bddbae2bc8db8cf700bf07f475 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Revalidate vendor-neutral MoM outbox port after adapter assertion correction at 48e98d0321ed62651478e4fd5522edd0348aac3c [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head verification of MoM replay and vendor-neutral outbox port after fixture corrections at b130a5a0e2a4346c7d3e5302fe3ecdbe6b3e09e6 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — TDD red for unique active MoM grant per approved revision and recipient at 93d8aedf3fb2cd83c5c7930a5804c6f432d775b0 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head verification of unique active MoM recipient/revision grants at b394e4aeea3e20feceb706e93dcfb08437e88ac4 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head verification of organisation-scoped active MoM grant keys at bf040103721d3d6432ced2d1bc74520ee05ce551 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Diagnose active MoM key persistence and replay lookup at 49888b24e62664c14ff4a145d7428848d2359c14 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate active-key persistence probe and duplicate-property correction at 1e50c0b2fdd9284d0c2b0d03d498c32adb700b98 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Inspect active MoM grant key across same-key replay and new UUID at b9ae86e76abfa02433114b8ec55eeeae98b9503a [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Verify active MoM duplicate returns the persisted bundle identity at dfe9fa102618a5fe2e5ed01eebeb6e37858a3ecc [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Verify active MoM grant uniqueness response and optional organisation contract typing at 5224b924a51b39ef1fcaa51294e52f30fc9438ff [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate portable envelope encryption, key rewrapping, and configured key-ring loading at 2bed588eb048122963b407d02c0db388ebda976f [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate portable PostgreSQL schema/RLS structural tests and envelope-key rotation implementation at f64c84c43442924add21b41aef469a4742f40cc9 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation after allowing authenticated empty AES-GCM payloads; includes portable PostgreSQL/RLS structural regression suite at 66f81b38b5f54df5c72f1f6d94f0b4a385ee82cd [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Re-run exact portability validation after fixing the portable PostgreSQL job-fence assertion at 8e3bae23f9c02ec56b00ebaee070dda944461cdb [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Run live PostgreSQL 16 schema migration, RLS, recipient-isolation, retention and queue smoke tests against portability branch HEAD 366d1ce43a07e0933a1783c3292b346a131f8864 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Re-run PostgreSQL 16 migration/RLS smoke after creating approved-MoM predicate before dependent recipient policies at 9c02e03befba44b8f8ffebd27b35310e57816411 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Rerun live PostgreSQL migrations after correcting the early approved-MoM function dollar-quote delimiter at f8c2dd86b2ff6e2dc1e4b54946d12797c0b906d7 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Generate the pinned server lockfile with pg 8.23.1 and @types/pg 8.23.1 for handoff/deployment-portability [generate-server-lock] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate exact portability HEAD with generated pg 8.23.1 lockfile now committed at 8f7ce673691a8115371b06b15962d6e71ebfb8c6 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate exact portable branch head 6b1813bdcd29c56e9ab4ce42a308273276f952cd: PostgreSQL 16 migrations/RLS smoke, TypeScript, full tests and container build [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate Postgres/OIDC profile startup, SSL config, profile tests, PostgreSQL 16 migrations/RLS and full source build at d66a1323bdd05825c866d749e3de82e1a66c370b [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate explicit-null organisation normalization for legacy artifact grants at ae0a3ce41941f0e30070862a70fcd4389c5981db [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate PostgreSQL RLS migration delimiter correction at 06a573da01c831deeefc870b39564fe401aca439 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Run PostgreSQL 16 migration, RLS, grant and dispatch smoke suite at d836430021fe693dd6dd505f8d74445870f1d43c [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Re-run PostgreSQL 16 RLS smoke suite after owner-scoped transcript-segment grant at 735465afab7021fae2ae84b740bdb3e774f8e5dc [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate worker-bound PostgreSQL claims and concurrency smoke assertions at 21c69c8bad6a257df1ab26e74ac92d58403f8ee5 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation of the corrected OIDC migration, login-state browser binding and scope parser at 45ab738b5131d8adca0e6a011978863cf0068bfc [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation of OIDC RS256/PKCE/browser-binding tests and the portable Postgres profile at 76efbf12861556391c5d0f63a757e3ef6eb84e7f [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate versioned PostgreSQL migrations, checksum lock and container packaging at bb6f5d4f30bac359485159ab6ce3f2a2596a85fa [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate Firebase-only adapters, Postgres migration runner and OIDC tests at 2afa90f19ff46eb1d4dd9a39d3e68476c9935f80 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate portable migrations, role-aware readiness and Firebase-only workers at 7ab0d9ada9d4ef2cd5ea6037a3c357cbb714286c [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Re-run complete validation after matching portable key-ring test to explicit failure at 01934cdaa1d1423e3864d1894cf0da58e7cad05e [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate Profile B meetings list, four-stage migrations, OIDC and RLS on exact source head 5d0cadc6376aeae7a24842d0110fd77311164718 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation after meetings adapter import cleanup at 9cbd3b43f6e00aed1e5f26bca863efd3a6119e50 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Exact-head validation of Profile B meetings API and backwards-compatible Firebase config fixtures at 1ce610a2c78150e4d22e0d06955bec402baaabdc [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Verify corrected PostgreSQL meetings query schema dependency at ceea0d92343735146791c2e68735cc0a237fa3cc [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Validate five-step PostgreSQL migration rerun, bounded UTC draft creation, OIDC and meetings APIs at c17c4d087309f0c73ccf5ba52fe3ab2e71febb62 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Revalidate PostgreSQL meeting drafts and OIDC after correcting the MeetingSummary contract import at f93cce0dd49c27d9d8161f913b10678e9062153b [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-01 — Verify full portable Profile B test/typecheck/build after Firebase fixture compatibility correction at 875f453a3165860ece95aa76d943bcae0f4a12f2 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — Revalidate full Profile B source after parity-migration regex test correction at 45511fc880d4188fff6b741c2ceaab1e1d05e7c0 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — Revalidate full Profile B source after null-safe membership approval test assertion correction at 6611d78d4d067a2eeebfb8c981cc165c8bc20e5a [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — Run RED test for production OIDC public-suffix/callback-origin preflight at 82fafc9190d93a2039761c564bfd622753eb5d2f [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — Generate reproducible server lockfile for tldts 7.6.10 on handoff/deployment-portability at 14e2450246a7d49b77687dee14a8c621f59bceda [generate-server-lock] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — RED validation for explicit OIDC_LOCALHOST_TEST_MODE and loopback restrictions at 04f0ac5967df4a276f1706ca9d2646a540666380 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — Full GREEN validation for PSL-safe OIDC callbacks and explicit loopback-only development mode at 9116c8571073413fc008dff3deda523a367a40a2 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-01 — RED validation for IANA-reserved example hostnames in OIDC production preflight at ea09bb0616908a0a6bb0a5b4e0e04fbd5096212b [phase6-only] [source-ref=handoff/deployment-portability]`


<!-- source-validation: oidc-browser-session-red 1798866890838 -->
Exact-source validation request [phase6-only] [source-ref=handoff/deployment-portability]


<!-- source-validation: oidc-browser-session-red-phase6 1798866915766 -->
Exact-source validation request [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** `2027-01-02 — TDD RED: portable OIDC sliding session renewal and refresh-lease fencing at 9d9843982e2900a040bf1a6ab963b2a8929f4629 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: verify portable OIDC session refresh lease/fence behavior at 9d9843982e2900a040bf1a6ab963b2a8929f4629 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — GREEN validation: fenced OIDC sliding sessions, schema migration 008, DB-clock refresh window at 1923a739ceaf33b2c9c5e1d969047eb11e495161 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — GREEN rerun: fix final OIDC session fixture type and validate exact source d2c908c5549ab731cc045ddc1bdad6bd4016eb89 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Provider contract test validation: Google issuer alias/client authentication and Keycloak realm/JWKS rotation at 529132a30cefffdfa2b2c7c841484b8ac0bc6a3f [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: reject unsupported critical JOSE headers in portable OIDC ID tokens at f0c8cc456b5fa4fe82fcf7501f9d4e61327a6fb4 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source TDD RED for critical JOSE header rejection at f0c8cc456b5fa4fe82fcf7501f9d4e61327a6fb4 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source GREEN: reject unsupported critical JOSE headers in portable OIDC at 963f668fc21d214d09ae25f9e2dbeb0c0476e4fa [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Repeat exact-source OIDC critical-header GREEN validation and conversation-suite count reconciliation at 963f668fc21d214d09ae25f9e2dbeb0c0476e4fa [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: native-provider Profile B meeting POST origin must be accepted at 46733692a1e6fea6435ab3891191f8d0d3917e36 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED retry with drained HTTP response body for native-provider meetings CSRF at 4ce574bdd24548989858073c2b301477e8c9400e [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: exercise the mounted native-provider meetings route at 06ffc07072d22e33af9d5a7af5def9a9fea3e2a5 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source GREEN: shared provider-aware CSRF origin validator for Profile B meetings, source bf88814d61b18d18605421192ac751a004161d79 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: PostgreSQL approved-MoM aggregate contract tests at c831bee181fb990a227ff2b168352534ed980e77 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Focused TDD RED for PostgreSQL approved-MoM aggregate contract tests at c831bee181fb990a227ff2b168352534ed980e77 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Profile B approved-MoM PostgreSQL aggregate implementation and migration 009; focused PostgreSQL + full server regression [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate Profile B PostgreSQL approved-MoM aggregate after TypeScript syntax correction [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate Profile B approved-MoM PostgreSQL aggregate after FK-correct integration seed [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Validate RLS-safe approved-MoM revocation function, migration 009 and PostgreSQL integration suite [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-head verification for PostgreSQL approved-MoM aggregate and pg_catalog readiness probe [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — RED: PostgreSQL approved-MoM outbox contract tests before adapter implementation [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Validate Profile B approved-MoM outbox state machine, owner controls and migration 011 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Recheck Profile B PostgreSQL outbox after exact-optional typing fix [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate outbox worker after least-privilege grant row-lock fix [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-head validation of generic-worker isolation and MoM source revalidation tests [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify migration 010 SQL quoting and latest approved-MoM outbox worker isolation [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — RED check for Profile B approved-MoM repository candidate, owner-list and recipient-read contracts [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Re-run approved-MoM repository contract tests after attendee fixture FK ordering correction [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify Profile B approved-MoM repository projections, exact-source recipient authorization and migration 012 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate Profile B approved-MoM repository with exact recipient meeting scope [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — RED check for Profile B OIDC approved-MoM HTTP adapter [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify Profile B OIDC approved-MoM share router, full revision read and migration 013 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate Profile B router type guard and PostgreSQL recipient revision migration 013 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-head verification for Profile B approved-MoM HTTP adapter, recipient revision and provider-bound RLS [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-head verification for Profile B approved-MoM concurrent share/revoke races and synthetic-source HTTP mapping [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: run PostgreSQL organiser OAuth persistence and OIDC HTTP boundary tests on source head 40870a1343fe0f42bb2de08b360a5c2a79b7a9a9 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify owner-bound provider token envelope fix and RED OIDC provider routes on source head f044176a75b72deb547cfc141da955f51c073be6 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Validate Profile B tenant-scoped Google/Microsoft OAuth persistence, OIDC routes and API composition on source head 145e7dd71384f7c69c9ad8c23942f12b9359eed8 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify provider OAuth connection/state atomicity contract on source head 8123bf415b18ee53d76eee04c2698d9eeafce34b [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify atomic provider OAuth connection/state commit on source head 57f2d3b7de7f69a08d002cdbab6a029d02f8690d [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: verify PostgreSQL worker delivery-identity boundary on source head f4dff99a870681e87fa614de1594bea164675882 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Verify PostgreSQL worker delivery identity migration 015, repository and integration test on source head 5b36c4eca2dcd05f9cc8225e2f3dcce463742ae6 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — TDD RED: portable Profile B approved-MoM email worker composition tests at c420cda190427b87a9c30bfec3b7effcbc0ed2f7 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Exact-head GREEN: verify tenant-scoped Profile B approved-MoM delivery worker, standalone process and Compose overlays at b09f82c3950b1d3a2565b3d80537f31a72a12d19 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Final exact-head verification: Profile B approved-MoM worker, Compose healthcheck, provider overlays and corrected migration tests at 3f70ad5e173aab782f3537177b956577f3ade83a [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Re-run exact-head validation after correcting both migration SQL regex expectations at 5eadaf5f0b684980b5df9c71ac3e15f85f6ec6ba [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Verify final worker implementation and strengthened Profile B migration assertions at e380c468832b445704a16b72a5de2beece4bfc13 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — TDD RED: specify PostgreSQL worker heartbeat repository/service, worker-instance RLS isolation and readiness gate at c0dfcccab5775114c5d56132ecf44bb931b1a5fb [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Exact-head GREEN: verify PostgreSQL worker heartbeat repository, supervision, RLS isolation, readiness and portable image at ac05581d46adfeb47ade947769abc052dee2454b [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — TDD RED: validate heartbeat health recovery after successful idle email-worker poll at ee9cbff24d7723edfb4d317287b3968cc3f559a2 [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Exact-head GREEN: verify durable PostgreSQL worker heartbeats and idle-cycle health recovery at e13036ed7e1d81470029fd19fd415433e427c2ac [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Exact-head GREEN: verify 1,630 server tests, heartbeat TypeScript narrowing and portable deployment at 47d104e9aa300656b569b242c79677d1c8e0a7fd [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — TDD RED: dual-profile workspace API auth transport tests at c1dda0b07eb8e828063a6b362b1bf794e671086e [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — TDD RED: run the new dual-profile workspace API auth transport test at source c1dda0b07eb8e828063a6b362b1bf794e671086e [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — TDD RED: verify JavaScript-compatible dual-profile workspace API transport test at 96b944036803617cbf3f2e5336253b8e05e3c96a [phase6-only] [source-ref=handoff/deployment-portability]`

**CI trigger marker:** `2027-01-02 — Exact-head GREEN: shared dual-profile workspace API auth transport at 9035e31f25c12263d59873ee9a145755ab03340e [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source GREEN check for the OIDC workspace auth client, provider URL validation, cookie-only session bootstrap and takeover contract at a7d26f34164a6967c361899b0066a882f1c96a69 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source type-check for shared workspace components using profile-neutral WorkspaceAuthUser, at 6df9854c341181a2d61236220d404fb6ccfda862 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Revalidate profile-neutral workspace identity migration and Firebase-only account-link boundary at 79ea3f2da5dcc18af7cbd4418e61d14a6174ebaa [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source full Profile B workspace-bootstrap validation: OIDC membership projection, workspace:use denial, selected-tenant profile query and route registration at 07f8359061286ab3d119fbf7c68a1154b7cd1c47 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source validation including Profile B workspace repository tenant-context/provider-mapping tests at 0dd1da688d1bfae55eb02873b0f9f98c951b481e [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** `2027-01-02 — Exact-source recheck after correcting Profile B workspace provider-pairing expectation at fd69592ed59db44703e69d8ea64dc350ff805b73 [phase6-only] [source-ref=handoff/deployment-portability]`


**CI trigger marker:** 2027-01-02 — exact-head validation of current Profile B handoff source `1998619878566070f7ff896f458085f2b9307cea` [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — exact-head validation of corrected encrypted conversation persistence implementation 05b093dca0cb8fbb73f83268325ea62eba3041cc [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — TDD RED for PostgreSQL conversation workspace adapter regression coverage ae2a224f2830c75ba8b1ec0eaee1d6ee11968d0f [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — full validation of Profile B employee CRUD, response compatibility, CORS and conversation adapter regression fixes ce0fafe0118c715c90848b2bc7cb1f6a088e43a6 [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — exact-head regression validation for Profile B employee validation, dual API prefixes and CRUD parity 5691f876cef0b16fc5f710c51af2a692d0330722 [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — exact-head verification of Profile B employee API, CRUD and authentication test-contract fixes 6dd3405008f1ae2c0097f65e2aba477474baf452 [phase6-only] [source-ref=handoff/deployment-portability]


**CI trigger marker:** 2027-01-02 — exact-head validation of Profile B employee CRUD, OIDC regression fixes, provider-default route/RLS and registered migration 018 2509459936d10676707f262981967c2b27bc0d73 [phase6-only] [source-ref=handoff/deployment-portability]
