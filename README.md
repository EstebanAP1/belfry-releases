# belfry releases

Signed Windows builds of belfry, a terminal emulator. The source is private; this repository
only holds releases.

Each release has `belfry-vX.Y.Z-windows-x64.zip`, its `.sha256`, and a `.sig`: an ECDSA P-256
signature of the zip's SHA-256 by belfry's release key. belfry's updater (`belfry-update.exe`)
installs a release only when that signature checks against the public key built into it.

To install by hand: unzip, then run `powershell -ExecutionPolicy Bypass -File install.ps1` from
the folder (it installs to `%LOCALAPPDATA%\Programs\belfry` with a Start menu shortcut). After
that, belfry offers each new release itself.
