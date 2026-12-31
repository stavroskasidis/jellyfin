# Patched Emby.Naming.dll

`external-subtitle-language.patch` is upstream pull request
[jellyfin/jellyfin#18615](https://github.com/jellyfin/jellyfin/pull/18615). It stops external Greek
subtitles from being stored as "Greek, Modern (1453-)" instead of `ell`.

The **Build patched Emby.Naming.dll** workflow applies it to one upstream release, runs the naming
tests and uploads the DLL. It stops if the release already has the fix. A Jellyfin update overwrites
the DLL, so run the workflow again for each new release until that happens.

Upstream has since fixed the same bug in a different way in
[jellyfin/jellyfin#18072](https://github.com/jellyfin/jellyfin/pull/18072). It is on the 12.x release
branch, but v12.0 to v12.4 were tagged before it was added. The workflow recognises both fixes.

## Build

1. On GitHub, open **Actions**, choose **Build patched Emby.Naming.dll**, then **Run workflow**.
2. Enter the tag of the version the server is running, for example `v10.11.11`.
3. Download the artifact from the finished run and extract `Emby.Naming.dll`.

## Install on Windows

The DLL must come from exactly the version the server is running. These commands assume the default
service name and install folder, and that the DLL is in Downloads. Run them in PowerShell as
administrator, and change the first three lines if needed.

```powershell
$version = '10.11.11'
$server  = 'C:\Program Files\Jellyfin\Server'
$new     = "$env:USERPROFILE\Downloads\Emby.Naming.dll"

# The two versions must match. Stop here if they don't.
(Get-Item "$server\Emby.Naming.dll").VersionInfo.FileVersion
(Get-Item $new).VersionInfo.FileVersion

# Compare this with the SHA-256 in the workflow run's summary.
(Get-FileHash $new).Hash

Stop-Service JellyfinServer
Copy-Item "$server\Emby.Naming.dll" "$server\Emby.Naming.dll.$version.bak"
Copy-Item $new "$server\Emby.Naming.dll" -Force
Unblock-File "$server\Emby.Naming.dll"
Start-Service JellyfinServer
```

If Jellyfin runs from the tray app instead of as a service, exit it from the tray before copying and
start it again afterwards.

Subtitles that were already scanned keep the old label until their metadata is refreshed. Use
**Refresh metadata** with **Search for missing metadata** on the library.

## Undo

```powershell
Stop-Service JellyfinServer
Copy-Item "$server\Emby.Naming.dll.$version.bak" "$server\Emby.Naming.dll" -Force
Start-Service JellyfinServer
```

Don't restore a backup from a different version. After an update, the installer has already put the
official DLL back.
