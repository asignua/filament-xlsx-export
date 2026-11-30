# Changelog

All notable changes to `asignua/filament-xlsx-export` are documented here.

## v1.3.1 - 2026-11-30

- UUID / ULID keys: verified end to end. The test suite now also runs with a UUID user model (`FILAMENT_XLSX_EXPORT_TEST_USER_KEY=uuid`, an extra CI job); no code change was needed and existing installs need nothing. See "UUID / ULID keys" in the README.

## v1.3.0 - 2026-11-10

- Requires Filament ^5.11.2; replaced deprecated Filament API calls: Requires Filament ^5.11.2; no deprecated Filament API is used (verified with phpstan-deprecation-rules).
- Laravel 13 deprecations: the workbench panel uses `PreventRequestForgery` (with a `VerifyCsrfToken` fallback for Laravel 12); `UrlGenerator::forceRootUrl()` -> `useOrigin()` (Laravel 12 fallback kept). Laravel 12 is still supported.

## v1.2.0 - 2026-11-07
- Fix: `queryUsing()` accepts a closure whose `Builder` parameter has any name (`fn (Builder $scoped) => …`); Filament used to resolve it by type to the table's selected-records query and a header action threw `LogicException … selected records query`.
- Feature: for plugins that store exports of their own: `QueuedExports::checkDownloadsOf($scope, $check)` makes the download route re-check access before streaming a file stored with `scope` in its payload (a scoped file with no registered check is refused), and `keep_hours` in the payload gives the file a time limit that holds even when `queue.retention_hours` is 0 (the link expires, `xlsx-export:prune` deletes the file). Exports without these keys behave as before.
- Fix: `xlsx-export:prune` keeps a file whose sidecar has a `keep_until` in the future even when the default retention has passed (a 168-hour report used to be deleted after 24 hours while its link was still valid); it is deleted once `keep_until` passes.
- Fix: a nullable panel from Filament 5.11.1 is handled.
- Chore: PHPUnit 13 is allowed alongside 11 and 12.
- Docs: links to related asign plugins and to `filament-xlsx-import`.
- CI: the GitHub release is created from this changelog on every `v*` tag.

## v1.1.0 - 2026-10-25
- Feature: **queued (background) export.** `->queue()` / `->queue(connection:, queue:)` / `->queueWhenMoreThan($rows)` on `XlsxExportAction` and `XlsxExportBulkAction` build the file in a job (`ExportXlsxJob`) that rebuilds the same query from the component snapshot (filters, search, sort, bulk selection, columns, per-record gates), stores it on `queue.disk`, and sends the user a database notification with a signed, expiring, owner-checked download link. Failures and over-cap tables produce notifications too. `xlsx-export:prune` (scheduled daily) removes old files. Opt-in; tenancy panels and guests stay synchronous. The job runs as the clicking user only for its own duration (the worker's locale, guard and panel are restored), re-checks `canAccessPanel()` and the action's visibility, supports a `queue.before` hook, keeps its timeout under the connection's `retry_after`, keeps temporary files under `storage/` (pruned), signs the link for the click's domain, allows `queue.max_per_user` unfinished exports per user, and stays synchronous where no notification could reach the user. New `queue.*` config and translations in all ten languages.
- Tests: the refusal-notification assertions read Filament's notification mailbox (`Notification::assertNotified()`) instead of the `filament.notifications` session key, which Filament v5.10 no longer fills. No change in behaviour: refusals are still shown, and an expired, foreign or already spent link is still refused.

## v1.0.1 - 2026-10-08

- Fix: the streaming route switches the default auth guard to the panel's guard (as Filament's `Authenticate` middleware does), so `auth()`, Gate checks and scopes written with `auth()` see the page's user; `streaming.middleware` only needs to start the session.
- Fix: `rowIndex()` columns and state closures typed `stdClass $rowLoop` no longer crash the export. `rowIndex()` numbers the file's rows from 1 whatever table page the user was on.
- Fix: the `stdClass $rowLoop` a state closure receives is counted from the file's first row on any table page; only `rowIndex()` has the page offset compensated.
- Docs: a nullable `boolean()` column reads FALSE for NULL; the README no longer suggests `formatStateUsing()` to tell them apart (core empties NULL first).
- Fix: `formatted()` text is no longer parsed back into a date (which could swap day and month); a list state is formatted item by item.
- Fix: `ExportsTypedXlsx` `boolean()` writes FALSE for the empty CSV cell core produces for `false`.
- Fix: a guest on a table outside any panel stays in Livewire mode instead of getting a refused streaming link.
- Fix: file names containing `¢`, `½` and similar no longer break the download; the sheet name `History` (reserved by Excel) becomes `History 1`.
- A `SelectColumn` exports the option label the table shows.

## v1.0.0 - 2026-10-05

- `XlsxExportAction` (header action) and `XlsxExportBulkAction`: an immediate, streamed `.xlsx` of the table's current query — filters, search, sort, and for the bulk action the selected rows (including "select all" across pages). No queue, no temporary CSV, no stored file.
- Typed cells: numbers (money and decimals included) stay numbers, dates and date-times are Excel dates with a number format, booleans are TRUE/FALSE, enums give their `HasLabel` label, lists are joined.
- Column picker with select-all; defaults to the columns the table shows now. A picked column the table has toggled off gets the same eager loading and `counts()` / `sum()` / `exists()` aggregate as a shown one, so it is neither empty nor lazy-loaded per row.
- `ColumnFormat` DSL: number formats (`integer`, `decimal`, `money`, `percent`, `number('...')`), date formats, `text()`, `boolean()`, `width()`, `value()` closure, virtual columns, `divideBy()`, `formatted()`, `sum()` total row, `exclude()`, `unselected()`.
- Optional title row (also the sheet name), caption row, frozen header, auto filter, column widths.
- Export options that change the query: `exportOptions()` adds fields to the modal, `queryUsing()` receives their values.
- Streaming mode: above `streaming.above_rows` (or with `->streamed()`) the file is streamed by a signed, short-lived, one-shot, same-user route from a rehydrated Livewire component, with no Livewire buffering; `streaming.hard_cap` bounds it, and so does an explicit `->rowLimit()`; both are checked again when the file is downloaded. Grouped, `HAVING` and `UNION` queries count their result rows for the limits, the streaming threshold and `$rowCount`.
- Security: panels with tenancy never stream (the download request cannot carry the tenant, so Filament's tenant scope would not apply and the file would hold every tenant's rows); the route also refuses a token issued for such a panel. The route boots the panel like Filament's own `SetUpPanel` middleware, spends a token atomically (`Cache::add`), and checks the URL signature in the controller itself, so the route needs no `signed` middleware and a custom route cannot lose the check. Tables outside any panel stream without a default panel (app default guard, no panel booted). The download request restores the locale of the click.
- Security: the title, caption and footer rows are written as text cells, like the data, so a value starting with `=` (for example a search term echoed in the caption) cannot become a formula.
- A link that cannot be used (expired, used, another user's, action not found) sends the user back to the page with a notification instead of a bare 403/410 page.
- A page header action and a table action with the same name are told apart by the streaming route.
- The bulk export honours `authorizeIndividualRecords()` and the table's `checkIfRecordIsSelectableUsing()`, like core bulk actions: refused rows are skipped as the file streams (`XlsxExporter::filterRecordsUsing()`).
- `->footer()` lines under the data and total rows.
- Memory-safe chunked reads (`lazy()`), a configurable row limit and a friendly notification when it is exceeded. `row_limit`, `streaming.hard_cap` and a `rowLimit()` closure may be numeric strings (`env()` in a published config).
- `ExportsTypedXlsx` trait for Filament's own queued `Exporter` classes: typed cells, widths, frozen header and filter in the XLSX they produce.
- Translations: English, Ukrainian, German, Spanish, French, Italian, Dutch, Polish, Brazilian Portuguese and Turkish.
