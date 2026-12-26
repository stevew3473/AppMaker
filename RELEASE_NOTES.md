# Release notes

## 5.1.0.1420

- **Changed:** AppMaker makes its sign-in key (`whauth.key`) when it starts, no longer at the first sign-in. If it may not write in its `site` folder, the server's log says so.
- **Better instructions for a server:** [INSTALL_IIS.md](INSTALL_IIS.md) now covers a free certificate from Let's Encrypt, redirects from `http://` and from the bare domain, and a daily backup to another computer.
- **New installation:** follow [INSTALL_SINGLE_USER.md](INSTALL_SINGLE_USER.md) or [INSTALL_IIS.md](INSTALL_IIS.md).
- **Upgrading from 5.1.0.1410 or 5.1.0.1417:** the database needs no script. On a server, follow part 8 of [INSTALL_IIS.md](INSTALL_IIS.md) on this site: it is newer than the copy in the zip.
- **Coming from the Windows program?** Section 22 of the [manual](AppMaker_Web_Manual.md#22-differences-from-the-old-windows-program) lists what is different or missing in the web edition.

File: `AppMaker_5.1.0.1420.zip` (37.5 MB)

SHA-256: `7E453FC2D442B696DAB21D225B5319058EB3FF23D2ADE68C9381B9AC46CF7671`

To check your download, run this in PowerShell and compare the number:

```powershell
(Get-FileHash .\AppMaker_5.1.0.1420.zip).Hash
```

## 5.1.0.1417

- **Fixed (SQL Server):** in an edit screen that uses transaction processing, a
  refused save could leave part of itself behind when it was the first save in the
  screen, or the first after **Apply**. It is now undone completely. MS Access and
  MySQL did not have this problem.
- **New:** the terms of use (`LICENSE.md`) are in the zip.

## 5.1.0.1410

The first release of the web edition.
