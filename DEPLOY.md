# Deploy notes

## Azure resources

All resources live in the **Visual Studio Enterprise Subscription**
(`4d5f5be2-3e19-45b2-99d3-cddcdb3b2e37`, tenant `7e3d121e-7da9-47e4-a7eb-db92a445471d`) —
*not* the corp `hilange@microsoft.com` default. Switch with:

```bash
az account set --subscription 4d5f5be2-3e19-45b2-99d3-cddcdb3b2e37
```

| Component | Resource | RG | URL |
|---|---|---|---|
| Frontend (PWA) | Static Web App `green-pebble-0bad19b10` | (SWA-managed) | https://green-pebble-0bad19b10.1.azurestaticapps.net |
| API (.NET 10) | App Service `hilton-meal-planner-api` (**Linux**, DOTNETCORE:10.0) | `meal-planner-rg` | https://hilton-meal-planner-api.azurewebsites.net |
| Data | SQLite file on App Service **persistent** storage (`/home/data/mealplanner.db`) | `meal-planner-rg` | — |

### Storage / persistence (verified 2026-06-14)

The DB path is **not** the relative `mealplanner.db` in `appsettings.json`.
Production overrides it via an App Service **connection string** setting:

```
DefaultConnection = "Data Source=/home/data/mealplanner.db"   (type: Custom)
```

`/home` on App Service is persistent (backed by Azure Files/SMB), shared
across instances and **survives restarts, deploys, and scale operations**.
So the DB is *not* wiped on deploy — it holds real weekly data now.

Two consequences worth remembering:

- **SQLite WAL mode breaks on `/home`** (WAL uses mmap, which fails over
  SMB). `Program.cs` forces `PRAGMA journal_mode=DELETE;` on startup to
  avoid this. Don't switch it back to WAL.
- **There are no scheduled backups.** Persistent ≠ backed up. A bad
  migration, file corruption, or deleting the app loses everything. The
  only copies are the ones taken when the app moved hosts (see below).

App Service Plan: **B1 Basic, Linux** (`planner-linux-b1` in
`meal-planner-rg`, about $13/month), 1 instance, **Always On enabled**.
It is shared with the theater planner (`hilton-theater-planner`), so the
one plan pays for Always On on both. `httpsOnly` is off.

History: the API was on Linux B1, moved to a free Windows F1 plan on
2026-07-16 to save the $13, and moved back to Linux B1 on 2026-11-29
for Always On, which F1 doesn't offer. App Service
can't change an app's OS in place, so each move deleted the app and
recreated it under the same name (hostname, and so the frontend's
`VITE_API_URL`, preserved), restoring `/home/data` through Kudu's zip API.
The data as it stood just before the November move is in
`theaterplannerbackups/backups/linux-cutover/`. The move also needed
.NET 10: Linux App Service no longer offers .NET 9.

A recreated app gets a new publish profile, so the
`AZURE_WEBAPP_PUBLISH_PROFILE` repository secret must be replaced (see
below), and new apps have basic-auth publishing off — turn it on with
`az resource update --ids <app id>/basicPublishingCredentialsPolicies/scm
--set properties.allow=true`, or CI's publish-profile deploy is refused.

## Frontend deploy

Automatic via GitHub Actions (`.github/workflows/azure-static-web-apps-*.yml`)
on every push to `master`. The workflow injects
`VITE_API_URL=https://hilton-meal-planner-api.azurewebsites.net` at build
time so `web/src/api.ts` points at production.

## API deploy (automatic via CI/CD)

The API deploys **automatically** via GitHub Actions
(`.github/workflows/api-ci.yml`) on every push to `master` that touches
`api/**`, `tests/**`, or the workflow file. The job restores, builds,
runs the tests, then publishes and deploys to App Service using the
`AZURE_WEBAPP_PUBLISH_PROFILE` secret. EF migrations run on app startup,
so a schema change ships by merging to `master` — no manual step.

Watch a run: `gh run list --workflow=api-ci.yml` /
`gh run watch <id>`. The first request after a deploy still waits for the
app to restart; after that, Always On keeps it warm.

### Manual deploy (fallback only — normally unnecessary)

If CI is down and you must push by hand, run from `api/`:

```bash
rm -rf publish publish.zip
dotnet publish -c Release -o publish

# Use Python to zip — NOT PowerShell Compress-Archive (see gotcha below)
python -c "
import os, zipfile
with zipfile.ZipFile('publish.zip', 'w', zipfile.ZIP_DEFLATED) as z:
    for dirpath, _, files in os.walk('publish'):
        for f in files:
            full = os.path.join(dirpath, f)
            z.write(full, os.path.relpath(full, 'publish').replace(os.sep, '/'))
"

az webapp deploy -g meal-planner-rg -n hilton-meal-planner-api \
    --src-path publish.zip --type zip
```

### Gotcha: don't use `Compress-Archive`

PowerShell's `Compress-Archive` writes zip entries with Windows backslash
separators (`runtimes\linux-x64\native\libe_sqlite3.so`). Kudu extracts
on Linux, sees literal backslashes in filenames, and rsync fails with
`Invalid argument (22)` — the deploy returns a 400 and nothing updates.
Use the Python snippet above, 7-zip, or any tool that writes forward-slash
arc paths.

## CORS

`api/Program.cs` allows only `http://localhost:5173` and the Static Web
Apps production origin. If you ever use a LAN IP for phone testing, add
that origin to the `WithOrigins(...)` list temporarily.
