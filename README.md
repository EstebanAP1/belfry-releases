# Husklo

[Español](README.es.md)

A terminal for Windows 11 made for running several Claude Code sessions at once: a sidebar groups
them by repo and says which one works, which one waits for you and why. It is also a plain
terminal for PowerShell and Git Bash. Free to use; the source is private, and this repository holds
its signed releases.

## Before you start

- **Windows 11, 64-bit Intel or AMD.** No administrator rights needed.
- **Claude Code**, if you want its sessions: in PowerShell, `irm https://claude.ai/install.ps1 | iex`,
  then run `claude` once and sign in.
- **Smart App Control off.** Husklo has no Windows publisher certificate, and
  [Smart App Control](https://support.microsoft.com/en-us/windows/smart-app-control-frequently-asked-questions-285ea03d-fa88-4d56-882e-6698afdb7003)
  blocks such programs with no exception for a single one. Look in Windows Security, App & browser
  control. Turning it off lowers the protection of the whole PC, and only recent Windows updates let
  you turn it on again without reinstalling Windows. If you prefer to keep it, Husklo will not run
  there.

Optional: [Git](https://git-scm.com/downloads/win) (branches, Changes and Git Bash),
[PowerShell 7](https://github.com/PowerShell/PowerShell/releases/latest) (take the `.msi`: with the
Microsoft Store's, Husklo cannot see everything a session runs) and [GitHub's `gh`](https://cli.github.com)
(issues and pull requests in Pending work).

## Install

1. Download [husklo-setup.exe](https://github.com/EstebanAP1/husklo-releases/releases/latest/download/husklo-setup.exe)
   and open it. If the browser holds it back, choose to keep it.
2. Windows says "Windows protected your PC", because Husklo has no publisher certificate: choose More
   info, Run anyway.
3. Choose Install.

It installs for your user only. Open **Husklo** from the Start menu.

**Without that warning, from PowerShell:** open it and paste it all:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $r = Invoke-RestMethod https://api.github.com/repos/EstebanAP1/husklo-releases/releases/latest
    $url = ($r.assets | Where-Object name -like 'husklo-*.zip').browser_download_url
    $zip = "$env:TEMP\husklo-$($r.tag_name)-windows-x64.zip"
    Invoke-WebRequest $url -OutFile $zip -UseBasicParsing
    $sha = -split [Text.Encoding]::ASCII.GetString((Invoke-WebRequest "$url.sha256" -UseBasicParsing).Content)
    if ((Get-FileHash $zip).Hash -ne $sha[0]) { throw 'The download is damaged: paste it again.' }
    Expand-Archive $zip $env:TEMP -Force
    powershell -ExecutionPolicy Bypass -File "$($zip -replace '\.zip$')\install.ps1"
}
```

It downloads the latest release, checks that it arrived whole and installs the same. Windows does not
warn because it only checks what a browser downloads, not because this way is safer.

## First steps

| To | Press |
|---|---|
| Open a session in one of your repos | Ctrl+Shift+T |
| The same with a branch and files of its own (a git worktree) | Alt+Enter there |
| Find a session, a repo or an action | Ctrl+Shift+P |
| Go to the next session that waits for you | Ctrl+Shift+J |
| See what a session changed in its repo | Ctrl+Shift+G |
| Find a file of the repo, see it and edit it | Ctrl+Shift+E |
| Open a file a session names, at its line | Ctrl+click its path |
| See what it runs, its context and cost | Ctrl+Shift+O |
| Put two sessions side by side | Ctrl+Shift+D |
| Change the settings | Ctrl+, |
| See everything Husklo does | F1 |

The first time in a folder, Claude asks whether you trust it: answer in its tab.

**Your folders.** Husklo starts in your user folder and lists the repos it finds there. To say where yours
are, press Ctrl+Shift+T and choose "Look for repos in another folder…". Settings (Ctrl+,), Folders has all of
them: where new tabs start, where the `control` session opens, and every folder with repos.

## Good to know

- **It opens when you sign in to Windows.** To stop that: Ctrl+, , Open Windows Settings, Husklo.
- **Closing the window does not end your sessions.** They go on, and the icon by the clock brings
  the window back. To end them, choose Quit Husklo in that icon's menu.
- **Your Claude sessions can be used from your phone.** Husklo starts each one with Claude Code's
  [Remote Control](https://code.claude.com/docs/en/remote-control), and opens one called `control` at
  every start, unless one is already open in its folder. They appear in your Claude app: whoever gets
  into your Claude account can run commands on this PC through them, and what is said in them passes
  through Anthropic. To turn it off, open Settings (Ctrl+,), Claude, and switch Remote Control off (one switch per account): the sessions you open from then on do not have
  it, and those open keep it until you close them. Claude Code has a setting of its own for it, which
  Husklo does not change.
- **You can use more than one Claude account.** Settings (Ctrl+,), Claude, "Add an account…": give it a name and
  sign in in the browser (with the other account: sign out of the first there, or use a private window). Then the arrow
  beside New session opens Claude with either. Each has its own limits and its own Remote Control switch, off until you
  turn it on. Taking one off the list leaves its folder, `.claude-<name>` in your user folder, with its sign-in: delete it
  if you do not want them.
- **Claude's plugins are in Settings** (Ctrl+,), Plugins: which you have, in which repos each is on, what it adds to every
  session and what it runs. Its options are there too, but a password or key is typed in Claude. A session already open keeps what it had until you type `/reload-plugins` in it.
- **It updates itself.** A button appears at the foot of the sidebar when there is a new release; it is
  installed only if Husklo's release key signed it. It says before it restarts a session.
  If the new version does not start, the one before comes back with your tabs.
- **Anonymous telemetry.** Crash locations, which features are used and the Windows build, with a random
  number for this installation, go to Sentry (an error reporting service); never what you type or see,
  paths, titles or repo names. The first start says so and lets you turn it off, and
  so does Ctrl+, , Privacy and about.
- **With NVIDIA's overlay on,** a firewall may show `husklo.exe` connecting to `ocsp.digicert.com`. It is NVIDIA's
  capture library, which the graphics driver loads inside `husklo.exe`, checking a certificate. That request carries
  nothing of what you type or see.

## If something fails

- **You had belfry:** it is this same program, called Husklo since version 0.0.29. Press its Update button, or
  install Husklo over it: your settings and history come along. If your taskbar icon still says belfry, unpin it and pin Husklo.
- **"Windows protected your PC":** choose More info, Run anyway, only for the file you downloaded from
  this page.
- **"Smart App Control blocked this app":** see Before you start.
- **`claude` is not recognized:** close and open PowerShell after installing Claude Code, then quit
  Husklo (the icon by the clock) and open it again.
- **Your repos are not in the list:** open Settings (Ctrl+,), Folders, and choose "Add a folder…".

## Uninstall

Choose Quit Husklo in the icon by the clock, then Windows Settings, Apps, Installed apps, Husklo,
Uninstall. Its settings and history stay in `%LOCALAPPDATA%\husklo`: delete that folder too if you do
not want them. Claude Code and its conversations stay as they are.

## What a release has

`husklo-setup.exe`, to install it, with no signature. For Husklo's updater, `husklo-vX.Y.Z-windows-x64.zip`, its `.sha256`,
and a `.sig`: an ECDSA P-256 signature of the zip's SHA-256 by Husklo's release key, which the updater
checks against the public key built into it. The `belfry-…` zip is the same one, for updating from the old name.
