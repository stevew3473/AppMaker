# Installing AppMaker on a Windows server with IIS

For the person who manages the server. Follow the parts in order; each ends with
a check, so go on only when it is right. All commands are for **PowerShell, run as
administrator**. Replace the names in the *names block* of part 2 by your own.

*If an AI assistant does this for you:* let it do one part at a time and show you
the result of each check. Type passwords, setup codes and recovery codes
yourself; do not give them to the assistant. Run the commands that show or ask for
one (in parts 6 and 7) in a PowerShell window of your own.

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
   Install-WindowsFeature Web-Server, Web-Mgmt-Console, Web-Http-Redirect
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

Set the names once, in the *names block* below. Every later part uses them, so keep
your version of it in a text file, and run it again when you open a new PowerShell window.

`$sqlServer` is **your** SQL Server: `localhost` for a normal installation,
`localhost\NAME` for a named instance (`SQLEXPRESS` is the usual name of the
Express edition). This shows the names on this server; `MSSQLSERVER` means plain
`localhost`:

```powershell
(Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Microsoft SQL Server').InstalledInstances
```

**The names block:**

```powershell
$zip         = 'C:\Install\AppMaker_VERSION.zip'      # the file you received
$root        = 'C:\AppMaker'
$appHost     = 'appmaker.example.com'
$reportsHost = 'reports.example.com'
$domain      = 'example.com'                          # also goes to AppMaker; '' for none
$sqlServer   = 'localhost\SQLEXPRESS'                 # your SQL Server, see above
$database    = 'appmaker'
$start       = 'Empty'                                # Empty, HelpDesk or Sample1 (part 3)
$thumbprint  = ''                                     # the certificate, from part 4
$unpacked    = "$root\unpacked"
$sites = @(
    @{ Name = 'AppMaker';        Folder = 'app';     Address = $appHost },
    @{ Name = 'AppMakerReports'; Folder = 'reports'; Address = $reportsHost }
)
```

If the supplier gave a SHA-256 number for the zip, compare it with
`(Get-FileHash $zip).Hash`. Then unpack:

```powershell
Unblock-File $zip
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
part look like this, with your own server and database name. In this file a
backslash is written twice, so `localhost\SQLEXPRESS` becomes
`localhost\\SQLEXPRESS`:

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

## 4. The web sites

The order matters: the rights are in place before anybody can reach the sites.

### Application pools

AppMaker and the report module each have their own. The pools never stop for
idleness and restart at 3 at night, because a restart ends open edit transactions
and running reports. Never set more than one worker process.

```powershell
Import-Module WebAdministration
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
}
```

### Rights on the folders

Ordinary users of this server may read the programs but not change them. Only
AppMaker and administrators may open the `site` folder; the report module may read
just its own settings file there.

```powershell
icacls $root /inheritance:d
icacls $root /remove:g "*S-1-5-32-545" "*S-1-5-11"
icacls $root /grant "*S-1-5-32-545:(OI)(CI)RX"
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

### Certificate

The sites need `https`: passwords travel over it. Choose one:

- **Free, from Let's Encrypt**, for a server that the internet can reach. Leave
  `$thumbprint` empty and go on; *Let's Encrypt* below makes the certificate after
  the sites.
- **One that you have or buy.** It must cover both names, and `$domain` if you use
  that. Install it in *Local Computer, Personal* (your certificate authority or your
  network administrator has the steps).
- **Only for a trial**, one that you make yourself. Browsers on other computers warn
  about it:

  ```powershell
  $cert = New-SelfSignedCertificate -DnsName (@($appHost, $reportsHost, $domain) -ne '') -CertStoreLocation Cert:\LocalMachine\My
  Export-Certificate $cert "$root\trial.cer" | Out-Null
  Import-Certificate "$root\trial.cer" -CertStoreLocation Cert:\LocalMachine\Root | Out-Null
  ```

For the last two, note the thumbprint, also in your names block of part 2:

```powershell
Get-ChildItem Cert:\LocalMachine\My | Format-List Subject, DnsNameList, NotAfter, Thumbprint
$thumbprint = 'PASTE IT HERE'
```

### Sites

```powershell
Import-Module WebAdministration
foreach ($s in $sites) {
    New-Website -Name $s.Name -PhysicalPath "$root\$($s.Folder)" -ApplicationPool $s.Name -Port 443 -HostHeader $s.Address -Ssl -SslFlags 1 | Out-Null
    if ($thumbprint) { (Get-WebBinding -Name $s.Name -Protocol https).AddSslCertificate($thumbprint, 'My') }
}
```

### From http and from the bare domain

People type `appmaker.example.com` or `example.com` without `https`. These two
small sites send them to the right address. If the domain already has a web site
elsewhere, set `$domain` to `''`.

```powershell
$redirects = @(
    @{ Name = 'AppMakerRedirect';        From = @($appHost, $domain) -ne ''; To = $appHost },
    @{ Name = 'AppMakerReportsRedirect'; From = @($reportsHost);             To = $reportsHost }
)
foreach ($r in $redirects) {
    $folder = "$root\$($r.Name)"
    New-Item -ItemType Directory $folder -Force | Out-Null
    $to = "https://$($r.To)" + '$S$Q'      # $S and $Q are for IIS: the rest of the address
    Set-Content "$folder\web.config" "<?xml version=""1.0"" encoding=""utf-8""?><configuration><system.webServer><httpRedirect enabled=""true"" destination=""$to"" exactDestination=""true"" httpResponseStatus=""Found"" /></system.webServer></configuration>" -Encoding UTF8
    New-Website -Name $r.Name -PhysicalPath $folder -ApplicationPool AppMaker -Port 80 -HostHeader $r.From[0] | Out-Null
}
if ($domain) {
    New-WebBinding -Name AppMakerRedirect -Protocol http -Port 80 -HostHeader $domain
    New-WebBinding -Name AppMakerRedirect -Protocol https -Port 443 -HostHeader $domain -SslFlags 1
    if ($thumbprint) { (Get-WebBinding -Name AppMakerRedirect -Protocol https).AddSslCertificate($thumbprint, 'My') }
}
```

IIS also has a *Default Web Site*, which shows its welcome page to everybody who
comes by another name or by the bare number. If you do not use it, stop it:

```powershell
Stop-Website 'Default Web Site'
Set-ItemProperty 'IIS:\Sites\Default Web Site' serverAutoStart $false
```

### Let's Encrypt

A free certificate that renews itself. Skip this part if you have another one.

1. **DNS:** a public record for every name (`$appHost`, `$reportsHost` and
   `$domain`) with the public address of your network.
2. **Router and firewall:** send TCP ports **80** and **443** from the internet to
   this server. Let's Encrypt checks through port 80, at every renewal too, so keep
   both open. Open nothing else, above all not SQL Server (1433) or Remote Desktop
   (3389).
3. **win-acme** requests and renews the certificate. Get the file whose name ends
   in `x64.trimmed.zip` from <https://www.win-acme.com>, unblock it and unpack it to
   `C:\Program Files\win-acme`. It must stay there: a scheduled task uses it.
4. Request one certificate for all names. New versions of win-acme use another
   company (ZeroSSL) unless the address of Let's Encrypt is given, as here:

   ```powershell
   Import-Module WebAdministration
   $hosts = @($appHost, $reportsHost, $domain) -ne '' -join ','
   $id = (Get-Item IIS:\Sites\AppMaker).Id
   & "$env:ProgramFiles\win-acme\wacs.exe" --source manual --host $hosts --validation selfhosting --validationmode http-01 --store certificatestore --certificatestore My --installation iis --installationsiteid $id --baseuri https://acme-v02.api.letsencrypt.org/directory --accepttos --setuptaskscheduler
   ```

   To make Let's Encrypt the usual choice when you start `wacs.exe` by hand, put the
   same address in `DefaultBaseUri`, under `Acme`, in its `settings.json`.
5. Give the certificate to **all** sites: win-acme sets it on one only. A renewal
   later replaces it wherever it is used, so this is needed once:

   ```powershell
   $thumbprint = (Get-ChildItem Cert:\LocalMachine\My | Where-Object { $_.Issuer -like "*Let's Encrypt*" -and $_.DnsNameList.Unicode -contains $appHost } | Sort-Object NotAfter | Select-Object -Last 1).Thumbprint
   if (-not $thumbprint) { throw 'There is no certificate from Let''s Encrypt yet: read what win-acme said.' }
   foreach ($name in 'AppMaker', 'AppMakerReports', 'AppMakerRedirect') {
       foreach ($b in @(Get-WebBinding -Name $name -Protocol https)) {
           if ($b.certificateHash -eq $thumbprint) { continue }
           if ($b.certificateHash) { $b.RemoveSslCertificate() }
           $b.AddSslCertificate($thumbprint, 'My')
       }
   }
   ```

6. Did you start with a trial certificate? Remove it when the check below is right:

   ```powershell
   Get-ChildItem Cert:\LocalMachine\My, Cert:\LocalMachine\Root | Where-Object { $_.Subject -eq "CN=$appHost" -and $_.Issuer -eq $_.Subject } | Remove-Item
   Remove-Item "$root\trial.cer"
   ```

**Check:** every https line shows the same certificate, and the task's arguments
have `letsencrypt.org` in them. Then open the site on a phone that is not on your
own network; there must be no warning.

```powershell
Get-WebBinding | Where-Object protocol -eq 'https' | Format-Table bindingInformation, certificateHash
(Get-ScheduledTask 'win-acme*').Actions.Arguments
```

A public site is visited by automatic scanners within hours. That is normal; nobody
can sign in without a password. But do parts 5 and 6 now, not next week.

### Can the server reach its own addresses?

It must, because the report module calls AppMaker. **Check:** both say `True`.

```powershell
foreach ($s in $sites) { (Test-NetConnection $s.Address -Port 443).TcpTestSucceeded }
```

If not (there is no DNS, or the router does not allow it), add the names to this
server's own hosts file. Without DNS, other computers need the same line in theirs,
with this server's address instead of 127.0.0.1.

```powershell
Add-Content "$env:windir\System32\drivers\etc\hosts" "`r`n127.0.0.1 $appHost $reportsHost"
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

**Check:** the first answers `{"ok":true}`, the second `200`. The first one also
tests the database: it reads from it every time, and answers with error 503 when
the database does not respond. So a monitoring program can use this address.

```powershell
(Invoke-WebRequest "https://$appHost/health" -UseBasicParsing).Content
(Invoke-WebRequest "https://$reportsHost/login" -UseBasicParsing).StatusCode
```

## 6. The first sign-in

AppMaker has one special user, **system**. It sees AppMaker's own screens, where
applications, users and security are made. It starts without a password, and on a
live site nobody can sign in without one: the login page then says *This account is
not set up yet. Ask your administrator for a setup code.* For the first sign-in,
that administrator is you. Make the code here on the server, in your own PowerShell
window:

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

This script makes the database backup, checks it, copies it together with the `site`
folder to a dated folder on the other computer, and removes copies older than 30
days there. Every run is noted in `C:\AppMaker\backup.log`, with the reason if it
fails. Save it as `C:\AppMaker\backup.ps1` and change the names at the top:

```powershell
$sqlServer = 'localhost\SQLEXPRESS'          # yours, as in part 2
$database  = 'appmaker'
$site      = 'C:\AppMaker\site'
$to        = '\\OTHERPC\AppMakerBackup'      # a shared folder on the other computer
$dir       = ''                              # '' = SQL Server's own backup folder on this server

$ErrorActionPreference = 'Stop'
function Write-Log([string]$Text) { $Text; Add-Content "$PSScriptRoot\backup.log" "$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')  $Text" }
try {
    if (-not $dir) {
        $dir = "$(sqlcmd -S $sqlServer -E -C -b -h -1 -W -Q "SET NOCOUNT ON; SELECT CAST(SERVERPROPERTY('InstanceDefaultBackupPath') AS nvarchar(400))")".Trim().TrimEnd('\')
        if ($LASTEXITCODE -ne 0) { throw "SQL Server does not answer. $dir" }
        if ($dir -in '', 'NULL') { throw 'SQL Server has no backup folder of its own. Fill in $dir.' }
    }
    $file = "$dir\$database.bak"
    $said = sqlcmd -S $sqlServer -E -C -b -Q "BACKUP DATABASE [$database] TO DISK = N'$file' WITH INIT, CHECKSUM; RESTORE VERIFYONLY FROM DISK = N'$file' WITH CHECKSUM"
    if ($LASTEXITCODE -ne 0) { throw "The database backup failed. $said" }

    # Copied under a temporary name; it gets its real name when it is complete.
    $name = Get-Date -Format 'yyyy-MM-dd_HHmmss'
    $part = "$to\$name.part"
    New-Item -ItemType Directory "$part\site" -Force | Out-Null
    Copy-Item $file $part
    Copy-Item "$site\*" "$part\site" -Recurse
    foreach ($pair in @($file, "$part\$database.bak"), @("$site\whauth.key", "$part\site\whauth.key"), @("$site\appsettings.json", "$part\site\appsettings.json")) {
        if ((Get-FileHash $pair[0]).Hash -ne (Get-FileHash $pair[1]).Hash) { throw "$($pair[1]) is not a good copy." }
    }
    Rename-Item $part $name

    $old = (Get-Date).AddDays(-30).ToString('yyyy-MM-dd')
    Get-ChildItem $to -Directory | Where-Object { $_.Name -match '^\d{4}-\d\d-\d\d_\d{6}(\.part)?$' -and $_.Name -lt $old } | Remove-Item -Recurse -Force
    Write-Log "Backup ready: $to\$name"
} catch { Write-Log "BACKUP FAILED: $_"; exit 1 }
```

**MySQL:** use `mysqldump` instead of the `sqlcmd` lines. **Access:** the
database is in the `site` folder, so leave out everything about `$dir` and `$file`,
and run it when nobody is working.

**The account that runs it.** A scheduled task needs an account that may do three
things: back up the database, read the `site` folder, and write to the shared
folder. The built-in account SYSTEM is usually refused by the other computer. Use a
Windows account that is an administrator on this server and in SQL Server:

- in a domain: a domain account that may write to the share;
- without a domain: make an account with the **same name and the same password** on
  both computers, and give it the right to write, on the share and on its folder.

Only that account and administrators should be able to open the shared folder.

Make the task in your own PowerShell window; it asks for the password of that
account:

```powershell
$who = Get-Credential -Message 'The account that makes the backup (COMPUTER\name or DOMAIN\name)'
$action = New-ScheduledTaskAction -Execute 'powershell.exe' -Argument '-NoProfile -ExecutionPolicy Bypass -File C:\AppMaker\backup.ps1'
$when = New-ScheduledTaskTrigger -Daily -At '02:00'
$how = New-ScheduledTaskSettingsSet -StartWhenAvailable -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 10)
Register-ScheduledTask 'AppMaker backup' -Action $action -Trigger $when -Settings $how -User $who.UserName -Password $who.GetNetworkCredential().Password -RunLevel Highest | Out-Null
Start-ScheduledTask 'AppMaker backup'
```

**Check:** after a minute the result is `0`, and the dated folder on the other
computer has the `.bak` file and the folder `site` with `whauth.key`. If it is not
`0`, read `backup.log`. Look there now and then; nobody hears a backup that stopped.

```powershell
(Get-ScheduledTaskInfo 'AppMaker backup').LastTaskResult
Get-Content C:\AppMaker\backup.log -Tail 3
```

Try once to restore a backup under another database name.

## 8. Upgrading

Read the release notes of the new version first. They say whether the database
needs a script; run it as system with Tools ▾ → **Create Or Run Scripts**.

1. Make the backups of part 7, and choose a time when nobody works.
2. Run your names block of part 2 with the new zip, then this block as a whole. It
   stops at the first error, and puts the old version back if the change fails:

   ```powershell
   & {
       $ErrorActionPreference = 'Stop'
       Import-Module WebAdministration
       $folders = 'app', 'reports'
       foreach ($f in $folders) {
           if (Test-Path "$root\$f-old") { throw "$root\$f-old is still there from an earlier upgrade. Delete it first if you no longer need it." }
       }
       if (Test-Path $unpacked) { Remove-Item $unpacked -Recurse -Force }
       Unblock-File $zip
       Expand-Archive $zip $unpacked
       foreach ($f in $folders) {
           if (-not (Test-Path "$unpacked\$f")) { throw "There is no folder $f in the zip." }
       }
       try {
           foreach ($s in $sites) {
               if ((Get-WebAppPoolState $s.Name).Value -ne 'Stopped') { Stop-WebAppPool $s.Name }
           }
           Start-Sleep 10
           foreach ($f in $folders) { Rename-Item "$root\$f" "$f-old" }
           foreach ($f in $folders) { Move-Item "$unpacked\$f" $root }
           'The new version is in place.'
       } catch {
           foreach ($f in $folders) {
               if (Test-Path "$root\$f-old") {
                   if (Test-Path "$root\$f") { Remove-Item "$root\$f" -Recurse -Force }
                   Rename-Item "$root\$f-old" $f
               }
           }
           throw "The upgrade failed; the old version is back. $_"
       } finally {
           foreach ($s in $sites) { Start-WebAppPool $s.Name }
       }
   }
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
| "This account is not set up yet" | Make a setup code: part 6. For `system`, on the server; for others, as system under **User Authenticators**. |
| `whauth.key` is not in the `site` folder | AppMaker makes it when it starts. It may not write there: check the folder rights of part 4, then restart the pool. |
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
