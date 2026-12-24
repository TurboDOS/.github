# Welcome to TurboDOS

TurboDOS is a networked, multi-user operating system for Z80 and 8086
computers that runs CP/M programs. Software 2000, Inc. released it in the
1980s. We recover, maintain and extend it here, with sources, manuals and
drivers for old and new hardware.

## New: TurboDOS 1.44 (December 25, 2026)

The first release since 1.43 of 1986, a Christmas present for TurboDOS users.
It is built from source, has no serial numbers, and DATE and DIR show the right
year after 1999.

- **[Z80 disk for the SIMH simulator](https://github.com/TurboDOS/TurboDOS_Z80#release-144-ready-to-run)**,
  the RomWBW version.
- **[8086 disk for PCs with several processors](https://github.com/TurboDOS/TurboDOS86#release-144-ready-to-run)**,
  with FAT disks, 32-bit programs, DOS programs and TCP/IP.
- **[RomWBW boards](https://github.com/TurboDOS/RomWBW#release-144)** such as the
  RC2014 and the SC126: drivers for local disks, a banked system and the
  network.

Both disks start by themselves and can rebuild TurboDOS from the sources on them.

## Repositories

| Repository | What it is |
|---|---|
| [TurboDOS_Z80](https://github.com/TurboDOS/TurboDOS_Z80) | the Z80 operating system: sources and the bootable disk |
| [TurboDOS86](https://github.com/TurboDOS/TurboDOS86) | the 8086 operating system and the PC system: sources, bootable disk, and the [manuals](https://github.com/TurboDOS/TurboDOS86/tree/main/docs/manuals) |
| [RomWBW](https://github.com/TurboDOS/RomWBW) | drivers for Z80 and Z180 boards with the RomWBW firmware |
| [tdfsd](https://github.com/TurboDOS/tdfsd) | Linux file server: directories become TurboDOS drives |
| [tpcnet](https://github.com/TurboDOS/tpcnet) | the drives of tdfsd on MS-DOS and FreeDOS |
| [emu2-cpm86-TurboDOS](https://github.com/TurboDOS/emu2-cpm86-TurboDOS) | emulator that runs the TurboDOS build tools on Linux |
| [rel-143](https://github.com/TurboDOS/rel-143) | the commands of the original release 1.43 |
| [ArcNET](https://github.com/TurboDOS/ArcNET), [z80pack-drivers](https://github.com/TurboDOS/z80pack-drivers), [x86pc](https://github.com/TurboDOS/x86pc) | older drivers |

New to TurboDOS? Start with the
[User's Guide](https://github.com/TurboDOS/TurboDOS86/tree/main/docs/manuals/users-guide).
Do you have TurboDOS software, manuals or hardware drivers? Open an issue or a
pull request.
