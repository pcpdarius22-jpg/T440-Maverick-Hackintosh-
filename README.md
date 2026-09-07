# ThinkPad T440 — OS X Mavericks 10.9.5 OpenCore EFI

Final hardware-proven OpenCore package for the documented non-touch Lenovo
ThinkPad T440.

> **Release:** v1.2.2-HARDWARE-PROVEN  
> **OpenCore:** 1.0.7 RELEASE  
> **macOS:** OS X Mavericks 10.9.5, build 13F34  
> **SMBIOS:** MacBookAir6,2  
> **Status:** complete test checklist passed on the real laptop

**New user? Open [`START-HERE.md`](START-HERE.md).** It gives the shortest safe
route from this ZIP to a working USB and then to the internal SSD.

> **Important:** v1.2.2 does **not** change any file inside `EFI/`. The EFI
> payload is byte-for-byte identical to the v1.2.1 build that passed the real
> T440 hardware test. v1.2.2 only improves diagnostics, documentation and
> third-party licensing notes. If v1.2.1 is already installed and working,
> there is nothing to reinstall.

## Exact tested laptop

| Part | Tested hardware |
|---|---|
| Model | Lenovo ThinkPad T440, non-touch |
| CPU | Intel Core i5-4300U (Haswell) |
| Graphics/display | Intel HD 4400, 1600×900 |
| RAM | 12 GB DDR3L |
| SSD | Kingston A400 480 GB SATA |
| Ethernet | Intel I218-LM |
| Wi-Fi | Intel Wireless-AC 7260 (`8086:08B1`) |
| Audio | Realtek ALC292/ALC3232 family |

Do not assume this is compatible with a T440p, T440s, touch-screen or NVIDIA
variant, a different Wi-Fi card, or a different macOS version.

## Confirmed working EFI payload

- repeated cold boots from the removable USB, followed by installation of that
  exact tested EFI on the internal SSD;
- accelerated HD 4400 graphics at 1600×900;
- brightness control;
- speakers, headphones and internal microphone;
- audio and microphone after wake;
- Intel 7260 Wi-Fi and Intel I218-LM Ethernet;
- camera, keyboard, touchpad and both USB ports;
- battery percentage and charger state;
- Apple-menu sleep, lid sleep and correct wake/LED behaviour;
- Kingston SSD **TRIM Support: Yes**.

Known limits: brightness hotkeys are not implemented, Bluetooth/AirDrop/Handoff
are unsupported, and the SD-card reader was not tested. The battery warning
`Service Battery` seen on the development laptop came from 51% physical battery
health and was not an EFI fault.

## Why the public EFI is not already personalized

The included `EFI` is the verified public template. It deliberately contains
blank Wi-Fi credentials and placeholder SMBIOS values. Run the preparation
command in `START-HERE.md`; it creates `EFI-PERSONAL`, the actual bootable copy
for one laptop.

Never share `EFI-PERSONAL`. Old itlwm stores the Wi-Fi password as plain text,
and the folder also contains the laptop's private serial identity.

## What was fixed compared with the old proven EFI

The original working build accidentally loaded overlapping battery and wake
ACPI implementations. This release:

- replaces the conflicting monolithic `SSDT-T440.aml` with the audited
  `SSDT-T440-BASE.aml`;
- keeps `SSDT-BATC.aml` as the only battery implementation;
- keeps `SSDT-LED.aml` as the only wake wrapper;
- removes orphan ACPI method renames;
- uses 19 exact DSDT-scoped patches;
- enables TRIM with OpenCore's `ThirdPartyDrives=true` quirk.

The 48 *unaffected-from-v1.0.1* EFI files remain byte-identical to the original
hardware-proven build. This is a provenance count; it is separate from the
48-file immutable manifest used by the package verifier. The detailed reasoning is in
[`docs/08-AUDIT-REPORT.md`](docs/08-AUDIT-REPORT.md).

## Documentation

1. [`START-HERE.md`](START-HERE.md) — complete beginner route
2. [`docs/01-BIOS.md`](docs/01-BIOS.md) — BIOS settings
3. [`docs/02-INSTALLER-USB.md`](docs/02-INSTALLER-USB.md) — USB preparation
4. [`docs/03-INSTALL-MAVERICKS.md`](docs/03-INSTALL-MAVERICKS.md) — OS installation
5. [`docs/05-TEST-CHECKLIST.md`](docs/05-TEST-CHECKLIST.md) — hardware tests
6. [`docs/04-INTERNAL-EFI.md`](docs/04-INTERNAL-EFI.md) — internal EFI installation
7. [`docs/06-TROUBLESHOOTING.md`](docs/06-TROUBLESHOOTING.md) — recovery
8. [`docs/07-TECHNICAL-NOTES.md`](docs/07-TECHNICAL-NOTES.md) — exact configuration
9. [`docs/08-AUDIT-REPORT.md`](docs/08-AUDIT-REPORT.md) — ACPI audit

## Verification

On MX Linux, from the extracted package:

```bash
chmod +x Tools/*.sh Tools/*.command Tools/bin/*
./Tools/VERIFY-PACKAGE-MX.sh
```

The verifier checks the complete file set and hashes, every plist, all ten AML
tables, the exact ACPI patches, kext versions/order and Darwin 13 limits,
graphics/audio/TRIM settings, executable permissions and OpenCore's own
`ocvalidate` result.

## Legal note

No macOS installer or Apple operating-system files are included. Obtain macOS
through a source you are authorized to use and review Apple's license. This
project is provided for educational and archival experimentation without
warranty. See [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) before
redistributing the included third-party binaries.
