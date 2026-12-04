# Configuration Management Wiki

A DokuWiki-based change-request (CR) tracking system. Users submit a form,
which instantiates a templated page under `config:requests/`, and the
resulting metadata is automatically listed on a dashboard datatable.

## File Structure

| File | DokuWiki Page | Role |
|------|---------------|------|
| `cfgHome.txt` | `config:home` | Dashboard — form link + live CR datatable |
| `request_form.txt` | `config:request_form` | User-facing intake form |
| `form_template.txt` | `config:form_template` | Skeleton for each individual CR page |
| `export.txt` | `config:export` | Minimal page for PDF export of the datatable |

## Workflow

1. **Dashboard** — User lands on `config:home`, clicks *Create New Change Request*.
2. **Form** — `config:request_form` collects all fields (requester, change type, affected system, location, description, documentation details).
3. **Page creation** — On submit, DokuWiki clones `config:form_template` to `config:requests:CR_YYYY-MM-DD_HH-MM-SS`, replacing every `@@Field@@` token with the submitted value.
4. **Auto-listing** — The new page contains a `dataentry` block whose keys match the datatable `cols`. The dashboard filter (`%pageid%~config:requests:*`) picks it up with no manual linking.
5. **Status tracking** — The CR page has three buttons (Reviewed / Accepted / Completed). Each fires a `pagemod` that appends a row to the status table via the `<pagemod status_update>` anchor.
6. **Export** — `config:export` renders the same datatable in isolation for clean PDF output (`?do=export_pdf`).

## Data Flow

```mermaid
flowchart TD
    A[User opens config:home] --> B[Clicks "Create New Change Request"]
    B --> C[config:request_form]
    C --> D[User fills and submits form]
    D --> E[New CR page created<br>config:requests:CR_*]
    E --> F[Manager opens CR page]
    F --> G[Clicks status buttons:<br>Reviewed → Accepted → Completed]
    G --> H[Status row appended to CR page]
    E --> I[CR appears on dashboard datatable]
    A --> J[Clicks "Download Table as PDF"]
    J --> K[config:export?do=export_pdf]
```   

## Datatable Contract

The datatable reads its cell values from the `dataentry` block in each
CR page. Each value in the `cols` line must have a matching key in that
block, or the column renders empty.

**`cols` line** (in `cfgHome.txt` and `export.txt`):

    cols : %pageid%, Date, Time, Requester, ChangeType, AffectedSystem, SiteLocation

**`dataentry` block** (in `form_template.txt`):

    Date : @@Date@@
    Time : @@TimeDisplay@@
    Requester : @@Requester@@
    ChangeType : @@Change Type@@
    AffectedSystem : @@Affected System@@
    SiteLocation : @@Site/Location@@

> `%pageid%` is special — it's filled in automatically by DokuWiki, not
> by the `dataentry` block.

**To add a column:** add the key to `dataentry` in `form_template.txt`,
add the field to the form in `request_form.txt`, and add the column name
to `cols` in both `cfgHome.txt` and `export.txt`. All four files must be
updated together.   


## System Requirements

- Ubuntu 22.04.5 LTS (Linux 6.8.0)
- PHP 8.5.13
- Apache 2 (mod_php / apache2handler)
- DokuWiki 2026-07-14c "Mort"

## Required Plugins

| Plugin | Version | Purpose |
|--------|---------|---------|
| [Bureaucracy](https://www.dokuwiki.org/plugin:bureaucracy) | 2026-09-05 | Forms, `action template`, `action pagemod` |
| [Data](https://www.dokuwiki.org/plugin:data) | 2026-07-03 | `dataentry` / `datatable` blocks (requires SQLite) |
| [SQLite](https://www.dokuwiki.org/plugin:sqlite) | 2025-12-01 | Database backend for the Data plugin |
| [DataTables](https://www.dokuwiki.org/plugin:datatables) | 2023-08-31 | Client-side table sorting/filtering |
| [Pagemod](https://www.dokuwiki.org/plugin:pagemod) | 2014-11-10 | Inline page modification (status rows) |
| [DW2PDF](https://www.dokuwiki.org/plugin:dw2pdf) | 2026-10-29 | `?do=export_pdf` PDF export |
| [Date](https://www.dokuwiki.org/plugin:date) | 2016-08-28 | `{{date>...}}` timestamp syntax |

## Optional / UI Enhancements

| Plugin | Version | Purpose |
|--------|---------|---------|
| [Bureaucracy Toolbar](https://www.dokuwiki.org/plugin:bureaucracytoolbar) | 2025-09-25 | WYSIWYG toolbar on form textareas |   
