# Content Pipeline Recovery — 2026-11-26
Base de9126fd2a562c6c845717c924493f2c26ac7e0b · DEV only, not publication-ready.

## CI evidence
Run [45746734666](https://github.com/kios-saks/demo/actions/runs/45746734666), three jobs PASS; Content validation (job 139664498514) fails generator old structure 11 != 12. Web API job 139664498468: production SSR draft gate and authenticated reader 72 PASS; browser fails lich-kham-thai-ba-thang-dau at 390px. Its curated non-editorial infographic falls through to base CSS without object-fit; add explicit contain for all infographic images (authenticated and standard routes). Existing browser assertions remain; diagnostic identifies offending src/fit. Browser rerun required to confirm.

## Fixes
- QA-CONTENT-01: current content + revision ledger/inventory canonical for revised articles. Keep 64 historical briefs and eight pilots; do not regenerate removed shared sections. Validate added section, absent removed headings, source coverage, counts, draft, >=900 words, >=10 sections, readMinutes >=5. Generation no-op on revised content.
- QA-CONTENT-02: 14 topic-specific additions to existing revised sections, no section reorder/media/source edits; retain thresholds and historical counts; recovery ledger records new counts. Reading time recalculated for 14 only.
- QA-CONTENT-03: 42 missing URLs, 53 guides affected, synchronize central registry from existing article review evidence (including search-only/overview; no new network verification). No clinical approval or publication change.
- Reader: base infographic object-fit contain, existing viewport checks kept; no auth or production gate change.

| Article | Before | After |
|---|---:|---:|
| cuoc-tro-chuyen-truoc-khi-co-con | 890 | 1011 |
| lan-kham-thai-dau-tien | 881 | 993 |
| cam-xuc-dau-thai-ky | 878 | 991 |
| nhat-ky-thai-ky | 843 | 967 |
| dong-hanh-khi-mang-thai | 834 | 954 |
| tui-do-di-sinh | 848 | 962 |
| ke-hoach-ho-tro-sau-sinh | 817 | 942 |
| nguoi-me-cung-can-duoc-cham-soc | 840 | 963 |
| chia-viec-trong-gia-dinh | 813 | 938 |
| lam-quen-nhip-sinh-hoat-so-sinh | 837 | 963 |
| nhung-cau-hoi-khi-cham-be | 817 | 942 |
| moc-phat-trien-khong-phai-cuoc-dua | 853 | 973 |
| hoc-thong-qua-choi | 898 | 1009 |
| chuan-bi-ngay-dau-di-hoc | 881 | 996 |

## Verification
- [x] Direct JS validation: 72 legacy >=900, 10+ sections, registry coverage, revision and inventory integrity; no out-of-scope changes, same media; script syntax checked in V8.
- [x] Added regression test; existing 219 suite remains in workflow.
- [ ] Full Node/CI, browser, Combined DEV acceptance. Do not close QA before CI.
- [ ] Deployment branch reconciliation: Combined DEV tracks feat/hanh-trinh-me-be-ecosystem, autoDeployTrigger checksPass; fix is on feat/mebe-s04-age-learning. No merge, branch change, database writes or deploy until CI verified and compatible handoff. PR #1 stays Draft. Production gate untouched.

## Follow-up: curated registry root cause
- The reader fallback was triggered because the maternal warning infographic registry retained the previous CDC path ending in /, while the revised article cites /index.html. Update only registry sourceUrl to the exact article source; retain original SVG, curated points and portrait image. Add generator exact-source guard, three-curated-entry regression, and browser assertions for all 27 portrait infographics and transcripts. The generic object-fit fix stays in place for legitimate fallback assets. Both commits require final CI before Combined DEV.

## DEV acceptance — 2026-11-26
- CI candidate 45748975116 and DEV push 45749506090 / PR 45749511443: success. Browser 72 x 4 PASS. Supabase content 72/72 exact, 92/92 registry exact, links 164; 194 historical revisions and 122 events checksums unchanged, +72 each, 144 active media unchanged, no approval/anchor conflict. DEV branch fast-forward 37 commits to 6783c44.
- DEV Live QA 45749511517 failed at guest /dev-review HTTP 200 and expected draft title absent on DEV home. Public API draft gate, raw preview/admin denial and health passed up to these assertions. Existing owner-approved openDevReader is restricted to Combined DEV service srv-dc19cibl550s73drji5g. No change to application code, permissions, or production. Update read-only pre-deploy QA to enforce this intended policy and noindex, preserve raw API and admin denial. Candidate deploy must not be asserted from pre-deploy live HTTP alone.
- At inspection Render live deployment dep-dc3cuhqfngtc73dlkqp0 still e1acfaa, no fresh candidate smoke. New manual post-deploy workflow checks 219 actual UI references across 12 stages, 21 lessons, 126 cẩm nang, 72 server legacy pages and live media; run only after verifying Render commit. No claim of execution yet. Production gate unchanged.

## Final technical DEV acceptance — 2026-11-26
- Render LIVE 222b182, deployment dep-dc3qvq5g1s2s73cffmr0; COMBINED_API_READY / COMBINED_DEV_READY / DEV_CMS_SMOKE_PASS / DEV_OPEN_READER_SMOKE_PASS. Open-reader marker is intended for this exact DEV link mode; standalone API auth test skipped (no token).
- [Post-deploy run 45756170970](https://github.com/kios-saks/demo/actions/runs/45756170970) confirmed DEV_LIFE_COURSE_219_PASS (72 legacy, 21 lessons, 126 articles, 12 stages), 6 HTTP checks pass, zero failures, 1 skipped. Ubuntu 24.04 pin fixes runner. Recovery technical DEV accepted; no clinical approval and no Production release.


## Final technical DEV acceptance — 2026-12-07
- Render Combined DEV LIVE deployment [dep-dc57kp56e07s739o2vcg](https://dashboard.render.com/web/srv-dc19cibl550s73drji5g#deploys/dep-dc57kp56e07s739o2vcg) is SHA [8caa19da1fe9149c465a7f76b18966085cd7ef38](https://github.com/kios-saks/demo/commit/8caa19da1fe9149c465a7f76b18966085cd7ef38), a follow-up commit after target 222b182.
- Post-deploy workflow run [46117039016](https://github.com/kios-saks/demo/actions/runs/46117039016) checked out exactly SHA 8caa19d and passed `DEV_LIFE_COURSE_219_PASS {"legacy":72,"lessons":21,"articles":126,"refs":219,"stages":12}`.
- DEV Live QA [46117039028](https://github.com/kios-saks/demo/actions/runs/46117039028) passed 6/6 checks with 1 authenticated-preview skip; Cold Start QA [46117039026](https://github.com/kios-saks/demo/actions/runs/46117039026) passed.
- Render logs show COMBINED_API_READY and COMBINED_DEV_READY on instance srv-dc19cibl550s73drji5g-vtdvw at 2026-12-01T01:17:06Z and 01:17:14Z, and DEV_CMS_SMOKE_PASS at 01:17:22Z. No DEV_AUTH_SMOKE_PASS marker was found in the queried Render logs; standalone authenticated preview remains skipped because MEBE_QA_PREVIEW_TOKEN was not provided.
- Draft/CMS revision/media/Production gate unchanged; no Production release.
