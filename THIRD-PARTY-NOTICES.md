# Third-party components, licenses and provenance

This project combines third-party bootloader, driver and ACPI work. It does not
claim ownership of those components. Each remains under its upstream terms.
This file is a provenance aid, **not legal advice**. Before publishing or
mirroring the archive, verify the exact upstream license and source-availability
requirements yourself.

| Component / bundled file | Version | License / status | Upstream |
|---|---:|---|---|
| OpenCorePkg (`OpenCore.efi`, `BOOTx64.efi`, `OpenRuntime.efi`, `ocvalidate.linux`, `macserial.linux`) | 1.0.7 RELEASE | BSD-3-Clause | <https://github.com/acidanthera/OpenCorePkg> |
| OpenPartitionDxe.efi | OpenCorePkg 1.0.7 | BSD-2-Clause-Patent code in OpenCorePkg | <https://github.com/acidanthera/OpenCorePkg/tree/master/Platform/OpenPartitionDxe> |
| HfsPlus.efi | OcBinaryData | **No repository-wide license declared by OcBinaryData; redistribution status not asserted here** | <https://github.com/acidanthera/OcBinaryData/tree/master/Drivers> |
| Lilu | 1.7.2 | BSD-3-Clause | <https://github.com/acidanthera/Lilu> |
| VirtualSMC | 1.3.7 | BSD-3-Clause | <https://github.com/acidanthera/VirtualSMC> |
| SMCBatteryManager | 1.3.7 | VirtualSMC project / BSD-3-Clause | <https://github.com/acidanthera/VirtualSMC> |
| SMCProcessor | 1.3.7 | VirtualSMC project / BSD-3-Clause | <https://github.com/acidanthera/VirtualSMC> |
| WhateverGreen | 1.7.0 | BSD-3-Clause | <https://github.com/acidanthera/WhateverGreen> |
| AppleALC | 1.9.7 | BSD-3-Clause upstream project | <https://github.com/acidanthera/AppleALC> |
| IntelMausi | 1.0.8 | GPL-2.0 | <https://github.com/acidanthera/IntelMausi> |
| itlwm | 1.2.0 | GPL-2.0 | <https://github.com/OpenIntelWireless/itlwm> |
| IntelBacklight | 1.0.11 | upstream repository carries APSL 2.0 | <https://github.com/RehabMan/OS-X-Intel-Backlight> |
| CodecCommander | 2.7.1 | GPL-2.0 | <https://github.com/RehabMan/EAPD-Codec-Commander> / <https://github.com/Sniki/EAPD-Codec-Commander> |
| VoodooPS2Controller | 1.8.25f | upstream repository carries APSL 2.0 | <https://github.com/RehabMan/OS-X-Voodoo-PS2-Controller> |

A GPL-2.0 license copy is included as [`LICENSES/GPL-2.0.txt`](LICENSES/GPL-2.0.txt).
The package also includes concise upstream-license references in
[`LICENSES/UPSTREAM-LICENSES.md`](LICENSES/UPSTREAM-LICENSES.md). Those links do
not replace any source-code availability obligation that applies when a GPL
binary is redistributed.

The Acidanthera BSD-3-Clause text used by OpenCorePkg is reproduced in
[`LICENSES/OpenCorePkg-BSD-3-Clause.txt`](LICENSES/OpenCorePkg-BSD-3-Clause.txt).
`OpenPartitionDxe` contains files marked `BSD-2-Clause-Patent`; a reference to
the SPDX license text and the relevant OpenCorePkg path is included in the
upstream-license notes.

### HfsPlus.efi caveat

`HfsPlus.efi` is distributed by Acidanthera's `OcBinaryData` repository, but
that repository's root does not publish a repository-wide license file. The EFI
here retains the exact HfsPlus binary that was physically proven on the T440;
replacing it with another filesystem driver would change the tested boot path.
For personal use this package preserves the known-working binary. Anyone who
intends to publish, mirror or commercially redistribute the archive should
independently establish permission for that binary or use a clearly licensed
alternative and repeat the complete hardware test.

ACPI and T440 implementation research also benefited from:

- Sniki's ThinkPad T440/T440s-era work
- MultimediaLucario's Lenovo ThinkPad xx40 projects
- the Dortania OpenCore Install Guide
- the wider InsanelyMac, OSXLatitude and Hackintosh communities

No Apple operating-system installer is included.

The repository's original documentation and helper scripts are covered by the
top-level [MIT license](LICENSE). That license does not replace or override any
license, copyright notice or redistribution condition belonging to a bundled
third-party component.
