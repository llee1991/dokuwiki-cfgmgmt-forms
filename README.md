# Configuration Management Wiki

A change-request (CR) tracking system built on DokuWiki.

Submit a web form to log a hardware or software change. Each request gets
its own page with a status timeline (Pending → Reviewed → Accepted →
Completed). All requests appear on a single dashboard table that can be
exported to PDF.   

## File Structure

| File | DokuWiki Page | Role |
|------|---------------|------|
| `cfgHome.txt` | `config:home` | Dashboard — form link + live CR datatable |
| `request_form.txt` | `config:request_form` | User-facing intake form |
| `form_template.txt` | `config:form_template` | Skeleton for each individual CR page |
| `export.txt` | `config:export` | Minimal page for PDF export of the datatable |

## Workflow

1. **Dashboard** — User lands on `config:home`, clicks *Create New Change Request*.

   <img width="607" height="378" alt="image" src="https://github.com/user-attachments/assets/410f1873-1f53-4a8c-b8c1-63e8cc61add3" />


2. **Submit form** — `config:request_form` collects all fields (requester,
   change type, affected system, location, description, documentation details).

   <img width="531" height="695" alt="image" src="https://github.com/user-attachments/assets/ec50e070-c7e0-428e-9203-b224eb9dc745" />


3. **Page created** — On submit, DokuWiki clones `config:form_template` to
   `config:requests:CR_YYYY-MM-DD_HH-MM-SS`, replacing every `@@Field@@`
   token with the submitted value.

   <img width="527" height="681" alt="image" src="https://github.com/user-attachments/assets/aa4db042-c125-4bde-a7c3-52bcfbb75ac5" />

4. **Auto-listed** — The new page contains a `dataentry` block whose keys
   match the datatable `cols`. The dashboard filter
   (`%pageid%~config:requests:*`) picks it up with no manual linking.

   <img width="454" height="130" alt="image" src="https://github.com/user-attachments/assets/92b82b10-888b-458c-bf69-9c74f4bdca9a" />

6. **Status tracking** — The manager opens the CR page and clicks through
   the status buttons: Reviewed → Accepted → Completed. Each click appends
   a row to the status table via `pagemod`.

    <img width="527" height="718" alt="image" src="https://github.com/user-attachments/assets/3287ff61-28b8-48b0-aced-88ef32464d03" />

7. **Export** — From the dashboard, click *Download Table as PDF* to get
   a clean table-only PDF (`config:export?do=export_pdf`).

    <img width="526" height="218" alt="image" src="https://github.com/user-attachments/assets/4279ed09-7747-463b-bba9-5ce31d05d7d3" />

   <img width="884" height="813" alt="image" src="https://github.com/user-attachments/assets/0b777202-1b55-41d6-873e-c5eb3d3f138d" />
  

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
