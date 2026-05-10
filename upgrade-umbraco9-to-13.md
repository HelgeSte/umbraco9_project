# Claude Code Instructions: Upgrade Umbraco 9 → 10 → 13

## Context
- Source: Umbraco 9.5.4, ASP.NET Core (.NET 5), dotnet CLI project
- Database: SQL Server
- Content: Official Umbraco Starter Kit 4.1.0
- Target: Umbraco 13.13.1 (latest stable v13 LTS)
- Required path: v9 → v10 → v13 (two NuGet upgrades, done in-place)

Unlike the v8→v9 migration, this is a true in-place upgrade — no new project folder.
The .csproj file is updated, NuGet packages are upgraded, and the database migrates
automatically on first boot after each step.

## .NET versions required
| Umbraco version | .NET version |
|---|---|
| 9 | 5.0 |
| 10 | 6.0 |
| 13 | 8.0 |

---

## Before starting

### Create a Git branch
```
git checkout -b upgrade/umbraco-13
```

### Back up the database
```sql
BACKUP DATABASE [YourDatabaseName]
TO DISK = 'C:\Backups\umbraco_v9_preupgrade_backup.bak'
WITH FORMAT, COMPRESSION, STATS = 10;
```
Confirm the backup completed before proceeding.

### Confirm current version
Open appsettings.json and confirm the project is on Umbraco 9.x.
Run `dotnet build` and confirm it builds cleanly before starting.

---

## Step 1 — Upgrade Umbraco 9 → 10

### 1.1 — Update the target framework in .csproj
Open the .csproj file and change:
```xml
<TargetFramework>net5.0</TargetFramework>
```
to:
```xml
<TargetFramework>net6.0</TargetFramework>
```

### 1.2 — Upgrade Umbraco.Cms to v10
```
dotnet add package Umbraco.Cms --version 10.8.10
```
(10.8.10 is the latest patch of Umbraco 10)

### 1.3 — Restore packages
```
dotnet restore
```

### 1.4 — Build
```
dotnet build
```

Fix any build errors before continuing. Common v9→v10 issues:
- SQL CE references — not supported in v10. Since this project uses SQL Server,
  this should not apply. If any `Umbraco.Cms.SqlCe` package reference exists,
  remove it from the .csproj.
- The `/Umbraco` folder path can no longer be renamed via configuration —
  remove any such setting if present in appsettings.json.

### 1.5 — Enable unattended upgrade
In appsettings.json, add:
```json
"Umbraco": {
  "CMS": {
    "Unattended": {
      "UpgradeUnattended": true
    }
  }
}
```
This allows the database migration to run automatically on first boot
without requiring manual interaction in the browser.

### 1.6 — Run and verify v10
```
dotnet run
```
Watch the console for migration output. When the site starts:
- Open the backoffice and confirm login works
- Confirm content tree and media are intact
- Check /umbraco/Logs/ for errors

### 1.7 — Commit v10
```
git add .
git commit -m "Upgraded to Umbraco 10.8.10"
```

---

## Step 2 — Upgrade Umbraco 10 → 13

### 2.1 — Update the target framework in .csproj
Open the .csproj file and change:
```xml
<TargetFramework>net6.0</TargetFramework>
```
to:
```xml
<TargetFramework>net8.0</TargetFramework>
```

### 2.2 — Upgrade Umbraco.Cms to v13
```
dotnet add package Umbraco.Cms --version 13.13.1
```
(13.13.1 is the latest stable patch of Umbraco 13 LTS)

### 2.3 — Restore packages
```
dotnet restore

```

### 2.4 — Build
```
dotnet build
```

Fix any build errors before continuing. Common v10→v13 issues:

**Minimal Hosting Model (important):**
Umbraco 13 uses the Minimal Hosting Model. If Startup.cs exists in the project,
its contents need to be moved into Program.cs. Check if Startup.cs exists and
if so, merge it into Program.cs using the minimal hosting pattern:

```csharp
WebApplication.CreateBuilder(args)
    .AddUmbraco(builder.Environment, builder.Configuration)
    .AddBackOffice()
    .AddWebsite()
    .AddDeliveryApi()
    .AddComposers()
    .Build()
    .BootUmbraco()
    .RunAsync();
```

**_ViewImports.cshtml:**
Check /Views/_ViewImports.cshtml. If it contains Smidge references, remove them:
```
@addTagHelper *, Smidge
```
Smidge was removed in Umbraco 13.

### 2.5 — Verify unattended upgrade is still enabled
Confirm appsettings.json still has:
```json
"Umbraco": {
  "CMS": {
    "Unattended": {
      "UpgradeUnattended": true
    }
  }
}
```

### 2.6 — Run and verify v13
```
dotnet run
```
Watch the console for migration output. When the site starts:
- Open the backoffice and confirm login works
- Confirm content tree, media and document types are intact
- Test the starter kit front end loads correctly
- Check /umbraco/Logs/ for any errors
- Clear browser cache and cookies if the backoffice looks wrong

### 2.7 — Commit v13
```
git add .
git commit -m "Upgraded to Umbraco 13.13.1"
```

---

## Step 3 — Push to GitHub

```
git push -u origin upgrade/umbraco-13
```

---

## Troubleshooting

| Error | Fix |
|---|---|
| Build errors after package upgrade | Delete /bin and /obj folders, then `dotnet restore` and `dotnet build` |
| Database timeout on first boot | Add `Connection Timeout=300` to the connection string in appsettings.json |
| Backoffice shows upgrade screen instead of logging in | Make sure `UpgradeUnattended: true` is set in appsettings.json |
| Browser shows old backoffice after upgrade | Clear browser cache and cookies thoroughly — Chrome caches aggressively |
| `UseInstallerEndpoints` error | Remove `u.UseInstallerEndpoints()` from Program.cs — it no longer exists in v13 |
| Smidge error on front end | Remove `@addTagHelper *, Smidge` from /Views/_ViewImports.cshtml |
