# Security and privacy

## Mavericks is obsolete

OS X Mavericks no longer receives operating-system or browser security fixes.
Use it as an offline/limited-network legacy workstation. Do not use it for
banking, primary email, password management, purchases or other sensitive
accounts. Download legacy software on a supported computer, scan it, verify
hashes when available, and transfer it locally.

## Wi-Fi password storage

Plain itlwm 1.2.0 stores the configured SSID and password in:

```text
EFI-PERSONAL/OC/Kexts/itlwm.kext/Contents/Info.plist
```

That is why the public `EFI` ships with empty values and `.gitignore` excludes
`EFI-PERSONAL`. Keep configured USB drives private. Never attach a configured
EFI to a public issue without deleting those values first.

The configuration helper reads the password without terminal echo and sends it
to its plist editor over standard input. It is not placed in command-line
arguments or exported environment variables.

## SMBIOS identifiers

Each installation must generate its own serial, MLB, UUID and ROM. Do not use
identifiers copied from a real Mac and do not publish personalized identifiers.
The included generator uses OpenCore's `macserial` and writes only to
`EFI-PERSONAL`.

## Before reporting a bug

The wake diagnostic gathers system, power, IORegistry and kernel-log data. Read
the generated text files before sharing them and remove anything you consider
private. The tool does not collect Wi-Fi passwords or modify the system.
