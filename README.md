# Cascade releases

Installers for Cascade, a deduplicating, encrypted backup for Windows, and the update feed that
installed copies read. This repository holds releases only; there is no source here.

To install, download `Cascade-<version>-x64.msi` from the newest release and run it (it needs an
administrator, as it installs the Cascade Backup service). Once installed, Cascade checks for new
versions itself and installs them in place (Settings → Updates).

Each release's `latest.json` is signed with Cascade's release key, and installed copies refuse any
update that isn't. The installer itself isn't code-signed, so the first time Windows may say
"Windows protected your PC": choose More info → Run anyway.
