# AppMaker (Web Edition) — End User Manual

*West Heaven AppMaker database application development tool, web edition.*

**Date of this edition:** December 2026. This manual describes AppMaker as it
works today. Coming from the old Windows program? Section 22 lists its features
that are not in the web edition, or that work differently.

---

## Contents

1. [Introduction](#1-introduction)
2. [Getting Started](#2-getting-started)
3. [Using the Grid](#3-using-the-grid)
4. [Edit Screens](#4-edit-screens)
5. [Concept: Catalogs and SQL Data Sources](#5-concept-catalogs-and-sql-data-sources)
6. [SQL Variables (Tokens)](#6-sql-variables-tokens)
7. [Data Source Fields](#7-data-source-fields)
8. [Pick Lists](#8-pick-lists)
9. [Calculated Columns](#9-calculated-columns)
10. [Cell Formats](#10-cell-formats)
11. [Row Formats (Conditional Formatting)](#11-row-formats-conditional-formatting)
12. [Tabs and Sub Catalogs](#12-tabs-and-sub-catalogs)
13. [Generators](#13-generators)
14. [Grouping and Column Totals](#14-grouping-and-column-totals)
15. [CSV Export and Printing](#15-csv-export-and-printing)
16. [Report Formats and Print Header Variables](#16-report-formats-and-print-header-variables)
17. [Events (SQL)](#17-events-sql)
18. [Users, Groups and Menu Security](#18-users-groups-and-menu-security)
19. [Site Information](#19-site-information)
20. [Configuration Screens Reference](#20-configuration-screens-reference)
21. [Architecture Notes — How the Web Version Handles Big Tables](#21-architecture-notes--how-the-web-version-handles-big-tables)
22. [Differences From the Old Windows Program](#22-differences-from-the-old-windows-program)
23. [Tips](#23-tips)
24. [Custom Reports](#24-custom-reports)

---

## 1. Introduction

AppMaker builds multi-user database applications from configuration held in
metadata tables — no screen painting and no compiled program. Everything the user
sees (menus, grids, edit screens, drop-downs, printing) is generated from:

* **Catalogs** — SQL statements organised by use:
  * **Main catalogs** — the parent tables (each becomes a menu item with a
    grid, or a custom report).
  * **Sub catalogs** — child tables shown as grids on edit-screen tabs.
  * **Pick catalogs** — validation drop-down lists.
* **Catalog details** — per-field settings (prompts, widths, pick lists, cell
  formats, validation …), generated from each catalog's SQL statement.
* **Generators** — shared edit-screen behaviour (allow add/delete/modify, memo
  rows, row colours …).
* **Groups and users** — who may see and change what.

The web edition runs the same metadata: an ASP.NET server reads the catalog
definitions and serves data pages; a browser client renders the grids and edit
screens. The database can be MS Access, MS SQL Server, or MySQL — the dialect is
selected per statement (see [§5](#5-concept-catalogs-and-sql-data-sources)).

**What is different from the old Windows edition (summary):**

* There is no script language. Custom logic is written as **SQL statements**
  attached to a limited set of **events** (see [§17](#17-events-sql)).
* Crystal Reports and VB plug-ins are gone. Reports are built separately with
  .NET and Vue 3; working samples are included so new ones can be modelled on
  them (see [§24](#24-custom-reports)). Scheduler, Language Settings and
  Branding/Packaging tools are not part of this edition either
  (see [§22](#22-differences-from-the-old-windows-program)).
* Saved per-user Card and Header views are not available. Each catalog offers
  one default grouping and one default sort, both chosen in the View Summary
  dialog; users can still sort, filter and resize columns while working.
* Printing is server-generated: grids and sub-grids print to a downloaded
  PDF (see [§15](#15-csv-export-and-printing)).

---

## 2. Getting Started

### Logging in

Open the application URL and log in with your **User Id** and **Password**.
User accounts are maintained on the **Users** screen (system administration).
On a live site an account without a password cannot sign in; see **Passwords**
below. A person with an authenticator app is then asked for a code; see
**Authenticator app**.

Click the eye in the password box to see what you typed, and click it again to
hide it. The report module's sign-in page has the same eye.

The session always uses the **User Id as stored** — the top-right name next
to **Log out** shows the account's `whName` when one is set (otherwise the
stored User Id), and `{{@User}}` resolves to the stored spelling, whatever
capitalization was typed into the login box.

**Staying signed in.** A sign-in lasts 12 hours in that browser, also when the
server restarts. After that, AppMaker returns to the login screen by itself.
On a computer that only you use, tick **Approve this browser for** on the login
screen and pick 30 or 90 days: you then stay signed in there for that long, also
after closing the browser. If you log out, your password alone gets you back in
until the approval ends; no code from your phone is asked. An approval counts for
one person in one browser on one computer. You can give the browser a name there, such
as *Office PC*, to know it again later under **My Browsers**. The server works out who you
are from the signed sign-in, never from a name the browser sends.

**My Browsers.** Click your name in the top bar and choose **My Browsers** to
see every browser that is signed in as you, when it was last used and when its
sign-in ends. **Remove** ends a sign-in and its approval at once, for example
for a computer you no longer use; reports opened from it end too. **Name** gives a
browser a name, such as *Office PC*. That helps because computers in one office often
show the same address. The browser keeps its name for later sign-ins. **Log out**
ends the sign-in of the browser you are using, but keeps its approval; the list
then shows it as *approved, signed out*. Changing your password or setting up a
new authenticator with a setup code ends all your approvals. The system user can tick **Show
everybody's** and remove anyone's.

**Passwords.** Click your name and choose **Change Password** to change your
own (forgot the current one? Use a code from your authenticator app instead,
see below). A new password needs at least 12 characters, must not contain your User Id
and must not be a well-known password; a few unrelated words in a row work
well. Symbols are allowed but not required, and a password does not run out.
After a change you stay signed in where you are, and your other browsers have to
sign in again. When the system user types a new password for you on the **Users**
screen, you have to sign in again everywhere. The login screen says why.

These rules always apply on a live site, and an account without a password
cannot sign in there. A server in Development (see below) accepts blank and
short passwords, so the sample applications can be tried out.

**Authenticator app.** On a live site everybody signs in with a password and a
6-digit code from an authenticator app on their phone. Microsoft Authenticator
and Google Authenticator both work and are free. The codes are made on the phone
and checked by your own server: no paid service, no e-mail and no text messages.
In a browser that you approve, you are not asked again until the approval ends.

*The first time.* Your administrator gives you a **setup code** of 12 letters
and digits. On the login screen choose **First time here? Use a setup code**,
scan the picture with the app, type the code that the app shows, and choose a
password. The app lists the account under your site's name. You then get ten **recovery
codes**. Print them or keep them in a password manager: each works once, and they
are not shown again.

| What happened | What to do |
|---|---|
| You do not have your phone | Sign in with your password, and type a recovery code where the code is asked. |
| You have a new phone | Click your name, choose **Authenticator App**, then **Set up a new phone**. After signing in with a recovery code this window opens by itself. The old phone stops working for this site. |
| You forgot your password, but are signed in | Click your name, choose **Change Password**, then **I forgot my current password**. It asks for a code from the app. |
| You forgot your password and are not signed in | On the login screen choose **Forgot password?**. You need a code from the app and a recovery code. |
| You have few recovery codes left | **Authenticator App**, then **New recovery codes**. The old ones stop working. |
| You lost the phone and the recovery codes | Ask your administrator for a new setup code. |

If a code is refused, wait for the next one: each code works once. If it keeps
being refused, let the phone set its clock automatically. After ten wrong codes
in an hour, codes are refused for an hour.

*After that.* Type your User Id and password on the login screen. The next screen
asks for the 6-digit code; Microsoft Authenticator calls it the one-time password
code. Each setup replaces the one before it, together with its recovery codes, so
delete the old account in the app. Deleting an account only in the app does not
turn anything off here: your recovery codes still let you in.

*For the administrator: a new user.* Add the user on the **Users** screen and leave the
password empty. Then make a setup code, as below, and give it to them; they choose
their own password with it. Nothing has to be typed on the server.

Signed in as system, click your name and choose **User
Authenticators**. It lists every user and whether they have an authenticator.
**New setup code** makes a code for a new user, or for somebody who lost
everything. Tell it to them in person or by phone, never in the same message as
the site's address. It works once, for three days, and what the person has now
keeps working until they use it. **Remove** is for a stolen phone: it takes the
authenticator away and logs that person out everywhere. An administrator can
still type a new password on the **Users** screen; the authenticator stays. If
you change somebody's User Id, give them a new setup code.

Codes are never compulsory on a server in Development (see below), but a person
who sets one up there is asked for it, and can turn it off again.

**Switch to system.** Nobody needs to share the system user's password. On the
**Users** screen, tick **May Use System** for each person who looks after the
application. They sign in as themselves; when they need it, they click their name,
choose **Switch to System** and type a new code from their own authenticator app
(or a recovery code). On a server in Development, somebody without an
authenticator types their password instead.

- It changes only the browser tab they are in. Other tabs stay as they were, so
  the system screens and the application can be open side by side.
- A bar under the menu says so for as long as it lasts, with a button to go back.
- It ends when they go back or log out, and after 12 hours at the latest, also in
  an approved browser. When **May Use System** is cleared, or their browser is
  removed under **My Browsers**, it ends within half a minute.
- **My Browsers**, **Change Password** and **Authenticator App** are a person's
  own, so they come back after going back. In their place is **Everybody's
  Browsers**.

Only the system user can tick **May Use System**, also when a screen of your own
application shows the user table. Keep the system user's own password and recovery
codes in a safe place for emergencies.

**Run as user.** This is for testing an application, and for solving a problem that
only one person has. It is not a way to work: whoever works in the application signs
in as themselves. Where the data is private, such as payroll, use it only if the
people responsible for that data agree.

Click your name as system and choose **Run as User**. The tab then has that person's
menu, rights and settings,
and a yellow bar shows whose. Their password is not needed. What you change is
really changed, and counts as done by them; only their theme and their saved
filters are left alone. Close open edit screens before you switch.

**Switch Log**, in the same menu, lists who worked as whom, from when until when,
and from which browser. A switch that is not in the log cannot happen: the log
entry is what makes it work.

These need the table `whGroupUsersSwitches` and the column
`whGroupUsers.whMayUseSystem`. Without them the choices are not shown.

**The first sign-in of a new site.** The system user starts without a password
and without an authenticator. On the server, in the AppMaker API's program
folder, run

```
WhWorkFlow.Api.exe --setup-code system
```

It prints a setup code to use on the login screen. The code is like a password:
use it at once, and do not mail it or paste it in a chat. The command uses the same settings as
the server, so the same database. The same command helps when the system user
has lost everything, and it works for any User Id. To change only a password, run
`WhWorkFlow.Api.exe --set-password system` and type the new password twice.

**The settings of a site.** Wherever this manual names the server's
`appsettings.json`, a deployed site has its own file for it: `appsettings.json` in
the folder `site` beside the program folder. It holds only the settings that
differ from the program's own `appsettings.json`. An upgrade replaces the program
folder and leaves the `site` folder alone, so never change the file in the
program folder. Restart AppMaker after a change. The environment variable
`APPMAKER_SITE` can name another folder. In `Catalog:ConnectionString`,
`|SiteFolder|` stands for the site folder, for an Access database kept there.

**Settings for sign-ins**, in the server's `appsettings.json`:

| Setting | Default | Meaning |
|---|---|---|
| `Auth:SignInHours` | 12 | How long a sign-in lasts without an approval, and the longest that Switch to system and Run as user last. |
| `Auth:ApprovalDays` | 30, 90 | The choices on the login screen. An empty text (`""`) offers no approvals. |
| `Auth:MinPasswordLength` | 12 | The shortest new password; never below 8. |
| `Auth:SetupCodeHours` | 72 | How long a setup code can be used. |
| `Auth:MaxWrongCodes` | 10 | Wrong authenticator or recovery codes for one user in an hour before codes are refused for an hour. |
| `Auth:MaxFailedLogins` | 5 | Wrong passwords for one user from one address before sign-ins are refused for a while. |
| `Auth:MaxFailedLoginsPerUser` | 50 | The same for one user from all addresses together. Browsers already signed in are not affected. |
| `Auth:LockoutMinutes` | 10 | How long they are refused. |
| `Auth:ThisComputerOnly` | false | For one person on one computer, without a web server. See below. |

**This computer only.** With `Auth:ThisComputerOnly` set to `true`, AppMaker
answers only the browser on the computer it runs on, at a `localhost` address, and
refuses everybody else. In return an authenticator app is a choice instead of
compulsory. A password is still needed: give the system user the first one with
`WhWorkFlow.Api.exe --set-password system`. Leave it off if you want the
authenticator to stay compulsory, and always on a server that others use.

The list of sign-ins is the table `whGroupUsersSignIns`. A database from before
this list existed does not have it: sign-ins then last 7 days, the login screen
offers no approval, and My Browsers says that the list is missing. When the
table is added, everybody has to sign in once more.

The authenticators are in the table `whGroupUsersAuthenticators`. Without that
table a password is enough. A browser that was signed in before the table was
added stays signed in; remove it under **My Browsers** if it should not. The rows
of both tables are never written to a script, so after moving a site to another
database with a script everybody needs a new setup code. The system user who runs
such a script keeps their own.

**The sign-in key.** The server signs each sign-in with a private key. It makes
the key itself when it starts for the first time and keeps it in the file
`whauth.key` in the `site` folder (without a site folder, in its own program
folder). There is nothing to set up, but the server's account must be allowed to
write in that folder; if it is not, the server's log says so. Keep the file private, as
you would a password: anyone who has it could sign in as any user. **Keep one
copy of it** in a safe place, not together with the backups of the database. The
key never changes by itself, so one copy is enough. The authenticators are
encrypted with it: with a new key, data and passwords are still good, but
everybody has to sign in again and needs a new setup code, starting with the
system user (`--setup-code system`).
To choose the key yourself, set `Auth:Secret` in the server's
`appsettings.json`; the file is then not used.

**Naming your site.** The browser tab and the login card show the name in the
server's `appsettings.json`: set `Branding:LoginName` to the name you want and
clear `Branding:LoginHint`. Until you do, a default name and hint remind you
that the site has not been named.

**How much one request can carry.** Everything a screen **sends** to the server
(a saved record, or the form sent along when a toolbar button opens a related
record) is limited in size, so one oversized request cannot tie up the server's
memory. What the server sends back, such as an exported CSV, Excel or PDF file,
is not affected. The site sets the limit in the server's
`appsettings.json`: `Limits:MaxRequestMB` (default 30 MB, far more than a person
types into a record). Lower it if you want a tighter limit, raise it if your
records really are that large. A request over the limit is refused with
"This is too large to send: N MB. This site accepts up to 30 MB in one
request." Only the system user's SQL script screens (Create Or Run
Scripts) may send more, up to `Limits:MaxScriptMB` (default 200 MB). Load a larger
script with the database's own command-line tool. Under IIS, a value above 200
also needs a larger `maxAllowedContentLength` (in bytes) in the program folder's
`web.config`, and again after every upgrade.

Every save is a request of its own. With transaction processing too, each record
and each child record is counted by itself, not the transaction as a whole.

**How large one image, document or text may be.** Two more settings in
`appsettings.json` limit what can be saved in a single field:

| Setting | Applies to | Default |
|---|---|---|
| `Limits:MaxFileMB` | Images and documents | 3 MB |
| `Limits:MaxTextMB` | Memo and HTML text. Pictures placed inside HTML text count too | 3 MB |

- An empty image or document field shows the maximum, for example **No document
  (Maximum 3 MB)**. A file that is too large is refused as soon as you choose it,
  and the field keeps what it had. You do not have to delete the old file before
  you import a new one.
- A text that is too long is refused when you save. The message names the field,
  its size and the maximum, and what you typed stays on the screen.
- **What is already stored stays.** A file or text that is larger than the
  maximum can be kept, and the rest of its record can be changed as usual. A
  stored text over the maximum can be made shorter but not longer; a new file
  always has to fit.
- The maximums apply to what people save on the screens. SQL scripts, importing
  catalogs and the SQL of events are not limited.
- Use `0` for no maximum. If you raise `MaxFileMB` above about 20, raise
  `MaxRequestMB` as well: a file takes a third more room while it is being sent.

### Roles

| Role | What it sees |
|---|---|
| **System** | Everything, including the AppMaker management screens (Users, Groups, Catalogs, Cell Formats, …) from the *system* metadata set. |
| **End user** | Only the application catalogs their groups have been granted on the *user* metadata set. |

### Production and Development

A server runs in **Production** unless whoever looks after it says otherwise.
Setting the environment variable `ASPNETCORE_ENVIRONMENT` to `Development` for
the AppMaker API, and restarting it, turns Development on; removing it and
restarting turns it off again. It is a setting of the server, not of a login or
of the database.

Development adds two entries to the **system** user's Tools menu, both for
changing AppMaker's own screens rather than your application: **Developer System
Menu Security** and **Developer Build Catalog Details** (see §19). In Production
they are hidden and the server refuses them. Development also shows full error
details to every user, logs each SQL statement and publishes the API's test page
(`/swagger`), so a live site should stay in Production.

### Light and dark theme

The top bar has a small **☾ / ☀** button beside the user name and Log out
button. It switches between the light and dark appearance and saves the choice
in that user's record (`whGroupUsers.whDarkMode`), so it follows the user to
any browser and survives logging out. An administrator can preset the same
flag to choose a user's starting theme; the shipped data has **System** set to
dark and other users to light. The sign-in screen uses the last theme shown in
that browser, so it matches the application when you log back in. The Help
window and About dialog follow the same theme. Printing always uses the light
appearance regardless of the on-screen theme, so dark mode never wastes ink.

### Which metadata set am I in? (`?set=` in the address)

AppMaker keeps two separate metadata sets in the same database:

| Set | Tables | What it holds |
|---|---|---|
| **user** | `whUserConfig*` | The customer application: its catalogs, details and formats. |
| **system** | `whZSystemConfig*` | The AppMaker management screens (Catalogs, Cell Formats, …). |

Catalog **ids are only unique inside a set**, so one id can name two different
catalogs. In the Help Desk sample, user id 63 is *Development* while system id 63 is
*Cell Formats*. Every screen therefore carries its set in the address:

```
/catalog/63?set=user                      -> Development (customer app)
/catalog/63?set=system                    -> Cell Formats (AppMaker)
/catalog/63/edit/1?set=user               -> one Development row
/catalog/63/new?set=user                  -> new Development row
```

* **System** works in the *system* set only, and everybody else in the *user* set
  only. System builds the application but never works in it, so no record can
  be entered by "system". People sign in as themselves to work in it. For a test or
  a problem there is **Run as User** (see [§2](#2-getting-started)).
* An address of the other set opens your own start page, with a message. The
  server refuses System the application's data as well. Building, exporting and
  importing the application's catalogs is done from the system screens.
* Older links without `?set=` still work: after login the address is completed
  with the set that was used.
* Logging out returns to a clean address, so the next login starts from that
  role's default set.

Because the set is part of the address, screens can be bookmarked and shared.
To use the customer app and AppMaker side by side, sign in with **two different
browsers** (for example System in Chrome and an end user in Edge), or two
separate browser profiles; each keeps its own login and address.

### The main screen

* **Left panel** — the application menu: button groups (headings) with one
  button per Main catalog. Within a group, catalogs with no **Sort Order**
  (blank or 0) come first, by catalog id, then the others by Sort Order. Empty
  button groups are hidden. Menu security is
  governed by group membership (see [§18](#18-users-groups-and-menu-security)).
* **Main area** — the grid of the selected catalog.
* **Top bar** — the **Tools** menu (System logins only, see
  [§19](#19-site-information)), the **Reports** menu (when the user has been
  granted any reports, see [§24](#24-custom-reports)), the **Help** menu
  (manual, About, and for System logins the Report Layout Guide), the site
  name, the theme button, the user name (click it for **My Browsers** and
  **Change Password**, see [§2](#2-getting-started)) and **Log out**. The management
  screens (Users, Groups, Catalogs …) are ordinary catalogs on the left menu
  of the *system* set.

---

## 3. Using the Grid

The grid is the heart of the application. The toolbar above it offers:

| Control | Purpose |
|---|---|
| **New** | Add a record (shown when the catalog's generator allows Add). |
| **Edit** | Edit the selected row in the edit screen (shown when Modify is allowed). |
| **Delete / Delete (n)** | Delete the selected row(s) (shown when Delete is allowed and the list is not a **Display Only Grid**). Tick the selection checkboxes, then Delete; the title shows how many rows will be removed. A confirmation asks before deleting. If the catalog has related-record tabs, the confirmation also reminds you to delete related records first where applicable — but not all related records depend on the parent, so check before removing them. That reminder is omitted when the catalog has an **On_ValidateDelete** attachment, which is expected to handle its own related rows — even if the command contains only a comment because the database cascades the delete. |
| **Find in all columns** | Global filter — type text and press Enter. It searches every column of the catalog's SQL, also the ones that are not in the grid (unless the generator has **Only Grid Columns**). Matching is always a "contains" test across columns, including pick **display names** (e.g. filtering `son` finds supplier "…and Sons"). Numbers match their plain digits (`19.99`, not `$19.99`), dates and times match in `yyyy-mm-dd` and `hh:mm:ss` form (e.g. `2026-07` finds July 2026) on every database, and Boolean (checkbox) and picture/blob columns are not searched. Characters such as `%` and `_` are matched as typed. |
| **Filter...** | Opens the **Filter** window: conditions on any column of the catalog, also one that is not in the grid. See *The Filter window* below. |
| **Clear** | Removes all column filters (shown when any are set). To remove one, click its tag above the grid. |
| **Filter row — date/time columns** | Date, date/time and time-only columns use a comparison filter. You can type `= value`, `<= value`, `>= value` or `value to value`, or click the **⋯** button for a small dialog with **Equals / Before / After / Between**. A value with no operator means *equals* (a date alone means the whole day). Time-only columns compare the time of day, not a text substring. The box keeps exactly what you typed (including shorthand such as `oct 23, 26`); the **⋯** dialog shows and rewrites the value in the column's own format. An unparseable value shows no rows plus an error naming the expected format. The same filter is used by CSV, Excel and print, and is remembered per user/catalog until cleared. Other columns are described under *Filter per column* below. |
| **Grouped-by line** | When the grid is grouped, a reference line above the grid names the group columns in level order (see [§14](#14-grouping-and-column-totals)). There is no separate on/off switch: grouping is on whenever the layout carries group fields; **Clear Group** turns it off. |
| **View Summary...** | Opens the dialog where you choose the visible fields, their order, the sort and the grouping for this catalog (saved per user). **Group By...** and **Clear Group** are in this dialog (see [§14](#14-grouping-and-column-totals)). |
| **Print\Export...** | Opens a small floating window (not shown when the catalog's generator has **No Print\Export**). **Print** makes a server-generated PDF (`Catalog.pdf`) with an orientation choice of Auto, Portrait or Landscape. **Excel** and **CSV** export **all filtered rows**, using the same filters, sorts and grouping as the grid. A progress timer and **Cancel** appear while a file is being prepared, and the buttons are disabled until it finishes. Details in [§15](#15-csv-export-and-printing). |
| **⏮ ◀ page ▶ ⏭ + size list** | Paging controls; page size 10, 20, 50, 100, 200 or 500 rows. The page number in the middle is editable — type a page and press Enter to jump straight to it (out-of-range values are clamped). |
| **⟳** | Refresh: reads the list again and keeps the page, sorts, filters and ticked rows. A value changed in the grid is saved at once, but its row stays where it is so that you can go on working down the list; press ⟳ to sort it into place. It also shows changes other people have made. A cell that is still open is saved first; when its value is refused, the cell stays open and the list is not read again. |

### Working with rows

* **Sort** — click a column heading; click again to reverse. The default order
  is the catalog SQL's own `ORDER BY`. Memo, HTML and picture (or other
  binary) fields cannot be sorted: their headings do nothing when clicked, and
  they are not in the Sort list of **View Summary...**. You can still filter on
  memo text. A memo with the cell format **Type Text** is ordinary text and does
  sort.
* **Filter per column** — the filter row under the column headings filters
  individual columns. The small button beside each box chooses the
  comparison: **=** *Equals*, **>=** *Left Partial* (begins with) or **%**
  *Like* (contains). You can also type the comparison in front of the value
  (`=10`, `>=Sm`, `%ton%`). When you just type a value, the column's
  default applies:

  | Column | Default | Notes |
  |---|---|---|
  | Text (and other alpha-like columns) | **>=** | Begins with. Choose **%** for "contains". |
  | Number, currency | **=** | Compared as a number: `18`, `18.00` and `$18.00` all find 18. Type numbers the way your browser's region shows them. In a Percent column type the percent (`6` finds 6%). **>=** and **%** match the plain digits. |
  | Pick list with a display name | **>=** | Matches the display name **or** the stored value (`>=Sm` finds "Smith…"; `5` finds code 5). A numeric stored value is matched exactly, so `5` does not also find 50–59. |
  | Pick list without a display name | **=** for a numeric value, **>=** for text | Matches the stored value. |
  | Boolean (checkbox) | **True** / **False** | A drop-down instead of a box. *True* finds every value that is not false, whichever way the database stores it. |
  | Date, date/time, time | **=** | See the date/time row in the toolbar table above. |

  Text matching ignores upper/lower case, and characters such as `%` and `_`
  are matched as typed. The filters work the same on Access, SQL Server and
  MySQL, and CSV, Excel and print use the same filters as the grid.
* **The Filter window** — **Filter...** opens a window with one line per
  condition: column, comparison, value. A row must meet all of them. Columns
  that are not in the grid are marked *(not in grid)*, and the field of the
  auto-preview row *(preview row)*. Besides the comparisons of the filter row
  it offers:

  | Column | Extra comparisons |
  |---|---|
  | All except Boolean | **is blank**, **is not blank** |
  | Number, currency | **at least**, **at most**, **between** |
  | Date, date/time | **on or before**, **on or after**, **between**, **in next … days**, **in last … days**. The last two count today and move along with the date, also in a remembered filter. |

  Each column can have one condition. They are the same filters as in the row
  under the column headings, so you can start in one place and change them in
  the other. Every active filter is shown as a **tag** above the grid; click a
  tag to remove it. Filters are remembered per user and catalog, and CSV, Excel
  and print follow them, also for columns that are not in the grid.

  A **⚡** marks a column that has an index in the database. *Equals* and ranges
  on such a column are fast on a large table. *Contains* never uses an index.
  Any column can be used, with or without the mark.
* **Inline editing** — click a cell once to edit it in place (where the field
  settings and the generator allow). Clicking another cell saves the edit.
  The keyboard goes from cell to cell, like a spreadsheet:

  | Key | What it does |
  |---|---|
  | **Enter** | Saves and opens the same column one row down, with the value selected: typing replaces it |
  | **Shift+Enter** | The same, one row up |
  | **Down** / **Up** | The same as Enter and Shift+Enter, in text and number cells |
  | **Tab** / **Shift+Tab** | Saves and opens the next or previous cell; after the last cell of a row, the next row |
  | **Ctrl+Enter** | Saves and closes the cell |
  | **Esc** | Closes the cell without saving |

  Cells that cannot be edited are skipped, and so are check boxes. On the last
  row of the page Enter saves and closes the cell. A value that is refused
  keeps you in, or brings you back to, its cell, with the reason below it. In a
  column with spin buttons Down and Up change the number, and in a pick list
  Down opens the list; use Enter to go on. After a row is picked from an open
  list, the cell is saved and closed.
* **Date cells** keep the value text visible beside the same calendar button
  used in edit screens; click anywhere on that button to open the picker.
  Double-clicking the cell opens the full edit screen and cancels a pending
  picker instead of leaving it hanging over the dialog.
* **Boolean cells** toggle when you click the **checkbox itself** (a cell
  click just selects the row). A double-click on the checkbox opens the edit
  screen with the value untouched. A box that may not be changed in the grid
  (Display Only, No Change, No Grid Edit, Disable If ...) does not react to a click.
* **Open the edit screen** — double-click any row (including sub-grid rows).
* **Selection** — the leftmost checkbox column selects rows for deletion. The
  column heading checkbox selects the whole page.
* **Grouping** — choose **Group By...** in **View Summary...** (or let the
  catalog's *Initially Group By Column* preset it) to group the rows with
  counts, labels and totals; **Clear Group** in the same dialog turns it off
  (see [§14](#14-grouping-and-column-totals)).

### The monthly calendar

A catalog can open as a **calendar with the grid beside it**. It works for any
table that has a date column: tickets by due date, appointments, activities,
contracts by expiry date. Drag the bar between the two to resize them. The
calendar has three views: **Month**, **Day planner** and **Schedule**.

* **The calendar shows the rows on the grid's current page**, and nothing
  else. A label above the calendar tells you how many rows that is and which
  page. To see other
  rows, use the grid: go to another page, filter or sort it, or choose more
  rows per page (up to 500).
* In the Month view, **Today**, **<**, **>** and the month and year lists only
  change the month you are looking at. They do not load other rows, so a month can be empty
  because its rows are on another page of the grid.
* **Click a row in the grid** (or its preview line) and the calendar goes to
  that row's month and highlights its entry. When the day has more than three
  entries and yours is not one of the first three, the **…N more** line is
  highlighted instead. A row without a date has no entry, so the calendar stays
  where it is.
* **Click an entry in the calendar** and the grid highlights the row and
  scrolls to it. **Double-click** the entry to open the edit screen.
* **…N more** opens a window with all the entries of that day. Click a **day
  number** to open that day in the Day planner.
* After the grid loads, the calendar goes to the month of the first row that
  has a date. After you save a record, or move to the next one with the arrows
  in the edit screen, it follows that record.

To see one person's appointments over several years, filter the grid on that
person and sort it by date. Then step through the rows: the calendar follows.

**Day planner and Schedule**

* **Day planner** shows one day as a list, with the details of the selected
  entry beside it.
* **Schedule** shows one to seven days (**Days**) on a time scale. **Split by**
  puts the entries in lanes, one for each value of the Category, Provider or
  Pivot column. **Flip** turns the schedule: time runs down or across.
* Both views set the grid's **filter on the date column** to the days you are
  looking at, so the grid loads exactly those rows. You see that filter in the
  grid. It takes the place of a filter you had on that column; yours comes back
  when you return to **Month**, and only yours is remembered. If a day has more
  rows than one page of the grid, the label says so: choose more rows per page,
  or go to the next page.
* Entries at the same time stand side by side. When there are too many, **+N**
  opens a window with all of them. Entries outside the hours of the day are
  counted in a strip marked **earlier** (also entries without a time) or
  **later**; click the number to see them.
* An entry never runs into the next day. A short entry is drawn one time
  increment high, so that you can read and click it.
* Without a Start Time Column there is no time scale, and the Schedule lists the
  entries of each day.

**Setting it up**

1. In **Schedule Settings** add a row. These columns are used:

   | Setting | What it does |
   |---|---|
   | **Start Date Column** | The date that decides on which day a row appears. Required. |
   | **Description Column** | The text of the entry, always shown as plain text. |
   | **Start Time Column** | Optional. The time of day of an entry. It gives the day views their time scale. |
   | **Duration Hours Column** | Optional. The length of an entry in hours, such as 1.5. |
   | **Daily Start Time**, **Day Length In Hours**, **Time Increment Minutes** | The time scale of the Schedule. Blank means 7:00, 11 hours and 30 minutes. |
   | **Category Column** | Optional. Gives the entry its colour. The column needs a pick list, and the colour is taken from the first column in that pick list whose **Cell Format** has **Type Color** checked (see §10). If no column has one, the entries show no colour. |
   | **Provider Column**, **Pivot Column** | Optional. More choices for **Split by**, next to the Category Column. The Schedule starts with the Pivot Column. |
   | **Category / Provider / Pivot Heading** | The names shown in the **Split by** list. |
   | **Date Cell Format**, **Time Cell Format** | How the calendar shows dates and times. Pick a cell format (see §10). Blank uses the style of your browser. |

   **Date Heading** is not used.
2. Open the catalog in **Catalogs: Main** and pick that row in the **Schedule**
   field. Clear the field to get the plain grid back.

The columns you name must be in the catalog's data source.

**Speed, and whether to index the date column**

The calendar runs no query of its own, so it adds nothing to the time the grid
needs. **An index on the date column is not needed for the calendar.** It does
help when people often *filter* a large table by date, which the Day planner and
the Schedule do. In a test on an Access table of about 50,000 rows, the rows of
one day loaded in less than half the time with an index. Loading an ordinary
page of the grid, also sorted by the date, took the same time with and without.

---

## 4. Edit Screens

Double-click a row or press **New** to open the edit screen — a floating window
with the catalog's fields laid out from the metadata (field order follows the
SQL statement's column order; multiple tab pages when the catalog defines tabs).
The dialog takes keyboard focus as soon as it opens, for both New and Edit, so
Tab moves inside it rather than into the grid behind.
Date fields show the formatted date in a long text box; the small calendar
button beside it opens the picker when you click **anywhere on the button**,
not only on the tiny glyph. A **Cell Format** mask (for example `MMM d, yyyy`)
overrides the browser default, and the grid's filter box uses that same mask.
**Date/time fields** (such as *Entered* on My Tickets) work the same way: the
text box shows the date and time, and the same button opens a picker for both.
The grid's inline date and date/time editors
use that button too, so the dialog and the grid show the same icon. Dates and
times are displayed in the **browser's locale** (for example `16/12/2026` in
en-GB and `12/16/2026` in en-US); the stored value is always an ISO wall-clock
value, so changing locale only changes how it is shown, never which day is
saved. Typing a date in the local pattern is accepted as well as using the
picker.
A date/time field whose Cell Format has a date-only mask (for example
`MMM d, yyyy`) shows just the date; the time value is still stored behind it.
**Time fields** use the same boxed button with a clock glyph, and show the
seconds (for example `7:57:00 PM`) in the grid and the edit screen.
A date field needs no Cell Format for its default look, but a Cell Format of
`DateShort`, `DateMedium` or `DateLong` changes how it is shown (for example
`11/18/2026`, `Nov 18, 2026` or `November 18, 2026`).

**Buttons:** **Ok** (save and close), **Cancel** (close without saving),
**Apply** (save and stay), **Delete** (shown on an existing record when the
generator allows it) and **Print\Export...** (this record as PDF, Excel or CSV;
see [§15](#15-csv-export-and-printing)). Ok and Apply appear only when the
generator allows changes.

**Close ✕ (title bar):** the ✕ in the window's top-right corner closes the
screen. If nothing in the screen — or in
any open child screen below it — has been changed, it closes at once.
Otherwise it asks **"Do you want to save the changes you made?"**

* **Yes** — saves the whole stack: each open child screen first (deepest
  first), then the screen itself, exactly as if you had pressed OK on each.
  If any screen fails validation the chain stops there, everything stays
  open and the error is shown on the failing screen.
* **No** — discards the changes on the whole stack and closes it.
* **Cancel** or the question's own **✕** — dismisses the question and returns
  to editing.

Drag the question by its caption to see what is behind it.

**Child screens open side by side.** Opening a row from a tab's grid (or
from a toolbar button) opens a child screen without closing the ones already
open: a screen can have any number of children, each on its own record and
from any tab. They open slightly offset from each other; click one to bring
it to the front. Opening a row that already has a screen open brings that
screen forward instead of opening a second one. The **record arrows** stay
with the most recently opened screen from a grid: an older screen from the
same grid loses its arrows, and moving with the arrows replaces the screen
they are on.

**OK saves the whole stack too:** pressing OK on a screen with open child
screens saves each changed child first (deepest first, then each open child
in turn), then the screen itself. If a child fails validation, the screen
stays open and nothing is closed — the error is shown on the failing child
so you can fix it and retry. (Apply stays single-screen: it saves only the
screen it is on.)

**Delete asks first.** Pressing **Delete** shows a **Yes / Cancel** confirmation;
**Cancel** simply returns to editing. The question also says how final the
delete is: in a screen with transaction processing, a row deleted on a tab or in
a screen opened from it comes back with **Cancel** on the main screen, and is
gone for good with its **OK**. Any other delete cannot be undone.

A record with related-record tabs also brings a reminder to remove
related records first where applicable — some related records are independent
of the one being deleted, so check before removing them. A catalog with an
**On_ValidateDelete** attachment skips that reminder, because it handles the
cleanup — the attachment may contain only a comment when the database cascades
the delete (see §17). If a child edit
screen is open with unsaved changes, a *second* confirmation warns that
deleting will close that screen and discard its changes; **Yes** on that
prompt is required to go ahead.

**Validation before a save is accepted:**

* **Must Input** fields must not be blank (custom message via *Must Input
  Message*). The same goes for a field with **Must Input If Field Set**, while
  its condition is true.
* **Minimum / Maximum Value** are enforced on numeric fields.
* **A number has to fit its column.** AppMaker asks the database what each
  number column can hold, and checks when you leave the field and again when you
  save. What is refused stays on the screen until you correct it:
  * not a number, such as `1.52-` or `12x3`: *Hours must be a number.*
  * too large for the column: *Dependents can be at most 999.*
  * decimals in a whole-number column: *Dependents must be a whole number.*
  * too many digits to be stored exactly: *Amount can have at most 15 digits.*
    (7 digits in a single-precision column, 6 in a MySQL float.)

  More decimals than the column holds are rounded, and the field shows the
  rounded number before you save. Numbers that are already stored are not
  checked until you change them.
* **On_Validate…** events can block the save with a message, or ask first
  (see [§17](#17-events-sql)).

If somebody else changed the row since you loaded it, the save is refused with
**"The data has changed since you read it. Please reload before making
changes."**, followed by the catalog and the key of the row. Reload the grid (an
edit screen: close it first), then make your change again.
This optimistic locking protects every add, change and delete.

### Image and document fields

**Import File…** puts a file into the field. Any type of file is kept exactly as
it is; the type decides whether an image field can show it:

| Type | Edit screen and grid | Print |
|---|---|---|
| JPEG, PNG, GIF, BMP, WebP | shown | printed |
| AVIF | shown | type and size only |
| HEIC | shown in Safari; type only in other browsers | type and size only |
| TIFF, SVG and all other files | type only | type and size only |

- **[No image]** means that the field is empty.
- **[HEIC image, cannot be shown here]** means that a file is stored, but
  this browser cannot show its type. **[Unknown file type, cannot be shown here]**
  means that the type was not recognized. **Open (download)…** gives you the
  file, so you can open it in another program. The grid shows the type, for
  example **[HEIC image]**.
- HEIC is the format many phones use for photos. Safari can show
  them. For a photo that everyone can see and print, save it as JPEG first and
  import that file. On an iPhone,
  **Settings > Camera > Formats > Most Compatible** makes the camera take JPEG
  photos from then on.
- In a document field, **Open (download)…** gives you the original file.

### Transaction processing: a record and its tabs in one transaction

Normally every change in a tab grid (an inline edit, an added row, a delete)
is saved the moment you make it, and Cancel on the main screen only discards
the main form. When a main catalog has **Transaction Processing** switched on
(the `whTransactionProcessing` Yes/No setting on the Catalogs screen), its
edit screen runs inside **one database transaction** from the moment it opens
until it closes. The setting is made on the main catalog only; its child
catalogs (the tabs) follow it. The system screens (signed in as **system**)
work the same way: switch it on for a system catalog on the system set's
Catalogs screen.

**SQL Server: one database setting is needed.** Transaction processing works
on SQL Server only when `READ_COMMITTED_SNAPSHOT` is on in the database. With
it, lists show the last committed values of a row that somebody is changing.
Without it, every list that includes such a row would hang until that person
presses OK or Cancel.

* The setting is **off** in a new SQL Server database, and on in a new Azure SQL
  Database.
* **AppMaker never changes it.** Ask your database administrator to switch it
  on. It applies to every program that uses the database, and it stays on until
  somebody switches it off. The command disconnects everybody who is using the
  database and rolls back what they have not committed:

  ```sql
  ALTER DATABASE [YourDatabase] SET READ_COMMITTED_SNAPSHOT ON WITH ROLLBACK IMMEDIATE
  ```

* This shows whether it is on (1) or off (0):

  ```sql
  SELECT is_read_committed_snapshot_on FROM sys.databases WHERE database_id = DB_ID()
  ```

* **While it is off, the Transaction Processing check box is ignored**, on your own
  catalogs and on the system screens (Catalogs included). The screens work like
  any other: every save, tab row and build is final at once, Cancel does not undo
  it, and **Min Rows** is not checked. Building a catalog that has the box checked
  gives a warning.
* AppMaker reads the setting each time a screen opens. After it is switched on,
  refresh the page; no restart is needed.

MySQL and MS Access need no setting.

Everything done in the screen takes part: the record itself, the rows of its
tabs, the screens opened from tab rows (and their tabs), pick lists, the
screen's events (On_BeginFormChange included) and its printouts. Changes are
written to the database straight away, inside the transaction, so totals,
calculated columns and events see them at once. Other people do not see them
until they are committed.

* **The title bar shows which kind of save you are in.** The main screen
  shows a blue **Transaction** label. A screen opened from one of its tab rows
  shows **In <main screen> transaction** (for example *In Orders
  transaction*): its OK and Apply save into the main screen's transaction, and
  nothing is committed until the main screen's OK (hover over the
  label or the buttons for a reminder). Screens without Transaction
  Processing show no blue label: their OK and Apply save at once.
* **An amber Not applied label, on every edit screen, means something in it
  is not saved yet.** It shows next to the blue label, or alone on a screen
  without Transaction Processing, and goes away once Apply or OK has saved
  it. On a main screen with Transaction Processing, once everything is saved
  but not yet committed, the amber label reads **Not committed** instead; it
  also counts what was done in its tabs and in the screens opened from them.
  While an amber label shows, the browser asks before you leave the page with
  F5, another address or a closed tab.
* **One screen per record.** You can have a record open in only one edit screen
  with Transaction Processing at a time. Opening it again (in another browser
  tab, for example) shows it read-only, and asks whether to **Take over**.
  Take over is for when the other screen is stuck, such as a browser that
  closed or crashed with the record open: it ends that screen's
  transaction, rolls back whatever was not committed there and releases its
  locks, and you edit in the new screen instead. If the other screen was
  still open somewhere, it says it was taken over the next time it is used.
  Only your own screens can be taken over; **Keep read-only** leaves the
  other screen alone: you can look, move between the tabs and print, but
  nothing can be changed, the rows on the tabs included. People who use
  *Switch to system* at the same time are still different people here: one
  cannot take over the other's screen.
* **Apply** saves the form inside the transaction and keeps the screen open.
  It does **not** commit: the label then reads *Not committed*.
* **OK** saves the form, commits everything and closes the screen. **Yes** on
  the close question does the same.
* **Cancel**, **No** on the close question, or closing the screen rolls back
  everything done in the screen, Applies included. Closing the browser tab
  does the same.
* **Moving to the next or previous record** (the arrows in the title bar)
  saves and commits the record you leave, like OK, and the next one opens in
  a new transaction.
* **Delete** of the main record commits it together with everything else done
  in the screen.
* **A new record** is saved inside the transaction as soon as you open one of
  its tabs that has rows (or press **Apply**). It gets its AutoNumber, the
  screen switches to changing the record, and its On_BeginFormChange event
  runs, so rows the event creates (a ticket's categories and budgets, for
  example) appear on the tabs straight away and you can add rows of your own.
  Nothing is committed: **Cancel** removes the record and all of those rows.
  An AutoNumber used this way and then cancelled is not given back. Fill in
  the record before opening such a tab; a blank new record is not saved.
  The same happens on a new record in a screen opened from this one. **Cancel**
  in that inner screen only closes it: a record it already saved stays, until
  the main screen is cancelled.
  Screens without Transaction Processing still need **Apply** before rows can
  be added on a new record's tabs.
* **Minimum rows on a tab.** A tab row can require its sub catalog to hold a
  minimum number of rows (**Min Rows**, `whMinRows` on the Tabs screen; empty or
  0 means no rule). For example, Min Rows 1 on an order's Details tab means an
  order cannot be committed without at least one line. OK (and moving to
  another record) checks it, shows the tab and says what is missing; the
  screen stays open with nothing committed, so you can add the row or
  Cancel. The rule applies to screens with Transaction Processing only,
  and to the screens opened from them: with Min Rows 1 on a Notes tab of the
  order line, OK on a new line asks for a note. A new record always needs the
  minimum. One that already had fewer rows when it was opened (loaded from
  another system, for example) can still be changed; it only cannot lose rows
  it needs.
* A save that is refused (a validation message, a row somebody else changed)
  is undone on its own; everything else done in the screen stays, and you can
  fix the problem and save again.
* **Print\Export...** on the screen and on its tabs prints what the screen
  sees, including changes that are not applied yet.

**The time limit.** A transaction that nothing happens in is rolled back after
**20 minutes** (`Transactions:TimeoutMinutes` in `appsettings.json`). Typing or
clicking in the screen counts as activity. During the last **3 minutes**
(`Transactions:WarningMinutes`) the screen shows *"Are you still working on
this screen?"* with a countdown and a **Keep editing** button, which gives
another 20 minutes. If the time runs out, the screen can only be closed;
open the record again to go on. The messages say whether anything was lost:
**Changes rolled back** when the screen (or a screen opened from it) had
changes not committed with OK, including ones saved with Apply; **Transaction
closed** when nothing was pending, so nothing was lost. The warning before it
says the same.
`Transactions:MaxPerUser` (default 10) limits how many such screens one person
can have open at once.

**The database's own rules apply.** These come from the database, not from
AppMaker:

* **Locks.** Rows changed in an open screen stay locked until Apply, OK or
  Cancel. Somebody else saving the same row waits, then gets the database's
  message (on MS Access: *"Could not update; currently locked"*). On MS Access
  AppMaker asks for record-level locking, so only the changed rows are locked,
  not their neighbours. Other lists in AppMaker that show the changed rows
  refresh after the screen commits or rolls back.
* **AutoNumbers** used by rows that are rolled back are not given back, so
  AutoNumbers can have gaps.
* **Reading.** On SQL Server, prints, exports and reports outside the screen
  read without waiting for open transactions (the same as `WITH (NOLOCK)`), so
  they can include changes that are not committed yet. Lists show the last
  committed values and do not wait. A list can still stop after 30 seconds with
  *"The database did not answer in time"*: the query is slow, or, on SQL Server
  without `READ_COMMITTED_SNAPSHOT`, another program holds the rows.
* **MS Access** keeps the database file open while such a screen is open, so
  the file cannot be swapped for another one until the screens are closed.
* Unsaved typing in the form itself is not in the database until you save; it
  is lost when the screen is rolled back, like any unsaved form.

**Defaults** — *Default Value* settings pre-load fields when adding. A default
may reference another screen's value with `{Field}` tokens.

**Nested pick lists, calculated columns, memo and HTML fields, images** — all
rendered in place. HTML fields open a rich-text editor; image fields show the
picture with import/view/delete.

Closing a pick list or editor **without changing the value writes nothing**.

---

## 5. Concept: Catalogs and SQL Data Sources

Every catalog is an SQL statement (or a bare table name, meaning
`SELECT * FROM table`). The **column order of the SQL statement determines the
field order** on the edit screen; the generated details follow it.

| Catalog type | Where used | Typical SQL |
|---|---|---|
| **M** Main | A menu button and its grid | `SELECT * FROM Products` |
| **S** Sub | A grid on a Main catalog's tab page | `SELECT … FROM OrderLines WHERE OrderID = {OrderID}` |
| **C** Pick | A drop-down on some other field | `SELECT CompanyName, SupplierID FROM Suppliers ORDER BY CompanyName` |

**Rules that matter:**

* **Include all primary key columns** of the base table in the SELECT for
  **updateable Main catalogs (excluding catalogs owned by a report List) and
  Sub catalogs**, otherwise edits, deletes and optimistic-locking checks
  cannot reliably locate the row. **Pick list (C) catalogs and List-owned
  Main catalogs do not need this** — they never write to the database.
* Project each primary key column **under its real table name**. Do not use
  `AS` to rename a key column in the SQL statement — change only its **Short
  Prompt** / **Field Prompt** in AppMaker's catalog details. Build Catalog
  Details matches the real primary key names against the columns projected by
  the SELECT; an alias loses the match and the grid then uses the first
  column as the key.
* The base table must be a real, updateable table (not a read-only join).
  AppMaker saves to the **first table after the statement's own `FROM`**; a
  sub-select in the column list is skipped when it looks for that table.
* **Keep Main and Sub catalogs to one table**, and name each real column once.
  To show a value from another table, use a calculated column with a pick
  list (below) instead of a join.
* **Comments are allowed** in the SQL: `-- line comments` and `/* block */`
  are stripped before execution.
* **Dialect blocks** select per-database variants. The text before the first
  block is the default. Access uses its `<!--@MSACCESS:-->` block when present,
  MySQL its `<!--@MYSQL:-->` block and SQL Server its `<!--@MSSQL:-->` block;
  a database with no block of its own uses the default text:

  ```sql
  SELECT CONCAT(LastName, ', ', FirstName) AS Name, EmployeeID FROM Employees
  <!--@MYSQL:-->
  SELECT CONCAT(IFNULL(LastName,''), ', ', IFNULL(FirstName,'')) AS Name, EmployeeID FROM Employees
  <!--@MSACCESS:-->
  SELECT LastName + ', ' + FirstName AS Name, EmployeeID FROM Employees
  ```

* **Sub catalog SQL** may reference the parent edit screen with `{Field}`.
  **Pick catalog SQL** may reference `{ParentField}` and `{{CurrentField}}`.
* Sub catalog SQL may contain **calculated columns** — a quoted expression
  whose field references use double square brackets (see
  [§9](#9-calculated-columns)).

### Paging and complex SQL (Jet/Access)

Grids read the database one page at a time. To do that, AppMaker asks for
one page by placing your `SELECT` inside an outer query (and, on
Jet/Access, adding `TOP`). Think of it as the pager viewing your query
through a window: the columns and rows are yours, only the outer shape
changes. For almost every statement this is invisible.

Jet, the MS Access engine, has its own limits on how deeply a query may be
nested or joined. A very complex statement (many joins, sub-queries,
`UNION`, aggregates over joins) can therefore return different results
once it is paged, even though it runs perfectly on its own. This is a
Jet behaviour, not a statement error.

What this means in practice:

* **Run SQL Query** (Tools menu) runs the statement in the same paged shape
  the grids use, unless it carries `-- @NOPAGING` (see below). Even so, treat it
  as a syntax/result check and the grid or pick window itself as the final
  check on Jet.
* **Main and Sub catalogs** should stay simple single-table statements
  (`SELECT … FROM OneTable WHERE …`). They must be updateable anyway,
  and simple statements page reliably on every engine.
* **Pick catalogs** may join tables: a pick that shows a code with names
  from two or three lookup tables is normal, and most such joins page
  correctly on Jet. Open the pick list, page through it and sort a column
  or two; if it looks wrong, add `-- @NOPAGING` (see below), simplify the
  statement, or move the work into a custom report.
* **A report's own SQL statements are the home for complex statements.**
  A custom report ([§24](#24-custom-reports)) runs its statements as
  written - AppMaker adds its filters and sort outside them, never a paging
  wrapper - so joins, sub-queries and aggregates are safe there. This is the
  supported way to run complex SQL: keep the normal catalog simple, and put
  the analysis into a report.

#### The `-- @NOPAGING` marker

When a statement genuinely cannot survive paging, put `-- @NOPAGING`
anywhere in the SQL (as a comment). The pager then runs the statement
exactly as written and slices the pages in memory instead of asking the
database for one page at a time. It works for Main, Sub and Pick catalogs.
Only MS Access (Jet) is affected: the other engines page the statement
normally, so the marker does nothing there.

```sql
-- @NOPAGING
SELECT ...
FROM ...
```

**Use it for small result sets.** Every page request re-reads the
whole result (there is no server-side page), so a large table becomes
slow, and loading everything into the browser can run out of memory.
Prefer simplifying the statement, or moving it to a catalog owned by a
report List.

A **guardrail** protects this: at most 4,000 rows are loaded (the
installation's `Exports:NoPagingMaxRows` setting; see "Print and export row
limits"). What happens over the guardrail depends
on the catalog:

* **Main and Sub catalogs (grids):** the grid says so and asks whether to
  load the reduced subset (the first N rows) anyway.
* **Pick catalogs:** the pick list opens **search-first**. It does not list
  any rows until the search narrows the list to the guardrail or fewer.
  Until then it shows how many rows match and asks for a longer search
  (another word narrows it, see "The pick list widget").
  The field's current value is always shown, so it can be kept. When the
  list opens on an existing value, the search box is filled with that
  value's key (for example the ticket number, not its title, which many
  rows may share), so the current row is found and selected at once. A
  pick list at or under the guardrail lists every row as usual. Users never
  need to know the number: they type until the list appears.

**Run SQL Query** runs the statement in the paged shape by default - the
same shape grids use - so a statement that works there is also a good
sign it pages correctly. Add `-- @NOPAGING` to the query to run it
exactly as written - MS Access only, other engines always page it.

When **Build Catalog Details** runs on an Access (Jet) database, it
lists a **warning** (never an error) for catalogs whose SQL is complex -
joins, aggregates, unions, nested selects - and does not carry
`-- @NOPAGING`. The build still succeeds; the warning is a heads-up that
the grid may page it differently.

The build also lists a **warning** for an event command that uses a text field
without quotes, such as `{{whTitle}}` instead of `'{{whTitle}}'` (see
[§6](#6-sql-variables-tokens)).

### Building the details

After creating or changing a catalog's SQL, run **Tools → Build Catalog Details**
(System login; you can build one catalog or all of them). This re-reads every SQL statement, adds/removes
the per-field settings and reports errors per catalog (a failed statement is
listed with the database error and an SQL excerpt in the red error list). Build
order matters: **Pick catalogs before the Main/Sub catalogs that use them**.

### The global dictionary (default settings per column name)

When the build meets a column a catalog has no detail row for yet - a new
catalog, a new column, or details you deleted to get fresh defaults - it
takes the new row's settings from the **dictionary**: one entry per column
name, `whUserConfigDictionary` for the user set and
`whZSystemConfigDictionary` for the system set (kept apart, because the same
column name can mean different things in the two). Rows that already exist
are never changed by the dictionary.

An entry holds the prompt, short prompt, Show Characters, sub catalog,
default value, Must Input and its message, cell format, the visible in
grid / edit and prompt visible flags, description, validation message,
minimum and maximum value, grid column width (and its override), skip lines
before, align right, filterable, no change, display only, no grid edit,
DB zero, buddy, calculated, and the three conditions **Must Input If Field
Set**, **Enable If Field Set** and **Disable If Field Set**. Settings that come from the
database and the screen layout - data type, control type, maximum
characters, tab page and order, primary key - always come from the table,
and the table's rules still win: a primary key is No Change, an AutoNumber
is Display Only, a Yes/No column is DB Zero and never Must Input.

A key passes on everything except **Must Input**, **No Change** and **Display
Only**: it has those because it is the key of its own table. The same column
in another table is usually ordinary data (the customer number on an order),
and can be changed there.

The three conditions name other fields. A new field gets only the names its own
catalog has. The others are left out, because a field that is not there never
holds a value: with Enable If Field Set, the new field could never be used.

Each entry has a **Defining Catalog** (`whOrigCatalogId`). It says where the
entry's settings come from:

* **Defining Catalog filled:** every build copies that catalog's settings for
  the column into the entry. Change them there, on the catalog's detail row.
  In the dictionary you can only read them, and choose another catalog.
* **Defining Catalog blank:** the entry holds settings for a column to come.
  You can enter them yourself. They wait until a catalog with the column is
  built.

What a build does with a column:

| The dictionary | The build |
|---|---|
| has no entry | adds one, with this catalog as its Defining Catalog |
| has an entry without a Defining Catalog | uses its settings for a new field, and makes this catalog the Defining Catalog |
| has an entry of another catalog | uses its settings for a new field |
| has an entry of this catalog | copies this catalog's settings into the entry |

* A field the catalog already has keeps its settings. If it takes over an entry
  without a Defining Catalog, its settings replace the ones in the entry.
* Catalogs are built in number order, so a first **Build All** gives every
  column the settings of the lowest-numbered catalog that has it.
* The build clears the Defining Catalog when that catalog has been deleted, or
  no longer has the column. The entry keeps its settings, and the next catalog
  built with the column takes it over. A deleted catalog is cleared before the
  build, a missing column after it.
* To let an entry follow a different catalog, clear Defining Catalog, choose
  the other one from the list, and build.

A sub catalog number that is not a catalog of the set is used as it is,
and the build lists a warning naming the entry so you can correct it. A
database without the dictionary table still builds, with a warning that new
rows got plain defaults.

#### Finding dictionary entries no catalog uses

An entry stays in the dictionary when its column is no longer used by any
catalog. That is deliberate: you may bring the column back, and its settings
will still be there. To see which entries are unused, run **Build Catalog
Details** for all catalogs, then paste this into **Tools → Run SQL Query**. It
is the same for Access, SQL Server and MySQL:

```sql
SELECT whFieldName, whFieldPrompt, whOrigCatalogId
FROM whUserConfigDictionary
WHERE whFieldName NOT IN
  (SELECT whFieldName FROM whUserConfigCatalogDetails
   WHERE whFieldName IS NOT NULL)
ORDER BY whFieldName
```

For the system set use `whZSystemConfigDictionary` and
`whZSystemConfigCatalogDetails`.

On SQL Server and MySQL you can also see whether an unused name is still a
column somewhere in the database. SQL Server:

```sql
SELECT whFieldName, TABLE_NAME
FROM whUserConfigDictionary
LEFT JOIN INFORMATION_SCHEMA.COLUMNS
  ON COLUMN_NAME = whFieldName
WHERE whFieldName NOT IN
  (SELECT whFieldName FROM whUserConfigCatalogDetails
   WHERE whFieldName IS NOT NULL)
ORDER BY whFieldName
```

For MySQL, add a line after the `ON` line, so that only this database is
searched:

```sql
  AND TABLE_SCHEMA = DATABASE()
```

An empty `TABLE_NAME` means no table has a column of that name. Access has no
SQL statement that lists columns; open the table's design instead.

These lists are a starting point, not a list of mistakes: only you know
whether a name is coming back. Do not judge an entry by the database alone
either. A name made up in a catalog's SQL (`... AS Remaining`) is in no table,
yet the catalog uses it. To remove an entry, delete it from the dictionary;
if a catalog uses the name again, the next build adds a new entry.

### Showing a value from another table without a join

A pick list never saves anything, so its SQL may join, count and group freely.
Put the complicated part there and the catalog keeps its one table. The
example adds a "how many catalogs use this name" column to a dictionary grid:

1. Create a **pick** catalog that returns the lookup value and the result, and
   set **Link Column** to 1 and **Link Replace Column** to 2:

   ```sql
   SELECT whUserConfigDictionary.whFieldName, COUNT(d.whFieldName) AS whUsedBy
   FROM whUserConfigDictionary
   LEFT JOIN whUserConfigCatalogDetails d
     ON d.whFieldName = whUserConfigDictionary.whFieldName
   GROUP BY whUserConfigDictionary.whFieldName
   ```

2. In the catalog's SQL, add a copy of the lookup column under a new name:
   `'[[whFieldName]]' AS whUsedBy`.
3. Run **Build**. On the new column's detail row, choose the pick list and tick
   **Calculated**. The build has already made it Display Only.

The grid shows, sorts and filters the pick list's result. A row format can test
it too (§11). A join in the catalog itself is worth considering only when
you need several columns from the same other table. Then use a `LEFT JOIN`
that finds at most one row, keep every primary key under its real name, and do
not select the same column name twice. On Access, Build warns about such a
statement: check its paging and sorting.

### Naming tip

Do not put spaces in table/column names. Capitalising each word is enough —
AppMaker inserts the spaces for you in prompts ("UnitPrice" → "Unit Price").
If you must use spaces, enclose the name in your database's own quoting for
names: square brackets in Access and SQL Server (`[Order Details]`), back
quotes in MySQL (`` `Order Details` ``).

---

## 6. SQL Variables (Tokens)

Curly-brace and square-bracket tokens are replaced with real values before an
SQL statement runs. The number of braces says **where the value comes from**:

| Token | Meaning |
|---|---|
| `{field}` | Value from the **calling** edit screen (the parent of a sub catalog or pick). |
| `{{field}}` | Value from the **current** edit screen — in an event, the **new value about to be written**. |
| `{{{field}}}` | The current record's **original** value before the current edits. |
| `[[field]]` | Value from the **current grid row**. |

Where each may be used:

| Location | `{ }` | `{{ }}` | `{{{ }}}` | `[[ ]]` |
|---|---|---|---|---|
| Sub catalog SQL | yes | — | — | — |
| Pick catalog SQL | yes | yes | — | — |
| Main catalog SQL | — | — | — | — |
| Default values | yes | — | — | — |
| Tab / screen names, Must-Input messages | yes | yes | — | — |
| Events (see §17) | yes | yes (new value) | yes (original) | yes (grid row) |

**Optional type hint** — when a token cannot be resolved (no calling screen,
for example) you can force a type and fallback:

`{field,S,'text'}` string · `{field,N,0}` number · `{field,D,2000-01-01}` date.

**System constants** (usable inside SQL and events): `{{@User}}`,
`{{@Date}}`, `{{@Time}}`, `{{@Now}}`, `{{@FormId}}` (a new unique id each
time), `{{@WindowsUser}}` (the account the server runs under), `{{@BeginTime}}`,
`{{@Timer}}`, `{{@SiteId}}` and `{{@Mode}}`. In this edition `{{@SiteId}}`
always resolves to `0` and `{{@Mode}}` is always blank (add/change is not
reported).

`{{@BeginTime}}` is the time the **main** edit screen opened: a screen opened
from one of its tab rows (an activity of a ticket, for example) uses the
ticket screen's time. `{{@Timer}}` is the hours since then (whole minutes
divided by 60, two decimals: 0.25 after 15 minutes). Both work in Default
Value settings and in events, which run with the screen they were started
from. Outside an edit screen `{{@BeginTime}}` is the current time and
`{{@Timer}}` is 0. Reloading the page starts the clock again.

String constants must be quoted in SQL (`'{{@User}}'`); the date and time
constants (`{{@Date}}`, `{{@Now}}`, `{{@Time}}`, `{{@BeginTime}}`) must **not**
be quoted — on Access they are date serial numbers, on SQL Server and MySQL
they become ready-made date literals.

The same goes for fields: a **text** field needs quotes (`'{{whTitle}}'`), a
number does not (`{{whTicket}}`). Without the quotes, what a person types
becomes part of the SQL statement. The build lists a warning for each event
command that uses a text field without quotes.

**Token chains — `[[Field]]` as a quoted alias.** A select-list item of the
form `'[[ButtonId]]' AS ButtonGroup` (a quoted pure token given a column name)
is resolved specially: the value is looked up through the **referenced field's
own pick list** (link column → replace column), applied **once**, from the raw
stored value:

* pick hit → the pick's replacement value is displayed;
* pick miss → the cell shows **blank**;
* the referenced field has no pick → the value is unchanged.

Chains always resolve from raw values — never from another chain's output.
The group bar label of a grouped grid comes from the group column's own pick
list, regardless of the chain (see [§14](#14-grouping-and-column-totals)).

---

## 7. Data Source Fields

Each catalog's **Data Source Fields** tab lists one record per SQL column.
The records are built — you add or remove columns by changing the SQL and
re-building, never by adding detail rows by hand.

The settings available in the web edition are:

| Setting | Effect |
|---|---|
| **Field Name** | The real database column name (built, not editable). |
| **Field Prompt** | The label on the edit screen (defaults from the name). |
| **Short Prompt** | The column heading in grids (defaults from the name). |
| **Show Characters** | Width of the box in characters; the box is drawn slightly wider, so that capitals and most masks fit too. On the edit screen there is no maximum: a box ends at the edge of its row, so a very long field fills the row and stretches with the dialog. At the dialog's opening size a row shows about 106 characters. Build gives a new text field its Max Chars, unless the dictionary has a size for that column; a size already stored is never changed. When blank, the edit screen uses a size for the type of field: Max Chars, up to 60, for text (60 when there is no Max Chars, as in a calculated column), and 13 for a number, currency or colour. A field with a pick list that has a Link Replace Column shows that column, so when its own Show Characters is blank it takes the size of the replace column: that column's Show Characters, else its Max Chars, else the usual width of its type (up to 60). Grids and edit screens both do this. A memo or HTML field always has the full width; its height comes from **Rows** in the cell format. |
| **Grid Width + Override Grid Width** | Separate, wider/narrower width for the grid column: with Override Grid Width ticked, the column is exactly Grid Width characters wide. Without it the grid sizes the column itself: numbers, currency, dates, times, check boxes, colours and pictures get a narrow width for their type (or Show Characters, when set), and text columns share the rest of the grid's width in proportion to their Show Characters (else their Max Chars). A column is never narrower than its heading. In the popup of a pick list, a text column is at most Grid Width characters wide when Override Grid Width is ticked, else at most Show Characters, else 50 (or its Max Chars when that is less). |
| **Buddy** | Draw the field on the same line as the previous field (e.g. City / Region / Postal). A line holds up to 4 fields, which line up with the fields of other lines: see *How fields line up* below. |
| **Align Right** | Draw the field box on the right side of the edit screen. Prompt/text alignment inside the box follows the data type (numeric right, text left) independently. |
| **Skip Lines Before** | Forces blank rows before the field, and breaks a buddy group: the field starts a new line, also when it is a buddy. Buddies after it join that new line. |
| **Tab Page / Tab Order** | Which tab page the field is drawn on, and in what order. |
| **Calculated** | The column is an expression, not a database column (see §9). |
| **Whole-number columns** | A value with a decimal point is rejected at save with *"<Prompt> must be a whole number."* when the underlying database column is an integer type (Long/Small/Byte/BigInt) or a decimal without decimals, such as `decimal(3,0)` — the database would silently round it. Double, Single, Currency, and other Decimal columns accept decimals. |
| **Largest number** | Comes from the database column itself, so there is nothing to fill in, and a column that is altered later needs no rebuild. See *A number has to fit its column*. |
| **Filterable** | Clear to leave the field out of the filter row. Check box fields can be filtered: choose **True** or **False**. Pictures, stored documents and calculated fields cannot, so Build clears this setting for them. |
| **Pick List** | Attach a Pick catalog to the field (see §8). |
| **Cell Format** | Attach a defined cell format (see §10). |
| **Default Value** | Pre-loaded on Add; may use `{Field}` tokens and constants. |
| **No Change** | The field may be entered only when adding a record; never modified afterwards. |
| **Amend Only** | Advanced flag; the field is not editable in the grid. |
| **Display Only** | The field is shown but never editable. |
| **Must Input + Must Input Message** | The field is required; custom error text. The build ticks it for a primary key, and for a column that the database marks as required (`NOT NULL`) and that has **no default value**. It never clears a tick. |
| **Validation Message** | Custom message when the Minimum/Maximum range fails. |
| **Minimum / Maximum Value** | Your own numeric range limits, for example an FTE of at most 1; what the column can hold is checked without them. Literals only (with a spin cell format the editor wraps within them). |
| **Show In Grid / Show In Edit** | Where the field appears. |
| **Show Prompt** | Clear to draw the field with no label. |
| **No Grid Edit** | Display-only in the grid but still editable in the edit screen. |
| **Help Message** | Help for the person filling in the screen (up to 200 characters). The prompt gets a small **ⓘ**: point at it to read the message in a bubble, or click it to keep the bubble open. **F1** in the field does the same. Esc closes it. In a grid, a column heading with a **dotted underline** has a help message: point at the heading to read it, or press and hold on a touch screen. Clicking the heading still sorts. |
| **Max Chars** | The stored column length from the database schema. The edit screen limits text fields to this length in both layouts, so overlong values are rejected before reaching the database. |
| **Must Input If Field Set** | The field is required only while its condition is true, with the same message as Must Input. Written like *Enable If Field Set*: `Region` = required when Region has a value; `Status=2` = required when the stored code of Status is 2; with commas between several conditions, one that is true is enough. The star after the prompt comes and goes as the other fields change. A disabled field is never required. A cell edit in the grid follows the same rule: it is refused when it would leave such a field blank. A field that was already blank before does not stop an edit of another cell. |
| **Enable If Field Set / Disable If Field Set** | Comma-separated fields that must hold values before this field enables/disables. A value test is written `Field=2` (compares the stored code, not the pick label). |
| **DB Zero** | Runtime rule for numeric/date fields: when the user **clears** the field, the app saves **0** (numerics and booleans) or **today's date** (dates) instead of NULL. Exists for **pre-existing tables** whose column definition cannot be changed to `NOT NULL DEFAULT 0` — the app-side version of that rule. Fields left untouched still let the database's own default apply. A column that is `NOT NULL` **with** a default does not need this setting: when its field is cleared, the app saves the column's default. |

Numeric spin and input masks are set on the **cell format**, not on the field
(see *Cell Formats*). A text input mask works in the edit screen, in the grid
and in the filter boxes.

### How fields line up

Every page of an edit screen has four invisible columns of equal width. A field
starts at the left edge of one of them, so the fields of different lines stand
under each other. Where they start depends on how many fields are on the line:

| Fields on the line | They start at column |
|---|---|
| 1 | 1 |
| 2 | 1 and 3 (the middle) |
| 3 | 1, 3 and 4 |
| 4 | 1, 2, 3 and 4 |

- **A field that needs more room gets more columns.** The line then uses the
  first of these that fits: for 2 fields 1 and 4, or 1 and 2; for 3 fields 1, 2
  and 4, or 1, 2 and 3. A field needs room for its Show Characters and for the
  buttons beside its box. One column shows about 20 characters of text, two
  about 50, and three about 75.
- **When the fields do not fit in any of these**, the line does not use the
  columns. The fields share its width by their Show Characters, and each gets
  the size it needs or an equal share, whichever is smaller. To bring such a
  line into the columns, lower the Show Characters of its longest field, or
  clear Buddy to move a field to a line of its own.
- **Align Right** puts the box at the right edge of its columns.
- In a narrow window, as on a phone, the lines do not use the columns.

---

## 8. Pick Lists

A pick catalog turns a coded field into a friendly drop-down. Two numbers
define it, counted **from 1** across the pick SQL's columns:

* **Link Column** — the column whose value is **stored** in the record. Blank
  or 0 means the first column.
* **Link Replace Column** — the column whose value is **displayed** (never
  stored). Optional: with no replacement column the link value itself is
  displayed.

Example: `SELECT CompanyName, ContactName, SupplierID FROM Suppliers`
with Link Column 3 stores the supplier id and displays the company name.
In the pop-up list the row matching the field's current value stays marked
with a stronger highlight, while the row under the mouse or keyboard cursor
uses a lighter one — so you can still see which value was already selected in
either theme.

### Replace column values — the negative flag (important)

The replace column is read as its **absolute value**, and the **sign is a
sorting flag**:

* **Positive replace column** (normal): the display label is used for sorting
  and for group ordering. Example — products grouped by CategoryID order
  their groups alphabetically by the *category name* (the pick label), not by
  the category code.
* **Negative replace column** (e.g. `-1`): the pick still displays replacement
  column 1, but sorting and grouping use the **underlying stored value**,
  not the label. Example — a button-group pick with Link Column 2 and Replace
  Column −1 displays the group *description* but sorts and orders groups by
  the numeric group id (1, 2, …). The setting belongs to the pick list, so it
  applies wherever that pick list is used.

A code that is not in the pick list is shown as the stored code, on the screen
and in print.

### Cell format bring-forward

The pick's replacement column's **cell format applies to the calling field**:
a pick with a replacement
column shows the replacement column's format — even if the calling field has
a format of its own (a blank replacement format means no formatting). A pick
with no replacement column keeps the calling field's own format; the link
column's format is never used. Example: a pick whose replacement column is
formatted Currency shows its values as currency in the calling grid, whatever
the calling field's own format says.

### Enforce Validation

**Enforce Validation**, a setting of the pick catalog itself, decides whether
entered values must exist in the list.

* **On**: a saved value that isn't in the pick's link column is rejected with
  `"<Prompt> <text> is not in the list."` — e.g. typing "J" in Customer and
  saving produces "Customer J is not in the list."
* **Off**: the pick list is a browser, not a constraint. You can open it,
  look through it, and then type your own value; the raw text saves as-is
  (example: Cell Formats' **Footer Function** pick — no replacement column —
  accepts a typed function name that is not in the list).

Blank values always save (clearing a pick field is legal). A pick whose SQL
cannot be evaluated fails open — a broken pick never blocks saving.

### Add a record from a pick list

**Add Catalog**, a setting of the pick catalog, puts a **New** button at the
bottom of its list. The button opens that catalog's edit screen with a new
record. When it is saved, its value goes into the field.

* Choose a main catalog on the same table as the pick list, with the pick's
  **Link Column** among its fields.
* Blank means no button.
* The button shows only for people who have the right to that catalog, and only
  when its generator allows adding.
* It is there on edit screens, not in grid cells or filter boxes.
* On a screen with **Transaction Processing**, the new record belongs to the
  screen's transaction: Cancel takes it back too.

### The pick list widget (large tables)

Drop-downs are served **from the server, paged** — a pick backed by a
3,000-row table does not load 3,000 rows into the browser. The widget:

* shows 8 rows at a time with a pager and a search box. The search matches
  **each word separately**: every word you type must be contained in one of
  the pick's columns (any column, not necessarily the same one). A name, a
  code or any other column the list shows finds the row, and more words
  narrow the list: `printer toronto 522` finds the rows that contain all
  three, each in any column. Put text in double quotes to match it as one phrase,
  words side by side: `"access denied"`.
  Characters such as `%` and `_` are matched as typed. (The grid's
  Filter box still matches its text as one phrase.)
* columns are headed by each pick column's **Short Prompt**;
* **colour columns show a swatch and its hex value** (for example the *Sched
  Color* column in the ticket Status, Priority, Item and Reason picks), exactly
  like a colour cell in the main grid or the colour picker in an edit dialog.
  The stored colour number does not change, only the way it is shown;
* **opens on the page containing the current value**, highlighted and scrolled
  into view (blank opens page 1). An MS Access pick marked `-- @NOPAGING`
  whose list is too big to load opens **search-first** instead: the search
  box holds the current value's key and the list shows the rows matching
  it, with the current row selected. Clear or change the search to look
  for another row; while a search still matches too many rows the popup
  says how many and shows only the current row (see "The `-- @NOPAGING`
  marker");
* **text columns are at most Show Characters wide**, or Grid Width when
  Override Grid Width is ticked on the pick's catalog detail. Longer text ends
  in "…"; hold the mouse over it to read all of it, or drag the corner of the
  popup to make the columns wider;
* opens only from the **down-arrow button** or the **ArrowDown key** — clicking
  in the field does not open it;
* **stays open through paging and column sorting** — page next/prev, go-to-page
  and header-click sorts do not close it;
* **✕ close / Esc** close the popup and put focus back in the field, leaving
  edit mode open with the current text (browse the list, decline, type your
  own value — nothing is committed);
* a **click outside** closes the popup and commits/resolves the
  current text — when validation is enforced, unresolved text is rejected at
  save (see *Enforce Validation* above);
* selection is one click, or by keyboard (see below). In an edit screen the
  cursor then goes back to the field, so Tab continues from there.

#### Keys in the pick list

The whole list works without a mouse. The cursor stays in the search box while
the arrow keys move the highlight.

| Key | What it does |
|---|---|
| **Down arrow** in the field | Opens the list |
| **Down / Up arrow** | Moves to the next or previous row, and on to the next or previous page |
| **Page Down / Page Up** | Next or previous page |
| **Enter** | Picks the highlighted row |
| **Space bar** | Picks the highlighted row once you have moved to it with the keys above. While you type a search it is a space. |
| **Tab / Shift+Tab** | Goes through the search box, the page buttons, the page box and **close**. Enter or the space bar presses a button. Tab on **close** leaves the list and goes to the next field. |
| **Esc** | Closes the list and goes back to the field; nothing is picked |

#### Type-ahead (popup closed)

Typing in the field matches **prefix-first**: the first row *starting with*
the typed text fills the field, so the characters you type stay visible at the
start ("Fou" fills "Foulis, Natalee" with the tail selected). Only when
nothing starts with the typed text does it fall back to a *contains* match
anywhere in the name. **Backspace** backs out of a filled match instead of
snapping back to it — the field then holds the raw text, which the save-time
validation judges when the pick enforces validation. Selecting all and typing
over a filled name is treated as a replacement: the new text matches
immediately.

#### Failed edits stay on their cell

Leaving a grid cell commits its value. If that commit fails (validation or a
server 400 such as "… is not in the list"), the **failing cell stays in edit
mode with the error shown under it** and the raw text kept for fixing — the
error never appears under the cell you clicked into, and the move is
cancelled. Press Esc to cancel the edit
instead.

#### Column alignment

In grids and popups, **numeric data right-aligns,
text data left-aligns**. For a pick column the *display* type decides — the
replacement column's type when one exists, otherwise the field's own type
(the link column's numeric code is never used to right-align names, so
Orders' Employee column shows names left-aligned even though it stores a
numeric id). Popup columns align the same way, per column type.

Grid cells show pick display values resolved server-side per page (see
[§21](#21-architecture-notes--how-the-web-version-handles-big-tables)).

---

## 9. Calculated Columns

Tick **Calculated** on a data source field whose column is an SQL *constant
expression* referencing other columns with double square brackets. The value
is computed and shown, but never written to the database (there is no
underlying column):

```sql
SELECT OrderID, ProductID, UnitPrice, Quantity, Discount,
  '([[UnitPrice]] * [[Quantity]]) - (([[UnitPrice]] * [[Quantity]]) * [[Discount]])' AS Price
FROM OrderLines WHERE OrderLines.OrderID = {OrderID}
```

Techniques:

* Attach a **cell format** to say what the result is and to give the column a
  footer total: one with **Type Currency** for an amount, one with
  **Type Numeric** for any other number. Without one of these the column is
  text. Then run **Build Catalog Details**.
* A calculated column may itself have a **pick list**; with a replace column
  it shows values from another table. If you want sorting on the pick's
  *underlying* value rather than the replacement text, use a **negative
  replace column** (see §8).
* If a pick misses, the link value is displayed; to always show a friendly
  fallback, reference the pick column from a second calculated column that has
  no pick list of its own.
* **MS Access overlay limit:** when a pick resolves a calculated value for
  *sorting* or *footer totals*, the server first uses a JOIN-based overlay with
  no size limit. If that path cannot be used, it falls back to nested `IIf`,
  which handles roughly **10 distinct codes**; above that, Access sorts and
  totals by the raw stored value rather than the resolved value. MS SQL Server
  and MySQL use `CASE` and do not have this limit.

---

## 10. Cell Formats

Cell formats format individual fields for display and data entry
(**Cell Formats** screen). Attach one per field in Data Source Fields.

| Setting | Effect |
|---|---|
| **Format Name / Description** | Identity (e.g. `Currency`, `Percent`, `Currency No Total`). |
| **Format String** | Display format. Numeric fields: `Percent`, `Currency` or blank; the boxes below set the rest (see *How a number is shown*). Text fields: the display mask `@` character placeholder with literal characters (e.g. `@@@@@-@@@@` shows a ZIP as `02134-0123`); `X`/`Y` digit masks and `>` / `<` case forces are also honoured. |
| **Input Mask** | Typing format for **text table fields** — see *Text input masks* below. Using the text tokens on numeric or date fields causes database errors. |
| **Type Currency / Date Time / Time / HTML / Color / Password** | Field behaviour switches: currency text, drop-down calendar, time editor, HTML rich-text editor, colour picker, masked password. |
| **Type Numeric** | The field is a number. Use it for a field with **Calculated** ticked (see [§9](#9-calculated-columns)) whose result is a number: such a column is text to the database, so without this it would be text here too, aligned left and without its decimals. This box does not calculate anything itself; **Calculated** does. For number and text columns only: on any other type of field, Build removes the format. Run **Build Catalog Details** after attaching the format or changing this box. |
| **Type Blob / Image / Image Link / File Link / Folder Link** | What a stored file or a path is: a document, a picture, or a link to a picture, a file or a folder. |
| **Type Text** | Shows a memo as ordinary text: one line on the edit screen, as wide as **Show Characters**, and a normal text column in the grid (no preview row), which can be sorted. It sorts on the characters it shows: the first **Show Characters** of the text, at most 255 (50 when Show Characters is blank). For text and memo fields only. Run **Build Catalog Details** after attaching the format; on any other type of field, Build removes the format. Line breaks already in the data are kept: only the first line shows, and the grid opens the edit screen for such a value. |
| **Type Time Text** | A time that is kept as digits in a **text field**, such as `0830`. `8`, `830`, `8:30` and `8:30 pm` can be typed; `0800`, `0830`, `0830` and `2030` are stored. One or two digits are hours. Anything that is not a time of the day, such as `2561`, is refused when the record is saved; an old value that nobody changes is left alone. Set **Format String** to `@@:@@` to show the colon, or to `@@:@@:@@` for a field of 6 digits with seconds. The **Input Mask** is not used. |
| **Rows** | Height in lines on the edit screen. For a memo it replaces the generator's **Memo Rows**; for HTML it sets the height of the text area; for a picture or picture link it is the greatest height (a small picture stays small). Blank keeps the usual height. The highest value used is 30. |
| **Sensitive** | Keeps the value back until someone asks for it, for example a social insurance or bank account number. See *Sensitive values* below. |
| **Numeric Spin + Spin Increment** | Up/down spinner buttons on the edit screen, stepping by the increment (default 1; fractional increments such as 0.01 are supported — the increment must suit the field's column: a whole-number column rejects fractional steps at save). **Honoured strictly:** the spinner appears only when the cell format has **Numeric Spin** set — the browser's native spinner is suppressed on every other numeric field, so the buttons never appear uninvited. All spinners render as the same small up/down button pair beside the field (grid inline editors keep the compact native spinner). |
| **Numeric Decimals** | Decimal places. |
| **Thousands Separator** | Shows 1234567 as 1,234,567, with the separators of the viewer. |
| **No Negatives** | A negative number is refused when it is typed, in the grid and on the edit screen. |
| **Blank Zero** | Shows a zero as blank. |
| **Calculator** | Shows the pop-up calculator ( + − * ÷ ) on currency/numeric fields. **Enter** puts the result in the field, rounded to **Numeric Decimals**. Independent of Numeric Spin — a format can carry both. |
| **Footer Prefix / Footer Function / Footer Format** | Column footer in the grid and prints. Footer functions: Sum, Average, Count, Maximum, Minimum, Non Null Count, Standard Deviation. A blank function means no total. **Footer Format** is the name of another cell format for the total; blank shows the total in this format. |

Numeric defaults are plain numbers without decimals, so simple fields need no
cell format at all.

### Sensitive values

Tick **Sensitive** in a cell format and give that format to the field.

* Lists, edit screens, prints, exports and the pick list window get dots in
  place of the value, with its last three characters when it is longer than six:
  `•••••678`. The value itself stays on the server.
* On the edit screen a **Show** button gets the value of that one field in that
  one record. After that it can be read and changed like any other field. After
  a save the dots are back. A new record has an ordinary box.
* Each Show is logged: the time, the user, the screen, the record, the field and
  the browser, never the value. It counts as soon as the value is shown, also when
  the edit screen is then cancelled. The system user reads the log under their
  name in the top bar, **Sensitive Values Log**, and can search it.
* A value that cannot be logged is not shown. The log needs the table
  `whGroupUsersShowLog`.
* Nobody can search, filter, sort or group on the field, and it has no total.
  It cannot be changed in the grid.
* The other settings of the format, such as its masks, work as usual once the
  value is shown.

For text, number and date fields. A key field, and the code and the label of a
pick list, are not kept back, because other screens need them.

**Not covered:** a report with its own SQL statement prints what that statement
selects, and the same goes for the SQL of a calculated column that contains the
value. Anybody who may use the SQL tool can read the table.

### A group of check boxes (choose one)

Give two or more check boxes of a catalog the **same cell format** and they
become one choice: ticking one clears the others.

1. Add a cell format, for example `Type Group`. Its **Description** is the title
   of the group. Leave everything else blank.
2. Pick that format as the **Cell Format** of each check box in Data Source Fields.

* The edit screen draws them together in a frame, as round bullets, at the place
  of the first one in the tab order. Each bullet has the field's **Short Prompt**.
* Clicking the chosen bullet again clears it, so it is possible to choose none.
* In the grid they stay check boxes, but ticking one clears the others there too.
* A second group on the same screen needs its own cell format.
* The rule works while somebody edits a record. Records that already have two
  boxes ticked, or that come in by an import, are left as they are.

The type boxes of the Cell Formats screen itself are such a group.

### Text input masks

An **Input Mask** controls what may be typed into a **text table field** —
in the edit screen, the grid's inline editor and the grid's filter box.
Mask literals (dashes, spaces) are display chrome only: the stored value
never contains them. Make the enterable portion as long as the underlying
table field so full-length values fit.

| Token | Effect |
|---|---|
| `X` | Digit; on commit right-fills `0` to the mask length (`X-XX-XXXXX` stores `13135000`). |
| `Y` | Digit, typed from the right like on a calculator; on commit left-fills **blanks** to the mask length (`YYYY` stores `283` as `␣283`, where `␣` is a blank). Letters already in the value stay, but cannot be typed. |
| `#` | Digit; **no fill** (`#####-####` stores `02134` or `021340123`). |
| `?` | Letter (a–z, A–Z). |
| `A` | Alphanumeric (a–z, A–Z, 0–9). |
| `@` | Any character. |
| `>` | Force uppercase from here on (may appear alone). |
| `<` | Force lowercase from here on (may appear alone). |
| other | Literal character: always shown, the cursor skips it. |

Two masks are a word instead of a pattern. They accept **any characters** and
take their length from the field (**Max Chars** of the field), so one cell
format serves fields of every length:

| Input Mask | Effect |
|---|---|
| `LFB` | **L**eft **f**ill with **b**lanks: `283` is stored as `␣283` in a 4-character field, `HR` as `␣␣HR`. |
| `LFZ` | **L**eft **f**ill with **z**eros: `283` is stored as `000283` in a 6-character field. |
| `>LFB`, `>LFZ` | The same, and letters are forced to uppercase: `hr` is stored as `␣␣HR`. |

Use `LFB` (or `Y`, when only digits may be typed) for numbers that are kept as
text with blanks in front, so that they sort as numbers. Where the value is
typed the fill is never typed with it: enter `283`. An emptied field stays
empty. In a filter, `=` with `283` finds the filled value, and `>=` (begins
with) does not count the fill: `28` finds `28` and `283`, but not `1283`.

Choose `>LFB` or `>LFZ` for codes that may hold letters, unless lowercase codes
are wanted: a case-sensitive database treats `hr` and `HR` as two codes.

Examples: Canadian postal code `>?#? #?#` (typing `m5w1e6` shows
`M5W 1E6` and stores `M5W1E6`), US ZIP `#####-####`, US SSN `###-##-####`,
uppercase-only text `>`. While typing, the box shows the mask with its
literals and blank slots; untouched fields are never rewritten, so shorter
existing values stay as stored until someone edits them.

The **Format String** of the same field displays existing data through the
mask. For text fields use `@` as the placeholder (`@@@@@-@@@@` displays the
ZIP dash; `@@@ @@@` displays the postal space) — a `#` in a format string
means a *numeric* digit, not a text slot. `>` / `<` also work in format
strings. On masked **pick** fields the pick widget accepts digit masks
(`X`/`Y`) and the two fill masks (`LFB`/`LFZ`) for typing and the pick list's own columns display through their
cell formats; letter-mask picks are not yet supported.

**Coming from the old Windows program.** It used the Input Mask for
*both* typing and display. The web edition keeps them apart: the **Input Mask** governs typing only (edit screen, grid inline
editor, filter box), and the **Format String** governs display only (grid
columns, reports, pick-list columns). The one visible overlap is the edit
box itself, which renders the value through its Input Mask while you are
editing it. When porting a desktop mask, check both settings: if the old
mask was doing display work, copy that part into the Format String (using
`@` for text slots per the note above), and set `>` / `<` in the Format
String when the display itself should force case — e.g. the `Force Upper`
format ships with a blank Format String, so existing lowercase data shows as
stored unless the Format String says `>`.

### How a number is shown

The boxes of the cell format decide: **Type Currency**, **Numeric Decimals**,
**Thousands Separator**, **No Negatives** and **Blank Zero**. The **Format
String** of a number is `Percent`, `Currency` or blank. Masks such as
`###,##0.00` are not used for numbers.

**Precision — Numeric Decimals only.** When **Numeric Decimals** is set,
values always show exactly that many fractional digits (`10.2` shows
`10.20`); there are no variable lengths after the decimal. When it is
blank, the value's own precision shows. Half a cent rounds away from zero:
`1.005` shows `1.01`.

**Decimal or float columns.** AppMaker works with both. A **decimal** column,
such as `decimal(14,2)`, holds exactly the number that was typed, and the
database adds and multiplies it exactly. Use it for money, hours and rates. A
**float** column holds the closest number the computer has: totals are right to
the cent, but SQL that rounds the result of a multiplication can be one cent
off, and a difference that should be 0 can be a very small number. With float
columns, calculate in decimal inside the SQL:
`ROUND(CAST(Hours AS decimal(14,4)) * CAST(Rate AS decimal(14,4)), 2)`.

**Negative values** are allowed unless **No Negatives** is ticked. Values that
are already there still show. To limit a number further, use the field's
**Minimum Value** and **Maximum Value**.

**Blank Zero** changes only the display: the value stays 0. A value that would
show as `0.00` counts as zero. Totals and group
headings still show a zero, and so do CSV and Excel. When clearing the field
should save 0 again, also tick **DB Zero** on the field.

Numeric fields do not use Input Masks (those are for text table fields only).

**Regional entry and display.** Numeric display follows the **browser's
locale**: thousands separators and decimal marks are the viewer's regional
conventions (`1,234.50` on en-US, `1.234,50` on de-DE) in the grid,
reports, footers, pick labels and the edit dialog's formatted boxes.
Numeric entry follows the same conventions, in the grid and on the edit
screen: a number can be typed the way it is shown, with or without thousands
separators — `1,234.50` on en-US, `1.234,50` on de-DE — and `2,5` on a
German browser saves `2.5`.

**Currency and locale.** "Currency" is **not** locale-aware. The symbol is
declared by the SITE: **Currency Display Locale**
(`whUserConfigSiteInfo.whDatabaseCurrencyDisplayLocale`) — enter the locale
whose country's money you use (`en-US`, `en-CA`, `fr-CA`, `en-GB`, `sv-SE`
…). Only the country part matters (`en-CA` and `fr-CA` are both CAD; the
language half is ignored), and Intl's own knowledge supplies the symbol —
including multi-character ones like `kr` (Swedish krona) or `R$` (real).
**Blank = `en-US` → `$`.** Changing it never converts anything — the number
renders exactly as stored. Only the `,`/`.` placement follows the viewer's
locale (a `£` site reads `£0.00` on en-US, `0,00 £` on de-DE). Grid cells,
reports, footers and edit-dialog boxes all use the site symbol; CSV stays
a bare value, and Excel shows the site symbol in its own cell format (see
*Excel* below). For currencies whose
narrow symbol is not widely known (`kr`), a viewer in an unrelated locale
may see the three-letter code (`SEK`) instead — `$/£/€/¥` render everywhere.

**Percent and locale.** `Percent` is a hard-coded format word, like
`Currency`: a cell whose Format String or format name is `Percent` shows the
stored fraction multiplied by 100, in the viewer's own percent style
(`0.125` → `12.5%` with Numeric Decimals 1, `12.50%` with 2; in de-DE
`12,50 %`). Store the fraction, not the multiplied value. The grid, edit
screen, pick lists, PDF prints and the report module all show it the same
way; it never comes from the site's currency setting. Excel keeps the
fraction with a `0.00%` number format, which Excel shows with the PC's
Windows separators.

**Typing a percent.** In a Percent field the number typed is the percent:
`6`, `6%` and `6 %` all store `0.06` and show as `6.00%`. This is the same in
the grid and on the edit screen, and a **Spin Increment** of 1 is one percent.

**CSV numbers.** CSV is an interchange file: numeric and currency cells
are plain dot-decimal **values** — no currency symbol, no thousands
separators (`1234.50`, `1234`) — the same precision rule as the display
minus the chrome.
**Excel** is the exception. A cell holds the real number, without separators,
and next to it a cell format that follows the AppMaker one: the decimals, the
thousands separators when **Thousands Separator** is ticked, the currency
symbol or the percent. The file is the same for everyone; Excel shows it with
the separators of the PC that opens it (`1,234.50` or `1.234,50`), and the
cells can be used in formulas. The reports
module's Excel writer follows the same rule.

### How dates and times work

Date, time and date/time values are **wall-clock values**. A value entered as
"November 28 at 9:00" is stored as that wall-clock time and still reads 9:00
when opened elsewhere; no time-zone conversion is applied. Changing the
browser locale changes only how the value is displayed, never the stored day
or time. Formatting never rewrites the stored value.

**Existing databases — important.** Do not read or write date/time values in a
table that was created and used by other software unless you understand how
that software created and uses them. A native date/time column stores a
wall-clock value and cannot store a time-zone offset, so a value that looks like
an instant may actually be local time, UTC, or a fixed-offset clock; choosing the
wrong format can change the meaning of existing rows. For a table created and
used solely by AppMaker, decide up front whether its values are wall-clock (no
offset) or instants (with an offset), and use the matching format. AppMaker does
not convert between those two meanings.

**Locale and exports.** The grid, edit screens and filters follow the browser
locale through `Intl`, including typed-text parsing. CSV is an interchange
file and uses ISO 8601 (`yyyy-MM-dd`, `yyyy-MM-ddTHH:mm:ss`, `HH:mm:ss`) so it
reads the same on any machine. PDF prints and Excel files follow the locale of
the browser that asked for them, so they show dates and times exactly as that
person's screen does - the same clock (12- or 24-hour) and the same day/month
order. Excel files contain real date/time values with a number format that
reproduces the screen text; only `Short Date` (and a date with no Cell Format)
uses Excel's built-in short date, which Excel shows in the Windows short date
of the PC that opens it. Excel has no matching Windows setting for the short
time, so times use the exporting browser's clock - on most PCs that is the same
as Windows. Custom reports follow the same rule: their pages, PDF and Excel
files use the locale of the browser that opened them.

**Format metadata.** `whFormatName` identifies a format row and
`whFormatString` is looked up through it. The Boolean flags **Type Time** and
**Type Date-Time** are shorthand switches: they select the default local rules
for that type, or the Format String when there is one. Set only one of the two.
If both are set, Date-Time is used.

**Which formats are locale-aware.** Only the named words below are localized,
through the browser locale. Everything else - the ISO words and every literal
mask - is fixed text, rendered exactly as written (month and day words in a
literal mask are fixed English).

| Cell format (or blank) | Locale-aware? | Grid and filters show | Edit screen shows |
|---|---|---|---|
| *(blank)*, date field | yes | short date | long date |
| *(blank)*, Type Time | yes | short time | short time |
| *(blank)*, Type Date-Time | yes | General Date | General Date |
| `Short Date` | yes | locale short date | locale short date |
| `Medium Date` | yes | locale medium date (`Oct 8, 2026`) | same |
| `Long Date` | yes | locale long date (`October 8, 2026`) | same |
| `Short Time` | yes | short time (`9:00 AM` in en-US) | same |
| `Medium Time` | yes | medium time, with seconds (`9:00:00 AM`) | same |
| `General Date` | yes | `Thu, Oct 8, 2026, 9:00:00 AM` | same |
| `General Date Short` | yes | `Thu, Oct 8, 2026, 9:00 AM` | same |
| `General Date ISO` | **no** - ISO literal | `2026-10-08T09:00:00` | same |
| `General Date Full ISO` | **no** - ISO literal | `2026-10-08T09:00:00-07:00` | same |
| any literal mask (`MM/dd/yyyy`, `hh:mm:ss tt`, `HH:mm`, ...) | **no** - literal tokens | rendered from the tokens | same |

**The Cell Format controls what is shown; typing accepts either clock.** A
time or date-time is always *shown* the way its Cell Format says (12-hour with
AM/PM, or 24-hour). When a time is *typed* - in a grid cell, an edit screen
field or a filter - both `18:05` and `6:05 PM` are accepted (also `6:05 pm`
and `6:05 p.m.`), in every time and date-time format, and the value is then
shown in the field's own format. A time that cannot exist, such as `18:05 PM`
or `25:00`, is refused.

**Dates can be typed in any common way.** The Cell Format decides how a date is
*shown*; what you type does not have to look like it. When you leave the box, the
date is shown in the field's own format. This works on edit screens, in grid
cells, in filters and in the calendar window.

| You type | Examples |
|---|---|
| Numbers, with `/`, `-`, `.` or blanks | `1/2/27`, `1-2-2027`, `1.2.27` |
| The month as a word, whole or its first letters, in any order with the day | `jan 2 27`, `2 jan 2027`, `January 2, 2027` |
| The year first, with 4 digits | `2027-01-02` |
| With a time, in a date-time field | `1/2/27 3:15 pm`, `jan 2 27 15:15` |

- The weekday is never needed. If you type it, it is ignored.
- `1/2` is read in the order of the field's format when that is in numbers, so a
  `dd/MM/yyyy` field always takes the day first. Otherwise the order is that of
  the browser's region: January 2 in the United States, 1 February in Great
  Britain.
- The year is always needed. With 2 digits it follows the rule under *Two-digit
  years*.
- A date that does not exist is refused, and the text stays in the box until you
  correct it. It is never read in another order.
- A date-time typed without a time is at midnight.

**The grey hint shows the easiest way to type.** A format that shows the month or
the weekday as a word has the region's short date as its hint: `MM/dd/yyyy` for
Long Date in the United States, and `MM/dd/yyyy h:mm:ss tt` for General Date. A
format in numbers is its own hint. Times have the clock that the field shows:
`h:mm tt` where times show as `9:08 AM`, `HH:mm` on a 24-hour clock.

**What "blank" means.** The *(blank)* rows are a field with **no Cell Format at
all**: a date field shows short date in the grid and filters but long date on
the edit screen, a time field shows short time everywhere, and a Type Date-Time
field shows General Date everywhere. A Cell Format row that exists but has a
blank Format String is a different case: its **type flags** decide - Type
Date-Time shows General Date, Type Time shows short time, otherwise short date
- in both the grid and the edit screen. So to show a date-time value without
the time, set an explicit date-only format (e.g. `Short Date`); an empty Format
String on a date-time format keeps the time.

**Pick lists** follow the date rule with one difference: a date/time pick
column with no Cell Format is assumed **date-only** - it shows short date
(never General Date), and a Type Time column shows short time. Give the column
an explicit format (e.g. `General Date`) when it is a true date-time.

The words in the table are **Format Strings**. The shipped Cell Format
**names** `DateShort`, `DateMedium` and `DateLong` are rows whose Format String
is `Short Date`, `Medium Date` and `Long Date`; they change only the look and
need no type flag.

The 12/24-hour appearance of the time words follows the browser locale; the
examples above are en-US. An explicit date-only format on a date/time field
hides the time while leaving it in the stored value.

**CSV is the exception.** It is an interchange file and always writes ISO
8601 (`yyyy-MM-dd`, `yyyy-MM-ddTHH:mm:ss`, `HH:mm:ss` - seconds only when the
column's mask shows them) and plain dot-decimal numbers: no localized text,
no thousands separators, no currency symbol - even for the locale-aware
formats in the table.

**Literal masks.** In a literal mask, `hh` is a 12-hour hour token (and
`hh:mm:ss tt` pairs it with AM/PM), and `HH` is a 24-hour hour token, so
`HH:mm:ss` shows the clock without an AM/PM marker. In date masks the month
token is `MMM` (abbreviated) or `MM` (numeric); `mm` means minutes and only
appears after an hour token. `General Date ISO` shows the wall clock without
`Z`. `General Date Full ISO` stores an instant as UTC and displays it in the
signed-in browser's time zone: somebody at UTC−7 who enters 13:00 stores
20:00, and somebody at UTC−3 sees 17:00−03:00. CSV exports the instant as
`...Z`; Excel keeps the UTC date value. Only use Full ISO on tables created
and used solely by AppMaker unless you know the external data is UTC instants.

**Time filters and precision.** The comparison dialog's options are **Equals**,
**Before**, **After** and **Between**. The value box and the time picker always
follow the grid column: a column that shows seconds displays and picks seconds
in both, and a minute-only column shows neither. An exact time match uses that
same precision: `6:05 AM` on a minute-only column matches the whole minute,
while `6:05:31 AM` on a seconds column matches that one second. This also
covers stored values that carry fractional seconds.

**Filter pickers.** The comparison dialog's picker follows the column: a
date-only column gets a calendar, a time-only column gets a clock, and a
date/time column whose format shows time (including `General Date ISO`) gets a
combined date-and-time picker. Seconds are included when the column displays
them. Filters saved as the last-used view keep the time as well as the date.
ISO and other literal 24-hour masks use a graphical 24-hour clock picker: a
calendar for the date plus a clickable clock face (hour, then minute, then
second when shown). Named formats keep the native picker, which follows the
browser's own clock convention.

**Exports and hidden seconds.** CSV omits seconds when the column's display
mask hides them, so the exported text communicates only the precision the grid
shows. Excel keeps the typed value and uses a display format that hides those
seconds without changing the value.

**Two-digit years and invalid input.** Two-digit years use a sliding 100-year
window centred on the current year (for 2026: 00-76 is 2000-2076, 77-99 is
1977-1999), and invalid dates are rejected rather than rolled into the next
month.

**Databases holding instant time — important warning.** Wall-clock treatment
is not suitable for a database that stores instants — specific moments whose
meaning depends on a time zone. **Never read or write wall-clock values in such
a database.** AppMaker will store the wall-clock time you see, without the
offset needed to identify the original instant. The stored value will be
wrong, and changing a display format later will not repair it. You can damage
the date/time data permanently. If a database holds instants, use a separate
database for AppMaker, and take a backup before any experiment.

---

## 11. Row Formats (Conditional Formatting)

Row formats conditionally restyle a whole grid row (**Row Formats** screen).
They are evaluated in **Order** — the **first** matching condition wins.

| Setting | Effect |
|---|---|
| **Format Name / Description / Style Id** | Identity. |
| **Value 1 / Operator 1 / Value 2** | The condition. Expressions may reference fields with `{{field}}`. The first numeric or text value found decides how the comparison is evaluated. |
| **Additional Condition (Value 3 / Operator 2 / Value 4)** | Optional And/Or second condition. |
| **Back Color / Fore Color / Bold / Italic / Strike Thru / Underline** | The formatting applied when the condition is true. |

Attach a row format to a catalog via the catalog's **Format Row Name**.

For a column with a pick list, `{{field}}` is the **stored** value. Add
`__disp` (two underscores) to the name to test the **text shown** instead:
`{{whUsedBy__disp}}` `=` `0` colours the rows where the pick list shows 0.

---

## 12. Tabs and Sub Catalogs

An edit screen can have any number of tab pages (**Tabs** screen; a tab set is
named on the catalog's first page, e.g. `OrderTabs`, and one row is added per
page).

| Setting | Effect |
|---|---|
| **Tabs** | The tab-set name on the catalog. |
| **Page** | Page number, starting contiguously at 1. |
| **Name** | Caption on the tab; may use `{Field}` tokens. |
| **Sub Catalog** | A Sub catalog whose grid fills the tab page — the one-to-many relationship. |
| **Last Field On Page** | The last field drawn on the page. **Build Catalog Details** puts the fields after it on the next page. |

**Build Catalog Details** decides which page each field is on. It takes the
columns in the order of the catalog's SQL statement and goes to the next page
after the **Last Field On Page**. A page without one ends when it is full. A page with a sub
catalog shows only its grid, so Build skips it: the fields go on to the next page
without one. This lets you put a page with more fields after the grids. To
choose the order of the fields, name the columns in the SQL statement instead of
using `SELECT *`; a page or order typed on a detail row is replaced by the next
Build.

Sub-catalog grids are full grids: paging, sorting, per-column filters, inline
editing and printing all work, scoped to the parent row by the `{Field}`
tokens in the sub catalog's SQL.

---

## 13. Generators

Generators hold edit-screen behaviour shared by many catalogs
(**Generators** screen; attach by name on the catalog).

| Setting | Effect |
|---|---|
| **Form Generator** | The generator key referenced by catalogs. |
| **Allow Add / Delete / Modify** | Gates the New / Delete / editing buttons everywhere for catalogs using this generator. |
| **Memo Rows** | Visible lines of the memo fields on the edit screen (scroll bar beyond). **Rows** in a field's cell format comes first. The preview lines in the grid have their own setting, **Auto Preview Lines**. |
| **Row Space** | Vertical spacing between fields (layout density). |
| **Show Group By Box** | Allows grid grouping from the catalog's Group Column. |
| **Show Row Colors / Override Row Colors / Row Even / Row Odd** | Alternating row colours; override the default green/yellow scheme. |
| **Show Auto Preview + Auto Preview Lines (+ indent)** | Shows the first memo/HTML field as an expandable preview row under grid rows. |
| **Display Only Grid** | Disables all grid editing and row deletion, without restricting edit screens: the list has no Delete button and no check boxes, and a record is deleted on its edit screen (useful when events should only run from edit screens). |
| **No Print\Export** | Takes the **Print\Export...** button off the lists of these catalogs, so that nobody prints or exports many records at once. The server refuses it too. The edit screen keeps its button: it prints or exports the one open record with all its tabs, and **Sensitive** values stay dots. |
| **Only Grid Columns** | Find in all columns, the Filter window, sorting, grouping, View Summary and exports only offer the columns that are in the grid (**Visible In Grid**). The groups and sorts of the catalog itself keep working. Edit screens show all their fields. |

#### A list that only finds the record

For records with personal details, use a generator with **Display Only Grid**,
**No Print\Export** and **Only Grid Columns**, and show a few columns in the
grid, such as number, name and department. People find the record there and open
it for the rest, and can print that one record. These boxes decide what the screens offer. They do not replace
rights: a user who can open the catalog can open each of its records, and the
browser receives the fields of the records on the page. Give the fields that
nobody should come across a **Sensitive** cell format
([§10](#10-cell-formats)).

#### Print and export row limits

Print, Excel and CSV are offered on every edit screen, and on every grid unless
its generator has **No Print\Export**. Their row
limits are set once for the whole installation, in the `Exports` section of
the AppMaker server's `appsettings.json`, not per generator:

| Setting | Default | Limits |
|---|---|---|
| `PdfMaxRows` | 5,000,000 | Print (PDF) of grids and edit screens. |
| `CsvMaxRows` | 5,000,000 | CSV of grids and edit screens. |
| `ExcelMaxRows` | 1,048,575 | Excel of grids and edit screens. Never more: an Excel sheet holds 1,048,576 rows, one of them the header. |
| `NoPagingMaxRows` | 4,000 | A `-- @NOPAGING` catalog (see "Paging and complex SQL"). |

A blank or zero setting keeps the default. A change applies after the
AppMaker server restarts. When a run is capped, the file or printed page
carries a visible notice so a partial result cannot be mistaken for a
complete one.

**Not in this edition:** the Directory/Card/Header view generation, VCR
buttons, toolbar styling, and the title/grid/edit-style colour overrides.

---

## 14. Grouping and Column Totals

A catalog with a **Group Column** (*Initially Group By Columns*) starts
grouped. The setting holds up to 8 numbers: **columns 1–4 to group by, columns
5–8 to sort by**. Trailing zeros may be left out: `4,0,0,0,5` groups by column 4
and sorts by column 5. A negative number means descending (`-4,0,0,0,5` groups
by column 4, highest first).

When grouped:

* Each group has a bar with the **group label**, the number of rows, and the
  **column totals** of every field whose cell format has a footer function. The
  name after the number is the screen you are looking at: the **tab name** on a
  tab of an edit screen, the catalog's name on a main grid.
* A line above the grid names the group columns in order
  (`Grouped by: Country ▸ Region ▸ City`), so you can see the levels while the
  rows scroll.
* The last row of the grid is the **grand total** of all filtered rows. The
  printed report ends with the same row.

**How rows are put into groups**

| Group column | Groups and their order |
|---|---|
| No pick list | By the stored value. Numbers sort as numbers (2 before 10). |
| Pick list with a replace column | By the **text shown**. Codes that show the same text form one group. |
| Pick list with a **negative** replace column | The bar shows the text, but the groups are made and sorted by the **stored value** (1, 2, …). |
| A `'[[Field]]' AS Alias` column (§6) | By the text it shows. |

* Rows with a blank value, or with a code that is not in the pick list, come
  together in one group named `(none)`. That group always comes first.
* Sorting inside a group follows the same rules.
* A group bar shows its value exactly as the cells of that column do, with the
  same cell format (for a pick list, the format of its replace column) and the
  viewer's own number and date style. The printed PDF does the same.

**View Summary…** on the grid toolbar is the user-facing way to set this up:
it chooses which fields are visible and in what order, plus **up to four
group fields and four sort fields**, each with its own direction. The Group
By and Sort screens show four dropdowns ("Group Items By" / "Sort Items By"
and three "Then by" rows) with Ascending/Descending radios and **Clear All**.
A sub-screen's **OK** only accepts that
screen's choices and returns to the Summary screen; the Summary screen's
**OK** is what applies everything to the grid, and **Cancel** (there or on
the Summary screen) leaves the grid as it was.
The grid header marks each active sort with its priority (`▲1`, `▼2`, …).
Grouped grids show nested group headers, each level indented a little further,
with a **+/−** button per level. Every branch starts expanded; the buttons only
show or hide rows that are already loaded. The
**Clear Sort** and **Clear Group** buttons in the View Summary dialog reset one
side without touching the other; grouping is on whenever the layout has group
fields. **Printing a grouped grid** makes a PDF of the same hierarchy: one
indented bar per level, the rows beneath it and the totals per level, with every
branch expanded.

The layout is remembered per user and catalog, so it comes back when the grid is
opened again. Until a user has a layout of their own, the catalog's Group Column
is used. Clicking a column heading still sorts: the first click starts a new
sort, clicks on other headings add up to four, and after that the fourth is
replaced. All four sort by what the column shows: a pick list column by its
text (by the stored value when its replace column is negative, see §8), a
calculated column by its result.

When the generator uses an **auto-preview row**, the memo or HTML field that
feeds it is always part of the field list, pinned at the bottom and marked
with **★** (the dialog footer explains the mark). Keeping it in the list
means it cannot be added a second time; the grid shows it as the preview row
rather than as a column, while CSV and Excel still include it as a column.
It can be removed if you do not want a preview row at all. Only the field the
grid actually previews carries the mark, even if other memo fields are
visible: the first memo or HTML field in the list is the one previewed, so
moving another one above it moves both the preview row and the mark.

---

## 15. CSV Export and Printing

### CSV

**CSV** exports **all rows matching the current filters** (not just the page).
It is generated on the server and streamed to a file, so the browser never
holds the whole result. Grid and dialog CSV share one row limit (5,000,000 by
default; see "Print and export row limits"). A truncated CSV carries a `NOTICE`
row saying that it is incomplete. Custom-report CSV is also server-generated.
Dates and times in CSV use **ISO 8601** (`2026-11-16 11:00:00`) so the file is
unambiguous on any machine. Excel keeps real date/time values, formatted the
way the exporting person's screen shows them (12- or 24-hour, day/month order).

When the grid is **grouped**, CSV and Excel also put the hidden group-by and
default sort columns first. A pick-backed column contributes two columns: the
overlay/display value under the column's own prompt (e.g. `Id Overlay`) and the
raw link value under the pick's link-column prompt (e.g. `Id Rate Link`).
Visible pick columns also get their raw link value as a column immediately
before the displayed value. These repeat on every data row.

If a CSV would exceed the configured row limit, AppMaker asks first: it tells
you how many rows will be included and suggests the Excel button, which has a
much larger limit. Custom reports ask before downloading a PDF or Excel file
that would be cut at the report's row limit — add more filters if the report
is too large (see [§24](#24-custom-reports)).

### Printing

Grid prints are **server-generated PDFs** that download like a file: the
**Print** action of the **Print\Export...** window on a main grid **and on a
sub-catalog tab inside an edit screen** generates the report on the server (same filters, sorts and grouping as the
grid; a tab's grid prints only the rows of the open record) and the
browser saves `Catalog.pdf`. Amounts and dates follow the **viewer's browser
locale**; the currency **symbol** comes from the site's Currency Display Locale
(blank = $). The row limit is 5,000,000 by default (see "Print and export row
limits"); a limit notice prints at the end when rows are cut.

| Action | Produces |
|---|---|
| **Print** (main grid or sub-grid) | Server-generated PDF report of all rows matching the current filters, grouped like the screen. Downloaded as a file. |
| **CSV** (edit screen Print\Export...) | Downloads one CSV for the record's own fields and one per tab, with a shared filename prefix so they belong together. The CSV row limit applies. |
| **Excel** (edit screen Print\Export...) | Downloads one `.xlsx` workbook: sheet 1 holds the record's own fields plus App Name, Catalog Name, record key and the configured logo; each tab becomes its own worksheet with all rows. Cells are typed: dates are real Excel dates (short date by default, no time), times are real times, and numbers and currency are numeric, so SUM and sorting work. Pick list labels are text. |
| **Print** (edit screen Print\Export...) | A PDF of the whole record: the report header and logo, the record's fields as they are **on the screen now** (also when not saved yet), then **every tab** in order, one after the other on the page, grouped like its grid. A red notice prints in the PDF when the row limit cut the result. The PDF downloads like a file. |

**How HTML text prints:** HTML fields print with their formatting in the edit
screen PDF, in grid columns and in the preview row: headings, bold, italic,
underline, strikethrough, sub- and superscript, sizes, colors, alignment,
bulleted, numbered and check lists, quotes, code blocks, links, lines, tables,
and pictures placed in the text. A PDF is not a browser, so a few things print
more simply than they look on the screen:

* A picture always stands on its own line, and is made smaller when it is wider
  than the space it has.
* A picture that is only linked from a website, and a video, print as a link.
* In a table, a cell merged over several rows prints in the first of them and
  leaves the rows below it empty. A table inside another table prints as text.
* A table with more columns than fit across the space prints as lines of text,
  with `|` between the columns.

**Where things print:** in the server PDFs the report title lines appear in
the header of **every** page and the logo at the top-right of the **first**
page; the grid's and each tab's **column headings repeat on every printed
page**. Grouped sections also print the **"Grouped by: …" reference line** and
the **sort triangle** on the column the saved view sorts by. While an export
or print runs, the window shows **"Preparing …"** with a running
timer and a **Cancel** button; cancelling stops the job at the next page boundary.

---

## 16. Report Formats and Print Header Variables

Print titles come from a **Report Format** record (**Format Reports** screen).
A catalog does not select one: the **Site Information** table's *Default Report
Format* is used, and a user's **Site Id** selects which site's format applies
(each user may belong to a site; users without a site use the first site row).

| Field | Effect |
|---|---|
| **Report Format** | Key (selected by the site's Default Report Format). |
| **Report Name** | Comment field for the pick list of formats. |
| **Draw Edit Box Lines** | Prints thin border lines around each edit-screen field. |
| **Header 1 Center / Header 2 Center** | The two centred header lines. |
| **Header Left / Header Right** | The header's left / right slots. |
| **Logo** | An **Objects** record (picture) printed at the top-right of page 1. |

### Header variables

The header text may contain these placeholders, expanded when the PDF is generated (dates follow the viewer's locale):

| Token | Expands to |
|---|---|
| `%ld` | Current date, long format |
| `%md` | Current date, medium format |
| `%sd` | Current date, short format |
| `%dt` | Current date **and** time |
| `%c` | Catalog Name |
| `%n` | Application Name (Site Information → App Name) |

Page numbers need no token: every page has "Page x of y" in its footer. Tokens
of the old Windows program that are not in this table (`%d` for the page number,
`%lt`, `%mt` and `%st` for the time) print as plain text, so remove them from
the header.

---

## 17. Events (SQL)

There is **no script language** in the web edition. Custom logic is SQL
statements recorded in the **Commands** / **Collections** screens (the old
"Define …" script commands are ignored) and attached to a catalog via its
**Collection** field.

### The events available

| Event | Qualifier | Fires |
|---|---|---|
| **On_BeforeWriteFieldChanged1** | Field name | For newly **changed** fields only, in add and change mode — one command per field (its Qualifier). |
| **On_BeforeWriteFieldChanged2** | Field name | For **all** fields, in add and change mode — if any field value changes you may use the command to alter any other screen value. |
| **On_BeginFormChange** | — | When changing a record, before the edit screen is drawn — record-initialisation logic. |
| **On_ValidateAdd** | — | When closing the edit screen in add mode. Any non-blank string returned is shown to the user and adding is not allowed. |
| **On_ValidateChange** | — | When updating from an edit screen **or a grid row**. Any non-blank string returned blocks the update with that message. |
| **On_ValidateDelete** | — | When deleting from an edit screen or a grid. Any non-blank string returned blocks the delete. |
| **On_ClickButtonCancel** | — | After the user clicks Cancel in an edit screen. |
| **On_ClickButtonDelete** | — | After a record has been deleted via an edit screen's delete button. |
| **On_ClickButtonOk** | — | After a record has been saved via an edit screen's OK/Apply button. (Grid row saves skip it.) |

### Writing event commands

A command is **one SQL statement** — `SELECT`, `INSERT`, `UPDATE` or
`DELETE` (a command whose first word is anything else is skipped, and the
server console says so). `--` and `/* */` comments and the `<!--@MYSQL:-->` /
`<!--@MSSQL:-->` / `<!--@MSACCESS:-->` dialect blocks work as everywhere else.

**Before-write events** (`On_BeforeWriteFieldChanged1/2`) run before the row is
saved. A single-statement `SELECT` **replaces the qualifier field's value** —
this is how "stamp the modification date" works:

```sql
SELECT {{@Date}}
```

(the returned alias doesn't matter — first row, first column is the value).
`INSERT` / `UPDATE` / `DELETE` statements run as side effects, e.g. writing an
activity row when a status changes.

**Validation events** block the write when the SELECT returns a non-blank
value. Access cannot parse a bare `SELECT 'msg' WHERE …` (no FROM) — select
the message **from the catalog's base table** keyed on the row:

```sql
SELECT 'This ticket is Closed and cannot be reopened.'
FROM whTicketQ
WHERE whTicket = {{whTicket}}
  AND {{{whTicketStatusId}}} = 2
  AND {{whTicketStatusId}} <> 2
```

No row / blank = the change is allowed. An `INSERT`, `UPDATE` or `DELETE`
command runs as a side effect; if one **fails**, the database error is
returned as the blocking message, so a cleanup script cannot fail silently.

**A warning instead of a block.** Start the message with `WARN:` and the user
is asked whether to continue. **Yes** saves or deletes the record; **No**
changes nothing, and an edit screen stays open. It works in all three
validation events:

```sql
SELECT 'WARN: This ticket is Closed. It will be opened again.'
FROM whTicketQ
WHERE whTicket = {{whTicket}}
  AND {{{whTicketStatusId}}} = 2
  AND {{whTicketStatusId}} <> 2
```

* `WARN:` itself is not shown, and capital letters do not matter.
* With several warnings, each one is asked in turn. A message without `WARN:`
  still blocks, whatever was answered before.
* After a Yes the event runs again from the start, so put a warning in a
  command of its own, not after an `INSERT`, `UPDATE` or `DELETE` in the same
  command. Commands with a warning run before the ones that change data.

`On_ValidateDelete` is the hook for related rows. It runs before the parent
delete, in both the edit screen and the grid. There are two ways to use it:

* **Explicit cleanup SQL.** A command attached to the My Tickets catalog with:

  ```sql
  DELETE FROM whTicketActivity WHERE whTicket = {{whTicket}};
  DELETE FROM whTicketBudget WHERE whTicket = {{whTicket}};
  DELETE FROM whTicketCategories WHERE whTicket = {{whTicket}};
  ```

  removes the ticket's activity, budget and category rows first.
* **The database already cascades.** When relationships with cascading delete
  are defined, no cleanup SQL is needed. Attach a command containing only a
  comment, for example `-- suppress details portion of warning`. Comments are
  stripped at run time, so nothing is executed — but the attachment alone
  tells AppMaker the related rows are handled and suppresses the generic
  warning. SQL Server cascades behave the same way. MySQL/InnoDB supports
  cascading foreign keys; MyISAM does not.

A catalog with an `On_ValidateDelete` attachment (even a comment-only one)
does **not** show the generic "delete child rows first" warning.

**This is not an all-or-nothing operation.** The cleanup — whether SQL in the
event or a database cascade — happens before the parent `DELETE`, and there is
no transaction spanning the two. If the parent delete is then refused, child
rows already removed stay removed. The same goes for an Access cascade: the rows
the database can cascade are deleted, any it cannot are
left, and only then does the delete warning appear. Check the relationships
and other references before relying on a cascade.

**Token meanings inside events:**

* `{{field}}` — the **new** value about to be written;
* `{{{field}}}` — the **original** database value before the edit;
* `[[field]]` — the grid row's value;
* `{field}` — the calling screen's value.

A before-write command with a **blank qualifier fires for every change**;
set the qualifier to a field name to gate `…Changed1`.

Failures are logged to the server console as `[events] …` lines with the
catalog, event, statement and database error — check there when an event
silently seems to do nothing.

---

## 18. Users, Groups and Menu Security

### Users

**Users** screen: **User Id** (not case-sensitive; no spaces or quotes),
**Password**, **Name**, **Sched Color**, **Site Id**. A new password follows the
rules in [§2](#2-getting-started), and changing it, or deleting the user, ends all
of that user's sign-ins.

### Groups

**Groups** screen: a group is the main unit of security. Membership is managed
through each user's **User Groups** tab (or the **Group Users** screen): a
user may belong to several groups.

### Menu security

Access is given to **groups**, never to a single user. On the **Groups** screen,
open a group and go to its **Security** tab: it lists the main catalogs and
report Lists, each with a check box. A user sees a catalog in the menu when
**any** of their groups has it checked. New catalogs and report Lists are added
to the tab, unchecked, when you open a group.

* **Not granted means not visible.** A new catalog is in nobody's menu until a
  group is given access. A user without a group sees an empty menu.
* A menu heading (button group) with nothing under it is not shown.
* **Tabs follow their main catalog.** Give a group the main catalog, and its
  tabs, the tabs inside those, and the pick lists on its screens come with it.
  Those are not granted separately.
* **The same access covers everything** you can do with a catalog: open it, add,
  change and delete rows, print and export. The server checks it every time, so
  typing the address of a catalog you were not given does not open it.
* **Toolbar buttons** that open another catalog are shown only to people who have
  access to that catalog.
* Whether rows can be added, changed or deleted is set per catalog, in its
  generator (see §13), and is the same for every group.

AppMaker's own management screens have their own table, see **Developer System
Menu Security** in §19.

After you change groups or security, wait 30 seconds, then sign out and in again
to see the new menu (see *When changes take effect* in §19). Run **Build Catalog
Details** after changing a catalog's SQL (see §5).

---

## 19. Site Information

**Site Information** screen (one row per site):

| Field | Effect |
|---|---|
| **Site Id** | Key; attach to users to give them site-specific behaviour. |
| **Site Name** | A name for this site, used to identify its database and to record anything else important to the installation. |
| **App Name** | The application name shown in the browser tab and used by the `%n` print header token. |
| **Currency Display Locale** | The locale whose country's money this installation uses (for example `en-US`, `en-CA`, `fr-CA`, `en-GB`). Its home currency supplies the symbol for every **Currency** cell: blank = `en-US` (`$`), `en-GB` → `£`, `sv-SE` → `kr`. Enter the locale, not a symbol or code — only the country part matters (`en-CA` and `fr-CA` are both CAD). Changing it never converts any stored value. |
| **Default Report Format** | Which **Format Reports** row drives printing for this site. |

A change saved on this screen (in the grid or the edit screen) shows in the
top bar and the browser tab straight away for the person who made it (a new
currency locale applies to the grids as they are next loaded). Other people who are signed in see it the next time they sign in
or reload the page.

The site's **Currency Display Locale** decides the currency symbol for everyone.
Only the way the number is written follows the person looking at it: `£0.00` in
an en-US browser, `0,00 £` in a de-DE one. CSV files hold the bare number;
Excel files hold the number and show the same symbol.

Report-format selection: the logged-in user's **Site Id** → that site row →
its Default Report Format; unknown users fall back to the site table's first
row. Normally leave **Site Id** blank on the user: the first site row is then
used, and the whole installation shares one print format. Assign a site only
when a particular user really does need different headers or a different logo.

The connection to the database is a **server setting**
(`Catalog:ConnectionString` and `Catalog:DbKind` in the server's
`appsettings.json`).

### The Tools menu (System logins)

The top bar's **Tools ▾** menu (visible when logged in as **system**)
collects the administrative actions:

* **Developer System Menu Security** — which groups see which of AppMaker's own
  management screens. **Development only** (see §2). For your application's own
  menu, use the **Security** tab of the **Groups** screen (see §18).
* **Build Catalog Details** — rebuilds the per-field settings from each
  catalog's SQL for the **user** set (`whUserConfig*`), i.e. the customer
  application's screens. System login; available in any environment.
* **Developer Build Catalog Details** — same for the **system** set
  (`whZSystemConfig*`, the AppMaker screens), plus the missing menu-security
  baseline. System login **and Development only** — "Developer" here means the
  system metadata set, not a login. It is needed only after changing the SQL of
  one of AppMaker's own screens; for your application use **Build Catalog
  Details** above.
* **Export Catalogs** and **Import Catalogs** — copy catalog configuration
  from one database to another (for example from a test database to the live
  one, or between Access, SQL Server and MySQL) through a **transfer file**.
  System login only; the server refuses anyone else.

  **Export Catalogs.** Choose **User** or **System** tables (the customer
  application's catalogs, `whUserConfig*`, or the AppMaker screens,
  `whZSystemConfig*`), tick one or more catalogs (the filter box narrows the
  list by number or name; **Tick shown** / **Untick shown** work on what the
  filter shows) and press **Export**. The browser saves a file named like
  `catalogs-user-20261222-0547.json` to its downloads folder, or with the name you
  type in **File name**. When the ticked catalogs use others that are not ticked
  (pick lists, sub catalogs, the targets of toolbar buttons), the screen names
  them, and **Tick them** adds them. Each catalog
  always takes along its **details**, its **tabs**, its **collection** and its
  **toolbar** (buttons included); a type F report List also always takes its
  **reports** with their **report SQL**, since they are its content. Tick
  **All associated** to also take the **cell formats** its details use, its
  **form generator**, its **format rows**, the **events** its collection runs,
  the **tools** (with their parameters) its toolbar buttons run, and the
  **dictionary** entries for its column names.

  **Tables and data with the catalogs.** Tick **Also make a script of the tables
  these catalogs use** to save a second file with the same name, ending in
  `.sql`. It makes the application tables that the catalogs use, with their
  indexes, column defaults and all their rows. This is how to hand over a small
  working sample without the whole database.

  * The screen lists the tables it found in the SQL of the catalogs, their events
    and their reports, with the number of rows. Clear a table to leave it out.
    Views are named but not included. AppMaker's own tables are never included.
  * **Script for** is the kind of database that will load the script. It converts
    the tables and rows only. The SQL statements in the catalogs stay as they
    are, so catalogs made for one kind of database can need changes in another.
    Say so in the file name, for example `employees_sql_server_only`.
  * In the other database, run the `.sql` file first with **Create Or Run
    Scripts**, then import the `.json` file.
  * A table that the other database already has is **left exactly as it is**, and
    none of the script's rows are added to it. Nothing is dropped, and the script
    can be run again. Run it with AppMaker: other tools do not know this rule.
  * On SQL Server an error undoes the whole script. On MS Access and MySQL the
    script goes on after an error: correct the cause, drop the tables it made, and
    run it again.
  * The script holds the real rows of those tables. Look at what is in them before
    you give the file to anyone.
  * The script can be about 100 MB at most (`Limits:ScriptPartMB`). Clear the
    largest tables when it is larger.

  **Import Catalogs.** Press **Choose File** and pick a transfer file. The
  screen lists the catalogs in the file and, for each, whether it is **new**
  to this database or already **exists** here (and under which name; a
  different name is shown in orange). The **Tables** switch starts on the
  file's own set; change it to write into the other set. Tick the catalogs
  to bring in, choose **All associated** as for the export (it is unavailable
  when the file was exported without it), and press **Import**.

  * **Override existing config** off (the default): anything that already
    exists in this database is **left exactly as it is**; only what is
    missing is added. An existing catalog is skipped.
  * **Override existing config** on: existing items are **overwritten** with
    the file's, after a confirmation. Where this database has **more** than
    the file — catalog details, tab pages, toolbar buttons, collection lines,
    format rows, tool parameters or report SQL the file does not have — the
    extra rows are **removed**, so a catalog imported with fewer details
    leaves no orphan details behind.

  How things are matched, because the numbers the databases give their rows
  differ: a **catalog keeps its number** (other catalogs, tools and tabs
  refer to catalogs by number), so catalog 62 in the file is catalog 62 here,
  and a new one is added with that number; a catalog with the same number but
  a different name is overwritten (with Override on) and the result says so.
  Everything else is matched **by name**: details by field name, tabs by tab
  name and page, collections, toolbars, cell formats, form generators and
  format rows by their names, events by command name, tools by description,
  reports by list name and report id, and dictionary entries by column
  name (an entry keeps its Defining Catalog number). The toolbar buttons and collection
  lines are pointed at this database's own tools and events.

  The import runs as **one transaction**: if anything fails, nothing is
  changed. Afterwards the screen lists, per catalog, whether it was added,
  overwritten or skipped, how many rows of each kind were added, updated or
  removed, and any **warnings**, for example a toolbar button whose tool, or
  a collection line whose event, is not in this database (that line is left
  out — import again with **All associated** ticked to bring it), or a
  column the file has that this database's tables do not (an older
  database), whose values cannot be stored.

  Notes: a newly imported catalog shows in other users' menus only once
  their groups are given access in **Security** (section 18). Other people
  see the imported settings after 30 seconds and signing in again
  (see *When changes take effect* below). A
  transfer file is sent to the server in one request, so it is limited by
  `Limits:MaxRequestMB` (30 MB by default) — far more than even hundreds of
  catalogs need.

  **Taking over catalogs from a new release.** An upgrade replaces AppMaker's own
  screens, never the catalogs of your application. To take over catalogs of a
  newer sample application, such as Help Desk, for a few of them (the install guide has
  a script that replaces all of them):

  1. Make a new database from the `databases` folder of the release, and start
     AppMaker with it.
  2. **Export Catalogs** there: **User** tables, the catalogs you want,
     **All associated** ticked.
  3. Start AppMaker with your own database, back it up, and **Import Catalogs**.
     * **New catalogs only:** leave **Override existing config** off. Everything you
       have stays as it is.
     * **To replace a catalog you have:** tick only that catalog, turn **Override
       existing config** on and clear **All associated**. Your own changes to that
       catalog are lost, but your cell formats and dictionary are not. If you left
       All associated ticked, they would be overwritten too.
  4. If a catalog uses a table or column that your database does not have, add it
     first. Then run **Build Catalog Details**, and give your groups access in
     **Security** (section 18).
* **Run SQL Query** — runs **any SQL statement** (`SELECT`, `UPDATE`,
  `DELETE`, `INSERT`, …) against **this application's database** (no
  connection prompt). System login only. Separate several statements with
  **;** — all are run and the **last** one's result is shown in the read-only
  grid (up to 500 rows), so event SQL can be pasted in verbatim. Non-SELECT
  statements change data: use with care. AppMaker variables
  (`{Date1Parameter}`, `{@User}`, `#{…}#`, …) are replaced with the same
  test values **Build Catalog Details** uses: what the variable would be on a
  screen where that field is empty — blank directly after a quote (`'{Name}'`), `0`
  elsewhere, or the variable's own default. `[[…]]` stays as it is.
  Switch to the **Resolved SQL** tab to see the exact statement that ran.
  A statement that **changes data** and contains variables asks first, and
  lists each variable with its test value. That is right for trying out event
  SQL, but wrong for saving SQL that must keep its variables (an `UPDATE` of
  a catalog's SQL, say): cancel, and use **Run SQL Script** below, which
  never replaces them. The window can be dragged by its header and
  resized from the bottom-right corner; the SQL text box and the grid are
  separately resizable. The statement runs in the dialect of this
  application's database (Access, SQL Server or MySQL).
* **Create Or Run Scripts** — for a database administrator: a **Run SQL Script**
  tab (runs the script exactly as written: AppMaker variables are **not**
  replaced; statements end with **`;`** — MS Access and MySQL — or a lone **GO**
  line for MS SQL Server; scripts
  come from a file or are typed; errors are logged **per statement and
  execution continues** (the upgrade script of a release stops at the first
  error instead), MS Access `DROP TABLE` errors ignored; a script with a quote or a
  comment that is never closed is not run at all, and the message gives the line; leave the
  **connection string** blank for this server's database or paste another to
  run the script against a **different database** — the normal transfer flow:
  generate from Access, then build the SQL Server/MySQL tables; the dialect
  is detected from the connection string's provider) and a **Create SQL
  Script** tab (generates a schema+data script for the chosen target dialect,
  with separate schema/data switches for AppMaker and application tables;
  only tables that exist are included; download the `.sql` and run it through
  the Run tab). The saved file is named after the target and the day
  (`whscript_mssql_2026-12-21.sql`), except **MS Access (Diff-Friendly)**,
  which is always `whscript_accessdiff.sql` so it can be kept in version
  control and compared from one copy to the next. Choosing Diff-Friendly
  ticks AppMaker schema, AppMaker data and Application schema and clears
  Application data; the boxes can still be changed. System login;
  available in any environment. A script can change or drop anything in the
  database, so make a backup first. Scripts can be created from any of the three
  databases — Access, SQL Server or MySQL — for any of the three targets.

  **The boxes.** *Schema* drops a table and makes it again, so it is empty unless its
  *data* is ticked too. The AppMaker tables have three parts, which can be ticked one by
  one; the box above them ticks or clears all three.

  | Box | Tables |
  |---|---|
  | **User Configuration** | `whUserConfig*`: the catalogs, cell formats, dictionary, toolbars, events and reports of your application |
  | **System Configuration** | `whZSystem*`: the same for AppMaker's own screens, and which groups see them |
  | **Groups, users and site** | `whGroup*`, the site names, and which groups see which catalog of your application |

  The script does what is ticked and checks nothing: not whether it is the right database, and
  not whether the application's tables are there.

  **From a test database to the live one.** To take the work that you did on AppMaker's
  screens to another database of the same application, tick **User Configuration** under
  AppMaker schema and under AppMaker data, and clear all the other boxes. All the catalogs there are
  replaced, and its users, rights and Application data stay. Both databases should have the
  same AppMaker release, and the live one needs the application tables and columns that the
  catalogs use. Back it up, run the script, and then run **Build Catalog Details**;
  everybody signs in again. Give your groups access to new catalogs in **Security**
  (section 18). To take only some catalogs, use **Export Catalogs**.

  **Table-name capitals on MySQL.** MySQL on Windows stores table names in
  lower case (its default setting, which cannot be changed after MySQL is
  installed and which InnoDB tables ignore in any case), so `whTicketQ`
  becomes `whticketq`. AppMaker still works, because Access, SQL Server and
  MySQL on Windows all ignore the case of table names. To keep the capitals,
  a script created **for** MySQL gives every table the comment
  `AppMaker table name: whTicketQ`, and a script created **from** MySQL takes
  the name from that comment. Nothing needs changing on the MySQL server.
  Tables that were created in MySQL some other way
  have no comment and keep their lower-case names; the script's log lists
  them. Load the database into MySQL again from an AppMaker script to get the
  capitals back.

  **Decimal columns** keep their size: `decimal(14,2)` stays `decimal(14,2)` in
  all three targets. Currency and money columns become `decimal(19,4)`. A size
  the target cannot hold (more than 28 digits in Access, 38 in SQL Server) is
  written as a floating-point column, and the log says so.

  **Fixed-length text columns** (`char`, `nchar`) become variable-length text. The spaces that
  the database added at the end to fill the column are left out, also in the column's default.
  Spaces in front stay, and so do spaces at the end of any other text column.

  **Column types read from MySQL.** Besides the types AppMaker itself creates
  (`int`, `tinyint(1)`, `varchar`, `datetime`, `longtext`, `double`,
  `longblob`), these are read: other whole-number types (`tinyint`,
  `smallint`, `mediumint`, `bigint`, `year`, unsigned ones), `float`,
  `decimal`, `bit(1)` (as a yes/no column), `char`, `enum` and `set` (as
  text), `text` types and `json` (as memo), `date`, `timestamp`, `time`
  (as a time on 30 Dec 1899, the way Access stores a time), `binary`,
  `varbinary` and the `blob` types. A column of any other type (`bit(8)`,
  spatial types and so on) is left out, and the log says so. A MySQL "zero
  date" (`0000-00-00`) cannot be read; it is written as an empty value
  (NULL), noted once per column in the log. `bigint` columns become
  `bigint` in SQL Server and MySQL scripts; Access has no 64-bit number, so
  an Access script writes them as INTEGER and the log warns that values past
  2,147,483,647 will not load.

  **Large databases are saved in parts.** A script of any size can be
  created. Once it passes about 100 MB (`Limits:ScriptPartMB` in the
  server's `appsettings.json`; the size is estimated, not exact) it is
  saved as several files, `…_part1of3.sql`, `…_part2of3.sql` and so on.
  Each part ends on a whole statement and runs on its own, so load them one
  after another with **Run SQL Script**, **part 1 first**. A table whose rows
  carry on into the next part is handled for you (SQL Server's
  IDENTITY_INSERT and MySQL's table lock are closed at the end of one part
  and opened again at the start of the next). All parts are saved when the
  script is created; the **Part** buttons save one part again. The parts
  stay on the server for a day (the three newest scripts only); after that,
  create the script again. A large load into Access takes a while: one row
  per INSERT, so allow several minutes per part.

  Note: the web server is a **64-bit process**, so the provider must be
  64-bit. SQL Server (`SQLOLEDB`) is built into Windows; Access uses the 64-bit
  ACE OLEDB driver; MySQL is reached through the built-in MySQL connector, so
  **no ODBC driver is needed** — give it a connection string of the form
  `Server=host;Port=3306;Database=name;Uid=user;Pwd=password`.

   The script screens accept a script of up to **200 MB** (`Limits:MaxScriptMB`
   in the server's `appsettings.json`), for the system user only; every other
   request is limited to `Limits:MaxRequestMB` (30 MB by default, see
   *How much one request can carry* in section 2).
   The dialog notes scripts over 20,000 statements (or 28 MB), counts
   SQL Server **GO** lines as statements, disables **Run Script** while a file
   is still being read, and requires an explicit acknowledgement for a very
   large script. After a run
   the script text is cleared from browser memory (the result stays on screen);
   use **Clear script** to free it sooner. The final message includes the
   elapsed time in `HH:MM:SS`. Generated scripts put **AppMaker tables first**
   (`whGroup*`, `whUser*`, `whZSystem*`), then application tables; MSSQL and
   MySQL use **multi-row `INSERT` statements** (up to 1,000 value rows each),
   while Access keeps one row per `INSERT`. On **MS SQL Server only**, all
   AppMaker schema and data are wrapped in one `BEGIN TRANSACTION` /
   `COMMIT TRANSACTION` pair — application tables/data are deliberately outside
   it because their size is unknowable. For very large transfers, `sqlcmd`/SSMS (SQL
   Server) or MySQL Shell stream the file and avoid browser memory limits.

Both SQL options require the **system login** — the server refuses them for
anyone else.

### When changes take effect

To stay fast, the server keeps some of AppMaker's settings for a short time and
then reads them again, whichever screen (or tool outside AppMaker) changed them:

| What you changed | When it works |
|---|---|
| Menu security, catalogs, tabs, group members | within **15 seconds** |
| Event commands | within **30 seconds** |
| Catalog definitions, pick lists, cell formats | your browser keeps these for up to 2 minutes; a save made as **system**, or signing in, refreshes them |
| The menu and the site name | at the next sign-in |

In short: after changing a setting, other people should **wait 30 seconds, then
log out and log in again**, in each browser tab they have open. Application data
is never kept: every grid and screen reads it fresh.

### A note after a screen's title

The **Message** field of a catalog (up to 100 characters) is shown after the
catalog's name, exactly as typed: above the grid for a main catalog, and in the
title bar of the edit screen for a sub catalog. Use it for a reminder such as
*(Wait 30 Seconds, Then Log In Again)*. The menu, browser tab, printouts and
export file names do not show it. Leave it empty for no note.

### Which record a screen shows

The **Record Heading** of a main or sub catalog is a line under the title of its
edit screen that says which record it is. It stays in view on every tab. Write it
with the catalog's own fields, for example:

* Customers: `{{CustomerNo}} {{LastName}}, {{FirstName}}`
* Orders: `Order {{OrderNo}}`

A screen opened from another one shows the headings of both, such as
*1042 Smith, Ann › Order 77*. So each catalog describes only its own record, and
a sub catalog without a Record Heading still shows where it was opened from.

The line shows the saved values. A new record appears in it once it is saved, and
a field that is empty is left out. A **Sensitive** field is never shown in it. The
line is for the edit screens only: menu, grids, printouts and export file names do
not have it.

---

## 20. Configuration Screens Reference

The management screens are in the menu of the **system** user.

| Screen | Fields |
|---|---|
| **Catalogs: Main / Sub / Pick** | Catalog Id, Type (auto), Display Name, Button Group, Data Source, Tabs, Toolbar Name, Generator, Sort Order, Initially Group By Columns, Row Format Name, Collection, Schedule, Transaction Processing (Main), Drop Down Link Column, Drop Down Link Replace Column, Add Catalog, Enforce Validation (picks), Message (a note shown after the screen's title, see §19) |
| **Catalogs: External** | The report Lists, with their reports and SQL statements (see §24). |
| **Dictionary** | Default settings per column name (see "The global dictionary" in §5). |
| **Catalog Details** | See §7 for the full list. |
| **Tabs** | Tabs, Page, Name, Sub Catalog, Last Field On Page |
| **Generators** | See §13 for the full list. |
| **Cell Formats** | See §10 for the full list. |
| **Row Formats** | See §11 for the full list. |
| **Format Reports** | Report Format, Report Name, Draw Edit Box Lines, Header 1 Center, Header 2 Center, Header Left, Header Right, Logo |
| **Objects** | Picture records; used as the print **Logo**. |
| **Toolbars / Tool Items / Tool Item Parameters** | Toolbar (Bar Id, Toolbar Name, Button Row, Comment) and the Tool Items grid; only some button types are supported (see §22). |
| **Schedule Settings** | The schedule columns/heading fields, used by the calendar, day planner and schedule (see "The monthly calendar" in §3). |
| **Button Groups** | Button Group, Description |
| **Users / Groups / User Groups / Group Users** | See §18. |
| **Site Information** | See §19. |
| **Commands / Collections** | Command Name + the SQL command; Collection grouping (see §17). |
| **Script Collection** | The per-catalog event/command attachments (Collection, Command Id, Event, Qualifier, Command). |

---

## 21. Architecture Notes — How the Web Version Handles Big Tables

This section explains what the server does so users and administrators can
predict behaviour with large data.

**Server platform.** The web server is an ASP.NET Core 10 **LTS** API (supported
by Microsoft through November 2028); the browser client is Vue 3. Access
databases are read through the Windows-only ACE OLEDB driver, so the server
runs on Windows.

**Do not share a database with the old Windows program.** The web edition's
databases have their own table structure. A database that has been upgraded for
the web edition should not be opened by the old program, and vice versa.

**Everything is served in pages.** The browser never receives a whole table.
Each grid request asks the server for one page (10–500 rows), sorted and
filtered **on the server**. Counts, sorts, filters and totals always cover all
filtered rows, so the pager and the totals are exact. In a **grouped** grid the
page is still a page of **rows**, so a later page may show many group headers
and only a few rows.

**Pick columns cost little.** To show names instead of codes, the server looks
up only the codes on the current page. A pick list with thousands of rows costs
a grid page no more than a short one. Filtering or sorting on a pick column also
reads only the codes it needs, never the whole pick table.

**The pick list itself is paged too.** The drop-down fetches 8 rows at a time
and searches on the server. When it opens on an existing value it goes straight
to the page that holds it. (The one exception is a big MS Access pick marked
`-- @NOPAGING`, which opens search-first on the current value's key.)

**Grouping is computed on the server.** All groups are shown with their counts
and totals, and expanding a group needs no new query.

**Two people changing the same row.** Each row carries a version stamp. If
somebody else changed the row after you opened it, the server refuses your save
or delete with "The data has changed since you read it" instead of overwriting
their work.

**CSV export and print** read everything that matches the current filter, in
steps. Print, CSV and Excel each have an installation-wide row limit (see
"Print and export row limits").

**One connection to the database.** Only the server connects to the database,
with the connection string in its `appsettings.json`. Browsers never do.

---

## 22. Differences From the Old Windows Program

Features of the old Windows program, and what the web edition does instead:

* **Crystal Reports integration** — *not ported.* There is no `.rpt` support;
  use the separate custom reports application (see the Report Layout Guide), or the
  grid and dialog printing of §15.
* **ActiveX DLL plug-ins (VB plug-ins)** — *not ported.*
* **Scheduler Settings / schedule views** — *ported, with a new design:* a
  **Month**, a **Day planner** and a **Schedule** view (see "The monthly
  calendar" in §3). No view draws an entry across several days.
* **Language Settings** — *not ported.*
* **Branding and Packaging / Install Maker / license files** — *not ported.*
* **Act As Menu, External Programs** — *not ported.* Web menus do not launch
  programs or documents.
* **Toolbars and Tool Items** — **Add**, **Edit**, **URL**, **Mail**, **Wiz** and
  **DropDown** buttons work. The other link modes (Dir, Doc, Prog, View) do
  nothing. Edit screens also
  keep their built-in OK / Apply / Cancel / Delete buttons.

  **Edit buttons** open one record of the Tool Item's **Catalog Id**. There are
  two ways to say which record:
  * **Parameters** — one row for each key field of that catalog: **Link Field**
    is the key field, **Link Value** where its value comes from, such as
    `{{Employee}}` for the Employee field of the open screen. A record with a
    key of two fields needs two rows.
  * **Pick List** — the button first opens this pick list, and the row the user
    chooses is the record. The pick list needs the key fields among its columns,
    with the same names. Its SQL can use the open screen, for example
    `WHERE Employee = '{Employee}'` lists only the rows of that employee. When
    the pick list has an **Add Catalog**, it also shows a **New** button.
    Parameters are not needed; one that is there replaces the column with that
    name. On a new record the button works once the record is saved.

  **Button rows.** A toolbar can have several rows: one Toolbars record per
  **Button Row**, all with the same Toolbar Name, each with its own buttons.
  In the title bar the rows run on after each other with a thin line between
  them, and the buttons wrap to the next line when the window is too narrow.
  Button Row and Button Number are therefore sort orders: the buttons are
  sorted by Button Row, then by Button Number. To add a row, press **New** on
  the catalog's **Toolbar** tab, fill in the Button Row and press **Apply**;
  then add its buttons on the **Buttons** tab.

  **Drop-down buttons** save room in the title bar: one button opens a short
  list of tools. In the toolbar's button rows, give the rows the same
  **Button Number** and number them with **Sub Button Number**: Sub Button
  **0** is the button itself (a Tool Item with link mode **DropDown**; its
  Button Caption is the button's text), and Sub Buttons **1, 2, ...** are the
  items in the list, in that order. A row with no Sub Button Number is an
  ordinary button. Items the user cannot use (a target catalog they have no
  access to) are left out, and a drop-down with no items left is not shown.
* **Pre-set filter buttons (the Filters table)** — *not ported.* The old
  Contacts screen used these for one tab per initial letter; use the grid's
  global filter, the per-column filter row or the **Filter...** window instead (§3).
* **Tip Of The Day** — *not ported.*
* **Compact And Repair (Access)** — *not ported.* Compact the `.accdb` with
  Access itself while the web server is stopped.
* **Email accounts / web messaging (whZSystemWebAccounts)** — *not ported.*
* **Public/private Directory, Card and Header views** — *not ported.* There is
  one grid per catalog, but the View Summary field list and grouping are saved
  per user and catalog; column widths are per-session (§3, §14).
* **Help file integration (F1 context help)** — *not ported.*
* **Run System Reports** — *ported, with a new design:* the reports are on the
  top **Reports** menu (§24).
* **Script language (Define/If/While, variables, recordsets, objects,
  MsgBox/InputBox, file operations)** — *not ported.* Replaced by SQL events
  (§17).
* **Formula/script functions (Round, FormatDate, ToolOn/Off, …), VB-style
  control structures, boolean Contains operators** — *not ported*; express
  the equivalent logic in SQL.
* **Pessimistic locking** — *not ported.* A row is not locked while somebody
  has it open (but see *Transaction processing* in §4); a save is refused when the row changed meanwhile (§4, §21).
* **Lock To Column (`whLockColumns`)** — *not ported.* The web grid scrolls
  horizontally; there is no frozen-column feature.
* **Description Column (`whDescriptionColumn`)** — *not ported.* It belonged to
  the "Header" view, which the web edition does not have. The setting is ignored.
* **Icon Index (`whIconIndex`)** — *not ported.* The web app has no icon set;
  menu buttons render a generic glyph.
* **Object Flag / Object Tag (`whObjectFlag`, `whObjectTag`)** — *not ported.*
* **Web Template (`whWebTemplate`)** — *not ported.*
* **Web Setting Id (`whWebSettingId`)** — *ported, with a new meaning:* it
  turns on the calendar, day planner and schedule (§3).
* **Catalog Filter (`whFilter`)** — *not ported.* The web grid has its own
  global and per-column filter row (§3).

---

## 23. Tips

* **Double-click** any grid row (including sub-grids) to open its edit screen.
* **Click once** on a cell to edit it in place; **Enter/Tab** commits,
  **Esc** cancels; a close-without-change writes nothing.
* **Boolean cells** toggle on the first click; double-clicking instead opens
  the dialog with the value untouched.
* Filter by pick **display names**, not just codes — "son" finds
  "…and Sons".
* **CSV** respects the current global filter, per-column filters and picked
  date filters — filter
  first, then export.
* After changing any catalog SQL, run **Build**; after adding columns to a
  table, build the affected catalogs too.
* Keep **primary keys** in every catalog SQL that writes to the database —
  saves and deletes locate rows by them. Report-only main catalogs and pick
  catalogs are exempt, because they never write back.
* Don't use spaces in table/column names; capitalise words instead.
* After changing the structure of an Access database, compact it with Access while
  the web server is stopped.
* If an event seems to do nothing, check the server console for
  `[events] …` lines — skipped statements and SQL errors are logged there.
* A save refused with "The data has changed since you read it" is protection,
  not a fault: reload the grid and make your change again.

---

## 24. Custom Reports

Printed reports come from two
places:

* **Grid and dialog prints** (§15) — the **Print\Export...** button, driven by the catalog's
  columns and the site's Format Report.
* **Custom reports** — a separate **report module**, a small web application
  that opens in its own browser tab. This is what this section describes.

Every custom report is **written by hand**: its data comes from its own SQL
statements, stored with the report in AppMaker, and its page, PDF and Excel
file are code in the report module. There is no report designer and no
catalog-driven report. How to write one is covered in the **Report Layout
Guide** (Help ▾ → Report Layout Guide, System logins), not here.

### Running a report

1. Open the **Reports ▾** menu in the top bar. Reports are grouped by their
   list name (a **type F** catalog). The menu is hidden when the user has
   been granted no reports. A catalog's own grid may also carry a **Reports ▾**
   button listing the reports that use that catalog.
2. Click a report. It opens in a **new tab**; you do not log in again. AppMaker
   hands the report module a short-lived signed token (valid for 60 seconds),
   which the module exchanges for its own session and then removes from the
   address bar.
3. Choose the selections, then print. A progress indicator shows while the
   file is built on the server, and **Cancel** stops it.

Each report has a **page of its own**. Its selections sit in one row along
the top, and the results show below, laid out like the printed report. The results refresh as you change a selection. A selection that shows
**ALL** is not filtering anything. Click its pencil button to choose items
from the list, and click **✕** to go back to all. **PRINT** opens the
**Print / Export** window. There you choose the paper (A4, Letter or Legal)
and the layout (Auto, Portrait or Landscape), then click **Print** for a PDF or
**Excel** for a spreadsheet. The file always matches the selections on the
page. While the file is built the window shows how many rows have been read.

A report with a very long selection list, such as thousands of clients, uses a searchable picker
instead of a checklist. Click its pencil button, then:

* **Find**: type part of a name, a company or a phone number; every word must
  match, and "quotes" keep a phrase together. Tick contacts one by one, or
  tick a **company** to take all of its contacts at once. Click a contact's
  company to see everyone at that company.
* **Only these / All except these**: the report covers just the picked
  companies and contacts, or everyone but them (shown in red).
* **Selected**: lists what is picked, companies first, with **✕** to remove
  an item and **Clear all** to start again.

You can mix the two: for example every contact at one company plus three
contacts at another. Up to 1,000 companies and contacts can be picked.

A big report shows only its **first page** of results in the browser, with
the number of rows the selections cover; **PRINT** builds the whole report.

Reports run **as the signed-in user**, against the same database as the
AppMaker session that launched them — one report module serves all of an
installation's databases. A link copied from the address bar is of no use to
anyone else: without a fresh token the module asks for an AppMaker user name
and password.

### Who can run a report — the report list

Each report belongs to exactly one **type F list**. The list is the menu
entry and the unit of access:

* **Grant the list to a group** on the normal menu-security screen
  ([§18](#18-users-groups-and-menu-security)) and every member can run every
  report in it.
* Inside a report, that grant covers the report's own SQL statements and
  nothing else: a report never opens a catalog. Ordinary catalog security
  still governs opening a catalog as a screen.
* To withdraw a report from a group, remove the list from that group.
* **System** reports (AppMaker's own, in the *system* set) appear only for
  System logins working in the system set; a customer-set report never runs
  from the system side.

### Large reports

* The page shows only the first part of a big result; **PRINT** builds the
  whole report on the server.
* PDF and Excel files are capped at the report's own **Max Rows** if it has
  one, otherwise at the installation's print limit (`Exports:PdfMaxRows`,
  **5,000,000 rows** by default). Add selections to stay under the cap.
* A very large PDF is built in parts to bound server memory and downloads as
  a **ZIP of numbered PDF parts**.

### Sample reports

Every database ships with the two system sample reports under
**Reports ▸ System Reports** (System logins): **Main Catalog Listing** (every
main catalog with its fields, grouped by button group and catalog in menu
order; selections: display name, button group, catalog) and **Pick List Cross
Reference** (every pick list with the catalogs and fields that use it; a
pick list nobody uses shows "Not used by any catalog"; selections: a name
that matches the pick list or the catalog using it, and pick list). The Help
Desk sample adds two more. They show the tickets in the database, so they are empty until
you have added some:

* **Activity Detail Report** — who did what and when: every ticket activity, a
  page per company, grouped by contact and ticket, with hours and hours × rate
  totalled. Selections: user, client and activity dates. It is the example of a
  report that can grow very big.
* **Ticket Budget Report** — every closed ticket's budget by event (budget,
  actual, remaining, rate and rate × actual) as a small table per ticket, with
  the report's totals by event at the end. Selections: client and closed dates.

In both, a zero in a detail line is left blank, and totals show it. *Remaining* always
shows its zero: nothing left is an answer. Excel files keep every zero.

Use them as models for new reports; the Layout Guide explains them step by step.

### Licences for writing your own reports

The PDF files are made with **QuestPDF**, a product of another company. It is
free for individuals, for non-profit and open-source use, and for companies with
a yearly gross revenue below 1 million US dollars. A larger company whose
developers write or change reports with it needs to buy its own QuestPDF
licence. These are the terms of the version included here; read the current ones
at questpdf.com before you start. **ClosedXML**, which makes the Excel files, is
free for everyone (MIT licence).

### Setting up reports (administrators)

* **Report definitions live only in the database**, in the report tables of
  the user or system set (`whUserConfigReport` / `whZSystemConfigReport`
  and their `...Sql` statement tables), so editing one needs **no
  restart**. A report row names its page (`whModule`) and an optional
  **Max Rows** (`whMaxRows`): the most rows its PDF or Excel file gets, blank
  or 0 for the installation's print limit. Its statements are its SQL. It belongs to the type F List whose **list name**
  (`whExternalListName`) it shares, in the same set — that List is its menu
  entry and decides who may run it, so copying a List to another database
  keeps its reports working whatever number the List gets there. A report
  whose list name matches no type F List is hidden and logged on the server,
  and a report whose page is not in the report module says so when opened.
* **The report module's address** is one setting,
  `CustomReports:BaseUrl` in the AppMaker `appsettings.json` (default
  `http://localhost:5100`). The module must be running. It needs no shared
  secret: AppMaker signs and checks the report sign-in itself.
* **Setting up the report module's side.** In the report module's
  `appsettings.json`, `AppMaker:BaseUrl` is the address of AppMaker's API. If
  the address the browser uses for AppMaker differs from it, add that address to
  `AppMaker:AllowedBaseUrls`; any other address is ignored. `Reports:MaxRunningJobsPerUser`
  (default 1) limits how many reports one person can have running at once; AppMaker itself also allows each user one PDF, Excel or CSV pull at a time (`Exports:MaxConcurrentPerUser`).
* **Naming the report login page.** The report module's own `appsettings.json`
  has a `Branding` section like AppMaker's: `LoginName` is the heading shown on
  its Sign In page (and in "Invalid <name> user or password"), and `LoginHint` is
  the small line under it. Set both to your site's name.
* **Report links cannot be shared.** Opening a report from AppMaker signs the
  person in with a one-time link that works once, for about a minute. A copy of
  the report's address, or of the original link, shows the login box to whoever
  opens it, who must then sign in with their own AppMaker user name and
  password. A person who is signed in only sees reports their own groups may run.
* A report is only shown when its definition is **active** and the user can
  see its list.
* If a report fails to open, check that the report module is running and
  review its console output.

---

*End of manual.*
