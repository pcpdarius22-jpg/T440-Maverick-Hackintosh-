# Release notes — v1.2.2-HARDWARE-PROVEN

This is a **documentation/tooling-only** follow-up to v1.2.1. The entire `EFI/`
tree is byte-for-byte identical to the v1.2.1 EFI that passed the complete
hardware test on the documented T440. Existing v1.2.1 users do not need to
replace their internal EFI.

## Second-pass audit changes

- Added `T440-Mavericks-ACPI-Runtime-Check.command`, which checks for the `UIAC`
  and `RMD3` ACPI devices after boot. Their presence gives direct runtime
  evidence that `SSDT-T440-BASE.aml` loaded.
- Strengthened the verifier to preserve the intentional CodecCommander ALC292
  command types as well as their values. The first command is intentionally a
  hexadecimal string; CodecCommander 2.7.1 parses strings through
  `getIntegerValue`, so it is not a broken `OSData` entry.
- Documented that `UIAC` is retained provenance/compatibility data and is inert
  in this package without USBInjectAll; Mavericks does not need a 15-port map.
  `ESEL` is also retained byte-exactly from the working baseline; no
  package-local consumer was identified. Removing either would create a new EFI
  variant and therefore requires a new physical regression cycle.
- Corrected third-party licensing notes: IntelMausi is GPL-2.0; RehabMan
  IntelBacklight and VoodooPS2Controller carry the Apple Public Source License
  2.0 in their upstream repositories; OpenPartitionDxe carries
  BSD-2-Clause-Patent. HfsPlus.efi is now explicitly listed with its
  OcBinaryData provenance and its repository-wide license ambiguity.
- Clarified the two unrelated counts that both happen to be 48: the immutable
  manifest and the files preserved byte-for-byte from the v1.0.1 comparison.
- Clarified the package-file count: the older READY log had 79 files plus its
  manifest; the HARDWARE-PROVEN package added `START-HERE.md`.

No ACPI, kext, driver, OpenCore binary, `config.plist` or other EFI byte changed
in v1.2.2.

---

# Historical release notes — v1.2.1-HARDWARE-PROVEN

This release turns the physically proven v1.0.1 T440 build into a reproducible,
cleaned and fully hardware-tested package without preserving its accidental
ACPI namespace failure. The exact v1.2.1 EFI passed the full removable-USB test
on the documented T440 before being copied to its internal SSD.

## Proven-baseline preservation

Direct comparison with `T440-Mavericks-OpenCore-Proven-v1.0.1` confirms that 48
unaffected EFI files remain byte-identical, including:

- OpenCore 1.0.7 and `BOOTx64.efi`;
- all three UEFI drivers;
- every kext binary and plist;
- the nine standalone SSDTs;
- graphics, audio, Wi-Fi, USB and power-related non-ACPI configuration.

After normalizing the ACPI section and `ThirdPartyDrives`, the entire
`config.plist` is semantically identical to v1.0.1.

## ACPI correction

The proven v1.0.1 package loaded two incompatible implementations:
`SSDT-BATC.aml` provided the modular combined-battery path while the large
`SSDT-T440.aml` also defined BATC and many of the same helper objects. The old
table additionally contained another wake wrapper and incomplete/orphan
hotpatch assumptions.

The corrected set:

- removes the conflicting monolithic `SSDT-T440.aml`;
- adds `SSDT-T440-BASE.aml`, preserving only six complete top-level objects
  copied byte-for-byte from the old table: RMCF, UIAC, ESEL, EH01 scope, LPC
  scope and RMD3 scope;
- keeps `SSDT-BATC.aml` as the sole battery implementation;
- keeps `SSDT-LED.aml` as the sole wake wrapper;
- removes eleven orphan EC-query renames;
- retains only battery-event renames required by the surviving BATC path;
- narrows `_WAK -> ZWAK` to the one-argument method definition;
- restricts all retained byte patches to the firmware DSDT;
- includes the AML `MutexOp` prefix in every SyncLevel patch.

The six BASE objects are enforced by exact length and SHA-256, and the ordered
ACPI contract is fixed at ten tables and nineteen patches.

## TRIM

`Kernel/Quirks/ThirdPartyDrives=true` is the only non-ACPI functional change
from v1.0.1. There is no enabled hand-written kernel patch, and
`SetApfsTrimTimeout=-1` remains correct for the HFS+ Mavericks volume.

Physical confirmation on the v1.2.1 hardware test was:

```text
System Information -> SATA/SATA Express -> Kingston SSD -> TRIM Support: Yes
```

## v1.2.1 preparation and verification hardening

- Adds `PREPARE-MY-T440-EFI-MX.sh` as the normal entry point.
- Can read the four existing MacBookAir6,2 identity fields and itlwm Wi-Fi
  profile from a working EFI without modifying or displaying them.
- Falls back to locally generating an identity and securely prompting for the
  Wi-Fi password twice.
- Builds in a temporary directory and publishes `EFI-PERSONAL` only after the
  complete verifier passes.
- Requires Wi-Fi in a personal build for this laptop-ready profile.
- Proves that personal `config.plist` differs only in the four SMBIOS identity
  fields and itlwm differs only in the Wi-Fi credential values.
- Rejects accidental packaged personal data, symbolic links, malformed TRIM
  backup names, unlisted files and non-executable tools.
- Syntax-checks every `.sh` and `.command` file with its declared interpreter.
- Stops displaying generated serial/UUID values in terminal output.
- Adds a second hidden password entry on interactive Wi-Fi setup.

## USB safety retained

- The existing-USB installer refuses `/boot/efi` and requires a mounted FAT
  partition labelled `OC-EFI` on USB transport.
- Target identity is captured before confirmation and checked again immediately
  before writing.
- The source is re-verified before writes.
- Copy, activation and active bytes are all verified; the old USB EFI is
  preserved and activation failure rolls back.
- The destructive installer creator requires the exact documented ISO hash,
  an unmounted 8–64 GB whole USB, a typed destructive confirmation and a second
  device/ISO check immediately before partitioning.

## Hardware acceptance

On 4 September 2026, v1.2.1 passed the full checklist on the documented T440:
repeated cold boots; accelerated 1600×900 graphics; brightness; Intel 7260
Wi-Fi; Ethernet; battery/AC status; camera; keyboard, touchpad and both USB
ports; speakers, headphones and microphone; Apple-menu and lid sleep/wake;
sleep LED recovery; audio/microphone/Wi-Fi after wake; and **TRIM Support: Yes**.

Another laptop must still pass `docs/05-TEST-CHECKLIST.md` from USB before its
internal EFI is changed.
