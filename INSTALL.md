# Installing AppMaker

Three steps. Do only as many as you need.

1. **Try it on your own Windows computer.** Three Access databases are ready to open.
2. **Add AppMaker to your own database:** SQL Server, MySQL or Access.
3. **Put it on a web server**, when other people have to use it.

AppMaker is a web application that runs on a Windows computer or server. The people
who use it only need a web browser.

The computer it runs on needs 64-bit Windows 10 or 11, or Windows Server 2019 or newer.

## 1. Try it

Install these from Microsoft:

- the **ASP.NET Core Runtime 10** and the **.NET Runtime 10**, both for Windows **x64**,
  from <https://dotnet.microsoft.com/download/dotnet/10.0>. They are two downloads, each
  under its own heading, and you need both. (The Hosting Bundle for a web server has
  both in one, and so has the SDK.)
- a **64-bit Access database driver**. 64-bit Microsoft Office already has it.
  Otherwise install the free
  [Microsoft 365 Access Runtime](https://support.microsoft.com/office/185c5a32-8ba9-491e-ac76-91cbe3ea09c9),
  64-bit. (With 32-bit Office on the computer, the 64-bit driver usually cannot be
  added.)

Then:

1. Right-click the zip, choose **Properties**, tick **Unblock** if it is there, and
   click OK. Unpack the zip to a folder of your own, for example `C:\AppMaker`.
2. Double-click **Try AppMaker.cmd** and choose a database:

   | Database | What it is |
   |---|---|
   | Help Desk | A ready help desk application |
   | Northwind Sample | Examples of what AppMaker can do |
   | Empty | Only AppMaker, to begin your own application |

3. The first time, choose a password for the user **system**, who manages AppMaker.
   Your browser then opens <http://localhost:5000>. Sign in as `system`.
4. The user system only sets up an application and does not work in it. **To try a
   sample application**, click **System Configuration** at the top right, choose **Run as
   User**, and then **guest**. A yellow bar shows that you work as guest, with a button to
   go back. In an application of your own, give everybody who works in it a user on
   the **Users** screen; they sign in as themselves.
   The Empty database has no application and no guest yet: as system, make your first
   catalogs.

Only your own computer can reach it. Two small windows stay open while you work;
close them to stop. To open another database, close them and double-click **Try
AppMaker.cmd** again. Each database is in its own folder under `try`; delete that
folder to begin again.

The **manual** is in the Help menu.

## 2. Add AppMaker to your own database

AppMaker keeps its own settings in your database, in 47 tables whose names all begin
with `wh`. The **Empty** script makes them.

**Make a backup of your database first.** The script does not touch your own tables.
But where one of the 47 is already there, it deletes it and makes a new, empty one.
So never run it on a database that has AppMaker already.

1. Open any of the three databases of step 1, as `system`.
2. Choose Tools ▾ → **Create Or Run Scripts**, tab **Run SQL Script**.
3. Open the file for your database: `databases\Empty\sqlserver.sql`, `mysql.sql` or
   `access.sql`.
4. **Type the connection string of your database**, and test the connection. If you
   leave it blank, the script runs on the database that you have open now.

   | Database | Connection string |
   |---|---|
   | SQL Server | `Provider=SQLOLEDB;Data Source=SERVER;Initial Catalog=DATABASE;Integrated Security=SSPI` |
   | MySQL | `Server=SERVER;Port=3306;Database=DATABASE;Uid=USER;Pwd=PASSWORD` |
   | Access | `Provider=Microsoft.ACE.OLEDB.16.0;Data Source=C:\folder\file.accdb` |

5. Run the script. The result must show no errors.

You can also run the file with a tool of your own, such as `sqlcmd` or the `mysql`
program.

**SQL Server only: one database setting.** Screens with *Transaction Processing*,
the Catalogs screens included, need `READ_COMMITTED_SNAPSHOT` to be on. It is off in
a new SQL Server database. AppMaker works without it, but then every save in those
screens is final at once and Cancel does not undo it. AppMaker never changes the
setting: ask your database administrator, because it applies to every program that
uses the database. The manual has the command, under *Transaction processing*.

**Open your database.** Copy the folder `site-example` and name the copy `site`. In
`site\appsettings.json`, fill in `DbKind` (`MsSql`, `MySql` or `Access`) and the same
connection string; examples are in the file. In this file a backslash is written
twice. Then give the user system its first sign-in, in PowerShell, in the folder
`app`:

```powershell
.\WhWorkFlow.Api.exe --setup-code system
```

Double-click **Start AppMaker.cmd**. On the login page choose **First time here? Use a
setup code**; you need an authenticator app on your phone. If you are the only user,
on this computer only, you can do without the phone: remove the two slashes before
`"Auth"` in `site\appsettings.json`, and use `--set-password system` instead.

**A setup code is like a password.** Do not mail it, and do not paste it in a chat.

**Take a finished application along.** `HelpDesk` and `Sample1` have the same three
scripts, for a new, empty database. For a database that you made in step 1, the tab
**Create SQL Script** makes a script for any of the three kinds. Such a script also
has the application's own tables, and it replaces tables with the same names.

## 3. A web server

See [INSTALL_IIS.md](INSTALL_IIS.md).

## Your files

The folder `site` is yours: an upgrade does not touch it. Back up two things:

- **Your database**, as often as you need. With Access it may be in `site` itself.
- **`site\whauth.key`**, once. AppMaker makes this file when it starts, and never
  changes it. It protects the sign-ins and the authenticator apps. Without it your
  data and passwords are still good, but everybody needs a new setup code. Whoever
  has it can sign in as anybody, so keep the copy in a safe place, and not together
  with the backups of the database.

## Upgrading

The release notes say whether the database needs anything. Make a backup, stop
AppMaker, and replace the folders `app` and `reports` with those of the new zip. Leave
`site` and `try` alone.

**First decide.** Did your application start as the Help Desk or the Northwind Sample?

* **A. I want everything new.** I changed nothing in the User Configuration tables, or I do not mind
  losing my changes. Do all the steps below.
* **B. I keep my own changes.** Leave out step 4. An application that you made yourself is always B.

The **User Configuration tables** hold what was made on AppMaker's screens: catalogs, cell formats, the
dictionary, toolbars, events and reports. Your Application data, users and groups stay either way.

**Upgrade the database.** AppMaker's setup screens and some new columns are in your
database, so it needs an upgrade too. One script does it, from any earlier release. A new
database from the zip does not need it.

1. Back up the database, and ask everybody to sign out.
2. Start the new version and sign in as `system`.
3. Choose **Tools ▾ → Create Or Run Scripts** and run the file for your kind of database from
   `databases\Upgrade`: `upgrade_access.sql`, `upgrade_sqlserver.sql` or `upgrade_mysql.sql`.
4. Only for **A**: run the script of your application from the same folder, for your kind of
   database: `HelpDesk_user_config_….sql` or `Sample1_user_config_….sql`. Never run the script
   of another application.
5. Choose **Tools ▾ → Build Catalog Details**.
6. Sign out before you open another screen. Then everybody signs in again.

What the upgrade script does:

| | |
|---|---|
| Your data, catalogs, users and groups | Not changed. Missing columns are added. |
| Your cell formats | Kept. A number mask such as `#,##0.00` becomes the check boxes that say the same. Standard formats that you do not have are added, also one that you deleted or renamed. |
| AppMaker's own setup screens | Replaced by the new ones. Changes that you made to these screens are lost; which groups see them is kept. They open with the filters, groups and sort order of the release: the ones that `system` used last are cleared. |

What the script of step 4 does:

| | |
|---|---|
| Your Application data and its tables, users, groups and site names | Not changed. |
| Catalogs, cell formats, dictionary, toolbars, events, reports | **Replaced** by the ones of this release. What you changed or added is gone. |
| Which groups see which catalog | Kept. A new catalog gets the groups that the release gives it, if you have them. |

To keep a catalog that you made yourself, save it first with **Tools ▾ → Export Catalogs**, and
bring it back afterwards with **Import Catalogs**. Then give your groups access to it again in
**Security**.

The script first looks whether your database has the application tables and columns that the
catalogs use. If not, it lists what is missing and changes nothing.

If something goes wrong, a script stops and shows the error. On SQL Server everything is
then as before; on Access and MySQL a part is done. Correct the cause and run it again. You can
run it as often as you like.

**Only a few new catalogs.** With B, the Help Desk catalogs in your database stay as they
are. To take over some of the new ones, make a second database from the new
zip, and copy the catalogs you want with **Tools ▾ → Export Catalogs** and **Import Catalogs**.
The manual explains how, under *Taking over catalogs from a new release*.

## When something does not work

| You see | Do this |
|---|---|
| A window closes at once | Start `app\WhWorkFlow.Api.exe` in PowerShell and read the message. |
| "provider is not registered" | The 64-bit Access driver is missing; see step 1. |
| "address already in use" | AppMaker is already running, or another program uses port 5000 or 5100. |
| "can only be used on the computer it runs on" | Use the address `http://localhost:5000`. |
| "This account is not set up yet" | Make a setup code. For `system`: see step 2. For others: as system, click your name → **User Authenticators**. |
