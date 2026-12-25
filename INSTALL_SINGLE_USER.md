# AppMaker for one person on one Windows computer

No web server and no database server: AppMaker runs as an ordinary program, your
browser shows it, and the data is in one Access file. You need 64-bit Windows 10
or 11. For several people, use `INSTALL_IIS.md`.

## 1. Two things from Microsoft

1. The **ASP.NET Core Runtime 10** for Windows **x64**, from
   <https://dotnet.microsoft.com/download/dotnet/10.0>.
2. A **64-bit Access database driver**. You may have it already, with 64-bit
   Microsoft Office. This command in PowerShell tells you; if it shows
   `Microsoft.ACE.OLEDB.16.0`, you are done:

   ```powershell
   (New-Object System.Data.OleDb.OleDbEnumerator).GetElements().SOURCES_NAME -like 'Microsoft.ACE*'
   ```

   If not, install the free **Microsoft 365 Access Runtime**, 64-bit, from
   Microsoft. With 32-bit Office on the computer, the 64-bit driver usually cannot
   be added; use SQL Server Express instead, as in part 3 of `INSTALL_IIS.md`.

## 2. Files

1. Right-click the zip, choose **Properties**, tick **Unblock** if it is there,
   and click OK.
2. Unpack it to `C:\AppMaker`, so that you have `C:\AppMaker\app`.
3. Copy the folder `site-example` and name the copy `site`.
4. Choose a starting database and copy its `whdata.accdb` into `site`:
   `databases\Empty` (for your own application), `databases\HelpDesk` (a ready help
   desk application) or `databases\Sample1` (examples to look at).

## 3. Only this computer (your choice)

Normally everybody signs in with a password **and** a 6-digit code from an
authenticator app on their phone. That is the safest, and it works here too: skip
this part to keep it.

If you do not want the phone, open `C:\AppMaker\site\appsettings.json` in Notepad
and remove the two slashes before `"Auth"`. AppMaker then answers only the browser
on this computer, and the authenticator is a choice. You still need a password.

## 4. The first password

The user **system** manages AppMaker. Open the folder `C:\AppMaker\app`, type
`powershell` in the address bar, press Enter, and run one of these:

- With the authenticator (part 3 skipped). It shows a setup code; on the login page
  choose **First time here? Use a setup code**:

  ```powershell
  .\WhWorkFlow.Api.exe --setup-code system
  ```

- Only this computer. It asks for a new password of at least 12 characters:

  ```powershell
  .\WhWorkFlow.Api.exe --set-password system
  ```

## 5. Start and stop

Double-click **Start AppMaker.cmd** in `C:\AppMaker`. Two small windows open, one
for AppMaker and one for its reports, and then your browser, at
<http://localhost:5000>. Sign in as `system`.

Leave the two windows open while you work; close them to stop AppMaker. For a
shortcut, right-click the file and choose *Send to → Desktop*.

For daily work, add a user for yourself on the **Users** screen and tick **May Use
System**. Then sign in as yourself, and use **Switch to System** under your name
when you need it.

## 6. Backups and upgrades

**Backup:** close the two windows and copy the folder `C:\AppMaker\site` to another
disk. It has your data, your settings and the sign-in key.

**Upgrade:** make a backup, close the two windows, delete the folders `app` and
`reports`, and copy those two from the new zip. Leave `site` alone. The release
notes say whether the database needs anything.

## 7. When something does not work

| You see | Do this |
|---|---|
| A window closes at once | Run `.\WhWorkFlow.Api.exe` as in part 4 and read the message. |
| "provider is not registered" | The 64-bit Access driver is missing; see part 1. |
| "address already in use" | AppMaker is already running, or another program uses port 5000 or 5100. |
| "can only be used on the computer it runs on" | Use the address `http://localhost:5000`. |
