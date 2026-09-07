# Start here — complete beginner guide

This guide takes you from the downloaded ZIP to a tested Mavericks installation
that starts without the USB. Read each numbered section before running its
commands. If a command reports an error, stop instead of guessing.

## 1. Check that the laptop matches

This release was tested on a non-touch ThinkPad T440 with an i5-4300U, Intel HD
4400, 1600×900 screen, Intel I218-LM Ethernet, Intel Wireless-AC 7260 and
ALC292/ALC3232 audio. It is only for Mavericks 10.9.5 build 13F34.

If the model, screen, Wi-Fi card or macOS version is different, treat this EFI
as incompatible until it is separately reviewed and tested.

## 2. Keep these things safe

- Back up important files before partitioning or installing an operating system.
- Keep one MX Linux live USB available for preparation and recovery.
- Never erase a disk merely because an example calls it `/dev/sdX`.
- Keep the final working OpenCore USB unchanged as the rescue USB.
- Never share `EFI-PERSONAL`; it contains a Wi-Fi password and private identity.

## 3. Set the BIOS

Press **F1** during power-on and apply the table in
[`docs/01-BIOS.md`](docs/01-BIOS.md). The essentials are AHCI, UEFI Only, CSM
disabled, Secure Boot disabled and USB Boot enabled. Also enable the camera,
microphone, wireless LAN, Ethernet, USB, TrackPoint and TrackPad if you want to
use them.

## 4. Create your private EFI on MX Linux

Extract this ZIP into `Downloads`, open a terminal and run:

```bash
cd ~/Downloads/T440-Mavericks-OpenCore-v1.2.2-HARDWARE-PROVEN
chmod +x Tools/*.sh Tools/*.command Tools/bin/*
```

If this laptop already has a working personalized EFI mounted at
`/boot/efi/EFI`, reuse only its identity and Wi-Fi settings:

```bash
sudo ./Tools/PREPARE-MY-T440-EFI-MX.sh --reuse /boot/efi/EFI
```

If there is no previous working EFI, run:

```bash
./Tools/PREPARE-MY-T440-EFI-MX.sh
```

The script verifies the public package, creates a unique MacBookAir6,2 identity
when needed, asks for Wi-Fi locally and finally creates `EFI-PERSONAL`. It never
changes the reuse source.

Do not copy the public `EFI` folder to a boot disk. Copy only the generated
`EFI-PERSONAL` folder or the USB EFI made from it.

## 5. Put the personal EFI on a test USB

### If a Mavericks installer USB already exists

In MX, mount its small FAT partition named `OC-EFI`. Check the devices again:

```bash
lsblk -o NAME,PATH,SIZE,FSTYPE,LABEL,MODEL,SERIAL,TRAN,MOUNTPOINTS
```

When the intended removable USB is definitely mounted at
`/media/$USER/OC-EFI`, run:

```bash
sudo ./Tools/INSTALL-EFI-TO-USB-MX.sh \
  /media/$USER/OC-EFI ./EFI-PERSONAL
```

The tool refuses the internal EFI, non-USB devices and unexpected partitions.
It verifies the copy and preserves the previous USB EFI as a backup.

### If no Mavericks installer USB exists

Read [`docs/02-INSTALLER-USB.md`](docs/02-INSTALLER-USB.md). The included
creator is destructive and accepts only the exact tested Mavericks ISO. It must
receive the whole removable USB disk after you identify it with `lsblk`.

## 6. Install Mavericks

1. Shut down, insert the installer USB and start the T440 while pressing **F12**.
2. Select the UEFI USB entry, then `OS X Base System` in OpenCore.
3. Follow [`docs/03-INSTALL-MAVERICKS.md`](docs/03-INSTALL-MAVERICKS.md).
4. At each installer reboot, use F12 to start OpenCore from the USB again.
5. When installation finishes, select `Macintosh HD` in OpenCore.

Do not copy OpenCore internally yet.

## 7. Prove the USB EFI

Use [`docs/05-TEST-CHECKLIST.md`](docs/05-TEST-CHECKLIST.md). At minimum require:

- two cold boots;
- accelerated 1600×900 graphics and brightness control;
- keyboard, touchpad, camera and both USB ports;
- Wi-Fi, Ethernet, speakers, headphones and microphone;
- correct battery and charger information;
- two Apple-menu sleep/wake cycles and one lid sleep/wake cycle;
- sound, microphone and Wi-Fi still working after wake;
- `System Information → SATA/SATA Express → Kingston SSD → TRIM Support: Yes`.

The development T440 passed this complete list. Your own USB must also pass it
before you change the internal EFI.

Also run the included direct ACPI namespace check in Mavericks:

```bash
cd ~/Downloads/T440-Mavericks-OpenCore-v1.2.2-HARDWARE-PROVEN
./Tools/T440-Mavericks-ACPI-Runtime-Check.command
```

It should finish with `ACPI BASE PASS`. This checks for two ACPI devices that
come from `SSDT-T440-BASE.aml`, so it is a more direct load check than merely
observing that the brightness slider works. If it fails, keep booting from the
USB and do not copy that EFI internally until the mismatch is investigated.

## 8. Copy the proven EFI to the internal SSD

Follow [`docs/04-INTERNAL-EFI.md`](docs/04-INTERNAL-EFI.md). It contains:

- the simple Mavericks Terminal method using `diskutil mount`/`unmount`;
- an MX Linux method that preserves other operating-system boot folders;
- backup, comparison and recovery steps.

Copy the exact EFI from the USB that passed testing—not the public template and
not an older EFI.

## 9. Final confirmation

1. Shut down completely.
2. Remove the Mavericks/OpenCore USB.
3. Start the laptop normally.
4. Confirm Wi-Fi and sound.
5. Perform one sleep/wake cycle.
6. Confirm TRIM still says `Yes`.

If all six succeed, the internal installation is finished. Store the proven USB
somewhere safe and do not experiment on it.

## 10. If it does not boot without the USB

Do not reinstall Mavericks and do not erase the internal EFI.

1. Reconnect the proven USB.
2. Press F12 and start OpenCore from the USB.
3. Boot Mavericks or MX Linux.
4. Follow the recovery section in
   [`docs/04-INTERNAL-EFI.md`](docs/04-INTERNAL-EFI.md).

Most internal-copy failures are simply a wrong EFI partition, an extra nested
`EFI/EFI` folder or an incomplete copy. The tested USB remains the way back.

## Expected limitations

- Brightness works from the system slider; brightness hotkeys do not.
- Bluetooth, AirDrop and Handoff are unsupported.
- Intel Wi-Fi appears Ethernet-like because Mavericks uses plain itlwm.
- The SD-card reader was not tested.
- A `Service Battery` warning describes battery wear, not an EFI failure.
