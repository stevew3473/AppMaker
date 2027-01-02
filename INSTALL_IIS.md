# AppMaker on a web server

For somebody who knows IIS. This page has only what is special about AppMaker.
Certificates, addresses, firewalls and backups are your own choice.

**You need** Windows Server 2019 or newer with IIS and the .NET 10 **Hosting Bundle**,
and a database with AppMaker's tables: see step 2 of [INSTALL.md](INSTALL.md). AppMaker
runs on Windows only, whichever database you use. If the Hosting Bundle was installed
before IIS, run its installer again and choose *Repair*.

## Folders

Put these side by side, for example in `C:\AppMaker`:

| Folder | What it is | Rights of the application pool accounts |
|---|---|---|
| `app` | AppMaker, from the zip | Read |
| `reports` | The report module, from the zip | Read |
| `site` | Your settings and `whauth.key`: a copy of `site-example` | AppMaker: **change**. Report module: read, for `reports.json` only. **Nobody else** but administrators. |

## Two web sites

`app` and `reports` are two sites, each with its own address and its own application
pool:

- **https**, because passwords travel over it.
- .NET CLR version: **No Managed Code**.
- **One worker process** (never a web garden).
- **Idle time-out 0**, overlapped recycle **off**, and recycling at a quiet hour. A
  restart ends open edit screens that use transactions, and running reports.
- Never set `ASPNETCORE_ENVIRONMENT` to `Development`: that allows blank passwords.

The report module calls AppMaker, so the server itself must be able to reach
AppMaker's address and trust its certificate.

## Settings

| File in `site` | Setting | Value |
|---|---|---|
| `appsettings.json` | `Catalog` | Your database: `DbKind` and `ConnectionString`. A backslash is written twice. |
| `appsettings.json` | `CustomReports:BaseUrl` | The address of the reports site |
| `appsettings.json` | `Branding:LoginName` | The name on the login page |
| `reports.json` | `AppMaker:BaseUrl` | The address of AppMaker, exactly as people type it |

AppMaker's account needs all rights on its own database, and no others. With SQL Server
and `Integrated Security=SSPI`, that is the account of the application pool, such as
`IIS APPPOOL\AppMaker`; there is then no password in the file. Microsoft does not
support its Access driver in web servers. Restart both pools after a change.

With SQL Server, also ask the database administrator whether `READ_COMMITTED_SNAPSHOT`
can be on in the database. Screens with *Transaction Processing* need it; the manual
explains it under *Transaction processing*. AppMaker never changes this setting.

## The first sign-in

Run this on the server, in the folder `app`, as somebody who may open the database.
**The code is like a password:** use it at once, and do not share it.

```powershell
.\WhWorkFlow.Api.exe --setup-code system
```

On the login page, choose **First time here? Use a setup code**. For everybody else you
do not need this command: add them on the **Users** screen, then click your name →
**User Authenticators** → **New setup code**.

## Check

- `https://your-address/health` answers `{"ok":true}` when AppMaker and its database
  work.
- `site\whauth.key` is there. If not, AppMaker may not write in `site`.
- You can make a PDF with **Print\Export...**, and run a report from the **Reports ▾**
  menu.

## Upgrading

1. Read the release notes, and back up the database.
2. Stop both application pools and wait until the programs have ended.
3. Replace the folders `app` and `reports` with those of the new zip. Keep the old ones
   until all is well. Do not touch `site`.
4. Start both pools, and do the check above.
5. Upgrade the database: one script, or two if you want everything new. See *Upgrading* in
   [INSTALL.md](INSTALL.md#upgrading).

What to back up is in [INSTALL.md](INSTALL.md), under *Your files*.

## When something does not work

| You see | Look at |
|---|---|
| HTTP 500.19 | The Hosting Bundle is missing, or was installed before IIS: run it again and choose *Repair*. |
| HTTP 500.30 or 500.31 | The program did not start: see Event Viewer → Windows Logs → Application. |
| HTTP 503 | The application pool is stopped. |
| A login page that cannot check a user | The connection string, and the rights of AppMaker's account on the database. |
| Reports ask for a user name and password | `AppMaker:BaseUrl` is not the address that people use, or the server does not trust the certificate. |
