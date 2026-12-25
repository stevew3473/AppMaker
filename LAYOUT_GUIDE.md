# Custom Reports - Layout Guide

How a report developer builds a custom report: what a report is
made of, where it is defined, and how its page, PDF and Excel file are
written.

**Licence first.** The PDF files are made with **QuestPDF**, a product of
another company. It is free for individuals, for non-profit and open-source use,
and for companies with a yearly gross revenue below 1 million US dollars. A
larger company whose developers write or change reports with it needs to buy its
own licence, and then sets `QuestPDF.Settings.License` in the report code to the
one it bought (the samples say `LicenseType.Community`). Read the current terms
at questpdf.com before you start. ClosedXML, used for the Excel files, is free
for everyone (MIT licence).

In one sentence: **a report is hand-written code over its own SQL
statements.** There is no report designer, no catalog-driven report and no
layout settings to fill in.

- AppMaker side: the report's row and its SQL statements live in AppMaker's
  report tables. The API checks the report's type F List, runs one of its
  statements under the signed-in user and streams the rows
  (`/api/print/stream`) as canonical values, with no locale.
- Reports module side (`reports/WhWorkFlow.Reports`, port 5100): each report
  has its own page (Vue) and its own PDF and Excel code (C#, QuestPDF and
  OpenXML/ClosedXML). The page applies the viewer's locale.

---

## 1. The report model

### 1.1 A report row, its SQL statements and one List

A report is one row in the report tables, its named SQL statements, and the
page and output code in the reports module that its `whModule` names. It
belongs to a **type F List** - a catalog with `whExternalListName` set. The
List is:

- the entry in the Reports menu (only F Lists draw there),
- the assignment unit (grant the List to a group),
- the access gate: a user who can see the List can run every report in it.

Inside a report, the List covers the report's own SQL statements and nothing
else: a report never opens a catalog. Catalog group security still governs
opening a catalog as a normal screen. Revoking access means removing the F
List from the group.

### 1.2 The four tables

| Table | Holds |
| --- | --- |
| `whUserConfigReport` / `whZSystemConfigReport` | one row per report: `whExternalId` (parent key), `whExternalListName`, `whMenuSortOrder`, `whReportId`, `whTitle`, `whModule`, `whActive`, `whMaxRows` |
| `whUserConfigReportSql` / `whZSystemConfigReportSql` | one row per named SQL statement: `whExternalId` (parent), `whListSortOrder`, `whStatementName`, `whDataSource` |

A row in `whZSystemConfigReport` (and its statements in
`whZSystemConfigReportSql`) is a **system** report; a row in
`whUserConfigReport` (and `whUserConfigReportSql`) is a **user** report. The
SQL is executed by AppMaker exactly as written; the set never rewrites table
names. End users only ever see user reports.

Rules:

- `whExternalId` is the parent key: statements point at it, never at the
  list name (one List holds many reports).
- `whReportId` is the report identity (unique per table); `whMenuSortOrder`
  orders the whole list across both tables.
- `whModule` names the report's page in the reports module (its registry
  key, usually the same as `whReportId`). A report whose page is not in the
  module opens with "This report has no page in this reports module".
- A report has at most one statement per name (`whExternalId` +
  `whStatementName` is unique). `main` is the convention for the report's
  main statement.

### 1.3 The report row

`whMaxRows` is optional: the most rows this report puts in a PDF or Excel
file. Blank or 0 uses the installation's print limit. Everything else about
how the report looks and works is written in the report itself.

A report belongs to the type F List(s) of the same set whose
`whExternalListName` is the report row's own. The row owns the identity:
`whReportId` (Id), `whTitle` (Title), `whModule` (Module). The report URL is
derived from the id: `/?report=<id>`.

### 1.4 Where configuration lives

Report definitions live **only** in the AppMaker database, in the report
tables above. There is no `appsettings.json` list and no definitions file. A
database without the report tables has no reports.

The address of the reports app is configured once:
`"CustomReports": { "BaseUrl": "http://localhost:5100" }` in the
`appsettings.json` of the AppMaker server.

Definitions are read from the database per request, so editing a report row
or statement needs **no restart**. A new or changed page is code: build and
restart the reports module.

### 1.5 Opening a report

The top **Reports** menu asks the main API for `/api/report-launch/{id}`.
That returns the report's URL with a short-lived, single-use token; the
reports app hands it back to AppMaker, which checks it and returns a report
session, then removes the token from the address bar. The reports app holds
no signing key and needs no shared secret. A bare or reused link shows a
login form that checks the AppMaker user name and password. The reports
app's `AppMaker:BaseUrl` is the fallback API for the login form and bare
links; an address named inside a token is followed only if it is that
address or is listed in `AppMaker:AllowedBaseUrls`, so several AppMaker
databases can share one reports app by listing them there.

So emailing a link does not help: without a fresh token the coworker must
know the AppMaker user/password.

System reports appear only on the system side: the system identity works on
the system set, and the reports app refuses a user-set report there.

---

## 2. The report's SQL statements

Each statement (`whDataSource`) follows the same rules as a catalog
DataSource: `{field}`, `{{field}}`, `{{{field}}}`, `[[field]]`,
`@USER`-style constants, `<!--@MSSQL:-->` / `<!--@MYSQL:-->` /
`<!--@MSACCESS:-->` blocks and comments.

A report's page asks for a statement **by name**; the SQL text never leaves
AppMaker. `POST /api/print/stream` takes `reportId`, `statement` (default
`main`) and the page's filters and sort. AppMaker checks the report's F List
on every call, then runs:

```sql
SELECT * FROM (<statement>) AS _r WHERE <filters> ORDER BY <sorts>
```

- **Filters** are pushed down into the database, escaped.
  Each filter key must be an **output column name** of the statement (an
  alias counts):
  - `Exact`: a comma list compared as text (`IN`),
  - `Contains`: case-insensitive text,
  - `Not`: a comma list to leave out (`NOT IN`),
  - `Dates`: from / to on a date column (to is inclusive of the whole day).
- **Sort** lists output columns to order by (a leading `-` sorts
  descending). AppMaker adds the `ORDER BY` outside the statement, so the
  database sorts. Column names must be plain identifiers; anything else is
  ignored.
- **Count**: the same statement and filters wrapped in `COUNT(*)`.
- **Limit**: the report's `whMaxRows`, else the installation's print limit
  (`Exports:PdfMaxRows` in AppMaker's `appsettings.json`, 5,000,000 by
  default).

The stream is NDJSON frames: `columns` (key, label, kind, decimals), `row`
(one per row), `page` (progress every 5,000 rows), `count`, `done` (rows,
whether the limit was hit) and `error`. Values are canonical: ISO dates,
`HH:mm:ss` times, JSON numbers, booleans, `null`.

Rules for statements:

- **No `ORDER BY` in a statement.** AppMaker wraps a filtered statement in a
  subquery, and SQL Server refuses `ORDER BY` there. Pass a `Sort` instead.
- **Always sort a heavy statement on MS Access.** Jet plans a wrapped
  statement much better: a statement that takes a fraction of a second wrapped
  can take minutes bare (Appendix C).
- **More than one database type?** Most installations have one, and then the
  statement only has to run there. If a report must also run on another type,
  avoid `IIf`/`CASE`/`COALESCE` or put them inside dialect blocks. The sample
  reports are written that way because they ship for all three.
- A report statement is never paged, so joins, sub-queries and aggregates
  are safe here. This is the home for complex SQL that a grid could not
  page.

**Run SQL Query** runs a statement the way grids page it;
add `-- @NOPAGING` to run it exactly as written. **Resolved SQL** shows the
one statement that ran.

---

## 3. Formatting and locale

- **The stream is canonical.** Dates arrive ISO, numbers as JSON numbers
  (dot decimal, no thousands separators), booleans as booleans. That is the
  raw data, as close as we can get it.
- **The report applies the viewer's locale.** The page uses the browser's
  locale; the print job carries the browser language, and the report's C#
  code formats the PDF with it (`ClientSelection.Culture(ctx.Locale)`): date
  order, decimal marks, grouping, a 12- or 24-hour clock.
- **Dates on the page** use `kit/DateBox.vue`, which shows and reads dates
  in the browser's own format. (A native `<input type="date">` shows the
  Windows short date instead, which can differ.)
- **Excel stores values, not strings.** Write numbers as numbers and dates
  as dates with a number format (`OneOff/Shared/Xlsx.cs`: dates use Excel's
  built-in short date, times follow the report locale's clock).

---

## 4. Writing a report

A report is two files, named after the report:

| Half | File | What it does |
|---|---|---|
| Server | `OneOff/<Name>/<Name>Report.cs` | Implements `IOneOffReport`: `PageAsync(action, ctx)` answers the page's calls (for example `options` and `data`); `RenderAsync(ctx, output)` returns the finished PDF or Excel file. |
| Browser | `ClientApp/src/oneoff/<Name>.vue` | The page: selection row, results, PRINT button. It gets the report as a prop and calls `POST /api/reports/{id}/page/{action}`. |

Register each half with one line: the server half in
`OneOff/OneOffReport.cs` (`OneOffRegistry`), the browser half in
`ClientApp/src/oneoff/index.js`. Both are keyed by the report's `whModule`.

What the reports module does for a report:

- the sign-in, the session and the report's F-List gate (AppMaker checks it
  on every stream);
- `ctx.ReadAsync("<statement>", filters)`: runs one of the report's own
  statements and returns its rows. `SourceFilters` carries `Exact`,
  `Contains`, `Not`, `Dates`, `Sort` and `Limit` (section 2);
- `ctx.StreamAsync(...)`: the same rows one at a time, for reports too big
  to hold in memory; `ctx.CountAsync(...)` counts them without reading
  them. `ctx.RowLimit` is the report's row cap (`whMaxRows`, else
  `Exports:PdfMaxRows`, 5,000,000 by default)
  and `ctx.LastLimitHit` says whether the last read reached it;
- big PDFs in parts: `ctx.WritePartAsync(bytes, ext, firstRow, lastRow)`
  saves one finished part; `RenderAsync` then returns
  `ReportFile.Written`, and the job downloads the parts as one ZIP (or the
  only part as a plain file). Row progress shows in the Print window while
  the report reads;
- the print job: `POST /api/jobs` with `format` (`pdf` | `excel`), `paper`,
  `orientation` and `request` (the page's own filters, which `RenderAsync`
  reads from `ctx.Request`), then progress, cancel and download.

Everything else belongs to the report. The optional helpers in
`ClientApp/src/oneoff/kit/` are `MultiPick.vue` (a multi-select pick field
for short lists), `ClientPick.vue` (a searchable company / contact picker
for long lists - see Appendix B), `DateBox.vue` (a date in the browser's
format), `PrintDialog.vue` (the Print / Export window) and `printJob.js`.
Use them or write your own. Server-side, QuestPDF and ClosedXML are
available, plus two shared helpers in `OneOff/Shared/`:
`ClientSelection.cs` (the Client picker's server half: its `find` search,
the request's client choice turned into filters on `ClientId` /
`ContactId`, and small date and locale helpers; the report needs `contacts`
and `companies` statements) and `Xlsx.cs` (writing a big Excel sheet row by
row).

Rules worth keeping:

- **Put the filters in the request object** so the page and the print job
  read the same thing; PDF and Excel then always match the page.
- **Selection lists come from the report's own statements**. They can be
  based on the data (for example only the button groups that hold main
  catalogs). Read short lists in full; search long ones as the user types
  (a `find` action, as the Activity Detail Report does).
- **Big reports stream.** Show one page in the browser, count the rest, and
  let PRINT stream the whole selection into the file.
- **Name your own headings and formats.** A report never depends on a
  catalog's prompts or formats, so a change to a screen cannot change a
  report.

---

## 5. Where the code lives

All of it is in the reports module, `reports/WhWorkFlow.Reports`. The AppMaker
server itself is delivered compiled and needs no change for a new report.

| Piece | Location in the module |
|---|---|
| Startup (middleware, route mapping) | `Program.cs` |
| Reports (server halves, registry, shared helpers) | `OneOff/` |
| Reports (pages, kit) | `ClientApp/src/oneoff/` |
| Print jobs (progress/cancel/download/parts) | `Jobs/` |
| Report list route | `Reports/ReportRoutes.cs` |
| AppMaker client, report resolver | `AppMaker/` |
| Login/session/theme | `Auth/` |

---

## 6. How to check your work

- Open the report from the **Reports** menu, change the selections, press
  **PRINT**, and open the PDF and the Excel file.
- Compare the totals on the page, in the PDF and in the Excel file. They must
  agree.
- Print once without any selection, to see how long the biggest version takes
  and how it looks across pages.
- Try a selection that finds nothing.
- Print on each paper size and layout you use.

---

# Appendix A - the two system sample reports, deconstructed

Both ship with every database and appear on the system menu under
**Reports -> System Reports**. Both are reports whose SQL statements
live in the report tables (`whZSystemConfigReportSql`).

## Main Catalog Listing

- **Report**: report id `main-catalog-listing`, `whModule`
  `main-catalog-listing`, no `whMaxRows`.
- **SQL statements** (`whZSystemConfigReportSql`), none with `ORDER BY`:
  - `main`: one row per field of every main catalog (type `M`). It joins
    `whUserConfigCatalog` to `whUserConfigCatalogDetails` and, with a left
    join, to `whUserConfigButtonGroup`. Output columns: `ButtonGroupId`,
    `ButtonGroupDescription`, `CatalogId`, `CatalogName`, `IconSortOrder`,
    `FieldId`, `FieldName`, `Prompt`, `ShortPrompt`, `FormatName`,
    `DisplayChars`, `TabPage`, `TabOrder`, `ControlType`.
  - `buttonGroups`: the button groups that hold main catalogs (the Button
    group picker).
  - `catalogs`: the main catalogs (the Catalog picker).
- **Page** (`oneoff/MainCatalogListing.vue`): Display name contains, Button
  group (multi) and Catalog (multi, narrowed to the chosen groups), with
  PRINT on the right. Results: button group, then catalog ("Catalog 1 · Sort
  order 1"), then Field / Prompt / Short prompt / Format / Chars / Tab /
  Order. Tab rows (`Tab1.1`) are shaded.
- **Order**: the user's menu order - button group, then the catalog's icon
  sort order (blank or 0 first), then catalog id; fields by tab page, the tab row
  first, then tab order.
- **Print** (`OneOff/MainCatalogListing/MainCatalogListingReport.cs`): the
  PDF repeats the title band on every page and the catalog heading and
  column titles when a catalog runs onto the next page. The Excel file has
  one flat, filterable sheet.

## Pick List Cross Reference

- **Report**: report id `pick-list-cross-reference`, `whModule`
  `pick-list-cross-reference`, no `whMaxRows`.
- **What counts as a pick list**: a catalog of type `C`. A field uses one
  when its `whSubCatalogId` points at it. A pick list's own key field
  points at itself; those rows are left out. Subform catalogs (type `S`)
  are also reached through `whSubCatalogId` but are not pick lists, so
  they are not listed as pick lists; they do show as users of one.
- **SQL statements** (`whZSystemConfigReportSql`), none with `ORDER BY`:
  - `main`: one row per field that uses a pick list. It joins
    `whUserConfigCatalogDetails` to the catalog that owns the field and to
    the pick list, and, with a left join, to the owner's button group.
    Output columns: `PickListId`, `PickListName`, `CatalogId`,
    `CatalogName`, `CatalogType`, `ButtonGroupId`,
    `ButtonGroupDescription`, `IconSortOrder`, `FieldId`, `FieldName`,
    `Prompt`, `TabPage`, `TabOrder`.
  - `pickLists`: every pick list (the Pick list picker, and the pick lists
    nobody uses).
- **Page** (`oneoff/PickListCrossReference.vue`): Name contains (matches the
  pick list's name or the name of a catalog that uses it) and Pick list
  (multi), with PRINT on the right. Results: one block per pick list ("Pick
  list 58"), then Catalog / Button group / Field / Prompt / Tab / Order. A
  pick list nobody uses says "Not used by any catalog."
- **Order**: pick lists by name; under each, forms in the user's menu order
  (button group, icon sort order, catalog id), then subforms, then other
  pick lists; fields in tab order.
- **Print** (`OneOff/PickListCrossReference/PickListCrossReferenceReport.cs`):
  the PDF repeats the pick list heading and column titles when a pick list
  runs onto the next page. The Excel file has one flat, filterable sheet.

## Building one yourself

1. Write the report's SQL statements and alias every output column. Test
   each one with **Run SQL Query**.
2. In the F List's dialog, add the report row (`whReportId`, `whTitle`,
   `whModule`; the List's own list name comes with it) and its statements -
   `main` for the main one.
3. Write the report's two halves in the reports module and register them
   (section 4), then build and restart the module.
4. Grant the F List to the groups that should run the report.

---

# Appendix B - the Activity Detail Report (a user report), deconstructed

The Help Desk sample's **Activity Detail Report** shows who did what, and
when, across the whole help desk. It is the example of a **big**
report: it is built for a very large number of activities and thousands of
contacts, and its layout is not a plain grid. It is a **user** report, so its
rows live in `whUserConfigReport` and `whUserConfigReportSql`, in the
`Help Desk` List. The sample database has no tickets yet, so the report is empty
until you add some.

- **Report**: report id `activity-detail`, `whModule` `activity-detail`,
  no `whMaxRows`, so the whole table can print; set one (5000, say) to
  cap it.
- **SQL statements** (`whUserConfigReportSql`), none with `ORDER BY`:
  - `main`: one row per ticket activity (`whTicketActivity`) with its
    ticket, the ticket's contact and company, the rate and the ticket
    status. Output columns: `ClientId`, `ClientName`, `ContactId`,
    `LastName`, `FirstName`, `Phone1`, `Phone1Desc`, `Ticket`,
    `TicketTitle`, `TicketStatus`, `StatusColor`, `ActivityId`,
    `UserId`, `ActivityDate`, `ActivityTime`, `Hours`, `Rate`,
    `RateValue`, `Description`.
  - `users`: the users (the User picker).
  - `contacts` and `companies`: searched by the Client picker, never read
    in full.
- **Page** (`oneoff/ActivityDetail.vue`): User (multi), Client
  (`kit/ClientPick.vue`), Activity from and Activity to (the activity's
  own date, not the ticket's due date), with PRINT on the right. The page
  shows the first 200 activities in report order and how many the
  selection covers. There is no browser print: PRINT makes the PDF or
  Excel file.
- **Client picker**: type to search contacts and companies (every word must
  match the name, the company or the phone; "quotes" make a phrase). Pick
  whole companies (all their contacts, however many) and single contacts
  side by side, as **Only these** or **All except these**; the **Selected**
  tab lists what is picked and removes items one by one. Up to 1,000 items.
  The page sends ids, and the server turns them into `Exact`/`Not`
  filters on `ClientId` and `ContactId`.
- **Order** (`Sort`, done by the database): company, contact, ticket,
  activity date, time, user.
- **Layout**: a page per company; under it each contact (name and phone, as
  the ticket shows it) with ticket count and totals, then each ticket and
  title with its totals, then the activities: User, Date, Time, Hours, Rate,
  Rate value, Hours × Rate (calculated), Status (with the status colour) and
  Description. Hours and Hours × Rate are totalled; Rate value is not.
- **Print** (`OneOff/ActivityDetail/ActivityDetailReport.cs`): the PDF
  streams the rows and closes a part about every 50,000 activities, always
  at a company boundary; the last part ends with summary pages by user and
  by company. A result of more than one part arrives as a ZIP. The Excel file (`ActivityExcel.cs`) is written row by row:
  an Activity sheet with a filter and totals that follow the filter, and a
  By user sheet.

---

# Appendix C - the Ticket Budget Report (a user report), deconstructed

The Help Desk sample's **Ticket Budget Report** shows, for every **closed**
ticket, the same table as the ticket's Budgets tab: one line per event
(Admin, Training, QA, Doc, Develop, Design) with the budget, the hours
worked, what is left, the event's rate and rate × actual. Each ticket is
its own small table, and every ticket counts towards one more table at the
end: the report's totals by event, with grand totals.

- **Report**: report id `ticket-budget`, `whModule` `ticket-budget`,
  no `whMaxRows`, in the `Help Desk` List.
- **SQL statements** (`whUserConfigReportSql`), none with `ORDER BY`:
  - `main`: every closed ticket × every activity rate, with correlated
    subqueries for the event name, the budget, the hours worked and the
    budget comment. Output columns: `Ticket`, `TicketTitle`,
    `ClosedDate`, `ClientId`, `ClientName`, `ContactId`, `LastName`,
    `FirstName`, `Phone1`, `Phone1Desc`, `RateId`, `EventId`, `Event`,
    `RateValue`, `Budget`, `Actual`, `BudgetComment`. It keeps a
    separate `<!--@MSACCESS:-->` block: Jet has no `CROSS JOIN` or
    `COALESCE`, and does not allow a comma join next to `LEFT JOIN`s, so
    the cross join sits in a derived table there.
  - `contacts` and `companies`: the Client picker's search (shared with
    the Activity Detail Report).
- **Why it is a good example on MS Access**: a grid could not page this
  statement (as a catalog it would need `-- @NOPAGING`). As report SQL it is
  read whole, and always through AppMaker's sort/filter wrapper - which
  matters: with many tickets Jet runs it in a fraction of a second wrapped, but
  takes minutes as a bare statement. Always give such a report a `Sort`.
- **Page** (`oneoff/TicketBudget.vue`): Client (`kit/ClientPick.vue`),
  Closed from and Closed to, with PRINT on the right. The page shows the
  first 40 tickets and the totals of the whole selection.
- **Order**: company, contact, ticket; events in the Budgets tab's order
  (Admin first).
- **Layout**: a company heading and a contact band (name and phone, as the
  ticket shows it) when they change; then per ticket its number, title and
  closed date, the event lines and a ticket total. Remaining below zero
  (over budget) is red. Rate is not totalled.
- **Print** (`OneOff/TicketBudget/TicketBudgetReport.cs`): the PDF keeps
  each ticket's table on one page and ends with the report totals; the
  Excel file (`BudgetExcel.cs`) has a flat, filterable Budgets sheet and a
  Totals sheet.
