# belfry

[Español](README.es.md)

A terminal for Windows 11 made for running several Claude Code sessions at once: a sidebar groups
them by repo and says which one works, which one waits for you and why. It is also a plain
terminal for PowerShell and Git Bash. Free to use; the source is private, and this repository holds
its signed releases.

## Before you start

- **Windows 11, 64-bit Intel or AMD.** No administrator rights needed.
- **Claude Code**, if you want its sessions: in PowerShell, `irm https://claude.ai/install.ps1 | iex`,
  then run `claude` once and sign in.
- **Smart App Control off.** belfry has no Windows publisher certificate, and
  [Smart App Control](https://support.microsoft.com/en-us/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003)
  blocks such programs with no exception for a single one. Look in Windows Security, App & browser
  control. Turning it off lowers the protection of the whole PC, and only recent Windows updates let
  you turn it on again without reinstalling Windows. If you prefer to keep it, belfry will not run
  there.

Optional: [Git](https://git-scm.com/downloads/win) (branches, Changes and Git Bash),
[PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest) (take the `.msi`: with the
Microsoft Store's, belfry cannot see everything a session runs) and [GitHub's `gh`](https://cli.github.com)
(issues and pull requests in Pending work).

## Install

Open PowerShell, change `$HOME` to the folder that holds your repos, and paste it all:

```powershell
& {
    $repos = "$HOME"   # for example "C:\code"

    $ErrorActionPreference = 'Stop'
    $r = Invoke-RestMethod https://api.github.com/repos/EstebanAP1/belfry-releases/releases/latest
    $url = ($r.assets | Where-Object name -like '*.zip').browser_download_url
    $zip = "$env:TEMP\belfry-$($r.tag_name)-windows-x64.zip"
    Invoke-WebRequest $url -OutFile $zip -UseBasicParsing
    $sha = -split [Text.Encoding]::ASCII.GetString((Invoke-WebRequest "$url.sha256" -UseBasicParsing).Content)
    if ((Get-FileHash $zip).Hash -ne $sha[0]) { throw 'The download is damaged: paste it again.' }
    Expand-Archive $zip $env:TEMP -Force
    powershell -ExecutionPolicy Bypass -File "$($zip -replace '\.zip$')\install.ps1" -StartIn ($repos -replace '(?<=[^:])\\$')
}
```

It downloads the latest release, checks that it arrived whole and installs it for your user only.
Open **belfry** from the Start menu.

**By hand:** download the `.zip` from the [latest release](https://github.com/EstebanAP1/belfry-releases/releases/latest).
Right-click it, Properties, tick **Unblock**, OK. Unzip it, open a terminal in that folder and run
`powershell -ExecutionPolicy Bypass -File install.ps1 -StartIn "C:\code"`.

## First steps

| To | Press |
|---|---|
| Open a session in one of your repos | Ctrl+Shift+T |
| Find a session, a repo or an action | Ctrl+Shift+P |
| Go to the next session that waits for you | Ctrl+Shift+J |
| See what a session changed in its repo | Ctrl+Shift+G |
| See what it runs, its context and cost | Ctrl+Shift+O |
| Put two sessions side by side | Ctrl+Shift+D |
| See everything belfry does | F1 |

The first time in a folder, Claude asks whether you trust it: answer in its tab.

## Good to know

- **It opens when you sign in to Windows.** To stop that: Windows Settings, Apps, Startup, belfry.
- **Closing the window does not end your sessions.** They go on, and the icon by the clock brings
  the window back. To end them, choose Quit belfry in that icon's menu.
- **Your Claude sessions can be used from your phone.** belfry starts each one with Claude Code's
  [Remote Control](https://code.claude.com/docs/en/remote-control), and opens one called `control` at
  every start. They appear in your Claude app: whoever gets into your Claude account can run commands
  on this PC through them, and what is said in them passes through Anthropic. To turn it off, press
  Ctrl+Shift+P, choose Open the settings file, put `"remote_control": false` and save; then choose
  Quit belfry in the icon by the clock and open it again (closing the window is not enough). Claude
  Code has a setting of its own for it, which belfry does not change.
- **It updates itself.** A button appears at the foot of the sidebar when there is a new release; it is
  installed only if belfry's release key signed it. It says before it restarts a session.
- **Anonymous telemetry.** Crash locations, which features are used and the Windows build, with a random
  number for this installation, go to Sentry (an error reporting service); never what you type or see,
  paths, titles or repo names. The first start says so and lets you turn it off, and
  Ctrl+Shift+P, Turn off anonymous telemetry, does too.

## If something fails

- **"Windows protected your PC":** choose More info, Run anyway, only for the file you downloaded from
  this page. It shows when the `.zip` was not unblocked.
- **"Smart App Control blocked this app":** see Before you start.
- **`claude` is not recognized:** close and open PowerShell after installing Claude Code, then quit
  belfry (the icon by the clock) and open it again.
- **Your repos are not in the list:** run the installer again with their folder in `-StartIn`.

## Uninstall

Choose Quit belfry in the icon by the clock, then in PowerShell:

```powershell
Remove-Item -Recurse "$env:LOCALAPPDATA\Programs\belfry"
Remove-Item "$([Environment]::GetFolderPath('Programs'))\belfry.lnk"
Remove-Item "$([Environment]::GetFolderPath('Startup'))\belfry.lnk"
Remove-Item -Recurse HKCU:\Software\Classes\AppUserModelId\belfry.terminal
Remove-Item -Recurse "$env:LOCALAPPDATA\belfry"   # its settings and history; skip it to keep them
```

Claude Code and its conversations stay as they are.

## What a release has

`belfry-vX.Y.Z-windows-x64.zip`, its `.sha256`, and a `.sig`: an ECDSA P-256 signature of the zip's
SHA-256 by belfry's release key, which belfry's updater checks against the public key built into it.
