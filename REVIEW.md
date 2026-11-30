---
pr: openshift/sippy#4235
title: "TRT-3126: Resolve view request options in one place so CR metrics match the API"
head_sha: 7067d6218cefb41940544119a6c63c14f60ce2ab
base: main
reviewed_at: 2026-11-30T17:43:12Z
verdict: approve
---

# Review

## Verdict

**Approve.** The new `utils.ViewRequestOptions` helper is the right seam, and every report-building caller this PR touches now resolves a configured view into the same request options, so a view-only API request and the metrics, primer and regression paths share a cache key. Remaining findings sit in the Jira automator (which the author reports as undeployed) and in minor redundancy and test coverage, not in the metrics fix itself.

## What this PR does

- Adds `utils.ViewRequestOptions` / `ViewRequestOptionsAt` as the single translation from a `crview.View` to `reqopts.RequestOptions`: view name, variants, advanced options, test filters, unrounded basis window, rounded sample window, and name-sorted spot-check samples resolved through a new `resolveSpotCheckJobSamples`.
- Rewires CR metrics, the Jira automator, the CR cache primer, the regression cache loader, seed regression sync, and the API's `applyViewDefaults` to use it.
- Fixes the reported 5.1-main mismatch: `/metrics` now applies the view's `lifecycles: [blocking]` test filter and its `spotcheck-30d` sample, and no longer rounds the basis window, so it shares the API's cached report instead of counting informing tests.
- Adds a pinned-clock `GetViewReleaseOptionsAt` and the table tests `TestGetViewReleaseOptionsAt` / `TestViewRequestOptionsAt`.
- Side effect: `ViewName` is now set on primer, regression and metrics reports, so injected `test_details` links carry `view=<name>` like API-generated cached reports do.

## Findings

### [should-fix] Jira fix check evaluates spot-check windows before the fix

- where: `pkg/componentreadiness/jiraautomator/jiraautomator.go:435-440` (helper use at `:117-123`)
- concern: The automator report now includes the view's spot-check samples. The scope and fix checks move only `SampleRelease.RelativeStart` to the resolution date, so spot-check windows keep their configured `now-30d..now` bounds. `config/views.yaml` configures `spotcheck-30d` for 5.1-main and enables `automate_jira`, so failures that predate the fix can appear in the fix-check report and drive a new issue. This behavior is new in this PR: before it, the automator report had no spot-check samples. The author's 2026-11-26 reply says the automator is effectively dead (newest labelled issue from 2025-03, no deployment found) and will be fixed or removed before it is re-enabled, which makes this dormant if true; the checked-in config still says enabled.
- excerpt: |
    fixView := view
    fixView.TestIDOption.Component = component.Component
    fixView.SampleRelease.RelativeStart = resolutionDate.Format(time.RFC3339)
    fixReport, err := j.getComponentReportForView(fixView)

### [should-fix] Jira "current link" omits the settings used for the report

- where: `pkg/componentreadiness/jiraautomator/jiraautomator.go:244-304`
- concern: `getComponentReadinessURLsForView` builds `absURL` from release times, variants and advanced options only. It never adds `view`, `testCapabilities`/`testLifecycles` or anything for spot-check samples, so a report recomputed with the view's filters and spot checks links to a page showing different numbers. CodeRabbit raised this as minor and the author deferred it for the same dormant-automator reason. If the automator stays, add `view` and the test filters; if it is removed, this goes away.
- excerpt: |
    values.Add("columnGroupBy", strings.Join(sets.List(reportOpts.VariantOption.ColumnGroupBy),
        ","))
    ...
    absURL += values.Encode()
    viewURL := j.sippyURL + "/sippy-ng/component_readiness/main?view=" + view.Name

### [nit] API path resolves spot-check windows twice

- where: `pkg/api/componentreadiness/utils/queryparamparser.go:161-166` and `:88-96`
- concern: `applyViewDefaults` calls `ViewRequestOptions`, which resolves every spot-check window and can return a validation error, then discards the result (`opts.SpotCheckJobSamples = nil`). `ParseComponentReportRequest` resolves them again after URL overrides with a second `time.Now()`. The work is wasted, and two clock reads can straddle a 12h/4h rounding boundary, leaving the report's sample window and its spot-check windows on different sides of the boundary. The comment explains why resolution must be deferred; threading one `now` through `ParseComponentReportRequest`, or letting the helper skip spot checks, would keep the invariant.
- excerpt: |
    opts, err = ViewRequestOptions(*view, releases, cache.NewStandardCROptions(crTimeRoundingFactor, crTimeRoundingOffset))
    ...
    // URL parameters may still change the sample release, so spot-check samples are resolved after them.
    opts.SpotCheckJobSamples = nil

### [nit] Seed sync builds CacheOption by hand

- where: `cmd/sippy/seed_data.go:1140-1143`
- concern: The seed passes a bare `cache.RequestOptions{CRTimeRoundingFactor, CRTimeRoundingOffset}`, leaving `StableAge`/`StableExpiry` zero unlike the API, metrics, primer and regression callers that use `cache.NewStandardCROptions`. `CacheOption` is not part of `GeneratorCacheKey`, so key parity is unaffected, but it undercuts the "one translation" goal. Use `cache.NewStandardCROptions` or note why seed deliberately differs.
- excerpt: |
    reportOpts, err := utils.ViewRequestOptionsAt(clock.now, view, releases, cache.RequestOptions{
        CRTimeRoundingFactor: clock.roundingFactor,
        CRTimeRoundingOffset: clock.roundingOffset,
    })

### [nit] No test pins request-option parity across callers

- where: `pkg/api/componentreadiness/utils/queryparamparser_test.go:94-165` and TODO at `queryparamparser.go:316-317`
- concern: The tests verify `ViewRequestOptionsAt` field values but not the invariant this PR is built on: `ParseComponentReportRequest` with `?view=<name>` and `ViewRequestOptions(view)` must produce the same `GeneratorCacheKey`, including the nil vs single-empty `TestIDOptions` normalization and sorted spot checks. The existing TODO asks for exactly this test. A parity test would catch a future caller drifting again and is cheap to add.
- excerpt: |
    // TODO: leave nil for safer cache keys if params not set, sync with metrics and primecache.go
    // TODO: unit test that metrics and primecache cache keys match a request object here

## Checked

- Helper semantics match `applyViewDefaults`: basis resolved with `0, 0`, sample with the server rounding, view variant/advanced/test filters copied, spot checks resolved against the final sample release name.
- `GeneratorCacheKey` excludes `ViewName` and `CacheOption` and includes base/sample releases, variants, advanced options, test filters, test ID options, `IncludeAllTests`, `DataSource` and normalized spot-check samples. Metrics sets nil `TestIDOptions`; the API returns one empty element; `GetCacheKey` normalizes both to null, so view-only requests agree.
- Spot-check samples are name-sorted with `slices.Sorted(maps.Keys(...))`, and `normalizeSpotCheckSamples` already sorted them for the key, so the ordering change does not alter existing cache entries.
- All report-building callers were audited. `pkg/sippyserver/server.go:1185` only fills absolute dates for the UI pickers, and `pkg/api/componentreadiness/triage.go:854` builds a test-details URL, so neither needs the helper.
- `config/seed-views.yaml` defines no `test_filters` or spot-check samples for `4.22-main`, so the seed change only affects basis rounding, which is now unrounded like the API.
- Local: `gofmt -l` clean; `make lint` passes (golangci-lint reports 0 issues, eslint and npm audit clean); `go test ./pkg/api/componentreadiness/utils/... ./pkg/componentreadiness/jiraautomator/... ./pkg/sippyserver/metrics/...` passes (the metrics package has no tests). A local `make test` run could not launch Chromium for the BDD suite in this container (`Target page, context or browser has been closed` on every retry), so the full target did not complete locally and was cancelled; the diff has no frontend changes.
- CI at 7067d62: build, images, unit, lint, integration, e2e, verify and agentic-images pass. `ci/prow/security` failed on 2026-11-25 in the Snyk code scan (4 HIGH / 1 LOW) against BaseSHA dcafe1ce; that base predates PR #4234 (`a10160ef1`, "Sippy security presubmit fails on Snyk Code SQL findings"), and PR #4242's security job passes at the current base. This looks stale rather than caused by the diff, but the required job needs `/retest security`.
- CodeRabbit reviewed the head twice (initial CHANGES_REQUESTED on the two Jira findings, then APPROVED after the author's reply). No commits landed after the review; the PR is one commit at 7067d62.

## Open questions

- API requests that set `dataSource` still get a different cache key than metrics and the primer, which leave `DataSource` empty. Is that intentional (data source selection is orthogonal to the view), or should metrics also carry the provider name? This predates the PR, but it limits the "same cached report" claim to view-only requests.
- Is the Jira automator truly not deployed? `config/views.yaml` still enables `automate_jira` for 5.1-main, and that view configures `spotcheck-30d`. If it runs anywhere, the two Jira findings above are live; otherwise removing the automator may be better than migrating it.
