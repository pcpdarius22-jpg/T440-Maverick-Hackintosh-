# Testing changes and reporting problems

This repository preserves the hardware-tested v1.0.1 T440 core inside the
statically audited and hardware-proven v1.2.1 ACPI-cleanup release. Any future
change is not considered a fix merely because `ocvalidate` accepts it or
Mavericks reaches the desktop. It must pass the physical checklist in
[`docs/05-TEST-CHECKLIST.md`](docs/05-TEST-CHECKLIST.md).

## Before opening a report

1. Confirm the laptop matches the hardware table in the README.
2. Start from an untouched release and run
   `./Tools/PREPARE-MY-T440-EFI-MX.sh` (or its `--reuse` mode).
3. Require the preparation tool's final `EFI PASS` before installation.
4. Reproduce the fault from the removable USB, not an unverified internal EFI.
5. For sleep/audio faults, run `Tools/T440-Mavericks-Wake-Diagnostic.command`.
6. Review the diagnostic files before sharing them.

## Include these details

- exact T440 model, CPU, panel resolution, Wi-Fi PCI ID and BIOS version;
- Mavericks version/build from `sw_vers`;
- whether the fault exists after a cold boot, Apple-menu sleep, lid sleep, or all;
- exact steps and expected/observed result;
- the output of `VERIFY-EFI-MX.sh`;
- one read-only wake diagnostic ZIP when sleep or audio is involved.

Never attach `EFI-PERSONAL` publicly. It contains unique SMBIOS identifiers and
may contain a Wi-Fi password in plain text.

## Change discipline

- Keep the known-good USB unchanged.
- Put each experiment on a separate copy.
- Change one variable at a time.
- Record before/after hashes and a physical pass/fail result.
- Do not mix SSDTs or kexts from a T440p, T440s, another macOS release, or an
  unexplained EFI bundle.

The repository's original documentation and helper scripts use the MIT license
in [`LICENSE`](LICENSE). Bundled third-party components keep their own upstream
licenses; see [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).
## v1.2.2 EFI freeze

The `EFI/` directory in v1.2.2 is intentionally byte-identical to the
hardware-proven v1.2.1 payload. Documentation/tooling changes do not authorize
EFI cleanup. Any future EFI-byte change requires a new removable-USB regression
run using `docs/05-TEST-CHECKLIST.md`.

Before publishing or mirroring, also read `THIRD-PARTY-NOTICES.md`, especially
the unresolved repository-wide licensing status documented for `HfsPlus.efi`.

