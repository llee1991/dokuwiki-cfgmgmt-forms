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
flowchart LR
    A[request_form] -->|submit| B[form_template]
    B -->|instantiates| C[config:requests:CR_*]
    C -->|dataentry| D[cfgHome datatable]
    C -->|dataentry| E[export datatable]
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


## Requirements

DokuWiki Plugins
- [Bureaucracy](https://www.dokuwiki.org/plugin:bureaucracy) — provides `<form>` syntax with `action template` (page creation from template)
- [Pagemod](https://www.dokuwiki.org/plugin:pagemod) — provides `<pagemod>` tag and `action pagemod` for appending status rows (depends on Bureaucracy)
- [Data](https://www.dokuwiki.org/plugin:data) — provides `dataentry` / `datatable` blocks with `cols`, `headers`, `filter`, `sort` options
- [DW2PDF](https://www.dokuwiki.org/plugin:dw2pdf) — provides `?do=export_pdf` for PDF export   
