# Initial Setup Needed
## Multiple projects

Place a `.env` file beside `ss_export.py` or `ss_export.exe`:

```dotenv
SMARTSHEET_TOKEN=your_token_here
SMARTSHEET_ASSET_ID=1111111111111111,2222222222222222
```

Each asset ID must identify a project **workspace**, not a sheet. A single ID
remains supported. The same token must have access to each workspace, its folders,
and its Project Schedule sheet. Existing operating-system environment
variables take priority over `.env`; clear them if you want to use the file.

Replace the old `SMARTSHEET_SHEET_ID` setting with `SMARTSHEET_ASSET_ID` and
workspace IDs. Sheet IDs are no longer read. No project name or expected-name
setting is required: the workspace API `name` supplies the project title.

For each workspace, the exporter finds **Project Schedule** directly in the
workspace or in its nested folders. Matching is case-insensitive and ignores
surrounding spaces. Exactly one distinct matching sheet is required. A missing,
duplicate, or inaccessible schedule/folder fails that project rather than
selecting the first match or treating incomplete discovery as successful.

IDs are comma-separated positive numbers. Spaces around IDs are ignored;
repeated IDs are skipped with a notice, preserving the first occurrence's order.
Blank entries (including a trailing comma) and nonnumeric IDs reject the
configuration before any API requests.

The exporter discovers, downloads, and validates all projects sequentially before
generating files. Every project has its own records, summaries, workbook, and Word
document; projects are not merged. All filenames use the local date at batch start.

### Failures and filename collisions

If different workspaces would write the same filenames, the **entire batch is
cancelled before any project exports are written**, leaving existing exports
unchanged. Checks include Windows case-insensitive names and names that become
identical after filename sanitization. Give the workspaces distinct names
and rerun.

Other project-specific discovery, download, validation, or export failures are
reported while remaining valid projects continue. A project is successful only if both files were
written. A file-writing failure may leave partial or preexisting output; do not
use that pair as a successful current snapshot.

Unsuccessful runs write `output/export_errors_YYYYMMDD_HHMMSS.csv` with columns
`sheet_id`, `project_name`, `stage`, `error_message`, and `asset_id`. `asset_id`
identifies the configured workspace; `sheet_id` identifies the discovered schedule
when available. Same-second reports get
a numeric suffix rather than overwrite each other. The report contains no API
token. Text that could be interpreted as an Excel formula is prefixed with an
apostrophe. If the output folder is unwritable, the report-writing error is shown
in the console instead.

The console prints progress and attempted/succeeded/failed/cancelled counts.
Cancelled counts identify prepared projects not exported on a batch cancellation;
collision-affected projects also count as failed. Exit code **0** means every unique
workspace succeeded; **1** means configuration, collision, or expected export errors.
Successful runs do not create an error report (older reports remain on disk).

## Export names

The project name (`sheet_name`) comes from the configured workspace's API **name**.
Row 1's Task Name and the sheet title are not used for project naming. Schedule
row processing, calculations, workbook tabs, and Word sections are unchanged.

Files are saved in the `output` folder beside the script or executable:

- `{sheet_name}_project_data_YYMMDD.xlsx` (the local export date)
- `{sheet_name}_project_summary.docx`

Characters Windows forbids in filenames are replaced with underscores, and trailing
spaces and periods are removed from the filename prefix. The project title inside
the exports is unchanged. Same-day data exports and the project summary overwrite
their previous versions; data exports from earlier dates remain available.

Run the updated script with `python ss_export.py`. The bundled executable is not
updated automatically; rebuild it to use these changes from `ss_export.bat`.

## Standalone asset-name test

`PortfolioNameTest/asset_name.py` reads only the `.env` beside that script,
not the exporter's `.env` or operating-system overrides. Configure
`SMARTSHEET_TOKEN` and one numeric `SMARTSHEET_ASSET_ID` in that file.

From the repository folder, run:

```powershell
python PortfolioNameTest/asset_name.py
```

The lookup detects sheets, folders, workspaces, reports, and dashboards and
prints the API name, asset type, ID, link, and source field as JSON. `--expect`
is optional for standalone diagnostics and returns exit code 1 on a mismatch;
the exporter never requires it. For another project, change the asset ID.
Once the type is known, `--asset-type workspace` avoids probing other endpoints.

The configured test asset was verified as a workspace whose `name` is
`Cx - Case Management (PR00000567)`. This is distinct from a sheet's Row 1
Task Name. The exporter now resolves workspace names and schedules itself;
it does not depend on the standalone test script.

TLS verification is enabled by default. For a trusted enterprise certificate,
set `REQUESTS_CA_BUNDLE` to its CA bundle. `--insecure` disables verification
for troubleshooting only; the live test required it because the local
certificate chain was not trusted.

Run the isolated tests without a token or API access:

```powershell
python -m unittest PortfolioNameTest.test_asset_name
```

## Commands to run to clear variables

### Powershell

```
$env:REQUESTS_CA_BUNDLE=""
$env:SSL_CERT_FILE=""
$env:CURL_CA_BUNDLE=""
```

### Batch file in Windows

```batch file in windows
@set REQUESTS_CA_BUNDLE=
@set SSL_CERT_FILE=
@set CURL_CA_BUNDLE=
```

### If encounter an error like below it is usually related to one of these three variable above.

```ps
PS C:\Users\WaldoDa1\OneDrive - Republic Services\test> pip install pyinstaller
WARNING: Cache entry deserialization failed, entry ignored
WARNING: There was an error checking the latest version of pip.
Defaulting to user installation because normal site-packages is not writeable
WARNING: Cache entry deserialization failed, entry ignored
ERROR: Could not install packages due to an OSError: Could not find a suitable TLS CA certificate bundle, invalid path:
```
You can type echo %CURL_CA_BUNDLE% (any of the above environment variables) to ensure nothing is set to cause this error.  If the output comes back as empty or %CURL_CA_BUNDLE%, you should be fine.  Any other value, run the set commands above.


## Compilation: This python script was compiled (modules are case sensitive) using the command line below.

```bash
python -m PyInstaller --onefile ss_export.py
```

Replace the bundled `ss_export.exe` with the rebuilt executable from `dist`.

## Validation

With the dependencies from `requirements.txt` installed, run:

```powershell
python -m unittest test_ss_export
```

Tests use mocked API data and temporary outputs; no token or live API access is needed.
