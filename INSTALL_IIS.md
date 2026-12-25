# Installing AppMaker on a Windows server with IIS

For the person who manages the server. Follow the parts in order; each ends with
a check, so go on only when it is right. All commands are for **PowerShell, run as
administrator**. Replace the names in the first block of part 2 by your own.

*If an AI assistant does this for you:* let it do one part at a time and show you
the result of each check. Type passwords, setup codes and recovery codes
yourself; do not give them to the assistant.

## What you get

| Folder | What it is |
|---|---|
| `C:\AppMaker\app` | AppMaker. Replaced as a whole by an upgrade. |
| `C:\AppMaker\reports` | The report module. Replaced as a whole by an upgrade. |
| `C:\AppMaker\site` | **Yours:** the settings, the sign-in key and, with Access, the database. An upgrade never touches it. |
| `reports-source` (in the zip) | The source of the report module, for writing your own reports. Not needed on the server. |

AppMaker and the report module are two web sites with two addresses, for example
`https://appmaker.example.com` and `https://reports.example.com`.

You need Windows Server 2019 or newer (64-bit), and one database: SQL Server
(Express is enough to start), MySQL or Access.

## 1. Windows features and .NET

1. Turn on IIS **first**:

   ```powershell
   Install-WindowsFeature Web-Server, Web-Mgmt-Console
   ```

2. Install the **.NET 10 Hosting Bundle** (Windows) from
   <https://dotnet.microsoft.com/download/dotnet/10.0>, under *ASP.NET Core
   Runtime*. If it was installed before IIS, run its installer again and choose
   *Repair*.
3. Restart IIS:

   ```powershell
   net stop was /y
   net start w3svc
   ```

**Check:** the first command lists a line that starts with
`Microsoft.AspNetCore.App 10.`, the second one says `True`.

```powershell
& "$env:ProgramFiles\dotnet\dotnet.exe" --list-runtimes
Test-Path "$env:ProgramFiles\IIS\Asp.Net Core Module\V2\aspnetcorev2.dll"
```

## 2. Files

Set the names once. Every later part uses them, so when you open a new
PowerShell window, run this block again.

```powershell
$zip         = 'C:\Install\AppMaker_VERSION.zip'      # the file you received
$root        = 'C:\AppMaker'
$appHost     = 'appmaker.example.com'
$reportsHost = 'reports.example.com'
$sqlServer   = 'localhost\SQLEXPRESS'                 # 'localhost' for a full SQL Server
$database    = 'appmaker'
```

If the supplier gave a SHA-256 number for the zip, compare it with
`(Get-FileHash $zip).Hash`. Then unpack:

```powershell
Unblock-File $zip
$unpacked = "$root\unpacked"
Expand-Archive $zip $unpacked
Move-Item "$unpacked\app", "$unpacked\reports" $root
Copy-Item "$unpacked\site-example" "$root\site" -Recurse
```

**Check:** this shows `app`, `reports`, `site` and `unpacked`.

```powershell
(Get-ChildItem $root -Directory).Name
```

## 3. Database

### SQL Server (recommended on a server)

AppMaker signs in with the Windows account of its own web site, so no password is
kept anywhere. The zip has a complete script for each starting database:
`Empty` (AppMaker with nothing in it, for your own application), `HelpDesk` (a
ready help desk application) and `Sample1` (examples to look at).

The commands use `sqlcmd`. If it is not on the server, install *sqlcmd* from
Microsoft, or do the same in SQL Server Management Studio: create the database,
choose it in the toolbar, open `sqlserver.sql` and execute it.

```powershell
$start = 'Empty'      # Empty, HelpDesk or Sample1
sqlcmd -S $sqlServer -E -C -b -Q "CREATE DATABASE [$database]"
sqlcmd -S $sqlServer -E -C -b -I -f 65001 -d $database -i "$unpacked\databases\$start\sqlserver.sql" -o "$root\load.log"
"Exit code: $LASTEXITCODE"
```

**Run a script only on a new, empty database: it deletes the tables it makes and
everything in them.**

**Check:** the exit code is 0, and this shows a number above 0:

```powershell
sqlcmd -S $sqlServer -E -C -d $database -Q "SELECT COUNT(*) AS users FROM whGroupUsers"
```

Then open `C:\AppMaker\site\appsettings.json` in Notepad and make the `Catalog`
part look like this (in this file a backslash is written twice):

```json
"Catalog": {
  "DbKind": "MsSql",
  "ConnectionString": "Provider=SQLOLEDB;Data Source=localhost\\SQLEXPRESS;Initial Catalog=appmaker;Integrated Security=SSPI"
}
```

**You already have an AppMaker database on another SQL Server?** Back it up there
and restore it here (this server's version must be the same or newer) instead of
running a script. Also copy `whauth.key` from the old server's `site` folder into
the new one. Without it, everybody needs a new setup code. **From Access or
MySQL:** on the old installation, as system, use Tools ▾ → **Create Or Run
Scripts** to create a script for *MS SQL Server*, and load that as above.

### MySQL

Make a database and a MySQL user for AppMaker with all rights on that database
only. A script comes from **Create Or Run Scripts** of an installation that runs
on one of the Access databases of the zip (see `INSTALL_SINGLE_USER.md`): create a
script for *MySQL* and load it with the `mysql` command-line program. In
`appsettings.json`, use the MySQL example. The password of the MySQL user is then
in that file; part 4 closes the folder to others.

### Access

Fine for trying AppMaker, and for a few users. Copy
`databases\<name>\whdata.accdb` from the unpacked folder to `C:\AppMaker\site`;
the settings already point there. The server needs a **64-bit** Access database
driver; see part 1 of `INSTALL_SINGLE_USER.md`. Microsoft does not support that
driver for web servers, so use SQL Server or MySQL for a site that matters.

## 4. The two web sites

### Certificate

The sites need `https`: passwords travel over it. Install a certificate that
covers both names in *Local Computer, Personal* (your certificate authority or
your network administrator has the steps), and let DNS point both names to this
server.

**Only for a trial**, make one yourself. Browsers on other computers will warn
about it.

```powershell
$cert = New-SelfSignedCertificate -DnsName $appHost, $reportsHost -CertStoreLocation Cert:\LocalMachine\My
Export-Certificate $cert "$root\trial.cer" | Out-Null
Import-Certificate "$root\trial.cer" -CertStoreLocation Cert:\LocalMachine\Root | Out-Null
# Without DNS: this server finds both names itself. Other computers need the
# same line in their own hosts file, with this server's address.
Add-Content "$env:windir\System32\drivers\etc\hosts" "`r`n127.0.0.1 $appHost $reportsHost"
```

Note the thumbprint of the certificate:

```powershell
Get-ChildItem Cert:\LocalMachine\My | Format-List Subject, DnsNameList, NotAfter, Thumbprint
$thumbprint = 'PASTE IT HERE'
```

### Sites

Each site has its own application pool. The pools never stop for idleness and
restart at 3 at night, because a restart ends open edit transactions and running
reports. Never set more than one worker process.

```powershell
Import-Module WebAdministration
$sites = @(
    @{ Name = 'AppMaker';        Folder = 'app';     Address = $appHost },
    @{ Name = 'AppMakerReports'; Folder = 'reports'; Address = $reportsHost }
)
foreach ($s in $sites) {
    $pool = "IIS:\AppPools\$($s.Name)"
    New-WebAppPool $s.Name | Out-Null
    Set-ItemProperty $pool managedRuntimeVersion ''
    Set-ItemProperty $pool startMode AlwaysRunning
    Set-ItemProperty $pool processModel.maxProcesses 1
    Set-ItemProperty $pool processModel.idleTimeout ([TimeSpan]::Zero)
    Set-ItemProperty $pool recycling.disallowOverlappingRotation $true
    Set-ItemProperty $pool recycling.periodicRestart.time ([TimeSpan]::Zero)
    New-ItemProperty $pool -Name recycling.periodicRestart.schedule -Value @{ value = '03:00:00' } | Out-Null
    New-Website -Name $s.Name -PhysicalPath "$root\$($s.Folder)" -ApplicationPool $s.Name -Port 443 -HostHeader $s.Address -Ssl -SslFlags 1 | Out-Null
    (Get-WebBinding -Name $s.Name -Protocol https).AddSslCertificate($thumbprint, 'My')
}
```

### Rights on the folders

The programs may read their own files. Only AppMaker and administrators may open
the `site` folder; the report module may read just its own settings file there.

```powershell
foreach ($s in $sites) { icacls $root /grant "IIS AppPool\$($s.Name):(OI)(CI)RX" }
icacls "$root\site" /inheritance:r /grant "*S-1-5-32-544:(OI)(CI)F" "*S-1-5-18:(OI)(CI)F" "IIS AppPool\AppMaker:(OI)(CI)M"
icacls "$root\site\reports.json" /grant "IIS AppPool\AppMakerReports:R"
```

SQL Server only: let AppMaker's account into its database. The report module needs
no access; it asks AppMaker.

```powershell
sqlcmd -S $sqlServer -E -C -b -Q "CREATE LOGIN [IIS APPPOOL\AppMaker] FROM WINDOWS"
sqlcmd -S $sqlServer -E -C -b -d $database -Q "CREATE USER [IIS APPPOOL\AppMaker] FOR LOGIN [IIS APPPOOL\AppMaker]; ALTER ROLE db_owner ADD MEMBER [IIS APPPOOL\AppMaker]"
```

## 5. Settings

The files in `C:\AppMaker\site` hold only what differs from the program's own
settings. Lines that start with `//` are remarks.

| File | Setting | Value |
|---|---|---|
| `appsettings.json` | `CustomReports:BaseUrl` | `https://reports.example.com` |
| `appsettings.json` | `Branding:LoginName` | The name on the login page and in the authenticator app |
| `reports.json` | `AppMaker:BaseUrl` | `https://appmaker.example.com`, exactly as people type it |

Edit these files; do not replace them, or the rights of part 4 are lost. After
every change, restart both:

```powershell
Restart-WebAppPool AppMaker; Restart-WebAppPool AppMakerReports
```

Do not set the environment variable `ASPNETCORE_ENVIRONMENT` to `Development` on
this server: it would allow blank passwords. The manual lists all other settings
(maximum file sizes, sign-in rules).

**Check:** the first answers `{"ok":true}`, the second `200`.

```powershell
(Invoke-WebRequest "https://$appHost/health" -UseBasicParsing).Content
(Invoke-WebRequest "https://$reportsHost/login" -UseBasicParsing).StatusCode
```

## 6. The first sign-in

AppMaker has one special user, **system**. It sees AppMaker's own screens, where
applications, users and security are made. It starts without a password, and on a
live site nobody can sign in without one. So make a setup code here on the server:

```powershell
& "$root\app\WhWorkFlow.Api.exe" --setup-code system
```

(It uses your own Windows account for SQL Server. If it may not open the database,
run it as the person who installed SQL Server.)

1. Install an authenticator app on your phone, for example Microsoft Authenticator
   or Google Authenticator.
2. Open `https://appmaker.example.com`, choose **First time here? Use a setup
   code**, and enter `system` and the code.
3. Scan the picture, type the 6 digits from the app, and choose a password of at
   least 12 characters.
4. Print the ten recovery codes and keep them safe. They are not shown again.

Then, so that nobody has to share the system user:

1. On the **Users** screen, add a user for yourself and tick **May Use System**.
   Add yourself to a group. On the **Groups** screen, the **Security** tab decides
   what a group sees.
2. Click your name, choose **User Authenticators**, and make a setup code for that
   user. Do the same for everybody else.
3. Sign in as yourself. When you need the system screens, click your name and
   choose **Switch to System**.

The starting databases contain a few sample users. They have no password, so they
cannot sign in; delete those that you do not use.

**Check:** sign in from another computer, open a catalog, click **Print\Export...**
and make a PDF, and run a report from the **Reports ▾** menu.

When everything works, delete `C:\AppMaker\unpacked` and `load.log`, but keep the
zip.

## 7. Backups

Back up **both** every day, to another computer:

- the database;
- the folder `C:\AppMaker\site`. It has `whauth.key`; without that file all
  authenticator apps stop working and everybody needs a new setup code. Treat a
  copy of it like a password.

SQL Server Express has no scheduler of its own. Let Windows Task Scheduler run a
command like this every night, as an account that may back up the database:

```powershell
sqlcmd -S 'localhost\SQLEXPRESS' -E -C -b -Q "BACKUP DATABASE [appmaker] TO DISK = 'D:\Backup\appmaker.bak' WITH INIT, CHECKSUM"
```

Try once to restore a backup under another database name.

## 8. Upgrading

Read the release notes of the new version first. They say whether the database
needs a script; run it as system with Tools ▾ → **Create Or Run Scripts**.

1. Make the backups of part 7, and choose a time when nobody works.
2. Run the first block of part 2 with the new zip, then:

   ```powershell
   Import-Module WebAdministration
   $unpacked = "$root\unpacked"
   Unblock-File $zip
   Expand-Archive $zip $unpacked
   Stop-WebAppPool AppMaker; Stop-WebAppPool AppMakerReports
   Start-Sleep 10
   Rename-Item "$root\app" app-old
   Rename-Item "$root\reports" reports-old
   Move-Item "$unpacked\app", "$unpacked\reports" $root
   Start-WebAppPool AppMaker; Start-WebAppPool AppMakerReports
   ```

3. Do the checks of parts 5 and 6. If something is wrong, stop the pools, rename
   the old folders back and start the pools.
4. When all is well, delete `app-old`, `reports-old` and `unpacked`.

If you build your own reports from `reports-source`, put your built module in
`reports` instead of the one in the zip.

## 9. When something does not work

| You see | Look at |
|---|---|
| HTTP 500.19 | The Hosting Bundle is missing, or was installed before IIS: run it again and choose *Repair*. |
| HTTP 500.30 or 500.31 | The program did not start. See below. |
| HTTP 503 | The application pool is stopped. |
| "Unable to…" or a login page that cannot check a user | The database: the server name in `appsettings.json`, and the SQL Server login of part 4. |
| Reports ask for a user name and password | `AppMaker:BaseUrl` in `reports.json` is not the address that people use, or this server does not trust the certificate. |
| A script file is refused as too large | The limit is 200 MB. Load larger files with `sqlcmd`. |

To see why a program does not start, look in Event Viewer → Windows Logs →
Application, or start it by hand and read what it says (Ctrl+C stops it):

```powershell
& "$root\app\WhWorkFlow.Api.exe" --urls http://localhost:5999
```

If it starts by hand but not in IIS, the application pool's account lacks a right:
check the folder rights and the SQL Server login of part 4.
