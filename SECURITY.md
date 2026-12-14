# Security

## Reporting a problem

If you think you've found a security issue in Prysm, please report it privately using **[Report a vulnerability](https://github.com/Wunaaa00/Prysm/security/advisories/new)** rather than opening a public issue. Include what you found, how to reproduce it and which version of Prysm you're using. You'll get a reply as soon as possible, and a fix will be released before details are made public.

## Supported versions

Security fixes go into the latest release. Please keep Prysm up to date by installing new versions from the [Releases](https://github.com/Wunaaa00/Prysm/releases) page.

## Checking your download

Only download Prysm from this repository's Releases page. Each release lists the SHA-256 checksum of every file in `SHA256SUMS.txt`. To check a download, run this in PowerShell and compare the result:

```powershell
Get-FileHash .\PrysmSetup-1.0.2.exe -Algorithm SHA256
```

## What Prysm can access

Prysm runs as your normal user account and never asks for administrator rights. It changes only per-user settings: it hides the taskbar while running, adds a startup entry if you want one, and optionally becomes the default for opening folders. It undoes all of these when you uninstall it. Apart from the town name you enter for the weather, which goes to Open-Meteo, it sends nothing over the internet. It also checks GitHub's public releases twice a day for a newer version (you can turn this off in Prysm settings). An update installs only when you click, and only after the downloaded installer matches the SHA-256 checksum published with the release.
