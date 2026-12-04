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
    C -->|pagemod| F[status table]
    F -->|Reviewed / Accepted / Completed| C
```  

## Datatable Contract

The `dataentry` block in `form_template` and the `cols` line in both `cfgHome` and `export` must stay in sync:

    cols : %pageid%, Date, Time, Requester, ChangeType, AffectedSystem, SiteLocation

Adding a column to the datatable requires a matching key in the `dataentry` block, and vice versa.


## Requirements

- DokuWiki
- [Bureaucracy](https://www.dokuwiki.org/plugin:bureaucracy) — provides `<form>` syntax with `action template` (page creation from template)
- [Pagemod](https://www.dokuwiki.org/plugin:pagemod) — provides `<pagemod>` tag and `action pagemod` for appending status rows (depends on Bureaucracy)
- [Data](https://www.dokuwiki.org/plugin:data) — provides `dataentry` / `datatable` blocks with `cols`, `headers`, `filter`, `sort` options
- [DW2PDF](https://www.dokuwiki.org/plugin:dw2pdf) — provides `?do=export_pdf` for PDF export   
