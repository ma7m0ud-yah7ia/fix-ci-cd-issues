# FMV CI recovery — 30 November 2026

## Baseline and scope
The latest Tests_Aligned full archives, preserving their test corrections. Cumulative patches are also supplied against the three original user-uploaded fmv-cicd archives. The broader previous G2/G3 package was not applied wholesale. Changes are targeted to the latest four logs; production business rules are not intentionally changed.

## Log disposition
| Input | Observed result | Corrective action |
|---|---|---|
| MobileHvApi-test-errors-logs2.log | 3,281 unit tests / 10,010 assertions passed; 2 integration errors | SOPS fails to obtain AWS credentials and decrypt KMS data key; integration helper now checks process exit and YAML mapping before creating DI container. No skipped tests or fake secrets. Environment authorization still required. |
| MobileHv-frontend-pnpm-tsc-logs.log | 113 diagnostics: 5 TS2307, 1 TS2345, 1 TS2366, 2 TS2552, 1 TS2554, 1 TS2722, 50 TS6059, 50 TS6307, 2 TS7006 | Remove unreferenced obsolete duplicate tracking production components (5 paths including LESS); retain canonical implementations and both test suites. Add missing type imports, correct existing one-argument label function call, add null fallback for unknown OXG tracking text (same empty render as undefined). Shared phone validator uses same implementation and locked dependency, removes cross-application import; existing MHV validator unchanged. Correct test host-node event simulation already present in tests-aligned baseline and retained. |
| MhvService-CICD-log-4.log / -5.log | 6,390 tests, 63 failures | See exact breakdown below. |

## Java failure breakdown and implemented changes
- PollDslOrderStatusStepTest (22), PollInterimDslOrderStatusStepTest (13), PollInterimDslPrefiberOrderStatusStepTest (9): use Spring's existing Jackson 3 JsonMapper instead of autowiring Jackson 2 ObjectMapper. Reuse an existing complete InterimDSL selection fixture rather than a synthetic partial selection. No production Jackson bean added.
- CustomerOrderServiceDslIndependentStartTest (2): use valid source order and context with initialized processing data; test actual service call, intercept only asynchronous dispatch with test spy, inspect both saved identities and reset poll fields before dispatch, verify dispatch invocation. Retain locked and missing order tests. The dispatch-boundary test does not run the actual asynchronous workflow; polling tests exercise actual polling steps.
- CustomerOrderServiceDslReentryOutputTest (7): read typed DslOrderStepOutput instead of using Jackson to interpret BSON layout. Verify historical linked ID preservation, no invented linked ID, separate saved ARC persistence, and standalone PreFiber isolation.
- CustomerOrderServiceFallbackResolutionTest (6): assert IllegalArgumentException and message for mandatory DSL ARC validation, including non-Fixnet; assert Cable stores resolution but does not create processing or polling results. No production validation changes.
- CustomerOrderServiceTest (1): count guard 50 -> 54 processing state fields; existing descriptor and persistence tests retained.
- CustomerOrderDetailsMapperTest (1): workflowTypeCategories fixture sets fallbackPending=false for Cable, Mobile, DSL, PreFiber, leaves NO_ORDER OXG unchanged, matching logged recursive comparison.
- HighLevelArchitectureTest (1): move legacy PollInterimDslPrefiberOrderStatusStep and its test into PreFiber slice. Production service contents identical except package declaration; no changes to workflow registration, active pollers or retry settings. No ArchUnit exemption or skip.
- OpenApiSpecificationTest (1): update known optional boolean StackSubmissionResult.fallbackPending. Semantic JSON comparison confirms this is the only schema change. Exact runtime schema must be regenerated from the actual service; equality assertion remains in place. The log does not provide the full generated spec difference.

## Verification completed locally
- TypeScript parser: 2,826 TS/TSX/JS/JSX source files; zero parse errors. Scan of relative and shared/src imports: zero unresolved local import/export paths, zero Streetlist -> MhvGui import/export paths. This is not full tsc type checking.
- JDK 21 javac parser: 8 modified or relocated Java source files, zero syntax errors. This is not Java 25 dependency-backed compilation.
- PHP lint: integration helper passed. Fake SOPS process with nonzero exit and nonempty stdout was rejected before YAML parsing; no real secret access attempted. This does not fix credentials.
- Both incremental and cumulative Git patches applied to clean matching copies. All reconstructed file hashes matched all final repository files exactly. ZIP CRC and member-content checks passed.
- Protected color policy, fallback classification, fallback request colors, dashboard label mapping, DSL and InterimDSL active polling, Java service and persistence classes compared byte-for-byte. The legacy PRE service package declaration is the only production Java source change. No production PHP changes.
- No new tests disabled/skipped, no architecture or OpenAPI checks disabled.

## Required environment checks (not optional for CI acceptance)
1. MobileHv/frontend: use repository-pinned Node and pnpm, `pnpm install --frozen-lockfile`, `pnpm tsc`, then `pnpm --dir shared test`, `pnpm --dir Streetlist test`, `pnpm --dir MhvGui test`. Also run existing lint, format and architecture jobs. Earlier unrelated frontend architecture findings are not part of the new logs and have not been fully revalidated.
2. MhvService: use configured Java 25 and authorized private repositories/containers. Run `./gradlew :MhvServiceImpl:spotlessJavaApply`, `./gradlew generateOpenApiDocs`, review schema diff, then `./gradlew cleanTest check --no-daemon --continue`. Run focused failed classes first if desired. Do not remove the exact OpenAPI comparison; commit actual generated schema if it differs.
3. MobileHvApi: authenticate using an authorized company AWS profile/session that has KMS decrypt permission. Confirm `aws sts get-caller-identity`, then `sops --decrypt "secret/${ENVIRONMENT:-dev}.yaml" >/dev/null`. Only if decryption succeeds run `phing test`. The helper now fails clearly when setup cannot decrypt. Do not change key policies, disable checks or use dummy secrets to get green CI.

## Limitations
Full Java 25 Gradle, Vitest/tsc with repository dependency versions, PHP integration services and generated OpenAPI verification were unavailable here. The four new logs cannot prove full CI success. No claim that all 63 runtime failures or 113 compiler diagnostics are confirmed resolved by an actual full build. The delivered version includes targeted fixes based on actual source and logs, not a certified release. Existing test expectations from prior tests-only delivery are retained. User checkout may include changes not in the ZIP; patch check prevents blindly replacing mismatching files.

## Changes by repository

### MobileHv
Incremental: 7 modified, 1 added, 5 deleted, 4153 unchanged. Cumulative vs original: 43 modified, 1 added, 5 deleted.
- modified: `frontend/Streetlist/src/components/typescriptComponents/dashboard/dashboardOverview/tables/customerOrder/utils.ts`
- modified: `frontend/Streetlist/src/components/typescriptComponents/fallbacks/fallbacksDetails/fallbacksDetailsOrderIds/constants.ts`
- modified: `frontend/Streetlist/src/reduxStores/slices/fallbacksTab/reducer.ts`
- modified: `frontend/pnpm-lock.yaml`
- modified: `frontend/shared/package.json`
- modified: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderTracking/DashboardOrderNumberTrackingInfo.tsx`
- modified: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderTracking/stackSpecificBackendTracking/TrackingDetailsOxgPermissionSales.tsx`
- added: `frontend/shared/src/domain/phoneValidation.ts`
- deleted: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderStackStatusLine/dashboardCableBackendInfoIconAndTable/dashboardCableBackendInfoIcon/DashboardCableBackendInfoIcon.less`
- deleted: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderStackStatusLine/dashboardCableBackendInfoIconAndTable/dashboardCableBackendInfoIcon/DashboardCableBackendInfoIcon.tsx`
- deleted: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderStackStatusLine/dashboardCableBackendInfoIconAndTable/orderTrackingTable/OrderTrackingDetailsOverlay.tsx`
- deleted: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderStackStatusLine/stackSpecificBackendTracking/TrackingDetailsCable.tsx`
- deleted: `frontend/shared/src/components/dashboard/dashboardDetailedView/orderStackStatusLine/stackSpecificBackendTracking/TrackingDetailsMobile.tsx`

### MhvService
Incremental: 8 modified, 2 added, 2 deleted, 4845 unchanged. Cumulative vs original: 35 modified, 2 added, 2 deleted.
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/service/CustomerOrderServiceDslIndependentStartTest.java`
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/service/CustomerOrderServiceDslReentryOutputTest.java`
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/service/CustomerOrderServiceFallbackResolutionTest.java`
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/service/CustomerOrderServiceTest.java`
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/dsl/service/PollDslOrderStatusStepTest.java`
- modified: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/dsl/service/PollInterimDslOrderStatusStepTest.java`
- modified: `MhvServiceImpl/src/test/resources/orderprocessing/customerorder/customerorderdetailsmapper/workflowTypeCategories/expectedCustomerOrderDetails.json`
- modified: `openapi_spec.json`
- added: `MhvServiceImpl/src/main/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/prefiber/service/PollInterimDslPrefiberOrderStatusStep.java`
- added: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/prefiber/service/PollInterimDslPrefiberOrderStatusStepTest.java`
- deleted: `MhvServiceImpl/src/main/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/dsl/service/PollInterimDslPrefiberOrderStatusStep.java`
- deleted: `MhvServiceImpl/src/test/java/com/vodafone/mhvservice/orderprocessing/customerorder/stacks/dsl/service/PollInterimDslPrefiberOrderStatusStepTest.java`

### MobileHvApi
Incremental: 1 modified, 0 added, 0 deleted, 2735 unchanged. Cumulative vs original: 3 modified, 0 added, 0 deleted.
- modified: `tests/helpers/TestCase/IntegrationTests/DiContainerProviderForIntegrationTest.php`
