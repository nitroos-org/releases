# reactos-nitro changelog

NitroOS (reactos-nitro) is an open-source, Windows-compatible operating system based on ReactOS, with our own enhancements. It is not affiliated with the ReactOS project. Newest entry first. All times UTC.

## NitroOS 2026.12-2

Tagged `nitro-2026.12-2` (2026-12-18) at fork main [`b26e636e32c`](https://github.com/nitroos-org/reactos/commit/b26e636e32cfbc8fa83302ebffb480647e741409). 555 changes listed since 2026.12-1. The headline is NTFS that survives a power loss: the order of the writes to the file table, the log file and the shutdown were reworked, and Windows can read a cleanly closed NitroOS volume. App packages (.msix and .appx) can be installed, the console follows its window and behaves like the one of Windows 10, UEFI computers get more of the setup right, and a read-only ReFS driver is available as a beta. NitroOS follows ReactOS weekly; this release includes one synchronisation.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.12-2` → [`b26e636e32c`](https://github.com/nitroos-org/reactos/commit/b26e636e32cfbc8fa83302ebffb480647e741409) |
| ReactOS base | upstream [`9425bc51790`](https://github.com/reactos/reactos/commit/9425bc517909906e8299c99653e2558c618a48bd) "[SNDVOL32] Add an horizontal scrollbar in low-res situations (#9313)" (2026-12-05; one synchronisation since 2026.12-1, 25 upstream commits since `a3772c9df2a`) |
| Patch | one cumulative patch over `9425bc51790` (`git diff --binary`, 181 binary files; `git apply --binary`); the applied tree `9e783fe86c82` is byte-identical to the tag |
| Artifacts | amd64-wow64 ISO, i386 ISO and virtual disk images (qcow2 for BIOS and UEFI, VHDX, VDI, OVA) on repo.nitroos.org; source tarball, cumulative patch, SHA256SUMS |

| Artifact | Size | sha256 |
|---|---|---|
| reactos-nitro-2026.12-2-amd64-wow64-Release.iso | 844103680 | `0256bd5c7dcc4eea639fbcea1d37e4fb9f85beea290ad21d92be2b8b45907144` |
| reactos-nitro-2026.12-2-i386-Release.iso | 507510784 | `d5296a8799942ab7b5bfbce60483631f74ef117f1f69bc5c9e6f135af6187e9e` |
| reactos-nitro-2026.12-2-src.tar.gz | 153586280 | `1fdf46610822fa01ee5108387dcb45070ba326aaa95a0de033d45d55b7df392a` |
| nitro-2026.12-2-over-9425bc51790.cumulative.patch | 189095375 | `cc0266c96d9e4ba77586d3b78dd87d2a5004a1f1d8c6f59d108347b7e7340e2e` |
| [nitroos-2026.12-2-amd64-bios.qcow2](https://repo.nitroos.org/releases/nitro-2026.12-2/images/nitroos-2026.12-2-amd64-bios.qcow2) (QEMU/KVM and Proxmox VE, BIOS (SeaBIOS)) | 371720192 | `9a9f07191504bfad8568de75b15236d522bf38d09e5247014309172b3d2dd81f` |
| [nitroos-2026.12-2-amd64-uefi.qcow2](https://repo.nitroos.org/releases/nitro-2026.12-2/images/nitroos-2026.12-2-amd64-uefi.qcow2) (QEMU/KVM and Proxmox VE, UEFI (OVMF; on Proxmox create the EFI disk without pre-enrolled keys)) | 371851264 | `2bc00793fb60f5861d020aa653542060609f74b8caa841634f848a21c3c1542c` |
| [nitroos-2026.12-2-amd64-bios.vhdx](https://repo.nitroos.org/releases/nitro-2026.12-2/images/nitroos-2026.12-2-amd64-bios.vhdx) (Hyper-V generation 1 (IDE disk; add a Legacy Network Adapter)) | 947912704 | `24758a495c2c0e83c291fc6e2f8ee93af169fc1cc1408bfd798bf20e55b54c3d` |
| [nitroos-2026.12-2-amd64-bios.vdi](https://repo.nitroos.org/releases/nitro-2026.12-2/images/nitroos-2026.12-2-amd64-bios.vdi) (VirtualBox disk (Windows 10 64-bit type, PIIX3 chipset, SATA, EFI off)) | 880820736 | `8cd014c0e2f824b9da5991e403cfdaa761afaa18ee9a31e1f1160cbad73a341d` |
| [nitroos-2026.12-2-amd64-bios.ova](https://repo.nitroos.org/releases/nitro-2026.12-2/images/nitroos-2026.12-2-amd64-bios.ova) (VirtualBox appliance (File > Import Appliance with the defaults)) | 362024960 | `a5c4b04f13794832dfdd24ea91960635d9b29f88b8f8370ee6c704fc42ed7b43` |

### Highlights
555 changes listed (see Bug fixes). The main tracks:

- **NTFS after a power loss:** the first records of the file table and their mirror copy are written in a fixed order and made equal at mount, so a volume no longer stays read-only after a power cut; the file table grows in a safe order; the root folder splits its index by copy; clean restart pages are written at a clean close so that Windows mounts a cleanly closed volume, also read-only; shutdown waits until the volume writes are complete. Volumes with small clusters run with the journal. Details in "What NitroOS adds". After a power loss start NitroOS on the drive first: see Limitations.
- **NTFS on a full volume and on large folders:** deleting and creating files keeps working on a full volume, the volume check finds and repairs more kinds of damage, a second listing of a very large folder no longer reads every file record again, and many small files are created with fewer device reads.
- **Disks with 4 KiB sectors:** Setup installs onto them on BIOS and UEFI computers, and NTFS volumes on them are formatted and mounted read-write.
- **App packages:** .msix, .appx and their bundles can be installed. Signatures are checked, a deployment service stages and registers the package, and Start menu entries, execution aliases and URL protocols are created. Programs and Features lists and removes the packages of the current user; `shell:AppsFolder` lists them.
- **Claude desktop app:** its installer no longer stops at the package signature check; the app installs, starts and can be removed.
- **Console:** the console re-wraps its text when the buffer width changes and follows its window when it is resized or maximized; seven behaviours match Windows 10; reads and writes of 64 KB and more work; WinEvent hooks (screen readers, automation tools) get the console events; a console driver is part of the system.
- **UEFI:** the loader carries an SBAT section so a Secure Boot shim can start it, an NVMe system disk on EFI firmware starts, a PCI display adapter without a driver uses the firmware framebuffer, and an unattended Setup ends as a failed install when the firmware cannot start from the chosen disk.
- **ReFS, read-only beta:** a read-only ReFS driver for volumes made by Windows 10 is available in Optional Features. It is based on the linux-refs project.
- **Hyper-V image:** a ready-made VHDX for Hyper-V generation 1 joins the qcow2, VDI and OVA images.
- **Tools:** an ISO file can be mounted as a read-only virtual CD drive; Setup reads a subset of `autounattend.xml`; `cmd` `dir`, `copy`, `move`, `type`, `find` and `SET /P` follow Windows 10 more closely; `fsutil reparsepoint`, `certutil -hashfile`, `net stop` and `netstat -s` work.
- **Fixes for what a 2026.12-1 user could meet:** the power button shuts the system down the normal way, 32-bit programs can play and record sound on the 64-bit system, the taskbar drops buttons of windows that no longer exist, a logon after a power loss finds its profile again, and several installers and programs start (see below).
- **Browser demo:** the demo at https://demo.nitroos.org/ runs this release and gives the guest a network through the visitor's own browser.
- **Upstream synchronisation:** one, up to ReactOS master `9425bc51790` (2026-12-05).

### Upgrade notes

The upgrade notes of 2026.12-1 still apply to a system that comes from 2026.11-x.

- From 2026.11-1 or 2026.11-2: if you set the password of the built-in Administrator (or of any existing account) with `net user NAME PASSWORD` there, that command stored nothing and the account has an empty password. After the upgrade, log on with the empty password and set one (Users control panel, or `net user`, which stores it now).
- NTFS: folders with many thousands of entries written by 2026.12-1 could be reported by the Windows read-only chkdsk as an index error (no data was lost). Existing volumes are repaired by `chkdsk /F`, by the next change in that folder, or at the next read-write mount when the volume was not closed cleanly or is small (a file table of 64 MiB or less).
- A volume with small clusters that was used with 2026.12-2 and then lost power may need `chkdsk /f` before 2026.12-1 mounts it read-write.
- Data that programs protect with the Windows data protection calls (CryptProtectData) is now protected with keys of the signed-in user. After protecting data on 2026.12-2, going back to 2026.12-1 cannot read it. Data protected on 2026.12-1 is still read.
- IPv6 privacy and identifier settings (netsh interface ipv6 set privacy / set global randomizeidentifiers) are kept where Windows keeps them. Values that an earlier version wrote elsewhere are no longer read and are not carried over on upgrade: set them again.
- Behaviour changes: the default font of Notepad is Cascadia Mono; cmd `dir`, and explorer with a shell:AppsFolder name that starts nothing, end with exit code 1 when nothing matches, as on Windows 10; cmd `move` no longer moves a folder to another volume; there is one global atom table per session; a 32-bit thread reserves less native stack; SetProcessDEPPolicy fails with ERROR_NOT_SUPPORTED in a 64-bit process.

### What NitroOS adds on top of ReactOS
Everything from the previous releases, plus the following in this release. Each item says what changed for the user.

#### NTFS: safety after a power loss, and speed

- The first records of the file table and their mirror copy are written in a fixed order and are made equal at mount, so a volume no longer stays read-only after a power cut.
- When the file table grows, NitroOS writes the new records first, then record 0 with its mirror copy, then the rest. The same order holds when the root folder gets an extension record and when the file table's attribute list is non-resident. After a power cut during this work, NitroOS mounts the volume and keeps every file it had saved.
- The root folder splits its index by copy, so a power cut no longer leaves a root folder that Windows refuses to list. Creates in a large root folder no longer fail.
- At a clean close and at format, NitroOS writes clean restart pages into the log file, so Windows mounts a cleanly closed volume, also read-only.
- Shutdown waits until the volume writes are complete, also after the power button or a hypervisor's shut-down command, so the volume is clean afterwards.
- Volumes with 512-byte, 1 KiB or 2 KiB clusters get a log file of whole 4 KiB pages and run with the journal. A volume that an earlier version formatted that way gets the journal at its next read-write mount.
- After an unclean end of a NitroOS session, file records and clusters that were left allocated are freed at the next mount.
- On a full volume, deleting and creating files keeps working: names keep a small reserve of clusters. An allocation beyond the free space fails with "disk full".
- The NitroOS volume check finds and repairs more kinds of damage, and `chkdsk /f` repairs a volume that has no NitroOS journal.
- Opening an encrypted (EFS) file for its data is refused with "access denied", as on Windows for a user without the key. Listing, attributes and delete work.
- NTFS is faster when many small files are created and when a very large folder is listed a second time.
- Disks with 4 KiB sectors: Setup installs onto them on BIOS and UEFI computers, and NTFS volumes on them are formatted and mounted read-write.

#### Packaged apps

- App packages (.msix, .appx and their bundles) can be installed. Their signatures are checked, and a deployment service stages and registers them for the user.
- Packages that bring a service or firewall rules are installed by an elevated administrator.
- An installed package gets its Start menu entry, its execution aliases and its URL protocol. Applications that the package marks as not for the app list get no Start menu entry.
- `shell:AppsFolder` lists Start menu shortcuts and packaged apps, and starts a packaged app by its id.
- Programs and Features lists the packaged apps of the current user and removes them for that user. If the removal needs an administrator, the dialog says so.
- Removing a package also removes the URL protocol it registered.
- A standard user can remove their own copy of a package that an administrator provisioned for all users, also when the package has a service or firewall rules.
- The permissions dialog shows names for the two "all application packages" groups.

#### The desktop assistant app

- Claude desktop app: its installer no longer stops at the package signature check; the app installs, starts, and can be removed from Programs and Features; installing it again, installing over it, and a second user's first logon also work; a sign-in link that the browser hands to it opens the running app.

#### Console

- The console re-wraps its text when the buffer width changes and follows the window when it is resized or maximized, with one resize event. A width that a program sets is kept.
- Seven console behaviours now match Windows 10: history limits, history shrink, a negative window origin, the window size at start, the buffer raised to the window, the recall position, and a read of a region outside the buffer.
- The command history position stays on an entry, and an ANSI console read ignores the initial characters, as on Windows.
- A console read or write of 64 KB or more returns what fits instead of failing.
- A program may wait on its standard input handle.
- The console raises its window events to WinEvent hooks, which screen readers and automation tools use.
- A pseudo console wider than 120 columns and lower than 30 rows starts, as a code editor's terminal in a maximized window needs.
- A console driver (condrv.sys) is part of the system; ordinary consoles are served as before.
- `mode con cols=N lines=N` sets the console size also when the output is redirected.

#### Programs and accessibility

- A 32-bit program on the 64-bit system can pass a window-creation hook call on when the call carries no creation record, as a 64-bit program can.
- UI Automation gives an element without a localized control type of its own the name of its control type.

#### UEFI

- The UEFI loader carries an SBAT section, so a Secure Boot shim can start it, and Setup copies the shim's companion files next to the loader.
- An NVMe system disk on EFI firmware no longer stops the start while its controller is re-enabled.
- A PCI display adapter without a driver uses the firmware framebuffer on a UEFI boot.
- An unattended Setup ends as a failed install when the firmware cannot start from the chosen disk, instead of waiting for a key.

#### ReFS, read-only beta

- A read-only ReFS driver is available as a beta in Optional Features. It reads directories and files of ReFS 3.4 volumes made by Windows 10, with access taken from the security descriptors on the disk. It is read-only, has no named streams and no log replay, and it is not installed by default. It is based on [linux-refs](https://github.com/nvaert1986/linux-refs).
- `refsutil` lists a ReFS volume and counts folders it could not read because access was denied.

#### Tools

- Mount an ISO file as a read-only virtual CD drive from its Mount verb, and eject it from the shell.
- Setup reads a subset of `autounattend.xml` as its answer file, and an unattended Setup stops before it writes to a disk that the file does not name.
- cmd `dir` ends with exit code 1 when nothing matches, labels junctions and symbolic links and shows their targets, and uses the Windows 10 layout for /w and /s.
- cmd `copy` keeps the existing target when a copy fails, and joined copies (`a+b`) work when the target is one of the parts.
- cmd `move` no longer moves a folder to another volume; the command is refused and both sides stay as they are, as on Windows. Earlier versions copied the folder and deleted the source.
- cmd: a parse error in a batch file names the token left over and stops `cmd /c`; `call` finds a program before a built-in of the same name; the help of built-in commands leaves ERRORLEVEL alone.
- `type` and `find` read UTF-16 text; `SET /P` reads one line of redirected input.
- `fsutil reparsepoint` queries and deletes a reparse point; `certutil -hashfile` works; `net stop` takes /Y and display names; `netstat -s` and `-e` show real counters.
- The feature manager says what is short when disk space or memory is missing, and `/disable` and `/uninstall` of an unknown feature fail with exit code 3.
- Disk Management keeps the places of existing GPT entries; diskpart assigns and removes mounted folders and dismounts a volume.
- `chkdsk` and `autochk` check and repair a FAT volume that no file system mounts.


#### Fixed since 2026.12-1

These are problems a 2026.12-1 user could meet.
- A third-party virtual CD driver installs and mounts an ISO, and ejecting its drive through the shell works.
- Translucent popup panels and menus of a web browser show what is below their transparent parts instead of black.
- ISO files can be mounted (see Tools).
- A web installer that needs the browser engine shows its window: a program that needs the engine gets an offer to install it.
- A PDF reader that runs part of itself in an AppContainer starts and shows its main window.
- A code editor's terminal starts in a maximized window.
- An installer started from a web browser is told the real Windows version and no longer refuses to install.
- 32-bit programs on the 64-bit system can play and record sound, and the audio codecs are registered.
- The power button shuts the system down the normal way: programs are asked to close and services stop.
- Windows chkdsk no longer reports "incorrect $MFT:$BITMAP" on volumes that NitroOS formats.
- A folder with many thousands of names passes the Windows read-only chkdsk. Existing volumes are repaired by `chkdsk /F`, by the next change in that folder, or at the next read-write mount after an unclean close.
- Explorer keeps running when the Run box is closed while its suggestions are still being collected.
- Notepad's File, Page Setup opens when the printer reports no paper sizes.
- The taskbar drops buttons of windows that no longer exist, and the clock follows a time change at once.
- A window that does not erase its background no longer shows the previous desktop after a desktop switch.
- A logon after a power loss finds its profile again; a profile that cannot be loaded gives a temporary profile with a notice.
- A copy or move that fails no longer removes the file that was already at the target.

## Bug fixes

The 555 changes on the fork's first-parent history between `nitro-2026.12-1` and this release that are listed here, grouped by area. Each line links the commit on the fork. The 59 fixes of security problems were added as the last group after the release; they are not counted in the 555. This section lists only what is new in 2026.12-2; everything from 2026.12-1 is included (see its section below).

<details><summary>Kernel: Ke/HAL/amd64 (8 fixes)</summary>

- A detach that finds a special kernel APC pending inside a critical region lets it run; a caller at APC_LEVEL gets the stop instead of a hang ([7a871eba031](https://github.com/nitroos-org/reactos/commit/7a871eba031561eda43a14f3f93c1833b1d4fd70))
- The amd64 returns to user mode check for user APCs with interrupts disabled, also after a user-mode exception ([f1bedcb8085](https://github.com/nitroos-org/reactos/commit/f1bedcb808520f0060ade666c059b392990b0dcb))
- A crash asked for by the kernel debugger is taken after the debugger state is left, so the link no longer hangs ([a014dc28aeb](https://github.com/nitroos-org/reactos/commit/a014dc28aebf334833275aab2c5e98310187e63e))
- The amd64 clock interrupts send one end-of-interrupt instead of two (the second one could end the interrupt of a device that the clock had interrupted) ([347dac750cf](https://github.com/nitroos-org/reactos/commit/347dac750cfcd55744b3cf2cd4621f3fdca91541))
- A relative wait timeout counts from the call when kernel APCs arrive before the thread blocks (a stream of them made the wait start over each time) ([4f7587f33db](https://github.com/nitroos-org/reactos/commit/4f7587f33db34d2243a59b0bb9c816d2bbad8477))
- The kernel runs no user-mode callback in a thread whose exit has begun (user code that ended the thread there could never leave) ([e848ee1a332](https://github.com/nitroos-org/reactos/commit/e848ee1a3320cb1230727efcb09fc11ae5c380ad))
- A 64-bit debugger sees the WX86 codes for a breakpoint and a single step in 32-bit code and no activation context traces, CryptCATAdminAddCatalog validates and installs catalogs, and rpcrt4, ole32 and oleaut32 export the stubless proxy thunks and 64-bit BSTR marshalling names that proxy DLLs import ([e41ca763803](https://github.com/nitroos-org/reactos/commit/e41ca763803fc9089cdcf001029c10a64fb623d8))
- The debugger events read the image headers of the debuggee under exception handling and only in user space, so a process with damaged headers no longer crashes the system when it is debugged; an ArcTo keeps its DC marked as prepared ([79bcebe4acb](https://github.com/nitroos-org/reactos/commit/79bcebe4acb9b4aff67c72b7af1d675f9b220636))

</details>

<details><summary>Kernel: Mm/Cc (24 fixes)</summary>

- Keep the written pages of a shared image section while the image is in use; ntdll_apitest SectionSharedImagePages ([e7958ffad80](https://github.com/nitroos-org/reactos/commit/e7958ffad80ff44fe75c4d37e69939cd2361e778))
- Amd64 session image range is 32 MB ([4fe6c42d0f9](https://github.com/nitroos-org/reactos/commit/4fe6c42d0f930d206aa3dce4ea1b4f9db64ec642))
- Mm: a page found protected after its read-in is not mapped, the fault restarts ([840dc742a6e](https://github.com/nitroos-org/reactos/commit/840dc742a6e43d53549a2393bbf214109d5ea810))
- Mm: a protection change builds the new page table entry from one reading of the old one ([9b162bcbaa4](https://github.com/nitroos-org/reactos/commit/9b162bcbaa4a8dfb31f3365fe6c93501ad3ad7f2))
- Mm: the page lock count takes a held page in transition ([54077ab3e0b](https://github.com/nitroos-org/reactos/commit/54077ab3e0bd327620b636c93826e00bafbac9e7))
- Mm: MmAllocatePagesForMdl returns a shorter MDL or NULL when pages run out, in every build ([51f53bb193c](https://github.com/nitroos-org/reactos/commit/51f53bb193c2e817047e60bc8a793abe0a5c2877))
- Mm: a system view is released with one TB flush per 64 pages ([afe06bf0e0c](https://github.com/nitroos-org/reactos/commit/afe06bf0e0cfcb0491ea01e84ba4edc4eaf9536c))
- Mm: a private copy in a paging-file view keeps its protection in its PFN ([b32cc5fed08](https://github.com/nitroos-org/reactos/commit/b32cc5fed08bb85c6b0617bd2d07758ea790f2b5))
- Mm: freed rmap entries are kept for the next page fault ([03a513e7440](https://github.com/nitroos-org/reactos/commit/03a513e7440c2ed1ebbd13f1c84880156df2742f))
- Mm: the wait of a user fault is bounded from the last reclaim and in total ([e0d86e2405a](https://github.com/nitroos-org/reactos/commit/e0d86e2405a3c644f83e34c8ebce2fe8e91e709d))
- Mm: the section page table lookup zeroes its template only when it inserts ([805caf00d62](https://github.com/nitroos-org/reactos/commit/805caf00d627340981cfb6b7ec1f1fc38e692789))
- Mm: the region walk continues at the end of the first region ([e28d2947fce](https://github.com/nitroos-org/reactos/commit/e28d2947fce0c3a7c1f9413a04b0fefde7343f56))
- Only the system creates the code page sections in the NLS directory; a process restricted to RESTRICTED maps the code page tables ([18c54fda333](https://github.com/nitroos-org/reactos/commit/18c54fda3334176f3c8373f736ab2add65b1bf41))
- NtFlushVirtualMemory of a 32-bit caller returns the rounded base also when the view is not found ([0fee01b922a](https://github.com/nitroos-org/reactos/commit/0fee01b922a42cdb6e335c3539d525af35bbeec2))
- The write watch test no longer asks a failed GetWriteWatch to keep every page, which Windows does not do either ([5ddddcb967d](https://github.com/nitroos-org/reactos/commit/5ddddcb967dac8e3c4788856916181c23cb40a2c))
- GetWriteWatch with a reset keeps the pages it could not store in the result array ([e434ae658ae](https://github.com/nitroos-org/reactos/commit/e434ae658ae03aa7e1c52cc21e0d4d2cb477a679))
- A write watch region whose page of bits could not be had reports its pages as written only until they are reset ([c251472a6e4](https://github.com/nitroos-org/reactos/commit/c251472a6e48cf72e7fd988aa9f049458403f126))
- The process working set is counted in pages, so its size and its limits share one unit ([d3abe825465](https://github.com/nitroos-org/reactos/commit/d3abe82546536846795e40530b1290fc00e78325))
- The count of modified pages bound for a page file is pointer sized, as the debugger extension reads it ([17086254fa5](https://github.com/nitroos-org/reactos/commit/17086254fa59bde2ac92e45e6ee1761602f8fde2))
- The boot no longer writes into every page of the initial nonpaged pool, so a virtual machine with much memory reaches its first screen sooner ([93b2bd06621](https://github.com/nitroos-org/reactos/commit/93b2bd06621007abcb77ff6c081051bcde97b493))
- MapViewOfFile with FILE_MAP_COPY and FILE_MAP_EXECUTE maps an execute-write-copy view ([77b7d28af97](https://github.com/nitroos-org/reactos/commit/77b7d28af977282ed454406e0436c5c57ec6f736))
- A purge waits for the write of a page instead of sleeping a clock tick ([2fcdbce9666](https://github.com/nitroos-org/reactos/commit/2fcdbce96661375cafd263a5990cf8c7c812d3a7))
- The first touch of a write-watch page by a read is reported; rows that no write is missed across a reset ([387b14295cb](https://github.com/nitroos-org/reactos/commit/387b14295cb14461867cc3ae1bf1ba748105cfbd))
- VirtualProtect and MEM_COMMIT protections apply per page to views of pagefile-backed sections (charged, bounded) ([306948f486c](https://github.com/nitroos-org/reactos/commit/306948f486c6dbd518c5bbbd6098216979e2fe47))

</details>

<details><summary>Kernel: Ob/Se/Ps/Ex/registry (27 fixes)</summary>

- Job objects enforce the process and job memory limits ([66e7b8e9d12](https://github.com/nitroos-org/reactos/commit/66e7b8e9d12bc1eb3b257735ffb3d4646c2e8c5e))
- Job object limit query returns limits of 4 GB and more unchanged on 64-bit ([2829e4dcb06](https://github.com/nitroos-org/reactos/commit/2829e4dcb069517f2622284c3fc1ce453477f266))
- Ntoskrnl io, ps: the requests an exiting thread issues while its handles are closed are finished before it stops taking APCs; test of threads and processes that end with requests in flight ([66b52ab4372](https://github.com/nitroos-org/reactos/commit/66b52ab437296cae041be8299bcfa6be47f43b9f))
- The worker token is closed when the token check refuses a stage; tests for the quota and the sweep ([0c7b2c6cab2](https://github.com/nitroos-org/reactos/commit/0c7b2c6cab29857be3d4fed7e28c17e87da662b2))
- An alertable user-mode wait takes an alert or a queued user APC before a signaled object ([ab78ec62b6c](https://github.com/nitroos-org/reactos/commit/ab78ec62b6cd0355c582cec2464f76a335cd5a5d))
- NtIsProcessInJob needs only the limited query right ([ccff34ec60e](https://github.com/nitroos-org/reactos/commit/ccff34ec60e2570a4ec91aba590b671c764ed7dc))
- A process of a job chain without UI limits may join a job that has them; one job of a chain may set UI limits ([d27773dd85e](https://github.com/nitroos-org/reactos/commit/d27773dd85e4fca02eeb9faeec7625696027665b))
- A process that is not restricted may impersonate a restricted token of the same user; the other direction stays refused ([b3075340e1c](https://github.com/nitroos-org/reactos/commit/b3075340e1c3d0acf09c342f2a6ffce8bf05e0d3))
- RtlOpenCurrentUser gives the default key only when the user's key is not loaded, not when it refuses the caller ([36faa0c0d99](https://github.com/nitroos-org/reactos/commit/36faa0c0d99db07b545e948e08ee762ce9a17454))
- NtGetNextProcess passes over a process the caller cannot open and asks no access of the handle it continues from ([d07458b27b8](https://github.com/nitroos-org/reactos/commit/d07458b27b85e0ec413363f1a0a3505209cfcd3a))
- A 64-bit thread that overflows its stack at the commit limit gets the stack overflow exception while its handler can still run ([2551cba4eca](https://github.com/nitroos-org/reactos/commit/2551cba4eca79b67ef6d79c7d524be06e4cbbbea))
- The debugger extension can count the handles of a process ([dc457955f4c](https://github.com/nitroos-org/reactos/commit/dc457955f4c84d65a98d8e8ae75f0f7771e491de))
- NtCreateLowBoxToken accepts only the known capability attribute bits, refuses a source below impersonation level and always returns a primary token ([b7239904c71](https://github.com/nitroos-org/reactos/commit/b7239904c71a0b19a78990fc70bdba40643e875e))
- TreeSetNamedSecurityInfoW honours cancel, never and retry written by the progress function ([6500fd40ace](https://github.com/nitroos-org/reactos/commit/6500fd40acefa24f2f96e5b44fd1a02d185a4180))
- TreeResetNamedSecurityInfoA answers that the call is not implemented and changes nothing ([f70da4ac0b3](https://github.com/nitroos-org/reactos/commit/f70da4ac0b328a2bb72919a1b35ee6ba651a6c32))
- GetSecurityInfo reports the DACL of a registry key as protected when the parent passes entries on and none was inherited ([7fc51bcf1c4](https://github.com/nitroos-org/reactos/commit/7fc51bcf1c4d5417044cebda57b952b930c3c18d))
- The stacks of the threads that a process exit ends stay mapped until the address space goes, so the DLL detach of the exit can still use what lies in them ([2ec08a85779](https://github.com/nitroos-org/reactos/commit/2ec08a85779308737e2a05bc221f16fb6f9c49b2))
- A counted module-handle lookup of a pinned module does not wait for the loader lock, and a counted lookup by address references the module that contains the address ([278ca60efcf](https://github.com/nitroos-org/reactos/commit/278ca60efcff5bc0ce3dd2be16549ed10bfec5d4))
- TreeResetNamedSecurityInfoW walks the tree as TreeSetNamedSecurityInfoW does with a reset action ([364de136488](https://github.com/nitroos-org/reactos/commit/364de136488901ee87d3f094d2d079bbbd13335a))
- Revert of the registry key creator-DACL protection until its Windows rule is measured (it broke a measured row of InheritedAceFlags) ([1432fc204d8](https://github.com/nitroos-org/reactos/commit/1432fc204d82f3735db4a0f096bad9f7401fd6c4))
- A lowbox token keeps two privileges, takes only capability SIDs and is not made by a lowbox caller ([44fe0b5e089](https://github.com/nitroos-org/reactos/commit/44fe0b5e08961860adcde228f795d036dbae2500))
- A registry key created with a DACL of the creator is stored protected ([038f7908da5](https://github.com/nitroos-org/reactos/commit/038f7908da560bd6353a8dc0c7b7c1968546aa91))
- TreeSetNamedSecurityInfoW is implemented (files and registry keys) ([2338402b267](https://github.com/nitroos-org/reactos/commit/2338402b2677cf137f9e76a590caf78a56445418))
- The registry no longer reads, deletes or reports the old value RegistryAclMode ([f1a8e036f16](https://github.com/nitroos-org/reactos/commit/f1a8e036f1666cf4ccfc1e7e5e0db87e54ca0b67))
- The name query of an object whose full name does not fit 65535 bytes fails with name too long instead of returning a wrapped length ([d79f0d94445](https://github.com/nitroos-org/reactos/commit/d79f0d944454d21f55bccd825e9484f28495b138))
- Inherited ACE marks and auto-inherit control flags of new objects follow the measured rules; a file made with its creator DACL stays protected ([f658cf27ca5](https://github.com/nitroos-org/reactos/commit/f658cf27ca501d4a5edc3bc9b536df57d06a2fcd))
- NtSaveKey saves the stable subkeys only (a saved SYSTEM hive held the volatile CurrentControlSet link); the FolderWindowResources test judges the slope of the private bytes ([9a02f0a5190](https://github.com/nitroos-org/reactos/commit/9a02f0a5190526fa6610d169897d9c6c46036a19))

</details>

<details><summary>NTFS (ntfsng) (43 fixes)</summary>

- Format says when a volume is too small for NTFS or the cluster size is too big ([a84b7563d20](https://github.com/nitroos-org/reactos/commit/a84b7563d2087fbc9acc035eb93a6cfdf774bb39))
- Ntfsng: the old list clusters lose the class before a repack frees them ([334a6eacf93](https://github.com/nitroos-org/reactos/commit/334a6eacf93ec4f613a83373ba1cd7a75fa7a793))
- Ntfsng: reserve hint entries before record 0 takes the class; extension lock first; clusters given back by the list lose the class ([564c5c8207c](https://github.com/nitroos-org/reactos/commit/564c5c8207cc6e677d0c7d917c441ad0f8911f42))
- Ntfsng: record 0 and the attribute list of $MFT are written with the new extension record of the root directory when that list is non-resident ([44b766e64d4](https://github.com/nitroos-org/reactos/commit/44b766e64d48f641f7e461c403e87f2f1963a853))
- Ntfsng: the mirror copy of record 0 is written in the same group as record 0 when the root directory gets a new extension record ([a5538b7ae98](https://github.com/nitroos-org/reactos/commit/a5538b7ae9895cf8b640e3dbaba6325269e108e5))
- Ntfsng: a growth step of $MFT is written as new records, then record 0 with its mirror copy, then the rest ([32f5e4dcc02](https://github.com/nitroos-org/reactos/commit/32f5e4dcc021a2d986cab19568d8cb8a97d6d399))
- Ntfsng: data access to an encrypted file and new or renamed streams on it are refused with access denied ([04f76ec55d7](https://github.com/nitroos-org/reactos/commit/04f76ec55d76193e480858ab733fd6379109cac0))
- NTFS completes its volume writes before the system shutdown finishes ([a01b9f18d9e](https://github.com/nitroos-org/reactos/commit/a01b9f18d9e01e594da42bfdbe675b036b83abd2))
- NTFS: the log file is sized in whole 4 KiB pages, an older log gives the journal its whole pages, and a volume in use without the journal leaves an event log entry ([de64eab88b8](https://github.com/nitroos-org/reactos/commit/de64eab88b825dbb6d5ea88ae3ee2cc7e7b28d06))
- Ntfsng: the flush sends only records that were really freed with the late part ([0fbdc5548bb](https://github.com/nitroos-org/reactos/commit/0fbdc5548bb6dc8a93484969a4f3181c4aeba359))
- Ntfsng remembers the on-disk copy of the last bitmap pages it wrote instead of reading them back at every commit (fewer device reads when many small files are created); writes, their order and the flushes are unchanged ([82222f792f7](https://github.com/nitroos-org/reactos/commit/82222f792f7fb8602c0cc814fa70c988d87be4d6))
- Ntfsng writes clean NTFS restart pages at the start of $LogFile at a clean close and at format, so Windows mounts a cleanly closed volume also when it is attached read-only; the pages are dropped when the journal does not start ([913df550db2](https://github.com/nitroos-org/reactos/commit/913df550db2f504e3c2ddb0a2e18e45041555ecf))
- The ntfsng check reports index blocks that are marked in use but no longer linked, and a repair frees them when every entry is a copy, so Windows chkdsk no longer reports such a directory as damaged ([17320c64a76](https://github.com/nitroos-org/reactos/commit/17320c64a76e4f103ebd958dfca1379f0eb7a8e2))
- Ntfsng counts the name reserve as taken where a full volume has no room for it, so creates in the root of a volume that stays full are no longer refused ([e822e80e00f](https://github.com/nitroos-org/reactos/commit/e822e80e00f76c5baace8ccbd92969228648b0e3))
- Ntfsng keeps room for names on a full volume: a create after a delete finds room, new index blocks of names have clusters, and the name reserve is made whole when clusters come back ([243a5d730fc](https://github.com/nitroos-org/reactos/commit/243a5d730fc8e04a45d7885951462b3a8af1d08e))
- Ntfsng makes the mirror copies of $MFT records 1-3 equal to the records at mount on volumes without its journal, so such a volume no longer stays read-only after a power cut ([3f310771b2b](https://github.com/nitroos-org/reactos/commit/3f310771b2b759ed00dc8ead1b8d83a334af6e52))
- Ntfsng gives the root directory an attribute list before its run list fills record 5 (non-resident when the record is full), so creates in a large root no longer fail; the root of the system boot volume stays as its boot sector reads it ([34bc1fa0fc5](https://github.com/nitroos-org/reactos/commit/34bc1fa0fc53701acff0b50675020345f3958bbc))
- The ntfsng check reports and repairs broken EA pairs, unsorted attributes, records without standard information and reparse points without the flag; a new file never gets a second security descriptor or half an EA pair ([6ad319a5dd5](https://github.com/nitroos-org/reactos/commit/6ad319a5dd5a31ccd2bc17f58de9da9820342353))
- Ntfsng frees leaked records and clusters at a mount after an unclean end of its own session ([664cfc3ed86](https://github.com/nitroos-org/reactos/commit/664cfc3ed86132d4e1e3ef05f130a73f4744d323))
- Ntfsng stages the sectors of the root attribute list and bitmap past their data as zeros, so a root index change keeps its order ([db5ad9296c3](https://github.com/nitroos-org/reactos/commit/db5ad9296c3fd928aeb2276b18e326d45cf90d09))
- The NTFS boot sector finds the root index through its attribute list, bounds a damaged list and reports a found run ([a39234eda67](https://github.com/nitroos-org/reactos/commit/a39234eda67658104fa4134a93f2a0c2fc8c20c2))
- Ntfsng initializes a directory index bitmap up to its size; the check reports and repairs a short one ([79df93590a8](https://github.com/nitroos-org/reactos/commit/79df93590a849a684bb6e8769ca8d545eea40210))
- Ntfsng writes $MFT records before their mirror copies and keeps the copies of records 1-3 in their flush window ([04ef1575620](https://github.com/nitroos-org/reactos/commit/04ef15756206434db07ddba15d9b9299624393a6))
- Ntfsng stages the mirror copy of an $MFT record with the record ([70947eca0af](https://github.com/nitroos-org/reactos/commit/70947eca0af44c2399ff714d1b70533da6e2f4b2))
- Ntfsng answers FSCTL_QUERY_ALLOCATED_RANGES and FSCTL_SET_ZERO_DATA on files that are not sparse ([f7c4e33d9bb](https://github.com/nitroos-org/reactos/commit/f7c4e33d9bbc11bbf1dff512caec139ecb2328e1))
- Ntfsng builds the mapping pairs before the attribute list is written (stale record pointer;) ([61ee35c900e](https://github.com/nitroos-org/reactos/commit/61ee35c900e95d8dfb170c2cabcff1911e6e00ad))
- 39 fixes from mainline Linux fs/ntfs in the NTFS driver core (bounds checks on damaged volumes, undo after failed allocations, index and MFT bitmap fixes) ([d1a63f4b968](https://github.com/nitroos-org/reactos/commit/d1a63f4b9687f3642631df4645443162a8ed56fa))
- The root directory of an NTFS volume splits its index leaves by copy, so a power cut leaves no state that Windows refuses ([b6bf4b94786](https://github.com/nitroos-org/reactos/commit/b6bf4b94786574f8b24bdc2b6525c9a5dca66ce7))
- Nothing is opened or created below an NTFS directory whose delete is pending ([1b3aad3e1e4](https://github.com/nitroos-org/reactos/commit/1b3aad3e1e4e382d0b9b7419c3385faa82321d72))
- The NTFS disk check says everything in our own words, and names the freed file records correctly after a repair ([e3552d5a666](https://github.com/nitroos-org/reactos/commit/e3552d5a6661b3d8a2b8b44a179ff78100e54018))
- A second listing of a very large NTFS directory no longer reads every file record again ([7d2eac1b743](https://github.com/nitroos-org/reactos/commit/7d2eac1b743f910a22d9771686ea5b57f2bbb840))
- An allocation size beyond the free space of an NTFS volume fails with disk full ([3450cb2aad9](https://github.com/nitroos-org/reactos/commit/3450cb2aad91825e249abfaf45a6ee00df890537))
- NTFS volumes with small clusters fill up without write failures, and chkdsk /f can repair a volume that has no journal of ours ([2610a86a9c5](https://github.com/nitroos-org/reactos/commit/2610a86a9c534a99e427e6425306902be4287b2a))
- NTFS advances the generation of the born MFT record table under its lock ([05bdef85a8c](https://github.com/nitroos-org/reactos/commit/05bdef85a8cfab006ff0d8fccb3707fc3cdf08d7))
- NTFS keeps a few clusters for removing names, so a delete at the last close does not fail on a full volume ([097d54bd146](https://github.com/nitroos-org/reactos/commit/097d54bd146c10349eaa2ba022dde7be2e345c17))
- NTFS does not give a freed file record to a new file before its free is in place ([7ec7d9269a5](https://github.com/nitroos-org/reactos/commit/7ec7d9269a5d6369037c53bf7a015d0143b16a5a))
- An NT name with a .. component answers invalid name on NTFS and FAT instead of path not found ([6926ad9e107](https://github.com/nitroos-org/reactos/commit/6926ad9e1073c845d26251790227e60a0cf29948))
- NTFS does not count a delete at last close as given up when the name is gone already (hard link or replacing rename won the race) ([efa2c67c7fd](https://github.com/nitroos-org/reactos/commit/efa2c67c7fd80c460897f321e8f367b5c434995e))
- The NTFS check no longer takes extension records of the MFT itself for base records (a volume with a fragmented MFT was reported damaged and mounted read-only) ([c7a1d4a0438](https://github.com/nitroos-org/reactos/commit/c7a1d4a0438e67609d6d13de4383d7414cf27170))
- The NTFS writeback scan before each commit visits only the inodes that may be dirty instead of every cached inode (adding 5,000 files to a git repository takes about half the time) ([697da78ba43](https://github.com/nitroos-org/reactos/commit/697da78ba43ceea4efdd77e9172a15645891cb52))
- The NTFS upper-case table is computed from the tree's own case data instead of a stored table; the day names of a calendar that a locale does not offer are refused and the Persian calendar's day names come from the locale data; signed content of the plain data type is a bad message ([d23c64814e2](https://github.com/nitroos-org/reactos/commit/d23c64814e28b6c1e26c6b5b2d3bb8b4ce2829ef))
- An extending write that fails leaves an NTFS file at its old size also while the file is mapped ([def8990f08e](https://github.com/nitroos-org/reactos/commit/def8990f08ebc10edd8ecd4195e3ece9de8cf4df))
- A dismounted NTFS volume is deleted with its last user: its volume device, its old volume parameter block and its reference on the storage device are freed, instead of staying allocated after every dismount ([fbd04959953](https://github.com/nitroos-org/reactos/commit/fbd049599539b31d46f6dd31d67f9c37ab262b4f))

</details>

<details><summary>FAT (7 fixes)</summary>

- A read-only disk check of a FAT volume that finds errors ends with its report instead of an unable-to-complete message ([2ac7a4d2213](https://github.com/nitroos-org/reactos/commit/2ac7a4d22139c15159ac888d1964b87f7b32617f))
- A .. component of an NT path on a FAT volume is looked up like any other name again ([c7d5a9d291e](https://github.com/nitroos-org/reactos/commit/c7d5a9d291e94a21401297f8b7097f60690f7aec))
- The FAT check ends a FAT32 root directory that starts at a free cluster there instead of refusing the volume ([f241a5a3ac0](https://github.com/nitroos-org/reactos/commit/f241a5a3ac0f163c0c568b332e4fb36f1c701a80))
- Chkdsk and autochk check and repair a FAT volume that no file system mounts, chosen by its boot sector ([2c43fb7198d](https://github.com/nitroos-org/reactos/commit/2c43fb7198d7096fd135335b1563f130cd5696c3))
- A FAT volume whose cluster chain runs in a loop mounts (or is refused) at once instead of keeping the machine busy for hours; building a file of many runs no longer costs the cube of their number; the FAT check ends a chain at a bad cluster ([7d17cc9f3b7](https://github.com/nitroos-org/reactos/commit/7d17cc9f3b7c38206282e90c27fb07ce0cf3eb20))
- A FAT volume check writes its repairs sector by sector instead of one change at a time (releasing the chain of a large file took minutes), looks for a free root directory slot and name in one pass, and bounds its walk over the root directory ([e20be88016b](https://github.com/nitroos-org/reactos/commit/e20be88016ba88684d20f916fd2cc4605e2fed89))
- Diskpart assigns and removes mounted folders and dismounts a volume, FAT no longer asserts on a read of an offline volume in a checked build, the loopback item pool lives until the stack has stopped, a cache-aligned pool request under special pool is aligned ([bb7c24b2c36](https://github.com/nitroos-org/reactos/commit/bb7c24b2c36c981e4abc9492958c514c89a61bc4))

</details>

<details><summary>Btrfs + other fs (1 fixes)</summary>

- UDF: a volume whose disc was ejected or changed is torn down by a thread of the driver once its files are closed, so an eject no longer leaks the volume, its device object and its volume parameter block; a hard error without a named device uses the device of the volume ([cdf7186ad31](https://github.com/nitroos-org/reactos/commit/cdf7186ad31708b435f3aed36529bbba334e8b34))

</details>

<details><summary>win32k/GDI/USER (108 fixes)</summary>

- Advapi32: fifteen Windows 10 exports for audit policy queries, credential protection and event access, with documented refusals ([6783324ce47](https://github.com/nitroos-org/reactos/commit/6783324ce4795030747ab2311b887558bb5f119e))
- Gdi32: D3DKMTEnumAdapters2 ([ff14fccfdd7](https://github.com/nitroos-org/reactos/commit/ff14fccfdd7b2611f56a51f23bc47beae01098c3))
- Ntdll exports RtlGetFullPathName_UEx in the Windows 10 form, uxtheme exports OpenThemeDataEx by name ([6a088231630](https://github.com/nitroos-org/reactos/commit/6a088231630c080854cb479e8c17b55276049c1b))
- Win32k frees the packed message copy when the message cannot be allocated ([d8439aeb0c6](https://github.com/nitroos-org/reactos/commit/d8439aeb0c68a52ba1136e684d3f1e45729092d7))
- CreateIC makes an information DC, and an information DC takes the DIB calls like a memory DC ([81c06f7f120](https://github.com/nitroos-org/reactos/commit/81c06f7f1201f0a5799718d265f8d7fb4a11f8c6))
- Gdi: the stock colour space is the default of every DC; GetLogColorSpace and SetColorSpace ([e43a5ab122d](https://github.com/nitroos-org/reactos/commit/e43a5ab122d6e49738d9cdae2fc363ed90936803))
- Win32k: DeleteObject refuses a palette that is selected into a DC ([2f4b6425690](https://github.com/nitroos-org/reactos/commit/2f4b6425690ebb5c078c3a86abda5749bf951e90))
- Win32k, gdi32: CreateDIBSection with a bad header pointer, an unrounded header size and important colours above 8 bpp ([9327cfb3310](https://github.com/nitroos-org/reactos/commit/9327cfb33101e6b49a34d53c9146af693b40f295))
- Win32k: SetPixel matches Windows 10 for PALETTERGB and DIBINDEX colours ([c7d8f9c847d](https://github.com/nitroos-org/reactos/commit/c7d8f9c847dfcae69e3a288235b62ed16eac1ccd))
- Win32k: the drag cursor of a minimized window is given back after its move loop ([1a6053d37c0](https://github.com/nitroos-org/reactos/commit/1a6053d37c096574c6dd5ca5dc9c85e74e835dc6))
- Win32k, user32: NtUserGetClassInfo returns the menu name only through ppszMenuName ([0c3903e958f](https://github.com/nitroos-org/reactos/commit/0c3903e958f0b5d162a1aa55b34f05dbbd4bff66))
- Win32k: SelectPen refuses a handle that is not a pen ([b3c50ac391f](https://github.com/nitroos-org/reactos/commit/b3c50ac391fb361fe805c20264c2fe7aa349294a))
- Win32k: NtGdiOpenDCW refuses a DC type that is not display, memory or information ([24af0e8cad4](https://github.com/nitroos-org/reactos/commit/24af0e8cad46d6699823894de5da06ed555b18f2))
- ExtTextOutW accepts the reverse index map option and refuses unknown option bits ([5eaeb1a246d](https://github.com/nitroos-org/reactos/commit/5eaeb1a246dfa2409ac0181b636129e59ddb450d))
- CreateDIBSection refuses what Windows 10 refuses and creates what it creates ([48d31519502](https://github.com/nitroos-org/reactos/commit/48d31519502f65352a679859353054ef3bea5241))
- Comctl32: the version 6 drop-down list gives the combo box itself as hwndItem ([50bd3bb94a6](https://github.com/nitroos-org/reactos/commit/50bd3bb94a6ced38b23b80cc46dff1571b54deff))
- Win32k: GetDIBitsInternal with a NULL or information DC ([b294aee02d6](https://github.com/nitroos-org/reactos/commit/b294aee02d63355589397be178e796e4d2d95e68))
- Win32k, gdi32: last error codes of five calls ([273b381b371](https://github.com/nitroos-org/reactos/commit/273b381b3717356d5f89dff721d8c9659db3bee1))
- The default window procedure answers 0 for a NULL window or a NULL buffer parameter ([ad3f0128beb](https://github.com/nitroos-org/reactos/commit/ad3f0128bebaaf63b3b0ba79c6347d418e5d05fe))
- The default window procedure stores a window text of up to 65535 characters and refuses a longer one ([eeab0b51076](https://github.com/nitroos-org/reactos/commit/eeab0b510760732c2c8276138918adb4a868c3d3))
- GetComboBoxInfo answers for a version 6 combo box of this or another process ([9c60d992a47](https://github.com/nitroos-org/reactos/commit/9c60d992a47cad4528222ee95fd58d87b7d92207))
- A 32-bit window procedure gets a WM_COPYDATA of more than 16 KB ([fe8b1cc4ded](https://github.com/nitroos-org/reactos/commit/fe8b1cc4ded7ade0741067ab513ac53c523dcb4f))
- A 32-bit window procedure gets the large buffer of a sent message, and the buffer is freed when the receiving thread ends inside the call ([72e88f5fdec](https://github.com/nitroos-org/reactos/commit/72e88f5fdec5a20a849ac9573a6f7ed885f62662))
- Win32k carries the records of the owner-drawn, menu, drag, combo box and IME messages to a window of another process ([78a7138f4da](https://github.com/nitroos-org/reactos/commit/78a7138f4da9aafa7c03809fcb353b5594b974b7))
- Two user32 tests no longer fail now and then: SetProp skips a comparison when two atom numbers are equal, SetParentKillOrder waits until the helper is idle before it ends the host ([a2d986ce30d](https://github.com/nitroos-org/reactos/commit/a2d986ce30dd350c6e08983782791ce94216120d))
- EnableScrollBar refuses SB_CTL on a window that is not a scroll bar control and a flag that names no bar, and treats the value bits and a missing bar ([e91e176bbe5](https://github.com/nitroos-org/reactos/commit/e91e176bbe5455247e7a1d9bbb5c880c527e03ec))
- Oleacc test rows for the system menu of a window that is minimized when it is created ([e9c694a2399](https://github.com/nitroos-org/reactos/commit/e9c694a2399a5c35459b291c546b317f6f5f780c))
- The version 6 combo box gives the measured rectangle and return value for CB_GETDROPPEDCONTROLRECT, the version 6 edit control writes for EM_GETLINE what Windows writes, and an ANSI EM_GETLINE to a wide window no longer writes beyond the room the caller gave ([302dd29fd36](https://github.com/nitroos-org/reactos/commit/302dd29fd3667c7c559c598af9f46d780490f1fd))
- Win32k checks the length and the address of what a user-mode callback gives back before it reads it, at every callback ([eb985178385](https://github.com/nitroos-org/reactos/commit/eb985178385bcbc0dc6ae9b464624d8816e09415))
- A dashed or dotted line starts its pattern at the first point also when it runs left or up ([a7856eb406b](https://github.com/nitroos-org/reactos/commit/a7856eb406b5f4c8366718f60f2249573966388e))
- The edit control writes for EM_GETLINE what Windows writes: no terminator after the line in the wide form, and the measured small-buffer and missing-line cases of the ANSI form ([0fb837a0390](https://github.com/nitroos-org/reactos/commit/0fb837a03905f0de90cfd9b9cdac00630c71c0e8))
- EnableScrollBar disables the same arrows for both bars and the page regions follow their arrow ([46ab48b1eb6](https://github.com/nitroos-org/reactos/commit/46ab48b1eb674066d92490c156e29a604a373747))
- GetMenuBarInfo takes the user lock exclusive (it can create the system menu of a window that has none yet) and checks the structure before the object ([88f625b4b97](https://github.com/nitroos-org/reactos/commit/88f625b4b97cfa96e75ac585a887aef4aab55118))
- The combo box answers CB_GETDROPPEDCONTROLRECT with TRUE and the full height of the dropped control ([c880a5edc6e](https://github.com/nitroos-org/reactos/commit/c880a5edc6e0b4337f7a7d104e9d0ef934c212e9))
- Oleacc serves the elements of the window parts (title bar buttons, scroll bar elements, menu bar items, the system menu item) with the values 10 ([1fd01051ee7](https://github.com/nitroos-org/reactos/commit/1fd01051ee71132ae9bbbf270bf5a6a0509d5869))
- GetGUIThreadInfo reports the system menu and popup menu modes and the caret flag in menu mode, and no longer leaves the caret flag set after a menu on a thread without a caret ([a853ebf1432](https://github.com/nitroos-org/reactos/commit/a853ebf143260ff09eb428682000854c4f5f6b01))
- Oleacc gives the standard controls (button, edit, static, list box, combo box, scroll bar) the role, name, state, shortcut, default action and value that Windows 10 gives ([a03c69cff9e](https://github.com/nitroos-org/reactos/commit/a03c69cff9e95b51a8aa02d4b31668294a946a55))
- Win32k leaves the last error of the receiving thread alone when a sent message arrives for a destroyed window ([18e4b3d5dd1](https://github.com/nitroos-org/reactos/commit/18e4b3d5dd1c24e8e49dc257de06a053345ba35f))
- Win32k LineTo wraps the end points of a dashed line to 28 bits, and keeps the mouse pointer off the wrapped line ([5b13d0f4f5c](https://github.com/nitroos-org/reactos/commit/5b13d0f4f5c39a318f1b198d141f06d9e25ad9dd))
- Notepad uses Cascadia Mono as the default font for Armenian again ([cec2418d139](https://github.com/nitroos-org/reactos/commit/cec2418d139566568360c9b2964704085f5902e8))
- The hidden device window of a graphics device has a message-pumping thread of its own ([254ae703973](https://github.com/nitroos-org/reactos/commit/254ae7039738e4dac7b47648d68a66a7bbb274c9))
- A process whose own identity the interactive window station refuses gets no private window station (as); crypt32 loads without user32 ([c6f79376171](https://github.com/nitroos-org/reactos/commit/c6f793761714040963f91f2f7b636a9fcce96343))
- Rpcrt4 TcpNoAuth test does not free the buffer of a failed call on Windows ([23fad5a0051](https://github.com/nitroos-org/reactos/commit/23fad5a0051793f93ff4188453e87e704e62cbe8))
- Windows.System.Launcher (LaunchUriAsync through the shell for registered URL schemes) and ShellExecute of a name or URL longer than MAX_PATH ([86bde65a1ec](https://github.com/nitroos-org/reactos/commit/86bde65a1ecb6fb336e184db077c663c01742903))
- The screen is cleared at a desktop switch, so a window that does not erase no longer shows the previous desktop ([0644c850587](https://github.com/nitroos-org/reactos/commit/0644c850587ce56034d2062dce8c32d953ac715e))
- LineTo with a solid pen fails at the 28-bit coordinate limit, checked against the pen that is selected; the older far-line test agrees ([31189821a92](https://github.com/nitroos-org/reactos/commit/31189821a921d2876496baf10beec435b4ae4758))
- Themed window captions no longer cut off the descenders of g, j, p, q and y ([21c1fc09f08](https://github.com/nitroos-org/reactos/commit/21c1fc09f08deda370fda6eef7b5d8a126e33341))
- CreateWindowEx with an atom that is not in the atom table fails with invalid handle ([18f4dac9954](https://github.com/nitroos-org/reactos/commit/18f4dac9954884ece0b064a75dfacf90bdda166b))
- The LineTo 28-bit limit check is taken out again until the older far-line test agrees with it ([eb959fd678a](https://github.com/nitroos-org/reactos/commit/eb959fd678af2e7db2347d7b81a2d018fcada89e))
- DeleteIPAddress with a context wider than 16 bits no longer removes another address ([cd38fb30244](https://github.com/nitroos-org/reactos/commit/cd38fb30244608dec85c409443531787798ad54d))
- LineTo with a solid pen fails with invalid parameter when a point reaches the 28-bit coordinate limit ([230e1611840](https://github.com/nitroos-org/reactos/commit/230e161184099bdf909255df9295475ed0404024))
- NtGdiPolyPolyDraw last errors and counts ([98b9bf3c9a1](https://github.com/nitroos-org/reactos/commit/98b9bf3c9a154f968fccd8495bec9cba29566b85))
- CompareString no longer finds a digit of another script equal to the ASCII digit of its value ([08d111fa3fb](https://github.com/nitroos-org/reactos/commit/08d111fa3fbcfe8a6c69dee6227c62e2daadd4c5))
- NtUserEnumDisplaySettings mode -3 gives the current width, height and frequency ([0cdb0eb41b2](https://github.com/nitroos-org/reactos/commit/0cdb0eb41b215811b36ecdb8ae9eeb29c89657d6))
- ShowCaret draws the caret at once, so it is back when a paint ends and not one blink period later ([886538896b4](https://github.com/nitroos-org/reactos/commit/886538896b42f3fd28e3a76445964e701dba96cf))
- A popup that closes a loop of menus or makes a chain of more than 23 popup links is refused ([4c7401c9d02](https://github.com/nitroos-org/reactos/commit/4c7401c9d022abcda36b5308776edd84dd41c083))
- NtGdiPolyPolyDraw reports an invalid device context before a bad count and sets the measured last errors; NtGdiSelectBrush refuses a handle that is not a brush ([a9eba222d18](https://github.com/nitroos-org/reactos/commit/a9eba222d18679b588d36a001bff8b7dc20efaec))
- The shell hook flood test counts only messages about its own windows past the limit and logs every other one ([fcb788e4d14](https://github.com/nitroos-org/reactos/commit/fcb788e4d14fdfb1ad04e3fbf7b26fa0f810909b))
- The kernel walks of a submenu tree are bounded in depth and in number, so a deep chain or a loop of menus no longer overflows the kernel stack ([952f8440ffb](https://github.com/nitroos-org/reactos/commit/952f8440ffbf8c9baf5627a3597a64927ca4c12d))
- The device tree keeps its reference on a device until its node leaves the tree and its links are read under the tree lock; a keyboard layout file whose data overlaps a rebased pointer is refused ([0a40f78c1e8](https://github.com/nitroos-org/reactos/commit/0a40f78c1e80951d825f7d3bdc700f2b51bc40ab))
- A fault in a keyboard or mouse hook procedure reaches the unhandled-exception filter like the other hook types ([013864af339](https://github.com/nitroos-org/reactos/commit/013864af33928c65ddb4f6c4dab5b873ee4529a5))
- FillRgn with a given brush no longer keeps the palette of a DIB section alive (one block leaked per call) ([04070096a86](https://github.com/nitroos-org/reactos/commit/04070096a86eb2a8dcb2d6253b9f671e8cecd18a))
- The window list of EnumWindows and EnumChildWindows is built without recursion ([ea451bafb65](https://github.com/nitroos-org/reactos/commit/ea451bafb659f43d681c3fb223079f752c3f7d52))
- A failed compile of the Direct2D built-in shaders is not remembered for the life of the process ([2b16a427af0](https://github.com/nitroos-org/reactos/commit/2b16a427af09f720c61ceabaae96b42a3c0664d5))
- Unloading dwrite.dll no longer frees the system font collection twice ([91a44c45244](https://github.com/nitroos-org/reactos/commit/91a44c45244e696faf14c5120ee7fe7f2a13c109))
- Moving a window subtree does not recurse per level ([b5992a0b5f2](https://github.com/nitroos-org/reactos/commit/b5992a0b5f2fdcfc01b0ee5b580408086c7eed3b))
- A screen DC of a desktop without the input does not read what a program of another such desktop drew ([1703bf77234](https://github.com/nitroos-org/reactos/commit/1703bf772347f78941f797657397fe848db9dc43))
- NtContinue of a 32-bit context that names only some register groups keeps the SSE registers of the program ([99fac20b280](https://github.com/nitroos-org/reactos/commit/99fac20b28052ed6f9b49203cf378c8233c5bc3f))
- Card back 1 of both deck sets shows NitroOS art (was the ReactOS logo; display only) ([3be633a8352](https://github.com/nitroos-org/reactos/commit/3be633a8352d6e7c4d9faed3a72fa55e7665e6aa))
- The font record written to an enhanced metafile no longer carries bytes left on the stack ([9f828969866](https://github.com/nitroos-org/reactos/commit/9f828969866e184479d9797ff1b9b01add979955))
- The default glyph of a linked font chain is looked up in the face it is drawn with (text in a symbol font measured and drew differently from run to run) ([18bee512b36](https://github.com/nitroos-org/reactos/commit/18bee512b36bf7891c8d4a9fc6da829c46213cc9))
- A test of the shell hook notifications under a flood of windows ([d62374b0b54](https://github.com/nitroos-org/reactos/commit/d62374b0b54c521b31f85d91a2dba94dcbd80ca0))
- A fault inside a hook, WinEvent or send-callback procedure called back from the kernel reaches the unhandled-exception filter and ends the process instead of being swallowed or caught by the handlers of the interrupted code ([083f69f0d5f](https://github.com/nitroos-org/reactos/commit/083f69f0d5f419d7efbe11e871c3e1394f105a92))
- GetPaletteEntries no longer returns the internal in-use mark of a palette entry ([e11318cfe0c](https://github.com/nitroos-org/reactos/commit/e11318cfe0c16187ab5d0c24b8e07867e9c15ca2))
- The taskbar drops the buttons of windows that no longer exist when the shell hook messages for them were lost ([06f91150f1a](https://github.com/nitroos-org/reactos/commit/06f91150f1a9bfa8b154b0b29c88777ba2f411c7))
- An owned window keeps its owner while it is destroyed (WM_DESTROY and WM_NCDESTROY see the owner) ([a6402027490](https://github.com/nitroos-org/reactos/commit/a6402027490da3638a73813353912ef7917110ac))
- Out-of-order data cut at the window edge does not take over a queued FIN (no data accepted past the receive window) ([31dbe37d12e](https://github.com/nitroos-org/reactos/commit/31dbe37d12e17355ee2c4e6d03c9952841800835))
- The layered data of a window is freed when the window is destroyed ([4ccc91807f0](https://github.com/nitroos-org/reactos/commit/4ccc91807f0c90a3c85740ebb5ec7fe1b520d568))
- SetPixel for a point outside the bitmap of a memory DC fails instead of reporting a colour ([751b97e99c3](https://github.com/nitroos-org/reactos/commit/751b97e99c3666f7f404adcecdff9660d9676907))
- The backdrop of a glass window is taken for its new place before the window is moved (a moved glass window showed its own old pixels behind it) ([39c9a688522](https://github.com/nitroos-org/reactos/commit/39c9a6885224a17045853077618e062f3ad6de61))
- A DIB section put on the clipboard as a bitmap is kept as a copy (another program pasted wrong pixels, or nothing after the owner ended) ([f426bac1f7a](https://github.com/nitroos-org/reactos/commit/f426bac1f7ab12a2e5e860c586b58024e6941356))
- A system timer message carries a token that names the timer, not the kernel address of its routine, and is taken only if the system posted it (a forged message could run the caret, menu or tracking routine of a window early) ([9e2f8e10b67](https://github.com/nitroos-org/reactos/commit/9e2f8e10b670082ea36d8686f6ea46ee71e39b6a))
- A DXGI surface whose DC was only read (released with an empty dirty rectangle) keeps its texture instead of uploading it again; a Direct2D DC render target presents a frame faster ([6f68128df4c](https://github.com/nitroos-org/reactos/commit/6f68128df4c9f472c9cbb7a0505bc5845c99e26b))
- Direct2D: fills into a compatible bitmap render target are held back and drawn together, the colour of a solid fill travels in its vertices, constant buffers are written only on change, draw data goes through one dynamic buffer per render target, and the end of a draw flushes the device context ... ([974f465cdfe](https://github.com/nitroos-org/reactos/commit/974f465cdfec6117ee3d065f84efdcf8317e8d1a))
- SelectClipRgn and SetWorldTransform start with a hot-patch prologue (a program that hooks them crashed); a file rewritten by an installer patch keeps the access rules of the file it replaces; ITextPara::GetAlignment is implemented ([0fe2b5f4d2c](https://github.com/nitroos-org/reactos/commit/0fe2b5f4d2cc15ab6688431d854788a8352498ed))
- A folder window no longer leaves its address bar item lists, menu button data and start parameters allocated in the shell ([cb543d4564e](https://github.com/nitroos-org/reactos/commit/cb543d4564ede7b5cf60a024ea76f36c041b9faf))
- A line position exactly half way between two pixels takes the smaller coordinate; cosmetic user styles with an odd number of segments alternate; a display request for no entries succeeds and the index of a name prefix is returned ... ([a21e1e63e78](https://github.com/nitroos-org/reactos/commit/a21e1e63e78ea4bf15974f4bf46d4fb8eea03b77))
- A path is widened with fewer allocations and trigonometric calls, and the kept polygon edge buffer is freed when the driver unloads ([a3abdf1e9e3](https://github.com/nitroos-org/reactos/commit/a3abdf1e9e33ea6b321e4dedc8d2f5fe5b021833))
- The outline of a hollow ellipse drawn with a one pixel pen is a thin curve with the recorded shapes ([f5df50b688b](https://github.com/nitroos-org/reactos/commit/f5df50b688b312768aa96e4e37aa2ca15eed2b36))
- NtUserLoadKeyboardLayoutEx reads the descriptor of its layout name from user memory once and probes the whole buffer it describes ([c2aa169dc3a](https://github.com/nitroos-org/reactos/commit/c2aa169dc3a3aecb2db7d0e891154ab4f3f5fef4))
- An account added by NetUserAdd with flags that name no account type stays a normal account, so the display list shows it; SamQueryDisplayInformation clears its output buffer before the call, which failed with an access violation in some processes ([6b77ea6a7b8](https://github.com/nitroos-org/reactos/commit/6b77ea6a7b8a5dc7383a901683a5baf3c038da8e))
- The segments of the cosmetic dash styles are units of three pixels and a one-segment user style draws and skips alike; a test for lines with a far end point ([594b76d7598](https://github.com/nitroos-org/reactos/commit/594b76d7598e48a0bc3638bb69367d0d71075245))
- The tray pager fails cleanly when its toolbar cannot be created; a failed display device creation gives the driver back; clipboard data copied for a program is kept and freed with the clipboard's data instead of once per call ([65bff9626dc](https://github.com/nitroos-org/reactos/commit/65bff9626dc1f4484c57a26be28a1f56b49de5c1))
- Cascadia Mono (SIL OFL 1.1, unmodified) is shipped and is the default font of Notepad; a request for Consolas resolves to it ([267507295ef](https://github.com/nitroos-org/reactos/commit/267507295ef41720950fcbf6ee857446a8472e78))
- Fa-IR and th-TH dates with an explicit format string use the default calendar; NetQueryDisplayInformation returns users, machine accounts and groups; a tracked menu keeps the foreground, so a menu of another process does not end it ([d2774c67b1e](https://github.com/nitroos-org/reactos/commit/d2774c67b1eed799cdff13ed8a09a5d6fd1bbff0))
- A failed SetClipboardData frees the clipboard data object again on i386 Release builds (the argument copy moved out of the function, where the compiler had dropped the test) ([a7e87e09f89](https://github.com/nitroos-org/reactos/commit/a7e87e09f895c68418c27f5e32c460d99b11de0a))
- Wide-pen ellipses, arcs and curves fill in about half the time (the polygon edge buffer is kept between calls), ping -f and IP_DONTFRAGMENT set the flag on the wire, and the ntfsng debug statistics no longer lose updates ([1323624c7c3](https://github.com/nitroos-org/reactos/commit/1323624c7c306dc058128f2ba0761127eddfe163))
- Win32k frees the window list of a metrics change, the list of a shutdown query and the copy of a debug hook when the thread ends inside the callback ([fb267e53d03](https://github.com/nitroos-org/reactos/commit/fb267e53d0348305309420a917063a0f5fb0885b))
- Menus of two threads are tracked independently, a hidden glass window takes no snapshot of the screen, and every startup desktop pin of a process is released ([2ee5cd08347](https://github.com/nitroos-org/reactos/commit/2ee5cd083479c9c06aeb729a0420b6f35c5c0198))
- GDI fixes: a filled shape drawn with a pen of 2 or 3 pixels has no unpainted pixels between fill and outline, ExtTextOut without a rectangle passes none, GetRealizationInfo updates the shared font cache only for a font the caller can lock, an RLE run of 255 pixels is padded correctly ... ([3829dfc2484](https://github.com/nitroos-org/reactos/commit/3829dfc2484f5a16d1c3b025505a6ace5e8beb78))
- On x64 processors without XSAVE every user thread keeps its own x87 and SSE state across context switches (it was inherited from the thread that ran before, in any process); a test that each thread and process sees only its own floating point state ([3de6789a798](https://github.com/nitroos-org/reactos/commit/3de6789a798de25351ea15c2f4bb6eda3a0cfc39))
- Disk Management keeps the table places of existing GPT entries when it writes a layout, an ellipse without a pen is filled like on Windows for boxes up to 16384 pixels, Pie and Chord lines end on the ellipse ([c7dcf32cd69](https://github.com/nitroos-org/reactos/commit/c7dcf32cd69a6fb5bada5323b28391f83abab771))
- Features checks the free space and the memory an entry needs before running its installer and says what is short, the desktop checks saved icon positions against their size before reading them, the PS/2 keyboard driver takes power keys out of its buffer and never reads before an empty buffer ([116af18d67b](https://github.com/nitroos-org/reactos/commit/116af18d67bc136f828eeaf507b38a6c164b740b))
- The PS/2 keyboard driver keeps keys that arrive while earlier keys are being handed over and no longer writes past a full buffer, certutil -hashfile works and takes an algorithm, the desktop keeps free icon positions and the Auto Arrange choice ([99a5a92fa3a](https://github.com/nitroos-org/reactos/commit/99a5a92fa3a9d80712adf1a19d20789fc225c964))
- A translucent popup shown again (Firefox panels and menus) shows what is below it instead of black, and a glass or layered window on a desktop without the input takes no picture of another desktop ([39fb1a62281](https://github.com/nitroos-org/reactos/commit/39fb1a62281c3fd18e92ad0346cd8962b73eae30))
- Small visible fixes 2 (the Start menu no longer leaks fonts per use, net stop takes /Y and display names, the welcome screen hides the install topics off a CD, the first-start installer leaves a program the user installed elsewhere alone) ([3d1d426690d](https://github.com/nitroos-org/reactos/commit/3d1d426690d0e79a30f9e81b021fdacb0934af35))
- A program that needs the browser engine when it is not installed gets an offer to install it (the Adobe download manager showed a blank window on a default install) ([c141b51027d](https://github.com/nitroos-org/reactos/commit/c141b51027d73deebf1c1f4b1fb5fcd8b795ba5f))
- The Windows 10 compatibility layer reports the build of the system itself (an installer started from Firefox was told build 18362 and refused to install) ([355f5d68464](https://github.com/nitroos-org/reactos/commit/355f5d68464b8a50f52300ffd705577c5e07f988))

</details>

<details><summary>Console/csrss (46 fixes)</summary>

- Console: seven behaviours (history limits, history shrink, negative window origin, window size at start, buffer raised to the window, recall position, read region outside the buffer) ([fa4cf7b1c06](https://github.com/nitroos-org/reactos/commit/fa4cf7b1c06bb25185ccba7af3d00aa2716dbb97))
- Consrv: an ANSI console read ignores initial characters, with a kernel32 test ([255fc8e2ab9](https://github.com/nitroos-org/reactos/commit/255fc8e2ab90bed602a4270384c8ed49614e59e2))
- Cmd: a parse error in a batch file names the token left over and stops cmd /c (measured on Windows 10) ([7f759327439](https://github.com/nitroos-org/reactos/commit/7f75932743906b421ebb3bd83e4ff3ca307f48df))
- Consrv: the command history position stays on an entry and the count of history buffers is exact ([8ea4d67a5ac](https://github.com/nitroos-org/reactos/commit/8ea4d67a5ac34ede0ae4f6b9b7a9b3c98db7adda))
- Cmd: call with a first token that is not a command ([16f87c4d74b](https://github.com/nitroos-org/reactos/commit/16f87c4d74b1ce1093b49920f94529fd01eee46e))
- Cmd: a quoted directory in PATH is found, and call runs a program of that name before the internal command ([f11bfab6e6b](https://github.com/nitroos-org/reactos/commit/f11bfab6e6baa1e4c3b23aa126bacdde947c2a23))
- Cmd: move decides other volume by the volume of the target path ([9d4cfae22d4](https://github.com/nitroos-org/reactos/commit/9d4cfae22d47685cc8c42823b295c44bfdba7888))
- Cmd copy keeps the destination file until the copy has succeeded ([9603bf1853f](https://github.com/nitroos-org/reactos/commit/9603bf1853fc3a80c44859d1df88d1afd76835b1))
- Mode: set and show the console size when the output is redirected ([0ffb2280778](https://github.com/nitroos-org/reactos/commit/0ffb228077845039d2331d086b0d205af3607ab9))
- Cmd: dir column list with names wider than the line adds no line ([e47ea82fa3c](https://github.com/nitroos-org/reactos/commit/e47ea82fa3c83414d256998f7a1ad68fdfc3fb32))
- Cmd: dir wide list and dir /s groups, the copy question and joined copies ([90aef7630ea](https://github.com/nitroos-org/reactos/commit/90aef7630ea99d83fa28a02da82c7d2b739ad198))
- Cmd: move does not move a directory to another volume and keeps what is at the destination ([9bfa2ad5585](https://github.com/nitroos-org/reactos/commit/9bfa2ad55853a1dbec03803fdaeced93e9d935e1))
- Cmd: copy with joined parts and a destination that is one of them, dir footers per directory, blanks of a pipe side ([474dfc97110](https://github.com/nitroos-org/reactos/commit/474dfc971104afea0409637b8f5df9129ca3ddf0))
- Cmd: move says how many files it moved and why one failed, dir looks at every entry first and says File Not Found once ([bbc6b0f93a7](https://github.com/nitroos-org/reactos/commit/bbc6b0f93a725b3c9284fc86b3a4719df0292506))
- Cmd, find: type and find of UTF-16 text, dir and move of a path that is not there ([eed592f6963](https://github.com/nitroos-org/reactos/commit/eed592f6963a72e3d9d5453f79af8360f58d65f6))
- Cmd, more: line ends of more, ASCII mode of a joined copy, copy onto a read-only, hidden or system file ([977ce11d24a](https://github.com/nitroos-org/reactos/commit/977ce11d24a8c0daff02c02700ae7653ae93eaa7))
- Cmd, more: copy, more and type of a file with a locked byte range, a missing or a held part ([011ebca0f49](https://github.com/nitroos-org/reactos/commit/011ebca0f4930e314338965bb445dc4c266a1a4b))
- Cmd: type reports a read that fails part-way ([8460ee2c910](https://github.com/nitroos-org/reactos/commit/8460ee2c910a223b9eed24b8c3da99fd0477dc0b))
- Cmd: FOR /?, IF /? and REM /? can be followed by an operator ([f75d28abc43](https://github.com/nitroos-org/reactos/commit/f75d28abc439853bb58c32107ddc111cd475ae25))
- Cmd: the help of the built-ins ends with exit code 1 and leaves ERRORLEVEL alone; SETLOCAL /? and ENDLOCAL /? print a help text ([3d4696ae39b](https://github.com/nitroos-org/reactos/commit/3d4696ae39b686d4364f8107aae3d5711bf5839b))
- Cmd: CD /?, CHDIR /? and POPD /? end with exit code 1 ([7eec817e949](https://github.com/nitroos-org/reactos/commit/7eec817e949e10deb93324ce25bcfd0a5fe1c95a))
- Cmd: PUSHD /? ends with exit code 1 ([0fc80592fbc](https://github.com/nitroos-org/reactos/commit/0fc80592fbc9e5feeceead44e11ee9d56a58ac6d))
- Cmd: cd with a quoted empty name followed by blanks prints the current directory, pushd refuses a slash outside quotes ([980382a9614](https://github.com/nitroos-org/reactos/commit/980382a96147464d69c1e408e64b6744bb1cb008))
- Cmd dir labels junctions, directory symbolic links and file symbolic links by their tag and shows where they point ([edd4385c2f8](https://github.com/nitroos-org/reactos/commit/edd4385c2f8f068cd0343a130f11e3bb7e9610f6))
- The console keeps the buffer width a program set right at its start, and paints and copies take only cells inside the screen buffer ([1dd57e0e327](https://github.com/nitroos-org/reactos/commit/1dd57e0e327629cdb76998917cdd8b883c510262))
- The console raises its window events (caret, region, simple update, scroll, layout, start and end of an application) to WinEvent hooks while a hook is installed ([9b559b67b02](https://github.com/nitroos-org/reactos/commit/9b559b67b02e04405029cba7f98c43bf4f92c2f2))
- The console re-wraps its text when the buffer width changes and the buffer follows a narrower window; a width a program sets is kept ([dbd15c9929e](https://github.com/nitroos-org/reactos/commit/dbd15c9929e6399075ce64af87ba5df66e00e338))
- The console fills with full-width characters: two cells for each, none across a row end ([d59c0bb8b09](https://github.com/nitroos-org/reactos/commit/d59c0bb8b09a4c09126fe9e7d7669fe5b75ba192))
- The console screen buffer width follows the window when it gets wider, with one resize event ([634a48afbee](https://github.com/nitroos-org/reactos/commit/634a48afbee082aa320bd113e5804955eec3dcb0))
- Console full screen keeps the display mode; the screen buffers and the window follow the screen with one resize event each way ([dafa88ed488](https://github.com/nitroos-org/reactos/commit/dafa88ed48833d033f0345549bded9d53f8bd43c))
- A console cell write that starts outside of the screen buffer fails with ERROR_INVALID_PARAMETER ([80e7f2294d9](https://github.com/nitroos-org/reactos/commit/80e7f2294d9a4abfc639b2dc9d90c33a5e75abe1))
- A console write of any size writes all of the text or cells; a two-cell character moves the column by two in the console server ([2e2cb923a71](https://github.com/nitroos-org/reactos/commit/2e2cb923a717b492558f803b72fe22d42999a56c))
- A console read or write with a buffer the caller cannot use fails with ERROR_NOACCESS, without an exception; a refused read takes no input ([343f5bfe836](https://github.com/nitroos-org/reactos/commit/343f5bfe8366d03f4083c3f4f4b4bed5fd057411))
- A 32-bit program reads 64 kB and more from the console; a faulting caller buffer no longer leaks the transfer buffer ([2cbd22a241c](https://github.com/nitroos-org/reactos/commit/2cbd22a241c0ec6fdf592f0bb6329e3a8ebb3299))
- Console handles are backed by a waitable object, so a program may wait on its default standard input; handle-list test follows the measured behaviour ([9b43756c67c](https://github.com/nitroos-org/reactos/commit/9b43756c67c6a31228c4a4de423cd6fe6759e9e6))
- A console read with a buffer of 64 KB or more returns what fits instead of failing with error 8 ([705dc446da0](https://github.com/nitroos-org/reactos/commit/705dc446da0608e7d48c27092ef3e1633d3d0f70))
- Cmd start /min passes the minimized-without-focus show value and start without a switch sets no show flag ([2c3c52005be](https://github.com/nitroos-org/reactos/commit/2c3c52005be110adada9f6cfb85452650a427b88))
- Cmd dir ends with exit code 1 when nothing matches and accepts /A:L ([43e060a74b0](https://github.com/nitroos-org/reactos/commit/43e060a74b0423b8df6566c3739448a6d73532a9))
- The view of a console is never larger than the largest console window it reports (a cold-start race on small screens made the first resize back fail) ([bf1337b5a0a](https://github.com/nitroos-org/reactos/commit/bf1337b5a0a023efc15c89bf8b56bd0530edcbf3))
- The SetConsoleWindowInfo test restores the starting window within the largest window the console allows ([c4ffb9c6f9e](https://github.com/nitroos-org/reactos/commit/c4ffb9c6f9eb19d6d09509a28a00eb6d4ac5dcfa))
- SET /P and the other line prompts of cmd read one line of a redirected input and stop at its end (a second SET /P of the same file saw nothing) ([41095f793d0](https://github.com/nitroos-org/reactos/commit/41095f793d0d50d6c6a95606c63d60aa0f163aca))
- The console driver carries the requests of a console between its clients and its server, so a program started with a pseudoconsole gets a console of its own served by its host; with the limits and refusals of its design ([43c3b0d62f2](https://github.com/nitroos-org/reactos/commit/43c3b0d62f2556363f9bf6ee248156d0c5279774))
- My Computer gives a drop target that refuses every drop; a boot entry that was copied and whose path alone was edited starts the partition its path names; a console switched to full screen on a display with a single mode covers the screen ([c56bf3b92a3](https://github.com/nitroos-org/reactos/commit/c56bf3b92a38c07e297a61ee1870fb78738a7e68))
- The LocalService and NetworkService profiles are created below ServiceProfiles in the system directory, an expandable Path value of the user environment key is expanded before it is added to the environment, and a console logon gets HOMEDRIVE and HOMEPATH ([c1120d13a9c](https://github.com/nitroos-org/reactos/commit/c1120d13a9cfdf89048c82d6e1db399e91bb8147))
- A pseudo console wider than 120 columns and lower than 30 rows starts (the VS Code terminal in a maximized window), OpenFileById opens files by identifier, a compatibility layer of the database is not passed on to child processes, ExtCreateRegion with a transform gives the right shape ([d9c2f580c98](https://github.com/nitroos-org/reactos/commit/d9c2f580c985eaf0244614b97f6c1182c18372ea))
- Small visible fixes (the feature manager runs without a console window during Setup, the 32-bit About box has its banner and owner, type-ahead in a very large folder, "1 file found", a stretched wallpaper is remade after a display mode change) ([ff00f251d14](https://github.com/nitroos-org/reactos/commit/ff00f251d1412e2f153ea4077783044f769c54dd))

</details>

<details><summary>WoW64 (26 fixes)</summary>

- Wow64win: CallNextHookEx of a WH_CBT create hook passes a record without a CREATESTRUCT on ([e5154c08ced](https://github.com/nitroos-org/reactos/commit/e5154c08cedd92431bb27c048edb6d2e676a2e9d))
- Rtl, wow64: Debug builds print no line per activation context call and one line per failed WoW64 service and status ([997c8b7aa74](https://github.com/nitroos-org/reactos/commit/997c8b7aa74829239c620e35acc8c7567eb07f72))
- Ntdll, ntoskrnl, wow64: NtSetInformationVirtualMemory and three more Windows 10 services and exports, statuses ([4930be701bf](https://github.com/nitroos-org/reactos/commit/4930be701bfd1ad12956a22cf63e2b295fb61cc4))
- Win32k carries the buffers of control messages to a window of another process as kernel copies, also in the query loop of BroadcastSystemMessage, and refuses the ones it cannot carry; BroadcastSystemMessage works from a 32-bit process ([d32838a7370](https://github.com/nitroos-org/reactos/commit/d32838a7370eb9881c8626a063af35ed41ede485))
- WoW64: CallNextHookEx from the last WH_CALLWNDPROC or WH_CALLWNDPROCRET hook of a 32-bit thread works instead of failing with error 120 ([63517e20aaf](https://github.com/nitroos-org/reactos/commit/63517e20aaf7caebf6ae4f3311ad609826e10e31))
- SysWOW64 gets the 32-bit builds of thirteen command-line tools that Windows has in both system directories ([92833d24e3f](https://github.com/nitroos-org/reactos/commit/92833d24e3f7d5af481fb2557d66edad40b73e60))
- 32-bit processes can query eight more system information classes that hold no pointers (they were refused as not supported) ([0049e4d9199](https://github.com/nitroos-org/reactos/commit/0049e4d9199db03f4719b0d36bb4a77385a7de5b))
- A 32-bit program can call the three object audit alarms and the device wake up services ([30df3612cf6](https://github.com/nitroos-org/reactos/commit/30df3612cf6ba576a3a3c2b90cdd458607a7460d))
- The 32-bit winmm test program is on images with SysWOW64 ([48df46762f5](https://github.com/nitroos-org/reactos/commit/48df46762f59e0f50b887b577b7708edccca3cd8))
- A 32-bit program sees and plays the wave, midi and mixer devices of the 64-bit system; ACM codecs are registered (the enumeration of Drivers32 stopped at the first longer name) ([f62eb55d1e0](https://github.com/nitroos-org/reactos/commit/f62eb55d1e0d70fdf0b721ee3f5a7f831272a773))
- The wow64 test programs are real 32-bit programs in the amd64 image; a 32-bit caller can list the process ids of a job and query open subkeys in its registry view; test corrections ([399c43aabbb](https://github.com/nitroos-org/reactos/commit/399c43aabbbdf956d04cae1943fa17589d698f35))
- A 32-bit program can call thirteen more system services (execution state, system time, power state, UUIDs, process and thread walkers, firmware variables, audit alarms) ([09cc5828e8b](https://github.com/nitroos-org/reactos/commit/09cc5828e8b2489f4488596a18f924ab2f86aaf0))
- Ten more process and thread information classes answer a 32-bit program with the status ([fda0d2e61af](https://github.com/nitroos-org/reactos/commit/fda0d2e61afd9945520cb4bda3ab88c19e3eb7c0))
- A 32-bit thread that overflows its stack at the commit limit gets the stack overflow exception too ([9233c908322](https://github.com/nitroos-org/reactos/commit/9233c90832228ba1c0e9c1419dfab5ec647dcf64))
- A 32-bit rundll32 given a 64-bit dll hands the command line to the 64-bit rundll32 ([9f235ba6d37](https://github.com/nitroos-org/reactos/commit/9f235ba6d377853d97e81791dc4ffed69221281a))
- Context requests of 32-bit threads are answered during exception, APC and callback transitions, and a context write is no longer half applied on the exception exits ([236ea40415d](https://github.com/nitroos-org/reactos/commit/236ea40415d910ba521e5082e4b5f8791789912a))
- A 32-bit program fails to start with a bad-image status on a system without the 32-bit system files instead of ending silently ([9dd404e78c7](https://github.com/nitroos-org/reactos/commit/9dd404e78c7f15d540f4b91f689f718f3f580c63))
- Context requests of 32-bit threads are answered in more states (a running thread is asked again for a bounded time instead of being refused; a write at the start of an exception delivery goes into its frame) ([d3a8ec5fb7e](https://github.com/nitroos-org/reactos/commit/d3a8ec5fb7ece3951e982c2232fe3da7a8ff48ac))
- A 32-bit process does not load a DLL of another machine (WoW64 loader checks the machine itself) ([2b35955caf0](https://github.com/nitroos-org/reactos/commit/2b35955caf061cb08c7c7bd1cad46f67e8d890f3))
- SetWinEventHook works for 32-bit programs on the 64-bit system (the call failed with error 120) ([dac19388402](https://github.com/nitroos-org/reactos/commit/dac19388402ef5a27a8bbb511f8eaf29bc79aae2))
- A process may hold many more pending service notifications (the old limit of 256 stopped programs that watch every service); a 32-bit program can set a thread ideal processor with a processor group ([dcf91078b83](https://github.com/nitroos-org/reactos/commit/dcf91078b833401f15529af745b84b404dcaa2f8))
- The debug API test debugs a 32-bit program from a 64-bit debugger and expects the measured event sequence at the end of a process ([e22310550a3](https://github.com/nitroos-org/reactos/commit/e22310550a3e6dbdfa8307b33151b0484f3084d3))
- I386 GCC Release code is built with -fno-tree-dce, so the compiler no longer removes tests of call results that follow an exception-handling block (the 32-bit programs and libraries of the 64-bit system included) ([2f0017bb372](https://github.com/nitroos-org/reactos/commit/2f0017bb372c9d46505dc6ba24e0eb09c6c0d81d))
- An accepted socket reports only FD_WRITE to WSAEventSelect; a 32-bit thread that has not run reads the selectors of the 32-bit environment; a plain WMI class read returns the ValueMap qualifiers ... ([f1ace5d29da](https://github.com/nitroos-org/reactos/commit/f1ace5d29da2e1b11f913f2fd8323f417836b8c7))
- A thread of a 32-bit program reserves 384 KiB instead of 1 MiB for its native stack, so a 32-bit program can create about a quarter more threads ([38cf0337556](https://github.com/nitroos-org/reactos/commit/38cf0337556761d2da67d67e83bdf1ad9e6ed8e8))
- Delta patches of 32-bit programs apply (code walk and relocation table), and the installer does not patch files it did not write (the Adobe Acrobat Reader package installs) ([0b6087a75ad](https://github.com/nitroos-org/reactos/commit/0b6087a75adc6529129fef282f9696206c44f929))

</details>

<details><summary>Networking (55 fixes)</summary>

- Ws2_32 test: the loopback echo row allows the two chunks its counters are read apart (test only) ([90319c9dcac](https://github.com/nitroos-org/reactos/commit/90319c9dcac6d1ecfb8594ebb12a614d95838708))
- Afd: a reset that fails the window send is reported when no receive is posted ([5a9d9ae6db8](https://github.com/nitroos-org/reactos/commit/5a9d9ae6db8f0c7f14bafd565b0e9ed30be753c6))
- Afd: the connect of a ConnectEx outlives the thread that issued it; a completion without the socket lock keeps its request ([34ccd8c45ba](https://github.com/nitroos-org/reactos/commit/34ccd8c45ba25c4dcf6d2de4362785c78be05a51))
- Afd: a connection that failed is writable also when its send buffer was full ([796fc56b5b0](https://github.com/nitroos-org/reactos/commit/796fc56b5b0adff88dbd11c84841cba7e5fd2d75))
- Afd: a blocking send that fits the send window completes at once; TransmitFile still completes when its data is delivered ([1a338018788](https://github.com/nitroos-org/reactos/commit/1a3380187886c653597d09b8ccbc8a7155d3f42c))
- Afd: the receives of a stream socket belong to no thread, so a socket keeps receiving after the thread that read, accepted or connected ends ([296c5316b3c](https://github.com/nitroos-org/reactos/commit/296c5316b3c27e517ef3ce68bde3f50f80a1025a))
- Tcpip: data inside an announced window is taken until the receive memory limit; test of paused readers on many loopback connections ([b8274f213db](https://github.com/nitroos-org/reactos/commit/b8274f213db94bcac337c8513957242bda5e555f))
- The bytes of a stream send reach the peer when the sending thread ends or the socket is closed right after the last send ([4044932d6e8](https://github.com/nitroos-org/reactos/commit/4044932d6e812591e20bd1aa777d24acd753455e))
- Each adapter sends its DHCP messages through that adapter (IP_UNICAST_IF for IPv4 datagram sockets) ([f7e967b4d63](https://github.com/nitroos-org/reactos/commit/f7e967b4d63bd3326679a90b8ecff6413e493620))
- The manifest the deployment writes is tied to the signed one, which opens packages with services and firewall rules to an elevated administrator ([b3e3517bc68](https://github.com/nitroos-org/reactos/commit/b3e3517bc68499b2f079f2e525421f901171de90))
- A local RPC call from a thread at identification or anonymous level fails at once instead of waiting until the server stops ([84b3c299ad6](https://github.com/nitroos-org/reactos/commit/84b3c299ad64d10bd69adada55d4536585ea53cc))
- RPC calls with Negotiate: a complete security exchange is required before a caller counts as authenticated; own credentials to another machine use raw NTLM ([7d62e786aed](https://github.com/nitroos-org/reactos/commit/7d62e786aed2d4ce9bb7c405a3ab16ea4a537193))
- Windows.Web.Http.HttpClient over WinHTTP (cancel and close races, redirect header handling, hostile servers) ([73e54db4088](https://github.com/nitroos-org/reactos/commit/73e54db40885b25e141b6a2e425f1e6c80f8d2f4))
- A socket structure stays alive while a call or a request uses it; a call blocked on a socket that another thread closes or cancels ends ([1b49db31a43](https://github.com/nitroos-org/reactos/commit/1b49db31a43c4d3a15422ed8c3e4192cb99ff6b8))
- A blocking recv ended by CancelIoEx fails with WSAEINTR; overlapped receives keep WSA_OPERATION_ABORTED ([d85b4765e0f](https://github.com/nitroos-org/reactos/commit/d85b4765e0f71ff50f044606f091fd132cdf6ada))
- WinHttpWebSocketCompleteUpgrade without a connection fails with ERROR_INVALID_OPERATION ([4e6c30ae6e9](https://github.com/nitroos-org/reactos/commit/4e6c30ae6e9bab10cb704b53c1d8e2c0d9281b7e))
- Closing a WinHTTP request or websocket handle ends a call another thread is blocked in, without closing the socket under that call ([d1b861eb8f0](https://github.com/nitroos-org/reactos/commit/d1b861eb8f02b61514062d6b9a8965ea88df808f))
- The RPC server over TCP accepts IPv6 clients and Windows-style binds, and refuses callers without authentication unless the interface allows them ([d60a85941df](https://github.com/nitroos-org/reactos/commit/d60a85941dfba84e5ba4d9551b55e0ee3a396431))
- A network redirector that reports more bytes than the caller's buffer holds fails the request instead of passing the count on ([762c934aaa4](https://github.com/nitroos-org/reactos/commit/762c934aaa4f923a0c2884d19baa7553e3396206))
- The interface name functions of iphlpapi return the error codes the existing test expects, as confirmed on Windows ([8a43d71d0a3](https://github.com/nitroos-org/reactos/commit/8a43d71d0a31e45c92898be7009ac97cefa9f400))
- Name lookups follow long CNAME chains, ask a truncated reply again over TCP and give at most 8 aliases ([597782014c2](https://github.com/nitroos-org/reactos/commit/597782014c2859c7f547e487eff0a791a7f3c7e1))
- DnsQueryConfig gives the server list, the host names and the primary domain ([e07c51f6ba9](https://github.com/nitroos-org/reactos/commit/e07c51f6ba962de02a06e6421dec90d45d7b7a1f))
- The IPv6 privacy and identifier settings are kept where Windows keeps them ([4eadc48d80d](https://github.com/nitroos-org/reactos/commit/4eadc48d80d2295a07cb28ebfb1201bd20aec12e))
- TCP bounds the memory queued for unread received data, and a waiting receive admits only data in order ([b4211d644e0](https://github.com/nitroos-org/reactos/commit/b4211d644e040666ba3b3a37621616761a4ed4e4))
- An authentication length larger than its fragment is a protocol error and no longer a huge allocation ([7df156ce8f2](https://github.com/nitroos-org/reactos/commit/7df156ce8f2f545cdc43b6042b3da09c04b38aaa))
- The RPC server checks that a bind context element lies in the packet before reading its count ([79d3ea704be](https://github.com/nitroos-org/reactos/commit/79d3ea704bef00a3945e8105d82634ab2477d3e8))
- The RPC client reads the lengths of a bind_ack only from a buffer that holds them ([3a8738638c6](https://github.com/nitroos-org/reactos/commit/3a8738638c6f757db30c8274cbb6a8ee51021f49))
- The schannel client offers the certificate of its credential when the server asks for one (RSA key used through its provider) ([14dbc09f00d](https://github.com/nitroos-org/reactos/commit/14dbc09f00dbf5c455f04481b5eca80309df85ba))
- Setting only the IPv6 DNS servers in the connection properties keeps the other manual addresses and routes ([c9e03f7eec8](https://github.com/nitroos-org/reactos/commit/c9e03f7eec84a6d18dc1f8ec7a7fbae987b4595b))
- The constant IPv6 switch of the network stack and every reader of it are removed ([2b90cbbe4b7](https://github.com/nitroos-org/reactos/commit/2b90cbbe4b7c17fb308d432a783e3db15fe2ed8f))
- An RPC named-pipe listener whose next pipe instance could not be made tries again ([89f220db213](https://github.com/nitroos-org/reactos/commit/89f220db213a3e3f43acadc66f117fe4cab0428f))
- A bind to port 0 passes over a port only when many TIME-WAITs ended on it ([06ebd625c0d](https://github.com/nitroos-org/reactos/commit/06ebd625c0dde0c01f8ed834496a63c9b59b9bdb))
- Five socket changes (connect context after a failed connect, IPv6 multicast interface index, AcceptEx address areas on IPv6, IPV6_V6ONLY on an IPv4 socket, the ConnectEx test without an adapter); each is its own merge inside ([4d89ce54302](https://github.com/nitroos-org/reactos/commit/4d89ce543027e5e1cecbb7589320285982467db3))
- Revert the exact TIME-WAIT count per remote port: the IPv6 ephemeral port row fails with it ([1e832264857](https://github.com/nitroos-org/reactos/commit/1e832264857895beeb18f00c5d5383fea3525e0a))
- The count of TIME-WAIT connections per remote port is exact (a saturated count could never go down again) ([1d991e7d6fb](https://github.com/nitroos-org/reactos/commit/1d991e7d6fbe1b54ac8bca2148029003dceb4284))
- A local RPC connection that the endpoint refuses fails at once with access denied (a sandboxed client looped for ever at full CPU) ([3ef64868815](https://github.com/nitroos-org/reactos/commit/3ef6486881571ccd1bbc8291f5c4c482f7696316))
- A socket bound to port 0 no longer gets the port of a server whose clients have just used up the port range (every connect to a new server on it failed with address in use) ([f442a69dc09](https://github.com/nitroos-org/reactos/commit/f442a69dc0941fde144cc825c6ebf7717887b864))
- Connections of an IPv4 address that is removed from its interface end instead of going on sending from it ([66d32387b3d](https://github.com/nitroos-org/reactos/commit/66d32387b3d399919558f5074d808e9a4d8a3f05))
- Urgent bytes reach the owner of a TCP socket before the data or the end of the stream behind them; senders the full loopback queue refused are let in by how long they waited ([5f21a074a2b](https://github.com/nitroos-org/reactos/commit/5f21a074a2b5bff226e5561e178e987be7009018))
- A stream socket closed right after its last send still delivers every byte: the closed socket is kept until the transport has taken its send window, for a bounded time and a bounded amount in all ([d4025f83c3e](https://github.com/nitroos-org/reactos/commit/d4025f83c3ef32cbc1e238c2c7c073c904ea38da))
- Widl reads implicit_handle and strict_context_handle from an ACF file and the RPC stubs are rebuilt when the ACF changes; the event log interface uses strict context handles ([43e68c45dfe](https://github.com/nitroos-org/reactos/commit/43e68c45dfe90c64d761dfa4e36d247aad96ff46))
- Select reports a socket writable by its send state only, and a send that cannot wait takes what fits into the send window while the transport holds an earlier send ([bbd9dca42fe](https://github.com/nitroos-org/reactos/commit/bbd9dca42fe2c48240ae6ae2e9f0ca896516e79b))
- A sandboxed local RPC server serves its next clients: the RPC runtime makes the further instances of an endpoint pipe through a server end it keeps, which only the process that made that server end can do ([058ef5e9a44](https://github.com/nitroos-org/reactos/commit/058ef5e9a449a585cf00ec39521c18a8f057d24b))
- Two fragments of one datagram handled on two processors join one reassembly instead of starting two that never complete; debug information maps the resolved source and build directories too ([2bb9c8105c9](https://github.com/nitroos-org/reactos/commit/2bb9c8105c90cb97a1eacbf9ff215da7006443de))
- A do-not-fragment echo request larger than the loopback MTU is answered over the loopback interface; SetForegroundWindow fails while another thread of the same process tracks a menu, so the menu stays open ([fa4f7dc27c0](https://github.com/nitroos-org/reactos/commit/fa4f7dc27c0fceb7c9303eef10c6d88b84ea3bc6))
- SetServiceObjectSecurity works on a handle of the service control manager; LocalService and NetworkService services get no HOMEDRIVE and HOMEPATH and NetworkService is named as the computer; the profile folder of LocalSystem is created for SYSTEM and the Administrators only ([70d72f9ff90](https://github.com/nitroos-org/reactos/commit/70d72f9ff90e285969dc9b83d70ac47206ff70ca))
- The RPC server stub frees the block it allocates for a reference to a range-limited value, so the Plug and Play service host no longer grows with every device property read; a test remounts a UDF image 100 times ([6ff5c1e4c5b](https://github.com/nitroos-org/reactos/commit/6ff5c1e4c5b27190b053a9b333bb725e5f798e19))
- A job reports its last process only after the address space of that process is released, so a waiter on the completion port can delete the image file; the socket test waits for a refused connect before it polls ([c38b1f785d5](https://github.com/nitroos-org/reactos/commit/c38b1f785d52f5f60ccbb4db9b1a27da7e7ae9c1))
- A connection that a WSAAccept condition function refuses is reset and closed instead of staying queued ([a3c6ffedc5e](https://github.com/nitroos-org/reactos/commit/a3c6ffedc5ea8ba9bef01e73eaac90dd9834b4ee))
- Dates of fa-IR and th-TH are shown in the Persian and the Thai Buddhist calendar, and a queued connection is shown to one accepting thread at a time so that a WSAAccept condition function runs once for it ([fd06eabb38c](https://github.com/nitroos-org/reactos/commit/fd06eabb38c25780bcc40c4b834559e1a06074a0))
- A process started on a desktop keeps that desktop when its parent closes the handle right after the start, an IPv4 address is probed for three times before it is announced at link up and when it is set, the main thread of an IL-only program reports the start address it really starts at ... ([5be8e768cd1](https://github.com/nitroos-org/reactos/commit/5be8e768cd134149cf7b85290b882c681d2393a4))
- Several threads that accept on one listening socket each get a connection of their own: the driver offers a queued connection to one waiting accept, and an accept whose connection was taken asks for the next one instead of failing with a network-down error and leaving the connection unaccepted ([8a306875f40](https://github.com/nitroos-org/reactos/commit/8a306875f405d85db714f8858e3766b77868d254))
- The page free list order flag is read once per insert and a checked build verifies the colored list counts, the socket provider closes the handles a failed create or accept held ([44e60c8b6bc](https://github.com/nitroos-org/reactos/commit/44e60c8b6bc9315a9c4d2572d95f5390bc0084c2))
- TCP queues an out-of-order segment behind the last one without walking the whole queue (a flood of small out-of-order segments is about 19 times cheaper), with the same trimming to the receive window as the walk ([2de93696f55](https://github.com/nitroos-org/reactos/commit/2de93696f553a8df77cda7e40de63b5291b8b9bc))
- Explorer no longer crashes when the address autocomplete list is rebuilt while it is being read, netstat -s and -e show real IPv4, ICMP, TCP and UDP counters, the program is named NitroOS Explorer in its version resource ... ([a20984c91f6](https://github.com/nitroos-org/reactos/commit/a20984c91f63c66d89b42c8aa279f167dc944c37))

</details>

<details><summary>Audio/multimedia (3 fixes)</summary>

- The audio compression manager no longer writes past the stream header of a 64-bit caller; the MP3 codec refuses a suggestion with the same format as the source ([803822a3d74](https://github.com/nitroos-org/reactos/commit/803822a3d744b11f49aa82d08788d3ef21ed64ad))
- Avrt exports AvTaskIndexYield on 64-bit with the measured failure results ([280ff9bd33e](https://github.com/nitroos-org/reactos/commit/280ff9bd33eb4dc19d442f9a0bf982fd7281ca18))
- Small fixes measured against Windows: AvRevertMmThreadCharacteristics closes a plain handle it is given, SetProcessDEPPolicy fails with ERROR_NOT_SUPPORTED in a 64-bit process, sin and cos keep the sign of a negative zero and of a NaN on processors without FMA3 ([0d5ad62b44d](https://github.com/nitroos-org/reactos/commit/0d5ad62b44dc6a4975c2846e9dc6bad86d53b612))

</details>

<details><summary>Storage/USB/PnP/drivers (28 fixes)</summary>

- Cfgmgr32: SwDeviceCreate and SwDeviceClose exports that refuse with a documented result ([42f1aeb9d65](https://github.com/nitroos-org/reactos/commit/42f1aeb9d65a194604bcbad0eef428d7600d029d))
- Kernel32: a copy that does not fit on the volume leaves the existing target file as it was ([58a55732784](https://github.com/nitroos-org/reactos/commit/58a5573278418e4bf4d83fa08ccc789a78260f93))
- Io: a driver is legacy only for the devices its DriverEntry created itself ([e5d75446281](https://github.com/nitroos-org/reactos/commit/e5d75446281e90cac53cef9f0be1d1e01418df31))
- GetVolumePathName follows a junction or directory symbolic link to another volume and answers small buffers ([70137ef7ee7](https://github.com/nitroos-org/reactos/commit/70137ef7ee71ee140f234599e065af7b331cbc45))
- The file system marks the volume for repair where an error path leaves metadata inconsistent, and frees an MFT record whose inode allocation fails ([97de142083c](https://github.com/nitroos-org/reactos/commit/97de142083c41513c8e68f2a09c43eca0308b2ae))
- The volume check reports and repairs MFT bitmap bits set past the end of the MFT, which the Windows check reports ([aa19981536b](https://github.com/nitroos-org/reactos/commit/aa19981536b395c4a491562b0e78a786515468d9))
- Virtdisk exports CreateVirtualDisk and answers that it is not supported ([5f2a278f678](https://github.com/nitroos-org/reactos/commit/5f2a278f678fbed1af4eab3cd7adb6a0ef78bbad))
- Diskpart assign of a letter another volume holds fails with its own message and error level ([c13c57ad8f3](https://github.com/nitroos-org/reactos/commit/c13c57ad8f3b7e6bc90388d50381b449ecf4262c))
- Diskpart assign gives a letter to the volume of a disk cleaned and formatted again and again ([84dcf5dd384](https://github.com/nitroos-org/reactos/commit/84dcf5dd384d43fb77d56ae43d44a07709725fd4))
- A USB port device pulled while it is being enumerated no longer leaves its device object behind ([72a6921a997](https://github.com/nitroos-org/reactos/commit/72a6921a9979830ec9c3ae61724f06e46878d1f8))
- The length of the $MFT bitmap is kept a multiple of 8 bytes by the format tool and the driver, so the Windows disk check no longer reports volumes we format ([4437c6ed2b2](https://github.com/nitroos-org/reactos/commit/4437c6ed2b2f7fbb57c16a7cd680f964b44847c8))
- A USB disk on a UHCI controller no longer hangs when a packet lies across two pieces of the transfer buffer ([9bdcfbd7fb8](https://github.com/nitroos-org/reactos/commit/9bdcfbd7fb88203d97cfe527436ff68236ff98e0))
- The drive of an ejected virtual disc stays until the lock of its volume is gone ([7a792d81cdf](https://github.com/nitroos-org/reactos/commit/7a792d81cdfd019e524c823e6b90ce1b1bc6abef))
- The driver framework loader names its structure members as the debugger extension looks them up ([4f4fc9cbae1](https://github.com/nitroos-org/reactos/commit/4f4fc9cbae1b24dbd71a9e7d0e86230adbddf840))
- The NVMe driver does not report forced unit access on the QEMU controller, which ignores it, so a write that must be durable is followed by a flush ([271226555ff](https://github.com/nitroos-org/reactos/commit/271226555fffa99b8cf36b62a0fbc3f53dd4c663))
- A removal request holds a reference on the mounted volume device it is sent to ([63e64db507c](https://github.com/nitroos-org/reactos/commit/63e64db507c33f3a079e67cb9c7fedfbf39be73b))
- The NVMe driver completes a flush without a device command when nothing was written since the last completed flush ([f6b0b9a2270](https://github.com/nitroos-org/reactos/commit/f6b0b9a2270b322fdd396147757faa7b1249c792))
- A PnP driver started by the service manager gives up its driver object and image at the automatic unload ([c9cdc4e1b85](https://github.com/nitroos-org/reactos/commit/c9cdc4e1b85d8499c250334171ef42b37c9829e5))
- DetachVirtualDisk returns when the drive of the image is gone (the drive of a damaged image went a moment after the call had returned) ([93c047012c2](https://github.com/nitroos-org/reactos/commit/93c047012c2c5cf60e8ac85f09b0193cd06dd96e))
- Kernel debugging of drivers with WinDbg: memory reads at the first break, KeGetCurrentIrql export on amd64, type information in the symbols package, documented parameters for bug check 0x1E ([9283063e4aa](https://github.com/nitroos-org/reactos/commit/9283063e4aa51477a4d963d2d4c9beb226619fea))
- A device that its bus no longer reports stays a valid physical device object until it is deleted, so ejecting a third-party virtual CD drive through the shell no longer stops the system with 0xCA; kernel test with a test bus driver ([fabe0938b50](https://github.com/nitroos-org/reactos/commit/fabe0938b5018cab5b8ca3a659bd46331399501d))
- The virtual disc removal test tries the volume lock for a while and skips the locked case when another program holds the volume ([b3ffbd8a63f](https://github.com/nitroos-org/reactos/commit/b3ffbd8a63f5df434eaeb4feb551ed94a369d333))
- A virtual CD-ROM drive whose volume is held locked stays until the lock is gone when its owner handle closes, a delete request comes or the logon session ends, so the file system no longer keeps an unreachable volume allocated until restart ... ([f0e5d6f4c3b](https://github.com/nitroos-org/reactos/commit/f0e5d6f4c3bde3396890ef9db5e7f4d8086a85bf))
- The ext driver checks every length, offset, count and block number it reads from the disk before use (geometry, descriptors, extents, indirect maps, directories, htree, symlinks, extended attributes, journal tags), mounts 64bit volumes below 2^32 blocks ... ([69091304289](https://github.com/nitroos-org/reactos/commit/69091304289a37f898a1b539f57e7ba829bfd17e))
- Mount an ISO file as a read-only virtual CD drive (virtdisk.dll, the vcdrom driver in the tree, a Mount verb for .iso files, eject from the shell); the I/O manager frees or reuses the volume parameter block of a device and counts device and volume references consistently ([afac88e54af](https://github.com/nitroos-org/reactos/commit/afac88e54af687892d9948488328918516794158))
- A hard error raised for a mount, verify or paging request completes the request with its error and no longer leaves the mounting thread waiting for ever ([4fc768b19ca](https://github.com/nitroos-org/reactos/commit/4fc768b19ca886223a8b20264ded97f7580b1734))
- A failed remount during a volume verify no longer writes through an uninitialised pointer (system stop 0xBE or a hang when media is removed under a mounted volume) ([19f1a23acaa](https://github.com/nitroos-org/reactos/commit/19f1a23acaa13b6280dca916b6c196bdbba2b000))
- A PnP driver is unloaded only after it has handled IRP_MN_REMOVE_DEVICE (a virtual CD driver that deleted its device in the request stopped the system with 0x7E) ([cfd2bef1f44](https://github.com/nitroos-org/reactos/commit/cfd2bef1f44710fd9ffee4df88fbf1d60af23da0))

</details>

<details><summary>Shell/explorer/common-controls (5 fixes)</summary>

- Shell32, browseui: a URL parses to an item and a registered protocol starts its handler ([df277a5b362](https://github.com/nitroos-org/reactos/commit/df277a5b362c0b1eda04966f8891cd47c2130b50))
- The address bar error and the Explorer manifest say NitroOS Explorer ([fb74c2f9c2e](https://github.com/nitroos-org/reactos/commit/fb74c2f9c2e2e8fceb5a615143b6ad9b0ac9abc7))
- The worker thread of the auto-completion object no longer drops its first work when it runs before its handle is stored ([2aed30a71e7](https://github.com/nitroos-org/reactos/commit/2aed30a71e7f3938385e60cf349e7352a764b56d))
- IDL output is rebuilt when an IDL file or header that it includes changes; the page heap keeps user blocks aligned like a normal heap block, so a program started under full page heap can grow small local memory blocks (Explorer crashed at start); a test passes its list terminator as a pointer ([955dca6fb9c](https://github.com/nitroos-org/reactos/commit/955dca6fb9c04e7e3892e1be8fbc3afb35c64bba))
- The autocomplete object stays alive while its worker thread lists, so closing the Run box while suggestions are still being collected no longer lets the thread run on freed memory ([adc05c685ec](https://github.com/nitroos-org/reactos/commit/adc05c685ec2acebc3c8d4dd2489361b40369fa9))

</details>

<details><summary>Setup/boot (13 fixes)</summary>

- Freeldr: the UEFI x64 loader keeps out of the firmware's start-up scratch memory ([833cb8bb54c](https://github.com/nitroos-org/reactos/commit/833cb8bb54c0932791d35e931a27679401281e34))
- Setup: a subset of autounattend.xml is used as the answer file; unattended setup stops before writing to a disk the file does not name ([7c2a34c93dc](https://github.com/nitroos-org/reactos/commit/7c2a34c93dcfbbf3133b5afb2a1e901dec31a1cf))
- Branding: NitroOS product name in the file descriptions of the programs and libraries ([c8a25379796](https://github.com/nitroos-org/reactos/commit/c8a25379796ead62b3db6692a7cbc54db174fec8))
- Setupapi CMP_RegisterNotification traces instead of printing a FIXME (the call is implemented) ([d0fcba7bfba](https://github.com/nitroos-org/reactos/commit/d0fcba7bfba225d3338b5b3f0b5239255ef94576))
- Stornvme consumes admin completions in its interrupt routine while the controller is re-enabled (VirtualBox EFI with an NVMe system disk hung) ([8562e93ccb6](https://github.com/nitroos-org/reactos/commit/8562e93ccb6fb2c76d8a53ba681d2217550858bd))
- Synchronisation with ReactOS master up to 9425bc51790 (2026-12-05) ([c620d11144c](https://github.com/nitroos-org/reactos/commit/c620d11144c8fabe5611f72911a75f9e2307d004))
- An unattended Setup ends as a failed install when the firmware cannot start from the chosen disk instead of waiting for a key for ever ([c07f0b2a585](https://github.com/nitroos-org/reactos/commit/c07f0b2a58588ca0e74d5819f29558a3017471dd))
- SetupDiGetDeviceRegistryProperty answers a size query for every property (required size, type and ERROR_INSUFFICIENT_BUFFER through the kernel, the service and setupapi) ([88548bf7d24](https://github.com/nitroos-org/reactos/commit/88548bf7d24dc6731c6fce57388722c056f0d724))
- The UEFI loader carries an SBAT section so that a Secure Boot shim can start it, and setup copies the shim companion files of the media next to the loader when the media has them ([49bd80149f5](https://github.com/nitroos-org/reactos/commit/49bd80149f54bc5acc2b83c538145067bd9fc567))
- Disks with 4 KiB sectors: setup installs onto them on BIOS and UEFI computers, the loader starts from them, NTFS volumes on them are formatted and mounted read-write, FAT volumes are checked in whole sectors, and the registry hive log is written and replayed in whole sectors of its volume ... ([f115e90d890](https://github.com/nitroos-org/reactos/commit/f115e90d890714c9df225b411c16c594cffc6d01))
- Page Setup no longer divides by zero when the printer reports no paper sizes (Notepad crashed on File, Page Setup); text a face lacks is drawn through font linking when the fallback face of its script is not installed (Armenian and Georgian in edit controls) ([b12f3bf68ad](https://github.com/nitroos-org/reactos/commit/b12f3bf68adac817d69c514c4cff0c393532118f))
- EnumDeviceDrivers returns in a 64-bit process, a CD-ROM drive can be enabled again after a disable, a PCI display without a driver uses the firmware framebuffer on a UEFI boot, a GPT disk that was made larger reports its new usable range, the first-boot volume growth is retried after a cut ... ([6f25a125325](https://github.com/nitroos-org/reactos/commit/6f25a1253254b55a4a996d236a273a4ae0795b14))
- The Start menu leaves out a desktop.ini that lost its attributes, the component page shows the installed size of PowerShell 7, the singular search result text in nine more languages, and symbol files for win32u and ucrtbase ([5d21d48c5f6](https://github.com/nitroos-org/reactos/commit/5d21d48c5f60ca69d67a85a43b9ff550d5ad15ed))

</details>

<details><summary>Printing (3 fixes)</summary>

- The volume check prints its KB lines on volumes with clusters smaller than 1 KB ([1060be4a5cd](https://github.com/nitroos-org/reactos/commit/1060be4a5cdb17eca22bc964c0fe1dbf71f0c4a4))
- The amd64 kernel symbol files describe the whole processor control region under the name debugger extensions read (the !pcr extension printed zeros) ([23cd0361b50](https://github.com/nitroos-org/reactos/commit/23cd0361b500ed639bf71749c2db44a81457642c))
- A wrong byte count from a network redirector fails the request instead of stopping the system, a socket that cannot be created for lack of memory no longer keeps its process for ever, the taskbar clock follows a time change at once, long polygon paths become regions in n log n time ... ([8afb01b2ec0](https://github.com/nitroos-org/reactos/commit/8afb01b2ec03b5950a2bed51691e2888178f589c))

</details>

<details><summary>Services/security/profiles (30 fixes)</summary>

- Services: request checks for the service configuration calls ([8c2884a8533](https://github.com/nitroos-org/reactos/commit/8c2884a85338966b92fd95fb901b68631ecfae1f))
- Po: the power button shuts down through Winlogon, as Start > Shut down does ([e53d24110fd](https://github.com/nitroos-org/reactos/commit/e53d24110fdd01a56c23a8c3f71f98776bf3f297))
- Services: a status handle keeps its service record referenced for the call ([4369732543d](https://github.com/nitroos-org/reactos/commit/4369732543d20a3828085fae5140220dec2f1ff5))
- Services, advapi32: status calls and the control pipe of a service belong to the process the service controller started ([9b370e545ed](https://github.com/nitroos-org/reactos/commit/9b370e545edd2fe0724ac6823262501cab997064))
- Refs: control device opens only for SYSTEM and administrators; refsutil counts directories refused with access denied ([dea8a6dffa1](https://github.com/nitroos-org/reactos/commit/dea8a6dffa11b9243232165f69b529bb03d9d93d))
- Services: a driver loaded outside the service manager is reported as running ([fa8ac632483](https://github.com/nitroos-org/reactos/commit/fa8ac632483d08fd57214c850eddbbade5391464))
- The service notification give-back test uses counts that fit a test run ([8490bb78e49](https://github.com/nitroos-org/reactos/commit/8490bb78e4958e95fe569bf914c89e3e5be27b02))
- The service manager gives status-notification registrations back at the close of the service handle and uses less memory for each; a notification handle is not accepted where another kind of handle is expected ([78ab9127dbb](https://github.com/nitroos-org/reactos/commit/78ab9127dbb695926aa4b99b475b1ce6de468c4c))
- An add whose record already matches makes the machine what the record says; services that ran are started again after a cut rewrite; rows for the shell hand-off and the record rewrite ([726f060e3bf](https://github.com/nitroos-org/reactos/commit/726f060e3bf0f6a6e646b5afacff426c1df863fe))
- Unlisted zip entries follow the measured rule; packaged auto-start services start after the registration on their own thread ([dbbd3c45360](https://github.com/nitroos-org/reactos/commit/dbbd3c45360368574927cfba346b629378a38c52))
- One global atom table per session, so a program of one session no longer sees or deletes the atoms of another ([76ab4f9715d](https://github.com/nitroos-org/reactos/commit/76ab4f9715dd1ea5951c04baf716eeaa7e606044))
- LockWorkStation locks while the empty screen saver desktop is shown ([7d3a7887f32](https://github.com/nitroos-org/reactos/commit/7d3a7887f322684ca228af545e885ff2114cd2d2))
- The 32-bit service table gets nine services that only widen a handle ([15cec2384ae](https://github.com/nitroos-org/reactos/commit/15cec2384aede3f2ee7c80bac782b9d5d2964f13))
- A logoff or lock request no longer waits for the grace period of the screen saver without a saver file ([eb550a95f8e](https://github.com/nitroos-org/reactos/commit/eb550a95f8ef18fbda73379611061bbe5f87eb92))
- The execute sequence of an installation sees the Windows version the Installer service reports ([e47a2ca1931](https://github.com/nitroos-org/reactos/commit/e47a2ca193145eba40752b8ea565e971c51d72ae))
- A user locale setting that is no locale no longer ends the logon ([8bcb6dfe348](https://github.com/nitroos-org/reactos/commit/8bcb6dfe348b27afa7f1d2caa73b536e512e9ffa))
- WTSEnumerateProcessesW gives the user SID of the processes the caller may query ([e38cb91c03d](https://github.com/nitroos-org/reactos/commit/e38cb91c03d56a23ac9041de6a9fe20544a64984))
- Remove an unreferenced old logon bitmap ([f7bcebafd5a](https://github.com/nitroos-org/reactos/commit/f7bcebafd5acf9fd007c2f2373a45c8c23ec33dc))
- A view stays mapped while a protection change of it waits for a page with the address space unlocked (the memory area was used after it had been freed) ([f81422c2c26](https://github.com/nitroos-org/reactos/commit/f81422c2c26b1dc245b9ad0e2527080875745ac8))
- The profile list entry written back for a service account names its own folder ([d2b224ebfa1](https://github.com/nitroos-org/reactos/commit/d2b224ebfa1e8d521588b18d75cf0761d933f135))
- A process in an AppContainer makes its named objects in the directory of its package (it could make none); the directory is used only when the user, the system or the administrators own it ([a71bf7cec4c](https://github.com/nitroos-org/reactos/commit/a71bf7cec4c319d190f9511129baf248c2774493))
- A logon with a user hive that holds no settings reaches the desktop and a zero-byte hive loads as an empty one; an account whose profile folder name is taken by a folder that is not its own gets a folder of its own and the other folder is left untouched ([50a8c908f60](https://github.com/nitroos-org/reactos/commit/50a8c908f6023cc4f9dfefff5c59c44b26aa08a8))
- A window timer runs in the timer pass in which it expires (a 10 ms timer ran at half its rate); the service manager leaves room for two rounds of 30000 pending notifications of one process ([34e1acb8250](https://github.com/nitroos-org/reactos/commit/34e1acb8250653712c076b7bc3fde326d9e59bf2))
- The menu loaded for the menu band of a folder window is destroyed with its toolbar (ten menus were left per folder window); a change of the time or the time zone, also the one daylight saving time makes, reaches the windows of every session ([053118cfec8](https://github.com/nitroos-org/reactos/commit/053118cfec873aa5646858f5bbbb5e3432cb1066))
- A logon after a power loss right after the first logon finds its profile again (the lost profile list entry is written back only for a folder and hive owned by the account, SYSTEM or Administrators); a profile that cannot be loaded gives a temporary profile with a notice ... ([ccf0c39eba1](https://github.com/nitroos-org/reactos/commit/ccf0c39eba16399cb144a0037b32095d1cac1597))
- The service control manager serializes controls per service process, so a service that answers a control slowly no longer delays the controls and starts of services in other processes ([2f144464d7e](https://github.com/nitroos-org/reactos/commit/2f144464d7ee2b4c20022d65fcbd521848a0a6db))
- The handle-kind test of the service control manager lists RSetServiceObjectSecurity as taking a manager handle too ([490ef3d5a13](https://github.com/nitroos-org/reactos/commit/490ef3d5a13930fb7c642271071e514e08ce7a86))
- The shell unregisters its DDE services when the session ends, so a logoff no longer leaves three global atoms behind; the LocalSystem environment names the computer as the user and the workgroup as the domain, and a recovery command of a LocalSystem service gets that environment ([fb6998d2784](https://github.com/nitroos-org/reactos/commit/fb6998d2784f9c9e50c52ef98f7d0b555d45c39a))
- Small fixes: a security database object is kept when deleting its registry key fails, an NTFS read that runs out of memory no longer marks the volume for repair, Features packages can add a PATH entry and start a per-session program at enable, and four redirector checks a mini-redirector can reach fail the request instead of stopping the system ([64c5f834c8f](https://github.com/nitroos-org/reactos/commit/64c5f834c8f5a7096dc00fbfe1655e078903505d))
- The taskbar clock and other programs learn at once that the time was set (WM_TIMECHANGE is broadcast in the session of the thread that set it), and an oversized accelerator table count is refused on 64-bit as on 32-bit ([314e77b4cef](https://github.com/nitroos-org/reactos/commit/314e77b4ceffa6e5a05c2065afa015a52887e79e))

</details>

<details><summary>User-mode system DLLs (36 fixes)</summary>

- Kbswitch: the hook procedures of the indicator DLL pass the call on when its shared view is gone ([b8b89121f16](https://github.com/nitroos-org/reactos/commit/b8b89121f1645a4fcf7f5abcc2737e5a38e9e05c))
- Appwiz: a removal that needs an administrator says so ([a40bac32816](https://github.com/nitroos-org/reactos/commit/a40bac328164cb22c2a2263078721e82512dd487))
- Kernel32: WriteFileGather and ReadFileScatter answer a NULL OVERLAPPED and a queued call ([56a416df787](https://github.com/nitroos-org/reactos/commit/56a416df78756899d4feb6efb7f57ee1bd1c5734))
- Ntdll: NtGetNlsSectionPtr clears its outputs and reports not implemented; HeapQueryInformation statuses ([6a327c5cd1b](https://github.com/nitroos-org/reactos/commit/6a327c5cd1ba6701eb09d509d2436bec194f4fae))
- Kernel32: QueryIdleProcessorCycleTimeEx ([8f1fe46ffb9](https://github.com/nitroos-org/reactos/commit/8f1fe46ffb9bee9075233142d1c8a53b4c9b9cba))
- Pseh: GCC is told where a C++ finally or filter body continues ([1e98c7a6d42](https://github.com/nitroos-org/reactos/commit/1e98c7a6d42a6fa1e5fe218647ea0ea67c8e7797))
- Kernel32: a copy over a target that another handle has open shares what Windows shares ([303efaf37f6](https://github.com/nitroos-org/reactos/commit/303efaf37f6d3c1bd98e2aa5b70c2f5027480e10))
- Fsutil: reparsepoint query and delete, output ([168109c92b0](https://github.com/nitroos-org/reactos/commit/168109c92b019cd2aec25cdc14547733e9638225))
- The known DLLs set (psapi, sechost, gdiplus and others); test with a restricted token ([996093ed1b5](https://github.com/nitroos-org/reactos/commit/996093ed1b5162ce7b1df2c932cb8b4cc038fe9f))
- Dir names the error of a search that failed instead of "File not found" ([2a8d8e7a470](https://github.com/nitroos-org/reactos/commit/2a8d8e7a47044495276a89d90b06a3b9aa25ac5b))
- CreateFileW gives backup intent for FILE_FLAG_BACKUP_SEMANTICS alone ([2a9fa6317c1](https://github.com/nitroos-org/reactos/commit/2a9fa6317c1316531343836ddc5c3edbcff9cdd3))
- CertStrToNameW takes the separator that follows a quoted value, with rows ([4b302c537d9](https://github.com/nitroos-org/reactos/commit/4b302c537d9c4ca4305d379a2bdf30ce0ece93c2))
- CertStrToNameW accepts object identifier keys (OID.<dotted>), with rows ([94f243a78b1](https://github.com/nitroos-org/reactos/commit/94f243a78b136e00467934cd0853a5ac3dca2528))
- A certificate's private key is found in the machine key set its provider info names, and a generated key pair is stored when it is generated ([fc5680d9a42](https://github.com/nitroos-org/reactos/commit/fc5680d9a42b83ca40be11e2358522061d21d5b1))
- GetVolumePathNameW gives the drive root for paths below a junction to a directory ([1bc061f2543](https://github.com/nitroos-org/reactos/commit/1bc061f25436cc56687e4ba4119b00d08aec242a))
- The stack of a thread ended by TerminateThread is released ([7bf4c536f57](https://github.com/nitroos-org/reactos/commit/7bf4c536f57caf027e04f837c5da9d8073c27317))
- ApiInformation member checks answer an unknown namespace and an empty member ([ca47cd810de](https://github.com/nitroos-org/reactos/commit/ca47cd810def146998a6288b446958c1bbae45cf))
- The thread-created debug event reports the thread routine, GetFinalPathNameByHandleA returns the name ([99357f0c180](https://github.com/nitroos-org/reactos/commit/99357f0c180e6483fd949d22cda5b9bd91806973))
- The loader module list lock is sharded by thread, so lookups of many threads no longer share one lock word ([dc84a64e8be](https://github.com/nitroos-org/reactos/commit/dc84a64e8be2915b270f18774dd9805bdf18faf7))
- The terminated flag of a thread is set with an atomic OR in both terminate paths ([026a3f09344](https://github.com/nitroos-org/reactos/commit/026a3f09344d34e7ddbc832ddae2771f1b9e04ea))
- AvTaskIndexYield is exported on 32-bit as well ([40c118f6c42](https://github.com/nitroos-org/reactos/commit/40c118f6c427f1e80af5551cfbb375bf80ec1eb4))
- The loader restores its run state when an exception leaves the run of the init routines ([8312fa71015](https://github.com/nitroos-org/reactos/commit/8312fa71015357195d2102e8e898d943962f06c0))
- The undo of a failed installation deletes and restores only inside the directories it recorded and never follows a link put in place later ([62c87b1f5b6](https://github.com/nitroos-org/reactos/commit/62c87b1f5b67ba881deeb90360574778edc86b16))
- A condition variable wake does not wait for a sleeper whose thread has ended ([9eb7ba32354](https://github.com/nitroos-org/reactos/commit/9eb7ba323545026b5c6083874b0394b554e9a0b9))
- A query of a user mapping of device memory answers instead of never returning ([63d64aa5530](https://github.com/nitroos-org/reactos/commit/63d64aa55301429a96992a2db3286fc82ee835ea))
- An interface marshaled from a type library works when its base interface is described only in that type library ([4abc301036f](https://github.com/nitroos-org/reactos/commit/4abc301036f76674dbfea173825b0932ec839fe7))
- A signed message whose content is a corrupt encoding is reported as a bad message ([aba3f063d3d](https://github.com/nitroos-org/reactos/commit/aba3f063d3d4d7bf5fb13f8d53ae84562b7178af))
- A path that already is an NT name (\\??\\C:\\...) is converted as it is instead of becoming an invalid name; a program started with such a name searches its own directory for DLLs ([1e3cf1bd552](https://github.com/nitroos-org/reactos/commit/1e3cf1bd552342ee374876512f5a276986440c7d))
- Persian and Thai Buddhist calendar dates keep their measured patterns; the era and calendar words come from the locale data ([1cafb369e70](https://github.com/nitroos-org/reactos/commit/1cafb369e70bb91bd80b51118481e6aea29b41fb))
- The two groups of all application packages have names (the permissions dialog showed raw SIDs); the package authority itself is not an account ([4ae3b1711a3](https://github.com/nitroos-org/reactos/commit/4ae3b1711a3ebd5152f42388f2e680e80c7a0063))
- An unstamped signature is checked at the current time; ComboBoxEx tells its owner about every item at destruction; PackageFamilyNameFromId computes the publisher id; NetUserSetInfo keeps the account type; the account display list is ordered and searched in the linguistic collation ([146d3edef41](https://github.com/nitroos-org/reactos/commit/146d3edef410bff77c75753cab829c5fab35bd15))
- Signature verification takes the signed content of a message as indirect data only when its content type says so ([01170832f2e](https://github.com/nitroos-org/reactos/commit/01170832f2e62b0ae99c7e9f3bcb56469fd2cda7))
- The built-in performance counters report the default scale and detail level that Windows reports, ten memory and process counters the kernel already provides are added, the PDH log entry points return defined statuses instead of being missing; the float sine ... ([d0477262ee9](https://github.com/nitroos-org/reactos/commit/d0477262ee94987816a58ed222c02bbf4a4c4831))
- An amended read of Win32_LogicalDisk, Win32_Service and Win32_Process returns the Values and ValueMap of their enumerated properties ([e1d132189a9](https://github.com/nitroos-org/reactos/commit/e1d132189a9ea21afe71201ff95dc5e543c5e1ee))
- A WMI class read as amended returns its localized qualifiers, so Get-CimClass -Amended shows the Values of Win32_LogicalDisk.DriveType ([cbee3b0f588](https://github.com/nitroos-org/reactos/commit/cbee3b0f5880fe096a6ee97affbdd714c2edb6ab))
- AVX, AVX2 and AVX-512 are reported only when their extended state is enabled and the C runtime checks the same before its FMA3 routines, so a processor without XSAVE no longer gets invalid opcode faults; two avrt parity rows ([c34e0f42339](https://github.com/nitroos-org/reactos/commit/c34e0f42339824df58f7a58c32bc1af6ea82db7c))

</details>

<details><summary>Packaged apps (32 fixes)</summary>

- Appxsvc: the file phase of a removal counts a holder whose key cannot be opened ([560822ed229](https://github.com/nitroos-org/reactos/commit/560822ed2296ae150cfb40ae41159621deaa4480))
- Appxsvc: an administrator's uninstall of the last holder removes the package for all users; appxdeploy_apitest AppxUninstall ([8b9af028945](https://github.com/nitroos-org/reactos/commit/8b9af028945d77e091f45813985b6a9e045cf101))
- Appxsvc: a standard user removes their own registration of a provisioned package that has a service or rules ([2ca3532be55](https://github.com/nitroos-org/reactos/commit/2ca3532be55e945f3a695e2210263716575a47d8))
- Appxsvc: a 32-bit caller reads the package records in the 64-bit registry view; appx_wow64_apitest ([a7f776175bd](https://github.com/nitroos-org/reactos/commit/a7f776175bda2ee27bbb524f41995e84d18863ae))
- Appxsvc: a protocol key of a package is matched by the image directory of the package, and a command with an unclosed quote is not read ([a4a89248688](https://github.com/nitroos-org/reactos/commit/a4a89248688e2c1e39a008cc2432ccd0de4e5074))
- Appxdeploymentclient: the application records of a package are read in the 64-bit view of the registry ([29368fdb929](https://github.com/nitroos-org/reactos/commit/29368fdb929483ea16a46a17d6b8717a18ed07f2))
- Appwiz: Programs and Features lists the packaged applications of the current user and removes them for that user ([79fef585a41](https://github.com/nitroos-org/reactos/commit/79fef585a4192f0bb35465e4f29741a37d9b99d4))
- Appxsvc: a package's removal takes the protocol key it made even when the package's own program rewrote the command ([bc7616440be](https://github.com/nitroos-org/reactos/commit/bc7616440be4d5d64829aaa38c2432b7fecc3be5))
- Shell32: an item of the applications folder started by its item list goes to the start by id, also when the list reaches the folder without its own item ([58947c4f90d](https://github.com/nitroos-org/reactos/commit/58947c4f90de7ae84c82091ea84de5bb9c963dfa))
- Shell32: the applications folder (shell:AppsFolder) lists Start menu shortcuts and packaged applications; a packaged id starts by packaged activation only ([a6dcebbf97d](https://github.com/nitroos-org/reactos/commit/a6dcebbf97d3f663a0b274eb06459233eee8842e))
- Appxsvc: an application marked AppListEntry none gets no Start menu link; the setting is kept in the package record ([95ef13ecd27](https://github.com/nitroos-org/reactos/commit/95ef13ecd276b5b114021debe3b6e6b73c37f7ea))
- Shell32: the applications folder enumeration is withdrawn for rework ([463b6e6aa5a](https://github.com/nitroos-org/reactos/commit/463b6e6aa5ac894c239a0dd4406320c5ef1320d9))
- Shell32: the applications folder (shell:AppsFolder) lists the Start menu shortcuts; IShellItem enumerates its items ([e47c838e64f](https://github.com/nitroos-org/reactos/commit/e47c838e64f3c7c6df8de108f84897531798a761))
- Appxpkg: the file table stays within its limit while an array grows ([ed1297b578a](https://github.com/nitroos-org/reactos/commit/ed1297b578a4a561391bfe0f0c75e94bde5d702f))
- App execution aliases: the deployment service creates and removes the alias files of a package, and a program is started through an alias only for a user the package is registered for and only when the target lies in the package folder ([3ec77e61301](https://github.com/nitroos-org/reactos/commit/3ec77e61301256dd9a9c0a0526a1b0a7fcbf43f8))
- A service package without the packagedServices capability is refused as an invalid manifest for every caller; measured rows of package deployment and of a partial register context under WoW64 ([b0b1114ad38](https://github.com/nitroos-org/reactos/commit/b0b1114ad3886bbd553b924fad52a7ad665e3ef7))
- Explorer with a shell:AppsFolder name ends with exit code 1 and opens the Documents folder when the name starts nothing ([b3160b28d79](https://github.com/nitroos-org/reactos/commit/b3160b28d79b04acc413057127b9855839529415))
- A standard user keeps a bounded number and size of staged app packages; staged packages that nobody registers are swept after 7 days ([a7847ae1252](https://github.com/nitroos-org/reactos/commit/a7847ae1252995abde89a93a1e40c25b083d9140))
- Shell:AppsFolder starts the application of an installed package for the user the service has it registered for; a caller above the shell hands the name to the shell ([a09d00fce27](https://github.com/nitroos-org/reactos/commit/a09d00fce27ae547c28e3b690e52ebcb67446c7e))
- What an app package registers as SYSTEM is derived from its signed manifest by the service; a worker summary that differs is refused ([87400ff5519](https://github.com/nitroos-org/reactos/commit/87400ff5519e41b1b2002e287d6519c38b702f75))
- Zip entry names of an app package follow the measured part-name rules ([e82fac58627](https://github.com/nitroos-org/reactos/commit/e82fac586272ebe2136c6625affa280747e76a39))
- The manifest Publisher is compared with the signer subject attribute by attribute in the measured order; key names must be the canonical ones ([bd8ed8ddeb6](https://github.com/nitroos-org/reactos/commit/bd8ed8ddeb66f7f874436a94b63e8519035ef438))
- App package deployment service and client: identification-only callers, staging pipeline, sandboxed worker on a service-account token, package manager client with the user side in the caller's process, registration at logon ([ac9d21f169b](https://github.com/nitroos-org/reactos/commit/ac9d21f169bbaa6bf439fa892751a0b704ad027a))
- App package deployment library: writer, records, machine and user parts of registration, provisioning, find queries, packaged services and firewall rules behind a refusal ([86c22df4f79](https://github.com/nitroos-org/reactos/commit/86c22df4f7925f9d1779a4dd4beb19dbed2d71d8))
- The app package library reads what a desktop installer's manifest declares and refuses what is not handled (startup task ids, unique names, service capability) ([328ed211769](https://github.com/nitroos-org/reactos/commit/328ed2117693c4d560da69da5b40a70c6f212a10))
- App package deployment service skeleton (sandboxed worker and channel, caller classes, queue, store and journal); operations still end not implemented ([5434f5f271a](https://github.com/nitroos-org/reactos/commit/5434f5f271ae84b2fe8da3b0c590756795b155f0))
- The app package reader holds no more in memory than the limits its caller gives, with hostile-container and fuzz rows ([bd88b4db6e4](https://github.com/nitroos-org/reactos/commit/bd88b4db6e4647ef69066f8cd3413f212b278979))
- Base addresses for webservices and appxdeploymentclient on amd64, three shared addresses separated, and a configure-time check of the table ([f06bb185bb5](https://github.com/nitroos-org/reactos/commit/f06bb185bb5de3443f51858e6cb82953d4619c45))
- The ApiInformation runtime class has its CLSID value in the registry ([fd9193df1e5](https://github.com/nitroos-org/reactos/commit/fd9193df1e5119d8516efa5d9a9ec31185465b23))
- The reader of app packages becomes a library (sdk/lib/appxpkg): the signature check reads through it with unchanged answers, and it gains what the deployment will need (file names and path rules, the file table bound to the zip entries, the manifest reader), with a unit test ([e835939a036](https://github.com/nitroos-org/reactos/commit/e835939a036e13ddcd6a3772ce683dec2dbd08c3))
- Signatures of app packages (.appx, .msix and their bundles) are found and verified: a subject interface package that recognises a package by its file name, checks the container and that the block map describes the manifest, and binds the digest algorithm ([4a26928ec9d](https://github.com/nitroos-org/reactos/commit/4a26928ec9dd177f26d736e687ba2d85158d4fc5))
- CreateAppContainerToken makes the named object directory of the package and hands it to the token (Adobe Acrobat Reader gets past its start-up dialog), and the AppServiceConnection WinRT class answers that no package is installed (the Reader uninstall ends instead of waiting for ever) ([d5f318ac6fe](https://github.com/nitroos-org/reactos/commit/d5f318ac6fed8b980aef3465a69d42245a93561d))

</details>

<details><summary>Accessibility and UI Automation (11 fixes)</summary>

- Uiautomationcore: an element without a LocalizedControlType of its own gets the name of its control type ([2c58b28e215](https://github.com/nitroos-org/reactos/commit/2c58b28e2154beed39a3335030ed0aa252259282))
- Uiautomationcore: And conditions, conditions from arrays, NormalizeElement and the BuildCache lookups; FindAll with no match returns an empty array ([b1bb39b7f32](https://github.com/nitroos-org/reactos/commit/b1bb39b7f323d82377cd2364f99e8868f0aa13c2))
- Oleacc implements the window object and its parts (system menu, title bar, menu bar, client area, scroll bars, size grip) with the values 10 ([f5589d003dd](https://github.com/nitroos-org/reactos/commit/f5589d003dd843acc77e80d9e021a8dfbc6ffb18))
- UI Automation implements the content view walker and condition, GetRuntimeId, CompareRuntimeIds and CompareElements ([3d11663b37c](https://github.com/nitroos-org/reactos/commit/3d11663b37c3771474df74f1ab8bc753c88a6272))
- UI Automation lists owned top-level windows under their visible owner ([3d3c04fc7f8](https://github.com/nitroos-org/reactos/commit/3d3c04fc7f8453326a52818424f2ebf7b8c40b02))
- UI Automation no longer reads past the end of a provider description string (a random stop of programs that query the provider description); the conformance test provider terminates its name ([636f6f8e917](https://github.com/nitroos-org/reactos/commit/636f6f8e9177788efc8cb5dfdba3f153dcd57e16))
- UI Automation gives a 64-bit client the native window handle sign-extended like the window's own handle, so the two compare equal when bit 31 is set ([96895a2c491](https://github.com/nitroos-org/reactos/commit/96895a2c49131618b583e80a473ed142b7242b83))
- UI Automation no longer takes a left-over invalid-window error for a dead window, so the root element is found after a window with children was destroyed ([ab6c262b413](https://github.com/nitroos-org/reactos/commit/ab6c262b4130a6288e5953e0cd79567c6768ef82))
- Accessibility clients can press, toggle and select the standard button controls ([283ea89aa2a](https://github.com/nitroos-org/reactos/commit/283ea89aa2ac77ecdd837f7697aba0753eaf45b3))
- UI Automation pattern providers for the MSAA proxy, UiaGetPatternProvider and child-window navigation for native clients ([7fb50eadf72](https://github.com/nitroos-org/reactos/commit/7fb50eadf72424c95ca0b1d65bc7a4b6e97a857c))
- UI Automation clients get the element at a point, property conditions on numbers and strings, and control and raw view walkers ([01b14003ad3](https://github.com/nitroos-org/reactos/commit/01b14003ad3863a9faa8cbef7b74e9798f0a9867))

</details>

<details><summary>Applications/tools (5 fixes)</summary>

- Refs: read-only ReFS driver and refsutil as a beta component of Optional Features, from linux-refs ([91a68ee1262](https://github.com/nitroos-org/reactos/commit/91a68ee126296d3bc325e1f8611506ff5abba485))
- Featmgr: /disable and /uninstall of an unknown feature name fail with exit code 3 ([e621bbd3658](https://github.com/nitroos-org/reactos/commit/e621bbd3658f15c6ae83618089ae1c91f46a1626))
- The installer keeps backups of replaced files in a protected folder and gives a restored file its access list back ([658f2c27b64](https://github.com/nitroos-org/reactos/commit/658f2c27b64bad2244f61b4d378d6325a679b2c5))
- Usbhub reports no failed-enumeration node for a device pulled or replaced while it was enumerated ([d7119961ae6](https://github.com/nitroos-org/reactos/commit/d7119961ae62f20549a2b47323ed03e3b9494f20))
- An installer patch whose media ends at sequence 10000 or more keeps its files (a patched product was left with files of the old version) ([438f34d673e](https://github.com/nitroos-org/reactos/commit/438f34d673ee02cad3a637b242e620b4e4f06f0f))

</details>

<details><summary>Build/toolchain/API surface (8 fixes)</summary>

- The crypto library is built with its assembler and processor-specific code, with known-answer tests ([ee5a8095880](https://github.com/nitroos-org/reactos/commit/ee5a809588063954fd1d14aae115dad2db90c9af))
- Typed symbols for the driver framework and its loader ([77d41c148ee](https://github.com/nitroos-org/reactos/commit/77d41c148eead00d8b7ca22e9ad492de42127ab3))
- The HAL types the debugger extension reads are in its typed symbols ([a6cb7fae203](https://github.com/nitroos-org/reactos/commit/a6cb7fae203a0f0378f11906b520207797927f3e))
- The session space type is in the typed symbols of the kernel ([82fe35dd967](https://github.com/nitroos-org/reactos/commit/82fe35dd96724b77374a77ec4d8c8294db739c39))
- The seasonal boot logo that was never built is removed with the code that selected it ([1ceff2de55c](https://github.com/nitroos-org/reactos/commit/1ceff2de55cb0edb88ad554bb3c96de92160169c))
- The idle poll boot option is read in checked builds only ([089daaf50c0](https://github.com/nitroos-org/reactos/commit/089daaf50c0da4ebd57e30c6ff6b1f4777c1c471))
- Nine compiler warnings removed in files changed recently ([eec9c782a31](https://github.com/nitroos-org/reactos/commit/eec9c782a3124b35c3755f54097488e32fd066cd))
- Copyright lines of the project's own files name the author's personal address (comments only, 1892 files) ([dead3eb3bd4](https://github.com/nitroos-org/reactos/commit/dead3eb3bd4a17f4bb6eb2fd33199da1d89468ac))

</details>

<details><summary>Tests only (36 fixes)</summary>

- Appx_apitest: the package folder is read from the machine's program files folder; shorter waits in AppxTrust ([6ec9fe73463](https://github.com/nitroos-org/reactos/commit/6ec9fe73463580b8df0be9848a8474a3cb1624f1))
- Appxdeploy_apitest: a large service image is given to the writer in pieces ([48082531c1b](https://github.com/nitroos-org/reactos/commit/48082531c1b489e19ffb220d9e61f3a6f57ba5a2))
- Ntdll_apitest: ProtectMappedViewReprotect checks that a later protection of a mapped page is kept after a trim ([787264844aa](https://github.com/nitroos-org/reactos/commit/787264844aa1c2b6fb0aa247b9ca3ef0cb6e5344))
- User32_apitest: SetWindowPosOtherThread records the order of the owner's window procedure calls and the return of the call ([4a649ea477a](https://github.com/nitroos-org/reactos/commit/4a649ea477a98c65e22478b4cd7b9c29cc7bff6d))
- Ntfs_apitest: NtfsFullVolumeReuse also takes a volume labelled NTFSFULLVOL ([6790c58d11d](https://github.com/nitroos-org/reactos/commit/6790c58d11d366ffb026ec649872f42b0d9f1afb))
- Ole32_apitest: drag and drop from a window of one process to a window of another delivers text and a file ([302935d9537](https://github.com/nitroos-org/reactos/commit/302935d9537787fc764abf82cb625864fdb52947))
- Advapi32_apitest ServiceProcessIdentity: a message to the test is sent again for up to 20 seconds when the pipe does not take it ([10cad24919a](https://github.com/nitroos-org/reactos/commit/10cad24919adea4bfb230bf57f5423e96e8b24a8))
- Appxdeploy_apitest: the sweep row expects the package with a service only when it staged one ([3df4e46de66](https://github.com/nitroos-org/reactos/commit/3df4e46de669eba79eec366f1f8f7399eac505dd))
- Kmtests: MmContiguousStandby skips, with the number of available pages, when no contiguous run is left ([a5f31cae932](https://github.com/nitroos-org/reactos/commit/a5f31cae932fd47d913d3a6c415fbc1c56468227))
- Taskschd_apitest: the enumeration path checks also run as a test of their own, TaskSchedulerEnumPath ([dae89eaeb78](https://github.com/nitroos-org/reactos/commit/dae89eaeb783339f2a44b52c3459c8934499df72))
- Appx_apitest: rows for what stays and what goes when the holders of a package remove it ([4f636d0e9f4](https://github.com/nitroos-org/reactos/commit/4f636d0e9f4c0b86df624711b51fb1bc6659d107))
- Appxsvc_apitest: the programs count, find, remove and look up the keys of their own packages only ([69b9415222e](https://github.com/nitroos-org/reactos/commit/69b9415222eabbae303ffe3e04c1e459c6484508))
- Apitests: the callback result rows of the power-setting record test have one deadline ([806a51ae590](https://github.com/nitroos-org/reactos/commit/806a51ae5903811b89a9166e4703b22a88be1eb6))
- Kmtests: the session image and contiguous memory tests skip what a full range or a small guest cannot give ([26f34aed2f0](https://github.com/nitroos-org/reactos/commit/26f34aed2f08d147198df839369aaa04fcbe8160))
- Tests: the automatic test list ends with a terminator entry (test header only) ([6ef9386ba45](https://github.com/nitroos-org/reactos/commit/6ef9386ba45e91d2792a7c4ef8428fdf03f1e8eb))
- Advapi32_apitest: CreateProcessWithLogon runs its environment rows after the descriptor checks (test only) ([f0d11506017](https://github.com/nitroos-org/reactos/commit/f0d1150601734576dd6a047b0804b2f172980836))
- Cmd_apitest: the move usage row expects the exit code 1 of the built-ins ([c450c70a7b2](https://github.com/nitroos-org/reactos/commit/c450c70a7b2c9d7a9a42399cbf91d7a59ff8d416))
- Test rows for what a standard user gets on the system volume, its disk and the volume control requests, equal to the measured behaviour ([6c83d770974](https://github.com/nitroos-org/reactos/commit/6c83d77097468ba9604f560b3586fc9477a12e8b))
- Test of full-width characters written to the last row of a console screen buffer ([a4d2786ef0c](https://github.com/nitroos-org/reactos/commit/a4d2786ef0c221d73a876e7e0827ca2417dd82c2))
- Test rows pin the sweep of a staged package whose program runs, and of one with a handle open inside it ([6c218757fdf](https://github.com/nitroos-org/reactos/commit/6c218757fdf4475e9f071a1b6ab2e7b6f65d1f69))
- Opt-in test that signs and verifies a package whose directory lies beyond 4 GiB ([d82f17a6c75](https://github.com/nitroos-org/reactos/commit/d82f17a6c7533ec31f1be1f44e1755efe3e43e24))
- Test that a package with deflated parts stages with the inflated bytes ([6df73932873](https://github.com/nitroos-org/reactos/commit/6df73932873c8f020aa4db83352eec64aed32b69))
- The Program Files security test fix: read SYSTEM-only objects with backup intent ([839b261b3aa](https://github.com/nitroos-org/reactos/commit/839b261b3aa8e5877e065c934cd6071f318c365e))
- The detach APC kernel test waits for the APC of each round (it ran for minutes and was cut off by the suite) ([11ef1035e1c](https://github.com/nitroos-org/reactos/commit/11ef1035e1cee863f9f0a8878fd93fa38699ab5a))
- Acceptance tests for app package deployment built from measured results; two 32-bit registry test rows no longer depend on the suite order ([70e170aa7a1](https://github.com/nitroos-org/reactos/commit/70e170aa7a19c82603e573ab5d1bce3d58703138))
- The Launcher test no longer waits ten seconds for each handler that must not run ([45d565c2f12](https://github.com/nitroos-org/reactos/commit/45d565c2f12621f89f03a6b52ef877541f375983))
- Test that an object name is cut at 32766 characters ([f146cdde083](https://github.com/nitroos-org/reactos/commit/f146cdde083fbae8bf81f6804f4b55b0aeaa5db8))
- Test rows for the measured word sort of the account display list and its index ([5033d69b532](https://github.com/nitroos-org/reactos/commit/5033d69b5329af352cea642ea786b53fbab24353))
- The AvrtScheduler test creates its task keys before its first call ([885c2b8e004](https://github.com/nitroos-org/reactos/commit/885c2b8e004b9587a891ed237b8794bd075a72b7))
- Test that a subject below the level of an object cannot change its label ([2e55bff1001](https://github.com/nitroos-org/reactos/commit/2e55bff1001c58ff47579c0e8b6ed3982fd36c17))
- The scroll latency test takes the load of the machine into account ([6f8de94d1c9](https://github.com/nitroos-org/reactos/commit/6f8de94d1c9ed0a37ab3fe44c4f439f9f43d7223))
- Win32u test expects 0 for the asynchronous state of virtual key 0 ([f2ff3963dda](https://github.com/nitroos-org/reactos/commit/f2ff3963ddad682e2ba3ece6fbd45b74dda74eef))
- LoadLibraryMachine test comment states the measured behaviour ([f0da520d281](https://github.com/nitroos-org/reactos/commit/f0da520d2813a48bbee65e96c6c3394e1f23ae56))
- Kmtest IoFileAttached (a driver opens a file object by pointer while attached to the system process) ([d91439ee6ac](https://github.com/nitroos-org/reactos/commit/d91439ee6ac9a37d5e3d63f89cba903dd955661e))
- Test rows for the server name check of certificates whose alternative names hold no DNS name (test only, the three differing rows are marked as known) ([afc3da56451](https://github.com/nitroos-org/reactos/commit/afc3da5645183347e91a3bc67615a6595540a2a6))
- Correct the address in the copyright line of the IoHardError test ([e31662901bf](https://github.com/nitroos-org/reactos/commit/e31662901bff7767bcad6c5c090e4cfed3d025c6))

</details>

<details><summary>Security (59 fixes, listed since the release)</summary>

- Csrsrv: a wait block keeps a whole API message; csrsrv_apitest ConsoleWaits ([8683c9375cd](https://github.com/nitroos-org/reactos/commit/8683c9375cdb61a7a41e840c9d6841968a0b078c))
- Csrsrv: the length of a request is checked before it is dispatched; csrsrv_apitest Requests ([27a1377a116](https://github.com/nitroos-org/reactos/commit/27a1377a1162f7a1ad58e8fc5e5fe8d422a7290c))
- Consrv: a missing or empty alias string converts to an empty string; kernel32_apitest ConsoleAliases ([eebc66dd76a](https://github.com/nitroos-org/reactos/commit/eebc66dd76ad5912e21d8c80889bc1b8e7805e29))
- Consrv: the size of a VDM buffer is checked at registration and a registration is released completely ([753bfe78c94](https://github.com/nitroos-org/reactos/commit/753bfe78c94e05ee476e5ac16f19a942209c7036))
- Ntoskrnl: process lists are filtered for a caller below Medium integrity ([f6a371e26f0](https://github.com/nitroos-org/reactos/commit/f6a371e26f0fbbee4f1c48a794a1fe64383e8b3a))
- Ntoskrnl: the system handle lists are refused by the integrity level of the effective token, one shared test with the module list ([0cd019b1ac4](https://github.com/nitroos-org/reactos/commit/0cd019b1ac45e554a991cd33ea8917e396954456))
- Ntoskrnl: the loaded-module list is given to callers at medium integrity and above, judged by the effective token ([c9ee454cf55](https://github.com/nitroos-org/reactos/commit/c9ee454cf557f76e0390aa2aa7b01bd341d2633a))
- Wlansvc: a client's handles end with its connection and are limited per user and in total ([82cbe95c196](https://github.com/nitroos-org/reactos/commit/82cbe95c196d4e710a7e8d74e4070d76b1f2a2b2))
- Consrv: a window size message whose client area holds no character cell leaves the console view as it is ([9d4af23b539](https://github.com/nitroos-org/reactos/commit/9d4af23b539882aa0b5fe3c48fbefcf73806c6de))
- Schedsvc: the folder and task enumerations answer a too long folder path with a status ([ce85a16f25c](https://github.com/nitroos-org/reactos/commit/ce85a16f25c24e2f164afd5e0361e12ce62a2530))
- Win32k: a power-setting record sent from user mode is delivered as a copy with a bounded count of pending records ([ac60c5064ac](https://github.com/nitroos-org/reactos/commit/ac60c5064ac38e0aeb6b4b8a7fedd256e34ce988))
- Win32k, wow64win: a hook on a thread of another process needs a DLL for all eleven thread types, as measured ([2320c5f71e3](https://github.com/nitroos-org/reactos/commit/2320c5f71e351b6bde29ef16d158d78db5e3408a))
- Samsrv: request checks for account names, logon hours, stored security descriptors and name lookups ([7875b073bc7](https://github.com/nitroos-org/reactos/commit/7875b073bc76e7b75d856a8699bbd8d2a1033edf))
- Mm: the first touch of a resident guard page of a section view reports the guard status ([afd0feaaed2](https://github.com/nitroos-org/reactos/commit/afd0feaaed2c32b78e3a03058da40841702ea8e8))
- Hdaudbus: the stream buffer setup checks the requested size, the entry count and the offset ([e5035a7a372](https://github.com/nitroos-org/reactos/commit/e5035a7a372950ccdeaa9aa31c4a033455b367ba))
- Mm: page-out of a protected section page; protection modifiers on section views as measured ([962727bf104](https://github.com/nitroos-org/reactos/commit/962727bf1048566795f86684c8635917d2db6256))
- Mm: section view protection changes keep the region list whole ([3be3581216c](https://github.com/nitroos-org/reactos/commit/3be3581216c6906b568fc2cf32487248a6064042))
- Hdaudbus: the stream buffer setup checks the length of the page list it was given ([8139f2c0d9b](https://github.com/nitroos-org/reactos/commit/8139f2c0d9b3ef8ddda01b75249fe575e4acb4b2))
- Win32k: the WM_DEVICECHANGE record header is read once when it is captured ([8b41dca85b0](https://github.com/nitroos-org/reactos/commit/8b41dca85b0c9048c4c872793bbdd7cdb7a0bc8c))
- Consrv: the console view rectangle and the startup sizes are kept inside their bounds ([e8f63da57d9](https://github.com/nitroos-org/reactos/commit/e8f63da57d9f8e72485487f779d397b7387874e3))
- Win32k, wow64win: a WH_CALLWNDPROCRET hook on a thread of another process needs a module other than the program ([b3bb05176ad](https://github.com/nitroos-org/reactos/commit/b3bb05176ad5da1cd15a738307cfb4be0877ef8d))
- Wkssvc: the detailed read calls answer administrators and local callers ([4888a132d80](https://github.com/nitroos-org/reactos/commit/4888a132d80e20ce428b1cbff745c9d53228c5df))
- Wkssvc: the detailed read calls check the caller ([0b65dbd87ee](https://github.com/nitroos-org/reactos/commit/0b65dbd87eed14bf21de5508f1f78c0549aeea4e))
- Ex: the handle lists are for callers at medium integrity and above, as measured ([fb3e0b32dc0](https://github.com/nitroos-org/reactos/commit/fb3e0b32dc00f181ac52f5ab9d3cf5a95e16ef38))
- Ex: handle lists report object handle tables only, class 64 with full-width values ([a9041889daa](https://github.com/nitroos-org/reactos/commit/a9041889daa4165d87a0de12be34f5696181f5b4))
- Lsasrv: lookup requests take at most the documented counts, SIDs of a request must be valid ([02434d6ab4c](https://github.com/nitroos-org/reactos/commit/02434d6ab4c8eb9e96239bb48dbe2dbbe9981848))
- Lsasrv: request checks for names, domain names and role information ([8f3d0f5b7ca](https://github.com/nitroos-org/reactos/commit/8f3d0f5b7ca313ffe781c110e7357df556e36ac4))
- Samsrv: SamrSetInformationUser2 does not set UserSetPasswordInformation ([2b0198f8053](https://github.com/nitroos-org/reactos/commit/2b0198f8053ab6939dfbf41aaa07e64945a61fdb))
- Ex, ob: the handle lists and the type query report the index of the object type ([b3266fa1c92](https://github.com/nitroos-org/reactos/commit/b3266fa1c9240d04cb534f1d6798d562b61a3c2b))
- Rpcss: endpoint map entries belong to the user who registered them; rpcrt4: unregister removes its entries, a string binding without an endpoint is accepted in the A form ([18bb2e915f6](https://github.com/nitroos-org/reactos/commit/18bb2e915f664d2d8fe2902cac78512938ad7403))
- Wkssvc: workstation settings change for administrators only; netapi32 NetWkstaSetInfo buffer form ([54582a2f832](https://github.com/nitroos-org/reactos/commit/54582a2f8321e80a685c89ea49543e4baa582c42))
- Rpcss: running object table entries are kept per user ([5c8df2bf6d8](https://github.com/nitroos-org/reactos/commit/5c8df2bf6d89be4c014967fa4a8dba5d2845de15))
- Eventlog: backup, clear and open-backup act as the caller ([235e0db8fe8](https://github.com/nitroos-org/reactos/commit/235e0db8fe8a50edf218638aafd68dbac3d79d66))
- W32time: take the time only from the answer to our own request; bounded read of the server name ([e0d4c0f276a](https://github.com/nitroos-org/reactos/commit/e0d4c0f276a174d1d9b22c5dc75da9c3ec46ac8d))
- Advapi32: ReportEvent refuses a string count without an array ([d5fb8501209](https://github.com/nitroos-org/reactos/commit/d5fb8501209d19e0faa63c5d8c86b1f8950aca5c))
- Rpcrt4: a tower endpoint and address floor must hold its terminator ([1ed70eb405d](https://github.com/nitroos-org/reactos/commit/1ed70eb405d25053ab76473c8c4b03a42b1f2d46))
- Mm: region walk of a section view: guard removal at the page address, range cut at the area end, list end tested first ([f266103a37c](https://github.com/nitroos-org/reactos/commit/f266103a37ca9fd8b9ad2d9b704f45f72c276e6e))
- Rpcss: a class registration without an object is refused ([fc262e46514](https://github.com/nitroos-org/reactos/commit/fc262e465140f5a456bdb90faa9d170646507871))
- Localspl: XcvData name commands read at most the input they were given ([367c7f0193d](https://github.com/nitroos-org/reactos/commit/367c7f0193df884a32f172441f063a9231728d5d))
- Seclogon: the environment block must end inside its size ([3c7efb5ab53](https://github.com/nitroos-org/reactos/commit/3c7efb5ab53ad59528c98b5045969d91c64de658))
- Eventlog: the names of open, register, backup and clear requests are checked before use ([7b2c1449aca](https://github.com/nitroos-org/reactos/commit/7b2c1449acaa8020896944f64e3cd5d11ef33d01))
- Wkssvc: joining a workgroup needs an administrator and opens the policy with rights that are granted ([7680c6b5d7f](https://github.com/nitroos-org/reactos/commit/7680c6b5d7f21acfe3b2397cc63a0ee8455103dd))
- Umpnpmgr: the device list filter, the ID list and the new device ID are checked for length ([6f691b2f6ad](https://github.com/nitroos-org/reactos/commit/6f691b2f6adb6f2c2a40235a8317ea96fc5e8711))
- Crypt32, lsasrv: CryptProtectData keys are per user and kept by the local security authority ([d5d955e6dc1](https://github.com/nitroos-org/reactos/commit/d5d955e6dc18233bd7e51f060e5acf4fc8728dc5))
- Eventlog: the strings and data of a reported event are checked before use ([9625815abe1](https://github.com/nitroos-org/reactos/commit/9625815abe11a720f6505b55f05b1eb600a3a078))
- Lsasrv: a refused secret request leaves the request buffers alone ([385a6f88475](https://github.com/nitroos-org/reactos/commit/385a6f88475d005809f3d1f89991c8198e008695))
- Win32k debug hook record handling and the ANSI window text length bound ([3cd32fe077e](https://github.com/nitroos-org/reactos/commit/3cd32fe077e04a2cdb2ff4159e7e84fed235b7eb))
- Win32k: a hook thread holds at most the posted-message limit of waiting out-of-context win events, as measured ([346734616a0](https://github.com/nitroos-org/reactos/commit/346734616a03c08eec4971436b42900e2a8a57fb))
- The deployment service keeps running once started, refuses a startup task line that does not fit, and gives the store descriptor to the store key only ([4fe138e55a1](https://github.com/nitroos-org/reactos/commit/4fe138e55a12bd9ace5aa622f56b36db08ac3fa9))
- Combase, rpcrt4: CoInitializeSecurity keeps its access permission and applies it to callers from other processes, as measured on Windows 10 ([bf68bc5be6f](https://github.com/nitroos-org/reactos/commit/bf68bc5be6f346a8c22339b0a87819d326a36e40))
- Wow64win, win32k: WM_NOTIFY, WM_DEVICECHANGE, WM_POWERBROADCAST and long window names for 32-bit programs; short WM_DEVICECHANGE records as measured ([214f97c76cf](https://github.com/nitroos-org/reactos/commit/214f97c76cf33c56c54f4737a52308ab614e8246))
- Win32k passes its own copies of hook records along a hook chain and keeps the message buffer when the default procedure sets a window text ([185f22cde36](https://github.com/nitroos-org/reactos/commit/185f22cde3611107fbab4c4e97f1044a88b043fa))
- Call-window-procedure hooks get message buffers over 16 KB, and a WM_COPYDATA record that points at its data ([990127ef935](https://github.com/nitroos-org/reactos/commit/990127ef935b8c999b76c7d24a93a9aee904023c))
- Win32k copies the buffer of a message from user mode at the system call, checked and bounded, for every kind of call; sizes are worked out without overflow ([e4d5895f949](https://github.com/nitroos-org/reactos/commit/e4d5895f949c12b8d354027aa09d0bca8d89f4df))
- The deployment service runs only on an endpoint it holds itself, the client checks who answers, logon-time calls run under the operation lock and end in bounded time; RPC pipe listener listens ([d70eb0769b0](https://github.com/nitroos-org/reactos/commit/d70eb0769b0d646d7e53fe92329a8afe858c8967))
- The deployment service's endpoint does not let other users add a server instance ([c8a352a47b1](https://github.com/nitroos-org/reactos/commit/c8a352a47b126e003e0ed1150c8dc8fbc881d04a))
- Global hooks are called in other programs of the same user, session and bitness; a hook of a lower-level or sandboxed program never runs in another program; a thread hook set by another process ([6d1203e4314](https://github.com/nitroos-org/reactos/commit/6d1203e4314a4eb91467124f0a9d504d8c8e768f))
- A global hook without a module, or with the module of the program that sets it, is refused for the measured hook types ([7fe9a141626](https://github.com/nitroos-org/reactos/commit/7fe9a14162620f3c5ad61588106b2ef0470b787a))
- A draw from a lower integrity level no longer copies the pixels of a transparent window above into the window surface ([d1ffce7ea91](https://github.com/nitroos-org/reactos/commit/d1ffce7ea91da3f396a7417760ddd9f90ad6fbd0))

</details>

### Limitations
- After a power loss or a hard reset, start NitroOS on the drive first, before it goes to Windows or Linux. If NitroOS starts first, files that were already saved are not lost; a file being written at that moment can be incomplete. Until NitroOS has started on it once, Windows and Linux may not open the drive at all, may show recently created files as missing, and Windows reports the drive as needing repair; do not format the drive and do not run chkdsk /f on it from another system before that. After a normal shutdown the drive can go to Windows directly.
- A root folder with more than about 40,000 names can be unreadable to Windows or Linux after a power cut during a change of that folder, until NitroOS has mounted it.
- After a failed disk write or allocation, NitroOS `chkdsk /f` may not repair two kinds of damage, and the volume then stays read-only.
- When a user removes a package that an administrator provisioned for all users, the package's service and firewall rules stay on the computer until it is removed for all users.
- A standard user has no way to elevate from the desktop: "Run as" starts the program as the signed-in user. Sign in as an administrator for administrative work.
- A non-removable disk with a file system on the whole disk and no partition table gets no drive letter. USB sticks that report themselves as removable are not affected.
- `explorer shell:AppsFolder` opens no window.
- 32-bit system with 512 MB of memory: the first-start installer of .NET Framework 4.8 stops with "Not enough memory"; it needs about 659 MB.
- The VS Code integrated terminal can fail to start with its default settings ("Cannot launch conpty").
- The Acrobat Reader web installer does not finish yet: it stops while it patches files.
- Acrobat Reader 21 (64-bit): Sign In does not open anything.
- Features of desktop apps that need a virtual machine platform (for the Claude desktop app, its Cowork feature) do not work: NitroOS has none.
- The computer-use feature of the Claude desktop app cannot list the installed apps.
- OLE drag and drop from one program to a window of another program does not reach the target.
- A background program can take the foreground and the keyboard focus while the user is typing.
- The Users control panel switches automatic logon on without asking for an account or a password.
- WTSRegisterSessionNotification and the session change service controls are not delivered.
- A terminal app in the console can draw a pair of commas as a wrong glyph; SumatraPDF paints its tab strip black; the memory of explorer.exe grows slowly over a long session.
- FAT: format, chkdsk and safe removal of a FAT volume on a very slow medium can wait about 106 seconds.
- VirtualBox with the ICH9 chipset finds no hard disk on the SATA controller.
- Hyper-V generation 2 virtual machines stop after the kernel starts; use generation 1.
- Proxmox VE with "Pre-Enroll keys" (the wizard's default) refuses the loader; with the keys not enrolled it boots.
- Word stops at its licence check.
- Carried over from 2026.12-1: a firewall Allow rule with a service name is not applied; some IPv4 multicast cases differ; no User Interface Privilege Isolation; a FAT system volume can fail to start after the SYSTEM hive grew.
- Everything in ReactOS's own list of known issues also applies.

### Licences
- ReactOS and the fork's own code: GPL-2.0-or-later. The ReFS driver (the linux-refs reader and its NT front end) is GPL-2.0-only.
- The SMB engine library libsmb2 (upstream `d6a364f0b17d`) is LGPL.
- The AAC add-ons (downloaded when turned on) are built from FFmpeg, LGPL-2.1-or-later; their source offer, licence texts and patent notice are part of the add-on.
- Locale data: generated from Unicode CLDR 49.0.0, Unicode License v3 (Unicode-3.0); the notice ships on the CD.
- Time zones: generated from CLDR windowsZones (Unicode License v3) and IANA tzdata (public domain).
- mscms: Little CMS 2.20 (MIT), as Wine bundles it; the default sRGB profile is generated and CC0.
- Mesa (MIT), LLVM (Apache-2.0 with LLVM exception) and the Vulkan loader: licence texts ship on the CD next to the DLLs; the DLLs are standalone aggregates.
- Fonts: their licences are in `3rdParty` on the CD (the Inter fonts are under the SIL Open Font License 1.1).
- The 657 files added since 2026.12-1 were scanned for AGPL, SSPL and non-commercial terms: none found.

### Changes since the previous Nitro
This is the first release after 2026.12-1 (published 2026-12-06, [`b87efe73d7a`](https://github.com/nitroos-org/reactos/commit/b87efe73d7a7cf0ab79291c2eb4f335d887bcf21)). The upstream base moves from `a3772c9df2a` to `9425bc51790` (one synchronisation, 25 upstream commits); the changes are listed under Bug fixes above.


## NitroOS 2026.12-1

Tagged `nitro-2026.12-1` (2026-12-06) at fork main [`b87efe73d7a`](https://github.com/nitroos-org/reactos/commit/b87efe73d7a7cf0ab79291c2eb4f335d887bcf21). 504 changes since 2026.11-2. The headline is real sessions: the interactive user now runs in session 1 and services in session 0. The SMB client is always available, IPv6 is a first-class protocol that is on by default, registry key permissions are enforced, and on 64-bit every top-level window draws into a surface of its own. NitroOS follows ReactOS weekly; this release includes three synchronisations.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.12-1` → [`b87efe73d7a`](https://github.com/nitroos-org/reactos/commit/b87efe73d7a7cf0ab79291c2eb4f335d887bcf21) |
| ReactOS base | upstream [`a3772c9df2a`](https://github.com/reactos/reactos/commit/a3772c9df2a1a6f486cf957721956b18ebb19776) "[BOOTDATA] Fix typo for Nepali layout 00000461 (#9860)" (2026-11-24; three synchronisations since 2026.11-2, 56 upstream commits since `8fe3cee0560`) |
| Patch | one cumulative patch over `a3772c9df2a` (`git diff --binary`, 407 binary files; apply with `git apply --binary`); the applied tree `b645a675354a` is byte-identical to the tag |
| Artifacts | amd64-wow64 ISO, i386 ISO and virtual disk images (qcow2 for BIOS and UEFI, VDI, OVA) on repo.nitroos.org; source tarball, cumulative patch, SHA256SUMS |

| Artifact | Size | sha256 |
|---|---|---|
| reactos-nitro-2026.12-1-amd64-wow64-Release.iso | 833617920 | `05739e163fefa29ac1a06029e1a8706362032089c57dec92d27b88916803b0dd` |
| reactos-nitro-2026.12-1-i386-Release.iso | 501219328 | `d11d8bf5996f75c21e40cfcea251de6e5e838ec5342544c844f97ecb759c016d` |
| reactos-nitro-2026.12-1-src.tar.gz | 151131054 | `0761e429ff16053732300e3232ef2345c873da630ea72a1cbd070965e6f8678f` |
| nitro-2026.12-1-over-a3772c9df2a.cumulative.patch | 174590002 | `99cd9f9bc0c17408ab7001630c776a81f75fc329ebb4f91a49aae8e1dcbdfff2` |
| [nitroos-2026.12-1-amd64-bios.qcow2](https://repo.nitroos.org/releases/nitro-2026.12-1/images/nitroos-2026.12-1-amd64-bios.qcow2) (QEMU/KVM and Proxmox VE, BIOS (SeaBIOS)) | 366215168 | `6c95eeb1062220dc3611600c230a27129fdaaf96a88df140acc2a7dfa86e1000` |
| [nitroos-2026.12-1-amd64-uefi.qcow2](https://repo.nitroos.org/releases/nitro-2026.12-1/images/nitroos-2026.12-1-amd64-uefi.qcow2) (QEMU/KVM and Proxmox VE, UEFI (OVMF; on Proxmox create the EFI disk without pre-enrolled keys)) | 366346240 | `77509e1ebc80576951f8dc9e5a64d3244fda064b1e36eed0b1a31fb6273c7232` |
| [nitroos-2026.12-1-amd64-bios.vdi](https://repo.nitroos.org/releases/nitro-2026.12-1/images/nitroos-2026.12-1-amd64-bios.vdi) (VirtualBox disk (Windows 10 64-bit type, PIIX3 chipset, SATA, EFI off)) | 867189248 | `edd6320e421e4c49f34a1c47e71caddba32247116751c5f9d4516c9497898ad0` |
| [nitroos-2026.12-1-amd64-bios.ova](https://repo.nitroos.org/releases/nitro-2026.12-1/images/nitroos-2026.12-1-amd64-bios.ova) (VirtualBox appliance (File > Import Appliance with the defaults)) | 356618240 | `1ef7da065b9c42a173d63b951c82d637f2a29739e3b2ae0094fb33efd8e0e83f` |

### Highlights
504 changes (504 merges, no direct commits). The main tracks:

- **Real sessions:** the interactive logon runs in session 1 and services run in session 0. The session manager starts the console session's win32k, csrss and Winlogon; `runas` starts a program in the caller's session; the WTS functions report the real sessions.
- **SMB client, always available:** `net use`, Map Network Drive and Explorer work with SMB shares, with explicit credentials, byte-range locks, directory change notifications and a 20-second limit for a silent server. Client only: no SMB server, no durable handles.
- **IPv6 on by default, remainder complete:** router advertisements, DHCPv6 renew and release for standard users, MLDv2, source address selection follow-ups and IPv6 name handling. IPv6 is turned off with `Tcpip6\Parameters\DisabledComponents`.
- **Registry key permissions are enforced** on every open, create and delete; an earlier install runs a one-time transition at its first start.
- **Window surfaces on 64-bit:** every top-level window draws into a surface of its own, and what a window uncovers is shown from the surfaces below without a repaint.
- **Virtual machines:** drivers for the controllers and adapters that QEMU/KVM, Proxmox, VirtualBox and Hyper-V generation 1 offer; VirtIO SCSI and Block as system disks; Setup and boot on UEFI computers; and NitroOS no longer writes all of a guest's memory once after every boot (a 4 GB guest holds about 0.6 GB of host memory after boot instead of all 4 GB; the unattended install is about 8 % faster).
- **Setup:** a profile and component page (standard, minimal, core), unattended installs by answer file with component selection and optional growth of the system volume, and USB keyboards in Setup.
- **Storage:** flushed data survives a power cut, an NTFS volume left damaged by a power cut is repaired at the next start, and a damaged or crafted NTFS, UDF or ext/btrfs disk can no longer stop the system as easily (ext2/3/4 and btrfs volumes are not mounted by default: see the upgrade notes).
- **Remote Desktop** is an optional add-on installed through Features (Administrators only).
- **Security:** integrity labels, service identities, token and descriptor rules, separation of desktops, access-checked account and policy services, encrypted storage of system secrets, and a more careful registry hive loader. Details under Security below.
- **Locales:** 872 locale names are known (it was 231).
- **Applications:** Edge's renderer processes start, the Windows Installer works for standard users, installers built with WiX Burn (the Python installer among them) no longer fail, a password-protected screen saver locks on resume, and Chrome 158 starts.
- **Browser demo:** the demo at https://demo.nitroos.org/ runs a 2026.12-1 build and gives the guest a network through the visitor's own browser.
- **Branding:** every build and ISO carries the NitroOS artwork and display names.
- **Upstream synchronisations:** three, up to ReactOS master `a3772c9df2a` (keyboard layouts and fixes of layout data).

### Upgrade notes

- **Administrator password.** After an upgrade from 2026.11-1 or 2026.11-2 the Administrator password must be set again. If you set the built-in Administrator's password with `net user Administrator <password>` on 2026.11-1 or 2026.11-2, that command did nothing and the account has no password; after the upgrade log on at the console with an empty password and set one (Users control panel, or `net user Administrator <password>`, which works now). The same applies to Guest and to any account that was blank and "set" this way. Accounts whose password was stored by another route (`net user NAME PASSWORD /add`, the Users control panel, `NetUserChangePassword`) keep it.
- **Registry key permissions are enforced.** The permissions stored on registry keys are checked on every open, create and delete. An install made with an earlier build runs a one-time transition at its first start and writes a report: keys that users made anywhere in `SOFTWARE` are reset, and descriptors or links planted by other accounts in per-user hives are replaced, once per hive. If untrusted accounts existed on the system before the upgrade, install fresh instead. Registry virtualization is not implemented.
- **Program version.** A program without a Windows 8.1 or Windows 10 entry in its manifest is told Windows version 6.2. Old setup programs that require Windows 8.1 or later will refuse to run.
- **Sessions.** The interactive user runs in session 1 and services in session 0. Programs that looked for a service's window, or for a `Global` object without the `Global\` prefix, must use the prefix.
- **Working set right.** An upgraded system gets the new right "increase a process working set" for Users at its first start after the update. Rights an administrator removed stay removed.
- **IPv6.** IPv6 is on. The value `Tcpip\Parameters\Ipv6Enable` of earlier builds is no longer read; to turn IPv6 off use the value `Tcpip6\Parameters\DisabledComponents`. A system that had `Ipv6Enable = 0` has IPv6 on after the update.
- **Flushing.** Programs that flush after every small write (`FlushFileBuffers` per file or per append) are up to 1.7 times slower than in 2026.11-2 on a disk where a flush costs; flushed data now survives a power cut.
- **Visual Studio Code.** The integrated terminal of VS Code needs the setting that makes it use the system's pseudo console: set `terminal.integrated.windowsUseConptyDll` to `false`.
- **ext2/3/4 and btrfs volumes.** A fresh installation does not mount them; they show as RAW (unformatted). To mount them, run `sc config ext2fs start= demand` or `sc config btrfs start= demand` as an administrator: the volumes mount at once, no restart needed. Turning a driver on means that NitroOS reads every disk of that kind that is attached, including disks you did not make, and a damaged or crafted disk could stop the system; do it only for disks you trust. A system upgraded in place keeps the drivers enabled as they were. Installing NitroOS onto a btrfs partition still works; such a system also mounts any other btrfs disk attached to it. An ext4 volume created with the `64bit` feature (the default of current mke2fs) is not readable, enabled or not, as in earlier releases.

### What NitroOS adds on top of ReactOS
Everything from the previous releases, plus the following in this release. Each item says what changed for the user and ends with the merges that made it.

#### Installation, hardware and hypervisors

This release was tested in virtual machines: QEMU/KVM, Proxmox VE, VirtualBox and Hyper-V generation 1 (Hyper-V generation 2 is not supported; VMware and real hardware were not tested). It adds drivers for the disk controllers and network adapters those hypervisors offer, stops the New Hardware wizard from asking for devices that need no driver, and brings Setup and boot on UEFI machines. VirtualBox with the ICH9 chipset is not supported yet; see the limitations.

- The product name, artwork and display names say NitroOS in every build, and the ISO volume label is NitroOS. ([`bcd2ee4adb9`](https://github.com/nitroos-org/reactos/commit/bcd2ee4adb9c58cc3f18a24704eda59afb4055d7), [`2cd389844c0`](https://github.com/nitroos-org/reactos/commit/2cd389844c0bd229bf71f8b9d3a27f6b3dc1b474))
- The boot disc starts the live environment by default, not its debug entry. ([`1164265aeef`](https://github.com/nitroos-org/reactos/commit/1164265aeef9b2b6426a86f7a1064ed725dfc682))
- VirtIO SCSI and VirtIO Block disks work as system disks, including during Setup. A hang and I/O errors under load on these disks are fixed. ([`0fffaaa7bb2`](https://github.com/nitroos-org/reactos/commit/0fffaaa7bb2a07fce8016c3e942f7382cfe45032), [`1bd83eff50d`](https://github.com/nitroos-org/reactos/commit/1bd83eff50d059206f9387c6123ad1847f3db013))
- The VirtIO GPU display keeps one frame buffer for the life of the device; after a mode change the desktop used to be drawn into memory that had been freed. ([`8172ee8eeae`](https://github.com/nitroos-org/reactos/commit/8172ee8eeaec78eb672b865948f8ace6bc21a8e0))
- New drivers for devices that hypervisors offer: the VMware paravirtual SCSI controller, the LSI Logic Fusion-MPT SAS controller, the LSI MegaRAID SAS controllers (1078 and 2108), the LSI Logic 53C895A and 53C810 (the default controller of older Proxmox templates), the Intel 82574 (e1000e) network adapters and the vmxnet3 network adapter. Setup finds a disk on these controllers. ([`0481525c62e`](https://github.com/nitroos-org/reactos/commit/0481525c62ecb8362592ce33adfe3046199811d0), [`449c5957cda`](https://github.com/nitroos-org/reactos/commit/449c5957cda98875c8ffa229edd7f68068d268ff), [`56a8562f4f3`](https://github.com/nitroos-org/reactos/commit/56a8562f4f32dbb14ad252bbb5c51f887381cae8))
- Disk controllers in virtual machines: the 53C8xx driver recovers from a host disk that stalls, the VirtualBox LSI Logic parallel controller (LSI53C1030) is driven by the Fusion-MPT driver, bochs-display with SeaBIOS starts on 64-bit, and a firmware that writes into low memory no longer damages the boot loader's data. A storage driver is loaded at boot only when its controller is present. Setup says so when the firmware cannot see the disk, and when a disk controller has no driver. ([`cd8451d36ba`](https://github.com/nitroos-org/reactos/commit/cd8451d36bac6e923e90ce4a0ee5cf6296acaf23), [`8b1e693e0cf`](https://github.com/nitroos-org/reactos/commit/8b1e693e0cf1c6ef57a990ef491652da1cf5dd7c), [`837b280a6ff`](https://github.com/nitroos-org/reactos/commit/837b280a6ffd6de944d843c74da111198a07d27b))
- Network adapter drivers: the PCnet driver no longer drops frames when it loads its multicast filter; NE2000 transmit and receive fixes and an adapter with its cable out is reported as such; the dc21x4 setup frame filter is fixed. ([`281e6c8a545`](https://github.com/nitroos-org/reactos/commit/281e6c8a545dbac285341f2f4e5f21c2324b23f9), [`c1791bcff75`](https://github.com/nitroos-org/reactos/commit/c1791bcff7590d97f6517e76638ce18c2ae5c69b), [`567fa1095bc`](https://github.com/nitroos-org/reactos/commit/567fa1095bc9551c4a873725ed939e326ff6d3b5))
- No New Hardware wizard for devices that need no driver: the QEMU firmware configuration device, the ACPI TPM 2.0 device, the VirtIO serial controller (including the Proxmox Windows 11 preset), the Hyper-V devices and the HD Audio function group. ([`c7d9677d894`](https://github.com/nitroos-org/reactos/commit/c7d9677d894899c9a585495459c17e985eac318e), [`d45784ee853`](https://github.com/nitroos-org/reactos/commit/d45784ee8538e6bde4949271c6f04a478d5b9e9c), [`a9a06c4fb90`](https://github.com/nitroos-org/reactos/commit/a9a06c4fb904aaa756d8ed0fe2f0038562282794), [`9fdf9b1fb40`](https://github.com/nitroos-org/reactos/commit/9fdf9b1fb40b170b8ebfdf03b088ebc31c63add3))
- A virtual machine without an I/O APIC gets the uniprocessor ACPI HAL, and machines without a periodic RTC interrupt and without a PIT get their clock from the local APIC timer. A stop with INACCESSIBLE_BOOT_DEVICE on such a machine is readable. ([`a9a06c4fb90`](https://github.com/nitroos-org/reactos/commit/a9a06c4fb904aaa756d8ed0fe2f0038562282794), [`276e47cb923`](https://github.com/nitroos-org/reactos/commit/276e47cb923f56a3a548a002fed2f78f986b3c2f), [`f43ed1c081e`](https://github.com/nitroos-org/reactos/commit/f43ed1c081eb6bd68b85e73eaca9dcd0e6a283ed))
- Machines without ACPI: a PS/2 keyboard and mouse are found, and the first boot no longer stops in the keyboard driver. ([`87c0906a91b`](https://github.com/nitroos-org/reactos/commit/87c0906a91b75543bde4083776b3c6dfa7661c2a), [`1b8874ac07c`](https://github.com/nitroos-org/reactos/commit/1b8874ac07cb2e4cf15d0f994e63f48922db7e69))
- USB keyboards work in Setup and on xHCI (USB 3) controllers, with working indicators and key repeat, and a missing driver library for a framework driver now fails that driver cleanly instead of stopping the system. ([`ce943e4ce2d`](https://github.com/nitroos-org/reactos/commit/ce943e4ce2d061a5626c019ad0f98e91a8aa1e98), [`2f7b83d5e65`](https://github.com/nitroos-org/reactos/commit/2f7b83d5e65ac53dba4119808708525e7eee7c7a), [`7bb108987f9`](https://github.com/nitroos-org/reactos/commit/7bb108987f95a1e5ee52b9eb3f18f4ecacb6b0d1))
- Setup and booting on UEFI computers: text-mode Setup on the firmware's framebuffer, GPT disks and the EFI system partition, the loader in its own directory, boot entries tied to partition GUIDs (an install never takes over another installation's entry), BIOS CD boot with a GPT disk, and a start of the right disk when a copy of it is attached. ([`242b17b1d06`](https://github.com/nitroos-org/reactos/commit/242b17b1d0619daaedd01d4d38f75d2380089c2a), [`d7f8d8bd85f`](https://github.com/nitroos-org/reactos/commit/d7f8d8bd85fada8510472d8af53d1f331dd24b2a), [`d46804cf4f9`](https://github.com/nitroos-org/reactos/commit/d46804cf4f9912deb6a758f6c15241f87bcc03f9), [`a64f809e7c4`](https://github.com/nitroos-org/reactos/commit/a64f809e7c447158d1af11de24b92a12b50c401d), [`9cb6f8a5cac`](https://github.com/nitroos-org/reactos/commit/9cb6f8a5cac07a6b31daaae96b1444026f7b1317), [`085d3944514`](https://github.com/nitroos-org/reactos/commit/085d3944514f45789ab429328d891f3c18d093ae), [`020e7699614`](https://github.com/nitroos-org/reactos/commit/020e7699614e04dbb5b747caf0f296aef8415eca), [`676350f0e4d`](https://github.com/nitroos-org/reactos/commit/676350f0e4d99dc4fafa5d39acbb7218f44ecd6a), [`bd9508cb92c`](https://github.com/nitroos-org/reactos/commit/bd9508cb92c72ecae58b6c758f20d8698bee57b8), [`2639dc12d83`](https://github.com/nitroos-org/reactos/commit/2639dc12d83415cf7263d396afc127101f415e14))
- Installing next to another system on UEFI: an unattended install uses the free space of a disk that holds another system and refuses that system's partitions instead of formatting one. A copy of an installed disk gets volume letters of its own, and Setup takes the disk signature, GPT GUIDs and volume serials from the system random number generator. The machine SID and the generated computer name also come from it, so copies of one installed disk no longer share them. ([`bea3fa3ac30`](https://github.com/nitroos-org/reactos/commit/bea3fa3ac3093f1c40bc10b986c94e1f58b39809), [`6418f72d09d`](https://github.com/nitroos-org/reactos/commit/6418f72d09d0c1e68017e90b407c16ce4d48d352), [`02b519f9567`](https://github.com/nitroos-org/reactos/commit/02b519f956761cf5b72f871e7d1dcf763b279c7a))
- A UEFI machine whose display adapter has no driver now reaches the desktop through a display driver for the framebuffer the firmware set up; the firmware's mode is kept or chosen in freeldr.ini. ([`a7b4bd27fe0`](https://github.com/nitroos-org/reactos/commit/a7b4bd27fe0a48dceaf8d6ca6bf0e0c94edfea30))
- The 64-bit boot loader no longer maps the first gigabyte write-through, and the stop screen no longer waits for the boot video lock (stop 0x7B is explained on screen). ([`136ff53b177`](https://github.com/nitroos-org/reactos/commit/136ff53b177e0301381bd3728986737ec884e242), [`4c4fe75a632`](https://github.com/nitroos-org/reactos/commit/4c4fe75a632bf37f2ef8971803d721949a43121a))
- AHCI controllers with 64-bit ports get their DMA memory above 16 MB, and device memory above 1 TB can be mapped. ([`caca57f5645`](https://github.com/nitroos-org/reactos/commit/caca57f56458d74b0f0e95db2c35e59db548be1d), [`cde134b2d80`](https://github.com/nitroos-org/reactos/commit/cde134b2d8075f99150dfa9c0fe829a405cd3e04))
- Unattended Setup by answer file: the file is searched for on a second volume too, Setup keeps a log, passwords are removed from the answer file after use, an answer file can keep the computer name and Administrator password page interactive at the first start, and the system volume can grow into free space behind it at the first start (`ExpandSystemVolume`, for disk images that are started on a larger disk). ([`c487b8ef1b7`](https://github.com/nitroos-org/reactos/commit/c487b8ef1b7f3184bdab091f4984e73d90911119), [`b9cb90b976a`](https://github.com/nitroos-org/reactos/commit/b9cb90b976a0e65081bd627b1084c4fa0ac23e12))
- Choosing what to install: Setup has a profile and component page (standard, minimal, core), an unattended `[Components]` section leaves components out, and left-out components can be added later with their service start values, fonts and 32-bit COM servers registered. A default install is unchanged. ([`f21b8c39d91`](https://github.com/nitroos-org/reactos/commit/f21b8c39d91d4d8b4f911149f971c631e9cb76b1), [`9adef5ac840`](https://github.com/nitroos-org/reactos/commit/9adef5ac840c82ce6374ccd62e326eab01043c61), [`18e31e1716d`](https://github.com/nitroos-org/reactos/commit/18e31e1716d5a1d872e2b801addf4f5da1289c5b), [`1fa9cd16b53`](https://github.com/nitroos-org/reactos/commit/1fa9cd16b535bb151f777d5bee32d12f7ba100b7), [`85f4335e6b1`](https://github.com/nitroos-org/reactos/commit/85f4335e6b17080dffac7479d539b6a889eafcf1))
- Setup checks the minimum system partition size and cleans up a half-installed PowerShell 7. ([`cd55f291e1d`](https://github.com/nitroos-org/reactos/commit/cd55f291e1dfdaf5526e2c677fbdb17a763a2206))
- The Features manager has an OpenSSH Client feature, shows an add-on's notice before it is turned on, and says clearly when the user is not an administrator. ([`8b37e27543e`](https://github.com/nitroos-org/reactos/commit/8b37e27543eb0f43c4d9863593adb233535d181b), [`f7e2a05ebed`](https://github.com/nitroos-org/reactos/commit/f7e2a05ebedfa594a77ed5489a5d6c6ab7e9253c))
- Remote Desktop is an optional add-on installed through Features (Administrators only); it installs the published package nitro-rdp 1.0. ([`35660b5ca6f`](https://github.com/nitroos-org/reactos/commit/35660b5ca6fc82c53ad218a8254a11b435021dff), [`912bbc5f9cb`](https://github.com/nitroos-org/reactos/commit/912bbc5f9cbf9c45b405fa2cf501c0289e703c2f), [`abfb71b6cc9`](https://github.com/nitroos-org/reactos/commit/abfb71b6cc9542d3851ddce373dda719c71b6013))
- The amount of installed memory is read from the firmware's memory device tables (`GetPhysicallyInstalledSystemMemory`), also for 32-bit programs. ([`e6be1a92b89`](https://github.com/nitroos-org/reactos/commit/e6be1a92b898b593e8e2a1e6bd892bfeeeb921e4))
- More keyboard layouts and keyboard-handling fixes from the weekly synchronisation with ReactOS (three synchronisations in this release; the last one added eleven layouts and fixed two layouts' data). ([`fe0e832d3e3`](https://github.com/nitroos-org/reactos/commit/fe0e832d3e3d658a87c1cf3f9709f39441f17f2d), [`18a685bc1c8`](https://github.com/nitroos-org/reactos/commit/18a685bc1c89be1722ac25a3b30987f25febadf4), [`aad172d2994`](https://github.com/nitroos-org/reactos/commit/aad172d2994cdc554b924faa8aaf497daa057233))
- The Features manager can take an operating system component out again: `featmgr /disable <component>`. ([`680c2cea5d2`](https://github.com/nitroos-org/reactos/commit/680c2cea5d2e664103e36a7e55a294dad6161112))
- The boot loader reports an error for an NTFS system volume whose boot sector or directory index is damaged; before, it could stop with a trap or hang.

#### Applications, sessions and services that now work or work better

- The Windows Installer works for standard users: per-user installs work and keep their data under the user's own registry, per-machine installs are refused with the proper error, `msiexec /f` works, and removal and repair use the registered component paths. Removing a product that is not installed fails at once with ERROR_UNKNOWN_PRODUCT (the Firefox MSI used to run its installer again). Edge's installer no longer fails on its global mutex. ([`7d116e2235a`](https://github.com/nitroos-org/reactos/commit/7d116e2235a2f3c245ef8b3c8f0d068fa3ce3be9), [`bdd56aae876`](https://github.com/nitroos-org/reactos/commit/bdd56aae87634b8b047f5e9123b9fc6fc4a0ddba), [`b2683ba248d`](https://github.com/nitroos-org/reactos/commit/b2683ba248d567b0564f348a4231f9417a69a1dd), [`4eea1cdc80a`](https://github.com/nitroos-org/reactos/commit/4eea1cdc80a99ff9b48bb661887a409b6f7b3dfe))
- Edge's renderer processes start: processes in an AppContainer get access to the objects every such process opens (known DLLs, the API port, the window station and desktop, KsecDD, named pipes) and only what their package and capability SIDs are granted. ([`b3f2c8b11ee`](https://github.com/nitroos-org/reactos/commit/b3f2c8b11ee57f37399811331c9e53847b09729d))
- Installers built with WiX Burn, among them the Python installer, no longer fail with error 87 when they reset the permissions of their cached files. ([`3f1e7e53499`](https://github.com/nitroos-org/reactos/commit/3f1e7e53499030e779b4f339f2776442fa12fa4a))
- Chrome 158 starts (`QueryInterruptTime` is exported), and programs start again after the clock was set back. ([`1f7556834a3`](https://github.com/nitroos-org/reactos/commit/1f7556834a37c08a44a99ea588fcb370ff83de98), [`78a7708e667`](https://github.com/nitroos-org/reactos/commit/78a7708e6674ea6fe6bc3b4d933255dc60af6db6))
- Node.js `fs.fchmod` and editors that reopen handles work (`ReOpenFile`). ([`067180528ee`](https://github.com/nitroos-org/reactos/commit/067180528eea98e8d6169e82e6b2c133bd2df89d))
- A console program can end a blocked console read with `CancelIoEx`; two console programs started at the same moment no longer fail with c0000142. ([`8f2fc6c972a`](https://github.com/nitroos-org/reactos/commit/8f2fc6c972a35fe97894e6da6e766b6c8d783f0a), [`dedb76c7945`](https://github.com/nitroos-org/reactos/commit/dedb76c7945189209523af46ca704fa801e32356))
- .NET: `NegotiateStream` works with NitroOS authentication, and the 32-bit .NET runtime no longer ends with a fatal error when it resumes a thread it stopped for garbage collection. ([`2fddcbc4ddc`](https://github.com/nitroos-org/reactos/commit/2fddcbc4ddcf8f456b23bfd727d31fc71f64974b), [`aba1e56613d`](https://github.com/nitroos-org/reactos/commit/aba1e56613db9e92f487520a248ee9880e04e8ce))
- Direct2D drawing is faster on the software renderer: solid fills use a simple pixel shader (3,000 fills 29 ms to 18 ms), opaque fills are drawn without blending, glyph runs are cached and stale brush bindings are cleared. ([`5505cb29013`](https://github.com/nitroos-org/reactos/commit/5505cb2901374868170dd9e95947a6aa5836dd4f), [`062232eb25f`](https://github.com/nitroos-org/reactos/commit/062232eb25f3d80b414e4b0ee3b1b5ff95087887))
- The edit control returns no text from a destroyed control, and `GetCharWidthInfo` is implemented (margins of CJK fonts); `GetMessageA` and `PeekMessageA` no longer sign-extend the upper half of the code page in `WM_CHAR`; `WM_GETTEXT` sent to an edit control in another process returns its text. ([`f96f4d6c178`](https://github.com/nitroos-org/reactos/commit/f96f4d6c17868c00db2fb5c4999202a9e105b793), [`f321517177d`](https://github.com/nitroos-org/reactos/commit/f321517177db223370094f32835a680805e55c0b), [`8b922f2d99c`](https://github.com/nitroos-org/reactos/commit/8b922f2d99c4aa394f196e0957190a8d3f7126d4))
- Explorer started with a link on its command line parses it correctly, a folder view collects the changes of an item for a quarter of a second (it repainted one item about a thousand times a second while a file was appended), a popup restores what it covered when it is hidden, and hiding the caret no longer sets an error (TrackPopupMenu). ([`7542bce6569`](https://github.com/nitroos-org/reactos/commit/7542bce65696138d4aae1e0a7f327d67271fc120), [`71234677299`](https://github.com/nitroos-org/reactos/commit/71234677299c941110d397ce8dd9226a48118233), [`4924e7eae6d`](https://github.com/nitroos-org/reactos/commit/4924e7eae6d7223fa8e2ffdaa8727e0f27149f1b), [`5007f666014`](https://github.com/nitroos-org/reactos/commit/5007f6660148a2cf2614d443404da45c4fb93142))
- Themed windows: visual styles register on every reported system version, a themed taskbar rebar draws its parent's background, a list view with visual styles no longer stays blank after a cancelled context menu, and window contexts are kept out of window properties. ([`7c852c64045`](https://github.com/nitroos-org/reactos/commit/7c852c6404500f1d89241fad324d062f05f7689a), [`57801231ba3`](https://github.com/nitroos-org/reactos/commit/57801231ba33379aba41325ffe5a3c22ca047302), [`ce62d4c9f43`](https://github.com/nitroos-org/reactos/commit/ce62d4c9f4365a3c5e084fc68f0fc46ad9fb0eb5), [`4888fa1fc19`](https://github.com/nitroos-org/reactos/commit/4888fa1fc1958ec01e8151883f5b5ae5fda065a8), [`fefcf16a950`](https://github.com/nitroos-org/reactos/commit/fefcf16a9508f7c5f7577771e7282046b6f51fcc))
- The console cell is as wide as the glyph advance. ([`ad4fb9ec430`](https://github.com/nitroos-org/reactos/commit/ad4fb9ec43058383449520c9e364cfb648dda461))
- The clipboard handles image formats, delayed formats of a destroyed owner, the viewer chain, text by locale, handle rules and size checks; metafiles put on the clipboard are freed when it is emptied; the paged pool the clipboard holds is bounded, and a failed `SetClipboardData` gives its data back. ([`079db38f764`](https://github.com/nitroos-org/reactos/commit/079db38f76435c668031a166ef97d67137813fae), [`71234677299`](https://github.com/nitroos-org/reactos/commit/71234677299c941110d397ce8dd9226a48118233), [`e049b745eef`](https://github.com/nitroos-org/reactos/commit/e049b745eef827550ad3deba79f53cbca06d8f5f))
- A password-protected screen saver: it locks on resume and runs on its own desktop, with its policies and settings. The unlock dialog asks the system for the password and no longer keeps it, expired passwords are handled at unlock, only the session's user unlocks the workstation, and domain-qualified names and account-state messages appear. ([`3a18c0d48b5`](https://github.com/nitroos-org/reactos/commit/3a18c0d48b506bf7e926dc2fd74419259688f137), [`afda2d2596e`](https://github.com/nitroos-org/reactos/commit/afda2d2596ec5f7d5207d431fa5ae312f3db5aaa), [`676de461988`](https://github.com/nitroos-org/reactos/commit/676de4619887e9eaf60ec2d6c4b0f6fbbd67033a))
- PowerShell 7 and Firefox are offered on 32-bit systems, `schtasks` works for a standard user, and the PowerShell `Cert:` drive lists the Root store once. ([`0deee139a36`](https://github.com/nitroos-org/reactos/commit/0deee139a3660156c71225486f532ef3efdb1727), [`29d48dbf215`](https://github.com/nitroos-org/reactos/commit/29d48dbf215c287b2dfce6efb46cd7ee016f563c))
- `WinHTTP` accepts a certificate that names the server by its IP address, and a root certificate added to the machine store is trusted by chains built afterwards in the same process. ([`fd503b59eaf`](https://github.com/nitroos-org/reactos/commit/fd503b59eafc6d3d98c1215ac0945a53afd75da9), [`01781808bf8`](https://github.com/nitroos-org/reactos/commit/01781808bf89f694124931260164f187195d4198))
- A standard user can print to a software printer, and a 32-bit print client reads the 64-bit spooler's structures correctly (it used to crash). ([`01781808bf8`](https://github.com/nitroos-org/reactos/commit/01781808bf89f694124931260164f187195d4198), [`fd503b59eaf`](https://github.com/nitroos-org/reactos/commit/fd503b59eafc6d3d98c1215ac0945a53afd75da9))
- Services: `sc.exe` has `sidtype`, `qsidtype` and `showsid` and unknown commands return at once; services get `SERVICE_CONTROL_SHUTDOWN` and pre-shutdown notices with their timeouts, services get 5 seconds to stop at shutdown, and the DNS resolver and time services report at once that they stopped (restart 5 to 20 seconds faster). ([`12c8028ef31`](https://github.com/nitroos-org/reactos/commit/12c8028ef319cd1e5aa86367e5f70d7c6cdc2e14), [`d9f5e5d1a2a`](https://github.com/nitroos-org/reactos/commit/d9f5e5d1a2a700d05c623527dc1a5acc901fec8d), [`b781461b708`](https://github.com/nitroos-org/reactos/commit/b781461b70830e33f25c76afcdd205c1d636c97f), [`0fc8d3fb359`](https://github.com/nitroos-org/reactos/commit/0fc8d3fb359f473dae94312a9fbdb3ae769e0567), [`1c1c9e9a522`](https://github.com/nitroos-org/reactos/commit/1c1c9e9a52205507206f832a254a6003633bdc0c), [`6a0af6cceab`](https://github.com/nitroos-org/reactos/commit/6a0af6cceaba91d035e1fc81c213c0ac3dff4012))
- A service start waits for the services it depends on first, the boot pass starts a service's dependencies first, circular service dependencies are refused at configuration, and clients of the service control manager wait for its start event by the global name (a client outside session 0 no longer waits three minutes). ([`c7a1d01689f`](https://github.com/nitroos-org/reactos/commit/c7a1d01689f07e61c63503fd7ed6a7d80803a6e4), [`40482ead211`](https://github.com/nitroos-org/reactos/commit/40482ead211d55c5ab187baded287962e7bc0db7), [`6d69ffbce12`](https://github.com/nitroos-org/reactos/commit/6d69ffbce121cc8150c7f289e37e344795598c35), [`e820d8be1fe`](https://github.com/nitroos-org/reactos/commit/e820d8be1fe8c2c95f1d25bbed6fb1a99afd6dbf))
- Services of the system account get the environment of its own profile. ([`8af76286563`](https://github.com/nitroos-org/reactos/commit/8af762865632ab724f4a5e03d36ae3a42e9b469c))
- Programs report the Windows version 6.2 unless their manifest has a Windows 8.1 or 10 entry (see the upgrade notes); `winver` reports the version the system reports, programs of the console session get `SESSIONNAME=Console`, and `ProcessIdToSessionId` needs only the limited query right. ([`9d2d1fde9e9`](https://github.com/nitroos-org/reactos/commit/9d2d1fde9e90917915cd76df9fc9d75265a3050e), [`6e3e936b25f`](https://github.com/nitroos-org/reactos/commit/6e3e936b25f0afb8d5f54e9e8a23a7c14a07ad30))
- Real sessions: the interactive user runs in session 1 and services run in session 0. The session manager starts the console session's win32k, csrss and Winlogon; window stations belong to the program's session; `runas` starts a program in the caller's session; the WTS functions report the real sessions; programs started by `runas` for another account can create named objects in the caller's session and keep their window station and desktop until the last process is gone. ([`f4eeda70acc`](https://github.com/nitroos-org/reactos/commit/f4eeda70acc52af984defc86268c55efc5e98536), [`075cc05837d`](https://github.com/nitroos-org/reactos/commit/075cc05837d5a586e23916fb2c97f9dd0e95a795), [`92f62b04e20`](https://github.com/nitroos-org/reactos/commit/92f62b04e2038583865a6ecad2baef4098788817), [`d97b07e3ffc`](https://github.com/nitroos-org/reactos/commit/d97b07e3ffcf97f6aa340a622032fa5eb2cc809d))
- Logon and logoff: a logoff no longer hangs or leaks a desktop handle, a profile reference count left by a session that did not end is reset, the hidden network tray dialog no longer takes the keyboard focus after logon, and `ForceAutoLogon` logs on again after a logoff. ([`2dc3ee7e47a`](https://github.com/nitroos-org/reactos/commit/2dc3ee7e47aa933d0cec04ffde57eb359da8ffa9), [`03fe7eb31d8`](https://github.com/nitroos-org/reactos/commit/03fe7eb31d8dfd919164966a527b77d8e58abf7c), [`6a0af6cceab`](https://github.com/nitroos-org/reactos/commit/6a0af6cceaba91d035e1fc81c213c0ac3dff4012), [`9bbc72838a8`](https://github.com/nitroos-org/reactos/commit/9bbc72838a8282359912ceaf44193a474b5d0404))
- The wallpaper bitmaps are freed at every change and logon (7.7 MB of paged pool were lost per logon). ([`075cc05837d`](https://github.com/nitroos-org/reactos/commit/075cc05837d5a586e23916fb2c97f9dd0e95a795))
- `GetProcAddress` of a module that is loaded and initialised no longer waits for the loader lock: a program that looks up a function while another of its threads loads a library does not hang (Firefox did, at times). This also holds for functions that one system library forwards to another, such as the `ole32` functions that live in `combase`. ([`e9448d1e6b7`](https://github.com/nitroos-org/reactos/commit/e9448d1e6b7ed35e64da87d3f5ac8abac4bf62ee), [`6dbf479db19`](https://github.com/nitroos-org/reactos/commit/6dbf479db19023842d7d24bbd300cad9945ddadc))
- `NotifyServiceStatusChange` is served by the service control manager: a state that lasts only a moment is reported, `SERVICE_NOTIFY_DELETE_PENDING` arrives when the service is deleted, and a service control manager handle reports created and deleted services. ([`5c54b52c07b`](https://github.com/nitroos-org/reactos/commit/5c54b52c07b0c627142487c3e20dd9b8d05890db))
- Write watch (`VirtualAlloc` with `MEM_WRITE_WATCH`, `GetWriteWatch`, `ResetWriteWatch`) is implemented, also for 32-bit programs on 64-bit: the 32-bit .NET runtime now runs its background garbage collector instead of falling back to the blocking one. ([`17d2aefd864`](https://github.com/nitroos-org/reactos/commit/17d2aefd864a39111503dfef705408d031b267bb))
- `CreateAcceleratorTable` accepts an `ACCEL` array at any 2-byte aligned address in 32-bit programs (an array at an address that was not a multiple of 4 was refused with error 998). ([`a6706406b03`](https://github.com/nitroos-org/reactos/commit/a6706406b039b55bf7c2669ac49714502bf5d739))
- An exception raised inside a dialog procedure is no longer swallowed: it reaches the handlers of the thread and, if there is none, the unhandled-exception filter of the process, (before, `SendMessage` returned 0 and the program went on in an unknown state). A program that relied on the swallowing now stops with the fault it had. ([`a8ee6f25196`](https://github.com/nitroos-org/reactos/commit/a8ee6f25196601f7530fb308ec53bc3c78c7e210))
- `GetTempFileName` with a number above 16 bits returns the low 16 bits, as the name always used, and a number whose low 16 bits are 0 is treated like 0: a name is generated and the file is created. ([`34350fbc6cf`](https://github.com/nitroos-org/reactos/commit/34350fbc6cfa5dd93e2c36703e31eb0573cee741))
- Programs built for Windows Vista or later that read the system fonts through the ANSI `SystemParametersInfo` call get them: the 344-byte `NONCLIENTMETRICSA` was refused, and a program that did not check drew its dialogs without any text (seen in the Oracle Database 21c XE installer). ([`3869bbe3444`](https://github.com/nitroos-org/reactos/commit/3869bbe344487222951b76256534154001825edd))
- `VirtualProtect` over a range that spans several sections of one loaded module works (the change applies to all of them and the first page's old protection is returned), and a range that runs past the end of a mapped view is refused without changing anything (it succeeded for the part inside the view). ([`93244c8fa00`](https://github.com/nitroos-org/reactos/commit/93244c8fa00fd7184f64907ffc80b5086f99eade))
- Windows Installer patches: `mspatcha` is synced to Wine 11.21 and applies delta patches of data files and 64-bit programs (most patch files failed before). ([`18a935eefc2`](https://github.com/nitroos-org/reactos/commit/18a935eefc21397798a876b177e5ba8e0467e04d))
- Delta patches (mspatcha) of 32-bit program files now apply, including files larger than the compression window; installers and updaters that patch files in place get further (148 of the 153 patch files we collected apply; five do not yet).
- WinRT: the Windows.Data.Json classes (JsonObject, JsonArray, JsonValue, JsonError) are there, for 64-bit and 32-bit programs.
- WinRT: the globalization classes (GlobalizationPreferences, GeographicRegion, ApplicationLanguages) can be activated by 64-bit and 32-bit programs.
- Remote Desktop: System Properties has a Remote tab for the optional Remote Desktop server (install it from Features): it shows the state, turns the server and session shadowing on or off, and shows the computer name, port and certificate fingerprint to connect with.
- `cmd`: `copy` and `move` run through `cmd /c` or from a batch file overwrite without asking; questions (`copy /-Y`, `del /p`, `rd /s`, `erase *.*`, `xcopy`) read their answer from redirected input and take its end as "no" instead of waiting for a key; `erase *.*` asks; built-in commands work in a process started without a console. Installers and uninstallers that call `cmd` this way no longer hang (Oracle Database 21c XE now installs, runs and uninstalls). ([`5bde3076715`](https://github.com/nitroos-org/reactos/commit/5bde3076715ca60ad7d40254c16bfadf5be955da))
- Menus of Chromium-based programs (Chrome, Edge, Electron applications such as Bitwarden) no longer show pieces of the windows behind the program around the menu, and dragging a window across them leaves no black band. ([`58437bfccf6`](https://github.com/nitroos-org/reactos/commit/58437bfccf614cf2a7bf0aba2d916c49105d7a4b))
- Windows that a sandboxed (lower-integrity) helper process draws into, as Chromium and Electron programs do, keep their window surface: what was drawn survives being covered and uncovered without a repaint, and repainting such a window costs what it did before.
- Programs that show their interface with the embedded Internet Explorer control and Wine Gecko: scripts marked `defer` run after the page is parsed, and a script's `load` event fires after the script ran (IE11 mode). Adobe's download manager now draws its window. ([`0cb493364e1`](https://github.com/nitroos-org/reactos/commit/0cb493364e112e02a4db02841146e1f4a8ec3ca1))

#### Networking: IPv6, the SMB client and name resolution

- IPv6 is on by default, and its remaining pieces are in: source address selection (multicast scope, dotted IPv4 tail, over-long prefix policy tables), unscoped link-local sends, router advertisements with a shared router table, route information options and preferences per link, duplicate address retry on link-up, unsolicited neighbour advertisements, DHCPv6 renew and release for a standard user, and MLDv2 listener reports with source filters. ([`78ec9878ff2`](https://github.com/nitroos-org/reactos/commit/78ec9878ff285af1fdda9560d5e355c63a4e8703), [`6e11a71be8a`](https://github.com/nitroos-org/reactos/commit/6e11a71be8accb7a97e0dbcb6e89ac2c35777b48), [`6d0cf206eeb`](https://github.com/nitroos-org/reactos/commit/6d0cf206eeb251921a6ff91bf18f7b8e66f84114), [`0ac95c7a03a`](https://github.com/nitroos-org/reactos/commit/0ac95c7a03a0d9f2571fef5d283a72e5d5823eb4), [`9569a0b3cee`](https://github.com/nitroos-org/reactos/commit/9569a0b3cee0692b67ed97312d5e7e01c8d7208d))
- `netsh interface set/show interface` and the NetAdapter cmdlets work with IPv6, and `<address>.ipv6-literal.net` names resolve without a query on the wire. ([`6e11a71be8a`](https://github.com/nitroos-org/reactos/commit/6e11a71be8accb7a97e0dbcb6e89ac2c35777b48), [`1e5871356ae`](https://github.com/nitroos-org/reactos/commit/1e5871356ae511ac983b73a7304bca03210bb5b1))
- IPv6 is turned off only with the Windows value `Tcpip6\Parameters\DisabledComponents`; the `Ipv6Enable` value of earlier builds is no longer read (see the upgrade notes). ([`cc5d455f994`](https://github.com/nitroos-org/reactos/commit/cc5d455f9947066dd3158d2d7c4ee1d1a5c66fcc))
- IPv6 connections: TCP segments reach TCP in arrival order (IPv6 downloads no longer retransmit), the local port of an IPv6 TCP socket is chosen when the socket is opened so connects to `::1` do not fail with WSAEADDRINUSE when the port range is full of TIME-WAIT, listeners keep accepting while their queue has room, and the firewall service learns of IPv6 address changes by notification. ([`12713dd225e`](https://github.com/nitroos-org/reactos/commit/12713dd225e66f8173dd6c23b3090717f89b3718), [`55a17eb32ec`](https://github.com/nitroos-org/reactos/commit/55a17eb32ec13fafc5c365e45520dc9ef1738e2b), [`819c2d93db8`](https://github.com/nitroos-org/reactos/commit/819c2d93db87620d9bbc29d09603c17ef9bb1861), [`dedb76c7945`](https://github.com/nitroos-org/reactos/commit/dedb76c7945189209523af46ca704fa801e32356))
- TCP is more robust: selective acknowledgements are offered and used, partial acknowledgements retransmit the next hole, the out-of-order queue is bounded, the handshake checks the final ACK, the lost-retransmission timer backs off, a connection gives up on unacknowledged data after 19 seconds, the receive queue is sized by memory, and initial sequence numbers and the first ephemeral port are random (TCP and UDP). ([`c66a4e14c6e`](https://github.com/nitroos-org/reactos/commit/c66a4e14c6e8300348f62e59d7d9cb2b74fbc10a), [`0272ee28e2b`](https://github.com/nitroos-org/reactos/commit/0272ee28e2badccd4c4b46d8eb23fe77cf01939e), [`a448876b057`](https://github.com/nitroos-org/reactos/commit/a448876b057d90848cafff1ba8c3cf65824944db), [`3785cceae76`](https://github.com/nitroos-org/reactos/commit/3785cceae76230f35422b8ff2af3479fd4b48cd2), [`b083f139a51`](https://github.com/nitroos-org/reactos/commit/b083f139a51801d4b32f09ba7325488b859ef91d), [`09172c1c51f`](https://github.com/nitroos-org/reactos/commit/09172c1c51f8d3588c800bda928674795681f688))
- TCP details: options set before a connection exists are applied, option setters use the connection under the core lock, a close with unread data sends a reset and a peer's reset after its FIN fails the socket, and an accepted socket inherits the listener's options. ([`f249038e21e`](https://github.com/nitroos-org/reactos/commit/f249038e21ef1546f431442d1fd9052e3505c971), [`044734537e7`](https://github.com/nitroos-org/reactos/commit/044734537e75f2138bbceeaaa04c6d3fe0c804aa), [`1214d89032c`](https://github.com/nitroos-org/reactos/commit/1214d89032cb66da4672576bb153e37fafa65e85), [`5950e1ad1ba`](https://github.com/nitroos-org/reactos/commit/5950e1ad1baa0840065332ae6512616550543914))
- Winsock events and calls: `FD_CLOSE` after a reset and with unread data, `FD_WRITE` re-arm, poll bits after a reset, `select()` takes as many sockets as the caller's sets carry and refuses more than 65535, a `recv` returns what is queued up to its buffer (a loopback exchange of 64 MB used to stall), overlapped stream sends complete and keep their order, `TransmitFile` completes when its data is with a peer on this machine and can be cancelled with `CancelIoEx`, and a socket may join 1024 IPv4 multicast groups. ([`28589559329`](https://github.com/nitroos-org/reactos/commit/285895593297b0e5ac36b8410aa23093f16f8f4a), [`39b0ede3f6b`](https://github.com/nitroos-org/reactos/commit/39b0ede3f6bc8bd92846f64a4e194ab6bd5e2f39), [`ae1ddb50765`](https://github.com/nitroos-org/reactos/commit/ae1ddb50765e8f441d70daaba760e84b51f9670f), [`e61e9180fa6`](https://github.com/nitroos-org/reactos/commit/e61e9180fa639820a139edf39836ab768ab2aa91), [`6276830ebce`](https://github.com/nitroos-org/reactos/commit/6276830ebcea3732a572fcd480be037edb2b43e8), [`5e9708f3f51`](https://github.com/nitroos-org/reactos/commit/5e9708f3f51505503be78401fafe8200cbe9b812), [`d9ef6db22c2`](https://github.com/nitroos-org/reactos/commit/d9ef6db22c297a46788abf69f56f941f4f1e9744), [`40482ead211`](https://github.com/nitroos-org/reactos/commit/40482ead211d55c5ab187baded287962e7bc0db7), [`3471f1912b1`](https://github.com/nitroos-org/reactos/commit/3471f1912b1cfb3bc34d19c320a8810889e21893), [`9fdf9b1fb40`](https://github.com/nitroos-org/reactos/commit/9fdf9b1fb40b170b8ebfdf03b088ebc31c63add3))
- Winsock and IP Helper calls: connect timeouts, `WSAConnectByName` and `WSAConnectByList`, a non-blocking connect with no free port, a socket made from a duplicate keeps its source's state, `FIONBIO` completes through the completion port, `WSACleanup` closes sockets, and legacy IP Helper tables are fixed. ([`b75ab6a36b6`](https://github.com/nitroos-org/reactos/commit/b75ab6a36b68e03962065a10173f584ffb8471ff), [`ae53cdaef73`](https://github.com/nitroos-org/reactos/commit/ae53cdaef73d5ac176af1783a817d62c21e48453), [`4b7cf185e8e`](https://github.com/nitroos-org/reactos/commit/4b7cf185e8e9fced7f152b01eb809f58a15a8906), [`9bbc72838a8`](https://github.com/nitroos-org/reactos/commit/9bbc72838a8282359912ceaf44193a474b5d0404), [`cac74559a5c`](https://github.com/nitroos-org/reactos/commit/cac74559a5cb9f130733aaffc296cfd7c8219ea7), [`5993172c727`](https://github.com/nitroos-org/reactos/commit/5993172c7274cb91bab637ba6d01b03916174b19))
- Addresses are kept over a link drop and the DHCP lease is checked after it; the DHCP client finds its adapter by interface name; an interface whose cable is out is reported as it is; a link-speed-based interface metric works with 64-bit speeds; and the interface list has no wrong entries when an address went away. ([`b75ab6a36b6`](https://github.com/nitroos-org/reactos/commit/b75ab6a36b68e03962065a10173f584ffb8471ff), [`9bbc72838a8`](https://github.com/nitroos-org/reactos/commit/9bbc72838a8282359912ceaf44193a474b5d0404), [`c1791bcff75`](https://github.com/nitroos-org/reactos/commit/c1791bcff7590d97f6517e76638ce18c2ae5c69b), [`2ea14de019e`](https://github.com/nitroos-org/reactos/commit/2ea14de019e1c98d509095c06618a098e16a8af3), [`3b2a9ebb3cf`](https://github.com/nitroos-org/reactos/commit/3b2a9ebb3cfface6e8d6e5ae51b18283b9c0e038), [`bd9508cb92c`](https://github.com/nitroos-org/reactos/commit/bd9508cb92c72ecae58b6c758f20d8698bee57b8))
- IPv4 multicast and IGMP: multicast datagrams go to the group address with the multicast TTL, IGMPv3 membership reports (with v2/v1 compatibility, and source changes in INCLUDE mode), and multicast neighbour entries that are bounded and age. ([`5184dd74904`](https://github.com/nitroos-org/reactos/commit/5184dd7490476cbf49113cc910a44a51411b1d16), [`80920e1ce11`](https://github.com/nitroos-org/reactos/commit/80920e1ce11094d203a29a5769ade724aca2e048), [`c38681b1459`](https://github.com/nitroos-org/reactos/commit/c38681b1459f94139e13e1166bc1f0019b64670e))
- `Resolve-DnsName` lists AAAA records first (`Test-NetConnection` by name works in IPv6-only networks); `nslookup` asks for both address families, retries over TCP, reports errors and names an unknown default server; `GetNetworkParams` lists only the name servers of adapters that exist; and WinINet never proxies the machine's own names. ([`75063519d50`](https://github.com/nitroos-org/reactos/commit/75063519d507bffb12406330b2214d8be62b8bb1), [`3b2a9ebb3cf`](https://github.com/nitroos-org/reactos/commit/3b2a9ebb3cfface6e8d6e5ae51b18283b9c0e038), [`0df13e98b85`](https://github.com/nitroos-org/reactos/commit/0df13e98b85084317e6d0592d978598edd6babc6), [`fd503b59eaf`](https://github.com/nitroos-org/reactos/commit/fd503b59eafc6d3d98c1215ac0945a53afd75da9), [`01781808bf8`](https://github.com/nitroos-org/reactos/commit/01781808bf89f694124931260164f187195d4198), [`40482ead211`](https://github.com/nitroos-org/reactos/commit/40482ead211d55c5ab187baded287962e7bc0db7))
- Ping statistics text and an ICMP echo to a neighbour that does not answer behave consistently; the ARP table lists its static entries and the echo data sits behind the reply; an address or route change completes only the requests that were waiting when it happened (the firewall service used to spin in some boots), and it reads addresses at most a few times a second and keeps its policy when it cannot read them. ([`b083f139a51`](https://github.com/nitroos-org/reactos/commit/b083f139a51801d4b32f09ba7325488b859ef91d), [`2a54efc5e0a`](https://github.com/nitroos-org/reactos/commit/2a54efc5e0ac703928780b697ee274b7ccbc8846), [`43f85f49604`](https://github.com/nitroos-org/reactos/commit/43f85f49604e55d93878809140994912f0e5889f))
- SMB client, always available: `net use`, Map Network Drive and Explorer work with SMB shares, with explicit credentials, byte-range locks that go to the server, directory change notifications (Explorer shows files another computer creates), cancellable UNC opens, a 20-second limit for a connection attempt to a silent server, and a lost link ends open handles. Nothing listens and nothing starts until a share is used. There is no SMB server and no durable handles. ([`714d25fba1b`](https://github.com/nitroos-org/reactos/commit/714d25fba1bb58381404ca3bd863790c2761c5a5), [`3688027e47d`](https://github.com/nitroos-org/reactos/commit/3688027e47db4dbd4762ad969dfd125e8c063c29), [`ad01416e445`](https://github.com/nitroos-org/reactos/commit/ad01416e44510fd32e0b2a844724678df726702d), [`6692d698b7d`](https://github.com/nitroos-org/reactos/commit/6692d698b7da14a943602f297cdd97b1645e8ffe), [`5dc2ef3e7f6`](https://github.com/nitroos-org/reactos/commit/5dc2ef3e7f67a329b510b8503362b0b9f0dfffea), [`021e4eed743`](https://github.com/nitroos-org/reactos/commit/021e4eed7434142aae9c283e8954493669438ac9), [`366ea66dbf8`](https://github.com/nitroos-org/reactos/commit/366ea66dbf8ee6d3099c22adc300fff48526948d), [`fb309e148a0`](https://github.com/nitroos-org/reactos/commit/fb309e148a0f297715d4881637a04d404fadf002), [`a6b58138d07`](https://github.com/nitroos-org/reactos/commit/a6b58138d0730a61055a91f4d76e720ee978f3b9), [`473a477c361`](https://github.com/nitroos-org/reactos/commit/473a477c3618fd8e87884212b9b1ad594ebdb7e9), [`9de86236e79`](https://github.com/nitroos-org/reactos/commit/9de86236e7973605e19b68aab8bd12d6a7d40fd8), [`494e9239c08`](https://github.com/nitroos-org/reactos/commit/494e9239c081f1c709281c388f4cd3dfd0c7b5b1), [`b92fb508ad8`](https://github.com/nitroos-org/reactos/commit/b92fb508ad8f5d607cdb201a7948b42f340981a4), [`24adeb4479e`](https://github.com/nitroos-org/reactos/commit/24adeb4479ebb500d100ea2859df9032e3eea734), [`1d9f3d2ec29`](https://github.com/nitroos-org/reactos/commit/1d9f3d2ec290bea66497e35a5c63dc6d53d91921), [`75063519d50`](https://github.com/nitroos-org/reactos/commit/75063519d507bffb12406330b2214d8be62b8bb1))
- Network authentication: NTLM works without an external helper and with Negotiate (SPNEGO) on client and server, with hardening against malformed tokens; sealing, channel bindings, and the fields NTLM sends; and RPC over local calls takes NTLM and the default authentication service only. ([`5e47c7c8d9a`](https://github.com/nitroos-org/reactos/commit/5e47c7c8d9a0d0e4bf6480ea9a77dd11e6c4b5de), [`63ceaeac874`](https://github.com/nitroos-org/reactos/commit/63ceaeac87405dd05c6198e53f9e6316dbe3c5c1), [`15b8314df46`](https://github.com/nitroos-org/reactos/commit/15b8314df465110530eff0f93036e014837afd7f), [`ec5cc8b0698`](https://github.com/nitroos-org/reactos/commit/ec5cc8b0698f40a52437c73808df206aeaf37731), [`9628ba99a72`](https://github.com/nitroos-org/reactos/commit/9628ba99a72f487167ac5dee19cc9b5cba2c61a8), [`2b5ac1cbd71`](https://github.com/nitroos-org/reactos/commit/2b5ac1cbd713d408dd6387af3e836e7c2bba9fec), [`5dbda72c1ec`](https://github.com/nitroos-org/reactos/commit/5dbda72c1ecba4ebac37caf9070cd6232c874378), [`8ef8b7a049c`](https://github.com/nitroos-org/reactos/commit/8ef8b7a049ca9d23165a78ea97941f9d3e016e99), [`c2b0681d740`](https://github.com/nitroos-org/reactos/commit/c2b0681d740561ab3bca76239f3b0f29a984117f))
- Windows Filtering Platform client API (`fwpuclnt.dll`) with an engine that holds no filters; the firewall matches a service condition of any, and an allow rule for any service also lets in processes running as SYSTEM. ([`332029df018`](https://github.com/nitroos-org/reactos/commit/332029df018a69b63a3d7d993eba5799738208c3), [`ec202bab452`](https://github.com/nitroos-org/reactos/commit/ec202bab4526e7b213fdac672c9cfcdca2266eec), [`f218327f5b8`](https://github.com/nitroos-org/reactos/commit/f218327f5b892bb2901ec265c821c374614802b2))
- TCP urgent data: `MSG_OOB` for `send` and `recv`, the exception set of `select`, `SIOCATMARK` and `SO_OOBINLINE`. ([`9ff57344f6f`](https://github.com/nitroos-org/reactos/commit/9ff57344f6f216f873b6d67b0fe164488999bafd))
- A socket request that the system refuses (a raw socket asked for by a standard user, for example) no longer frees a block of the program's heap twice or leaves a helper context behind. ([`6e864871636`](https://github.com/nitroos-org/reactos/commit/6e8648716368dd3b3e2ab42097f4e589a8337f12))
- VirtIO network adapter: the driver waits for the device's answer to each control command. Without that an adapter on QEMU/KVM could come up receiving nothing at all (no address, no traffic until the next restart), about once in thirty restarts after heavy traffic. ([`20d1379131f`](https://github.com/nitroos-org/reactos/commit/20d1379131f358b377d95ccebe3acf9a3fc0f111))
- Loopback (127.0.0.1 and ::1): many local connections that send small pieces at once are no longer reset after about 20 seconds or left hanging; before, the loopback queue silently dropped their data when it was full.

#### Security

- Registry key permissions are enforced: the permissions stored on registry keys are checked on every open, create and delete. Hive roots, SAM and SECURITY carry their descriptors, inherited entries are not duplicated, and permissions set on a key propagate to its subkeys. An install made before runs a one-time transition at its first start and writes a report; see the upgrade notes. ([`ab0ea4b5329`](https://github.com/nitroos-org/reactos/commit/ab0ea4b5329c69daf4758484bb87f7e2f29d55c7), [`f3be622bc69`](https://github.com/nitroos-org/reactos/commit/f3be622bc694fefc1b3b4e539e0c9f04951eef40), [`0bf850238d7`](https://github.com/nitroos-org/reactos/commit/0bf850238d7386e3e934124af914c91aaeb896fb), [`22585320ad3`](https://github.com/nitroos-org/reactos/commit/22585320ad32551e9b8b2b21e86ee25f005b7ed2), [`9dd0a2c8ac9`](https://github.com/nitroos-org/reactos/commit/9dd0a2c8ac9cdb9e5f100f0442bf8dfc6f08e398), [`af3cb7c3f79`](https://github.com/nitroos-org/reactos/commit/af3cb7c3f799fac028f6d8aa5df50c70343fd9f4), [`7d343f320d1`](https://github.com/nitroos-org/reactos/commit/7d343f320d146d9673d0f0bff961bb94d295f684), [`536e4c09042`](https://github.com/nitroos-org/reactos/commit/536e4c09042e2bfbaad66dd5bda4f43bc55e17c7), [`bc4d0ba4387`](https://github.com/nitroos-org/reactos/commit/bc4d0ba4387abb6eb068719b64e3c89cd4fd6b11))
- The registry reads hive files more carefully: every cell a hive refers to is checked before use, large values of newer hives are read, written, freed and copied correctly, hive log files keep no data of earlier writes, the data of a freed cell is cleared, and a denied registry open no longer writes into freed memory. ([`d8ed08d161f`](https://github.com/nitroos-org/reactos/commit/d8ed08d161ffbfb41a3e93c45aed47d890efdbb1), [`1d90983e1d7`](https://github.com/nitroos-org/reactos/commit/1d90983e1d79c99c5c7d8b541471a3e5b890cd62), [`720a5e693b2`](https://github.com/nitroos-org/reactos/commit/720a5e693b2fe9157e80139414940cb7854b28af), [`d6527b571b7`](https://github.com/nitroos-org/reactos/commit/d6527b571b7faebe33259fd86cab1e5534517592))
- Registry calls: `NtRestoreKey` and `NtReplaceKey` (`RegRestoreKey`, `RegReplaceKey`) work, `RegSaveKey` keeps the symbolic link flag of a key, `RegSaveKeyEx` honours its format flags, links are followed in the case of the registry root, the registry captures a caller's class and name once, and `RegLoadAppKey` now fails with ERROR_CALL_NOT_IMPLEMENTED instead of reporting success. ([`5b3fe3a4ce4`](https://github.com/nitroos-org/reactos/commit/5b3fe3a4ce42a33e1fc498657fe8a6399e5c5e25), [`8c4c7338a70`](https://github.com/nitroos-org/reactos/commit/8c4c7338a70994bb05d9e258a5ee9600492e2ad3), [`9612c0d3a6a`](https://github.com/nitroos-org/reactos/commit/9612c0d3a6ac8399336fc9fda9eb87d70ccd11ba), [`0d02d375033`](https://github.com/nitroos-org/reactos/commit/0d02d375033b4a4f4e7fe5f830232faa57c3a228), [`c3e394b861f`](https://github.com/nitroos-org/reactos/commit/c3e394b861fa36cf15456619c237c4adf12cbd76))
- Passwords and logon: a blank account accepts only the empty password, and only at the console; `net user NAME PASSWORD` for an existing account now sets the password; account lockout is available (off by default, with an opt-in for the built-in Administrator on network logons); logon errors for account restrictions are reported; and the logon status no longer lets a caller list accounts. ([`823e70552db`](https://github.com/nitroos-org/reactos/commit/823e70552dbc557f5efef6c80545eb7bdf3f8ef7), [`eff5e5a5bcc`](https://github.com/nitroos-org/reactos/commit/eff5e5a5bcc8043fa94eeb0b0155e85ee7eadb89), [`372d260d25a`](https://github.com/nitroos-org/reactos/commit/372d260d25af78000a68ed50fa1023cdd630f834), [`ab5de512205`](https://github.com/nitroos-org/reactos/commit/ab5de5122059d6cb8de5f9280573f9766f64fa0a))
- Secrets stored by the system (LSA secrets) are kept as authenticated encrypted records under a per-install key, and the decision whether plain values are allowed is taken from the key file. ([`84ef7461746`](https://github.com/nitroos-org/reactos/commit/84ef7461746c4a14bace0e4d59515ad1702a6307), [`2fa1ec3580a`](https://github.com/nitroos-org/reactos/commit/2fa1ec3580a4de34652eeebbd85d451b0fc08643))
- Access checks follow the rules of the security model more closely: generic rights are no longer mapped inside stored ACE masks and a descriptor keeps only the rights of its type; an ACL walk stops at a malformed entry and the owner-rights and label scans fail closed; the default DACL of a logon token gives its logon SID read and execute access; and the access check services, audit alarm services and their 32-bit entry points check access. ([`cc076048694`](https://github.com/nitroos-org/reactos/commit/cc0760486942bb0890be15d78736e93899243306), [`682d99f60b7`](https://github.com/nitroos-org/reactos/commit/682d99f60b761bace055b4d348ecbd930e01a88c), [`c1819397017`](https://github.com/nitroos-org/reactos/commit/c181939701790c3fd70af28126b82ae0cabf1cf0), [`753add35cb0`](https://github.com/nitroos-org/reactos/commit/753add35cb0b14386280c94eb06223439f634384), [`8a50d6af246`](https://github.com/nitroos-org/reactos/commit/8a50d6af246f3782ee588958c231e3a5344b4c76), [`2e4567ace32`](https://github.com/nitroos-org/reactos/commit/2e4567ace321b610e18cdebdcc5873b808b8d020), [`7a900b2be12`](https://github.com/nitroos-org/reactos/commit/7a900b2be128f59434466bd22140b7aa69f9ae21))
- Account database and policy services, the LSA authentication port, logon buffers and system RPC pipes are access checked; logon rights apply to every logon type; the LSA survives clients that end while being served; a failed logon ends only its own logon session; and `LsaRegisterLogonProcess` and `LsaConnectUntrusted` refuse callers that lack the right to use them. ([`bc3b2da562f`](https://github.com/nitroos-org/reactos/commit/bc3b2da562f96a46f27d5a1fd3ed8ec9272b589a), [`9b66da28db0`](https://github.com/nitroos-org/reactos/commit/9b66da28db0fa74ba3d0344eef4e8ff6356641eb), [`1bfb7a57103`](https://github.com/nitroos-org/reactos/commit/1bfb7a571035c90d25ed1cc6aaa2bffc80493525), [`34cae6737bd`](https://github.com/nitroos-org/reactos/commit/34cae6737bdae1d9f189fbb44189e73b89f2edaa), [`5155561eee3`](https://github.com/nitroos-org/reactos/commit/5155561eee35d201dbdfd074b188f59fed60ce0b), [`b30a53f3625`](https://github.com/nitroos-org/reactos/commit/b30a53f3625ebd24721e560eae0dae0f51c786f7), [`2b261aa5ba9`](https://github.com/nitroos-org/reactos/commit/2b261aa5ba96cf7c4b9f1a7be18d470495971e5c), [`1eb7f1caacd`](https://github.com/nitroos-org/reactos/commit/1eb7f1caacd32f4ffc6fb8fba909a1137c42fc24))
- Service accounts and service tokens: services have their own identities (service SIDs and their tokens), the service controller checks access at handle open, hardens its control pipe and keeps a service's required privileges, service account names are validated, and a shared service process gets the SIDs of its image. Administrators can query the limited information of every service host process. ([`1d9f3d2ec29`](https://github.com/nitroos-org/reactos/commit/1d9f3d2ec290bea66497e35a5c63dc6d53d91921), [`0cc51e0b894`](https://github.com/nitroos-org/reactos/commit/0cc51e0b8942c3abcafa48620b02771da312b999), [`4eb69b1c571`](https://github.com/nitroos-org/reactos/commit/4eb69b1c57188a2d48a14a00a3409a6e5df82690), [`8477fa41ca0`](https://github.com/nitroos-org/reactos/commit/8477fa41ca00d470c4caef871ec15a28c80b952b), [`1ed1951e1a0`](https://github.com/nitroos-org/reactos/commit/1ed1951e1a083b97068fc7cd3132a522ee8af64b), [`b144baabb9b`](https://github.com/nitroos-org/reactos/commit/b144baabb9b06159613c141ff3236e09419b1ba1), [`1e369d7e31d`](https://github.com/nitroos-org/reactos/commit/1e369d7e31deb3cc389790cc14382e9cc0a11f39), [`8913af84019`](https://github.com/nitroos-org/reactos/commit/8913af840197531b859a85c2e8e5b7cd3ca3d966), [`2b261aa5ba9`](https://github.com/nitroos-org/reactos/commit/2b261aa5ba96cf7c4b9f1a7be18d470495971e5c))
- Integrity levels: objects created by a program below Medium are labelled with its level, a label above the creator's level is refused, opens, process creation and impersonation respect integrity labels, a process below Medium holds no privileges, and Low processes have what they need (known DLL mapping, object directories, RPC endpoint pipes, LocalLow, the null device, the interactive window station). A token made by a user-mode program cannot carry a label above its own level without `SeRelabelPrivilege`. ([`7607df5105c`](https://github.com/nitroos-org/reactos/commit/7607df5105c0f3d5e82ac1a94b8e68972f3cf809), [`f8ff10f6af4`](https://github.com/nitroos-org/reactos/commit/f8ff10f6af48ca4f8e21d2c96db098a5a9053c3d), [`3d52359b0fc`](https://github.com/nitroos-org/reactos/commit/3d52359b0fc6476b9646375be853564947d28667), [`572c446cb24`](https://github.com/nitroos-org/reactos/commit/572c446cb242740d003eaf908dcba763fcf00bb7), [`f9fcc450048`](https://github.com/nitroos-org/reactos/commit/f9fcc450048fd1535740235dc42eab6d75307f56), [`12889c5c95e`](https://github.com/nitroos-org/reactos/commit/12889c5c95eca2db318c691417ffab2f35a2dc7c))
- Tokens: restricted and filtered tokens follow the rules for registry opens, process token opens and traverse checks; duplicating a token with an enabled privilege is limited for callers below Medium; `NtAdjustGroupsToken` changes only the groups it names; `CreateProcessAsUser` takes a token handle without the duplicate right; the primary token of a started process cannot be replaced; and a program can only give a new object an owner its token may assign. ([`e317f378566`](https://github.com/nitroos-org/reactos/commit/e317f378566fbbbe245b305b25a7547c679b1828), [`e54c3ad5c26`](https://github.com/nitroos-org/reactos/commit/e54c3ad5c264996fc1e44c10a33180152225870b), [`2deb2c3f7c4`](https://github.com/nitroos-org/reactos/commit/2deb2c3f7c4b4afc87e920c510ae4a2cb2ee12f7), [`64921c60379`](https://github.com/nitroos-org/reactos/commit/64921c60379ed263d0bebedfb112f12cf0ab3683), [`7a9d15640aa`](https://github.com/nitroos-org/reactos/commit/7a9d15640aa8fbfa669a0bac58d6af6a878b436b), [`25568c91c0d`](https://github.com/nitroos-org/reactos/commit/25568c91c0d1987d6710e7f15e66ced2dcc576b4), [`c4460b2d6f3`](https://github.com/nitroos-org/reactos/commit/c4460b2d6f379ba4973ae7a523fdf7fcaeb81233))
- Security descriptors: `SetNamedSecurityInfo` and `SetSecurityInfo` propagate inheritable ACEs to existing children (handle-relative, never through a reparse point, hard-linked files skipped) and keep inherited entries when a DACL is set without a protection flag; installer-style all-zero ACL headers are treated as the empty ACL; private namespaces are keyed by their boundary descriptor and checked against the creator's token; and named objects made by a less trusted process are not trusted by first-party code. ([`864c5ca2fb8`](https://github.com/nitroos-org/reactos/commit/864c5ca2fb8069e71d99c883cbbddbf8e9783cfd), [`3f1e7e53499`](https://github.com/nitroos-org/reactos/commit/3f1e7e53499030e779b4f339f2776442fa12fa4a), [`7aac95c3d75`](https://github.com/nitroos-org/reactos/commit/7aac95c3d753690efde172ded87341c6246a6d9e), [`cc0cf56209b`](https://github.com/nitroos-org/reactos/commit/cc0cf56209b68d070473a493b2dcb832c3481d5a), [`06b0441693f`](https://github.com/nitroos-org/reactos/commit/06b0441693ff4e06b014b41630056ea77564dd62))
- Desktops, windows and input are separated: nothing typed on the logon desktops reaches a program on another desktop; a program on the default desktop can no longer read or draw over the logon, lock and prompt desktops; a screen device context names its desktop; the window station directories of every session give programs only traverse; a window's surface is not reachable from a lower integrity level; and the job object UI limits are enforced. ([`1d9febf0626`](https://github.com/nitroos-org/reactos/commit/1d9febf0626067f24def39c98f37c9917c1c21fa), [`0a64ae46190`](https://github.com/nitroos-org/reactos/commit/0a64ae46190fa5cbade483c65f374157b54ffb75), [`0c849b8934e`](https://github.com/nitroos-org/reactos/commit/0c849b8934ee611acf1abff655e5ddc506ca496a), [`1dd5dbb4ce4`](https://github.com/nitroos-org/reactos/commit/1dd5dbb4ce449ee3a41b0f831406d9d54bcf0481), [`930c67a421a`](https://github.com/nitroos-org/reactos/commit/930c67a421aef80c6b9d2a3966dbf70e10216fd9), [`c3f80f31fef`](https://github.com/nitroos-org/reactos/commit/c3f80f31fefd20504f1fd5cdf673fb4a4bfa8787), [`19360e7bc50`](https://github.com/nitroos-org/reactos/commit/19360e7bc504e678b5726cbad13e9296e45d4499), [`a1b6033d5f2`](https://github.com/nitroos-org/reactos/commit/a1b6033d5f2f893644be9153e4781aead1903e0c))
- System folders get protective descriptors: Program Files is created with its descriptor and what older setups installed there is repaired once, the Documents and Settings junction, the all-users Start Menu and Desktop, and the recycle bin folders; the boot loader files and saved boot sectors are writable by administrators and the system only; new installs are born with their descriptors; and a write through a disk handle into a mounted volume is refused. ([`753add35cb0`](https://github.com/nitroos-org/reactos/commit/753add35cb0b14386280c94eb06223439f634384), [`34fde401182`](https://github.com/nitroos-org/reactos/commit/34fde401182ecc31c7a5f8430234e311bd2c33cb), [`ec202bab452`](https://github.com/nitroos-org/reactos/commit/ec202bab4526e7b213fdac672c9cfcdca2266eec), [`52ea06a2856`](https://github.com/nitroos-org/reactos/commit/52ea06a2856042a977316dd63077bea8b02940d9), [`6395308851d`](https://github.com/nitroos-org/reactos/commit/6395308851d5708362cc024fe8f419821cef68ad))
- Other protections: mailslots get a security descriptor, the first instance of an RPC endpoint pipe is exclusive, open devices give Everyone read, write and execute only, the per-user recycle bin folder is created for its owner only, the debugger's memory copy refuses non-canonical and device addresses, `LoadLibraryEx` search flags search only the directories they name, and the loader makes the security cookie of every image that has a slot for one. ([`ad90891f982`](https://github.com/nitroos-org/reactos/commit/ad90891f982c612e311140e74549d15e504bc9ec), [`3c331c66efc`](https://github.com/nitroos-org/reactos/commit/3c331c66efccbc22f15055773f87ede62589c13f), [`3b2a9ebb3cf`](https://github.com/nitroos-org/reactos/commit/3b2a9ebb3cfface6e8d6e5ae51b18283b9c0e038), [`e9c538a88af`](https://github.com/nitroos-org/reactos/commit/e9c538a88af3ba8c53b73f01af9f04a945f8f304), [`e61e9180fa6`](https://github.com/nitroos-org/reactos/commit/e61e9180fa639820a139edf39836ab768ab2aa91))
- Users hold the privilege to increase a process working set; an upgraded system gets the new right at its first start, and rights an administrator removed stay removed. Setting the date or time without the system time privilege reports the right error. ([`895b77ac62c`](https://github.com/nitroos-org/reactos/commit/895b77ac62cea0b99dde7f5d366a07ebe9cf1235), [`6d13cc9ff3d`](https://github.com/nitroos-org/reactos/commit/6d13cc9ff3d7fc57e5f3a4065a1abe4adcb9e0cc))
- Cryptography: `bcrypt` has AES-CMAC, AES-GMAC, AES-CCM, chained AES-GCM calls and the SP800-108 counter KDF; random values for DHCP transaction ids, the credential manager key, `net user /random` passwords, the firewall's IPv6 flow key and kernel secrets come from the system random number generator; schannel has ALPN. ([`4db67737f8c`](https://github.com/nitroos-org/reactos/commit/4db67737f8c73855ad3748f9843261f4beb56554), [`cef49e8b4eb`](https://github.com/nitroos-org/reactos/commit/cef49e8b4ebb520d97ae0f1e14a1b47e940722f9), [`676350f0e4d`](https://github.com/nitroos-org/reactos/commit/676350f0e4d99dc4fafa5d39acbb7218f44ecd6a), [`85cb14bfa1b`](https://github.com/nitroos-org/reactos/commit/85cb14bfa1baa080ad3e6b1dddbc199804c7e698), [`ae53cdaef73`](https://github.com/nitroos-org/reactos/commit/ae53cdaef73d5ac176af1783a817d62c21e48453))
- TCP urgent (out-of-band) data: every urgent byte keeps its place in the stream, a blocking receive for urgent data waits for it, and a flood of urgent data no longer stops the system. Over IPv6 loopback, a connection in TIME-WAIT can be reopened and a full listen backlog refuses a connection, as over IPv4.
- Directory and file-name rules for SDDL and well-known SIDs: SDDL aliases resolve to the machine's accounts, an SDDL string for a NULL ACL and for a descriptor with an empty SID field is correct, `CreateWellKnownSid` types and the SDDL text of mandatory labels are fixed. ([`cd04c19e30d`](https://github.com/nitroos-org/reactos/commit/cd04c19e30d896eb6fae6eba3200dfc79785b0f7), [`cc0cf56209b`](https://github.com/nitroos-org/reactos/commit/cc0cf56209b68d070473a493b2dcb832c3481d5a), [`25568c91c0d`](https://github.com/nitroos-org/reactos/commit/25568c91c0d1987d6710e7f15e66ced2dcc576b4), [`ec202bab452`](https://github.com/nitroos-org/reactos/commit/ec202bab4526e7b213fdac672c9cfcdca2266eec))
- Automatic logon: Setup stores the password of an automatic logon as an LSA secret instead of a readable registry value. ([`7cde9c9e696`](https://github.com/nitroos-org/reactos/commit/7cde9c9e6964d6e923e5ae10700fc99add3bafd2))
- `GetTempFileName` returns a name with one number: when the first names it tried were taken it appended a number for every try and, after enough tries, wrote past the caller's buffer. ([`2cf3e403dc5`](https://github.com/nitroos-org/reactos/commit/2cf3e403dc5b69614227f2134506468e5d8b6559))
- System services act only on the handle a client really holds: a COM running-object or class registration can be revoked only by the client that made it (any client could revoke another's), the service control manager refuses a handle of another kind in every call, and the security authority no longer keeps a handle to an object it deleted. ([`618fa0f82ea`](https://github.com/nitroos-org/reactos/commit/618fa0f82ea8bce7292658dc1e5b8da547c8dcd7), [`5c54b52c07b`](https://github.com/nitroos-org/reactos/commit/5c54b52c07b0c627142487c3e20dd9b8d05890db))
- The exit of a thread cannot be entered a second time by code that it calls back: the kernel used a list of ports it had already freed and dropped a reference twice. ([`9fbaafef1aa`](https://github.com/nitroos-org/reactos/commit/9fbaafef1aa54af4604367a1154138f5828af253))
- The on-disk shader cache of the software renderer has one directory per trust level of the process (integrity level and administrator membership), checked before use, so a process cannot be handed cache entries written at a lower trust level; a medium-integrity process that carries the Administrators group gets no cache. ([`c43ce4dcda3`](https://github.com/nitroos-org/reactos/commit/c43ce4dcda3d24fbf0c63387143698975a7ed338))
- LSA: the name and SID lookup calls check that the handle is a policy handle that was granted the lookup right (they translated with any handle); `LsaRegisterLogonProcess` is refused when the calling identity lacks the trusted computing base privilege, whatever its process holds; `NotifyServiceStatusChange` on a service manager handle takes one pending registration and only the current structure version. ([`038373578a8`](https://github.com/nitroos-org/reactos/commit/038373578a8d474758c5081354805a5c9b1c4f3a))
- Regions: filling, painting, framing or inverting a region under a rotation or shear no longer copies the region's old rectangles into the smaller buffer of its transformed outline (a write past the end of a kernel buffer). ([`52b7359ede9`](https://github.com/nitroos-org/reactos/commit/52b7359ede9d53060a7ccad97066c8b34d1a0804))
- Regions no longer report rectangles that were never written: a new region starts empty (a rectangle list without a valid rectangle, and rounded rectangles with a tall and narrow corner ellipse, returned kernel pool contents as rectangles). ([`9de01b4c0b7`](https://github.com/nitroos-org/reactos/commit/9de01b4c0b71f93636dc1567fcab3c475b61c9e9))
- Virtual memory calls: a refused `NtProtectVirtualMemory` / `VirtualProtect` reported an old protection taken from uninitialised kernel stack memory, and `VirtualQuery` copied uninitialised padding bytes to the caller; both now return defined values. ([`b1948f19b4a`](https://github.com/nitroos-org/reactos/commit/b1948f19b4ab89ca061ee4659e449b27e3dfcc6b))
- A new token's security descriptor: an inherit-only mandatory label above the creator's level is refused as a label of the object itself is (`DuplicateTokenEx` with such a descriptor succeeded). ([`fc84d63dd6f`](https://github.com/nitroos-org/reactos/commit/fc84d63dd6feeed734e690dae3df08bcd06ac5e5))
- 64-bit: a program can no longer freeze the whole system by giving a thread an instruction pointer the processor cannot return to (it now gets an access violation it can handle); reading or writing a thread's context during a user-mode callback no longer returns or changes kernel stack contents.
- NTFS: a file whose extent list on the disk ends past the largest possible file offset is refused. Before, reading such a file from a damaged or crafted volume could make the system overwrite its own memory, and mounting such a volume could hang.
- NTFS: a damaged or crafted volume can no longer make the system ask for gigabytes of memory when it is mounted, or collect directory entries without end when a folder is listed.
- Disks and sticks formatted with ext2, ext3, ext4 or btrfs are no longer mounted by default: they show as unformatted. Their drivers could be stopped by a damaged or crafted disk as soon as it was attached. The drivers are still installed; see the upgrade notes for how to turn them on.
- NTFS: opening a file or folder on a damaged or crafted volume can no longer hang for ever (a directory index that points back at itself).
- 64-bit: a program can no longer stop the system by setting a kernel address as a thread's instruction pointer or stack pointer.
- NTFS: a damaged or deliberately malformed disk can no longer make the consistency check that runs when a volume is mounted read outside its buffers.

#### Graphics, text and languages

- Window surfaces on 64-bit: every top-level window draws into a surface of its own, and what a window uncovers is shown from the surfaces below without a repaint; a burst of scrolls is shown once per frame. Two window-management stops found in long stress runs are fixed (a child destroyed by another thread during `ScrollWindowEx`, and minimising a window that has lost its parent). ([`bb5d85b9cdd`](https://github.com/nitroos-org/reactos/commit/bb5d85b9cddbc9ad7e7334e6c08137010b3c8fd2), [`1dddf938c7b`](https://github.com/nitroos-org/reactos/commit/1dddf938c7b9d72b4daec2f07a18a2f46e51dfbd))
- Text drawing is faster: the font engine looks a character up once per face, no bidirectional pass for plain left-to-right text, ClearType text is blended four pixels at a time on 64-bit, the glyph bitmap cache keeps up to 4096 glyphs or 4 MB, a logical font remembers the face it was realised to, and caption text no longer creates a font for every caption. After a burst of windows the background work drops from about 1.5 s to 0.2 s. ([`2bff319ba9c`](https://github.com/nitroos-org/reactos/commit/2bff319ba9c0c68cd4ca3c3cd8e010668168bdf8), [`bb471be4a79`](https://github.com/nitroos-org/reactos/commit/bb471be4a798394404e70384403d30222ccbb248), [`9a11e548ad1`](https://github.com/nitroos-org/reactos/commit/9a11e548ad1c6cef4909156cf33d155ab328024f), [`e60de49f267`](https://github.com/nitroos-org/reactos/commit/e60de49f26798da4557c5c47ab5e1d480784dccc))
- Text shaping is safer and more accurate: two buffer overruns with right-to-left and surrogate text, kerning for runs without glyph indices, a lock around the font engine in DirectWrite, readable inactive title and taskbar text, glyph widths of `GetCharABCWidths`, and three stops when a font driver allocation fails. ([`1ac2761b98a`](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81), [`4652541e2ad`](https://github.com/nitroos-org/reactos/commit/4652541e2adfa1aec08246c9e17960daadc686a9), [`5f50f22211f`](https://github.com/nitroos-org/reactos/commit/5f50f22211f05893c835533a9755e82144584e6e))
- 872 locale names are known (it was 231): programs that ask for names such as en-001 or es-419, or for a name without data of its own, get a locale where they got an error. `IsValidLocale` no longer accepts the default-locale constants. ([`8df780e4dfc`](https://github.com/nitroos-org/reactos/commit/8df780e4dfc26175e4a56414093f5fe5ee0464c0), [`aee24e3d3cb`](https://github.com/nitroos-org/reactos/commit/aee24e3d3cb2421ccec0d8ab7c0018b26653eb95))
- String comparison and search: `FindNLSString` and `FindNLSStringEx` are implemented with locale-name and flag checks, and `CompareStringEx` checks the locale name more cheaply. `IsNLSDefinedString` works by code point and `LCIDToLocaleName` answers for the names tested. ([`0686f9bcc15`](https://github.com/nitroos-org/reactos/commit/0686f9bcc158fee9f8e287e67e8ab79d59af9eaf), [`9a71a8bb8a5`](https://github.com/nitroos-org/reactos/commit/9a71a8bb8a5bcb36963803959d3e4441df010b96), [`64921c60379`](https://github.com/nitroos-org/reactos/commit/64921c60379ed263d0bebedfb112f12cf0ab3683))
- Drawing and bitmaps: row and image sizes are computed in 64 bits and sizes that cannot be represented are refused, animated cursors and icon sizes are bounded and an animated cursor without frames no longer crashes, `GetDIBits` asks for a colour table only when the bitmap has one (`MaskBlt` in metafiles), a polygon that reaches far above the clip is filled quickly (a fill could take a second per call), and window regions and device contexts no longer leak. ([`9eeac062d57`](https://github.com/nitroos-org/reactos/commit/9eeac062d5742ebe3d46e67a941eba1efee89f4f), [`cd4e6353071`](https://github.com/nitroos-org/reactos/commit/cd4e6353071a614a3802c8de6c3c3956b21f9099), [`b2c213283cf`](https://github.com/nitroos-org/reactos/commit/b2c213283cf722594b81684355c632b03c154b44), [`40e8f02ae66`](https://github.com/nitroos-org/reactos/commit/40e8f02ae6636842f2535687477aac12b86bfd84), [`12cbfa28001`](https://github.com/nitroos-org/reactos/commit/12cbfa2800187b64d3a842d34a98ca8e0587bc16), [`4f460230ad2`](https://github.com/nitroos-org/reactos/commit/4f460230ad2420797e7c2c0e07e0a032fd171d3b), [`daae35d85b3`](https://github.com/nitroos-org/reactos/commit/daae35d85b3dc0e7b11cc4bb76b0c0d123333dbe))
- Display modes: `ChangeDisplaySettings` refuses a mode the display does not list (a 32-bit program asking for 8 or 16 bits gets the listed resolution at the display's depth), and Setup keeps the display's depth when an answer file asks for one that is not listed. `EnumDisplaySettings` no longer stops the system when two programs enumerate modes at once or the paged pool is short. ([`0f80e3c047b`](https://github.com/nitroos-org/reactos/commit/0f80e3c047ba0eceb23d8e7ba771285afa24db26), [`40e9f8f4221`](https://github.com/nitroos-org/reactos/commit/40e9f8f4221d8cb89c6980c7db1d8cd7cb00c0fa), [`6e59780e770`](https://github.com/nitroos-org/reactos/commit/6e59780e7702ff60b37a8663dfe3ffda42f41c76), [`281e6c8a545`](https://github.com/nitroos-org/reactos/commit/281e6c8a545dbac285341f2f4e5f21c2324b23f9))
- Drawing and window calls behave when memory is short: path and region calls fail cleanly when they cannot allocate, a sent message is not delivered when the receiver cannot copy its parameter, `RedrawWindow` frees its temporary region (region objects used to grow with every logoff), and a class device context belongs to one class object. ([`d3432193560`](https://github.com/nitroos-org/reactos/commit/d3432193560436a4100a5935246586922efa83d5), [`c51d2b5ac20`](https://github.com/nitroos-org/reactos/commit/c51d2b5ac20f9f7a2dec9cb8d887e29e56b1f959), [`396b11b68ce`](https://github.com/nitroos-org/reactos/commit/396b11b68cee72a00808cafb7b331bc6ad0efc95), [`296fc32891f`](https://github.com/nitroos-org/reactos/commit/296fc32891f0651cdafc430266388adc20012d29))
- Wide-pen arcs, `LPtoDP`, `Polyline`, `StrokePath` and `PathToRegion` give the results expected for far or single-point coordinates; `SetSysColors` works with window station access; `SetSystemCursor` of an existing system cursor takes the cursor's data; `SendInput` counts as the last input for `GetLastInputInfo`; and the wallpaper file is opened with the caller's access. ([`c1791bcff75`](https://github.com/nitroos-org/reactos/commit/c1791bcff7590d97f6517e76638ce18c2ae5c69b), [`bd9508cb92c`](https://github.com/nitroos-org/reactos/commit/bd9508cb92c72ecae58b6c758f20d8698bee57b8), [`4652541e2ad`](https://github.com/nitroos-org/reactos/commit/4652541e2adfa1aec08246c9e17960daadc686a9), [`3c331c66efc`](https://github.com/nitroos-org/reactos/commit/3c331c66efccbc22f15055773f87ede62589c13f), [`3ace13c038f`](https://github.com/nitroos-org/reactos/commit/3ace13c038f32b1acbe040edd3bd1b3d6564c8db), [`cd4e6353071`](https://github.com/nitroos-org/reactos/commit/cd4e6353071a614a3802c8de6c3c3956b21f9099))
- Direct2D text is faster on the software renderer: cached glyph runs live in one atlas texture per render target and consecutive runs of one colour are drawn in one call (a frame of 1,000 `DrawText` calls takes 35 to 45 % less time; a process that draws that much text commits about half the memory), and Direct2D compiles its shaders once per process (every further render target is created about 20 ms sooner). ([`8179006e3a9`](https://github.com/nitroos-org/reactos/commit/8179006e3a91dc13b937e85da436fc76d465a114))
- `ExtCreateRegion` builds a region from its rectangle list in one pass (it united every rectangle with the whole region so far: a list of 100,000 rectangles took about a minute, now milliseconds), and reads the list once. ([`9de01b4c0b7`](https://github.com/nitroos-org/reactos/commit/9de01b4c0b71f93636dc1567fcab3c475b61c9e9))
- Filling, painting, framing and inverting a region under a rotation or a shear (advanced graphics mode) draws the whole region where it belongs: only half of the corner points were transformed. ([`60fa4800af9`](https://github.com/nitroos-org/reactos/commit/60fa4800af903cf38b53ce2ddbcc806099f79020))

#### Storage and file systems

- Files flushed with `FlushFileBuffers` survive a power cut: NTFS writes changed file records to their place on disk before a flush returns, knows the record on disk without reading it back, sets allocation bits first and clears them last, and sends no device flush when nothing was written since the last one (1000 flushes of a clean file: 74 ms to 1 ms). Ext2 flushes the volume's metadata, and the caching page of ATA drives can be set. See the upgrade notes for the cost to programs that flush after every small write. ([`1fc37f715f6`](https://github.com/nitroos-org/reactos/commit/1fc37f715f6d2e92c332697ae1045ccefee38a22), [`eff882e9a76`](https://github.com/nitroos-org/reactos/commit/eff882e9a760b1def5d5bc63dcadb3a7242e35c8), [`e888522d3c8`](https://github.com/nitroos-org/reactos/commit/e888522d3c86aa8dab4f48c97dfd7db67f6cdf8c), [`61eaa59c6be`](https://github.com/nitroos-org/reactos/commit/61eaa59c6be096f28e2bd6ff4f66cb852cdd7c58), [`4652541e2ad`](https://github.com/nitroos-org/reactos/commit/4652541e2adfa1aec08246c9e17960daadc686a9), [`85cb14bfa1b`](https://github.com/nitroos-org/reactos/commit/85cb14bfa1baa080ad3e6b1dddbc199804c7e698))
- NTFS volumes that a power cut, or another system's session after one, left with mismatched or leftover folder entries are repaired automatically at the next start (or by `chkdsk /F`) instead of staying read-only. A file that showed up twice in a folder is listed once again. Files that cannot go back to their folder are kept in `\found.NNN`, readable only by administrators.
- NTFS: a volume that NitroOS has not closed cleanly itself (one never used with NitroOS before, or one whose log another system has reset since) is checked before it becomes available: about 3 seconds per 100,000 files, once. A volume NitroOS closed cleanly is not checked, also after an ordinary Linux (ntfs-3g) session in between.
- FAT short names for long names that share a prefix stay within 8.3 (creating about the 208th such file used to hang a FAT volume). ([`bf7b82ad792`](https://github.com/nitroos-org/reactos/commit/bf7b82ad792b2217f4ac376e301a3daef2418beb))
- NTFS: a flush racing a size change or delete no longer lists an old size, a failed journal commit is retried a bounded number of times before NTFS stops writing, the NTFS boot code also goes to the backup boot sector, and files inherit entries marked as inherited. ([`d3d1f750160`](https://github.com/nitroos-org/reactos/commit/d3d1f7501608b1659d0fc40be155068c28bf61fe), [`f70ac5cc22b`](https://github.com/nitroos-org/reactos/commit/f70ac5cc22b33d0f473011e8c36d2f1c8228ec53), [`03483f52194`](https://github.com/nitroos-org/reactos/commit/03483f52194d0d04025888efb1a9f475867240d1), [`bf7b82ad792`](https://github.com/nitroos-org/reactos/commit/bf7b82ad792b2217f4ac376e301a3daef2418beb))
- FAT after hard power-offs: the paging file's chain is written before its size, the dirty bit is right after chkdsk cleared it, the volume is verified after a modifying volume handle; mounting a FAT volume writes nothing to it; pages zeroed past a new end of file are left clean; and fastfat frees the sections of deleted files. ([`39b9fa21924`](https://github.com/nitroos-org/reactos/commit/39b9fa2192417d1a799d048e45cc669988b366a0), [`f9fcc450048`](https://github.com/nitroos-org/reactos/commit/f9fcc450048fd1535740235dc42eab6d75307f56), [`2bd3ae3da60`](https://github.com/nitroos-org/reactos/commit/2bd3ae3da60f9e2dba2897391499c9a31c180fbd), [`e8d800972a0`](https://github.com/nitroos-org/reactos/commit/e8d800972a067413fa00c6a6f060caf647dcd989))
- NTFS change notifications cover basic information changes and removed watched directories; a named stream can be renamed; names that end in more than one backslash are refused; mount point and link targets are joined with one backslash; `FileDispositionInfoEx`, `FileNormalizedNameInformation` and the other `GetFileInformationByHandleEx` classes work; `CopyFile2` can copy a symbolic link; `ReplaceFile` renames and keeps attributes and the security descriptor; and a file with a mapped data view is checked before it is deleted. ([`3fe8b116404`](https://github.com/nitroos-org/reactos/commit/3fe8b1164044c5fa31291472e895e5735a795f0c), [`1f25927cf91`](https://github.com/nitroos-org/reactos/commit/1f25927cf9141f16c499361ab368b3d4b09e8030), [`1688e5e94d8`](https://github.com/nitroos-org/reactos/commit/1688e5e94d88931877989fd7b008a657b358ed9d), [`242818cc93d`](https://github.com/nitroos-org/reactos/commit/242818cc93d1170b8c475ebba2772e71c4e1b020), [`cd066725b48`](https://github.com/nitroos-org/reactos/commit/cd066725b48d7dcfbd4e3e360be98107a8d9eb60), [`2f4fb5898e2`](https://github.com/nitroos-org/reactos/commit/2f4fb5898e2043ff2a15656c443eb790d26af0cd), [`76e0919e270`](https://github.com/nitroos-org/reactos/commit/76e0919e2700572ae3f01d5271f09317b5489cbb), [`1ac2761b98a`](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81), [`7df1c001acb`](https://github.com/nitroos-org/reactos/commit/7df1c001acb2907baf9d8f3cc3e9be1f73c7743d))
- Byte-range locks are enforced per handle, with zero-length locks, spanned locks and locks that wait ended when the handle closes; FAT enforces them too; a shared lock inside the owner's exclusive lock and a wrapping range follow the rules; a read stopped by a lock beyond the end of an NTFS file is handled. ([`f4a4e8a76a8`](https://github.com/nitroos-org/reactos/commit/f4a4e8a76a86ab6e997f35550922d9c53eed17e2), [`62a75c3531e`](https://github.com/nitroos-org/reactos/commit/62a75c3531e9d3c2173bfad2d2c9b03143c3da63), [`b083f139a51`](https://github.com/nitroos-org/reactos/commit/b083f139a51801d4b32f09ba7325488b859ef91d), [`1ac2761b98a`](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81))
- Disks and volumes: `diskpart` lists volumes in a fixed order (optical drives first), leaves at the end of its input, finds free space by offset and never writes an overlapping partition table, supports `online volume` and `offline volume`, and has options, error levels and argument checks; a GPT disk takes part in the drive letter order; `mountvol` works; folder mount points are recorded and listed after a restart; the disk request timeout is 60 seconds; and `GetDriveType` answers for subst drives. ([`096d47c0e70`](https://github.com/nitroos-org/reactos/commit/096d47c0e70130b6dcdc77d5cc462f05df0d9303), [`da2878bb921`](https://github.com/nitroos-org/reactos/commit/da2878bb9212ab32cece7669da511bba059b53b0), [`6841e90efb5`](https://github.com/nitroos-org/reactos/commit/6841e90efb59ff2766ba0a9b7a7f8af02d8b24ec), [`0e22227e04f`](https://github.com/nitroos-org/reactos/commit/0e22227e04f89ba244f0fb4aba2ff094c8feb893), [`7934f88220d`](https://github.com/nitroos-org/reactos/commit/7934f88220d28bbe04808ded270416a831e646e7), [`873f491a4db`](https://github.com/nitroos-org/reactos/commit/873f491a4dba2967235bd4c8d7a4588cdf2d575b), [`7a5726379eb`](https://github.com/nitroos-org/reactos/commit/7a5726379eb6df5de6cc0042f4264ebb7906e0a1), [`f7686e7c723`](https://github.com/nitroos-org/reactos/commit/f7686e7c723e2dc4a0ace09821c0b3c2390c7c71), [`9d0edbcbc21`](https://github.com/nitroos-org/reactos/commit/9d0edbcbc2186d53db57b98bed386e74ca124bb2), [`1fc1a67fafd`](https://github.com/nitroos-org/reactos/commit/1fc1a67fafddbee14f47b6235f5668854056092e), [`75f0c38b5f5`](https://github.com/nitroos-org/reactos/commit/75f0c38b5f55e9a28abf50893414f754ccf27523), [`2ea14de019e`](https://github.com/nitroos-org/reactos/commit/2ea14de019e1c98d509095c06618a098e16a8af3))
- Cache and memory-mapped files: a purge drops every page it can and unmaps a cached view (no stale reads after non-cached writes), data files are written at shutdown before the paging files close, a purge or flush does not wait for a page its own thread is writing, the image section check sees unflushed data views, and views left lazily unmapped are released at shutdown. ([`e9583f4f314`](https://github.com/nitroos-org/reactos/commit/e9583f4f3141bd921a480b6489106d2cfb6e9555), [`393d00132b8`](https://github.com/nitroos-org/reactos/commit/393d00132b8b62fcd35c21e7629cdcd2fddca8b3), [`741b42e90b6`](https://github.com/nitroos-org/reactos/commit/741b42e90b61c8d89fe4559d02df84a67119d430), [`03483f52194`](https://github.com/nitroos-org/reactos/commit/03483f52194d0d04025888efb1a9f475867240d1), [`bc919e87f4f`](https://github.com/nitroos-org/reactos/commit/bc919e87f4f6e4d02db9194208576789958a94ed), [`7a900b2be12`](https://github.com/nitroos-org/reactos/commit/7a900b2be128f59434466bd22140b7aa69f9ae21))
- `storport`: a request held back while the adapter was busy is issued once and to its own unit (with several units on one adapter it could go to another unit). ([`efe26fe580d`](https://github.com/nitroos-org/reactos/commit/efe26fe580d6040f2f8722848308a2f0e33ded62))
- UDF-bridge discs (most data DVDs) mount on the 64-bit system: before, any access to a drive with such a disc waited for ever. A directory watch on a btrfs volume no longer stops the system when memory is short. ([`faa9e972c5a`](https://github.com/nitroos-org/reactos/commit/faa9e972c5aab0b97f682ed1d0d0aa576471f515), [`f3bd66bd26a`](https://github.com/nitroos-org/reactos/commit/f3bd66bd26ab59966955c0902ed83198f8f5eba8))
- UDF: volumes with UDF only (no ISO 9660 bridge; made with mkudffs in revisions 1.02, 1.50 and 2.01) mount and read; a file opened by name shows its size before the directory was listed; a mount that fails part-way fails cleanly (it could leave the volume half mounted and the next open waiting for ever). ([`d99a29f3f6c`](https://github.com/nitroos-org/reactos/commit/d99a29f3f6c4d9017dcfbfaa73481fb137919d64))
- NTFS and other systems: after a power cut, a volume that another system (Linux with ntfs-3g, Windows) then writes to is no longer overwritten by NitroOS replaying its journal at the next start. The driver marks the log in use while a transaction may still need a replay; another system then resets the log or stays read-only, and NitroOS replays only while its mark is there. ([`fe650d378c6`](https://github.com/nitroos-org/reactos/commit/fe650d378c660ea05bdcebd18edbec64225049c7))
- Data written through the cache reaches the disk within about 5 seconds: the lazy writer now writes everything that has been dirty for 5 s at its next scan (before, a few hundred small files written together drained an eighth per second, and a power cut 10 to 30 s later could leave files at their size but filled with zeros). One slow volume (a USB stick with a backlog) no longer holds up a lock, a dismount or the writing of other volumes' data for as long as it takes to drain: a lazy-writer call writes a share per volume. ([`a2a163e6bb9`](https://github.com/nitroos-org/reactos/commit/a2a163e6bb9dcffc2670441613780a5ffbdd1814), [`8b1cc9991c6`](https://github.com/nitroos-org/reactos/commit/8b1cc9991c694b9b62a9049920119e862b331229))
- NTFS system volumes: after a power cut the boot loader reads the committed file-system journal in both of its formats. Since 2026.11-2 it read only the older one, and a cut at the wrong moment while files were being added to `System32` could leave the system unable to start ("Could not load hal.dll"). ([`45b7466d60b`](https://github.com/nitroos-org/reactos/commit/45b7466d60bac47a9101d423391c918f78aab0b9))
- An NTFS system volume whose root directory holds tens of thousands of entries still starts: the root keeps the index data the boot sector reads in its own file record (past about 30,000 names directly in `C:\` the volume no longer booted: "File system error"). ([`56f4365c61f`](https://github.com/nitroos-org/reactos/commit/56f4365c61f7b4057c979a618538d0bdcf0ad3f0))
- NTFS: a directory listing no longer stops at an index block that holds no entries. Such blocks can be left by another system or after a power cut; files behind one could be opened by name but did not appear in Explorer, `dir` or any program that lists a directory. ([`dfc8f0d68f5`](https://github.com/nitroos-org/reactos/commit/dfc8f0d68f5617ca45a12658c33adb443c52e8b6))
- NTFS: deleting files and directories works in a directory whose index holds blocks with no entries (after another system wrote to the volume); an empty-looking directory that still has names is no longer reported as removed.
- NTFS: a file deleted while one of its named streams is being closed or created at the same moment is really deleted (before, DeleteFile could report success and the file stayed).
- NTFS: a file whose short-name entry is missing from the directory index can be deleted; an index block that cannot be read is reported as an error instead of silently ending the listing, and such a directory is never treated as empty.
- NTFS: deleting or renaming a file removes only that file's own directory entry. On a volume damaged by a power cut or written by another system, another file that carried the same short name could silently disappear from its directory.
- NTFS: listing a very large directory (60,000 names and more) holds a bounded amount of memory. Before, such a listing could fail with 'insufficient resources' or show nothing on a machine with 1 GB of memory or on a 32-bit system.
- UDF (CD, DVD, Blu-ray and their images): discs whose files are recorded in long chains of allocation extents (fragmented rewritable discs) no longer stop the system when a file is opened, and a disc with damaged structures is refused or read around instead of crashing. Memory is no longer lost each time such a file is opened.
- UDF: a DVD or Blu-ray disc is read to its real end (on some discs only the first part was reachable and large files failed), and files recorded with extended allocation descriptors are read correctly.
- UDF: files whose extent lists continue in allocation-extent areas of up to 64 KiB are read again (a limit added with the hardening had cut them off), and the free-space bitmap of a damaged disc is read only over the medium.
- UDF on the 32-bit system: locking a mounted disc (as formatting, checking or ejecting tools do) no longer stops the system.
- Partitions: a read, write, verify or trim through a partition can no longer reach past the partition's end. Before, a FAT or NTFS volume whose boot sector claimed more sectors than its partition has (a partition shrunk without its file system, or a damaged boot sector) could read and overwrite the next partition on the same disk; such transfers now fail.
- NTFS: a volume whose boot sector is larger than its partition mounts read-only with a notice (its files inside the partition can still be copied off); a file whose security entry on the disk is damaged gets an administrators-only descriptor instead of the driver reading past the entry; damaged journal locations, attribute tables and record headers are refused instead of trusted.
- NTFS system volumes: changes to the root directory are written to the disk in an order that keeps every name findable at each step, so a power cut while files are created or removed directly in `C:\` can no longer leave a volume whose boot sector does not find the loader ("FreeLdr not found"). Other directories are written as before. ([`0838630e2fb`](https://github.com/nitroos-org/reactos/commit/0838630e2fbbf80d27ac1bde227ad7b770060486))
- Disks with an MBR: a chain of extended boot records that loops or runs on without end no longer hangs the system or the boot loader; logical drives of unusual but valid layouts are kept as before.
- NTFS: deleting a file or a directory while one of its named streams is open is refused with a sharing violation when a stream handle does not share delete, otherwise accepted and carried out when the last stream handle closes. A DeleteFile that reported success no longer leaves the file behind when a stream is being closed at the same moment.
- NTFS: a small file written through the cache and closed keeps its content across a power cut once its size is on the disk (before, such a file could come back at its size but filled with zeros).
- NTFS: a directory whose growth was only partly written before a power cut is no longer extended over clusters it already uses (the damage is reported and the volume marked instead of being made worse).
- NTFS: listing a very large directory (tens of thousands of long names) no longer stalls every other write on the volume for seconds at a time; before, files written meanwhile could stay unwritten for a minute and be lost in a power cut.

#### 32-bit programs on 64-bit

- 32-bit programs: the environment of a 32-bit process is built the way a 64-bit process's is, 32-bit programs get their known DLLs from SysWOW64, system DLLs are named by the System32 directory, 32-bit programs can query the process and thread information classes the 64-bit kernel has, firmware table queries and debug prints of 32-bit programs work, 32-bit debuggee state is available to 64-bit debuggers, and the thunks of the access check services are in. ([`f70ac5cc22b`](https://github.com/nitroos-org/reactos/commit/f70ac5cc22b33d0f473011e8c36d2f1c8228ec53), [`3c331c66efc`](https://github.com/nitroos-org/reactos/commit/3c331c66efccbc22f15055773f87ede62589c13f), [`01781808bf8`](https://github.com/nitroos-org/reactos/commit/01781808bf89f694124931260164f187195d4198), [`bf7b82ad792`](https://github.com/nitroos-org/reactos/commit/bf7b82ad792b2217f4ac376e301a3daef2418beb), [`e6be1a92b89`](https://github.com/nitroos-org/reactos/commit/e6be1a92b898b593e8e2a1e6bd892bfeeeb921e4), [`c1791bcff75`](https://github.com/nitroos-org/reactos/commit/c1791bcff7590d97f6517e76638ce18c2ae5c69b), [`bf9f278e732`](https://github.com/nitroos-org/reactos/commit/bf9f278e73266fb049868f389022e6f7fa8e7b31), [`c1819397017`](https://github.com/nitroos-org/reactos/commit/c181939701790c3fd70af28126b82ae0cabf1cf0))
- A 32-bit program sees the 32-bit registry view and a native 64-bit caller of the registry system calls the 64-bit view; the 32-bit COM servers are registered when the 32-bit side is added after the installation; and a 32-bit .NET program no longer ends with a fatal error when the runtime resumes a thread. ([`c39e9a8c6ce`](https://github.com/nitroos-org/reactos/commit/c39e9a8c6ce400da68b4fa7cf6bf89cfdd23a320), [`1fa9cd16b53`](https://github.com/nitroos-org/reactos/commit/1fa9cd16b535bb151f777d5bee32d12f7ba100b7), [`aba1e56613d`](https://github.com/nitroos-org/reactos/commit/aba1e56613db9e92f487520a248ee9880e04e8ce))
- `GetThreadContext` and `SetThreadContext` of a 32-bit thread that is inside a system call work every time (a suspended thread often answered with a retry error, which debuggers and runtimes that suspend their threads had to repeat), and a context written to a thread that is just raising an exception is no longer lost. ([`e002a5c0b99`](https://github.com/nitroos-org/reactos/commit/e002a5c0b990691589673ee68b695e134db846b6))
- Debuggers: at the second chance of a breakpoint the exception address and the program counter are those of the breakpoint instruction, for 64-bit programs and for 32-bit programs on 64-bit (the address was moved back twice). ([`56ed7c3f47a`](https://github.com/nitroos-org/reactos/commit/56ed7c3f47ad70f308e7e2b9e61c1bfc5c00965e))
- Debugging 32-bit programs on 64-bit: a single step across a system call is no longer lost (the step arrived as a breakpoint inside the 64-bit layer), and reading the context of a thread while its exception is being delivered works (the read failed with a retry error most of the time, which sampling profilers saw). ([`b93fe43c050`](https://github.com/nitroos-org/reactos/commit/b93fe43c0505ba29f2370fa7949176932bb430fe))
- 32-bit programs can map a file view at any 64 KB boundary they ask for (`MapViewOfFileEx` with a base that was a multiple of 64 KB but not of 128 KB failed with error 87). ([`dbcc84d58fa`](https://github.com/nitroos-org/reactos/commit/dbcc84d58fa0e1972ca72fb62448451acea9ea29))
- 64-bit: mapping a section with AT_ROUND_TO_PAGE from a program is refused (32-bit programs included).

#### Tools for developers

- A kernel debugging kit: a second kernel with the Windows KD protocol, its `kdcom.dll` and a boot entry that is never the default; Setup adds the entry when it updates `freeldr.ini`; there is no wait for an absent debugger; the KD protocol builds with GCC; debugger break-in, child inheritance, fast fail and overlapping debug events work (threads no longer stay suspended); and `dbghelp` exports the inline frame functions and `StackWalkEx`. ([`540464aac2e`](https://github.com/nitroos-org/reactos/commit/540464aac2e0f98fba544cb52e893dfa03a8d023), [`9e1fe9ec2a5`](https://github.com/nitroos-org/reactos/commit/9e1fe9ec2a5d30823a18124ea9731c52e2cac32d), [`bf9f278e732`](https://github.com/nitroos-org/reactos/commit/bf9f278e73266fb049868f389022e6f7fa8e7b31), [`b06e1685f49`](https://github.com/nitroos-org/reactos/commit/b06e1685f493b6531efcdabdacb60ab49bf48bbc), [`2410e638822`](https://github.com/nitroos-org/reactos/commit/2410e6388222a77d6a4b07199e53d114b409b977), [`d79754ed292`](https://github.com/nitroos-org/reactos/commit/d79754ed29266466ee5d95b1cc64bc84163b5fd6), [`9fdf9b1fb40`](https://github.com/nitroos-org/reactos/commit/9fdf9b1fb40b170b8ebfdf03b088ebc31c63add3))
- `nitrodiag` runs a program with a compatibility log (a tool, a Shift right-click entry, a Start menu entry and a PowerShell wrapper). ([`8e9561ed388`](https://github.com/nitroos-org/reactos/commit/8e9561ed38857edfc7c07710f52e4a89631f7bb9))
- Source builds: an opt-in option writes PDB public symbols and CodeView records (off by default; the PDB files carry no build host paths), a symbols package covers the 32-bit files and keyboard layouts, and every build is reproducible (no build time in any image). ([`665c4dcea3e`](https://github.com/nitroos-org/reactos/commit/665c4dcea3e29b9baf07ae28a6ac45e2d6cccb7f), [`d6595783547`](https://github.com/nitroos-org/reactos/commit/d6595783547d8b2a20156b6f1732769fb6866dce), [`d87874f50c9`](https://github.com/nitroos-org/reactos/commit/d87874f50c9cb16aa3d4b6bc6a57c21e8a1629fc), [`2a54efc5e0a`](https://github.com/nitroos-org/reactos/commit/2a54efc5e0ac703928780b697ee274b7ccbc8846))
- New exports and calls for programs and tools: `QISearch`, `RtlCheckPortableOperatingSystem` and `RtlSetPortableOperatingSystem`, `EnumerateTraceGuidsEx`, `NotifyServiceStatusChange`, `RtlCreateUserStack` and `RtlFreeUserStack`, `NtQueryDirectoryFileEx`, `GetModuleHandleEx` by address without the loader lock, `SetPrivateObjectSecurityEx`, multimedia class scheduler tasks, and per-process GDI and USER handle quotas. ([`7b31c2228f4`](https://github.com/nitroos-org/reactos/commit/7b31c2228f4347b4c083460c412fd919a91071fb), [`4e0a8cb6dd2`](https://github.com/nitroos-org/reactos/commit/4e0a8cb6dd2daa707dc04fced4652f5b9ac59685), [`b597e102e71`](https://github.com/nitroos-org/reactos/commit/b597e102e71099bb3c564a9b7013ea67a261c6b5), [`40482ead211`](https://github.com/nitroos-org/reactos/commit/40482ead211d55c5ab187baded287962e7bc0db7), [`09172c1c51f`](https://github.com/nitroos-org/reactos/commit/09172c1c51f8d3588c800bda928674795681f688), [`cd04c19e30d`](https://github.com/nitroos-org/reactos/commit/cd04c19e30d896eb6fae6eba3200dfc79785b0f7), [`7a9d15640aa`](https://github.com/nitroos-org/reactos/commit/7a9d15640aa8fbfa669a0bac58d6af6a878b436b), [`820526deacd`](https://github.com/nitroos-org/reactos/commit/820526deacd00371f97379144d16985944c8b80b))
- A checked-build diagnostic names the exception a dialog procedure raised; `robocopy` prints the right destination line. ([`474c9077ec0`](https://github.com/nitroos-org/reactos/commit/474c9077ec00026d8e75c7f6d7b91031d9e6101c), [`a8ed67af743`](https://github.com/nitroos-org/reactos/commit/a8ed67af7430070faf295f0adb1ca38f474df255))
- Debug kernels read the symbols of a driver image when it is loaded, so a stop inside a driver that was just loaded shows names. ([`6c144a975ee`](https://github.com/nitroos-org/reactos/commit/6c144a975eed88438e73a9af3436a575d5564aff))

#### Stability and performance

- A terminated process keeps its terminate code (a killed process used to report exit code 0), process and thread ids are reused first in first out, and a process never starts before its parent. ([`f4f64076a8d`](https://github.com/nitroos-org/reactos/commit/f4f64076a8d02b1a865a69bd572a8d5f9c1fe811), [`4e133f45a5f`](https://github.com/nitroos-org/reactos/commit/4e133f45a5fa7e855765e45f0f63d38a45a3813b), [`78a7708e667`](https://github.com/nitroos-org/reactos/commit/78a7708e6674ea6fe6bc3b4d933255dc60af6db6))
- Memory: the zero page thread keeps a bounded number of zeroed pages ready, so in a virtual machine NitroOS no longer writes all of its memory once after every boot: programs started in the first half minute are no longer slowed by it and the guest's memory stays untouched on the host until used. A 4 GB virtual machine holds about 0.6 GB of host memory after boot instead of all 4 GB (8 GB: 0.9 GB); the unattended install is about 8 % faster. ([`1bd013572c7`](https://github.com/nitroos-org/reactos/commit/1bd013572c7a65963ef55b620db37c1ca9324177))
- The memory balancer no longer waits for a busy address space or working set, which could leave the whole system standing still for minutes under memory pressure; the registry's delayed close timers wait their five seconds (they fired at once, thousands of times a second); and the heap finds large free blocks by size class (with 20,000 holes one allocation took 0.5 to 16 ms). ([`94b7967ec15`](https://github.com/nitroos-org/reactos/commit/94b7967ec15eddb1c3081f5159416a6e9e71ef63), [`b290218fb25`](https://github.com/nitroos-org/reactos/commit/b290218fb25219186f7d22f2f29d1f677a75c132), [`4c4ef4878f8`](https://github.com/nitroos-org/reactos/commit/4c4ef4878f87b79a9a8b331ad1fd4b76b6e8ab3e))
- Performance and counters: per-processor zero and copy windows for demand-zero faults, critical sections are freed before a waiter is woken (no lock convoys), `PageFaultCount` is real (it was always 0), and the user stack of a thread made by `RtlCreateUserThread` on x86 ends cleanly. ([`deed84caa34`](https://github.com/nitroos-org/reactos/commit/deed84caa3412cb18c30c7faa2d1d3401188b707), [`49c290ef63c`](https://github.com/nitroos-org/reactos/commit/49c290ef63c72680690f0404f23011548af7c246), [`45b8ca2b6a3`](https://github.com/nitroos-org/reactos/commit/45b8ca2b6a3052a5f8f70221b773d4e0664c59ee), [`1ac2761b98a`](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81))
- Stops fixed in win32k: windows, queues, hooks and messages held across callbacks to user mode are kept alive, a freed window is removed as owner, active, focus and capture window, child windows nest at most 50 levels deep, `SetParent` refuses a parent that became a descendant, the keyboard layout walk keeps the IME window, desktop lookups and the desktop name list are taken under the USER lock, and the input devices are freed at shutdown only after their reads completed. ([`1eaf58fd392`](https://github.com/nitroos-org/reactos/commit/1eaf58fd39265aa11ef5be24b6b9be4f62505a0f), [`7d3517483d9`](https://github.com/nitroos-org/reactos/commit/7d3517483d9397a1d33ffa3e928200b4dd74f730), [`16f5c088aec`](https://github.com/nitroos-org/reactos/commit/16f5c088aec743729bf7777cf032db057018da56), [`2e4567ace32`](https://github.com/nitroos-org/reactos/commit/2e4567ace321b610e18cdebdcc5873b808b8d020), [`69227f28125`](https://github.com/nitroos-org/reactos/commit/69227f2812523e0694fd76710a583a494ce794ef), [`c5f7e7383b6`](https://github.com/nitroos-org/reactos/commit/c5f7e7383b633030339e31ec8addf92e3c6f8bde), [`572c446cb24`](https://github.com/nitroos-org/reactos/commit/572c446cb242740d003eaf908dcba763fcf00bb7), [`e6833b57675`](https://github.com/nitroos-org/reactos/commit/e6833b57675836890d20e6cee51472d87518880a), [`a35df67857e`](https://github.com/nitroos-org/reactos/commit/a35df67857e402aa06c9262bdf2ad968022048b9))
- Stops fixed under memory pressure: a new registry bin without memory for its dirty vector, the default IME window without its data, a process without its GDI attribute pools, and a failed allocation in the cache manager. ([`e049b745eef`](https://github.com/nitroos-org/reactos/commit/e049b745eef827550ad3deba79f53cbca06d8f5f), [`bc919e87f4f`](https://github.com/nitroos-org/reactos/commit/bc919e87f4f6e4d02db9194208576789958a94ed), [`1ac2761b98a`](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81))
- Stops fixed in drivers and the kernel: shared interrupt vectors, an amd64 interrupt ended before lowering the IRQL, an early mapping unmapped on amd64, a 64-bit memory BAR above 4 GB reaching a legacy SCSI miniport, the SCSI port restoring a request's transfer length after BUSY, scsiport map registers, `storport` SRB extensions, an NDIS request its device does not serve, the TSC calibration, and the debugger thaw. ([`8a6bdd4c368`](https://github.com/nitroos-org/reactos/commit/8a6bdd4c3682d1dcb7fc1d92e553317033589179), [`09172c1c51f`](https://github.com/nitroos-org/reactos/commit/09172c1c51f8d3588c800bda928674795681f688), [`7a900b2be12`](https://github.com/nitroos-org/reactos/commit/7a900b2be128f59434466bd22140b7aa69f9ae21), [`f70ac5cc22b`](https://github.com/nitroos-org/reactos/commit/f70ac5cc22b33d0f473011e8c36d2f1c8228ec53), [`4b7cf185e8e`](https://github.com/nitroos-org/reactos/commit/4b7cf185e8e9fced7f152b01eb809f58a15a8906), [`1bd83eff50d`](https://github.com/nitroos-org/reactos/commit/1bd83eff50d059206f9387c6123ad1847f3db013), [`196308184b0`](https://github.com/nitroos-org/reactos/commit/196308184b05dd7286e6ef6c800354c2cbb45d8a), [`03483f52194`](https://github.com/nitroos-org/reactos/commit/03483f52194d0d04025888efb1a9f475867240d1))
- Loader and unwinder fixes: `ws2help` is torn down after `ws2_32` (a four-minute stall in Setup), `ws2_32` cleans up on `FreeLibrary`, the loader keeps a pending module in place while its init routine runs, a delay-loaded function keeps its floating-point arguments on amd64, and the unwinder keeps the saved XMM registers. ([`1c916385564`](https://github.com/nitroos-org/reactos/commit/1c9163855640df5d63f9c4af5f579ea22708cbd7), [`cb31969f136`](https://github.com/nitroos-org/reactos/commit/cb31969f13678ab2e017a1f8d50a0605b091a40c), [`3471f1912b1`](https://github.com/nitroos-org/reactos/commit/3471f1912b1cfb3bc34d19c320a8810889e21893), [`7a9d15640aa`](https://github.com/nitroos-org/reactos/commit/7a9d15640aa8fbfa669a0bac58d6af6a878b436b), [`ae9b0966729`](https://github.com/nitroos-org/reactos/commit/ae9b0966729f41019fa5bf3f7d084a45baae53bd), [`199dab0ee6b`](https://github.com/nitroos-org/reactos/commit/199dab0ee6bd51e358e4a006fce4c7594469e2db), [`1f7556834a3`](https://github.com/nitroos-org/reactos/commit/1f7556834a37c08a44a99ea588fcb370ff83de98))
- A registered wait that was cancelled no longer sends the next wait for its handle to another wait thread; waiting on an I/O completion port handle is signalled while it holds a packet; `CancelIo` waits only while a cancelled request is still queued; and a thread terminated while waiting on a completion port loses no completion. ([`eb02dc5505f`](https://github.com/nitroos-org/reactos/commit/eb02dc5505f047661b5a32fa7f9d136651dc1bec), [`e22f8d4b80b`](https://github.com/nitroos-org/reactos/commit/e22f8d4b80b921ab43be5ffedb7a98fea81d506b), [`9de86236e79`](https://github.com/nitroos-org/reactos/commit/9de86236e7973605e19b68aab8bd12d6a7d40fd8))
- Small compatibility fixes: registry (`RegSetKeyValue` creates the subkey, `HKCR` with a leading backslash, NULL arguments), security argument checks, service enumeration sizes and duplicate display names, `GetIpNetTable`, `setsockopt`, `accept`, registry notifications, unloading a hive with its root handle open, `LsaGetUserName` and MD4/MD5 final counts. ([`5993172c727`](https://github.com/nitroos-org/reactos/commit/5993172c7274cb91bab637ba6d01b03916174b19), [`cac74559a5c`](https://github.com/nitroos-org/reactos/commit/cac74559a5cb9f130733aaffc296cfd7c8219ea7), [`101c3c7fac7`](https://github.com/nitroos-org/reactos/commit/101c3c7fac76a1fcff8d87b8e35e2991912f7da9), [`0deee139a36`](https://github.com/nitroos-org/reactos/commit/0deee139a3660156c71225486f532ef3efdb1727), [`2ea14de019e`](https://github.com/nitroos-org/reactos/commit/2ea14de019e1c98d509095c06618a098e16a8af3), [`daae35d85b3`](https://github.com/nitroos-org/reactos/commit/daae35d85b3dc0e7b11cc4bb76b0c0d123333dbe), [`cc0cf56209b`](https://github.com/nitroos-org/reactos/commit/cc0cf56209b68d070473a493b2dcb832c3481d5a), [`6a9fed4e448`](https://github.com/nitroos-org/reactos/commit/6a9fed4e448c16d21afa497ea54dc885538f9f81), [`6d69ffbce12`](https://github.com/nitroos-org/reactos/commit/6d69ffbce121cc8150c7f289e37e344795598c35))
- Stops fixed at logoff and in menus: shell hook windows are walked under the USER lock and temporary regions are held by their thread (a stop at logoff), a menu popup whose state could not be created, a window procedure callback that cannot be made now fails the message, and a DDE message without data. ([`9518cedb900`](https://github.com/nitroos-org/reactos/commit/9518cedb900f27814d0bd3b3bf6fdcf95e666318), [`dd38adeae30`](https://github.com/nitroos-org/reactos/commit/dd38adeae304659f28aa29e902a5dc4a31abce32), [`9918bcfafe1`](https://github.com/nitroos-org/reactos/commit/9918bcfafe11a93ed1d8a1e19fb5b0e57ccd5b3c))
- More stops fixed under memory pressure: a cached write when nonpaged pool is short (a reserve made at boot is used), a failed socket bind that left its address file open, a window station without its atom table, a display device without its DirectDraw state at a mode change, a pattern brush whose pattern could not be made, a font added without memory for its name or for its file mapping, a directory watch on NTFS without its notification state, and a UNC open that was completed twice. ([`d9bada23a5d`](https://github.com/nitroos-org/reactos/commit/d9bada23a5d04e1549de37fc76ac180a72b04410), [`dd38adeae30`](https://github.com/nitroos-org/reactos/commit/dd38adeae304659f28aa29e902a5dc4a31abce32), [`2cf3e403dc5`](https://github.com/nitroos-org/reactos/commit/2cf3e403dc5b69614227f2134506468e5d8b6559), [`d8a4b479a83`](https://github.com/nitroos-org/reactos/commit/d8a4b479a838c454bb09e9cdaad423334c48bdc9), [`112bfda0937`](https://github.com/nitroos-org/reactos/commit/112bfda09374603abc181f26d114d332f7ff60e9), [`93999e508a9`](https://github.com/nitroos-org/reactos/commit/93999e508a90c71bbfe3fa12434d53a833eeae4e))
- Drivers: the KMDF loader releases the class module reference of every bind and unlinks a class client through its list, and an ACPI method result that does not fit the caller's buffer reports only its header. ([`3beb2c8d820`](https://github.com/nitroos-org/reactos/commit/3beb2c8d82006977af9c7708b583ddd0a9ae05c9), [`165d0ec5c90`](https://github.com/nitroos-org/reactos/commit/165d0ec5c90193770a21217c056707aa2d253529), [`9787aed7258`](https://github.com/nitroos-org/reactos/commit/9787aed7258f83577c9d9929e0782bb6135fcda6))
- 130 more NT status codes map to their Win32 error codes. ([`165d0ec5c90`](https://github.com/nitroos-org/reactos/commit/165d0ec5c90193770a21217c056707aa2d253529))
- Menus that a program leaves behind when it exits are freed with it (each one kept its process record and a piece of the desktop heap, and a 32-bit system could no longer open windows after about fifty runs of programs with context menus), and Explorer no longer crashes when an address band or a menu toolbar cannot create its windows. The same holds for a program that is ended while a menu is open, and a program waiting in `DragDetect` with another message queued no longer brings the whole desktop to a standstill. A thread with windows that ends no longer leaves its input-context data behind (the logon process grew with every logon). ([`ef82167650c`](https://github.com/nitroos-org/reactos/commit/ef82167650c4491dd14067ec19224191df601db2), [`3780dec7757`](https://github.com/nitroos-org/reactos/commit/3780dec77579688632fe525e9452c25771ea6bd0), [`e0fab248c66`](https://github.com/nitroos-org/reactos/commit/e0fab248c66fa37d91d43c8c84a9778741495e9f))
- `GetTempFileName` with a caller's number above 0xFFFF uses its low 16 bits: the larger number was written unterminated and could run past the caller's buffer. ([`03ce5dbe3d0`](https://github.com/nitroos-org/reactos/commit/03ce5dbe3d02b10c990e2f7437f9fe78eceb563e))
- A rare stop at boot (0x1E in win32k, seen in about 1 of 500 boots of one test series) is closed: the display is set up without needing a desktop that has the input, and the first desktop switch shows it. ([`169d5203d65`](https://github.com/nitroos-org/reactos/commit/169d5203d65c865343502e1d883b18934066f833))
- Boot: a disk check at start-up that prints its first message late (a long check of a large or damaged volume) no longer stops the system with a blue screen in the graphical boot.
- 64-bit: stack unwinding recognises a function that ends in a tail call through a register; thread contexts read while a window callback runs are right, and exceptions that pass through such functions are dispatched correctly.
- Multiprocessor systems: a rare stop in KeSetEvent is fixed. Setting or pulsing an event no longer touches the event after a waiting thread may already have returned and freed it.
- A stop (STOP 0x1E in the window subsystem) that a program creating timers could trigger when its thread was interrupted at the wrong moment is fixed. It was found on the browser demo and reproduced on real virtual machines within seconds.
- NTFS: opening, checking for or deleting a file by name in a folder with tens of thousands of files no longer reads the whole folder each time. In a folder of 100,000 files, 20 lookups took about 46 seconds and now take a few hundredths of a second; deleting half of such a folder took days and now takes about 20 seconds.
- Window timers: a timer that another program's thread set on a window (a flashing taskbar button, mouse hover tracking) is removed when the window is destroyed; flashing a window that closes at the same moment no longer uses freed memory.
- 32-bit system (i386 Release): programs can bind IPv6 sockets to a specific address such as `::1` again (a compiler problem in the 32-bit build; it was also present in 2026.11-2).
- The 32-bit programs of the 64-bit system (About box, `ver` in the 32-bit command prompt) show the release version.

## Bug fixes

The 504 changes on the fork's first-parent history between `nitro-2026.11-2` and this release (504 merges, no direct commits), grouped by area. Each line links the merge commit on the fork; security fixes are described by their effect, without the steps to trigger the fault. This section lists only what is new in 2026.12-1; everything from 2026.11-2 is included (see its section below).

<details><summary>Kernel: Ke/HAL/amd64 (18 fixes)</summary>

- Setting or pulsing an event no longer touches it after a waiter may have returned and freed it (a rare stop in KeSetEvent on multiprocessor systems) ([2e22f2731d8](https://github.com/nitroos-org/reactos/commit/2e22f2731d81c54102641de0e0f1780bf075324c))
- 64-bit unwinding recognises a tail call through a register as the end of a function (thread contexts read during callbacks, and exceptions passing such functions, are right) ([e615f33b72c](https://github.com/nitroos-org/reactos/commit/e615f33b72c9c91ebde1276d770008a229f31212))
- 64-bit: a program can no longer stop the system by giving a thread a kernel address as its instruction or stack pointer (the context walk ends at the trap frame) ([ab025b488ba](https://github.com/nitroos-org/reactos/commit/ab025b488baac48318fa6cdc31b8d8e2f0af8759))
- Amd64: a program can no longer freeze the system with a thread context whose instruction pointer the processor cannot return to; a context read or write during a user-mode callback sees only the thread's own values ([4e1f27c45dc](https://github.com/nitroos-org/reactos/commit/4e1f27c45dc8151fd66a5f9ae04a0ab9b02209ef))
- The exit of a thread is not entered twice; the freeze owner is recognized on a fixed processor ([9fbaafef1aa](https://github.com/nitroos-org/reactos/commit/9fbaafef1aa54af4604367a1154138f5828af253))
- Loader fix for Debug kernels: the symbols of a new driver image are read at once ([6c144a975ee](https://github.com/nitroos-org/reactos/commit/6c144a975eed88438e73a9af3436a575d5564aff))
- Loader breakpoint, child inheritance, fast fail under a debugger ([d79754ed292](https://github.com/nitroos-org/reactos/commit/d79754ed29266466ee5d95b1cc64bc84163b5fd6))
- Debugger break-in fix and the debugger test running to its end ([2410e638822](https://github.com/nitroos-org/reactos/commit/2410e6388222a77d6a4b07199e53d114b409b977))
- Debuggee threads no longer stay suspended after overlapping debug events ([b06e1685f49](https://github.com/nitroos-org/reactos/commit/b06e1685f493b6531efcdabdacb60ab49bf48bbc))
- The debugger thaw reads the IRQL to go back to while it owns the freeze, no assertion when a stack's guard page cannot be committed, the TSC calibration does not wait for ever for the RTC, NDIS refuses a request its device does not serve, commit charge test ([196308184b0](https://github.com/nitroos-org/reactos/commit/196308184b05dd7286e6ef6c800354c2cbb45d8a))
- The kernel debugging kit: a second kernel with the Windows KD protocol, its kdcom.dll and a boot entry that is never the default; no wait for an absent debugger, break-in bytes kept, debugger attach fixes ([540464aac2e](https://github.com/nitroos-org/reactos/commit/540464aac2e0f98fba544cb52e893dfa03a8d023))
- The KD protocol build with GCC made usable: sign-extended i386 debugger data, no debugger without a debug boot option, crash debugging on the configured port, and a test driver ([9e1fe9ec2a5](https://github.com/nitroos-org/reactos/commit/9e1fe9ec2a5d30823a18124ea9731c52e2cac32d))
- The clock from the local APIC timer on machines without an RTC periodic interrupt and without a PIT (Hyper-V generation 2), and a readable INACCESSIBLE_BOOT_DEVICE there ([276e47cb923](https://github.com/nitroos-org/reactos/commit/276e47cb923f56a3a548a002fed2f78f986b3c2f))
- The APIC HAL fixes for machines whose RTC has no periodic interrupt and for deferred level-triggered interrupts ([f43ed1c081e](https://github.com/nitroos-org/reactos/commit/f43ed1c081eb6bd68b85e73eaca9dcd0e6a283ed))
- Ending the interrupt before lowering the IRQL in the amd64 interrupt dispatch ([8a6bdd4c368](https://github.com/nitroos-org/reactos/commit/8a6bdd4c3682d1dcb7fc1d92e553317033589179))
- The 40-bit page frame number of the amd64 page table entry: device memory above 1 TB can be mapped ([cde134b2d80](https://github.com/nitroos-org/reactos/commit/cde134b2d8075f99150dfa9c0fe829a405cd3e04))
- RFLAGS read in a function with complete unwind data ([199dab0ee6b](https://github.com/nitroos-org/reactos/commit/199dab0ee6bd51e358e4a006fce4c7594469e2db))
- Amd64 unwind conformance: the rule for saved XMM registers, compiler output to match, a build check ([ae9b0966729](https://github.com/nitroos-org/reactos/commit/ae9b0966729f41019fa5bf3f7d084a45baae53bd))

</details>

<details><summary>Kernel: Mm/Cc (19 fixes)</summary>

- NtMapViewOfSection refuses AT_ROUND_TO_PAGE from user mode on 64-bit systems ([2396f37a141](https://github.com/nitroos-org/reactos/commit/2396f37a141e3981912ccccf8833ce9d96993b0f))
- A lazy writer call writes a share of the old dirty data per volume ([8b1cc9991c6](https://github.com/nitroos-org/reactos/commit/8b1cc9991c694b9b62a9049920119e862b331229))
- The virtual memory services do not copy uninitialised kernel stack to the caller ([b1948f19b4a](https://github.com/nitroos-org/reactos/commit/b1948f19b4ab89ca061ee4659e449b27e3dfcc6b))
- The lazy writer writes dirty data that is 5 s old whatever its target ([a2a163e6bb9](https://github.com/nitroos-org/reactos/commit/a2a163e6bb9dcffc2670441613780a5ffbdd1814))
- Memory manager: MEM_WRITE_WATCH, GetWriteWatch and ResetWriteWatch ([17d2aefd864](https://github.com/nitroos-org/reactos/commit/17d2aefd864a39111503dfef705408d031b267bb))
- Two kernel stops when an allocation fails ([d8a4b479a83](https://github.com/nitroos-org/reactos/commit/d8a4b479a838c454bb09e9cdaad423334c48bdc9))
- Three kernel stops when an allocation fails ([d9bada23a5d](https://github.com/nitroos-org/reactos/commit/d9bada23a5d04e1549de37fc76ac180a72b04410))
- A new cache map is undone cleanly when its section cannot be created ([bc919e87f4f](https://github.com/nitroos-org/reactos/commit/bc919e87f4f6e4d02db9194208576789958a94ed))
- Header check and unflushed data views ([741b42e90b6](https://github.com/nitroos-org/reactos/commit/741b42e90b61c8d89fe4559d02df84a67119d430))
- Bounded page zeroing: the zero page thread no longer writes all free memory after boot ([1bd013572c7](https://github.com/nitroos-org/reactos/commit/1bd013572c7a65963ef55b620db37c1ca9324177))
- Mm: the balancer does not wait for a busy address space or working set (under memory pressure a thread that held one of those locks while it waited for memory left the balancer blocked and the whole system stood still for minutes) ([94b7967ec15](https://github.com/nitroos-org/reactos/commit/94b7967ec15eddb1c3081f5159416a6e9e71ef63))
- Views left lazily unmapped are released at shutdown, the kernel #GP report keeps its budget for new faults, storport forgets a swept SRB in the lock hold that arms its request, the NTFS boot code also goes to the backup boot sector, thread lock stress test threshold ([03483f52194](https://github.com/nitroos-org/reactos/commit/03483f52194d0d04025888efb1a9f475867240d1))
- Memory manager: pages zeroed past a new end of file are left clean (a file cut, extended and rewritten with non-cached writes read back old data or zeros on FAT), a page fault does not wait for another thread's page-in while it holds the file's paging resource (a deadlock) ([2bd3ae3da60](https://github.com/nitroos-org/reactos/commit/2bd3ae3da60f9e2dba2897391499c9a31c180fbd))
- The paging files stay open at shutdown (a bug check at shutdown on FAT under memory pressure), the data of a freed registry cell is cleared, the change notification cancel routine enters a critical region, a 64-bit memory BAR above 4 GB reaches a legacy SCSI miniport whole ... ([7a900b2be12](https://github.com/nitroos-org/reactos/commit/7a900b2be128f59434466bd22140b7aa69f9ae21))
- Cache manager: a cached view on its way out stays reachable and a purge unmaps it (stale cached reads after non-cached writes), a purge drops every page it can, data files are written at shutdown before the paging files close ([e9583f4f314](https://github.com/nitroos-org/reactos/commit/e9583f4f3141bd921a480b6489106d2cfb6e9555))
- A section is refused on a file object that cannot back one (a device that is not a file system), the ACL walks stop at a malformed entry in every build, a private namespace is created with its final descriptor in one step and not from an identification-level impersonation ... ([06b0441693f](https://github.com/nitroos-org/reactos/commit/06b0441693ff4e06b014b41630056ea77564dd62))
- Mm purge self-writer: a purge, zeroing or flush does not wait for a page its own thread is writing (flush of a mapped FAT file stalled for ever) ([393d00132b8](https://github.com/nitroos-org/reactos/commit/393d00132b8b62fcd35c21e7629cdcd2fddca8b3))
- The per-process page fault count (PageFaultCount was always 0) ([45b8ca2b6a3](https://github.com/nitroos-org/reactos/commit/45b8ca2b6a3052a5f8f70221b773d4e0664c59ee))
- Per-processor zero and copy windows for fault pages (one PFN lock section per demand-zero fault) ([deed84caa34](https://github.com/nitroos-org/reactos/commit/deed84caa3412cb18c30c7faa2d1d3401188b707))

</details>

<details><summary>Kernel: Ob/Se/Ps/Ex/registry (52 fixes)</summary>

- An inherit-only label of a new token is checked against the creator's level ([fc84d63dd6f](https://github.com/nitroos-org/reactos/commit/fc84d63dd6feeed734e690dae3df08bcd06ac5e5))
- Registry fix: a denied open no longer writes into the freed key body ([d6527b571b7](https://github.com/nitroos-org/reactos/commit/d6527b571b7faebe33259fd86cab1e5534517592))
- RegLoadAppKey clean failure and a WTS sessions test ([0d02d375033](https://github.com/nitroos-org/reactos/commit/0d02d375033b4a4f4e7fe5f830232faa57c3a228))
- Registry link fix: a link target is followed in the exact case of the registry root ([9612c0d3a6a](https://github.com/nitroos-org/reactos/commit/9612c0d3a6ac8399336fc9fda9eb87d70ccd11ba))
- A terminated process keeps the terminate code ([f4f64076a8d](https://github.com/nitroos-org/reactos/commit/f4f64076a8d02b1a865a69bd572a8d5f9c1fe811))
- Token label check and desktop name list lock ([572c446cb24](https://github.com/nitroos-org/reactos/commit/572c446cb242740d003eaf908dcba763fcf00bb7))
- Security: the owner a program gives a new object, or sets on an existing one, must be one its token may assign (its user, a group with the owner attribute, or any SID with the restore privilege enabled; a standard user could create objects owned by SYSTEM) ... ([2deb2c3f7c4](https://github.com/nitroos-org/reactos/commit/2deb2c3f7c4b4afc87e920c510ae4a2cb2ee12f7))
- SetNamedSecurityInfo takes an all-zero ACL header as the empty ACL when the DACL is merged with the inherited entries (installers built with WiX Burn, the Python installer among them, reset the permissions of their cached files that way and failed with error 87) ([3f1e7e53499](https://github.com/nitroos-org/reactos/commit/3f1e7e53499030e779b4f339f2776442fa12fa4a))
- The restricted code entry on the Ip and Ip6 devices; Users hold the privilege to increase a working set (an existing account database gets the new right at its next start) ([895b77ac62c](https://github.com/nitroos-org/reactos/commit/895b77ac62cea0b99dde7f5d366a07ebe9cf1235))
- A write restricted token gets nothing from an OWNER RIGHTS entry, deny-only groups carry only that attribute, the owner a caller may give a service, LsaRemoveAccountRights rows, IsNLSDefinedString by code point, LCIDToLocaleName rows, the system volume root auto-inherited ([64921c60379](https://github.com/nitroos-org/reactos/commit/64921c60379ed263d0bebedfb112f12cf0ab3683))
- Registry: the delayed key close and key release timers wait their five seconds (they were armed with a time in the past and fired at once: thousands of DPCs a second under a key churn, every thread up to five seconds late) ... ([b290218fb25](https://github.com/nitroos-org/reactos/commit/b290218fb25219186f7d22f2f29d1f677a75c132))
- SetNamedSecurityInfo propagation (children that deny SYNCHRONIZE, the auto-inherited mark, deduplication) and icacls leaves it to that, MODE SELECT of the caching page in the ATA translation, whole-sector chunks in the class driver's low-memory retry, kernel secrets from the system generator ... ([85cb14bfa1b](https://github.com/nitroos-org/reactos/commit/85cb14bfa1baa080ad3e6b1dddbc199804c7e698))
- GetSecurityInfo reads the SACL of a key by an open relative to its handle; tests of key creation below a label and of the token open with system security ([7aac95c3d75](https://github.com/nitroos-org/reactos/commit/7aac95c3d753690efde172ded87341c6246a6d9e))
- Empty SID field in a descriptor string, CreateWellKnownSid types, firmware table error answers, AppContainer traversal on the AFD device, the debugger's memory copy refuses non-canonical and device addresses, nslookup vc over TCP ([25568c91c0d](https://github.com/nitroos-org/reactos/commit/25568c91c0d1987d6710e7f15e66ced2dcc576b4))
- SetPrivateObjectSecurityEx is implemented (the stub made its caller fault), the amd64 HAL clears the whole page table entry when it unmaps an early mapping, RegSaveKey keeps the symbolic link flag of a key, the lost-retransmission timer of TCP backs off, two registry library host tests build again ... ([09172c1c51f](https://github.com/nitroos-org/reactos/commit/09172c1c51f8d3588c800bda928674795681f688))
- A token made from the default DACL also lets the Administrators query it, and a firewall allow rule for any service also lets in processes running as SYSTEM, both ([f218327f5b8](https://github.com/nitroos-org/reactos/commit/f218327f5b892bb2901ec265c821c374614802b2))
- Process creation with a token: CreateProcessAsUser takes a token handle without the duplicate right and the process gets a primary copy made by the kernel; the primary token of a process that has started cannot be replaced; a primary token is marked in use under its lock ([e54c3ad5c26](https://github.com/nitroos-org/reactos/commit/e54c3ad5c264996fc1e44c10a33180152225870b))
- Process and thread opens across integrity levels carry matching rights (the thread generic mapping, limited information rights, no read control across a no-read-up label); Setup identifies UEFI installations and their boot entries by partition GUID, never takes over another installation's entry ... ([2639dc12d83](https://github.com/nitroos-org/reactos/commit/2639dc12d83415cf7263d396afc127101f415e14))
- Security parity: a DACL set without a protection flag on an unprotected object keeps the inherited entries; a private namespace create from an identification-level impersonation fails with access denied ([c4460b2d6f3](https://github.com/nitroos-org/reactos/commit/c4460b2d6f379ba4973ae7a523fdf7fcaeb81233))
- The AppContainer access rule: a lowbox token is granted only what its package and capability SIDs are granted too, with the entries is given application packages on the objects every such process opens (KnownDlls, the API port, the window station and desktop, KsecDD, named pipes) ... ([b3f2c8b11ee](https://github.com/nitroos-org/reactos/commit/b3f2c8b11ee57f37399811331c9e53847b09729d))
- Registry key security is unconditional (the mode value, the boot option and the audit-only and off paths are removed; an install that had the value set enforces after the upgrade), and the review report at the first enforcing boot judges service paths, KnownDLLs and LSA values ([22585320ad3](https://github.com/nitroos-org/reactos/commit/22585320ad32551e9b8b2b21e86ee25f005b7ed2))
- Registry key security enforced by default: the permissions stored on registry keys are checked on every open, create and delete; an install made before runs the one-time transition and writes its report at the first enforcing boot ([0bf850238d7](https://github.com/nitroos-org/reactos/commit/0bf850238d7386e3e934124af914c91aaeb896fb))
- Four reviewed security changes: SetNamedSecurityInfo and SetSecurityInfo propagate inheritable ACEs to existing children (handle-relative, never through a reparse point, hard-linked files skipped), the access check stops at an ACE that does not fit its ACL or its own size ... ([864c5ca2fb8](https://github.com/nitroos-org/reactos/commit/864c5ca2fb8069e71d99c883cbbddbf8e9783cfd))
- Batch of security parity rows: the duplicate of a token with an enabled privilege is limited for a caller below Medium (High tokens stay limited, a deliberate stricter rule), a descriptor set on an object keeps only the rights of its type, inherited label ACEs carry INHERITED_ACE ... ([12889c5c95e](https://github.com/nitroos-org/reactos/commit/12889c5c95eca2db318c691417ffab2f35a2dc7c))
- Registry enforcement follow-ups: key descriptor ACEs walked in one pass, a user hive checked again when its file changed, an account reads its policy keys but does not write them, an open racing a hive load reports not found, and a report tool for program-starting settings in every account's hive ([7d343f320d1](https://github.com/nitroos-org/reactos/commit/7d343f320d146d9673d0f0bff961bb94d295f684))
- The access check does not map generic rights inside ACE masks ([cc076048694](https://github.com/nitroos-org/reactos/commit/cc0760486942bb0890be15d78736e93899243306))
- The mandatory integrity label in object opens: Low labels on the named object directories and devices, no impersonation or process creation above the caller's level, no privileges below Medium ([f8ff10f6af4](https://github.com/nitroos-org/reactos/commit/f8ff10f6af48ca4f8e21d2c96db098a5a9053c3d))
- Mailslots get a security descriptor and the client open is access checked ([ad90891f982](https://github.com/nitroos-org/reactos/commit/ad90891f982c612e311140e74549d15e504bc9ec))
- The check of per-user registry hives at their first load after the transition to enforcement: descriptors planted by other accounts are replaced, links made by others removed, once per hive ([af3cb7c3f79](https://github.com/nitroos-org/reactos/commit/af3cb7c3f799fac028f6d8aa5df50c70343fd9f4))
- Integrity labels, steps 1 and 2: what a subject below Medium creates is labelled with its level, an explicit label above the creator is refused, and the prerequisites for Low processes (known DLL mapping, object directory traverse, RPC endpoint pipes, LocalLow, the null device ... ([7607df5105c](https://github.com/nitroos-org/reactos/commit/7607df5105c0f3d5e82ac1a94b8e68972f3cf809))
- Generic rights mapped when a security descriptor is set: the kernel and Rtl set paths store mapped ACEs; built-in descriptors name specific rights ([682d99f60b7](https://github.com/nitroos-org/reactos/commit/682d99f60b761bace055b4d348ecbd930e01a88c))
- Security log privilege check for the ANSI open, SCHANNEL_CRED and stale handle rows, FolderItemVerbs enumerator, screen saver rows (policy, (None), crashed saver), reset through the FADT reset register ([6a9fed4e448](https://github.com/nitroos-org/reactos/commit/6a9fed4e448c16d21afa497ea54dc885538f9f81))
- RegSaveKeyEx format flags, 1 MiB value limit for hives without big data, anonymous logon refused by event log and print servers, anonymous token rows ([c3e394b861f](https://github.com/nitroos-org/reactos/commit/c3e394b861fa36cf15456619c237c4adf12cbd76))
- Writing every big data segment cell of a registry value at the full size ([720a5e693b2](https://github.com/nitroos-org/reactos/commit/720a5e693b2fe9157e80139414940cb7854b28af))
- User-made keys anywhere in SOFTWARE are reset, the marker is written after the descriptors, kept keys are logged ([9dd0a2c8ac9](https://github.com/nitroos-org/reactos/commit/9dd0a2c8ac9cdb9e5f100f0442bf8dfc6f08e398))
- The mandatory integrity label and the no-access request in the access check services ([3d52359b0fc](https://github.com/nitroos-org/reactos/commit/3d52359b0fc6476b9646375be853564947d28667))
- Three small fixes: SDDL text of a NULL ACL and SACL flags, EKU of CA certificates in a chain, device descriptors of the network redirector devices ([cc0cf56209b](https://github.com/nitroos-org/reactos/commit/cc0cf56209b68d070473a493b2dcb832c3481d5a))
- The access check and audit alarm services checking access, with their WoW64 thunks and the advapi32 functions ([c1819397017](https://github.com/nitroos-org/reactos/commit/c181939701790c3fd70af28126b82ae0cabf1cf0))
- Waiting on an I/O completion port handle: signalled while it holds a packet ([e22f8d4b80b](https://github.com/nitroos-org/reactos/commit/e22f8d4b80b921ab43be5ffedb7a98fea81d506b))
- SID aliases and avrt: SDDL aliases resolve to the machine's accounts and are refused them; multimedia class scheduler tasks and calls  ([cd04c19e30d](https://github.com/nitroos-org/reactos/commit/cd04c19e30d896eb6fae6eba3200dfc79785b0f7))
- Hive loader validation: every cell a hive file refers to is checked before use; big data values of 1.4+ hives are read, written, freed and copied; crafted-hive fuzz and tests ([d8ed08d161f](https://github.com/nitroos-org/reactos/commit/d8ed08d161ffbfb41a3e93c45aed47d890efdbb1))
- Registry opens of restricted tokens, NtOpenProcessToken with a limited process handle, traverse checks for restricted tokens, filtered and sandbox-inert token flags ([e317f378566](https://github.com/nitroos-org/reactos/commit/e317f378566fbbbe245b305b25a7547c679b1828))
- Hive log scrub: leave no data of earlier writes in hive log files ([1d90983e1d7](https://github.com/nitroos-org/reactos/commit/1d90983e1d79c99c5c7d8b541471a3e5b890cd62))
- Time and date errors for users without the system time privilege ([6d13cc9ff3d](https://github.com/nitroos-org/reactos/commit/6d13cc9ff3d7fc57e5f3a4065a1abe4adcb9e0cc))
- Registry key security: transition to enforcement, per-hive self-check, profile of a secondary logon, read-only opens in the installer, audit log limits ([f3be622bc69](https://github.com/nitroos-org/reactos/commit/f3be622bc694fefc1b3b4e539e0c9f04951eef40))
- GetUserName under an impersonated token ([b30a53f3625](https://github.com/nitroos-org/reactos/commit/b30a53f3625ebd24721e560eae0dae0f51c786f7))
- Registry key security: hive root descriptors, enforcement as an opt-in mode, hive loader checks, tests ([ab0ea4b5329](https://github.com/nitroos-org/reactos/commit/ab0ea4b5329c69daf4758484bb87f7e2f29d55c7))
- Process creation: a process never starts before its parent (programs start again after the clock was set back) ([78a7708e667](https://github.com/nitroos-org/reactos/commit/78a7708e6674ea6fe6bc3b4d933255dc60af6db6))
- Registry system calls: NtCreateKey and NtUnloadKey2 capture the caller's class and name once ([8c4c7338a70](https://github.com/nitroos-org/reactos/commit/8c4c7338a70994bb05d9e258a5ee9600492e2ad3))
- Registry keys: an ACE a key would inherit twice is left out (key creation and DACL propagation) ([bc4d0ba4387](https://github.com/nitroos-org/reactos/commit/bc4d0ba4387abb6eb068719b64e3c89cd4fd6b11))
- Registry DACL propagation: a subkey holding its parent's whole inherited set is converted ([536e4c09042](https://github.com/nitroos-org/reactos/commit/536e4c09042e2bfbaad66dd5bda4f43bc55e17c7))
- NtRestoreKey and NtReplaceKey (RegRestoreKey, RegReplaceKey) with a non-recursive key tree copy ([5b3fe3a4ce4](https://github.com/nitroos-org/reactos/commit/5b3fe3a4ce42a33e1fc498657fe8a6399e5c5e25))

</details>

<details><summary>I/O + fs libs (6 fixes)</summary>

- NTFS reports persistent ACLs for the volume, imagehlp loads dbghelp from the system directory, dbghelp exports the inline frame functions and StackWalkEx, selector entries and debug classes of a 32-bit process for 64-bit debuggers, xmllite fills a chunk on short reads ... ([bf9f278e732](https://github.com/nitroos-org/reactos/commit/bf9f278e73266fb049868f389022e6f7fa8e7b31))
- A write through a disk handle into a mounted volume is refused ([6395308851d](https://github.com/nitroos-org/reactos/commit/6395308851d5708362cc024fe8f419821cef68ad))
- File lock checks across every spanned lock and completion of waiting locks at handle close ([62a75c3531e](https://github.com/nitroos-org/reactos/commit/62a75c3531e9d3c2173bfad2d2c9b03143c3da63))
- CopyFile2 enabling the symbolic link privilege while copying a link ([76e0919e270](https://github.com/nitroos-org/reactos/commit/76e0919e2700572ae3f01d5271f09317b5489cbb))
- Mount point and link targets joined with one backslash; volume path fixes ([242818cc93d](https://github.com/nitroos-org/reactos/commit/242818cc93d1170b8c475ebba2772e71c4e1b020))
- The delete check for files with a mapped data view ([7df1c001acb](https://github.com/nitroos-org/reactos/commit/7df1c001acb2907baf9d8f3cc3e9be1f73c7743d))

</details>

<details><summary>NTFS (ntfsng) (32 fixes)</summary>

- NTFS: a volume that a power cut or another system's interrupted session left with folder entries that do not match their files is repaired at mount (or by chkdsk /F) instead of staying read-only ([4c0c2789b0c](https://github.com/nitroos-org/reactos/commit/4c0c2789b0c404c958b97bc0a53ac0f9a94f24e2))
- NTFS: a name that an interrupted directory split left twice in a directory is removed at the next mount, and a volume another system wrote last is checked whatever its size ([764ee22dcdd](https://github.com/nitroos-org/reactos/commit/764ee22dcdd6c681f962bbf9f14aa9886c0abb91))
- NTFS: the check that runs when a volume is mounted reads every record and index through one set of bounds checks (a damaged or crafted disk cannot make it read past its buffers) ([aae38379536](https://github.com/nitroos-org/reactos/commit/aae3837953620e6b3b09c19a7602a49b9fe37e5a))
- NTFS: opening a path on a damaged or crafted volume can no longer loop for ever (a directory index block that is its own descendant) ([bc725ed2298](https://github.com/nitroos-org/reactos/commit/bc725ed229846d2bfbd61ac53f58803973b9192a))
- NTFS: a damaged or crafted volume can no longer make the system allocate gigabytes at mount (journal page size) or collect directory entries without end (index blocks reached twice) ([3764346b0ca](https://github.com/nitroos-org/reactos/commit/3764346b0cadba8c403cb53ba2560f6b8d926365))
- NTFS: a file whose extent list on the disk ends past the largest byte offset is refused when it is read (a crafted volume could make the system overwrite its own memory, or never finish mounting) ([60a20167486](https://github.com/nitroos-org/reactos/commit/60a201674864d202402b85636c4947058855dac6))
- NTFS: listing a very large directory no longer stalls every write on the volume (the listing lets the driver's lock go in pieces when a request waits for it) ([6fdb0c5b36a](https://github.com/nitroos-org/reactos/commit/6fdb0c5b36a1d5918e545665b48a7746e00ea70d))
- NTFS: deleting a file or directory while one of its named streams is open behaves (refused without share-delete, else done at the stream's last close); small cached files keep their data across a power cut ([97f27c816bd](https://github.com/nitroos-org/reactos/commit/97f27c816bd2f2d70f65262e533f280ebbe9e740))
- NTFS: an attribute whose extents map clusters past its allocated size is not extended (a torn directory growth no longer cross-links clusters) ([1f302c85d29](https://github.com/nitroos-org/reactos/commit/1f302c85d29abceff5a895323d6b989c5b1e57cf))
- NTFS stays inside its device and bounds what it reads from a damaged or prepared volume (oversized volume read-only, journal runs, security entries, attribute table, fixups) ([0ecf489bd0d](https://github.com/nitroos-org/reactos/commit/0ecf489bd0dd31cbc3d3701d9ffffd656f6996d5))
- Listing a very large NTFS directory holds a bounded amount of memory and fails with an error when memory runs out ([b67e262aa29](https://github.com/nitroos-org/reactos/commit/b67e262aa29fd8a7d73d960357467b51d69ebf56))
- NTFS keeps its inode and page caches within the nonpaged pool of a 32-bit system ([648b3e48c3c](https://github.com/nitroos-org/reactos/commit/648b3e48c3c54c80ffa96e42b5f70bebd647f0e7))
- A delete or rename removes only the file's own entry from a directory index ([61cba54629c](https://github.com/nitroos-org/reactos/commit/61cba54629c3a8b2c44490f7c7f441e340f24545))
- A new extension record of the NTFS root directory is written before the record that names it ([e1d539990d5](https://github.com/nitroos-org/reactos/commit/e1d539990d58ed44140f2878274cc107d3c27c65))
- An index block that cannot be read is an error of the listing, not the end of the directory ([25911ecf9e5](https://github.com/nitroos-org/reactos/commit/25911ecf9e5f8fe8771ecf2aa669cb5f441133ba))
- A delete finishes when one of the file's names has no entry in the directory index ([befd86eaa7d](https://github.com/nitroos-org/reactos/commit/befd86eaa7d144d98da867ddd8eaddce66dae27c))
- NTFS: a delete accepted at the last close is done after the file's streams finish closing, opening or being written ([ab9c55f3251](https://github.com/nitroos-org/reactos/commit/ab9c55f3251086e97a75ee9a3d292d6d019345ec))
- NTFS: a directory with names behind empty leaf blocks is not reported removed, and deletes work past an empty leaf ([709ecfb90e7](https://github.com/nitroos-org/reactos/commit/709ecfb90e7744cb0578d9ba59e526ca31271ea3))
- NTFS writes the root directory index in an order that a reader without the journal can follow ([0838630e2fb](https://github.com/nitroos-org/reactos/commit/0838630e2fbbf80d27ac1bde227ad7b770060486))
- NTFS lists a directory past an empty leaf index block ([dfc8f0d68f5](https://github.com/nitroos-org/reactos/commit/dfc8f0d68f5617ca45a12658c33adb443c52e8b6))
- The root directory keeps its index root in its base file record (a very full root no longer makes the volume unbootable) ([56f4365c61f](https://github.com/nitroos-org/reactos/commit/56f4365c61f7b4057c979a618538d0bdcf0ad3f0))
- Ntfsng marks the log in use while a journal header may be replayed (another system's writes are no longer undone by a later replay) ([fe650d378c6](https://github.com/nitroos-org/reactos/commit/fe650d378c660ea05bdcebd18edbec64225049c7))
- NTFS: no device flush is sent when nothing was written since the last one (a flush of a clean file cost a device flush: 74 ms -&gt; 1 ms per 1000 calls) ([61eaa59c6be](https://github.com/nitroos-org/reactos/commit/61eaa59c6be096f28e2bd6ff4f66cb852cdd7c58))
- NTFS lists the FCB of an open in the lock hold in which its walk read the file (an open racing a size change or a delete could list an FCB with the old size: wrong sizes read, a flushed write lost) ([d3d1f750160](https://github.com/nitroos-org/reactos/commit/d3d1f7501608b1659d0fc40be155068c28bf61fe))
- NTFS: allocation bits are set first and cleared last when the journal writes in place, and the mount-time check marks what is in use ([e888522d3c8](https://github.com/nitroos-org/reactos/commit/e888522d3c86aa8dab4f48c97dfd7db67f6cdf8c))
- NTFS retries a failed journal commit a bounded number of times before it stops writing, the SCSI port restores the transfer length of a request it starts again after BUSY (and frees its scatter/gather list once), the environment of a 32-bit process is built it ([f70ac5cc22b](https://github.com/nitroos-org/reactos/commit/f70ac5cc22b33d0f473011e8c36d2f1c8228ec53))
- The NTFS flush that knows the record on the disk without reading it back ([eff882e9a76](https://github.com/nitroos-org/reactos/commit/eff882e9a760b1def5d5bc63dcadb3a7242e35c8))
- Ntfsng flush in place: a flush writes changed file records to their place on disk before it returns (a power cut after a hive grew no longer leaves the system unbootable); freed records last, behind a device flush ([1fc37f715f6](https://github.com/nitroos-org/reactos/commit/1fc37f715f6d2e92c332697ae1045ccefee38a22))
- NTFS refusing names that end in more than one backslash ([1688e5e94d8](https://github.com/nitroos-org/reactos/commit/1688e5e94d88931877989fd7b008a657b358ed9d))
- SetFileInformationByHandle FileDispositionInfoEx ([cd066725b48](https://github.com/nitroos-org/reactos/commit/cd066725b48d7dcfbd4e3e360be98107a8d9eb60))
- NTFS rename of a named stream ([1f25927cf91](https://github.com/nitroos-org/reactos/commit/1f25927cf9141f16c499361ab368b3d4b09e8030))
- NTFS change notifications for basic information and removed watched directories ([3fe8b116404](https://github.com/nitroos-org/reactos/commit/3fe8b1164044c5fa31291472e895e5735a795f0c))

</details>

<details><summary>FAT (6 fixes)</summary>

- Fastfat frees deleted files' sections, paging file clear without bug checks, module lookup by name without the loader lock, debugger port lock before the freeze, new hives in format 1.5 ([e8d800972a0](https://github.com/nitroos-org/reactos/commit/e8d800972a067413fa00c6a6f060caf647dcd989))
- Short names for long names that share a prefix keep within 8.3 (creating about the 208th such file hung a FAT volume), the recycle bin folder of a volume is made by the first delete there, files inherit entries marked as inherited on NTFS ... ([bf7b82ad792](https://github.com/nitroos-org/reactos/commit/bf7b82ad792b2217f4ac376e301a3daef2418beb))
- Mounting a FAT volume writes nothing to it (shutdown marked every mounted volume clean), the recycle bin folder of another volume gets a protective descriptor, a process handle with VM operation and write rights also carries the limited query right ... ([f9fcc450048](https://github.com/nitroos-org/reactos/commit/f9fcc450048fd1535740235dc42eab6d75307f56))
- The FAT fixes for hard power-offs: the paging file's chain before its size, the dirty bit after chkdsk cleared it, the volume verify after a modifying volume handle ([39b9fa21924](https://github.com/nitroos-org/reactos/commit/39b9fa2192417d1a799d048e45cc669988b366a0))
- Normalized file names: FileNormalizedNameInformation in the I/O manager, FAT and NTFS; GetFileInformationByHandleEx classes  ([2f4fb5898e2](https://github.com/nitroos-org/reactos/commit/2f4fb5898e2043ff2a15656c443eb790d26af0cd))
- Byte-range locks: per-handle enforcement, zero-length locks, FAT enforces locks ([f4a4e8a76a8](https://github.com/nitroos-org/reactos/commit/f4a4e8a76a86ab6e997f35550922d9c53eed17e2))

</details>

<details><summary>Btrfs + other fs (9 fixes)</summary>

- Ext2/3/4 and btrfs volumes are not mounted by default (their drivers stay installed and can be enabled); a damaged or crafted disk of these file systems could stop the system when attached ([92b6b9794f8](https://github.com/nitroos-org/reactos/commit/92b6b9794f86abd8d873c7804cd5c3046f530cff))
- UDF on the 32-bit system: locking a mounted volume and the eject waiter no longer stop the system (a local variable was overwritten by compiled cleanup code) ([b69af3d4ec7](https://github.com/nitroos-org/reactos/commit/b69af3d4ec7f36c0171c994fe9ca19f05f8a95fb))
- UDF: allocation-extent areas up to 64 KiB are read again (with a cap per file); a space bitmap is read only over the medium ([f8197e809f6](https://github.com/nitroos-org/reactos/commit/f8197e809f6ec8100045287a385b530cb1a90f74))
- UDF: the remaining on-disc lengths are bounded; a DVD or Blu-ray is read to its real end; files recorded with extended allocation descriptors are read ([b57f1228d49](https://github.com/nitroos-org/reactos/commit/b57f1228d49b50305df25275f7f0d5c979d0cdc7))
- The UDF driver bounds the lengths and counts it reads from a disc (partition maps, sparing tables, allocation extents, file entries, directories) ([2450ca46d80](https://github.com/nitroos-org/reactos/commit/2450ca46d8088bba08956691afa2edd5c36c338b))
- Udfs mounts plain UDF volumes, reports the size of a file opened by name, fails a mount cleanly after an exception ([d99a29f3f6c](https://github.com/nitroos-org/reactos/commit/d99a29f3f6c4d9017dcfbfaa73481fb137919d64))
- UDF discs mount on 64-bit ([faa9e972c5a](https://github.com/nitroos-org/reactos/commit/faa9e972c5aab0b97f682ed1d0d0aa576471f515))
- A directory watch on btrfs whose notification state cannot be allocated fails ([f3bd66bd26a](https://github.com/nitroos-org/reactos/commit/f3bd66bd26ab59966955c0902ed83198f8f5eba8))
- Ext2 FlushFileBuffers writes the volume's metadata (files were lost at a power cut), PathToRegion sizes its stroke counts for single point strokes, GetCharABCWidths keeps a glyph's widths, Polyline and StrokePath wrap far device coordinates, the base video pass leaves no pointer to a freed device ... ([4652541e2ad](https://github.com/nitroos-org/reactos/commit/4652541e2adfa1aec08246c9e17960daadc686a9))

</details>

<details><summary>win32k/GDI/USER (72 fixes)</summary>

- Final batch of 2026.12-1: a window's timers go with the window; system timer messages reach only their own timer; FlashWindowEx and a window destroyed meanwhile; IPv6 bind to a specific address on the 32-bit Release build; a search for one file name no longer lists the whole folder ([b87efe73d7a](https://github.com/nitroos-org/reactos/commit/b87efe73d7a7cf0ab79291c2eb4f335d887bcf21))
- A new window timer is linked into the timer list only once it is complete (a stop in win32k timer processing when the creating thread was preempted) ([5ec08c3b387](https://github.com/nitroos-org/reactos/commit/5ec08c3b3876eaa96fe56c5160acda9fb690e339))
- A window that a lower-integrity process draws into keeps its window surface (the draw is copied into it) ([59fb73dfade](https://github.com/nitroos-org/reactos/commit/59fb73dfade964fd045a3ab1cd449489be21c1ba))
- SystemParametersInfo keeps the last error; a short Unicode metrics size fails ([212f519a39c](https://github.com/nitroos-org/reactos/commit/212f519a39c9fa586e593a1b2d35e7acbac13f5c))
- A window that a lower-integrity process draws into gets no window surface (browser menus no longer show the windows behind) ([58437bfccf6](https://github.com/nitroos-org/reactos/commit/58437bfccf614cf2a7bf0aba2d916c49105d7a4b))
- SystemParametersInfoA accepts the Windows Vista size of NONCLIENTMETRICSA ([3869bbe3444](https://github.com/nitroos-org/reactos/commit/3869bbe344487222951b76256534154001825edd))
- An exception raised inside a dialog procedure reaches the process ([a8ee6f25196](https://github.com/nitroos-org/reactos/commit/a8ee6f25196601f7530fb308ec53bc3c78c7e210))
- Regions under a rotation or shear transform all four corners of every rectangle; region helper type set; tests ([60fa4800af9](https://github.com/nitroos-org/reactos/commit/60fa4800af903cf38b53ce2ddbcc806099f79020))
- Regions start with no rectangles in them; ExtCreateRegion builds the region from the rectangle list in one pass ([9de01b4c0b7](https://github.com/nitroos-org/reactos/commit/9de01b4c0b71f93636dc1567fcab3c475b61c9e9))
- Win32k does not copy a region's old rectangles into the smaller buffer of its transformed outline ([52b7359ede9](https://github.com/nitroos-org/reactos/commit/52b7359ede9d53060a7ccad97066c8b34d1a0804))
- Win32k sets up the display without needing an input desktop (stop 0x1E at boot when a display user came before the first desktop switch) ([169d5203d65](https://github.com/nitroos-org/reactos/commit/169d5203d65c865343502e1d883b18934066f833))
- Mesa: the shader disk cache is kept per trust level ([c43ce4dcda3](https://github.com/nitroos-org/reactos/commit/c43ce4dcda3d24fbf0c63387143698975a7ed338))
- The input context data of a thread that ends is freed ([e0fab248c66](https://github.com/nitroos-org/reactos/commit/e0fab248c66fa37d91d43c8c84a9778741495e9f))
- A program ended inside a menu leaves nothing behind; DragDetect waits ([3780dec7757](https://github.com/nitroos-org/reactos/commit/3780dec77579688632fe525e9452c25771ea6bd0))
- A font file load whose mapping cannot be kept fails ([93999e508a9](https://github.com/nitroos-org/reactos/commit/93999e508a90c71bbfe3fa12434d53a833eeae4e))
- A font load whose registry value name cannot be allocated fails ([112bfda0937](https://github.com/nitroos-org/reactos/commit/112bfda09374603abc181f26d114d332f7ff60e9))
- Menus a process leaves behind are freed; shell bands without their windows ([ef82167650c](https://github.com/nitroos-org/reactos/commit/ef82167650c4491dd14067ec19224191df601db2))
- GetTempFileName writes one number, a display device needs its DirectDraw state ([2cf3e403dc5](https://github.com/nitroos-org/reactos/commit/2cf3e403dc5b69614227f2134506468e5d8b6559))
- Direct2D: glyph runs from one atlas texture, drawn in batches ([8179006e3a9](https://github.com/nitroos-org/reactos/commit/8179006e3a91dc13b937e85da436fc76d465a114))
- Shell hook windows under the USER lock, temporary regions held in the thread ([9518cedb900](https://github.com/nitroos-org/reactos/commit/9518cedb900f27814d0bd3b3bf6fdcf95e666318))
- A window procedure callback that cannot be made fails the message ([9918bcfafe1](https://github.com/nitroos-org/reactos/commit/9918bcfafe11a93ed1d8a1e19fb5b0e57ccd5b3c))
- A menu popup without its state, a UNC create completed twice ([dd38adeae30](https://github.com/nitroos-org/reactos/commit/dd38adeae304659f28aa29e902a5dc4a31abce32))
- FreeType fixes: three stops when an allocation of the font driver fails ([5f50f22211f](https://github.com/nitroos-org/reactos/commit/5f50f22211f05893c835533a9755e82144584e6e))
- Direct2D: no stale brush bindings, glyph run bitmaps kept, opaque fills without blending ([062232eb25f](https://github.com/nitroos-org/reactos/commit/062232eb25f3d80b414e4b0ee3b1b5ff95087887))
- A sent message is not delivered when the receiver cannot copy its lParam ([c51d2b5ac20](https://github.com/nitroos-org/reactos/commit/c51d2b5ac20f9f7a2dec9cb8d887e29e56b1f959))
- EnumDisplaySettings no longer copies from a NULL mode buffer ([6e59780e770](https://github.com/nitroos-org/reactos/commit/6e59780e7702ff60b37a8663dfe3ffda42f41c76))
- RedrawWindow region fix: the temporary region is freed before the paint ([396b11b68ce](https://github.com/nitroos-org/reactos/commit/396b11b68cee72a00808cafb7b331bc6ad0efc95))
- Font realization cache and two callers that made a font per event ([e60de49f267](https://github.com/nitroos-org/reactos/commit/e60de49f26798da4557c5c47ab5e1d480784dccc))
- Two window-management fixes found by the window surface stress run ([1dddf938c7b](https://github.com/nitroos-org/reactos/commit/1dddf938c7b9d72b4daec2f07a18a2f46e51dfbd))
- User32 diagnostic: report the exception a dialog procedure raised ([474c9077ec0](https://github.com/nitroos-org/reactos/commit/474c9077ec00026d8e75c7f6d7b91031d9e6101c))
- Win32k fixes for failed paged pool allocations in path and region code ([d3432193560](https://github.com/nitroos-org/reactos/commit/d3432193560436a4100a5935246586922efa83d5))
- Screen DC fix for the session without the console ([a1b6033d5f2](https://github.com/nitroos-org/reactos/commit/a1b6033d5f2f893644be9153e4781aead1903e0c))
- Desktop lookup and view ownership fixes, polygon region point bound ([c5f7e7383b6](https://github.com/nitroos-org/reactos/commit/c5f7e7383b633030339e31ec8addf92e3c6f8bde))
- Direct2D: the triangles of a solid colour fill are drawn with a pixel shader that only returns the colour (3,000 fills 29 -&gt; 18 ms on the software renderer), and the Direct3D command thread does not spin while it waits on a single processor ([5505cb29013](https://github.com/nitroos-org/reactos/commit/5505cb2901374868170dd9e95947a6aa5836dd4f))
- Win32k: the WindowStations directory of every session gives programs only traverse (everyone could create any object there); window stations still go in through win32k, which accepts only a leaf name in the caller's own session directory ([c3f80f31fef](https://github.com/nitroos-org/reactos/commit/c3f80f31fefd20504f1fd5cdf673fb4a4bfa8787))
- Win32k: the screen's own bitmap handle no longer stops the system (GetBitmapBits and a pattern brush of it read a surface without bits) and does not reach the screen from a desktop without the input; a screen DC the caller does not own (the system's ... ([930c67a421a](https://github.com/nitroos-org/reactos/commit/930c67a421aef80c6b9d2a3966dbf70e10216fd9))
- A screen DC names its desktop by a serial number (a freed desktop's address is reused), a thread without a desktop reaches no screen, a DC asked for a window of another desktop and GetDIBits of the screen bitmap reach only the caller's own screen ... ([1dd5dbb4ce4](https://github.com/nitroos-org/reactos/commit/1dd5dbb4ce449ee3a41b0f831406d9d54bcf0481))
- Text drawing: ScriptIsComplex takes Latin-1 scripts from the table, ClearType text is blended four pixels at a time on amd64, a size request a face already has is not repeated, and the glyph bitmap cache keeps up to 4096 glyphs or 4 MB ... ([9a11e548ad1](https://github.com/nitroos-org/reactos/commit/9a11e548ad1c6cef4909156cf33d155ab328024f))
- The paged pool the clipboard holds is bounded and a failed SetClipboardData gives its data back (a program could make the system keep 300 MB per 300 calls without opening the clipboard); three stops under paged pool exhaustion: a new registry bin without memory for its dirty vector ... ([e049b745eef](https://github.com/nitroos-org/reactos/commit/e049b745eef827550ad3deba79f53cbca06d8f5f))
- Win32k: a class DC belongs to one class object and is never followed after it is gone (a CS_CLASSDC class used its DC after the thread of its first window had ended: use after free; later windows of the class got no DC) ([296fc32891f](https://github.com/nitroos-org/reactos/commit/296fc32891f0651cdafc430266388adc20012d29))
- Win32k: ChangeDisplaySettings refuses a mode the display does not list, for a real change as for a test (a 32-bit program asking for 8 or 16 bits gets the listed resolution at the display's depth); Setup keeps the display's depth when the answer file asks for one that is not listed ([0f80e3c047b](https://github.com/nitroos-org/reactos/commit/0f80e3c047ba0eceb23d8e7ba771285afa24db26))
- Win32k: a screen DC of a desktop that does not have the input neither reads nor draws on the screen (a program on the default desktop could read and draw over the logon, lock and prompt desktops); the read fails ([0c849b8934e](https://github.com/nitroos-org/reactos/commit/0c849b8934ee611acf1abff655e5ddc506ca496a))
- A polygon that reaches far above the clip is stepped to the first row inside it (a fill could take a second per call) and its coordinates wrap to 28 bits; an adapter that fails to start leaves no device map entry or display link; virtio-scsi sends no second reset while the first is in flight ([12cbfa28001](https://github.com/nitroos-org/reactos/commit/12cbfa2800187b64d3a842d34a98ca8e0587bc16))
- Win32k: the surface of a window is reached only from the window's own desktop (a DC or PrintWindow from another desktop read and drew what a covered or hidden desktop showed); a DC that changes owner keeps its default brush and pen ([0a64ae46190](https://github.com/nitroos-org/reactos/commit/0a64ae46190fa5cbade483c65f374157b54ffb75))
- Win32k: window surfaces are the behaviour on amd64 (every top-level window draws into a surface of its own; what a window uncovers is shown from the surfaces below without a repaint); a burst of scrolls is shown once per frame; a raised window shows only what it does not have to paint ... ([bb5d85b9cdd](https://github.com/nitroos-org/reactos/commit/bb5d85b9cddbc9ad7e7334e6c08137010b3c8fd2))
- Win32k: the input devices are freed at shutdown only after the completion routines of their reads ran (a use after free at shutdown under load) ([e6833b57675](https://github.com/nitroos-org/reactos/commit/e6833b57675836890d20e6cee51472d87518880a))
- Win32k: freeing a window looks for owned windows only when it has owned one (window destroy back to its earlier cost) ([a35df67857e](https://github.com/nitroos-org/reactos/commit/a35df67857e402aa06c9262bdf2ad968022048b9))
- Win32k: child windows nest at most 50 levels deep and SetParent refuses a parent that became a descendant while the window was hidden, both (a deep or looped window tree overflowed the kernel stack); the default window procedure keeps the parent it asks about the cursor ([69227f28125](https://github.com/nitroos-org/reactos/commit/69227f2812523e0694fd76710a583a494ce794ef))
- Two buffer overruns in text shaping with right-to-left and surrogate text, no kerning positions for runs without glyph indices, a lock around the font engine in DirectWrite, a thread made by RtlCreateUserThread on x86 that returns ends cleanly ... ([1ac2761b98a](https://github.com/nitroos-org/reactos/commit/1ac2761b98aad1dda1de3a4e4880783491b3cd81))
- Per-process GDI and USER handle quotas and the limit of 10000 messages posted to one thread; the package entry of an AppContainer token lifts the mandatory label only up to Medium; a delay-loaded function keeps its floating-point arguments on amd64 ... ([7a9d15640aa](https://github.com/nitroos-org/reactos/commit/7a9d15640aa8fbfa669a0bac58d6af6a878b436b))
- Win32k, imm32 and uxtheme: a desktop is kept while an object in its heap lives, a freed window is taken away as owner, active, focus and capture window, sent-message and broadcast buffers are held across callbacks, the IME window and input context data are kept while in use ... ([2e4567ace32](https://github.com/nitroos-org/reactos/commit/2e4567ace321b610e18cdebdcc5873b808b8d020))
- Win32k: EnumDisplaySettings copies the mode while the mode list cannot be freed (two programs enumerating display modes at once could crash the system, seen as a bug check shortly after the desktop started) ([40e9f8f4221](https://github.com/nitroos-org/reactos/commit/40e9f8f4221d8cb89c6980c7db1d8cd7cb00c0fa))
- Win32k follow-ups: sent-message copies, hook names and window names are held across callbacks, the keyboard layout walk holds the IME window, the heap and message window of a deleted desktop are freed, a parent or owner on another desktop is refused ([16f5c088aec](https://github.com/nitroos-org/reactos/commit/16f5c088aec743729bf7777cf032db057018da56))
- Win32k callback lifetimes: windows, queues, hooks and pool blocks held across callbacks to user mode, with 18 test rows ([7d3517483d9](https://github.com/nitroos-org/reactos/commit/7d3517483d9397a1d33ffa3e928200b4dd74f730))
- SetSystemCursor of an existing system cursor takes the cursor's data, the per-user recycle bin folder is created for its owner only, 32-bit programs get their known DLLs from SysWOW64, the first instance of an RPC endpoint's pipe is exclusive and carries the endpoint's descriptor ... ([3c331c66efc](https://github.com/nitroos-org/reactos/commit/3c331c66efccbc22f15055773f87ede62589c13f))
- WM_GETTEXT sent to an edit control of another process gives its text ([8b922f2d99c](https://github.com/nitroos-org/reactos/commit/8b922f2d99c4aa394f196e0957190a8d3f7126d4))
- SendInput counts as the last input for GetLastInputInfo ([3ace13c038f](https://github.com/nitroos-org/reactos/commit/3ace13c038f32b1acbe040edd3bd1b3d6564c8db))
- Win32k holds the windows of other threads across the activation callbacks and checks the focus window and the queue again after them (use-after-free when the thread of an owned window ends) ([1eaf58fd392](https://github.com/nitroos-org/reactos/commit/1eaf58fd39265aa11ef5be24b6b9be4f62505a0f))
- An animated cursor without frames is no longer dereferenced, SPI_SETDESKWALLPAPER result, ExtractIcon of animated cursor files, activation back after the Start menu closes, nslookup TCP retry, UEFI Setup last page ([b2c213283cf](https://github.com/nitroos-org/reactos/commit/b2c213283cf722594b81684355c632b03c154b44))
- The keyboard, hot keys and key state stay with the desktop that has the input: nothing typed on the logon desktops reaches a program of another desktop; ordinary desktops ([1d9febf0626](https://github.com/nitroos-org/reactos/commit/1d9febf0626067f24def39c98f37c9917c1c21fa))
- Animated cursor chunk walk bounded, icon and cursor image sizes in 64 bits, wallpaper file opened with the caller's access, run length SetDIBitsToDevice placement, first frame of an animated cursor drawn, 4 bpp odd left edge test ([cd4e6353071](https://github.com/nitroos-org/reactos/commit/cd4e6353071a614a3802c8de6c3c3956b21f9099))
- The bitmap size checks: row and image sizes in 64 bits, sizes that cannot be represented are refused ([9eeac062d57](https://github.com/nitroos-org/reactos/commit/9eeac062d5742ebe3d46e67a941eba1efee89f4f))
- The job object UI restrictions: win32k enforces the eight UI limits at the time of the call ([19360e7bc50](https://github.com/nitroos-org/reactos/commit/19360e7bc504e678b5726cbad13e9296e45d4499))
- A window stays referenced across SetWindowRgn, region and window DC leaks ([4f460230ad2](https://github.com/nitroos-org/reactos/commit/4f460230ad2420797e7c2c0e07e0a032fd171d3b))
- Two savings in text shaping: no bidi pass for plain left-to-right text, a table for the script of the first 256 characters ([bb471be4a79](https://github.com/nitroos-org/reactos/commit/bb471be4a798394404e70384403d30222ccbb248))
- The character index cache of the font engine: measuring and drawing text look a character up once per face ([2bff319ba9c](https://github.com/nitroos-org/reactos/commit/2bff319ba9c0c68cd4ca3c3cd8e010668168bdf8))
- The clipboard work: image formats, delayed formats of a destroyed owner, viewer chain, text by locale, handle rules, size checks ([079db38f764](https://github.com/nitroos-org/reactos/commit/079db38f76435c668031a166ef97d67137813fae))
- CS_SAVEBITS: restore what a popup covered when it is hidden ([4924e7eae6d](https://github.com/nitroos-org/reactos/commit/4924e7eae6d7223fa8e2ffdaa8727e0f27149f1b))
- User32: GetMessageA and PeekMessageA no longer sign-extend WM_CHAR of the upper half of the code page ([f321517177d](https://github.com/nitroos-org/reactos/commit/f321517177db223370094f32835a680805e55c0b))
- Gdi32: GetDIBits asks for a color table only when the bitmap has one (MaskBlt in metafiles) ([40e8f02ae66](https://github.com/nitroos-org/reactos/commit/40e8f02ae6636842f2535687477aac12b86bfd84))
- Win32k: hiding the caret does not set the last error (TrackPopupMenu) ([5007f666014](https://github.com/nitroos-org/reactos/commit/5007f6660148a2cf2614d443404da45c4fb93142))
- Edit control fixes after the Wine sync: no text from a destroyed control; GetCharWidthInfo implemented (margins of CJK fonts) ([f96f4d6c178](https://github.com/nitroos-org/reactos/commit/f96f4d6c17868c00db2fb5c4999202a9e105b793))

</details>

<details><summary>Console/csrss (5 fixes)</summary>

- Cmd and xcopy questions read a redirected answer and never wait on a console that is not there ([5bde3076715](https://github.com/nitroos-org/reactos/commit/5bde3076715ca60ad7d40254c16bfadf5be955da))
- The console server takes a lock for its one-time window setup (two console programs started at the same moment: one ended with c0000142), and the firewall service learns of IPv6 address changes by notification as it does of IPv4 ones ([dedb76c7945](https://github.com/nitroos-org/reactos/commit/dedb76c7945189209523af46ca704fa801e32356))
- CSRSS opens the input desktop with its granted access (logoff assertion pDeskInfo NULL, Release logoff hang) ([2dc3ee7e47a](https://github.com/nitroos-org/reactos/commit/2dc3ee7e47aa933d0cec04ffde57eb359da8ffa9))
- CancelIoEx ends a read blocked on a console input handle ([8f2fc6c972a](https://github.com/nitroos-org/reactos/commit/8f2fc6c972a35fe97894e6da6e766b6c8d783f0a))
- The cell is as wide as the glyphs advance ([ad4fb9ec430](https://github.com/nitroos-org/reactos/commit/ad4fb9ec43058383449520c9e364cfb648dda461))

</details>

<details><summary>WoW64 (7 fixes)</summary>

- A 32-bit program maps a view at any 64 KB boundary ([dbcc84d58fa](https://github.com/nitroos-org/reactos/commit/dbcc84d58fa0e1972ca72fb62448451acea9ea29))
- 32-bit threads: a single step across a system call is kept, and a context read during an exception delivery is answered ([b93fe43c050](https://github.com/nitroos-org/reactos/commit/b93fe43c0505ba29f2370fa7949176932bb430fe))
- The address of a breakpoint exception is set once, at the trap; second chance of a raised 32-bit breakpoint ([56ed7c3f47a](https://github.com/nitroos-org/reactos/commit/56ed7c3f47ad70f308e7e2b9e61c1bfc5c00965e))
- A 32-bit program may pass a 2-byte aligned accelerator array; checked builds name every swallowed fault of a callback procedure ([a6706406b03](https://github.com/nitroos-org/reactos/commit/a6706406b039b55bf7c2669ac49714502bf5d739))
- The context of a 32-bit thread inside a system call; exception dispatch as one step ([e002a5c0b99](https://github.com/nitroos-org/reactos/commit/e002a5c0b990691589673ee68b695e134db846b6))
- WoW64 fix: 32-bit RaiseException dispatches with the extended processor state ([aba1e56613d](https://github.com/nitroos-org/reactos/commit/aba1e56613db9e92f487520a248ee9880e04e8ce))
- Registry view fix: view selectors of native 64-bit system call callers are ignored ([c39e9a8c6ce](https://github.com/nitroos-org/reactos/commit/c39e9a8c6ce400da68b4fa7cf6bf89cfdd23a320))

</details>

<details><summary>Networking (72 fixes)</summary>

- IPV6_V6ONLY on an IPv4 socket takes a full-size value again; the 32-bit programs of the 64-bit system show the release version; a stray development note is removed from the source root ([4b545267a74](https://github.com/nitroos-org/reactos/commit/4b545267a74a224248cb75aca8e02deeb41dfed4))
- Loopback: many local connections sending small pieces are no longer reset after about 20 seconds or left hanging (the loopback queue holds TCP data back instead of dropping it), over IPv4 and IPv6 ([ca89d53e028](https://github.com/nitroos-org/reactos/commit/ca89d53e028e835cab38b35d9730a6afe6ec6be9))
- TCP urgent data keeps its place in the stream (and no longer recurses in the kernel); IPv6 loopback reopens from TIME-WAIT and refuses on a full backlog as IPv4 does ([57c834a7fc6](https://github.com/nitroos-org/reactos/commit/57c834a7fc62b6ab31d2a9cc253d5a59d76cb032))
- Netkvm waits for the device's answer to each control command (a virtio-net adapter could be left receiving nothing after a boot) ([20d1379131f](https://github.com/nitroos-org/reactos/commit/20d1379131f358b377d95ccebe3acf9a3fc0f111))
- A refused socket create frees its buffer once; Task Manager keeps its data when a refresh fails ([6e864871636](https://github.com/nitroos-org/reactos/commit/6e8648716368dd3b3e2ab42097f4e589a8337f12))
- RPC servers act only on the handle a client really holds ([618fa0f82ea](https://github.com/nitroos-org/reactos/commit/618fa0f82ea8bce7292658dc1e5b8da547c8dcd7))
- TCP urgent data: MSG_OOB, the exception set of select, SIOCATMARK, SO_OOBINLINE ([9ff57344f6f](https://github.com/nitroos-org/reactos/commit/9ff57344f6f216f873b6d67b0fe164488999bafd))
- No refusal while the accept queue has room ([819c2d93db8](https://github.com/nitroos-org/reactos/commit/819c2d93db87620d9bbc29d09603c17ef9bb1861))
- IPv6 connect port choice and a service screen DC test ([55a17eb32ec](https://github.com/nitroos-org/reactos/commit/55a17eb32ec13fafc5c365e45520dc9ef1738e2b))
- CancelIoEx of an overlapped TransmitFile ([d9ef6db22c2](https://github.com/nitroos-org/reactos/commit/d9ef6db22c297a46788abf69f56f941f4f1e9744))
- AFD send window fix: overlapped stream sends complete and keep their order ([6276830ebce](https://github.com/nitroos-org/reactos/commit/6276830ebcea3732a572fcd480be037edb2b43e8))
- The last switches of our own go: IPv6 is controlled by the Windows value DisabledComponents only (the Ipv6Enable value is no longer read), the framebuffer mapping override is removed, and the pager, thread-lock, SMB engine ... ([cc5d455f994](https://github.com/nitroos-org/reactos/commit/cc5d455f9947066dd3158d2d7c4ee1d1a5c66fcc))
- Network: TransmitFile completes when its data is with a peer on this machine (the loopback worker completes the last send after delivery; the timed wait in msafd is removed) ([5e9708f3f51](https://github.com/nitroos-org/reactos/commit/5e9708f3f51505503be78401fafe8200cbe9b812))
- An address or route change completes only the requests that were waiting when it happened (a waiter that queued again at once was completed in a loop: the firewall service spun in some boots) ... ([43f85f49604](https://github.com/nitroos-org/reactos/commit/43f85f49604e55d93878809140994912f0e5889f))
- SMB client: the cancel of a waiting byte-range lock is not lost (the cancel mark could be written away on the way to the mini-redirector, a lock not yet sent was skipped by the cleanup of its handle), a lock granted after the cleanup is released at the server ... ([473a477c361](https://github.com/nitroos-org/reactos/commit/473a477c3618fd8e87884212b9b1ad594ebdb7e9))
- A recv returns what is queued up to its buffer (a loopback exchange of 64 MB stalled), a test of the firewall filter's contract, the NTFS shim drops its unread allocation accounting ([ae1ddb50765](https://github.com/nitroos-org/reactos/commit/ae1ddb50765e8f441d70daaba760e84b51f9670f))
- The PCnet driver loads its multicast filter with the chip suspended (frames in the rings were dropped), ChangeDisplaySettings with CDS_TEST refuses a mode the display does not list ([281e6c8a545](https://github.com/nitroos-org/reactos/commit/281e6c8a545dbac285341f2f4e5f21c2324b23f9))
- NE2000 transmit ring wrap and receive filter, an interface whose cable is out reported, string comparison skips the equal start, debug prints of 32-bit programs on amd64 reach the debugger, wide-pen arcs round on amd64 as on i386, win32k does not start without its display timer ... ([c1791bcff75](https://github.com/nitroos-org/reactos/commit/c1791bcff7590d97f6517e76638ce18c2ae5c69b))
- Network: Resolve-DnsName lists AAAA records first (Test-NetConnection by name in IPv6-only networks); SMB client: the lost session is named when connecting again, the requests of a connection keep their order (missed change notifications), a read beyond the end of file fails ... ([75063519d50](https://github.com/nitroos-org/reactos/commit/75063519d507bffb12406330b2214d8be62b8bb1))
- Network and locks: the TCP handshake checks the sequence number of its final ACK (upstream lwIP), an ICMP echo to a neighbour that does not answer waits and reports, byte-range locks: a shared lock inside the owner's exclusive lock and a wrapping range, ping statistics text ([b083f139a51](https://github.com/nitroos-org/reactos/commit/b083f139a51801d4b32f09ba7325488b859ef91d))
- SMB client: byte-range locks go to the server, a UNC open that waits for a server can be cancelled and times out, directory change notifications on a share (Explorer shows files another computer creates) ([a6b58138d07](https://github.com/nitroos-org/reactos/commit/a6b58138d0730a61055a91f4d76e720ee978f3b9))
- Networking and logon: the DHCP client finds its adapter by the interface name and the interface row describes the adapter, FD_WRITE is posted again only after a short send, a socket made from a duplicate keeps its source's state, an overlapped send that fits completes at once ... ([9bbc72838a8](https://github.com/nitroos-org/reactos/commit/9bbc72838a8282359912ceaf44193a474b5d0404))
- The SMB client is always available (the ClientEnabled switch is removed; nothing listens and nothing starts until a share is used), a connection attempt to a silent server ends after 20 seconds, and an NTLM challenge without target info or asking for the LM session key gets no answer ([fb309e148a0](https://github.com/nitroos-org/reactos/commit/fb309e148a0f297715d4881637a04d404fadf002))
- Select() takes as many sockets as the caller's sets carry, services are told about a shutdown (SERVICE_CONTROL_SHUTDOWN), the HD Audio function group needs no driver, the reported commit limit is the one the caller can charge ... ([9fdf9b1fb40](https://github.com/nitroos-org/reactos/commit/9fdf9b1fb40b170b8ebfdf03b088ebc31c63add3))
- IGMPv3 reports a source change inside INCLUDE mode with ALLOW and BLOCK records ([80920e1ce11](https://github.com/nitroos-org/reactos/commit/80920e1ce11094d203a29a5769ade724aca2e048))
- The ephemeral UDP ports of every start begin at a random port ([3785cceae76](https://github.com/nitroos-org/reactos/commit/3785cceae76230f35422b8ff2af3479fd4b48cd2))
- Ncalrpc takes NTLM and the default authentication service only ([8ef8b7a049c](https://github.com/nitroos-org/reactos/commit/8ef8b7a049ca9d23165a78ea97941f9d3e016e99))
- TCP follow-ups: the receive queue of an adapter sized by memory, random ephemeral port start and RFC 6528 initial sequence numbers, a refused connection attempt retried ([a448876b057](https://github.com/nitroos-org/reactos/commit/a448876b057d90848cafff1ba8c3cf65824944db))
- TCP gives up on unacknowledged data after 19 s with a reset, also when the route is gone ([0272ee28e2b](https://github.com/nitroos-org/reactos/commit/0272ee28e2badccd4c4b46d8eb23fe77cf01939e))
- TCP loss recovery: SACK offered and used, partial acknowledgements retransmit the next hole, bounded out-of-order queue, receive window underflow fixes from upstream lwIP ([c66a4e14c6e](https://github.com/nitroos-org/reactos/commit/c66a4e14c6e8300348f62e59d7d9cb2b74fbc10a))
- RpcBindingSetAuthInfo statuses for unknown services and levels, and an ncalrpc server refuses an authentication service that no client can name ([c2b0681d740](https://github.com/nitroos-org/reactos/commit/c2b0681d740561ab3bca76239f3b0f29a984117f))
- Four small fixes: nslookup errors and its source port, the identity history of coordinate transforms, the descriptors of the IP devices ([0df13e98b85](https://github.com/nitroos-org/reactos/commit/0df13e98b85084317e6d0592d978598edd6babc6))
- The dc21x4 setup frame filter type fix and the Hyper-V devices that need no driver ([567fa1095bc](https://github.com/nitroos-org/reactos/commit/567fa1095bc9551c4a873725ed939e326ff6d3b5))
- Nslookup asks for both address families, open devices give Everyone read, write and execute only, coordinate transform mode 2, interface metric from a 64-bit link speed ([3b2a9ebb3cf](https://github.com/nitroos-org/reactos/commit/3b2a9ebb3cfface6e8d6e5ae51b18283b9c0e038))
- Logon after an expired password, half-installed PowerShell detection, diskpart delete and set id writing the table, MUP prefix table walk, ARC names with an unopenable CD, automatic interface metric ([2ea14de019e](https://github.com/nitroos-org/reactos/commit/2ea14de019e1c98d509095c06618a098e16a8af3))
- Keeping addresses over a link drop, the DHCP lease check after it, connect timeouts, WSAConnectByName and IPv6 neighbour fidelity ([b75ab6a36b6](https://github.com/nitroos-org/reactos/commit/b75ab6a36b68e03962065a10173f584ffb8471ff))
- IPv4 multicast and IGMP: multicast datagrams go to the group address with the multicast TTL, IGMPv3 membership reports with v2/v1 compatibility, one wake-up per IPv6 address change ([5184dd74904](https://github.com/nitroos-org/reactos/commit/5184dd7490476cbf49113cc910a44a51411b1d16))
- Ws2_32 detach order: ws2help is torn down after ws2_32 on process detach (FreeLibrary hang of DLLs that call WSACleanup on detach; four minute stall in Setup) ([1c916385564](https://github.com/nitroos-org/reactos/commit/1c9163855640df5d63f9c4af5f579ea22708cbd7))
- SMB client credential rules, error codes and net use options; fail fast when the engine cannot start ([366ea66dbf8](https://github.com/nitroos-org/reactos/commit/366ea66dbf8ee6d3099c22adc300fff48526948d))
- The socket event rules: FD_CLOSE with unread data, FD_WRITE re-arm, poll bits after a reset ([39b0ede3f6b](https://github.com/nitroos-org/reactos/commit/39b0ede3f6bc8bd92846f64a4e194ab6bd5e2f39))
- The NTLM server's handling of NEGOTIATE shapes ([5dbda72c1ec](https://github.com/nitroos-org/reactos/commit/5dbda72c1ecba4ebac37caf9070cd6232c874378))
- The FD_CLOSE error code after a reset ([28589559329](https://github.com/nitroos-org/reactos/commit/285895593297b0e5ac36b8410aa23093f16f8f4a))
- The NetWkstaUserGetInfo field values ([1eb7f1caacd](https://github.com/nitroos-org/reactos/commit/1eb7f1caacd32f4ffc6fb8fba909a1137c42fc24))
- The NTLM server policy: unoffered flags, channel bindings, timestamp ([2b5ac1cbd71](https://github.com/nitroos-org/reactos/commit/2b5ac1cbd713d408dd6387af3e836e7c2bba9fec))
- The SMB client's network provider, net use, Map Network Drive, explicit credentials and demand start (client off by default) ([6692d698b7d](https://github.com/nitroos-org/reactos/commit/6692d698b7da14a943602f297cdd97b1645e8ffe))
- The FCB of the FCB table's null entry is taken from its table entry ([b92fb508ad8](https://github.com/nitroos-org/reactos/commit/b92fb508ad8f5d607cdb201a7948b42f340981a4))
- The rdbss byte-range lock changes: no wait in the posted worker, cancel fixes, with their review fixes ([494e9239c08](https://github.com/nitroos-org/reactos/commit/494e9239c081f1c709281c388f4cd3dfd0c7b5b1))
- The filtered token for the SMB engine ([24adeb4479e](https://github.com/nitroos-org/reactos/commit/24adeb4479ebb500d100ea2859df9032e3eea734))
- The NTLM client fields as sent them ([9628ba99a72](https://github.com/nitroos-org/reactos/commit/9628ba99a72f487167ac5dee19cc9b5cba2c61a8))
- The SMB redirector budget, refused-reply and logoff fixes ([021e4eed743](https://github.com/nitroos-org/reactos/commit/021e4eed7434142aae9c283e8954493669438ac9))
- The ws2_32 load/unload fix: clean up on FreeLibrary, nothing to undo after a failed attach ([cb31969f136](https://github.com/nitroos-org/reactos/commit/cb31969f13678ab2e017a1f8d50a0605b091a40c))
- The rdbss/rxce completion for disk mini-redirectors with its review fixes ([5dc2ef3e7f6](https://github.com/nitroos-org/reactos/commit/5dc2ef3e7f67a329b510b8503362b0b9f0dfffea))
- The TCP close fixes: reset on a close with unread data, a peer's reset after its FIN fails the socket ([1214d89032c](https://github.com/nitroos-org/reactos/commit/1214d89032cb66da4672576bb153e37fafa65e85))
- The SMB client engine service (installed stopped, demand start, nothing starts it) ([ad01416e445](https://github.com/nitroos-org/reactos/commit/ad01416e44510fd32e0b2a844724678df726702d))
- The NTLM server fix: accept the AUTHENTICATE of network level authentication clients, check channel bindings the application gives ([ec5cc8b0698](https://github.com/nitroos-org/reactos/commit/ec5cc8b0698f40a52437c73808df206aeaf37731))
- The MUP provider fixes, the SMB mini-redirector (demand start, not started by anything) and its tests ([3688027e47d](https://github.com/nitroos-org/reactos/commit/3688027e47db4dbd4762ad969dfd125e8c063c29))
- Fwpuclnt.dll: the Windows Filtering Platform client API with an engine that holds no filters ([332029df018](https://github.com/nitroos-org/reactos/commit/332029df018a69b63a3d7d993eba5799738208c3))
- SSPI for .NET NegotiateStream: Unicode flag on encoded identities, NTLM DecryptMessage reads a stream buffer ([2fddcbc4ddc](https://github.com/nitroos-org/reactos/commit/2fddcbc4ddcf8f456b23bfd727d31fc71f64974b))
- Winsock: accepted sockets inherit the listener's options; SO_KEEPALIVE and SO_DONTROUTE can be read ([5950e1ad1ba](https://github.com/nitroos-org/reactos/commit/5950e1ad1baa0840065332ae6512616550543914))
- Libsmb2 (LGPL, upstream d6a364f0b17d) as the user-mode SMB2/3 engine library: SSPI authentication, bcrypt crypto, hardened against hostile servers ([714d25fba1b](https://github.com/nitroos-org/reactos/commit/714d25fba1bb58381404ca3bd863790c2761c5a5))
- Negotiate and NTLM follow-ups: tokens in pieces are bounded and never mix with raw NTLM, statuses of a wrong MIC, a context used by two calls at once fails safely ([15b8314df46](https://github.com/nitroos-org/reactos/commit/15b8314df465110530eff0f93036e014837afd7f))
- NTLM: EncryptMessage and DecryptMessage when sealing was not negotiated ([63ceaeac874](https://github.com/nitroos-org/reactos/commit/63ceaeac87405dd05c6198e53f9e6316dbe3c5c1))
- Tcpip: a connection gets the TCP options its socket set before it existed (TCP_NODELAY before connect, listener options on accept) ([f249038e21e](https://github.com/nitroos-org/reactos/commit/f249038e21ef1546f431442d1fd9052e3505c971))
- Tcpip: IPv6 TCP segments reach TCP in arrival order (IPv6 downloads no longer retransmit) ([12713dd225e](https://github.com/nitroos-org/reactos/commit/12713dd225e66f8173dd6c23b3090717f89b3718))
- SPNEGO in the Negotiate package (client and server) with NTLM hardening: whole signature checked, failed contexts end, package loading is thread-safe ([5e47c7c8d9a](https://github.com/nitroos-org/reactos/commit/5e47c7c8d9a0d0e4bf6480ea9a77dd11e6c4b5de))
- Tcpip: connection option setters use the PCB under the core lock ([044734537e7](https://github.com/nitroos-org/reactos/commit/044734537e75f2138bbceeaaa04c6d3fe0c804aa))
- Name resolution of &lt;address&gt;.ipv6-literal.net names (GetAddrInfo family and DnsQuery, no query on the wire) ([1e5871356ae](https://github.com/nitroos-org/reactos/commit/1e5871356ae511ac983b73a7304bca03210bb5b1))
- MLDv2 listener reports with source filters and the MCAST_* socket options ([9569a0b3cee](https://github.com/nitroos-org/reactos/commit/9569a0b3cee0692b67ed97312d5e7e01c8d7208d))
- Duplicate address retry on link-up, unsolicited Neighbor Advertisements and standard-user DHCPv6 renew/release ([0ac95c7a03a](https://github.com/nitroos-org/reactos/commit/0ac95c7a03a0d9f2571fef5d283a72e5d5823eb4))
- The router advertisement follow-ups: shared router table, route information options, preferences per link ([6d0cf206eeb](https://github.com/nitroos-org/reactos/commit/6d0cf206eeb251921a6ff91bf18f7b8e66f84114))
- Unscoped link-local IPv6 sends, netsh interface set/show interface and the NetAdapter cmdlets ([6e11a71be8a](https://github.com/nitroos-org/reactos/commit/6e11a71be8accb7a97e0dbcb6e89ac2c35777b48))
- The IPv6 source selection follow-ups: multicast scope, dotted IPv4 tail, over-long PrefixPolicies ([78ec9878ff2](https://github.com/nitroos-org/reactos/commit/78ec9878ff285af1fdda9560d5e355c63a4e8703))

</details>

<details><summary>Storage/USB/PnP/drivers (33 fixes)</summary>

- The chain of extended boot records of an MBR disk is followed with a bound, in the kernel and in the boot loader; a chain that comes back no longer hangs the system ([03b9c6ebbe2](https://github.com/nitroos-org/reactos/commit/03b9c6ebbe2705246cfcf47b28f064596f2b7708))
- Transfers and trims through a partition stay inside the partition ([26b2505293b](https://github.com/nitroos-org/reactos/commit/26b2505293b7f21fb7ac9af7f911d9beefa202e5))
- The class module reference of a bind is released ([3beb2c8d820](https://github.com/nitroos-org/reactos/commit/3beb2c8d82006977af9c7708b583ddd0a9ae05c9))
- A request held back for the adapter is issued once, to its own unit ([efe26fe580d](https://github.com/nitroos-org/reactos/commit/efe26fe580d6040f2f8722848308a2f0e33ded62))
- A method result that does not fit reports only the header ([9787aed7258](https://github.com/nitroos-org/reactos/commit/9787aed7258f83577c9d9929e0782bb6135fcda6))
- A class bind fails cleanly when the class library cannot be loaded ([7bb108987f9](https://github.com/nitroos-org/reactos/commit/7bb108987f95a1e5ee52b9eb3f18f4ecacb6b0d1))
- Only storage miniports of present devices are loaded with the boot drivers ([2f7b83d5e65](https://github.com/nitroos-org/reactos/commit/2f7b83d5e65ac53dba4119808708525e7eee7c7a))
- Connecting a drive letter the caller may not look up returns that error, not already assigned ([75f0c38b5f5](https://github.com/nitroos-org/reactos/commit/75f0c38b5f55e9a28abf50893414f754ccf27523))
- Volumes and registry: folder mount points are listed after a restart (the NTFS driver opens its reparse point index; FindFirstVolumeMountPoint and its companions), diskpart online volume and offline volume, the Perflib language keys answer with the predefined handle ([9d0edbcbc21](https://github.com/nitroos-org/reactos/commit/9d0edbcbc2186d53db57b98bed386e74ca124bb2))
- Volumes: folder mount points are recorded and listed (the mount point database was never created), a pool overflow when the System Volume Information folder's descriptor is checked, volumes have an offline state ([f7686e7c723](https://github.com/nitroos-org/reactos/commit/f7686e7c723e2dc4a0ace09821c0b3c2390c7c71))
- Virtio-gpu: one frame buffer stays in place for the life of the device (desktop pixels were written into freed pool memory after a mode change), device answers are checked ([8172ee8eeae](https://github.com/nitroos-org/reactos/commit/8172ee8eeaec78eb672b865948f8ace6bc21a8e0))
- Disks and volumes: a GPT disk takes part in the drive letter order, mountvol, disk request timeout of 60 seconds ([7a5726379eb](https://github.com/nitroos-org/reactos/commit/7a5726379eb6df5de6cc0042f4264ebb7906e0a1))
- The 53C8xx miniport recovers from a stalled host disk (a reset ends the command with BUSY), the VirtualBox LSI Logic parallel controller (LSI53C1030) is driven by the Fusion-MPT miniport, bochs-display with SeaBIOS starts on amd64 (the loader loads its GDT again) ... ([cd8451d36ba](https://github.com/nitroos-org/reactos/commit/cd8451d36bac6e923e90ce4a0ee5cf6296acaf23))
- The ACPI TPM 2.0 device and the VirtIO serial controller need no driver (no hardware wizard on the Proxmox Windows 11 preset, with QXL and on plain QEMU) ([d45784ee853](https://github.com/nitroos-org/reactos/commit/d45784ee8538e6bde4949271c6f04a478d5b9e9c))
- Two SCSI miniports for controllers that hypervisors offer: LSI MegaRAID SAS (1078 and 2108) and LSI Logic 53C895A/53C810 (the default controller of older Proxmox templates); Setup finds a disk on them ([56a8562f4f3](https://github.com/nitroos-org/reactos/commit/56a8562f4f32dbb14ad252bbb5c51f887381cae8))
- Scsiport map registers of a completed request and a second adapter of one miniport, UEFI boot driver loading time, cursor object leaks and DestroyCursor of the current cursor, non-blocking connect without a free port, DNS follow-ups, rtl8139 under QEMU user networking ([4b7cf185e8e](https://github.com/nitroos-org/reactos/commit/4b7cf185e8e9fced7f152b01eb809f58a15a8906))
- Two drivers for devices VMware gives a new machine: a miniport for the LSI Logic Fusion-MPT SAS controller and an NDIS miniport for the vmxnet3 network adapter ([449c5957cda](https://github.com/nitroos-org/reactos/commit/449c5957cda98875c8ffa229edd7f68068d268ff))
- Diskpart options, error levels and argument checks ([873f491a4db](https://github.com/nitroos-org/reactos/commit/873f491a4dba2967235bd4c8d7a4588cdf2d575b))
- Hypervisor devices: a miniport for the VMware paravirtual SCSI controller, the Intel 82574 (e1000e) family in the e1000 driver, the composite battery starts without a battery interface ([0481525c62e](https://github.com/nitroos-org/reactos/commit/0481525c62ecb8362592ce33adfe3046199811d0))
- Two fixes for virtual machines: devices that need no driver get none, a machine without an I/O APIC gets the uniprocessor ACPI HAL ([a9a06c4fb90](https://github.com/nitroos-org/reactos/commit/a9a06c4fb904aaa756d8ed0fe2f0038562282794))
- The diskpart follow-ups: unreliable tables, options that are not implemented, offset=, and further DiskPart behaviour ([7934f88220d](https://github.com/nitroos-org/reactos/commit/7934f88220d28bbe04808ded270416a831e646e7))
- Diskpart finding free space by offset and never writing an overlapping partition table ([0e22227e04f](https://github.com/nitroos-org/reactos/commit/0e22227e04f89ba244f0fb4aba2ff094c8feb893))
- Storport: SRB extensions are physically contiguous (VirtIO SCSI hang and VirtIO Block I/O errors under load); the StartIo and DPC spin locks are real ([1bd83eff50d](https://github.com/nitroos-org/reactos/commit/1bd83eff50d059206f9387c6123ad1847f3db013))
- Pnp root enumeration: the firmware mapper runs before the first root enumeration (PS/2 keyboard and mouse without ACPI) ([1b8874ac07c](https://github.com/nitroos-org/reactos/commit/1b8874ac07cb2e4cf15d0f994e63f48922db7e69))
- I8042prt: fail a packet when no interrupt is connected (bugcheck at first boot on a machine without ACPI) ([87c0906a91b](https://github.com/nitroos-org/reactos/commit/87c0906a91b75543bde4083776b3c6dfa7661c2a))
- VirtIO storage: VirtIO SCSI and VirtIO Block as system disks (storport fixes, vioscsi and viostor imports, boot and Setup support) ([0fffaaa7bb2](https://github.com/nitroos-org/reactos/commit/0fffaaa7bb2a07fce8016c3e942f7382cfe45032))
- Usb-keyboard-setup: USB keyboards in Setup and on xHCI (HID unique ids, power-down order children first, chipset reset without a keyboard controller, USB 3 stack bound to xHCI, indicators, key repeat) ([ce943e4ce2d](https://github.com/nitroos-org/reactos/commit/ce943e4ce2d061a5626c019ad0f98e91a8aa1e98))
- GetDriveType for subst drives ([1fc1a67fafd](https://github.com/nitroos-org/reactos/commit/1fc1a67fafddbee14f47b6235f5668854056092e))
- The AHCI fix: 64-bit ports allocate their DMA memory above 16 MB ([caca57f5645](https://github.com/nitroos-org/reactos/commit/caca57f56458d74b0f0e95db2c35e59db548be1d))
- The diskpart volume order with optical drives first ([6841e90efb5](https://github.com/nitroos-org/reactos/commit/6841e90efb59ff2766ba0a9b7a7f8af02d8b24ec))
- List the volumes in a fixed order ([da2878bb921](https://github.com/nitroos-org/reactos/commit/da2878bb9212ab32cece7669da511bba059b53b0))
- Leave at the end of the input ([096d47c0e70](https://github.com/nitroos-org/reactos/commit/096d47c0e70130b6dcdc77d5cc462f05df0d9303))
- Machine.inf: the QEMU firmware configuration device needs no driver (no New Hardware wizard on the first desktop) ([c7d9677d894](https://github.com/nitroos-org/reactos/commit/c7d9677d894899c9a585495459c17e985eac318e))

</details>

<details><summary>Shell/explorer/common-controls (8 fixes)</summary>

- System Properties gets a Remote tab that switches the optional Remote Desktop server ([9cf206b0ee5](https://github.com/nitroos-org/reactos/commit/9cf206b0ee52ace8678e13256f4eaaacef43b3c0))
- Shell and clipboard: a folder view collects the changes of an item for a quarter of a second (it repainted one item about a thousand times a second while a file was appended), metafiles put on the clipboard are freed when it is emptied and GetClipboardData returns the same handle ([71234677299](https://github.com/nitroos-org/reactos/commit/71234677299c941110d397ce8dd9226a48118233))
- Comctl32 list view themed frame: exclude the client area in window coordinates (list blank after a cancelled context menu with visual styles) ([ce62d4c9f43](https://github.com/nitroos-org/reactos/commit/ce62d4c9f4365a3c5e084fc68f0fc46ad9fb0eb5))
- The uxtheme window context table clean-up ([fefcf16a950](https://github.com/nitroos-org/reactos/commit/fefcf16a9508f7c5f7577771e7282046b6f51fcc))
- The uxtheme change that keeps the window context out of the window properties ([4888fa1fc19](https://github.com/nitroos-org/reactos/commit/4888fa1fc1958ec01e8151883f5b5ae5fda065a8))
- A rebar with a transparent theme background draws its parent's background ([57801231ba3](https://github.com/nitroos-org/reactos/commit/57801231ba33379aba41325ffe5a3c22ca047302))
- Register the theme hooks on every reported system version ([7c852c64045](https://github.com/nitroos-org/reactos/commit/7c852c6404500f1d89241fad324d062f05f7689a))
- Browseui: the command line parser terminates a field before looking past its last character (explorer.exe &lt;link&gt;) ([7542bce6569](https://github.com/nitroos-org/reactos/commit/7542bce65696138d4aae1e0a7f327d67271fc120))

</details>

<details><summary>Setup/boot (34 fixes)</summary>

- The Welcome program's title picture says what NitroOS is (an open-source Windows-compatible system built on ReactOS) ([6e6f74fc42d](https://github.com/nitroos-org/reactos/commit/6e6f74fc42d3c9ae5179878e7933c624445d7652))
- The boot loader gives an error for an NTFS system volume with a damaged boot sector or directory index (before: a trap or a hang) ([bc6eaa64a15](https://github.com/nitroos-org/reactos/commit/bc6eaa64a15cd1e73104390f237e41950277e09e))
- A boot-time message that arrives late in a graphical boot (a long disk check) no longer stops the system (the boot display filter stays in memory) ([ae1fd47fc0b](https://github.com/nitroos-org/reactos/commit/ae1fd47fc0bd6fb67a5a6055ccd277f4e981ba37))
- The boot loader shows retained NTFS journal transactions over the disk ([45b7466d60b](https://github.com/nitroos-org/reactos/commit/45b7466d60bac47a9101d423391c918f78aab0b9))
- Setup answer-file key ExpandSystemVolume ([b9cb90b976a](https://github.com/nitroos-org/reactos/commit/b9cb90b976a0e65081bd627b1084c4fa0ac23e12))
- The weekly upstream sync: reactos/master up to a3772c9df2a (eleven keyboard layouts and two fixes of layout data; the layout loader rewrite that follows upstream is left for after the release) ([aad172d2994](https://github.com/nitroos-org/reactos/commit/aad172d2994cdc554b924faa8aaf497daa057233))
- The loader clears the register sets it hands to real-mode BIOS calls; the symbols package covers the 32-bit files of SysWOW64 and the keyboard layouts ([d87874f50c9](https://github.com/nitroos-org/reactos/commit/d87874f50c9cb16aa3d4b6bc6a57c21e8a1629fc))
- Boot: the loader keeps its data out of the 64 KB above 1 MB that real-mode firmware code can reach (a SAS1068 firmware zeroed loader data there), a storage miniport is loaded at boot only when its controller is present ... ([8b1e693e0cf](https://github.com/nitroos-org/reactos/commit/8b1e693e0cf1c6ef57a990ef491652da1cf5dd7c))
- Setup gives boot entries written without partition GUID keys their keys when the partition can be verified and never reuses one it cannot resolve (a new install could take over an older installation's entries), LPtoDP converts through fixed point like Windows ... ([bd9508cb92c](https://github.com/nitroos-org/reactos/commit/bd9508cb92c72ecae58b6c758f20d8698bee57b8))
- Boot disk by firmware path: the loader records where the firmware found each disk and the kernel gives a boot entry's names only to the disk at that position, so a system with an identical copy of its disk attached runs from the disk it was started from where the firmware can tell them apart ([020e7699614](https://github.com/nitroos-org/reactos/commit/020e7699614e04dbb5b747caf0f296aef8415eca))
- A disk that carries the identity of an earlier disk (a copy of an installed disk) reports another one, so its volumes get letters of their own; Setup takes the disk signature, GPT GUIDs and volume serials from the system random number generator ... ([6418f72d09d](https://github.com/nitroos-org/reactos/commit/6418f72d09d0c1e68017e90b407c16ce4d48d352))
- The boot disc starts the live environment by default, not its debug entry ([1164265aeef](https://github.com/nitroos-org/reactos/commit/1164265aeef9b2b6426a86f7a1064ed725dfc682))
- The UEFI loader connects every device before it lists the disks and asks a device for less when a large read is refused (an install with the CD-ROM first in the boot order starts; OVMF virtio-scsi loads the kernel); DHCP transaction ids, the credential manager key ... ([676350f0e4d](https://github.com/nitroos-org/reactos/commit/676350f0e4d99dc4fafa5d39acbb7218f44ecd6a))
- The machine SID and the generated computer name come from the system random number generator, so copies of one installed disk do not share them ([02b519f9567](https://github.com/nitroos-org/reactos/commit/02b519f956761cf5b72f871e7d1dcf763b279c7a))
- The UEFI loader starts the system on the disk the firmware started when a copy of that disk is attached too ([085d3944514](https://github.com/nitroos-org/reactos/commit/085d3944514f45789ab429328d891f3c18d093ae))
- The UEFI framebuffer display path: a display miniport and boot video driver for the framebuffer the firmware set up, so a UEFI machine whose adapter has no driver reaches the desktop instead of stopping; the firmware's mode is kept or chosen in freeldr.ini; no VESA BIOS calls after a UEFI start ... ([a7b4bd27fe0](https://github.com/nitroos-org/reactos/commit/a7b4bd27fe0a48dceaf8d6ca6bf0e0c94edfea30))
- The upstream sync: reactos/master 777b629e617 (16 commits: keyboard layouts, WSHTCPIP), with two fork follow-ups: kbdhu1 and kbdmon added to the build, socket options of a bound socket sent at once as before ([18a685bc1c8](https://github.com/nitroos-org/reactos/commit/18a685bc1c89be1722ac25a3b30987f25febadf4))
- The UEFI firmware boot entry of an installed system and the hand-off from the installation disc ([9cb6f8a5cac](https://github.com/nitroos-org/reactos/commit/9cb6f8a5cac07a6b31daaae96b1444026f7b1317))
- The service start values and font registration of components added after the installation ([18e31e1716d](https://github.com/nitroos-org/reactos/commit/18e31e1716d5a1d872e2b801addf4f5da1289c5b))
- Registering the 32-bit COM servers when the 32-bit side is added after the installation ([1fa9cd16b53](https://github.com/nitroos-org/reactos/commit/1fa9cd16b535bb151f777d5bee32d12f7ba100b7))
- The choice of what to install in Setup: profile and component page, left-out components and adding them later ([f21b8c39d91](https://github.com/nitroos-org/reactos/commit/f21b8c39d91d4d8b4f911149f971c631e9cb76b1))
- Component selection: an unattended [Components] section leaves components out at install (profiles standard, minimal, core); a default install is unchanged ([9adef5ac840](https://github.com/nitroos-org/reactos/commit/9adef5ac840c82ce6374ccd62e326eab01043c61))
- UEFI boot entries by GUID: the loader finds the system partition and its own boot partition by their GUIDs; Setup writes them; equal disk GUIDs on two disks are refused with a message ([a64f809e7c4](https://github.com/nitroos-org/reactos/commit/a64f809e7c447158d1af11de24b92a12b50c401d))
- GPT and UEFI follow-ups: BIOS CD boot with a GPT disk, loader GPT checks equal to the kernel's, foreign GPT entries keep their slots, boot options on the ESP, firmware variable errors, partmgr disk data ([d46804cf4f9](https://github.com/nitroos-org/reactos/commit/d46804cf4f9912deb6a758f6c15241f87bcc03f9))
- Setup on UEFI computers: GPT disks, the EFI system partition, the loader in its own directory; GPT reader and writer checks ([d7f8d8bd85f](https://github.com/nitroos-org/reactos/commit/d7f8d8bd85fada8510472d8af53d1f331dd24b2a))
- Unattended Setup by answer file: file search incl. a second volume, setup log, second-stage answers, passwords removed, first-run feature installs ([c487b8ef1b7](https://github.com/nitroos-org/reactos/commit/c487b8ef1b7f3184bdab091f4984e73d90911119))
- Text-mode Setup on a UEFI framebuffer and the GOP pixel order in the boot video and logo ([242b17b1d06](https://github.com/nitroos-org/reactos/commit/242b17b1d0619daaedd01d4d38f75d2380089c2a))
- The Setup message for a disk controller without a driver ([837b280a6ff](https://github.com/nitroos-org/reactos/commit/837b280a6ffd6de944d843c74da111198a07d27b))
- No wait for the boot video lock, stop 0x7B explained ([4c4fe75a632](https://github.com/nitroos-org/reactos/commit/4c4fe75a632bf37f2ef8971803d721949a43121a))
- The ISO volume label change to NitroOS ([2cd389844c0](https://github.com/nitroos-org/reactos/commit/2cd389844c0bd229bf71f8b9d3a27f6b3dc1b474))
- The first gigabyte is not mapped write-through ([136ff53b177](https://github.com/nitroos-org/reactos/commit/136ff53b177e0301381bd3728986737ec884e242))
- The upstream sync: reactos/master 344ebfe594e (27 commits: keyboard layouts, win32k keyboard handling, DnsHostnameToComputerName), with upstream 8fe3cee0560 recorded as merged ([fe0e832d3e3](https://github.com/nitroos-org/reactos/commit/fe0e832d3e3d658a87c1cf3f9709f39441f17f2d))
- Setup: 32-bit DLL registration only in a build with a SysWOW64 tree ([85f4335e6b1](https://github.com/nitroos-org/reactos/commit/85f4335e6b17080dffac7479d539b6a889eafcf1))
- The NitroOS branding: artwork and product name in display text ([bcd2ee4adb9](https://github.com/nitroos-org/reactos/commit/bcd2ee4adb9c58cc3f18a24704eda59afb4055d7))

</details>

<details><summary>Printing (2 fixes)</summary>

- Winspool exports UploadPrinterDriverPackageA and UploadPrinterDriverPackageW ([4a6180ecb70](https://github.com/nitroos-org/reactos/commit/4a6180ecb7012ad161d683f8f74b094ec2adfe23))
- A 32-bit print client reads the 64-bit spooler's structures correctly (it crashed), the service manager waits for pre-shutdown and shutdown services by the rule, WinHTTP accepts a certificate that names the server by its IP address, adding a root to the current user's store asks first ... ([fd503b59eaf](https://github.com/nitroos-org/reactos/commit/fd503b59eafc6d3d98c1215ac0945a53afd75da9))

</details>

<details><summary>Services/security/profiles (50 fixes)</summary>

- LSA lookup calls check the handle kind and the lookup right; logon process registration judged by the calling identity; manager-handle service notifications  ([038373578a8](https://github.com/nitroos-org/reactos/commit/038373578a8d474758c5081354805a5c9b1c4f3a))
- Services: NotifyServiceStatusChange is served by the service control manager ([5c54b52c07b](https://github.com/nitroos-org/reactos/commit/5c54b52c07b0c627142487c3e20dd9b8d05890db))
- Autologon: the password is an LSA secret, not a registry value ([7cde9c9e696](https://github.com/nitroos-org/reactos/commit/7cde9c9e6964d6e923e5ae10700fc99add3bafd2))
- LSA logon process checks: anonymous-level callers and callers without SeTcbPrivilege ([5155561eee3](https://github.com/nitroos-org/reactos/commit/5155561eee35d201dbdfd074b188f59fed60ce0b))
- The Administrators may query the limited information of every service host process (an elevated administrator was refused on the service hosts of the service accounts; nothing more than the limited query is granted, nothing changes for a standard user) ([8913af84019](https://github.com/nitroos-org/reactos/commit/8913af840197531b859a85c2e8e5b7cd3ca3d966))
- Runas: a secondary logon keeps what it was given until its last process is gone (a launcher that exits no longer leaves its child without named objects, window station and desktop) ... ([92f62b04e20](https://github.com/nitroos-org/reactos/commit/92f62b04e2038583865a6ecad2baef4098788817))
- Sessions: a program started with runas for another account can create named objects in the caller's session (an entry for its logon in the session's named-object directories while it runs, as wide); the directory's access list no longer grows at every logon ... ([075cc05837d](https://github.com/nitroos-org/reactos/commit/075cc05837d5a586e23916fb2c97f9dd0e95a795))
- Runas takes the caller's session from the calling process, not from the token the call is impersonated with (a program could get started in the services' session); WTSQuerySessionInformation answers for the session it is asked about ([d97b07e3ffc](https://github.com/nitroos-org/reactos/commit/d97b07e3ffcf97f6aa340a622032fa5eb2cc809d))
- NtQueryDirectoryFileEx, the boot pass starts a service's dependencies first, a socket may join 1024 IPv4 multicast groups, WinINet never proxies the machine's own names, SHQueryValueExW sizes in bytes, WSAConnectByName address rows ([40482ead211](https://github.com/nitroos-org/reactos/commit/40482ead211d55c5ab187baded287962e7bc0db7))
- Win32k limits and service tokens: the post message limit is read at start, the GDI quota keeps the last error, the user handle table grows to what a handle can address, the stack's query libraries open the device for the access they need, service logon SID and token origin, S4U logon types refused ([1e369d7e31d](https://github.com/nitroos-org/reactos/commit/1e369d7e31deb3cc389790cc14382e9cc0a11f39))
- First process token descriptor, LSA client access checks, new installs born with their descriptors, NTFS data-volume root, loader framebuffer reserve and console scale, recycle bin order ([52ea06a2856](https://github.com/nitroos-org/reactos/commit/52ea06a2856042a977316dd63077bea8b02940d9))
- Sessions: the interactive logon runs in session 1 and services in session 0: the console session's win32k, csrss and Winlogon are started by the session manager, window stations of a program in session 1, runas into the caller's session, the WTS APIs report the real sessions ... ([f4eeda70acc](https://github.com/nitroos-org/reactos/commit/f4eeda70acc52af984defc86268c55efc5e98536))
- Tokens and service identity: NtAdjustGroupsToken returns the previous state with copies of the SIDs (it returned kernel pointers), a LocalSystem service with a service SID gets a logon SID, a service joining a shared process gets its SID enabled ... ([b144baabb9b](https://github.com/nitroos-org/reactos/commit/b144baabb9b06159613c141ff3236e09419b1ba1))
- The all-users Start Menu, Desktop, legacy junctions and recycle bin folder get protective descriptors, a service token has the SERVICE group and its descriptor, NtAdjustGroupsToken changes only the groups it names, the firewall matches a service condition of any, SDDL prints the mandatory label ([ec202bab452](https://github.com/nitroos-org/reactos/commit/ec202bab4526e7b213fdac672c9cfcdca2266eec))
- Logon and shutdown: the hidden network tray dialog no longer takes the keyboard focus a few seconds after logon, services get 5 s to stop at shutdown, the Workstation service's stop does not start the SMB engine ([6a0af6cceab](https://github.com/nitroos-org/reactos/commit/6a0af6cceaba91d035e1fc81c213c0ac3dff4012))
- Shutdown follow-up: the DNS resolver and time services report that they stopped at once on a shutdown instead of waiting for a name query (restart 5 to 20 s faster) ([1c1c9e9a522](https://github.com/nitroos-org/reactos/commit/1c1c9e9a52205507206f832a254a6003633bdc0c))
- Services that share a process get the service SIDs and required privileges of their image, the loader keeps a pending module in place when it imports a module whose init routine is running, select() refuses a set of more than 65535 sockets with the error is given ... ([3471f1912b1](https://github.com/nitroos-org/reactos/commit/3471f1912b1cfb3bc34d19c320a8810889e21893))
- Services that accept it get SERVICE_CONTROL_PRESHUTDOWN before the shutdown, with their timeout; the comment on multicast group neighbour entries says what w ([0fc8d3fb359](https://github.com/nitroos-org/reactos/commit/0fc8d3fb359f473dae94312a9fbdb3ae769e0567))
- Clients of the service control manager wait for its start event by the global name (a client outside session 0, or one that cannot create the event, no longer waits three minutes) ([e820d8be1fe](https://github.com/nitroos-org/reactos/commit/e820d8be1fe8c2c95f1d25bbed6fb1a99afd6dbf))
- The service manager takes the accepted-controls bits services report and keeps a service's image alive while a control is sent, IPv4 multicast group neighbour entries are bounded and age, a process of a job joining a job with UI limits gets ERROR_NOT_SUPPORTED ([c38681b1459](https://github.com/nitroos-org/reactos/commit/c38681b1459f94139e13e1166bc1f0019b64670e))
- Program Files is created with a protective descriptor and what older setups installed there is repaired once; the access check walks an ACL in one pass; first-party named objects are not trusted when a less trusted process made them ([753add35cb0](https://github.com/nitroos-org/reactos/commit/753add35cb0b14386280c94eb06223439f634384))
- LSA private data decided by the caller's token, privilege names and the authentication port length bound, RequiredPrivileges lists of any length, NtDuplicateObject target status, no named pipe creation at Untrusted integrity, integrity status rows, schannel stream sizes and cipher information ... ([34cae6737bd](https://github.com/nitroos-org/reactos/commit/34cae6737bdae1d9f189fbb44189e73b89f2edaa))
- The LSA survives clients that end while served, a failed logon ends only its own logon session, and LocalSystem own-process services get the RequiredPrivileges filter ([1bfb7a57103](https://github.com/nitroos-org/reactos/commit/1bfb7a571035c90d25ed1cc6aaa2bffc80493525))
- ALPN in schannel, ClearPageFileAtShutdown, no crash dialog on the Screen-Saver desktop, console logon test by file identity, WSAConnectByList, internal debug control commands refuse user mode ([ae53cdaef73](https://github.com/nitroos-org/reactos/commit/ae53cdaef73d5ac176af1783a817d62c21e48453))
- LsaStorePrivateData secrets get the descriptor of created secrets, circular service dependencies refused at configuration, auto-listen listener count, diskpart noerr and offset rows ([6d69ffbce12](https://github.com/nitroos-org/reactos/commit/6d69ffbce121cc8150c7f289e37e344795598c35))
- StartService starting the services a service depends on first, without holding the control lock ([c7a1d01689f](https://github.com/nitroos-org/reactos/commit/c7a1d01689f07e61c63503fd7ed6a7d80803a6e4))
- The password protected screen saver: lock on resume, Screen-Saver desktop, policies and settings ([3a18c0d48b5](https://github.com/nitroos-org/reactos/commit/3a18c0d48b506bf7e926dc2fd74419259688f137))
- LocalSystem environment: services and scheduled tasks of the system account get the environment of its own profile ([8af76286563](https://github.com/nitroos-org/reactos/commit/8af762865632ab724f4a5e03d36ae3a42e9b469c))
- Unlock dialog: only the user of the session unlocks the workstation; domain-qualified names and account-state messages at the unlock dialog ([676de461988](https://github.com/nitroos-org/reactos/commit/676de4619887e9eaf60ec2d6c4b0f6fbbd67033a))
- Unlock through the LSA: the unlock dialog asks the LSA for the password and no longer keeps it; expired passwords at unlock; no passwords in debug output ([afda2d2596e](https://github.com/nitroos-org/reactos/commit/afda2d2596ec5f7d5207d431fa5ae312f3db5aaa))
- Boot file ACL: the boot loader files and saved boot sectors are writable by administrators and the system only ([34fde401182](https://github.com/nitroos-org/reactos/commit/34fde401182ecc31c7a5f8430234e311bd2c33cb))
- Lsa conversion flag: decide from the key file, not the registry, whether secret values may be plaintext ([2fa1ec3580a](https://github.com/nitroos-org/reactos/commit/2fa1ec3580a4de34652eeebbd85d451b0fc08643))
- Service SID tokens: restricted and LocalSystem service SID tokens; write restricted tokens compare their restricting SIDs for write access only, filtering a restricted token narrows it ([1ed1951e1a0](https://github.com/nitroos-org/reactos/commit/1ed1951e1a083b97068fc7cd3132a522ee8af64b))
- Admin lockout policy: opt-in lockout of the built-in Administrator for network logons (Lsa\AllowAdministratorLockout, default off) ([eff5e5a5bcc](https://github.com/nitroos-org/reactos/commit/eff5e5a5bcc8043fa94eeb0b0155e85ee7eadb89))
- Lsa secrets at rest: secret values are stored as authenticated encrypted records under a per-install key; a secret value shorter than a character no longer over-reads the reply ([84ef7461746](https://github.com/nitroos-org/reactos/commit/84ef7461746c4a14bace0e4d59515ad1702a6307))
- Logoff fixes: status window threads no longer leak a desktop handle; a profile reference count left by a session that did not end is reset when the hive is loaded ([03fe7eb31d8](https://github.com/nitroos-org/reactos/commit/03fe7eb31d8dfd919164966a527b77d8e58abf7c))
- Blank passwords match only the empty password and only at the console logon; account lockout (default off); NetUserModalsSet; no account enumeration through the logon substatus ([823e70552db](https://github.com/nitroos-org/reactos/commit/823e70552dbc557f5efef6c80545eb7bdf3f8ef7))
- LogonUser errors for account restrictions ([ab5de512205](https://github.com/nitroos-org/reactos/commit/ab5de5122059d6cb8de5f9280573f9766f64fa0a))
- Access checks in the account database and the security policy services, logon buffer bounds, system RPC pipe descriptors, and logon rights for every logon type ([bc3b2da562f](https://github.com/nitroos-org/reactos/commit/bc3b2da562f96a46f27d5a1fd3ed8ec9272b589a))
- Sc sdshow scmanager and service account forms ([b781461b708](https://github.com/nitroos-org/reactos/commit/b781461b70830e33f25c76afcdd205c1d636c97f))
- The service controller access checks: descriptors, checks at handle open, control pipe hardening, service start for COM activation ([8477fa41ca0](https://github.com/nitroos-org/reactos/commit/8477fa41ca00d470c4caef871ec15a28c80b952b))
- The sc.exe SID type output and exit codes ([d9f5e5d1a2a](https://github.com/nitroos-org/reactos/commit/d9f5e5d1a2a700d05c623527dc1a5acc901fec8d))
- The service account validation at create and config ([4eb69b1c571](https://github.com/nitroos-org/reactos/commit/4eb69b1c57188a2d48a14a00a3409a6e5df82690))
- The service controller's strict RequiredPrivileges handling ([0cc51e0b894](https://github.com/nitroos-org/reactos/commit/0cc51e0b8942c3abcafa48620b02771da312b999))
- The sc.exe sidtype, qsidtype and showsid commands; unknown commands return at once ([12c8028ef31](https://github.com/nitroos-org/reactos/commit/12c8028ef319cd1e5aa86367e5f70d7c6cdc2e14))
- Per-service identities in the service controller, the LSA local-groups check and the SMB engine device restricted to the engine service ([1d9f3d2ec29](https://github.com/nitroos-org/reactos/commit/1d9f3d2ec290bea66497e35a5c63dc6d53d91921))
- The NetWkstaUserGetInfo fix: no logon session for service and system logons ([2b261aa5ba9](https://github.com/nitroos-org/reactos/commit/2b261aa5ba96cf7c4b9f1a7be18d470495971e5c))
- LSA: the default DACL of a logon token gives its logon SID read and execute access (restricted tokens can use CryptAcquireContext) ([8a50d6af246](https://github.com/nitroos-org/reactos/commit/8a50d6af246f3782ee588958c231e3a5344b4c76))
- LSA: the authentication port judges a client by the token of its thread, the process only when the thread has none ([9b66da28db0](https://github.com/nitroos-org/reactos/commit/9b66da28db0fa74ba3d0344eef4e8ff6356641eb))
- Net user: a new password given for an existing account is set ([372d260d25a](https://github.com/nitroos-org/reactos/commit/372d260d25af78000a68ed50fa1023cdd630f834))

</details>

<details><summary>User-mode system DLLs (30 fixes)</summary>

- A protection range over several sections of one image is served, one that leaves the view is refused ([93244c8fa00](https://github.com/nitroos-org/reactos/commit/93244c8fa00fd7184f64907ffc80b5086f99eade))
- GetTempFileNameW returns the low 16 bits and treats a zero low word as zero ([34350fbc6cf](https://github.com/nitroos-org/reactos/commit/34350fbc6cfa5dd93e2c36703e31eb0573cee741))
- GetTempFileNameW uses the low 16 bits of a caller's number (buffer overrun for numbers above 0xFFFF) ([03ce5dbe3d0](https://github.com/nitroos-org/reactos/commit/03ce5dbe3d02b10c990e2f7437f9fe78eceb563e))
- VirtualProtect of a range that starts before a file view is refused ([71e4eaf55af](https://github.com/nitroos-org/reactos/commit/71e4eaf55af2fec73adebd3e6ce8e814d78b3702))
- Loader: GetProcAddress follows a forwarder to a loaded module without the loader lock ([6dbf479db19](https://github.com/nitroos-org/reactos/commit/6dbf479db19023842d7d24bbd300cad9945ddadc))
- GetProcAddress of a loaded module does not wait for the loader lock ([e9448d1e6b7](https://github.com/nitroos-org/reactos/commit/e9448d1e6b7ed35e64da87d3f5ac8abac4bf62ee))
- NT statuses get their Win32 errors, a class client is unlinked through its list ([165d0ec5c90](https://github.com/nitroos-org/reactos/commit/165d0ec5c90193770a21217c056707aa2d253529))
- Locale names: the enumerated names, their parent chain, and callers of IsValidLocale ([aee24e3d3cb](https://github.com/nitroos-org/reactos/commit/aee24e3d3cb2421ccec0d8ab7c0018b26653eb95))
- A cancelled wait no longer sends the next wait for its handle to another wait thread ([eb02dc5505f](https://github.com/nitroos-org/reactos/commit/eb02dc5505f047661b5a32fa7f9d136651dc1bec))
- Locale names: custom locales, alternate sorts, data of the primary language ([8df780e4dfc](https://github.com/nitroos-org/reactos/commit/8df780e4dfc26175e4a56414093f5fe5ee0464c0))
- The heap: an index of the large free blocks by size class (the free list above a page was walked from its start at every allocation and free: with 20,000 holes one allocation took 0.5 to 16 ms; the list, its order and the block chosen are unchanged) ([4c4ef4878f8](https://github.com/nitroos-org/reactos/commit/4c4ef4878f87b79a9a8b331ad1fd4b76b6e8ab3e))
- A program is told Windows version 6.2 unless its manifest has a Windows 8.1 or 10 entry (the registry switch is removed, the native calls keep the real version); only the thread that runs a BIOS call counts as a VDM thread (a debug print from another csrss thread asserted in some i386 boots) ... ([9d2d1fde9e9](https://github.com/nitroos-org/reactos/commit/9d2d1fde9e90917915cd76df9fc9d75265a3050e))
- The loader makes the security cookie of every image that has a slot for one (an image without an entry point and the executable kept the compiler's default), mixed with the system generator; the first recv of a stream socket returns what is queued up to the caller's buffer ... ([e61e9180fa6](https://github.com/nitroos-org/reactos/commit/e61e9180fa639820a139edf39836ab768ab2aa91))
- 17 fixes for test rows that failed on main: registry notifications (a zero filter, a thread that exits while it waits), unloading a hive with its root handle open, reserved mapping alignment, socket fixes (close on handle close, IPv6-only and dual-stack bind conflicts, WSAIoctl routing queries ... ([cac74559a5c](https://github.com/nitroos-org/reactos/commit/cac74559a5cb9f130733aaffc296cfd7c8219ea7))
- 29 fixes found by triaging the test rows that failed on main: registry (RegSetKeyValue creates the subkey, HKCR with a leading backslash, NULL arguments), security (RtlAddAce revision, IsWellKnownSid, GetSecurityInfo/SetEntriesInAcl argument checks ... ([5993172c727](https://github.com/nitroos-org/reactos/commit/5993172c7274cb91bab637ba6d01b03916174b19))
- A root certificate added to the machine store is trusted by chains built afterwards in the same process, AddPrinter and printer device contexts for a software printer (a standard user can print), the system DLLs of a 32-bit process are named by the System32 directory ... ([01781808bf8](https://github.com/nitroos-org/reactos/commit/01781808bf89f694124931260164f187195d4198))
- Empty name in the unicode prefix table, PowerShell 7 and Firefox offered on 32-bit systems, schtasks for a standard user, Security event log access, logon after a password change, normalized-name test for unmounted file systems ([0deee139a36](https://github.com/nitroos-org/reactos/commit/0deee139a3660156c71225486f532ef3efdb1727))
- Five small fixes: silent registry import, coordinate transform with a bad buffer, size-0 decommit, NTFS normalized name, SetSysColors window station access ([daae35d85b3](https://github.com/nitroos-org/reactos/commit/daae35d85b3dc0e7b11cc4bb76b0c0d123333dbe))
- Unicode prefix compare, MUP known-prefix timeout, boot loader hive log check, ARC names without a CD, static library re-archiving, duplicate cabinet members, component sizes ([101c3c7fac7](https://github.com/nitroos-org/reactos/commit/101c3c7fac76a1fcff8d87b8e35e2991912f7da9))
- The cheaper locale-name check of CompareStringEx and one check per search in FindNLSStringEx ([9a71a8bb8a5](https://github.com/nitroos-org/reactos/commit/9a71a8bb8a5bcb36963803959d3e4441df010b96))
- FindNLSString and the locale-name and flag checks of the string comparison and search ([0686f9bcc15](https://github.com/nitroos-org/reactos/commit/0686f9bcc158fee9f8e287e67e8ab79d59af9eaf))
- LoadLibraryEx search flags: the search covers only the directories the flags name (no current directory for user directories, SYSTEM32_NO_FORWARDER, SAFE_CURRENT_DIRS, unknown flag bits refused) ([e9c538a88af](https://github.com/nitroos-org/reactos/commit/e9c538a88af3ba8c53b73f01af9f04a945f8f304))
- Firmware tables: GetPhysicallyInstalledSystemMemory from the SMBIOS memory devices; firmware table queries of 32-bit processes ([e6be1a92b89](https://github.com/nitroos-org/reactos/commit/e6be1a92b898b593e8e2a1e6bd892bfeeeb921e4))
- The CancelIo fix: wait only while a canceled request is still queued ([9de86236e79](https://github.com/nitroos-org/reactos/commit/9de86236e7973605e19b68aab8bd12d6a7d40fd8))
- Critical sections: the section is freed before a waiter is woken (no lock convoys); the LockCount encoding ([49c290ef63c](https://github.com/nitroos-org/reactos/commit/49c290ef63c72680690f0404f23011548af7c246))
- Bcrypt: AES-GCM calls chain across calls; statuses of CCM, GMAC and the SP800-108 KDF ([cef49e8b4eb](https://github.com/nitroos-org/reactos/commit/cef49e8b4ebb520d97ae0f1e14a1b47e940722f9))
- Winver: the About box reports the version the system reports ([6e3e936b25f](https://github.com/nitroos-org/reactos/commit/6e3e936b25f0afb8d5f54e9e8a23a7c14a07ad30))
- QueryInterruptTime exports (Chrome 158 starts) and the unwinder's saved XMM slots for frames whose frame register is set before the allocation (kernel bugcheck 0x1E when a GDI thread's context is read) ([1f7556834a3](https://github.com/nitroos-org/reactos/commit/1f7556834a37c08a44a99ea588fcb370ff83de98))
- Bcrypt: AES-CMAC, AES-GMAC, AES-CCM, chained AES-GCM calls and the SP800-108 counter KDF ([4db67737f8c](https://github.com/nitroos-org/reactos/commit/4db67737f8c73855ad3748f9843261f4beb56554))
- CertEnumSystemStore: the Root store is listed once (PowerShell Cert: drive) ([29d48dbf215](https://github.com/nitroos-org/reactos/commit/29d48dbf215c287b2dfce6efb46cd7ee016f563c))

</details>

<details><summary>Browser/COM/Wine imports (3 fixes)</summary>

- The WinRT classes of windows.globalization are registered in both views; an activation test over every registered class ([b06a42fe262](https://github.com/nitroos-org/reactos/commit/b06a42fe262dd790e2fd9e6a6b3e3595db0f78f2))
- The Windows.Data.Json classes (windows.web.dll, synced from Wine and completed) ([1b6900ccbf3](https://github.com/nitroos-org/reactos/commit/1b6900ccbf3c694b5f08a192c1def0f4fecbb356))
- Mshtml runs defer scripts after the parser and fires a script load event after the script ran (IE11 mode) ([0cb493364e1](https://github.com/nitroos-org/reactos/commit/0cb493364e112e02a4db02841146e1f4a8ec3ca1))

</details>

<details><summary>Applications/tools (16 fixes)</summary>

- Mspatcha applies delta patches of 32-bit programs and of files larger than the window ([3bd4bd3c7d8](https://github.com/nitroos-org/reactos/commit/3bd4bd3c7d86e20a1508aa4855dca3a3b95f54d0))
- Mspatcha synced to Wine 11.21 (PA19 patches of data and 64-bit files apply) ([18a935eefc2](https://github.com/nitroos-org/reactos/commit/18a935eefc21397798a876b177e5ba8e0467e04d))
- Feature manager: an operating system component can be taken out again ([680c2cea5d2](https://github.com/nitroos-org/reactos/commit/680c2cea5d2e664103e36a7e55a294dad6161112))
- The Dest line printed the source directory ([a8ed67af743](https://github.com/nitroos-org/reactos/commit/a8ed67af7430070faf295f0adb1ca38f474df255))
- Removing a product that is not installed fails with ERROR_UNKNOWN_PRODUCT before any action runs (the Firefox MSI re-ran its installer); an unattended UEFI install uses the free space of a disk that holds another system and refuses that system's partitions instead of formatting one ([bea3fa3ac30](https://github.com/nitroos-org/reactos/commit/bea3fa3ac3093f1c40bc10b986c94e1f58b39809))
- Installer: deferred no-impersonation custom actions run as LocalSystem through the Installer service (Edge's installer no longer fails on its global mutex); the launch pipe and the custom action server pipes are checked at both ends ([4eea1cdc80a](https://github.com/nitroos-org/reactos/commit/4eea1cdc80a99ff9b48bb661887a409b6f7b3dfe))
- The catalog entry of the Remote Desktop server add-on: it points at the published package nitro-rdp 1.0 ([abfb71b6cc9](https://github.com/nitroos-org/reactos/commit/abfb71b6cc9542d3851ddce373dda719c71b6013))
- Msi per-user data: a non-elevated per-user installation keeps its product data and classes under HKEY_CURRENT_USER; an administrator reads another user's package only from machine data ([b2683ba248d](https://github.com/nitroos-org/reactos/commit/b2683ba248d567b0564f348a4231f9417a69a1dd))
- Removal and repair use the registered component paths, per-machine products are maintained per machine, RemoveFile wildcards ([bdd56aae876](https://github.com/nitroos-org/reactos/commit/bdd56aae87634b8b047f5e9123b9fc6fc4a0ddba))
- The Features tool message for users who are not administrators ([f7e2a05ebed](https://github.com/nitroos-org/reactos/commit/f7e2a05ebedfa594a77ed5489a5d6c6ab7e9253c))
- The Remote Desktop catalog text: Administrators only ([912bbc5f9cb](https://github.com/nitroos-org/reactos/commit/912bbc5f9cbf9c45b405fa2cf501c0289e703c2f))
- Windows Installer for standard users: per-user installs work, per-machine installs are refused with the proper error, msiexec /f works ([7d116e2235a](https://github.com/nitroos-org/reactos/commit/7d116e2235a2f3c245ef8b3c8f0d068fa3ce3be9))
- The Features manager changes for optional services: service accounts, install and remove hooks, hiding on other architectures, the Remote Desktop catalog entry (not available yet) ([35660b5ca6f](https://github.com/nitroos-org/reactos/commit/35660b5ca6fc82c53ad218a8254a11b435021dff))
- The staged PowerShell 7 installer clean-up and the minimum system partition size ([cd55f291e1d](https://github.com/nitroos-org/reactos/commit/cd55f291e1dfdaf5526e2c677fbdb17a763a2206))
- The OpenSSH Client feature for the Features dialog ([8b37e27543e](https://github.com/nitroos-org/reactos/commit/8b37e27543eb0f43c4d9863593adb233535d181b))
- Kernel32: ReOpenFile implemented (Node fs.fchmod, editors that reopen handles) ([067180528ee](https://github.com/nitroos-org/reactos/commit/067180528eea98e8d6169e82e6b2c133bd2df89d))

</details>

<details><summary>Build/toolchain/API surface (17 fixes)</summary>

- The tree configures and builds at its default (0x601, the version the product ships); tests of version-gated modules carry the same gate ([ac610f87093](https://github.com/nitroos-org/reactos/commit/ac610f87093dfcfc5d89cfd3a400fd085df643be))
- The build configures again when the pin of a staged Mesa pack changes ([76088fcb7b3](https://github.com/nitroos-org/reactos/commit/76088fcb7b3c962aff925fb974880042419388b4))
- Switch removal: the default paths are the behaviour: NTFS comparison and fallback switches, the kernel switches (handle cache, IPI coalescing, dispatcher lock, user-mode counter, pager mode), the firewall registry switches and the loopback fast path switch, two build options ([b8a8cce88b1](https://github.com/nitroos-org/reactos/commit/b8a8cce88b1fdc5ef353cc0a148d26592d6188bb))
- Every build is reproducible (no build time in any image; the option is removed), the ARP table lists its static rows and the ICMP echo data sits behind the reply, an overlapped address list change request completes through the completion port, the GPU pack catalog entry names the current files ([2a54efc5e0a](https://github.com/nitroos-org/reactos/commit/2a54efc5e0ac703928780b697ee274b7ccbc8846))
- The symbols package of the PDB option: the PDB files are repaired for Microsoft's debugger libraries and carry no build host paths, images with a PDB get the commit date as their time stamp, ninja nitro_symbols writes a symbol store; user-mode core modules included (option stays off by default) ([d6595783547](https://github.com/nitroos-org/reactos/commit/d6595783547d8b2a20156b6f1732769fb6866dce))
- An opt-in build option for PDB public symbols and a CodeView record in the images (needs a linker that can write them) ([665c4dcea3e](https://github.com/nitroos-org/reactos/commit/665c4dcea3e29b9baf07ae28a6ac45e2d6cccb7f))
- A corrected comment on input during the wait after a screen saver crash ([586d7de2118](https://github.com/nitroos-org/reactos/commit/586d7de21182fe6cb5054d216caa177f4c822fa4))
- Resources rebuilt in the same build when their generated message script changes ([c705e40e846](https://github.com/nitroos-org/reactos/commit/c705e40e846c3a1323c04d192d9eadbb97bf9fce))
- Building reactos.cab without the file list in its header ([3f3f368495e](https://github.com/nitroos-org/reactos/commit/3f3f368495efe4df287e577480d5f34c8271afff))
- Close RtlSetPortableOperatingSystem ([820526deacd](https://github.com/nitroos-org/reactos/commit/820526deacd00371f97379144d16985944c8b80b))
- User stacks: RtlCreateUserStack and RtlFreeUserStack ([4e0a8cb6dd2](https://github.com/nitroos-org/reactos/commit/4e0a8cb6dd2daa707dc04fced4652f5b9ac59685))
- Exports: QISearch by name, RtlCheck/SetPortableOperatingSystem, EnumerateTraceGuidsEx, NotifyServiceStatusChange ([7b31c2228f4](https://github.com/nitroos-org/reactos/commit/7b31c2228f4347b4c083460c412fd919a91071fb))
- Storport.h guard: StorPortStateChangeDetected is declared for Windows 8 and later only (i386 'all' build of storahci) ([65b76064176](https://github.com/nitroos-org/reactos/commit/65b760641763ef53de01c32c2ca2680b03675fd1))
- Docs/readme-nitroos: NitroOS front page for the source repository, TESTING.md, ReactOS introduction kept as README.ReactOS.md ([ca1122b3367](https://github.com/nitroos-org/reactos/commit/ca1122b33670897414e67842b4bdd77c0ef98e81))
- Nitrodiag: run a program with a compatibility log (tool, Shift right-click entry, Start menu entry, PowerShell wrapper, tests) ([8e9561ed388](https://github.com/nitroos-org/reactos/commit/8e9561ed38857edfc7c07710f52e4a89631f7bb9))
- GetModuleHandleEx by address without the loader lock ([b597e102e71](https://github.com/nitroos-org/reactos/commit/b597e102e71099bb3c564a9b7013ea67a261c6b5))
- Kernelbase: the interrupt time functions and CompareObjectHandles are exported from kernelbase only ([99c96010eef](https://github.com/nitroos-org/reactos/commit/99c96010eeff5a2b4a94f099dc35e08ada416d08))

</details>

<details><summary>Tests only (13 fixes)</summary>

- Tests: ScreenDesktopReads probes the rectangle it marks and is also built as a 32-bit program ([59694107db1](https://github.com/nitroos-org/reactos/commit/59694107db12fe7de8a939d3e14d44caaf85f2e4))
- The socket heap-growth test row warms up the handle table and requires later rounds to leave nothing ([123b8b247d7](https://github.com/nitroos-org/reactos/commit/123b8b247d74ca5880cfc547e8d585db1b2b67e5))
- Test: Direct2D text on window, DXGI and multithreaded targets gives the flushed pixels ([511fe759a1c](https://github.com/nitroos-org/reactos/commit/511fe759a1c2a2a6886bfc7f2e655784e422daca))
- The loopback echo test bounds unread data by the socket buffers ([d061d220b07](https://github.com/nitroos-org/reactos/commit/d061d220b0749c96e1452c6076dceaee702421f3))
- Two fixes of our own tests ([41b71b6d7ed](https://github.com/nitroos-org/reactos/commit/41b71b6d7ed96c4b0113d037fdf9095843fa1811))
- Two test expectation fixes ([b55f21aae8a](https://github.com/nitroos-org/reactos/commit/b55f21aae8a0b8b37741ba6a5652c5ec18bda5a3))
- The ws2_32 sock test gives the select after a refused connect more time than the SYN retries take ([01cbf95e28e](https://github.com/nitroos-org/reactos/commit/01cbf95e28eca48a6bc74dacdab3192fd5a14aef))
- Take back the display test-mode check until a listed default refresh rate is handled ([cb72d8e41f7](https://github.com/nitroos-org/reactos/commit/cb72d8e41f726958b9207e0d548534e2f099a621))
- Test-failure fixes, second part: process and thread ids are reused first in first out, GetSecurityInfo checks the privilege when it reads the SACL of a key, a failed send or receive leaves the caller's byte count, SIOCATMARK without urgent data, no next hop for an on-link route ... ([4e133f45a5f](https://github.com/nitroos-org/reactos/commit/4e133f45a5fa7e855765e45f0f63d38a45a3813b))
- The selectclose test runs 500 rounds with progress lines ([898c02cfbae](https://github.com/nitroos-org/reactos/commit/898c02cfbaeb7a91d193cff4810907f9ace6bae4))
- CommitCharge test: a system managed paging file grows for private memory ([fef2492ea4f](https://github.com/nitroos-org/reactos/commit/fef2492ea4fd2507fb805ebfc4df0f51e0676659))
- XStateContext test: the stack end raises the overflow ([9a850ce44ab](https://github.com/nitroos-org/reactos/commit/9a850ce44abf4ab5a9aaee9b7c28d2f51edc224f))
- Add_rostests_file: a renamed test file gets its name in reactos.cab too ([c18100995e1](https://github.com/nitroos-org/reactos/commit/c18100995e1ce833fc0ceb04970354d3932fd868))

</details>

### Limitations
- **Real hardware and hypervisors:** tested in virtual machines (QEMU/KVM, Proxmox VE, VirtualBox, Hyper-V generation 1), not on real hardware; the interrupt handling for real multi-processor machines (the APIC HAL) is not covered. VMware was not tested. USB 3 (xHCI) controllers are supported, in virtual machines only.
- **Hyper-V:** generation 1 is supported, generation 2 is not. No VHDX disk image is offered in this release (it was converted but not started on Hyper-V); install from the ISO.
- **VirtualBox with the ICH9 chipset** does not find its disk (stop 0x7B) and its network adapter has no link. Use the default PIIX3 chipset. A fix is planned for 2026.12-2.
- **VirtualBox, NVMe system disk:** with BIOS firmware Setup cannot start from it, with UEFI the first start of the installed system does not finish. Use a SATA, IDE or VirtIO disk.
- **Proxmox UEFI machines with pre-enrolled Secure Boot keys** (`pre-enrolled-keys=1`, the Windows 11 preset) do not start the installer, because the firmware refuses the loader. Create the EFI disk without pre-enrolled keys or turn Secure Boot off.
- **Display adapters without a NitroOS driver on UEFI machines** (QXL, Cirrus, VirtualBox VBoxVGA and VBoxSVGA): the desktop works on the firmware's framebuffer with one display mode, and Device Manager lists the graphics card with an error (problem code 10).
- **Network after a boot in a hypervisor:** rarely, on Proxmox (seen with the RTL8139 and other preset adapters) the network is missing after a restart until the next restart, and on VirtualBox host-only and Proxmox bridge networks the first large download shortly after a boot can return nothing or stall; a retry works. The cause is not found.
- **ext2/3/4 and btrfs** are not mounted by default; see the upgrade notes for how to enable them and what that means. ext4 volumes with the `64bit` feature are not readable.
- **NTFS:** a volume that NitroOS has not closed cleanly itself (one never used with NitroOS before, or one whose log another system has reset since) is checked when it is first mounted: about 3 seconds per 100,000 files, once. In rare cases of damage (a directory index block that two entries name and whose keys do not decide between them, or an interrupted directory growth that left a gap) the volume is mounted read-only.
- **NTFS-NG file cache size:** NTFS-NG keeps up to about 2.6 % of RAM of recently used file information in memory by design. It gives memory back under memory pressure; it is not a leak.
- **FAT system volume:** installing to a FAT system volume is not recommended: the system can fail to start after the first restart ("SYSTEM hive could not be used"). Use NTFS, the default.
- **SMB:** client only (no server). A connection that is lost for more than about 15 seconds while requests are in flight loses its open files; durable handles are not implemented.
- **Remote Desktop:** the add-on is for Administrators only.
- **Registry:** registry virtualization is not implemented, and application hives (`RegLoadAppKey`) are not implemented: the call fails with ERROR_CALL_NOT_IMPLEMENTED.
- **IPv6:** `IPV6_RECVIF` and `IPV6_RECVTCLASS` are accepted, but `WSARecvMsg` does not yet deliver their control messages; `IPV6_UNICAST_IF` is accepted but not applied to sends. IPv6 UDP datagrams larger than 65487 bytes are not received on this machine (sending up to 65527 bytes to another host works). With IPv6 on, a third-party Ethernet driver that keeps the multicast list in the same registers as the station address can stop receiving unicast frames: tcpip detects this when an IPv4 router answers and falls back to all-multicast; if a driver of that kind still fails, set `Tcpip6\Parameters\DisabledComponents` to `0xFF` (IPv6 on the loopback interface only; not tried against such a driver).
- **IPv4 multicast:** a datagram reaches every socket bound to its port that has no source filter for the group, whether or not the socket joined it.
- **Firewall rules with a condition the filter cannot match:** the filter matches protocol, ports, addresses, ICMP type and code, interface type, program and `service=any`. An Allow rule that also names a particular service (`service=<name>`), connection security, authorised users or computers, a local user, a package or a specific interface is not enforced, so it lets nothing in (narrower than the rule says, never broader). A Block rule with such a condition is applied without it and so blocks more than written. Both are reported in `HKLM\SOFTWARE\ReactOS\Nitro\Firewall` (`LastPushRejectedRules`, `LastPushRejectedNames`, `LastPushBroadBlockRules`) and in the Application event log.
- **schannel:** `SCH_CREDENTIALS.pDisabledCrypto` is accepted but not enforced, and disabling protocols applies to outbound connections only. schannel has no TLS 1.3 and no server side (`AcceptSecurityContext` is not implemented).
- **Locales:** 872 locale names are known. Date, number and currency formats of several non-English cultures still come from Unicode CLDR and differ from the formats those cultures expect on Windows.
- **Live CD desktop:** the live desktop of the boot CD has no 32-bit programs (installed systems are unaffected).
- **Word** installs and starts, but it does not run yet: it stops at its licence check.
- **UIPI is missing:** there is no cross-process window message isolation between integrity levels.
- **VS Code integrated terminal** needs `terminal.integrated.windowsUseConptyDll` set to `false` (see the upgrade notes). With its default GPU renderer the terminal can draw garbled text; set `terminal.integrated.gpuAcceleration` to `off`.
- **Firefox on the 32-bit system:** Firefox can crash while it shuts down. It happened once in 217 start-and-close rounds of an 8-hour test on the 32-bit debug build (a crash-reporter window and two Firefox windows then stayed on the screen); it did not happen in the same test on the 64-bit system, with 64-bit or 32-bit Firefox.
- **Explorer:** Explorer leaks a few GDI objects each time the Start menu is used (15 objects in 4 hours of scripted use).
- **Memory:** after a long idle, a burst of demand-zero page faults is zeroed inline once the ready zeroed pages are used; the first gigabyte of such a burst runs at about half the rate.
- **Flush cost** and the **VS Code terminal setting** are described in the upgrade notes.
- Everything in ReactOS's own list of known issues also applies.

### Licences
- ReactOS and the fork's own code: GPL-2.0-or-later (0 added files with GPL-2.0-only SPDX identifiers in the release patch).
- The SMB engine library libsmb2 (upstream `d6a364f0b17d`) is LGPL.
- Locale data: generated from Unicode CLDR 49.0.0, Unicode License v3 (Unicode-3.0); the notice ships on the CD.
- Time zones: generated from CLDR windowsZones (Unicode License v3) and IANA tzdata (public domain).
- mscms: Little CMS 2.20 (MIT), as Wine bundles it; the default sRGB profile is generated and CC0.
- Mesa (MIT), LLVM (Apache-2.0 with LLVM exception) and the Vulkan loader: licence texts ship on the CD next to the DLLs; the DLLs are standalone aggregates.
- Fonts: their licences are in `3rdParty` on the CD (the Inter fonts are under the SIL Open Font License 1.1).
- A scan of the files added since 2026.11-2 found no AGPL, SSPL or non-commercial terms. One upstream ReactOS commit (`3ebb6cc7a01`, not ours) carries an AI co-author trailer; it is left as upstream wrote it.

### Changes since the previous Nitro
This is the first release after 2026.11-2 (published 2026-11-17, [`ae33cd4badf`](https://github.com/nitroos-org/reactos/commit/ae33cd4badf81a7e0ef2cb9c91b4c8f133d03e7d)). The upstream base moves from `8fe3cee0560` to `a3772c9df2a` (three synchronisations, 56 upstream commits); the delta is 504 first-parent changes, all listed under Bug fixes above.

## reactos-nitro 2026.11-2

Tagged `nitro-2026.11-2` (2026-11-17) at fork main [`ae33cd4badf`](https://github.com/nitroos-org/reactos/commit/ae33cd4badf81a7e0ef2cb9c91b4c8f133d03e7d). 453 changes since 2026.11-1. The headline is IPv6, which is now on by default and a first-class network protocol: router-advertised and temporary (privacy) addresses, a DHCPv6 client, Windows' rules for choosing addresses, and raw IPv6 sockets, tested against a real home router. Writes to NTFS are faster thanks to group commit. The release also brings registry security descriptors that behave as on Windows, a cryptographic system random number generator, a minifilter-grade Filter Manager, the fix for the 64-bit data corruption issue found after 2026.11-1, and a weekly upstream sync.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.11-2` → [`ae33cd4badf`](https://github.com/nitroos-org/reactos/commit/ae33cd4badf81a7e0ef2cb9c91b4c8f133d03e7d) |
| ReactOS base | upstream [`8fe3cee0560`](https://github.com/reactos/reactos/commit/8fe3cee05606aecd9442674e40038649f048d10d) "[NDK] Declare HalGetInterruptSource on ARM64" (2026-11-10, weekly sync #5; 96 upstream commits since `e46f4bb1a1e`) |
| Patch | one cumulative patch over `8fe3cee0560` (`git diff --binary`, 115 binary files; apply with `git apply --binary`); the applied tree `78cfcdd45450` is byte-identical to the tag |
| Artifacts | amd64-wow64 ISO, i386 ISO (both on repo.nitroos.org), source tarball, cumulative patch, SHA256SUMS |

### Highlights
453 changes (451 merges, 2 direct commits). The main tracks:

- **IPv6 on by default, as a first-class protocol:** stateless autoconfiguration from router advertisements (including DNS servers and the search list), temporary privacy addresses (RFC 8981, on by default as in Windows 10), a DHCPv6 client (stateless and stateful; `ipconfig /renew6` and `/release6`), duplicate address detection, MLD listener reports, destination and source address selection by RFC 6724 with the Windows prefix policy table, raw IPv6 sockets with Windows' access rule, IPv6 firewall rules, `netsh interface ipv6`, IPv6 in the PowerShell network modules, and WinHTTP and WinINet over IPv6. Tested against a real home router: autoconfiguration, a temporary address, DHCPv6, DNS and HTTPS over IPv6. `Ipv6Enable = 0`, or the Windows value `DisabledComponents`, turns IPv6 off on the network adapters as on Windows (the loopback interface keeps it).
- **IPv6 settings in the network connection properties:** an "Internet Protocol Version 6 (TCP/IPv6)" entry with its properties page, as on Windows. In this release the IPv4 and IPv6 check boxes there are read-only.
- **IPv4 multicast with IPv6 on:** groups that a program joins now reach it (before, they never reached the network driver while IPv6 was on).
- **Faster NTFS writes (group commit):** write-through writes that extend a file are committed to the journal in groups (at a flush, at close, every 32 MB or every second) instead of one journal commit per write; file data is still written before the new file size. In our matched test, sequential unbuffered writes are about 1.5 to 1.85 times faster than before the change. `NoGroupCommit=1` in the ntfsng service key restores the old behaviour.
- **Fix for the 64-bit data corruption issue found after 2026.11-1:** a driver that asks for a block of physical memory is never given a page that still belongs to a program. Paging stays on by default on 64-bit.
- **Registry security as on Windows:** keys store and inherit real security descriptors and report and change them as Windows 10 does (owner checks, auto-inheritance, protected keys); hive roots, SAM and SECURITY carry the Windows 10 descriptors. Access checks run in audit mode: they log what Windows would deny, and nothing is refused yet.
- **Security:** a cryptographic system random number generator (ChaCha20, seeded from the CPU's hardware generator and timing jitter), service accounts as on Windows (NT SERVICE SIDs, password-less service logons for trusted callers only), and 8 security fixes in the kernel, win32k, RPC and networking, described generically below.
- **NTLM without an external helper** (NTLMv2 and session security), RPC with NTLM authentication, and same-machine NTLM handled as a local call.
- **Filter Manager:** minifilter-grade (altitudes, instances, contexts, communication ports, fast I/O).
- **Memory manager:** a 128 TiB user address space on amd64 (as on Windows 8.1 and later), page-file-backed reserved sections up to 8 TB, `FlushViewOfFile` writes the view's pages, the pager reads and writes the page file in clusters, faster cached sequential reads.
- **Composition for Office:** more of Windows.UI.Composition and DirectComposition; Word now gets as far as its Start screen (it does not run yet, see Limitations).
- **Locales and time zones:** 231 locales generated from Unicode CLDR 49 (85 more than 2026.11-1) with date, number and currency formats closer to Windows, and 143 time zones with display names in a new `tzres.dll`.
- **Apps:** Oracle Database XE 21c installs with its setup.exe on the first run (EM Express does not load yet, see Limitations), Java reports Windows 10 and can use the large address space, Go 1.26 programs run, MariaDB, the Windows App SDK runtime of PowerToys loads, and `rustup` works.
- **Upstream sync #5:** ReactOS master `8fe3cee0560` (96 upstream commits, including the new USB3 stack, which NitroOS does not enable by default yet).

### What reactos-nitro adds on top of ReactOS
Everything from the previous releases, plus the following in this release.

#### Networking
IPv6 on by default (see Highlights and the IPv6 notes under Limitations). Also: IPv4 multicast with IPv6 on; a UDP "port unreachable" reported as `WSAECONNRESET` for both families, as on Windows; IPv4 answers datagrams to closed ports; `localhost` resolves to `::1` first, as on Windows; firewall Allow rules with a condition the filter cannot match are refused (narrower than Windows, never broader); a DHCP client crash with two adapters fixed; TCP, AFD and DNS fixes.

#### NTFS and storage
NTFS-NG group commit, faster directory listing and small-file reads and creates, caches that scale with memory and shrink under pressure, extended directory change notifications, 512 KB ATA commands on AHCI, and write-through on AHCI made durable (queued FUA only on drives that advertise it).

#### Kernel and memory
The 64-bit data corruption fix, the 128 TiB user address space, 8 TB reserved sections, a real `FlushViewOfFile`, page-file clustering and read-ahead, the Filter Manager, wait completion packets and reserve objects (Go 1.26), more registry calls (NtQueryMultipleValueKey, NtCompactKeys, the transacted key calls), and sessions P3 and P4 (a second session with its own win32k, off by default behind a flag).

#### Security
The cryptographic random number generator, service virtual accounts, registry security descriptors (audit mode), NTLM, and 8 security fixes described generically below.

#### Display and compositor
More of Windows.UI.Composition and DirectComposition (DesktopWindowTarget, CompositorController, nine-grid brushes, interaction trackers), redirected window surfaces with dirty-rectangle presentation (off by default), DirectWrite fallback fonts, robust GDI arcs and ellipses, Direct3D 11 WARP devices created as on Windows.

#### WoW64
32-bit processes can save, load and replace registry hives and start 32-bit children under a 32-bit debugger, and more window messages are translated (WM_HELP, owner-draw, MDI create, drag and IME messages).

#### Locales and setup
231 locales from Unicode CLDR 49, 143 time zones, event logs sized as on Windows 10, help and support links that point to NitroOS, and "based on ReactOS" wording in the watermark, the About box and setup.

#### Other
Heap and exception performance (lock-free vectored handlers, a heap front end at the Windows 10 thresholds), `QueueUserWorkItem` 3.1 times faster, Software Licensing answers that Office needs, the Authenticode signing APIs, Little CMS 2.20 in mscms, and reproducible-build options.

## Bug fixes

The 453 changes on the fork's first-parent history between `nitro-2026.11-1` and this release (451 merges and 2 direct commits), grouped by area. Each line links the commit on the fork. 8 security-relevant fixes are described generically. This section lists only what is new in 2026.11-2; everything from 2026.11-1 is included (see its section below).

<details><summary>Kernel: Ke/HAL/amd64 (12 fixes)</summary>

- An interrupt that joins a shared vector gets its dispatch routine (disconnecting the vector's first interrupt jumped to address 0) ([7349b6c07a7](https://github.com/nitroos-org/reactos/commit/7349b6c07a7))
- The amd64 KDBG backtrace reads only mapped, canonical memory and stops cleanly on a bad frame instead of faulting in the debugger ([8346bb76e77](https://github.com/nitroos-org/reactos/commit/8346bb76e77))
- KDBG resumes correctly after its own breakpoint (cont no longer crashes), and a cleared breakpoint is not planted again ([cea65a0ef0f](https://github.com/nitroos-org/reactos/commit/cea65a0ef0f))
- Amd64 restarts an interlocked S-list pop that faulted on an entry another processor popped and freed (bugcheck 0x50 under fast thread create/exit) ([fc5faf7bc78](https://github.com/nitroos-org/reactos/commit/fc5faf7bc78))
- Wait completion packets without a kernel thread each: a wait block satisfied from the signal path queues the packet (no per-process or system cap needed; behaviour as measured on Windows 10) ([1fb882613b6](https://github.com/nitroos-org/reactos/commit/1fb882613b6))
- Explicit reserves below 64 KB refused as on Windows 10 (legacy VDM reserves kept); kdb prints the saved fault address; PageFaultAddress and MmPager tests made robust ([ee3abfd5565](https://github.com/nitroos-org/reactos/commit/ee3abfd5565))
- Amd64 user exception dispatch raises a stack overflow before retrying without extended state; unwinder skips spare codes instead of asserting; UserModeException expectations for AMD ([22e064a63b8](https://github.com/nitroos-org/reactos/commit/22e064a63b8))
- Amd64 access violations report the faulting address saved on entry, not a late CR2 read (JVM safepoint/implicit null-check crashes) ([a2eae093d2f](https://github.com/nitroos-org/reactos/commit/a2eae093d2f))
- KeQueryBasePriorityThread reads the thread's own process, so a query during a detach no longer faults under the thread lock (soak hang and BAD_POOL_CALLER); amd64 bugchecks IRQL_GT_ZERO_AT_SYSTEM_SERVICE as i386 does ([f3ead6b0713](https://github.com/nitroos-org/reactos/commit/f3ead6b0713))
- Write-protected system image pages clear the bit the CPU checks on the SMP kernel; KDBG writes kernel code through the physical alias ([ed91792ca48](https://github.com/nitroos-org/reactos/commit/ed91792ca48))
- MmAllocatePagesForMdl zeroes the pages it returns unless the caller asks otherwise; physical-range retry after purging standby; #GP report checks the address before reading it ([10311c6383a](https://github.com/nitroos-org/reactos/commit/10311c6383a))
- The x86 APIC HAL reports the IRQL a vector was allocated with when a shared I/O APIC input is translated again (devices sharing a line connected at IRQL 26 and 10 with separate locks: bugcheck 0x0F in KiChainedDispatch with e1000 ... ([0319e2e6bed](https://github.com/nitroos-org/reactos/commit/0319e2e6bed))

</details>

<details><summary>Kernel: Mm/Cc (41 fixes)</summary>

- MM page waits: a fault waits for the I/O on a busy section page instead of a tick (segment-lock-only sites keep the tick wait) ([2275b96de63](https://github.com/nitroos-org/reactos/commit/2275b96de63))
- Cc views unmapped lazily are flushed from the TLB in batches, and no page, segment reference, commit or range of such a view is released before its flush (small_read 1.4-1.5x) ([2c741bf8156](https://github.com/nitroos-org/reactos/commit/2c741bf8156))
- The lazy writer locks the file for the flush when it deletes a cache map (a paging write could set a valid data length above the file size) ([af336ad3e4c](https://github.com/nitroos-org/reactos/commit/af336ad3e4c))
- The CacheAligned pool types return cache-line-aligned blocks (small blocks carved from a larger one) ([0935758dda5](https://github.com/nitroos-org/reactos/commit/0935758dda5))
- The lazy writer keeps a range pinned for writing out of its writes until it is unpinned (at most 10 s), so a file system's half-made changes never reach the disk ([0303611690c](https://github.com/nitroos-org/reactos/commit/0303611690c))
- SystemPerformanceInformation reports FreeSystemPtes; the MmMdl kmtest no longer leaks 512 system PTEs per run ([cc1c9a703a6](https://github.com/nitroos-org/reactos/commit/cc1c9a703a6))
- A contiguous allocation fails cleanly when its pages cannot be mapped (no assert on system PTE exhaustion) ([ab5dd1d138a](https://github.com/nitroos-org/reactos/commit/ab5dd1d138a))
- A cached contiguous block from nonpaged pool is cache-line aligned (i386 e1000 had no network since the cached descriptor rings) ([74bac482445](https://github.com/nitroos-org/reactos/commit/74bac482445))
- A data view cannot be reprotected beyond the protection it was mapped with ([9804d2b14f0](https://github.com/nitroos-org/reactos/commit/9804d2b14f0))
- A section page can be mapped by more than 511 address spaces (the 512th process mapping a shared page such as ntdll's bugchecked MEMORY_MANAGEMENT); 64-bit entries get a 24-bit share count, 32-bit counts saturate ([fffbcad31be](https://github.com/nitroos-org/reactos/commit/fffbcad31be))
- Amd64 sparse prototype PTE store: a leaked chunk stays counted to its owner, Debug fault-injection knobs, documented commit charge, and tests for the per-process and system share of the range ([954cb6b70f6](https://github.com/nitroos-org/reactos/commit/954cb6b70f6))
- The NT default critical section timeout (30 days) instead of 2.5 minutes (a lock held that long by a software renderer raised STATUS_POSSIBLE_DEADLOCK) ([93f3e0883a6](https://github.com/nitroos-org/reactos/commit/93f3e0883a6))
- A 64-bit process without LARGEADDRESSAWARE gets system-chosen addresses below 2 GB (relocated DLLs, allocations and views without a requested address) ([256f22cf5a4](https://github.com/nitroos-org/reactos/commit/256f22cf5a4))
- Reapply "Merge: amd64 SEC_RESERVE page-file sections up to 8 TB (sparse Prototype PTE store: charged as commit, resident store capped at 1/32 of RAM, bounded page wait) and a section view keeps the protection limits of Windows 10 ... ([0dbac997704](https://github.com/nitroos-org/reactos/commit/0dbac997704))
- Revert "Merge: amd64 SEC_RESERVE page-file sections up to 8 TB (sparse Prototype PTE store: charged as commit, resident store capped at 1/32 of RAM, bounded page wait) and a section view keeps the protection limits of Windows 10 ... ([54bd9ff7242](https://github.com/nitroos-org/reactos/commit/54bd9ff7242))
- A relocated 64-bit DYNAMICBASE image is placed high, as on Windows (the .NET JIT no longer recompiles methods without optimization: PowerShell 7 arithmetic loop 3x faster) ([069e20aaee2](https://github.com/nitroos-org/reactos/commit/069e20aaee2))
- The VDL-limited image page-in read is clamped to the length asked for (no MDL longer than the read for a truncated image section) ([c1bf3f52732](https://github.com/nitroos-org/reactos/commit/c1bf3f52732))
- Amd64 SEC_RESERVE page-file sections up to 8 TB (sparse Prototype PTE store: charged as commit, resident store capped at 1/32 of RAM, bounded page wait) and a section view keeps the protection limits of Windows 10 (NOACCESS views) ([74e7a84611f](https://github.com/nitroos-org/reactos/commit/74e7a84611f))
- The PhysicalMemory user-map bound is computed without 64-bit wrap ([7851c23239d](https://github.com/nitroos-org/reactos/commit/7851c23239d))
- User-mode map of \Device\PhysicalMemory past the highest RAM page at NT 10 (bounded by the CPU's physical address width); views starting past a section with no size are refused before any size arithmetic ([63dd3eebc0a](https://github.com/nitroos-org/reactos/commit/63dd3eebc0a))
- A section view keeps the protection it was mapped with: no protection change or commit beyond it (STATUS_SECTION_PROTECTION, as Windows 10) ([653404cbd84](https://github.com/nitroos-org/reactos/commit/653404cbd84))
- Process start-up stack 3 pages as on Windows (manifest code no longer copies its XML buffer per element); stack overflow from the third page and top-guard re-arm as on Windows 10 ([3d78a53bcb1](https://github.com/nitroos-org/reactos/commit/3d78a53bcb1))
- A guard page in the last pages of a stack raises the stack overflow again after an earlier one (JVM StackOverflowError on worker threads) ([bd09f92a4d8](https://github.com/nitroos-org/reactos/commit/bd09f92a4d8))
- A file flush harvests the dirty bits of every user mapping (non-cached reads see mapped writes, as measured on Windows 10), flush write failures are reported, writes in flight are waited for ([a8720ca4f40](https://github.com/nitroos-org/reactos/commit/a8720ca4f40))
- NitroPager follow-ups: balancer pass count (no lost wakeup), read-ahead wait flag cleared per fault in a private ETHREAD byte, scarce-slot hysteresis, copies-dropped/read-ahead-wait counters ([479fc0c9dd3](https://github.com/nitroos-org/reactos/commit/479fc0c9dd3))
- Amd64 requires CMPXCHG16B as Windows 8.1+ (16-byte SLISTs for the 128 TiB range); user page-table bounds through PML4 slot 255; 64-bit commitment counts; VirtualAllocLarge checks commit accounting ([35b8e737144](https://github.com/nitroos-org/reactos/commit/35b8e737144))
- Debug builds bugcheck 0xA / 0xD1 on a kernel page fault at raised IRQL, as Windows (Release unchanged) ([795528a4dcc](https://github.com/nitroos-org/reactos/commit/795528a4dcc))
- Amd64 user address range 128 TiB as on Windows 8.1+ (MariaDB InnoDB 8 TiB reserve, Java ZGC) ([d740c21159e](https://github.com/nitroos-org/reactos/commit/d740c21159e))
- A process created into another session joins it only while the session is live (else ACCESS_DENIED); CreateProcessAsUser cleans up every failure path; a session's last process leaves it once ([6ae175c43a3](https://github.com/nitroos-org/reactos/commit/6ae175c43a3))
- FlushViewOfFile takes dirty bits in batches with one TLB flush per batch and walks large views in 4 MB chunks, dropping the locks between chunks ([c90e3d526bf](https://github.com/nitroos-org/reactos/commit/c90e3d526bf))
- NitroPager reads and writes the page file in clusters of up to 256 KB, keeps free slots in runs, waits once for the balancer instead of reading a single page, and wakes every waiter of a balancer pass (1 GB second pass 21 s -> ... ([cafce2fe61b](https://github.com/nitroos-org/reactos/commit/cafce2fe61b))
- FlushViewOfFile writes the view's dirty pages to the file (MmFlushVirtualMemory was a stub); data written through a mapped view survives a power cut after FlushViewOfFile + FlushFileBuffers ([bfa611aea25](https://github.com/nitroos-org/reactos/commit/bfa611aea25))
- After boot a freed page goes to the head of the free lists, so never-touched memory is not handed out first ([3892aa1299a](https://github.com/nitroos-org/reactos/commit/3892aa1299a))
- Session images (one address, per-session pages, cookie and protections; session imports per importer), gated by NitroSessions (off by default) ([ccdf3f2e643](https://github.com/nitroos-org/reactos/commit/ccdf3f2e643))
- No read-ahead retry from a retired paging file (STATUS_FILE_INVALID instead of a NULL dereference), prefetch statistics only without a retry ([b6d91250222](https://github.com/nitroos-org/reactos/commit/b6d91250222))
- Contiguous and physical-range page searches never take a standby page (data corruption / kernel #GP under memory pressure with NitroPager); amd64 reports an unexplained kernel #GP on the debug port ([7350df4d988](https://github.com/nitroos-org/reactos/commit/7350df4d988))
- A failed read-ahead page no longer fails the faulting page (re-read alone); read-ahead pages signal their in-page event ([5a6daf7ed33](https://github.com/nitroos-org/reactos/commit/5a6daf7ed33))
- NitroPager reads up to 15 following page-file pages in one I/O on a page-file fault (1 GB second pass 39-86 s -> 7-16 s) ([1a9647bc53a](https://github.com/nitroos-org/reactos/commit/1a9647bc53a))
- Cached sequential read at Windows 10 parity (kernel gap-search hint, view lookup from the last hit, resident pages of a view mapped in one pass, paging reads up to 256 KB) ([31128097956](https://github.com/nitroos-org/reactos/commit/31128097956))
- With NitroPager on and a paging file present, private pageable user commitment is limited by RAM plus paging files (MmTotalCommitLimit minus headroom and the critical reserve) and waits for the paging file to grow; each VAD ... ([a572caf5b65](https://github.com/nitroos-org/reactos/commit/a572caf5b65))
- Callers that used MiRemoveAnyPage/MiRemoveZeroPage's 0 as a page now wait for the balancer (bounded) or fail cleanly; MiFillSystemPageDirectory re-tests the PDE after the wait (review rvpagerfu) ([e8337bc0613](https://github.com/nitroos-org/reactos/commit/e8337bc0613))

</details>

<details><summary>Kernel: Ob/Se/Ps/Ex/registry (46 fixes)</summary>

- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([1b87351e57e](https://github.com/nitroos-org/reactos/commit/1b87351e57e))
- Registry DACL propagation: a hive root inherits from the root of its class, a parent the caller cannot read passes on nothing ([7cc15233d0e](https://github.com/nitroos-org/reactos/commit/7cc15233d0e))
- No kernel handle and pool leak on each device start: resource-map keys, interface GUID string, device security descriptor, NDIS bind registry path ([a50eb967e37](https://github.com/nitroos-org/reactos/commit/a50eb967e37))
- Hive key flags follow-ups: one-shot upgrade, ControlSet keys and the WoW64 view like Windows, upgrade never rewrites an admin-changed key ([277652ed299](https://github.com/nitroos-org/reactos/commit/277652ed299))
- Registry DACL propagation leaves keys that are not auto-inherited alone and flags them protected, as Windows does ([fb5ddc3fc1a](https://github.com/nitroos-org/reactos/commit/fb5ddc3fc1a))
- No handle to a process or thread before its creator inserted it (bugcheck 0x1E in ObInsertObject from PspCreateProcess) ([04d7f27f30e](https://github.com/nitroos-org/reactos/commit/04d7f27f30e))
- System hive keys carry the Windows DACL control flags (auto-inherited, protected), existing installs upgraded at logon ([b0192d78f76](https://github.com/nitroos-org/reactos/commit/b0192d78f76))
- Registry DACL merge drops redundant inherited ACEs and marks covered copies inherit-only, as Windows does ([8ceb8813825](https://github.com/nitroos-org/reactos/commit/8ceb8813825))
- A DACL-only query of a registry key judges inherited ACEs with the key's owner ([2cef8ad66c5](https://github.com/nitroos-org/reactos/commit/2cef8ad66c5))
- SetSecurityInfo on a registry key does DACL auto-inheritance (children whose DACL is the parent's inherited tail follow it; any other key is left alone) ([26823e845de](https://github.com/nitroos-org/reactos/commit/26823e845de))
- NtUnloadKey no longer fails with STATUS_CANNOT_DELETE for keys waiting only on their delayed release ([1d3537408c8](https://github.com/nitroos-org/reactos/commit/1d3537408c8))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([ee2a965c434](https://github.com/nitroos-org/reactos/commit/ee2a965c434))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([33865c274e6](https://github.com/nitroos-org/reactos/commit/33865c274e6))
- NtQueryOpenSubKeys(Ex) keep their temporary key handle in the kernel handle table ([399df85065a](https://github.com/nitroos-org/reactos/commit/399df85065a))
- Tokens and objects created with an explicit SACL report SE_SACL_AUTO_INHERITED, as on Windows ([bbeee7e45c4](https://github.com/nitroos-org/reactos/commit/bbeee7e45c4))
- Implement NtQueryMultipleValueKey, NtQueryOpenSubKeysEx and NtCompactKeys (validated no-op) ([ba4a1250162](https://github.com/nitroos-org/reactos/commit/ba4a1250162))
- KUSER_SHARED_DATA.NtBuildNumber holds the build number (19045) as on Windows 10 (it read 0) ([69e720a9017](https://github.com/nitroos-org/reactos/commit/69e720a9017))
- Registry ACL R4: keys report and change their own security descriptor (owner checks, SACL with ACCESS_SYSTEM_SECURITY, notifications, last write time) as measured on Windows 10; opens are not enforced yet ([798ee48af4e](https://github.com/nitroos-org/reactos/commit/798ee48af4e))
- 32-bit processes under WoW64 can save, load, unload and replace registry hives (the NtSaveKey/NtLoadKey family had no WoW64 thunks) ([de119b52fcc](https://github.com/nitroos-org/reactos/commit/de119b52fcc))
- Registry KCB fixes: the delayed-close size is clamped to its 12-bit field (a large DelayCloseSize no longer bugchecks), MaxValueDataLen above 64 KB is not truncated (i386 Debug assertion), and a root key's NCB failure does not ... ([d8b054455ea](https://github.com/nitroos-org/reactos/commit/d8b054455ea))
- A registry name control block reference count no longer wraps after 65535 open keys of one name (the block was freed while still in use: bugcheck 0x7E / pool corruption) ([13b4c7d7e9b](https://github.com/nitroos-org/reactos/commit/13b4c7d7e9b))
- Existing event logs take the MaxSize of the registry (grown in place or by moving the wrapped records, never truncated); the old 512 KB/7-day defaults migrate to the Windows 10 values ([745cb56d97c](https://github.com/nitroos-org/reactos/commit/745cb56d97c))
- Registry ACL R3 follow-ups (storage switches only from admin-protected keys, creator descriptor checked as on Windows, bounded security-cell cache for linear hive loads), gated with the setup-time NULL-SACL templates ([58ffde8e4d4](https://github.com/nitroos-org/reactos/commit/58ffde8e4d4))
- GCC __writeeflags is a compiler memory barrier (memory clobber), so no access moves across the popf that restores interrupts; the per-site barriers it makes redundant are removed ([e4c5eb694d5](https://github.com/nitroos-org/reactos/commit/e4c5eb694d5))
- Amd64 ERESOURCE lock and per-CPU handle cache held with interrupts disabled instead of an IRQL raise/lower pair, NTFS-NG call-site accounting lock-free (registry open/close -22%, events -15%, file handles -16%); IRQL benchmark ... ([b67b107c313](https://github.com/nitroos-org/reactos/commit/b67b107c313))
- A present NULL DACL or SACL (offset 0) is a valid relative security descriptor, as on Windows; the registry root descriptors keep the NULL SACL present like Windows 10 ([824a4cfaacd](https://github.com/nitroos-org/reactos/commit/824a4cfaacd))
- Registry hive roots, SAM, SECURITY and the override keys get the Windows 10 security descriptors at build and setup time (mkhive, usetup, samsrv, userenv; nothing enforced yet) ([6d9adbf16b0](https://github.com/nitroos-org/reactos/commit/6d9adbf16b0))
- Registry ACL R3: keys store a real security descriptor on create (inherited from the parent as Windows does, shared cells, kept across save/reload/rename); queries and opens unchanged ([edf6b377992](https://github.com/nitroos-org/reactos/commit/edf6b377992))
- RegLoadMUIStringW follows the documented contract (non-@ values, pcbData, base directory, truncation); EnumDynamicTimeZoneInformation sets ERROR_SUCCESS (advapi32 registry winetest 530 -> 68 failures) ([0383ed8265f](https://github.com/nitroos-org/reactos/commit/0383ed8265f))
- SetEntriesInAcl REVOKE_ACCESS keeps the trustee's deny entries and old entries keep their order; registry functions on the HKEY_PERFORMANCE_* keys answer as Windows ([9b8068114a9](https://github.com/nitroos-org/reactos/commit/9b8068114a9))
- Registry ACL audit mode, default on, no change to any open or create (logs what Windows would deny; /REGACL boot switch; the log writer stops before the file systems at shutdown) ([e278fb01803](https://github.com/nitroos-org/reactos/commit/e278fb01803))
- SeFilterToken treats NULL optional lists as none (no empty restricted token); HKEY_PERFORMANCE_DATA serves Counter/Help/Explain names by prefix with the End Marker entry; advapi32 registry and security winetests run to the end ([fd3ce79d791](https://github.com/nitroos-org/reactos/commit/fd3ce79d791))
- Windows.Foundation.Metadata.ApiInformation in wintypes (answers what NitroOS provides: contracts as RoIsApiContractPresent, registered classes, own members), registered in both registry views ([78c08d0cc6c](https://github.com/nitroos-org/reactos/commit/78c08d0cc6c))
- NtSetIoCompletionEx uses its IoCompletionReserve as packet storage (one packet per reserve, as on Windows), NtQueryObject handle flags (Inherit as BOOLEAN, protect-from-close) and non-paged pool type as on Windows 8+ ([cae04d097f4](https://github.com/nitroos-org/reactos/commit/cae04d097f4))
- Kernel routines drivers import (ExAllocatePool2/3, IoCreateSystemThread, IoWMISetNotificationCallback, IoValidateDeviceIoControlAccess, wdmsec IoCreateDeviceSecure, Ob WithTag, processor groups, extended lookasides), first-call ... ([310806ab075](https://github.com/nitroos-org/reactos/commit/310806ab075))
- The 32-bit registry view holds the same Windows NT\CurrentVersion version values as the 64-bit view, as on Windows ([51190baa432](https://github.com/nitroos-org/reactos/commit/51190baa432))
- The registry value CurrentVersion is "6.3" on Windows 10, as on Windows (installers compare it as a string) ([661780db960](https://github.com/nitroos-org/reactos/commit/661780db960))
- The configuration manager finds a value by name through a per-key table of value names and reads value lists under the shared KCB lock; RegEnumValueA asks for each value once ([811f96f3679](https://github.com/nitroos-org/reactos/commit/811f96f3679))
- A failed open procedure takes back the handle counts instead of asserting; ConsoleCtrlEventRace no longer floods processes with handler threads ([e7401c36fb6](https://github.com/nitroos-org/reactos/commit/e7401c36fb6))
- Process creation into another session (SeTcbPrivilege, session must exist), CreateProcessAsUser through CreateProcessInternalW; Windows parity measured for a token naming a missing session (access denied) and a foreign-session ... ([e64860ec78e](https://github.com/nitroos-org/reactos/commit/e64860ec78e))
- Wait completion packets (NtCreate/NtAssociate/NtCancelWaitCompletionPacket) with Windows statuses; Go 1.26 programs start and run ([7822b8ede1a](https://github.com/nitroos-org/reactos/commit/7822b8ede1a))
- Win32k and its GDI drivers load as session images with NitroSessions; session-space lookaside lists and resources stay off the global lists (off by default) ([98fd21627ee](https://github.com/nitroos-org/reactos/commit/98fd21627ee))
- NtCreateKeyTransacted, NtOpenKeyTransacted(Ex) as system calls (no transaction manager: the handle is validated as on Windows); Office C2R's per-process virtual registry now installs ([9ecdda1f721](https://github.com/nitroos-org/reactos/commit/9ecdda1f721))
- NtAllocateReserveObject, NtQueueApcThreadEx with a user APC reserve, NtSetIoCompletionEx; wait completion packet entry points (not implemented) ([a009a857640](https://github.com/nitroos-org/reactos/commit/a009a857640))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([e546eb21b61](https://github.com/nitroos-org/reactos/commit/e546eb21b61))
- (part 2): object type locks are exclusive push locks that their owner may take again (no shared mode: no nested-shared self-deadlock), apitest ObjectLockStress; amd64 PSEH scope records stored member by member (SEH split scan: 0 ... ([590d4455811](https://github.com/nitroos-org/reactos/commit/590d4455811))

</details>

<details><summary>I/O + fs libs (4 fixes)</summary>

- Filter manager follow-ups: FsFilter callbacks for every operation and driver, deleted volumes live until their last reference (waited for on a thread of their own), device deletion notifies once ([8ae174c3b89](https://github.com/nitroos-org/reactos/commit/8ae174c3b89))
- Filter Manager review findings: post-create at PASSIVE, safe completion processing, section synchronization for minifilters, volume removal without dismount, message buffers as the WDK says, port lock not held across a send, fast ... ([822badfd265](https://github.com/nitroos-org/reactos/commit/822badfd265))
- Minifilter-grade filter manager (altitudes, instances, contexts, communication ports, fast I/O) with review fixes ([0f963c89734](https://github.com/nitroos-org/reactos/commit/0f963c89734))
- IoConnectInterruptEx no longer reports success for interrupts it did not connect: line-based connects the device's single translated line interrupt, message-based falls back to it (Version = CONNECT_LINE_BASED) when no message ... ([1854de0d618](https://github.com/nitroos-org/reactos/commit/1854de0d618))

</details>

<details><summary>NTFS (ntfsng) (29 fixes)</summary>

- Group commit for extending non-cached write-through writes (data before size kept; commit at flush, close, 32 MB or 1 s) ([631a88b46c4](https://github.com/nitroos-org/reactos/commit/631a88b46c4))
- NTFS-NG files no longer stuck until reboot after an open raced with the delete of an earlier file of the same MFT record ([c951061f764](https://github.com/nitroos-org/reactos/commit/c951061f764))
- NTFS-NG directory listing faster (no 8.3 test for long-only names, snapshot chunk reuse, larger inode hash, inode prefetch) ([404a6267585](https://github.com/nitroos-org/reactos/commit/404a6267585))
- NTFS-NG allocates after a free without waiting for the journal commit, skipping clusters whose free is not committed yet (and never refusing a write a full volume has room for); per-file tcc compiles -24% ([d330a85e7c8](https://github.com/nitroos-org/reactos/commit/d330a85e7c8))
- NTFS-NG FcbListLock is a guarded mutex, no IRQL raise/lower per FCB list operation (file open/close -3.5%, GetFileAttributes -6.3%) ([9c8861454ab](https://github.com/nitroos-org/reactos/commit/9c8861454ab))
- NTFS-NG frees clusters after waiting only for the in-flight transfers on those clusters (not every unlocked transfer on the volume) ([7bf3fa0567a](https://github.com/nitroos-org/reactos/commit/7bf3fa0567a))
- NTFS-NG page cache limit per mapping scales with memory (long-name directory listing 238 -> 6 ms, small reads 4-9x faster) ([750c86b0f09](https://github.com/nitroos-org/reactos/commit/750c86b0f09))
- NTFS-NG verbose dump shows the inode cache against its limits ([004d31b2a29](https://github.com/nitroos-org/reactos/commit/004d31b2a29))
- ReadDirectoryChangesExW and NtNotifyChangeDirectoryFileEx with FILE_NOTIFY_EXTENDED_INFORMATION records (NTFS-NG); Gradle 9 starts ([3a80a5bdb4e](https://github.com/nitroos-org/reactos/commit/3a80a5bdb4e))
- NTFS-NG builds each paging-write device request as a partial MDL of the caller's MDL, so no request MDL is freed while still mapped (Debug boot assert; leaked system mappings in Release) ([8610cae2ead](https://github.com/nitroos-org/reactos/commit/8610cae2ead))
- Fewer device register accesses per storage request (AHCI/IDE interrupt), flush SRBs completed at dispatch, and NTFS-NG skips its writeback scan when nothing was made dirty (FlushFileBuffers 1.6x, 4 KB requests ~20% faster on AHCI) ([7d1767391d4](https://github.com/nitroos-org/reactos/commit/7d1767391d4))
- NTFS-NG bounds the memory of its unused-inode list in bytes as well as by count ([63ab9828903](https://github.com/nitroos-org/reactos/commit/63ab9828903))
- NTFS-NG takes an existing FCB in the create walk and queries parked FCBs without the volume lock; the I/O manager offers FastIoQueryOpen for by-name attribute queries (git status 153 -> 93 ms) ([5ff04232822](https://github.com/nitroos-org/reactos/commit/5ff04232822))
- NTFS-NG unlocked paging reads with an unaligned tail, one volume lock per open of an existing file, a per-directory name cache; CopyFileEx reads small sources through the cache (tree copy 3x faster) ([452b419126c](https://github.com/nitroos-org/reactos/commit/452b419126c))
- NTFS-NG sizes a decompressed runlist from its mapping pairs instead of a whole page (nonpaged per cached inode ~11.4 KB -> ~3.7 KB) ([f31eaca477b](https://github.com/nitroos-org/reactos/commit/f31eaca477b))
- NTFS-NG gives its nonpaged inode and page cache back while the Mm low-memory condition is signalled ([68ef9520a00](https://github.com/nitroos-org/reactos/commit/68ef9520a00))
- ATAPI sends queued FUA only to drives that advertise it (write-through durable on AHCI); NTFS-NG write-through data and journal slots in flight together, FUA in place of barrier flushes where honoured ([f50e8be35c6](https://github.com/nitroos-org/reactos/commit/f50e8be35c6))
- AHCI channels issue 512 KB ATA commands to 48-bit LBA disks (PATA/ATAPI unchanged); NTFS-NG pure-growth appends take PagingIoResource shared and up to 4 paging write transfers of one stream overlap with the initialized size ... ([2f50dc84a74](https://github.com/nitroos-org/reactos/commit/2f50dc84a74))
- NTFS-NG sets ARCHIVE on rename and on SetFileTime through a handle that wrote (as Windows 10, measured); STATUS_UNEXPECTED_IO_ERROR maps to ERROR_IO_DEVICE; a write-blocked NTFS-NG journal logs one event in Release builds ... ([623f23b85ad](https://github.com/nitroos-org/reactos/commit/623f23b85ad))
- NTFS-NG keeps a compact stat of evicted inodes (direct-mapped by record number, voided when the inode is loaded again) so a directory listing does not re-read every file's record at low memory; 1 GB: dir_enum 1954 -> 88 ms ... ([db05dd62c5d](https://github.com/nitroos-org/reactos/commit/db05dd62c5d))
- NTFS-NG retained journal transactions (a small durable commit stops at its COMMITTED header; its pages go in place at a later checkpoint, two slot areas alternate, freed clusters are not reused before the checkpoint ... ([307ad8bf3ca](https://github.com/nitroos-org/reactos/commit/307ad8bf3ca))
- NTFS-NG keeps recent directory security descriptors (no device read per create), the lazy writer leaves dirty data younger than 3 s alone unless the cache is under pressure, and a cache map uninitialized to zero purges before ... ([74349a6ce7b](https://github.com/nitroos-org/reactos/commit/74349a6ce7b))
- A section-view fault that cannot get a page for its page table returns STATUS_NO_MEMORY (MmHoldPageTable faults the paging levels in itself) so MmAccessFault drops the address-space lock, waits for the balancer and retries ... ([53a004d4e37](https://github.com/nitroos-org/reactos/commit/53a004d4e37))
- Cc writes back in 1 MB requests of up to 4 adjacent views and starts write-behind as soon as a writer leaves much dirty data; NTFS-NG paging writes go to the device from the caller pages with every request of a transfer in ... ([3dec5f68428](https://github.com/nitroos-org/reactos/commit/3dec5f68428))
- (part 1 of 2): NTFS-NG directory queries reject names from the literal ends of the expression (winsxs continuation query 0.54 -> 0.017 ms), the native side of a WoW64 process creates no activation context, the LCID index table is ... ([89cef7dafaa](https://github.com/nitroos-org/reactos/commit/89cef7dafaa))
- Dirty cache data is paced by the lazy writer's progress past the dirty threshold instead of a clock tick from a quarter of it; NTFS-NG asks CcCanIWrite before taking its resources; 64-page flush clusters and a 256 KB write-back ... ([53d949b802f](https://github.com/nitroos-org/reactos/commit/53d949b802f))
- NTFS-NG keeps what a directory listing and a small-file read need cached (unused inodes and idle FCBs scale with RAM, 4096/1024 min, 32768 max; FcbCacheMax still overrides), no view padding in the purge/flush range; 10k-entry ... ([bb0ba444588](https://github.com/nitroos-org/reactos/commit/bb0ba444588))
- The loader records every unresolved driver import (debugger line, System event, HKLM\SYSTEM\...\NitroOS\MissingDriverImports); ObRegisterCallbacks/ObUnRegisterCallbacks/ObGetFilterVersion for process and thread handles (callbacks ... ([3803829c883](https://github.com/nitroos-org/reactos/commit/3803829c883))
- Pager pacing slots by thread id with elapsed-time charging, writer stamp/count ordering (reader snapshots counts first), Want clamped on aging passes, exact /NITROPAGERDEBUG token, NTFS-NG takes the debug decision from the ... ([bab03062114](https://github.com/nitroos-org/reactos/commit/bab03062114))

</details>

<details><summary>Btrfs + other fs (3 fixes)</summary>

- A cancelled listen IRP that a connect already took off the queue is not unlinked twice (0x139 at shutdown) ([7a86e6b758a](https://github.com/nitroos-org/reactos/commit/7a86e6b758a))
- Btrfs allocates the disk space when SetEndOfFile grows a file (a full volume fails the call instead of losing mapped writes) ([036a438ee8d](https://github.com/nitroos-org/reactos/commit/036a438ee8d))
- Ext2 no longer fails fast when two threads miss the same block (racing getblk unlinked an unlinked buffer head) ([d2276da0acc](https://github.com/nitroos-org/reactos/commit/d2276da0acc))

</details>

<details><summary>win32k/GDI/USER (69 fixes)</summary>

- A desktop heap commits what DESKTOPINFO needs up front and never commits without a user mapping (creating many desktops in one process no longer fails; Debug builds bugchecked 0x50) ([52f73135ce7](https://github.com/nitroos-org/reactos/commit/52f73135ce7))
- D3D11/D3D10 CreateDevice without an adapter returns the Windows codes for UNKNOWN, REFERENCE and SOFTWARE ([a7ee0df4745](https://github.com/nitroos-org/reactos/commit/a7ee0df4745))
- D3D11/D3D10 devices of the WARP driver type are created on the WARP adapter like Windows ([50e6ff46f86](https://github.com/nitroos-org/reactos/commit/50e6ff46f86))
- EngLineTo steps only the visible part of a line; a dashed pen whose segments sum to 2^32 no longer divides by zero in the kernel ([15fb9057fd0](https://github.com/nitroos-org/reactos/commit/15fb9057fd0))
- Huge ellipse, arc, pie, chord and round rectangle boxes wrap their device coordinates to 28 bits like Windows instead of clamping ([494815ebcf5](https://github.com/nitroos-org/reactos/commit/494815ebcf5))
- Framebuf copies changed rectangles to the frame buffer once per clock tick instead of after every drawing call (BitBlt to a window 12 -> 7.1 ms, ScrollWindowEx -42%) ([3b3d553ac25](https://github.com/nitroos-org/reactos/commit/3b3d553ac25))
- Arc, Pie, Chord, Ellipse and RoundRect never divide by zero, overflow or stall on huge boxes; the work is proportional to the visible rows ([8f1fd735f36](https://github.com/nitroos-org/reactos/commit/8f1fd735f36))
- Amd64 GDI transform matrices truncate like i386 and Windows; the world-to-device matrix is rebuilt only when the mapping changes; MM_ISOTROPIC with a zero viewport width like Windows ([62a190d98ab](https://github.com/nitroos-org/reactos/commit/62a190d98ab))
- D2d1 compiles its shaders once per device, not per device context (Wine 3bb5938957f, 50c7c25cfa8): Word cold start compiles 168 shaders instead of 768 ([4e220aaf32b](https://github.com/nitroos-org/reactos/commit/4e220aaf32b))
- Window redirection level 1: a burst of scrolls is presented once per frame and its end reaches the screen within two frames (ScrollWindowEx at L1 faster than L0) ([65c06523bba](https://github.com/nitroos-org/reactos/commit/65c06523bba))
- Wide pens: Arc, Pie, Chord, Ellipse and RoundRect are stroked paths rotated with the world transform, as on Windows; path and region code safe at extreme coordinates ([cff3d913564](https://github.com/nitroos-org/reactos/commit/cff3d913564))
- A repeated DwmExtendFrameIntoClientArea keeps the window's redirection surface (black first Firefox x86 frame at window-surfaces level 1) ([cf2c3b2604c](https://github.com/nitroos-org/reactos/commit/cf2c3b2604c))
- Wined3d client threads block instead of spinning while the command-stream thread is busy (Word heavy cold start CPU halved) ([152624de716](https://github.com/nitroos-org/reactos/commit/152624de716))
- Bezier flattening in 64-bit arithmetic (no kernel divide error for curves near the coordinate limits) ([7eea3e86764](https://github.com/nitroos-org/reactos/commit/7eea3e86764))
- Amd64 coordinate transforms round to nearest like i386 and Windows (LPtoDP/DPtoLP no longer truncate) ([943d060a59a](https://github.com/nitroos-org/reactos/commit/943d060a59a))
- Bezier flattening keeps its points when the buffer grows (no uninitialised pool memory in large curves) ([1676c9f5a1f](https://github.com/nitroos-org/reactos/commit/1676c9f5a1f))
- A WIC bitmap render target keeps the bitmap's pixels it does not draw over, and its target bitmap is premultiplied (measured on Windows 10) ([9704ac4f853](https://github.com/nitroos-org/reactos/commit/9704ac4f853))
- Mesa3D LLVM pack missing is loud (banner, renderer file) and an error with NITRO_REQUIRE_LLVM_PACKS ([b97a406903c](https://github.com/nitroos-org/reactos/commit/b97a406903c))
- Wide pen widths under the DC transform for Arc, Pie, Chord, Ellipse, RoundRect, Rectangle, Polygon and stroked paths; arcs reverse under a flipping world transform ([df60e85898c](https://github.com/nitroos-org/reactos/commit/df60e85898c))
- Mesa shader disk cache on Windows (llvmpipe/lavapipe packs 26.3.0-dc2): shaders compiled once per user, protected cache directories ([20cb411e10f](https://github.com/nitroos-org/reactos/commit/20cb411e10f))
- A layered window that has had neither SetLayeredWindowAttributes nor UpdateLayeredWindow is not drawn ([4631d7e4b35](https://github.com/nitroos-org/reactos/commit/4631d7e4b35))
- Direct2D CombineWithGeometry (union, intersect, xor, exclude) ([dfc1fe5a4a2](https://github.com/nitroos-org/reactos/commit/dfc1fe5a4a2))
- Direct2D bitmaps that cannot draw keep a shader resource view when their texture can be sampled (Excel's formula bar, grid and tabs no longer black) ([b2f5f3c2480](https://github.com/nitroos-org/reactos/commit/b2f5f3c2480))
- D3D11 reports pixel-shader stencil reference only at feature level 11_0 and above (fixes the d3d11 winetest crash in test_stencil_export) ([71d1a96b00b](https://github.com/nitroos-org/reactos/commit/71d1a96b00b))
- TranslateCharsetInfo(TCI_SRCLOCALE) fails for an LCID Windows does not know (nl-SR and the other Wine-only locales), as measured on Windows 10 ([99038a9ac5d](https://github.com/nitroos-org/reactos/commit/99038a9ac5d))
- Win32k bounds: MaskBlt mask origin and extent checked (engine and driver blits), RLE decoding never reads past the captured bits, GetDIBits never copies more than the caller's buffer holds (as measured on Windows 10) ([7891ca42f57](https://github.com/nitroos-org/reactos/commit/7891ca42f57))
- TranslateCharsetInfo returns the locale's supported code pages in fsCsb[1] and knows the UTF-8 code page, as measured on Windows 10 ([bbb54efe139](https://github.com/nitroos-org/reactos/commit/bbb54efe139))
- DwmSetWindowAttribute returns E_INVALIDARG for the border, caption and text colour attributes, as Windows 10 19045 does ([1a49de12d7d](https://github.com/nitroos-org/reactos/commit/1a49de12d7d))
- Wide-pen Polyline/PolyPolyline/PolyBezier neither use nor move the current position and PolyBezierTo starts at it, as on Windows; pen width is in logical units under the mapping mode and world transform (elliptical pen for ... ([d0f86e700da](https://github.com/nitroos-org/reactos/commit/d0f86e700da))
- Direct2D batches consecutive ellipses, rounded rectangles, paths and strokes with the same brush and transform into one draw per shape stream (FillEllipse x500 6.3x faster; images unchanged) ([6211cbd2737](https://github.com/nitroos-org/reactos/commit/6211cbd2737))
- GDI arcs, pies, chords and ellipses draw the same pixels into a window and a memory DC (DC origin rounding, pie/chord brush origin, 45-degree dash axis) ([50a185c1dc6](https://github.com/nitroos-org/reactos/commit/50a185c1dc6))
- GDI shapes under transforms: wide-pen Polygon no longer transformed twice, a rotated Rectangle reads a current world transform, flipped axes order the device corners; wide-pen Rectangle outline independent of the current position ([3bcf3621f3c](https://github.com/nitroos-org/reactos/commit/3bcf3621f3c))
- Redirected window surfaces R4: each GDI primitive records the area it drew, up to 8 dirty rectangles per window, EndPaint presents only what was drawn, the frame timer no longer blocks on the USER lock (level 1 LibreOffice redraw ... ([06121702b1e](https://github.com/nitroos-org/reactos/commit/06121702b1e))
- Direct2D draws SVG documents (paths with all commands, basic shapes, fill and opacity, viewBox and preserveAspectRatio) and command lists end their draw and play back on a device context ([e7f15b4ae66](https://github.com/nitroos-org/reactos/commit/e7f15b4ae66))
- Redirected window surfaces level 2 follow-ups (64-bit window edge in the screen copy, budget check shared by both paths, layered history ends with WS_EX_LAYERED, no stale surface under a snapshot blend, desktop paint failure ... ([4001a531b3c](https://github.com/nitroos-org/reactos/commit/4001a531b3c))
- Direct2D SVG documents (ID2D1SvgDocument / ID2D1SvgElement: empty document with a root svg element, element tree and attributes; drawing and parsing still stubs) ([0a73320ef02](https://github.com/nitroos-org/reactos/commit/0a73320ef02))
- Redirected window surfaces stage R2 (NitroRedirection >= 2): layered and glass windows composed from their surfaces; source ranges clipped in 64-bit; levels 0/1 unchanged ([fa14a2dae77](https://github.com/nitroos-org/reactos/commit/fa14a2dae77))
- Uxtheme DrawThemeParentBackgroundEx (WinDirStat's drive list was empty: the stub raised during dialog paint) ([9e58fb77c93](https://github.com/nitroos-org/reactos/commit/9e58fb77c93))
- An ended session's desktop windows go after CSRSS's last thread's own windows; surviving clients fail cleanly instead of using them; window-station delete closes under the USER lock ([64579f0bbfb](https://github.com/nitroos-org/reactos/commit/64579f0bbfb))
- A session's win32k tears down cleanly: the raw input thread ends when CSRSS is terminated, the desktop windows stay until CSRSS has no thread left ([dc15e2a50b1](https://github.com/nitroos-org/reactos/commit/dc15e2a50b1))
- WH_FOREGROUNDIDLE runs only when a thread really waits, not on every empty PeekMessage (SWT/Eclipse apps no longer spin at the splash), and LpkGetCharacterPlacement no longer reads past the caller's arrays ([7710c4da319](https://github.com/nitroos-org/reactos/commit/7710c4da319))
- Window station creation checks where the object landed, creates the switch event only after a successful insert, and never touches the new object when the name already existed (sessions) ([0a6d72171c4](https://github.com/nitroos-org/reactos/commit/0a6d72171c4))
- SetWindowPos/MoveWindow, WM_HELP, EDIT WM_UNDO and WM_MDICREATE leave the thread's last error as Windows does ([25438d769d4](https://github.com/nitroos-org/reactos/commit/25438d769d4))
- Sizing a window whose WM_GETMINMAXINFO says 'no maximum' (Chromium, Electron) no longer overflows into a MAXLONG-sized rectangle ([669b0f6d8ef](https://github.com/nitroos-org/reactos/commit/669b0f6d8ef))
- DirectWrite system fallback ends the symbol, punctuation and currency ranges with Lucida Console (DejaVu Sans Mono based), so Chrome's Tab-key hint (U+21E5) no longer draws as a box ([c436c3da74f](https://github.com/nitroos-org/reactos/commit/c436c3da74f))
- Sessions P3b piece 2: a second session with its own win32k (NitroSessions 5, off by default); window stations and desktops are used only from their own session ([8f5e594c925](https://github.com/nitroos-org/reactos/commit/8f5e594c925))
- Direct2D draws held-back solid fills together, wined3d sends only the state that changed on a context-state swap, and DirectWrite builds a font's character map once under a lock (fixes an occasional crash) ([5e404ec4cf5](https://github.com/nitroos-org/reactos/commit/5e404ec4cf5))
- Frame controls keep their Marlett fonts, font realization caches face names, the edit control looks lines up in an array, measured glyph advances are kept (window create/show/destroy 4.8x, edit scroll 5-10x faster) ... ([8f83d445021](https://github.com/nitroos-org/reactos/commit/8f83d445021))
- An owner deleting its DC or region takes the object's lock and gives the user attribute back in its own context ([d3ef2259b02](https://github.com/nitroos-org/reactos/commit/d3ef2259b02))
- A redirected DC holds a reference on its window's redirection record (no orphan reaper) ([86525d11cf4](https://github.com/nitroos-org/reactos/commit/86525d11cf4))
- DeleteDC of a window DC runs under the USER lock (the DCE list was changed without it); an owner frees a DC's attribute in its own context when another process held it ([232db1f845a](https://github.com/nitroos-org/reactos/commit/232db1f845a))
- StretchBlt SRCCOPY into 32 bpp with precomputed source columns (40-90x faster); text output hashes the glyph cache and reuses one glyph mask surface per string ([4b524fe4497](https://github.com/nitroos-org/reactos/commit/4b524fe4497))
- FreeType mono renderer no longer leaks its worker and pool on early returns (DirectWrite out-of-memory crash; also used by win32k); DirectWrite caches glyphs at sub-pixel positions (DrawText about 23x faster) ([6a803ddc5dc](https://github.com/nitroos-org/reactos/commit/6a803ddc5dc))
- A GDI object deleted while another thread holds it is freed by that thread in its owner's context; a lock re-checks owner and validity after waiting (fixes the destroy-while-drawing bugcheck) ([67f35d967cc](https://github.com/nitroos-org/reactos/commit/67f35d967cc))
- D3D11 shared resources across processes (legacy and NT handles, IDXGIKeyedMutex); opened section headers validated ([7c984af18ee](https://github.com/nitroos-org/reactos/commit/7c984af18ee))
- GDI batch, font buffer, request size and Eng entry point input checks; gdi32 ANSI extended font conversion ([f56490b0f9c](https://github.com/nitroos-org/reactos/commit/f56490b0f9c))
- User32 EDIT, COMBOBOX and MDICLIENT leave the caller's last error alone as on Windows ([6a6e212f2c9](https://github.com/nitroos-org/reactos/commit/6a6e212f2c9))
- User32 STATIC sets its FNID once (WM_NCCREATE) and sends no STN_ENABLE/DISABLE without a parent; EnableWindow/SetWindowLong leave the last error untouched as on Windows ([3bf6ba8b901](https://github.com/nitroos-org/reactos/commit/3bf6ba8b901))
- GdiSwapBuffers/SetPixelFormat no longer take the USER lock under a DC lock (session deadlock); redirection owner check, frame-timer budget, StretchDIBits hazard, PrintWindow rect, ExtFloodFill rect ([a79e6a5fbe4](https://github.com/nitroos-org/reactos/commit/a79e6a5fbe4))
- Mesa 26.3.0 GPU pack (llvmpipe, lavapipe, softpipe; LLVM 19.1.7), with the upstream llvmpipe indirect GS input fix ([5026f1d20c3](https://github.com/nitroos-org/reactos/commit/5026f1d20c3))
- A held CS_OWNDC/CS_CLASSDC DC draws the whole window again after a paint (clip region dropped before the visible region is restored) ([2b5e344c65f](https://github.com/nitroos-org/reactos/commit/2b5e344c65f))
- Redirected window surfaces stage R1 (NitroRedirection >= 1) ([734f0a8a6e9](https://github.com/nitroos-org/reactos/commit/734f0a8a6e9))
- Redirected window surfaces stage R0 (NitroRedirection, default 0) ([9f249a661d1](https://github.com/nitroos-org/reactos/commit/9f249a661d1))
- Direct2D built-in effects rendering ([2e082dbd99c](https://github.com/nitroos-org/reactos/commit/2e082dbd99c))
- Wined3d GLSL selects a geometry shader input vertex chosen at run time with constant indices (llvmpipe's GS JIT reads out of bounds for shader_in[expr]); Chromium/VS Code GPU process crash 7/20 -> 0/20 ([3b1ee2d30b6](https://github.com/nitroos-org/reactos/commit/3b1ee2d30b6))
- User32 fails a cross-process WM_COPYDATA with an unreadable parameter as Windows does (no sender crash); in-context WinEvent hooks load the hook DLL in the target by path (never into system, csrss, protected or other-session ... ([480ddcb9ee3](https://github.com/nitroos-org/reactos/commit/480ddcb9ee3))
- D2d1 registers every built-in effect (as creatable stubs), accepts stock/source/compute transform nodes, and ID2D1Effect::SetInput(NULL) clears the input; Word's NetUI windows now create swap chains and paint (splash, backstage ... ([ab11aa58b56](https://github.com/nitroos-org/reactos/commit/ab11aa58b56))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([3105fa30ff6](https://github.com/nitroos-org/reactos/commit/3105fa30ff6))
- Win32k font queries fail cleanly when the DC font handle names no font (no ASSERT/NULL use), the realization stays locked while its font is read, charset info returns DEFAULT_CHARSET with a cleared signature and unlocks the DC on ... ([2587a5813eb](https://github.com/nitroos-org/reactos/commit/2587a5813eb))

</details>

<details><summary>Console/csrss (8 fixes)</summary>

- SetConsoleOutputCP(CP_UTF8) works again (dotnet SDK crashed since TranslateCharsetInfo learned UTF-8) ([d1c5d463067](https://github.com/nitroos-org/reactos/commit/d1c5d463067))
- Csrss serves the requests of a thread it was not told about (thread-pool and RtlCreateUserThread threads calling CreateThread; Word no longer aborts after its splash) ([cb4b6977b00](https://github.com/nitroos-org/reactos/commit/cb4b6977b00))
- Consrv frees a deleted console and its frontend block (csrss grew ~760 B per console child), with a lookup count so a console being validated is never freed under it ([3a73841a116](https://github.com/nitroos-org/reactos/commit/3a73841a116))
- ConsoleCtrlEventRace checks that an unpaced burst of Ctrl+Break is delivered completely and one handler at a time, as on Windows ([bd88ade9e02](https://github.com/nitroos-org/reactos/commit/bd88ade9e02))
- The console input thread leaves its desktop before closing it (csrss no longer keeps a desktop handle per console), and a console is handed an input thread that stays until its window exists ([f5d651feafa](https://github.com/nitroos-org/reactos/commit/f5d651feafa))
- A failed thread insert gives back the process reference it took, so csrss no longer keeps handles of exited processes ([4c2ab8ff447](https://github.com/nitroos-org/reactos/commit/4c2ab8ff447))
- Basesrv registers a new thread only under the ids of the handle it was given, fetched once; csrsrv releases only what it took when a thread insert fails ([653a737898b](https://github.com/nitroos-org/reactos/commit/653a737898b))
- Basesrv takes process and thread ids from the handles and registers only the caller's child; csrss's Sb port serves only the session manager that started it ([b918ee0f992](https://github.com/nitroos-org/reactos/commit/b918ee0f992))

</details>

<details><summary>WoW64 (12 fixes)</summary>

- WoW64 thunks NtCreateProcess(Ex); 32-bit threads get the NT6 all-access mask ([b77759c6904](https://github.com/nitroos-org/reactos/commit/b77759c6904))
- Reported handle access without the internal protect-close bit, WoW64 object types table, invariant font signature and LCIDToLocaleName(0x1000) as on Windows 10 ([f7015e4f8dd](https://github.com/nitroos-org/reactos/commit/f7015e4f8dd))
- WoW64 thunks for NtQueryMultipleValueKey, NtCompactKeys, NtQueryOpenSubKeysEx, NtInitializeRegistry and NtLockProductActivationKeys ([4d4cdee584b](https://github.com/nitroos-org/reactos/commit/4d4cdee584b))
- NTLM without an external helper (NTLMv2 exchange and session security in secur32, response check in msv1_0, WoW64 thunks), RPC_C_AUTHN_WINNT for rpcrt4 clients and servers; network logons to blank-password accounts refused unless ... ([563181241cd](https://github.com/nitroos-org/reactos/commit/563181241cd))
- ICU data lists the locales the NLS gained (335 names, every one resolves); RtlLcidToLocaleName honours AllocateDestinationString (the x64 / WoW64 locale winetest no longer crashes) ([dddc1fa34de](https://github.com/nitroos-org/reactos/commit/dddc1fa34de))
- A 32-bit debugger can launch a 32-bit child under WoW64 (the native layer's debug print exceptions are continued, not left unhandled: the child no longer exits 0x40010006) ([35ba3032b45](https://github.com/nitroos-org/reactos/commit/35ba3032b45))
- Wow64ThreadSegments apitest (segment registers of 64-bit and WoW64 threads created and joined in a loop); verified clean on Intel P/E cores ([ed332ca1742](https://github.com/nitroos-org/reactos/commit/ed332ca1742))
- Ntdll_apitest FaultContext checks the exception record and context of concurrent faults exactly (x64 and WoW64) ([a85cbb86d35](https://github.com/nitroos-org/reactos/commit/a85cbb86d35))
- 32-bit processes get WM_NEXTMENU, the drag family, IME, WM_COPYGLOBALDATA and DDE messages translated under WoW64 ([af9a4988e19](https://github.com/nitroos-org/reactos/commit/af9a4988e19))
- WoW64 translates WM_HELP's HELPINFO both ways and passes owner-draw, MDI create, menu object and combo box info pointers for synchronous same-process sends ([e38c531248c](https://github.com/nitroos-org/reactos/commit/e38c531248c))
- WoW64 passes WM_GETDLGCODE, WM_NEXTDLGCTL, WM_PARENTNOTIFY and pointer messages with a NULL lParam instead of failing them (32-bit dialogs with scroll bars) ([ab002249c02](https://github.com/nitroos-org/reactos/commit/ab002249c02))
- The application compatibility cache is filled (basesrv inserts images the shim database has nothing for, checked by handle identity on local disks; layered or shimmed images never), keyed by NT path with size/time invalidation ... ([42c85b7aab3](https://github.com/nitroos-org/reactos/commit/42c85b7aab3))

</details>

<details><summary>Networking (115 fixes)</summary>

- Setup and the first start of an upgraded install no longer wait for the service manager when the network components are installed (about 2 minutes saved per install) ([ae33cd4badf](https://github.com/nitroos-org/reactos/commit/ae33cd4badf))
- The TCP/IPv6 component and its network connection properties page ([5d8e9bdc395](https://github.com/nitroos-org/reactos/commit/5d8e9bdc395))
- DHCP client: with two adapters the service no longer counts an empty read as an error or reads a freed protocol (service crash) ([d11a708ce1a](https://github.com/nitroos-org/reactos/commit/d11a708ce1a))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([04cb829e62f](https://github.com/nitroos-org/reactos/commit/04cb829e62f))
- Getsockname of an IPv6 TCP connection never holds the connection lock and the core lock together (deadlock with a link-local peer) ([56780be7fc1](https://github.com/nitroos-org/reactos/commit/56780be7fc1))
- Raw IPv6: an IPV6_HDRINCL source that is not on this machine is routed by the destination ([00e2f1e88f9](https://github.com/nitroos-org/reactos/commit/00e2f1e88f9))
- IPv4 multicast: IP_ADD_MEMBERSHIP reaches the stack, IPv4 groups are put in the adapter's multicast list ([19db4da0d57](https://github.com/nitroos-org/reactos/commit/19db4da0d57))
- IPv6 loopback-only follow-ups: PS module error text, sortpairs note, WSAENETUNREACH regression test ([2af18a24717](https://github.com/nitroos-org/reactos/commit/2af18a24717))
- DHCP client fixes: DISCOVER from 0.0.0.0 without a lease, earlier runs' automatic private and alternate addresses replaced cleanly, IpReleaseAddress/IpRenewAddress adapter name ([a1efe32e8fd](https://github.com/nitroos-org/reactos/commit/a1efe32e8fd))
- Raw IPv6 follow-ups: a privileged IPV6_HDRINCL sends any source address as Windows does, interlocked ICMP rate window ([dd8987b06d8](https://github.com/nitroos-org/reactos/commit/dd8987b06d8))
- DNS canonical names: A and AAAA answers carry the CNAME chain, cache keyed on the asked name and type, getaddrinfo takes the canonical name from the answer ([1045d916cb6](https://github.com/nitroos-org/reactos/commit/1045d916cb6))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([b639e85215e](https://github.com/nitroos-org/reactos/commit/b639e85215e))
- Firewall report follow-ups: unpaired Platform2 stays unpaired, broad Block rules of every protocol counted, event ids by severity and an event when clean again ([5de26e6f145](https://github.com/nitroos-org/reactos/commit/5de26e6f145))
- IPv6 source address selection by RFC 6724 rules 1, 2, 3, 6, 7 and 8 with the prefix policy table, one function for the stack and user mode ([125f857ba85](https://github.com/nitroos-org/reactos/commit/125f857ba85))
- Raw IPv6 sockets with the Windows access rule, UDP port unreachable as WSAECONNRESET for both families, IPv6 UDP up to 65527 bytes, IPv6 option answers ([701124aa7e8](https://github.com/nitroos-org/reactos/commit/701124aa7e8))
- FD_CONNECT is posted before FD_WRITE after a connect ([93a6ae9b779](https://github.com/nitroos-org/reactos/commit/93a6ae9b779))
- DNS client cache follow-ups: flush on network change, full displaydns listing, 9701 for cache-only misses, seeded hash, 64-bit clock, whole owner names ([4f2e33ebf8b](https://github.com/nitroos-org/reactos/commit/4f2e33ebf8b))
- Firewall rule push: honour a rule's Platform list, count and log Block rules that block all traffic of their direction ([003787ef341](https://github.com/nitroos-org/reactos/commit/003787ef341))
- Ipv6Enable = 0 as DisabledComponents 0xFF: IPv6 off on the adapters, loopback and AF_INET6 sockets kept ([e2469473fda](https://github.com/nitroos-org/reactos/commit/e2469473fda))
- Fixes: NetWkstaUserEnum no longer crashes wkssvc or leaks, one buffer per call; widl marshals nested counted strings correctly on 32-bit ([47cb39ce267](https://github.com/nitroos-org/reactos/commit/47cb39ce267))
- The DHCP client automatic private address fix: keep one address across service restarts ([e90a673bef1](https://github.com/nitroos-org/reactos/commit/e90a673bef1))
- LsaQueryInformationPolicy and netapi32 info calls return one freeable block (no per-call leak) ([e0a76afb28c](https://github.com/nitroos-org/reactos/commit/e0a76afb28c))
- IPv4 and IPv6 change notifications kept apart like Windows; ResolveIpNetEntry2 solicits IPv6 neighbours with NS only ([537786dceae](https://github.com/nitroos-org/reactos/commit/537786dceae))
- The DHCP client service starts cleanly after a stop and start; its RPC interface stays registered while other netsvcs services stop ([26a404d4151](https://github.com/nitroos-org/reactos/commit/26a404d4151))
- IPv6 configuration API validates fields like Windows, serialises persistent-store writes, edits full stores ([51fe903b4c1](https://github.com/nitroos-org/reactos/commit/51fe903b4c1))
- No heap left behind per WSAStartup/WSACleanup, per socket or per DNS query ([74831ce5cc1](https://github.com/nitroos-org/reactos/commit/74831ce5cc1))
- Netsh interface ipv6|ipv4 set interface, ipv6 set privacy and add/set/delete prefixpolicy; ifmon in SysWOW64 ([7a7e50d790a](https://github.com/nitroos-org/reactos/commit/7a7e50d790a))
- Dnsapi keeps the IPv6 name servers and search domains between queries until an address change ([5267c2e1535](https://github.com/nitroos-org/reactos/commit/5267c2e1535))
- Stateful DHCPv6 client: IA_NA address, renew/rebind/release/decline/confirm, ipconfig /renew6 and /release6 ([437c28bcdca](https://github.com/nitroos-org/reactos/commit/437c28bcdca))
- The DNS client cache honours record TTLs, keeps negative answers, is bounded and hashed ([b8474470a28](https://github.com/nitroos-org/reactos/commit/b8474470a28))
- 16 IPv6 address slots per interface; temporary addresses keep a reserve and give way to stable, configured and DHCPv6 addresses ([df13571476c](https://github.com/nitroos-org/reactos/commit/df13571476c))
- UDP datagrams that arrive while a receive completes are held instead of dropped; multicast join/leave without an interface index ([1c820cd903b](https://github.com/nitroos-org/reactos/commit/1c820cd903b))
- SetIpInterfaceEntry for IPv4 and IPv6 (MTU, metric, router discovery, DAD transmits; active and persistent) and Set-NetIPInterface ([1063eb9f8d7](https://github.com/nitroos-org/reactos/commit/1063eb9f8d7))
- IPv6 temporary addresses (RFC 8981) with source address rule 7, on by default as in Windows 10 ([4011dfb21eb](https://github.com/nitroos-org/reactos/commit/4011dfb21eb))
- WinINet retries a failed TLS handshake through the proxy with a new CONNECT (and a new NTLM/Negotiate proxy login) instead of the unresolved target ([8f56fda8802](https://github.com/nitroos-org/reactos/commit/8f56fda8802))
- Select() returns when a polled socket is closed meanwhile; select and WSAEventSelect results and errors as Windows ([02ff7e8d510](https://github.com/nitroos-org/reactos/commit/02ff7e8d510))
- Honour Tcpip6 DisabledComponents: 0x10/0xFF leave IPv6 on the loopback only, 0x20 prefers IPv4 ([7b031bf3a98](https://github.com/nitroos-org/reactos/commit/7b031bf3a98))
- IPv6 write side of route and netsh interface ipv6: add, set and delete addresses, routes and DNS servers, active and persistent ([e47f9c93213](https://github.com/nitroos-org/reactos/commit/e47f9c93213))
- IPv6 DNS and getaddrinfo apitests tell a machine without a network adapter or Internet name server from a defect ([267f2b34729](https://github.com/nitroos-org/reactos/commit/267f2b34729))
- Stable IPv6 identifier secret: no zeros on RDRAND failure, strict key DACL, a secret made during setup replaced at the first normal boot ([bf6746eac29](https://github.com/nitroos-org/reactos/commit/bf6746eac29))
- DnsQuery answers CNAME, NS, SOA, MX, TXT and SRV; nslookup prints them; no binding leak per query ([8e99e37e3c4](https://github.com/nitroos-org/reactos/commit/8e99e37e3c4))
- WinHTTP and WinINet IPv6 follow-ups: bracketed non-IPv6 hosts fail 12005, <local> and Host header rules for IPv6 literals, WinINet connect timeout per address ([494c39d41ae](https://github.com/nitroos-org/reactos/commit/494c39d41ae))
- RFC 6724 destination ordering with the Windows prefix policy table: CreateSortedAddressPairs, getaddrinfo, SIO_ADDRESS_LIST_SORT ([477d972e718](https://github.com/nitroos-org/reactos/commit/477d972e718))
- Reverse lookup of IPv6 addresses (ip6.arpa), hosts-file reverse rows; adns ends on compression pointer cycles and on truncated TCP answers ([048bfa5942c](https://github.com/nitroos-org/reactos/commit/048bfa5942c))
- IPv6 duplicate address detection conflicts reported like Windows ([2500c8d1e8e](https://github.com/nitroos-org/reactos/commit/2500c8d1e8e))
- Stateless DHCPv6 client: DNS servers and search list on the O flag, DUID and IAID, dhcpcsvc6.dll ([e2620850972](https://github.com/nitroos-org/reactos/commit/e2620850972))
- IPv6 in route print, netsh interface ipv6 show and a new pathping ([f047b65f496](https://github.com/nitroos-org/reactos/commit/f047b65f496))
- IPv6 router advertisement extras: DNS search lists, route information and router preference, hop limit, M/O flags, deprecation, larger neighbour tables ([f501b829af8](https://github.com/nitroos-org/reactos/commit/f501b829af8))
- A listener admits no more connections than its backlog; a thread in accept() is released (WSAEINTR, as Windows) when its listening socket is closed; a send cancelled before it was queued completes for its caller ([8acd77f76f5](https://github.com/nitroos-org/reactos/commit/8acd77f76f5))
- Names in the hosts file resolve as on Windows: every name and row of a line, edits seen without a reboot, hosts rows shadow DNS, a hosts name is not asked from a DNS server ([3c6df91bfc9](https://github.com/nitroos-org/reactos/commit/3c6df91bfc9))
- The port proxy relays v4tov6, v6tov4 and v6tov6 as well as v4tov4 ([2856b616794](https://github.com/nitroos-org/reactos/commit/2856b616794))
- PowerShell NetTCPIP / DnsClient cmdlets handle IPv6 (addresses, routes, DNS servers, persistence, Test-NetConnection details) ([676a445aca9](https://github.com/nitroos-org/reactos/commit/676a445aca9))
- WinHTTP and WinINet connect to IPv6 literal URLs ([addr], zone ids) and fall back to the next resolved address; a bracketed host is an IPv6 address only ([50999099ef8](https://github.com/nitroos-org/reactos/commit/50999099ef8))
- ICMPv6 echo request rules (File and Printer Sharing, Core Networking Diagnostics) in the default firewall policy, added once to existing installs ([6983396bd92](https://github.com/nitroos-org/reactos/commit/6983396bd92))
- IPv6 configuration: a kernel IPv6 route table, static and persistent IPv6 addresses and routes, and the IP Helper create/set/delete calls for IPv6 ([b49952803ca](https://github.com/nitroos-org/reactos/commit/b49952803ca))
- IPv6 MLD listener reports (solicited-node and socket groups) without an idle wake-up, so multicast-snooping switches keep delivering neighbour discovery and group traffic ([e171b52a579](https://github.com/nitroos-org/reactos/commit/e171b52a579))
- Name lookups return every address of a name with several A records (gethostbyname, getaddrinfo, DnsQuery, WSALookupService), results over 512 bytes are retried with the size needed; nslookup prints every address ([737067c2585](https://github.com/nitroos-org/reactos/commit/737067c2585))
- IPv6 in the IP Helper tables: neighbours, routes, best route, TCP6 table, statistics and change notifications answer for IPv6 (and the IPv4 *Table2 calls work) ([962cb4804fc](https://github.com/nitroos-org/reactos/commit/962cb4804fc))
- The network list reports IPv6 connectivity (an IPv6-only host is connected, with IPv6 Internet behind a router) ([875f950976e](https://github.com/nitroos-org/reactos/commit/875f950976e))
- IPv6 is on by default (Tcpip\Parameters\Ipv6Enable = 0 turns it off), after the full gate and a clean soak ([a168611150c](https://github.com/nitroos-org/reactos/commit/a168611150c))
- IPv6 link-local and SLAAC addresses use stable random interface identifiers (RFC 7217) instead of the MAC, as Windows does; Tcpip6 RandomizeIdentifiers=0 restores EUI-64 ([80c6231bbc3](https://github.com/nitroos-org/reactos/commit/80c6231bbc3))
- DnsQuery_A/UTF8 convert every record type by deep copy and free the wide result (no leak, no wrong-size allocation); 32-bit clients get local data lengths; nslookup reads only inside the received packet ([8bc86d0c743](https://github.com/nitroos-org/reactos/commit/8bc86d0c743))
- Pcnet initialises its adapter lock before the interrupt is registered (bugcheck 0x10 when the first interrupt's DPC ran on another processor) ([86176d29264](https://github.com/nitroos-org/reactos/commit/86176d29264))
- Ws2_32 getaddrinfo test expects ::1 first for localhost when IPv6 sockets are on, as Windows answers ([be7e8974a65](https://github.com/nitroos-org/reactos/commit/be7e8974a65))
- Firewall Allow rules with a condition the kernel cannot match (service, services only, connection security, authorised users or machines, owner, package, interface) are rejected and reported instead of pushed broader ([f77d941f2da](https://github.com/nitroos-org/reactos/commit/f77d941f2da))
- The IPv6 catalog upgrade tells the MSAFD entries apart by family and protocol; ipv6tcp fails fast without IPv6 catalog entries ([4d7c17e690e](https://github.com/nitroos-org/reactos/commit/4d7c17e690e))
- DNS over TCP fallback sends the query, not uninitialised stack bytes; adns retries at the server that truncated and skips failing ones; dnsapi and nslookup bound what they read and write ([250d0d3a35f](https://github.com/nitroos-org/reactos/commit/250d0d3a35f))
- AddIPAddress adds an address beside the primary one instead of replacing it; DeleteIPAddress, the unicast row API and the TCP/IP property sheet handle several addresses per interface ([4ed2061c1d2](https://github.com/nitroos-org/reactos/commit/4ed2061c1d2))
- IPv6 M2 follow-ups: ICMPv6 echo cap and bucketed match, WoW64 async echo alignment, TCP tables list every connection end (fixes a tcpip crash under table queries during connection churn) ([3ccf2a488c2](https://github.com/nitroos-org/reactos/commit/3ccf2a488c2))
- Firewall rule push: long lists split instead of truncated, strict address/prefix/ICMP parsing, per-family scope, Block rules first, unresolvable rules rejected and reported, policy pushed again when the host's addresses change ([50699ddbd82](https://github.com/nitroos-org/reactos/commit/50699ddbd82))
- IPv6 default-ON prerequisites: unicast check for miniports whose multicast list overwrites the station address; existing installs get the IPv6 transport and catalog entries at logon ([a39e5dd3489](https://github.com/nitroos-org/reactos/commit/a39e5dd3489))
- DNS over IPv6 servers (router advertisement RDNSS and static) and AAAA lookups while the IPv6 switch is on ([54ddc0dc6b3](https://github.com/nitroos-org/reactos/commit/54ddc0dc6b3))
- ICMPv6 echo (ping -6), ipconfig and netstat IPv6 output, SIO_ADDRESS_LIST_QUERY for IPv6 sockets (with the IPv6 switch on) ([0ff5adda6c2](https://github.com/nitroos-org/reactos/commit/0ff5adda6c2))
- IPv6 UDP sockets end to end while the IPv6 switch is on (off by default): checksums, multicast, packet info and hop limit, UDP6 tables ([c0d1a8089aa](https://github.com/nitroos-org/reactos/commit/c0d1a8089aa))
- The IPv6 multicast list survives an adapter reset (retried at reset end and on a tick, bounded, then all multicast); e1000 receive address write order; IPv6 MTU follows a link MTU increase ([fd2941a0ddd](https://github.com/nitroos-org/reactos/commit/fd2941a0ddd))
- Network pool leaks: AFD frees unread datagrams on close, tcpip and NDIS free what an adapter unbind left behind ([71c5d11530e](https://github.com/nitroos-org/reactos/commit/71c5d11530e))
- IPv6 Winsock follow-ups (a denied impersonating thread does not pin the process to IPv6 off; catalog refusal order; IPV6_DONTFRAG) ([10c25034321](https://github.com/nitroos-org/reactos/commit/10c25034321))
- IPv6 follow-ups: the firewall prompt sees IPv6 and dual-stack listeners, a Packet Too Big never raises the path MTU, the Winsock helper asks again after a failed IPv6 query ([eed027ac7e6](https://github.com/nitroos-org/reactos/commit/eed027ac7e6))
- IPv6 TCP sockets end to end while the IPv6 switch is on (off by default); fragment reassembly takes the protocol of the first fragment ([b3e813127ac](https://github.com/nitroos-org/reactos/commit/b3e813127ac))
- IPv6 firewall follow-ups (the rule service asks the running tcpip about IPv6; fragmented ND/MLD and nested Fragment headers dropped; echo replies judged) ([e7c0edb668b](https://github.com/nitroos-org/reactos/commit/e7c0edb668b))
- IPv6 reporting follow-ups (canonical name without a ::1 entry, GetAdaptersAddresses size for large answers, table query entity check) ([7a5724fbd62](https://github.com/nitroos-org/reactos/commit/7a5724fbd62))
- Fragmented TCP segments are answered again (IPv4 reassembly hands lwIP a whole datagram; a TCP header split across fragments is joined) ([f87c84dd841](https://github.com/nitroos-org/reactos/commit/f87c84dd841))
- IPv6 inbound firewall subset (unsolicited SYN, UDP and ICMPv6 judged by the rules; ND/MLD checks; ICMPv6 error rate limit) while the IPv6 switch is on (off by default) ([22ea808f760](https://github.com/nitroos-org/reactos/commit/22ea808f760))
- Iphlpapi and getaddrinfo report IPv6 addresses and interfaces while the IPv6 switch is on (off by default) ([d29ce27c106](https://github.com/nitroos-org/reactos/commit/d29ce27c106))
- IPv6 receives its multicast groups (all-nodes, solicited-node) with the switch on; e1000, rtl8139 and pcnet program multicast lists correctly ([ccf8048e64c](https://github.com/nitroos-org/reactos/commit/ccf8048e64c))
- AFD allocates the send window only for a send on a connected socket (a send before the connect no longer trips the connect) ([f45e90a0f1d](https://github.com/nitroos-org/reactos/commit/f45e90a0f1d))
- IPv6 in tcpip behind Tcpip\Parameters\Ipv6Enable (default off): lwIP IPv6, link-local with DAD, ::1, IPv6 receive, no inbound wire connections yet ([95a273a8275](https://github.com/nitroos-org/reactos/commit/95a273a8275))
- Legacy firewall objects (INetFwMgr, authorized applications, open ports) make real rules; advfirewall export, import, dump, set global; netsh fixes ([591d640f458](https://github.com/nitroos-org/reactos/commit/591d640f458))
- Loopback TCP throughput (lwIP block reuse, nonpaged AFD receive windows within a quota and a global budget, I/O completion unlocks only locked MDLs, loopback ACK) ([127e2792f62](https://github.com/nitroos-org/reactos/commit/127e2792f62))
- Getaddrinfo answers ::1 for "localhost" with AF_INET6, as Windows 10 does (AF_UNSPEC unchanged, IPv4 only) ([a6bcd65802f](https://github.com/nitroos-org/reactos/commit/a6bcd65802f))
- An IRP completed by its own thread at PASSIVE_LEVEL runs its completion inline instead of through a self-IPI APC; AFD captures small ioctl inputs without an MDL; MSAFD reads the send window once per process (loopback ... ([068768953fe](https://github.com/nitroos-org/reactos/commit/068768953fe))
- Getaddrinfo answers :: (passive) or ::1 for AF_INET6 without a node name, as Windows 10 does, so servers with an optional IPv6 wildcard bind (Redis default config) start on IPv4 ([f22bf675668](https://github.com/nitroos-org/reactos/commit/f22bf675668))
- NetUserEnum, NetGroupEnum and NetLocalGroupEnum return all entries in one buffer, page by prefmaxlen with resume handles, and NetGroupGetUsers no longer reads past the member list on a resumed call ([6d737a7ef13](https://github.com/nitroos-org/reactos/commit/6d737a7ef13))
- Net start passes the arguments typed after the service name, not the name itself (Oracle's TNS listener service starts) ([ff156ef05e0](https://github.com/nitroos-org/reactos/commit/ff156ef05e0))
- TCP tables list TIME_WAIT connections; ApiInformation uses an expanded DllPath only when it fits; vectored handler walk ordering documented; FaultContext suspender runs above the faulting threads ([7fe059e7042](https://github.com/nitroos-org/reactos/commit/7fe059e7042))
- Loopback TCP connect/accept/close 20% cheaper (lwIP requests run on the calling thread under the core lock; msafd stops asking AFD for a stream socket's receive window) ([2c37786394d](https://github.com/nitroos-org/reactos/commit/2c37786394d))
- LwIP 2.2.1 (official release, 3-way merge keeping every local change) ([953e589c4f4](https://github.com/nitroos-org/reactos/commit/953e589c4f4))
- Tcpip measures a lent receive packet from its buffers (stale cached length dropped TCP segments), and dc21x4 recalculates its packet counts after resizing ([b81187fdbad](https://github.com/nitroos-org/reactos/commit/b81187fdbad))
- WSASend with a completion routine ignores the OVERLAPPED event field, and recv on an unconnected stream socket is WSAENOTCONN, as on Windows (Oracle XE listener answers over TCP) ([2a761851bdb](https://github.com/nitroos-org/reactos/commit/2a761851bdb))
- Rtl8139 restarts sends, keeps interrupt bits and completes sends when the chip is done; dc21x4 copies received frames (both usable again: 18-33 MB/s on QEMU instead of stalls) ([599689d4dab](https://github.com/nitroos-org/reactos/commit/599689d4dab))
- An outgoing connect picks an ephemeral port per remote, so ports in TIME-WAIT towards one remote are reused for others as on Windows; a full range gives WSAEADDRINUSE ([7a9470ac8ac](https://github.com/nitroos-org/reactos/commit/7a9470ac8ac))
- MSI password edits are masked; iphlpapi gains the Vista mask-length, TCP table 2 and unicast-address exports; wsnmp32.dll (Wine 11.21) is added (Oracle XE 21c setup now installs its software) ([fd4a8aeb4f0](https://github.com/nitroos-org/reactos/commit/fd4a8aeb4f0))
- TDI completions run without a thread wake on the lock-free loopback worker and in batches elsewhere; AFD send window 64 KB as on Windows; lowering SO_RCVBUF no longer cuts the window below data in flight (local TCP +24%) ([dd1d8d95050](https://github.com/nitroos-org/reactos/commit/dd1d8d95050))
- A refused non-blocking connect notifies as on Windows (FD_CONNECT carries the error once, WSAPoll reports POLLHUP|POLLWRNORM|POLLERR); no duplicate FD_CONNECT/FD_WRITE ([024a1da5204](https://github.com/nitroos-org/reactos/commit/024a1da5204))
- The MSI custom action server starts in the system directory, so installers that start programs by bare name work (Oracle XE port check); netstat prints Windows' column layout ([a83404c6a01](https://github.com/nitroos-org/reactos/commit/a83404c6a01))
- A listener refuses the connections its backlog has no room for before answering them, as Windows does, instead of completing and then resetting them ([149a1c57246](https://github.com/nitroos-org/reactos/commit/149a1c57246))
- NDIS hands queued sends to a serialized SendPackets miniport in one call, and the e1000 rings its doorbells less often (HTTP download from the host +13%) ([252f5d3e451](https://github.com/nitroos-org/reactos/commit/252f5d3e451))
- TCP segments to the loopback interface go straight back to lwIP with one copy, without NDIS packets or the IP receive path (switch NitroLoopbackFastPath) ([31a5e5d9312](https://github.com/nitroos-org/reactos/commit/31a5e5d9312))
- --datagram: 32-bit bind matrix and UDP loopback exchange ([7def29e5d09](https://github.com/nitroos-org/reactos/commit/7def29e5d09))
- LwIP finds TIME-WAIT connections through a 4-tuple hash and the ephemeral-port search no longer walks them (connect rate stays flat in a connect loop) ([46d37311062](https://github.com/nitroos-org/reactos/commit/46d37311062))
- E1000 receive buffer and descriptor rings in cached memory (HTTP download 55 -> 91 MB/s) ([01984484948](https://github.com/nitroos-org/reactos/commit/01984484948))
- Loopback TCP uses a large MSS (127/8 only; loopback 79 -> 226 MB/s); e1000 reports an IP MTU of 1500 (was 1508); lwIP sanity walks only in debug builds ([b3994575260](https://github.com/nitroos-org/reactos/commit/b3994575260))
- Rpcrt4 interface security callback and RPC_IF_ALLOW_LOCAL_ONLY as measured on Windows 10 (callback gets the interface syntax identifier, TCP is never local, unauthenticated np/TCP callers are re-checked on every call) ([f68817a4883](https://github.com/nitroos-org/reactos/commit/f68817a4883))
- Security fix (described generically): hardening in this area; details withheld until users have had time to update ([cd3a069db4b](https://github.com/nitroos-org/reactos/commit/cd3a069db4b))
- (part 2 of 2): as on Windows, advapi32 imports rpcrt4 and rpcrt4 delay-loads ws2_32, so a console process importing advapi32 maps no socket or window DLL (x64 14 -> 8 modules); x86 guests now load rpcrt4 like Windows (was ... ([2619918a91b](https://github.com/nitroos-org/reactos/commit/2619918a91b))

</details>

<details><summary>Storage/USB/PnP/drivers (3 fixes)</summary>

- SetupDiGetClassBitmapIndex implemented (the stub killed its caller); TVM_GETITEMSTATE returns the state image bits with TVS_CHECKBOXES as Windows ([76bbf769042](https://github.com/nitroos-org/reactos/commit/76bbf769042))
- RegisterDeviceNotification works from 32-bit processes (fixed-width PnP RPC field), interface lists sized in characters, tab insertion without a selection does not select (WinSCP starts) ([55568b3324d](https://github.com/nitroos-org/reactos/commit/55568b3324d))
- Atapi stops using NCQ on a device after an NCQ error recovery that cannot identify the failed command, so a persistently failing request is counted and reported (8 s, 10 attempts) instead of being requeued forever (AHCI guest ... ([8b469758a44](https://github.com/nitroos-org/reactos/commit/8b469758a44))

</details>

<details><summary>Shell/explorer/common-controls (3 fixes)</summary>

- Comctl32 commctrl.c to UTF-8 and without the old DllGetVersion ([db398f7701e](https://github.com/nitroos-org/reactos/commit/db398f7701e))
- The classic Start menu shows no '(Empty)' placeholder or divider when nothing is pinned above Programs; Task Manager counts system handles again ([3c46dcf7b34](https://github.com/nitroos-org/reactos/commit/3c46dcf7b34))
- Help and Support, bug-report and update links point to NitroOS (one place in version.cmake); ReactOS credits unchanged ([2d339130d0a](https://github.com/nitroos-org/reactos/commit/2d339130d0a))

</details>

<details><summary>Setup/boot (4 fixes)</summary>

- Application, System and Security event logs default to 20 MB, overwrite as needed, as on Windows 10 (writers no longer fail with ERROR_EVENTLOG_FILE_FULL after 512 KB) ([ea83cf0982a](https://github.com/nitroos-org/reactos/commit/ea83cf0982a))
- SMSS caps cross-session forwards in flight so a stuck target csrss cannot wedge it, and length-checks the one-way message (sessions flag 5) ([fc535fcc550](https://github.com/nitroos-org/reactos/commit/fc535fcc550))
- A process created into another session is registered with that session's csrss through SMSS (NitroSessions 5, off by default) ([ec0aa1a35cf](https://github.com/nitroos-org/reactos/commit/ec0aa1a35cf))
- "based on ReactOS" instead of "unofficial build based on ReactOS" in the watermark, About and setup notices (operator 2026-11-09) ([0daec3d99c6](https://github.com/nitroos-org/reactos/commit/0daec3d99c6))

</details>

<details><summary>Services/security/profiles (14 fixes)</summary>

- Decide under the database lock which stop ends a shared process's dispatcher; a start after that gets a new process ([4937ac317ee](https://github.com/nitroos-org/reactos/commit/4937ac317ee))
- Service stops: srvsvc, wkssvc, browser and dnsrslvr wait for calls in flight on a worker, not on the control thread ([241df440565](https://github.com/nitroos-org/reactos/commit/241df440565))
- The SAM user query fix: no lsass heap block leaked per full user query ([c5c4e73b600](https://github.com/nitroos-org/reactos/commit/c5c4e73b600))
- RPC server fixes: explicit generic handles get their own memory, shared-process services unregister only their own interfaces, svchost ends with its last service ([f71844a1e73](https://github.com/nitroos-org/reactos/commit/f71844a1e73))
- Rpcrt4 calls the unbind routine of an explicit generic handle with the bound handle (no binding leaked per call); eventlog backup no longer closes a stack value ([b1d99923492](https://github.com/nitroos-org/reactos/commit/b1d99923492))
- Callers of the system random number generator fail cleanly instead of using uninitialised bytes or spinning when it refuses ([36a8a1b5bf8](https://github.com/nitroos-org/reactos/commit/36a8a1b5bf8))
- A cryptographic system random number generator: ksecdd ChaCha20 generator seeded from RDSEED/RDRAND and jitter, RtlGenRandom and BCryptGenRandom on top of it ([6e7a7fe95f6](https://github.com/nitroos-org/reactos/commit/6e7a7fe95f6))
- RPC connections bound at the same time share one association group (concurrent LSA calls and same-machine NTLM exchanges no longer fail with a context mismatch); an expired local NTLM context reports SEC_E_CONTEXT_EXPIRED as on ... ([07643f53484](https://github.com/nitroos-org/reactos/commit/07643f53484))
- Same-machine NTLM with the default credentials is a local call, as on Windows: LSA-issued context bound to the client's own token, accepted only by the issuing process; bounded per user, freed when the issuer exits or the context ... ([d4bbeae905e](https://github.com/nitroos-org/reactos/commit/d4bbeae905e))
- Any caller may connect to the LSA authentication port (LsaConnectUntrusted, as on Windows); the Negotiate package passes QuerySecurityContextToken and impersonation to NTLM (Oracle XE OS authentication works) ([4cbb5e09aa2](https://github.com/nitroos-org/reactos/commit/4cbb5e09aa2))
- Crypt32 and the Cryptography key are opened with the access the operation needs (read-only store and chain opens, write only when writing; no HKLM write opens by a standard user's TLS) ([206bee50fbd](https://github.com/nitroos-org/reactos/commit/206bee50fbd))
- The password-less logon of LocalService and NetworkService is for a trusted caller only (access denied otherwise, as Windows 10) ([9798fcbb6e3](https://github.com/nitroos-org/reactos/commit/9798fcbb6e3))
- Service virtual accounts (NT SERVICE\<service> SIDs, lookups, service logon for trusted callers only), kernel-object GetNamedSecurityInfo, whole-SID local group members, CVssWriter exports; LSA no longer believes a client's own ... ([95c15860b6c](https://github.com/nitroos-org/reactos/commit/95c15860b6c))
- CertCreateCertificateChainEngine accepts the current SDK config size and WSAIoctl answers SIO_BASE_HANDLE, so rustup and other rustls/tokio programs work ([70707e41812](https://github.com/nitroos-org/reactos/commit/70707e41812))

</details>

<details><summary>User-mode system DLLs (52 fixes)</summary>

- CreateProcessAsUser hands the token to kernel32 only for another session, so a same-session call no longer needs SeTcbPrivilege (fails with 1314 before); LsassLeak test measures after the heap warm-up ([06d8f643619](https://github.com/nitroos-org/reactos/commit/06d8f643619))
- The FindFirstFile FILE_SHARE_DELETE fix (Oracle XE setup.exe first run) ([46e5bf885bd](https://github.com/nitroos-org/reactos/commit/46e5bf885bd))
- Sppc answers ProductKeyGroupUniqueness and pkeyConfigLicenseId of a SKU from its end-user license ([15b2e41c5f3](https://github.com/nitroos-org/reactos/commit/15b2e41c5f3))
- OnlineId GetTicketAsync without an online identity answers ServiceConnectionError like Windows offline ([283783116ce](https://github.com/nitroos-org/reactos/commit/283783116ce))
- RtlpExtendHeap no longer returns a free block shorter than the request ([0a594940226](https://github.com/nitroos-org/reactos/commit/0a594940226))
- The loader initialises a module that is mapped but not yet initialised before LoadLibrary, GetProcAddress or a new importer use it, and a failure there fails the outer load, as on Windows (Excel starts) ([c9ed39c0dfa](https://github.com/nitroos-org/reactos/commit/c9ed39c0dfa))
- Heap front end gives back parked blocks nobody takes, before the heap grows and in time ([31c549a2776](https://github.com/nitroos-org/reactos/commit/31c549a2776))
- Heap segments stop doubling at 16192 KB, a churning heap gives back stranded runs instead of reserving new segments, 64-bit heaps still grow past 4.9 GB ([f461562ba56](https://github.com/nitroos-org/reactos/commit/f461562ba56))
- ApiInformation treats a class whose DllPath does not expand within MAX_PATH as not registered ([bd0492e0764](https://github.com/nitroos-org/reactos/commit/bd0492e0764))
- Rpcrt4 client reuses a pooled connection for a new binding handle only for the same token state (logon id + ModifiedId); identities no longer cross between overlapping handles ([5e0796e3585](https://github.com/nitroos-org/reactos/commit/5e0796e3585))
- HeapCompact implemented; a failed grow in place is counted once; the free path finds the commit cap only for a block it can decommit ([c620a3befc5](https://github.com/nitroos-org/reactos/commit/c620a3befc5))
- Heap small-block front end at the Windows 10 thresholds, shared freed blocks, counters outside the block space ([935d44d6140](https://github.com/nitroos-org/reactos/commit/935d44d6140))
- Kk-KZ has no default ANSI code page, as on Windows 10; the FontNullLifetime test yields to the main thread (it looked like a guest hang) ([7c4a3a30021](https://github.com/nitroos-org/reactos/commit/7c4a3a30021))
- Rometadata.dll with MetaDataGetDispenser (E_NOTIMPL), so the Windows App SDK runtime loads (PowerToys no longer stops on a missing import) ([66024876eef](https://github.com/nitroos-org/reactos/commit/66024876eef))
- The heap extends into an uncommitted range together with the free blocks around it, and never returns an entry shorter than the request (csrss no longer strands a page per ~86 consoles; session-1 growth 34 -> 0.68 B per console ... ([213d6e7b17d](https://github.com/nitroos-org/reactos/commit/213d6e7b17d))
- LOCALE_FONTSIGNATURE of all 231 locales as measured on Windows 10 ([55b824d1759](https://github.com/nitroos-org/reactos/commit/55b824d1759))
- Derived code pages, abbreviations and OpenType tags of the 85 round-5 locales as measured on Windows 10 ([03daa065069](https://github.com/nitroos-org/reactos/commit/03daa065069))
- I386 builds for DLL export version 0x502 build, install and boot again (version-gated modules and tests, vista import libs below 0x600) ([2b04779d20c](https://github.com/nitroos-org/reactos/commit/2b04779d20c))
- A 32-bit image that opts in to DEP (/NXCOMPAT) runs with DEP under the default OptIn policy, as on Windows; FaultContext checks the exception record of read, write and execute access violations ([5350833b17e](https://github.com/nitroos-org/reactos/commit/5350833b17e))
- User-mode heaps keep free pages as a bounded cache (a quarter of the committed size) and trim it after a quiet second, instead of decommitting and recommitting on every churn (Word shader draws -19%, heap churn 2.5x faster, idle ... ([2d62d6a4716](https://github.com/nitroos-org/reactos/commit/2d62d6a4716))
- I386 thread start: a routine that returns with EBP, EBX, ESI or EDI replaced (the Go runtime's) ends its thread instead of crashing ([0be54783394](https://github.com/nitroos-org/reactos/commit/0be54783394))
- A vectored-handler walk that never returns no longer pins removed handlers for the process lifetime (per-thread slots claimed and released lock-free; nothing on a walk or at thread exit waits for the lock) ([731eec682af](https://github.com/nitroos-org/reactos/commit/731eec682af))
- Dcomp presentation never makes the app wait (Commit records a frame and returns; a dcomp render thread reads back only changed surfaces and presents; window hooks never block) ([3df74759364](https://github.com/nitroos-org/reactos/commit/3df74759364))
- Time zone display names in the (UTC...) style for all zones; Dynamic DST from IANA tzdata for British Columbia, Alberta, Manitoba, Paraguay and Morocco ([48f0fed4ec8](https://github.com/nitroos-org/reactos/commit/48f0fed4ec8))
- An unloaded DLL's data table entry frees its base name (every LoadLibrary/FreeLibrary cycle leaked it) ([92b36a3a4ca](https://github.com/nitroos-org/reactos/commit/92b36a3a4ca))
- Dcomp draws a DesktopWindowTarget's visual tree into its window on commit (Word shows its Start screen); Compositor.CreatePropertySet; ICompositionGraphicsDeviceInterop ([bad883cee46](https://github.com/nitroos-org/reactos/commit/bad883cee46))
- Dcomp ExpressionAnimation, CompositionPropertySet and Interactions.InteractionTracker (stored state; one of Word's exit paths) ([aa621c6dc49](https://github.com/nitroos-org/reactos/commit/aa621c6dc49))
- Amd64 RtlCreateUserThread starts the thread in RtlUserThreadStart (a routine that returns ends the thread); DebugApi checks the debug event file handles ([e627738e521](https://github.com/nitroos-org/reactos/commit/e627738e521))
- A thread's old TLS vector lives until the thread ends, also for the thread that loads a TLS DLL (Oracle XE database creation no longer crashes in its OLAP callout) ([a028d68a621](https://github.com/nitroos-org/reactos/commit/a028d68a621))
- Heap fixes: whole-heap HeapValidate passes on a consistent heap, a fixed-size heap over 1 MB keeps all its free space (no more hang), the failed-descriptor decommit path re-inserts the right size; kernel32 heap winetest runs on ... ([9949688d6db](https://github.com/nitroos-org/reactos/commit/9949688d6db))
- GetThreadGroupAffinity fails with ERROR_INVALID_PARAMETER for a NULL output instead of writing through it (kernel32 thread winetest no longer crashes) ([28f65049dd7](https://github.com/nitroos-org/reactos/commit/28f65049dd7))
- Dcomp accepts a Direct2D-only rendering device (Office passes one) and answers the real ICompositionDrawingSurfaceInterop ([b54d43f1197](https://github.com/nitroos-org/reactos/commit/b54d43f1197))
- Exceptions scale across threads (lock-free vectored handler walk, fault with no VAD answers before the address-space lock, per-CPU xstate spare, cached pointer cookie) and the .NET NullReferenceException path no longer fails an ... ([2bc858ec618](https://github.com/nitroos-org/reactos/commit/2bc858ec618))
- A removed vectored handler is never called or freed under a running walk (second remove returns 0); the module range table recovers after overflow; KD exception-report decision shared ([19981715866](https://github.com/nitroos-org/reactos/commit/19981715866))
- Windows.UI.Composition CompositionNineGridBrush (interface ids and order from microsoft/windows-rs); Word now reaches its splash window ([84c8fd2a1e1](https://github.com/nitroos-org/reactos/commit/84c8fd2a1e1))
- First-chance exceptions 1.4-2.5x faster (XState buffers from a lookaside, debugger paging only when KD stops, vectored handlers under a shared lock with refcounts, module lookup without the loader lock) ([46379529d7d](https://github.com/nitroos-org/reactos/commit/46379529d7d))
- Windows.UI.Composition.Interactions.VisualInteractionSource (registered to dcomp as on Windows), IVisual2, ICompositor2, ICompositionSurfaceBrush3 (interface ids and order from microsoft/windows-rs) ([710c3bc5aa6](https://github.com/nitroos-org/reactos/commit/710c3bc5aa6))
- 85 more locales from CLDR 49.0.0 with MS-LCID identities (231 locales; .NET sees 233 cultures), GetDateFormat genitive-month hang fixed, i386 base addresses of kernel32 and the DLLs below it moved down ([a47cda4de1a](https://github.com/nitroos-org/reactos/commit/a47cda4de1a))
- Amd64 RtlVirtualUnwind raises STATUS_BAD_FUNCTION_TABLE for undefined unwind ops (as Windows 10) instead of looping, slot table covers all 16 ops ([daf5be7dd05](https://github.com/nitroos-org/reactos/commit/daf5be7dd05))
- Windows.UI.Composition CompositorController, ICompositorDesktopInterop and DesktopWindowTarget (interface ids and member order from microsoft/windows-rs, MIT/Apache-2.0) ([c4d3fec03b1](https://github.com/nitroos-org/reactos/commit/c4d3fec03b1))
- CreateDispatcherQueueController on the current thread accepts every apartment option, as measured on Windows 10 ([a6674cc0275](https://github.com/nitroos-org/reactos/commit/a6674cc0275))
- Cross-session create retries a stale session pick, fails closed on a NULL session, and never returns attached to the child ([e0536a78320](https://github.com/nitroos-org/reactos/commit/e0536a78320))
- Mscms implements the Wcs default-profile queries (as measured on Windows) and ships a CC0 sRGB profile generated from the published standards (GIMP starts) ([6d681e30482](https://github.com/nitroos-org/reactos/commit/6d681e30482))
- Unmanifested programs can be told Windows 8 (6.2) by GetVersion(Ex)/VerifyVersionInfo as on Windows 10, behind a switch that is off by default (UnmanifestedVersionLie) ([0e4f7c59a0a](https://github.com/nitroos-org/reactos/commit/0e4f7c59a0a))
- Locale tables from CLDR round 4: quoted words in long dates and the Swiss group separator closer to Windows' forms (no field worse) ([1f00303a6fc](https://github.com/nitroos-org/reactos/commit/1f00303a6fc))
- Follow-ups: a session is looked up only among complete processes and a session that went away is access denied; kernel32 returns a Safer token only when asked ([79b25140274](https://github.com/nitroos-org/reactos/commit/79b25140274))
- QueueUserWorkItem keeps items in a list and wakes workers only when needed (3.1x faster); x64 NtQuerySystemTime is a short assembly stub (1.9x faster) ([f21748b69aa](https://github.com/nitroos-org/reactos/commit/f21748b69aa))
- Windows.Foundation.PropertyValue activation factory in wintypes (boxed values and arrays as on Windows 10); Word gets past its PropertyValue abort ([2903dbaedc6](https://github.com/nitroos-org/reactos/commit/2903dbaedc6))
- Heap front end serves size-class blocks (a freed block is found by the class requests look in), may take the next class up, 64 slots with 512 KB each, and a growing heap no longer flushes the cache; heapmt 4x250k x64 235 -> 11 ... ([e6d44cff918](https://github.com/nitroos-org/reactos/commit/e6d44cff918))
- (part 1): NtQuerySystemTime reads the shared user data page in ntdll instead of entering the kernel, as on Windows (2M calls: x64 155 -> 7 ms, x86 95 -> 8 ms) ([2ae5c660101](https://github.com/nitroos-org/reactos/commit/2ae5c660101))
- (condvar): condition variables use the default keyed event (NULL handle, as Windows), so a wake or wait from a program's code running inside the loader before ntdll's init no longer asserts in Debug builds; NtKeyedEvent apitest ... ([f8b6c2cef6a](https://github.com/nitroos-org/reactos/commit/f8b6c2cef6a))
- Round 3 CLDR mapping rules (Latin-numbering symbols, CSV list separator, localized AM/PM kept, currency sign position, fullwidth forms, script in multi-script language names, CJK console fallback, Um al-Qura default for SA ... ([91f1273622b](https://github.com/nitroos-org/reactos/commit/91f1273622b))

</details>

<details><summary>Browser/COM/Wine imports (2 fixes)</summary>

- Exe custom action launch failure fails the install (MSI-CA-EXE-LAUNCH-FAILURE) ([ae72a632b6a](https://github.com/nitroos-org/reactos/commit/ae72a632b6a))
- An administrative MSI install copies every feature whatever its Level and drops embedded cabinets from the image, as Windows does (scoop install mongodb) ([164f04178bd](https://github.com/nitroos-org/reactos/commit/164f04178bd))

</details>

<details><summary>Applications/tools (10 fixes)</summary>

- Featmgr does not install the old hosted lavapipe pack over newer in-tree Mesa drivers (already newer, skipped) ([95445921ead](https://github.com/nitroos-org/reactos/commit/95445921ead))
- Featmgr names the existing install an installer updated instead of 'success but not installed' ([564e988991f](https://github.com/nitroos-org/reactos/commit/564e988991f))
- The certificate seeding service skips the store opens when the built-in roots have not changed since the last seed ([b436d112f01](https://github.com/nitroos-org/reactos/commit/b436d112f01))
- The machine Root and AuthRoot certificate stores are populated as SYSTEM at setup and at boot (a standard user never needs to write HKLM SystemCertificates) ([ab20dd4ef32](https://github.com/nitroos-org/reactos/commit/ab20dd4ef32))
- Csrss no longer grows with every drive letter define/remove (the broadcast thread ends through the loader, freeing its TLS vector and activation context stack); churn test DefineDosDevice phase ([9cfa1057867](https://github.com/nitroos-org/reactos/commit/9cfa1057867))
- Featmgr does not follow junctions or symlinks under Scoop persist when it writes app defaults; JSONC brackets must match, BOM-less UTF-16 refused ([47c674dfca8](https://github.com/nitroos-org/reactos/commit/47c674dfca8))
- Answer-file key [Unattend] AcknowledgeAddonNotices: unattended setups accept the first-boot add-on notices (AAC), interactive setups still show them once ([d3d11d92f35](https://github.com/nitroos-org/reactos/commit/d3d11d92f35))
- Optional Features gets an icon, the Claude Desktop entry is removed, and first boot installs the full AAC decoder with its patent notice shown once ([a0575d01fe0](https://github.com/nitroos-org/reactos/commit/a0575d01fe0))
- Featmgr reports a component as installed only when its detect rule holds after the installer exits 0 ([da54a44e4ef](https://github.com/nitroos-org/reactos/commit/da54a44e4ef))
- Diskpart makes a new extended partition the disk's logical container with its free space, so "create partition logical" works in the same session (it needed a rescan) ([ea6ee4ffe03](https://github.com/nitroos-org/reactos/commit/ea6ee4ffe03))

</details>

<details><summary>Build/toolchain/API surface (12 fixes)</summary>

- The comctl32 of the v6 side-by-side assembly reports 6.16.10586 (DllGetVersion and version resource) as on Windows 10; the v5 comctl32 stays 5.82 ([a157ed6f9cc](https://github.com/nitroos-org/reactos/commit/a157ed6f9cc))
- I386 base address tables with growth room per DLL (kernel32 had 44 KB below ntdll) and a build-time check that fails on any i386 image overlap ([bb486159b04](https://github.com/nitroos-org/reactos/commit/bb486159b04))
- 143 time zones (UTC and 58 more, from CLDR windowsZones + IANA tzdata) with MUI_Display/Std/Dlt strings in a new tzres.dll ([007b457a2b8](https://github.com/nitroos-org/reactos/commit/007b457a2b8))
- SignerSign/SignerSignEx/SignerSignEx2 and the PE SIP (create, verify, remove indirect data, page hashes): Authenticode signing roundtrips ([47d66c5288b](https://github.com/nitroos-org/reactos/commit/47d66c5288b))
- Mscms gains Little CMS 2.20 (MIT, as Wine bundles it): profile objects and colour transforms work ([bb8db1fed8e](https://github.com/nitroos-org/reactos/commit/bb8db1fed8e))
- Reproducible builds (NITRO_REPRODUCIBLE_BUILD / NITRO_STABLE_BUILD_ID), OS-update U1 ([4f9dc8aa3a7](https://github.com/nitroos-org/reactos/commit/4f9dc8aa3a7))
- System DLLs carry the Windows 10 product version, so Java reports Windows 10 / 10.0 ([9a28a56c5c7](https://github.com/nitroos-org/reactos/commit/9a28a56c5c7))
- Every user-mode NitroOS executable declares Windows 10 in its compatibility manifest, with a build lint (no behaviour change; prepares the Windows version lie) ([a26219ba130](https://github.com/nitroos-org/reactos/commit/a26219ba130))
- (weekly upstream sync: reactos/master 8fe3cee0560, 96 commits since e46f4bb1a1e; 13 conflicts resolved per the inner merge message: upstream wins except the fork storport timeouts/restart/serial-number/buffer-mapping/transfer-cap ... ([5bb9f93e7e4](https://github.com/nitroos-org/reactos/commit/5bb9f93e7e4))
- Sppc application authentication data and unlicensed answers ([085f31b9053](https://github.com/nitroos-org/reactos/commit/085f31b9053))
- Sppc/slc answer as Windows 10 does for installed, never-activated Office (measured on a disposable Windows copy): SKUs listed in ascending id order and reported Unlicensed (0xC004F014), key queries 0xC004F012, SKU information ... ([5694a5fea6d](https://github.com/nitroos-org/reactos/commit/5694a5fea6d))
- Sppc/slc export the Software Licensing client names Office resolves (documented ones return the documented no-service errors, undocumented ones SL_E_NOT_SUPPORTED on 64-bit only), SLGetLicensingStatusInformation returns the ... ([b94450f51e0](https://github.com/nitroos-org/reactos/commit/b94450f51e0))

</details>

<details><summary>Tests only (14 fixes)</summary>

- NtFreeVirtualMemory interior-base apitest (Windows 10 rows: first page frees the region, past it STATUS_FREE_VM_NOT_AT_BASE) ([5e41df0f772](https://github.com/nitroos-org/reactos/commit/5e41df0f772))
- Access-check differential tests (sampled matrix with a golden hash by default, the full matrix on request) ([e518167a166](https://github.com/nitroos-org/reactos/commit/e518167a166))
- Advapi32_apitest OpenThreadTokenLeak (no handle or token leak from OpenThreadToken on an impersonating thread) ([fd07b532e10](https://github.com/nitroos-org/reactos/commit/fd07b532e10))
- Kernel32 apitest checks that every locale name of the data resolves (and the Wine-only names Windows rejects stay unresolved) ([d02e15942ac](https://github.com/nitroos-org/reactos/commit/d02e15942ac))
- Fsregrow never deletes a still-running thread's file after a join timeout (the reported verify-open failure was the test), plus a reopen stress test and failure diagnostics ([7534af80902](https://github.com/nitroos-org/reactos/commit/7534af80902))
- Ws2_32 apitest acceptlag (a single loopback client's connects are answered at once in the first seconds after boot) ([6e148c6e82f](https://github.com/nitroos-org/reactos/commit/6e148c6e82f))
- Kernel32 apitest CsrAdoptedThreadChurn measures csrss growth after a warm-up (no per-call growth; one-time commit on i386 Debug) ([17643f6e596](https://github.com/nitroos-org/reactos/commit/17643f6e596))
- Build the d3d11 and d3d10core conformance tests (Wine 10.0) ([78f1dc510a6](https://github.com/nitroos-org/reactos/commit/78f1dc510a6))
- Ntdll apitest NtRemoveIoCompletionTerminate (a waiter terminated while a completion is posted loses nothing, for every packet kind) ([d19e24abc0e](https://github.com/nitroos-org/reactos/commit/d19e24abc0e))
- FaultContext test stops cleanly after a timeout, covers every faulting thread with the suspender and resumes before reporting ([b0594145bfd](https://github.com/nitroos-org/reactos/commit/b0594145bfd))
- Kernel32 apitest CsrAdoptedThreadChurn (CSRSS drops the records of threads it adopted when they end) ([73b537d5be5](https://github.com/nitroos-org/reactos/commit/73b537d5be5))
- Rpcrt4 interface_access refusal rows go through a generated stub and check the status a denied client sees (5, measured on Windows 10) ([533e0e32dea](https://github.com/nitroos-org/reactos/commit/533e0e32dea))
- ZwAllocateVirtualMemory kmtest expects the Windows 10 statuses measured on the oracle ([3f783e7863a](https://github.com/nitroos-org/reactos/commit/3f783e7863a))
- PagerBasic samples its paging-file baseline after the process' own pages went out, and checks the test range's slots both ways ([78ceb4c258a](https://github.com/nitroos-org/reactos/commit/78ceb4c258a))

</details>

### Limitations
New in this release:
- **IPv6, known differences from Windows:** IPv6 neighbour entries (`GetIpNetTable2`, `GetIpNetEntry2`, `ResolveIpNetEntry2`), the IPv6 forwarding table and `GetBestRoute2` for IPv6 destinations, IPv6 change notifications (`NotifyIpInterfaceChange` and similar never fire for AF_INET6), `GetTcp6Table2` (empty; `GetExtendedTcpTable(AF_INET6)` does list IPv6 sockets), the AF_INET6 statistics calls (they return IPv4 counters) and `IPV6_V6ONLY` on an AF_INET socket (accepted; Windows refuses it) answer as a system without IPv6. `IPV6_RECVIF` and `IPV6_RECVTCLASS` are accepted but `WSARecvMsg` does not deliver their control messages yet; `IPV6_UNICAST_IF` is not enforced on sends. This machine receives IPv6 UDP datagrams of at most 65487 bytes (Windows: 65527). With IPv6 on, a third-party Ethernet driver that stores the multicast list in its station-address registers can stop receiving unicast frames; tcpip detects this when an IPv4 router answers and falls back to all-multicast, and `Tcpip\Parameters\Ipv6Enable = 0` is the workaround. IPv6 is on by default; to turn it off: `reg add HKLM\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters /v Ipv6Enable /t REG_DWORD /d 0 /f` and restart (the loopback interface keeps IPv6, as on Windows).
- **IPv4 multicast without IGMP:** IPv4 groups are not announced with IGMP, so a switch that snoops IGMP does not forward them to NitroOS (Windows sends IGMPv3). An IPv4 multicast datagram reaches every socket bound to its port that has no filter for the group, joined or not (Windows: only sockets that joined). With `Ipv6Enable = 0`, IPv4 multicast does not arrive.
- **Firewall rules with conditions the filter cannot match:** the filter matches protocol, ports, addresses, ICMP type and code, interface type and program. An Allow rule that also names a service (`service=<name>` or `service=any`), connection security, authorised users or computers, a local user, a package or a specific interface is not enforced, so it lets nothing in where Windows lets the matching traffic in (narrower than Windows, never broader). A Block rule with such a condition is applied without it and so blocks more than written. Both are reported in `HKLM\SOFTWARE\ReactOS\Nitro\Firewall` (`LastPushRejectedRules`, `LastPushRejectedNames`, `LastPushBroadBlockRules`) and in the Application event log.
- **Rare crash in DirectWrite (Firefox):** in a 12-hour stress test, one Firefox child process stopped once with an access violation in `dwrite.dll` (the browser carried on). A fix is in progress (ticket SOAK-dwrite-av-null-0x11).
- **NTFS-NG file cache size:** NTFS-NG keeps up to about 2.6 % of RAM (about 158 MB on a 6 GB machine) of recently used file information in memory by design. It gives memory back under memory pressure; it is not a leak.
- **schannel:** `SCH_CREDENTIALS.pDisabledCrypto` is accepted but not enforced (the cipher suite list is mbedTLS's default), and disabling protocols applies to outbound connections only (TLS server-side is not implemented).
- **Oracle Database XE 21c EM Express:** https://localhost:5500/em does not load yet; the database at localhost:1521 works.
- **Image sections and unflushed writes:** Creating an image section from a file that also has a writable mapping sees writes that were not yet flushed (Windows reads those pages from disk). No effect on normal program loading.
- **FAT system volume:** Installing to a FAT system volume: the system can fail to start after the first restart ('SYSTEM hive could not be used'), because a grown registry hive file's size is not written back. Use NTFS, the default.
- **USB3:** the USB3 (xHCI) stack that came with the upstream sync is on the CD but not enabled by default.

Carried over from 2026.11-1:
- **Pager:** on by default on amd64 only. i386 has it off. `NitroPager=0` (HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management) turns it off on amd64. FAT page files were not reviewed under the pager.
- **Locale formats** come from Unicode CLDR 49. They are closer to Windows than in 2026.11-1, but several non-English cultures still format dates, numbers and currency differently from Windows.
- **Live CD desktop:** the live desktop of the boot CD has no 32-bit apps (installed systems are unaffected).
- **Word** installs and now reaches its Start screen, but it does not run yet: it stops at its licence check.
- **UIPI is missing:** there is no cross-process window message isolation between integrity levels.
- **VS Code integrated terminal** renders corrupted with its default WebGL renderer in most launches. Workaround: set `terminal.integrated.gpuAcceleration` to `off`.
- **Installs made before `57c2c276858`** had user-writable system directories; the upgrade boot fixes existing installs.
- Tested under QEMU/KVM only; real-hardware paths (notably the APIC HAL) are not covered.

Fixed since 2026.11-1: the 64-bit data corruption issue (see Highlights); a 1,400 MB program next to a `git clone` on a 1 GB machine now completes.

### Licences
- ReactOS and the fork's own code: GPL-2.0-or-later (0 added files with GPL-2.0-only SPDX identifiers in the release patch).
- Locale data: generated from Unicode CLDR 49.0.0, Unicode License v3 (Unicode-3.0); the notice ships on the CD.
- Time zones: generated from CLDR windowsZones (Unicode License v3) and IANA tzdata (public domain).
- mscms: Little CMS 2.20 (MIT), as Wine bundles it; the default sRGB profile is generated and CC0.
- Mesa (MIT), LLVM (Apache-2.0 with LLVM exception) and the Vulkan loader: licence texts ship on the CD next to the DLLs; the DLLs are standalone aggregates.
- Fonts: their licences are in `3rdParty` on the CD.

### Changes since the previous Nitro
This is the first release after 2026.11-1 (published 2026-11-09, `f2ee4900dab`). The upstream base moves from `e46f4bb1a1e` to `8fe3cee0560` (weekly sync #5); the delta is 453 first-parent changes, all listed under Bug fixes above. Note: on 2026-11-16 the fork's history was rewritten to correct commit metadata; the `nitro-2026.11-1` tag now points to `f2ee4900dab` (same tree as the original `87c24e29c3a`).

## reactos-nitro 2026.11-1

Tagged `nitro-2026.11-1` (2026-11-08) at fork main [`87c24e29c3a`](https://github.com/nitroos-org/reactos/commit/87c24e29c3a0239e73f3bbb4c782c28ea4a21b85). 592 changes since 2026.10-5: the memory pager is on by default on amd64, a first Windows.UI.Composition and DirectComposition layer (WebView2 and Edge render), the NitroOS firewall on by default, Wine 11.21 synchronisation, registry security descriptors, a hardened NTFS-NG and FAT, and the first release built with the SEH plugin fix.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.11-1` → [`87c24e29c3a`](https://github.com/nitroos-org/reactos/commit/87c24e29c3a0239e73f3bbb4c782c28ea4a21b85) |
| ReactOS base | upstream [`e46f4bb1a1e`](https://github.com/reactos/reactos/commit/e46f4bb1a1ea7c722f941231565144fe0c286d3e) "[SAMSRV] Implement SampRemoveUserFromAllAliases" (2026-10-25, sync #4); unchanged since 2026.10-5, so this release has no upstream sync |
| Patch | one cumulative patch over `e46f4bb1a1e` (`git diff --binary`, 257 binary files; apply with `git apply --binary`) instead of a per-topic series; applied tree `dfed06bebed1` is byte-identical to the tag |
| Artifacts | amd64-wow64 ISO, i386 ISO (both on repo.nitroos.org), source tarball, cumulative patch, SHA256SUMS |

### Highlights
592 changes (585 branch merges, 7 direct commits). The main tracks:

- **Memory pager on by default (amd64):** working-set trimming and paging of private memory, with a low-water balancer and a pager test suite. i386 stays off; `NitroPager=0` is the rollback.
- **Windows.UI.Composition and DirectComposition, first stages:** WebView2 controllers and Edge render; Edge runs with its default sandbox.
- **Sessions P0 to P2:** per-session namespace and page tables (off by default behind a flag).
- **NitroOS firewall on by default:** inbound/outbound filter, rule store in the Windows registry format, firewall.cpl, wf.msc, a block prompt.
- **Wine 11.21 synchronisation:** 55 class-A modules, comctl32, mshtml, jscript, msxml3/4, urlmon, ieframe, msvcrt and more.
- **Registry security descriptors** and eight grouped security hardening sets (described generically below).
- **ConPTY and VT input:** pseudoconsole support for VS Code, Windows Terminal and PowerShell 7.
- **PowerShell 7 preinstalled** with clean-room NetAdapter, NetTCPIP, DnsClient, Storage, ScheduledTasks and LocalAccounts modules; Scoop, .NET 4.8, Gecko, AAC and the GPU pack through the Features manager.
- **WoW64:** 50 fixes (debug API, thread context, handle information, SCSI pass-through, ioctl allow-list).
- **NTFS-NG and FAT:** journal and lock-ordering hardening, POSIX delete, chkdsk/autochk for NTFS-NG, a dosfstools 4.2 based FAT checker.
- **Heap and locks:** `RtlEnterCriticalSection` spins before waiting, and user-mode heaps get a small-block front end; the heap is about 30x faster under contention.
- **WoW64 fast path:** syscall overhead drops from about 245 ns to about 92 ns (about 2.6x lower).
- **Locale data from Unicode CLDR 49:** the 146 locale tables and calendar data are generated by an in-tree, deterministic generator (Unicode License v3; nothing taken from Windows). Also: the Windows 10 system ICU, NVMe storport miniport, NtSetInformationKey.
- **Faster NTFS-NG writes:** non-cached writes go to the device directly, up to 1 MB per request (AHCI sequential write 205 to 358 MB/s in our test).
- **Setup fixes:** the i386 live setup runs with DMA (about 1 minute to install in our test VM); FAT 0x23 under heavy load and a USB hot-plug hang are fixed; featmgr gets full AAC (LC, HE-AAC, HE-AAC v2).
- **Clean build:** the amd64 Release binaries are free of the SEH `__finally` defect (0 affected functions, verified by an objdump based scan).
- **Branding:** the product presents as NitroOS 2026.11-1; new installs default to `C:\Windows`.

### What reactos-nitro adds on top of ReactOS
Everything from the previous releases, plus the following in this release.

#### WoW64
Fifty fixes on top of 2026.10-5: the 32-bit debug API, WOW64 TEB offset, thread context in 64-bit code, extended handle information, SCSI/ATA pass-through, a 336-entry pointer-free ioctl allow-list, crash reporter in SysWOW64, ExitWindowsEx and console control forwarding.

#### NTFS and FAT
NTFS-NG journal commit runs without the core lock, POSIX delete for files, MFT record reuse, zero-fill and resident-page handling, dirty-bit handling at mount, and chkdsk/autochk through the NTFS-NG control codes. fastfat gets the stale-tail, orphan-pin, memory-pressure and oplock fixes and a FAT checker synced to dosfstools 4.2.

#### Kernel and memory
The pager (P0, P1, default-on, debug gate), per-session page tables, balancer low-water mark, commit limit as RAM plus paging files, placeholder memory (`NtAllocateVirtualMemoryEx`), QPC in user mode, scheduler and foreground-boost work, amd64 debug registers and exception parity.

#### Display and compositor
Windows.UI.Composition stages 0 to 3 (visual tree), a minimal DirectComposition, DirectWrite font fallback, per-desktop win32k work, UpdateLayeredWindow and GDI fixes, cross-process SetParent as on Windows.

#### Networking
NitroOS firewall and its UI, TCP receive-window and loopback fixes, AFD send-window and shutdown fixes, WSASendMsg, netsh portproxy, iphlpapi parity, ipconfig/net.exe output matching Windows, HTTP Server API, schannel.

#### Setup and user profiles
Default installation directory `C:\Windows` (with a junction), Windows-style computer names, no Wine Gecko at setup (installed on demand through Features), NitroOS product strings.

#### Web stack and apps
Wine 11.21 imports (mshtml, msxml3, urlmon, comctl32, msvcrt, 55 more modules), WebView2 and Edge hosting, Firefox popup/caption/stack fixes, Office C2R install support (Word itself still stops at its splash, see Limitations), Chrome and Firefox default-browser handling.

#### Other
Security hardening in eight groups (file-system links, loader and path handling, LSA, win32k USER, networking, and others), GPL-2.0-or-later headers on 92 fork-authored sources, new apitests.

## Bug fixes

The 592 changes on the fork's first-parent history between `nitro-2026.10-5` and this release (585 branch merges and 7 direct commits), grouped by area. Each line links the merge commit. Security-sensitive fixes are described generically. This section lists only what is new in 2026.11-1; it includes nothing that was already in 2026.10-5.

<details><summary>Kernel: Ke/HAL/amd64 (25 fixes)</summary>

- NtCreateThread captures the CONTEXT and INITIAL_TEB once and checks them before the process handle, as Windows does (statuses measured) ([fix/ntsmall](https://github.com/nitroos-org/reactos/commit/829ca1a1ae5))
- A ready foreground thread queued behind a busy background thread of the same priority gets a decaying boost at the next tick (busy background share on one CPU 25% -> ~12% ([fix/foreground-wallclock-share](https://github.com/nitroos-org/reactos/commit/21a3399556c))
- Nested exceptions marked during amd64 dispatch ([fix/exception-pass5](https://github.com/nitroos-org/reactos/commit/a361821305c))
- Disarm DR7 before loading user DR0-3, DR6 cleared on entry and set to no-event on user return (oracle), kd64 keeps KernelDr0-3 in sync on all processors ([fix/amd64-dr](https://github.com/nitroos-org/reactos/commit/47fbf29dc41))
- Threads start in ntdll!RtlUserThreadStart through kernel32's thread start, native x64 DEP permanent (as Windows), amd64/WoW64 user callback stack layouts, RaiseException keeps non-volatile ... ([fix/exception-pass4](https://github.com/nitroos-org/reactos/commit/fb6a8ed3e2a))
- XState contexts as Windows (RtlInitializeExtendedContext writes only the CONTEXT_EX, GetThreadContext writes only features in use and reports overflow), XSTATE lengths ... ([fix/exception-x64-pass3](https://github.com/nitroos-org/reactos/commit/92c5faf92e0))
- Amd64 user hardware breakpoints (per-thread DRs loaded on return to user mode, kernel DRs in kernel mode, Windows sanitizing), TF cleared before single-step and user dispatch ([fix/ke-amd64-user-debug-registers](https://github.com/nitroos-org/reactos/commit/1bb1249dfc1))
- X87/SSE control state in the contexts of native x64 user frames, unwind context copies drop CONTEXT_XSTATE ([fix/exception-x64-pass2](https://github.com/nitroos-org/reactos/commit/880abc638eb))
- Amd64 user port I/O denied, WoW64 SIMD code, int3/int 2d parameter counts, 64-bit DS/ES ([fix/exception-winetest-x64-clusters](https://github.com/nitroos-org/reactos/commit/4a6dc54f029))
- The process that owns the foreground window keeps its foreground quantum (CSRSS console-focus background requests reset it to 6 → 50/50) ([fix/foreground-quantum-share](https://github.com/nitroos-org/reactos/commit/581114a9ac4))
- MessageWakeBoost waits until the waiter is blocked and tolerates decay ([fix/sched-followups](https://github.com/nitroos-org/reactos/commit/6b4a7517dbb))
- Clock IPI only per completed tick (APs charged ~16x wall time at 1 ms timer resolution), window-message wakes boost +2 and GetMessage/PeekMessage no longer yield to lower-priority CPU hogs ... ([fix/clock-accounting-input-tick](https://github.com/nitroos-org/reactos/commit/33441a2ec1a))
- Foreground scheduling class on foreground changes (KeSetPriorityAndQuantumProcess applied no quantum when the base priority was unchanged), keyboard/mouse input wake boosts ([fix/foreground-responsiveness](https://github.com/nitroos-org/reactos/commit/b8e4c9ada77))
- CONTEXT_EXCEPTION_REQUEST/REPORTING/SERVICE_ACTIVE/EXCEPTION_ACTIVE per oracle (amd64 KTRAP_FRAME.ExceptionActive, i386 ErrCode markers) ([fix/context-exception-request-flags](https://github.com/nitroos-org/reactos/commit/6004e8b0592))
- RtlGetUnloadEventTraceEx contract, amd64 x87 #MF delivery (CR0.NE + KiFloatingErrorFault), KeContextToTrapFrame forces user selectors (bogus selector bugchecked 0x1E) ([fix/x64-exception-winetest](https://github.com/nitroos-org/reactos/commit/5ba2274188d))
- Amd64 int3 ExceptionAddress at the int3 (as Windows/i386), WoW64 debug.c nested record + continue failure, Dbgk FileHeader reads under SEH ([fix/debug-api-followups](https://github.com/nitroos-org/reactos/commit/c99a1a0567f))
- IRTimer with NtCreateTimer2/NtSetTimer2/NtCancelTimer2/NtSetTimerEx, clock raised only while a high-resolution timer is due, CREATE_WAITABLE_TIMER_HIGH_RESOLUTION and tolerable delay in ... ([fix/high-resolution-waitable-timer](https://github.com/nitroos-org/reactos/commit/72df60c6bf9))
- Recheck affinity under the thread lock in the remote ready take ([fix/sched-review-nits](https://github.com/nitroos-org/reactos/commit/cd87506faf0))
- At quantum end a processor with no local ready thread of the current priority takes one from another processor (threads allowed on every processor, preferring this ideal processor), so ... ([fix/ke-ready-queue-rebalance](https://github.com/nitroos-org/reactos/commit/8f3b6d6ad2c))
- A wait that is satisfied at once no longer costs a quantum unit, as on Windows 10 (threads looping on signaled objects kept 0% vs a spinner ([fix/ke-satisfied-wait-quantum](https://github.com/nitroos-org/reactos/commit/2b148e8e41d))
- NtQuerySystemProcessorPerformance apitest guards idle/kernel time accounting (KernelTime >= IdleTime, counters advance) ([fix/ke-up-idle-time](https://github.com/nitroos-org/reactos/commit/f1f8e681c60))
- Kernel-mode delays never end before the interval, as on Windows (KeDelayExecution kmtest) ([fix/ke-delay-kernel-bootanim-ext-r](https://github.com/nitroos-org/reactos/commit/00bb9f058ff))
- [NTOS:KE] correct the reason kernel-mode delays stay tick-granular (measured: floppy head-settle and boot-logo 15 ms delays cost two ticks each when counted from now) ([fix/ke-delay-kernel-bootanim](https://github.com/nitroos-org/reactos/commit/4db13c47690))
- User mode delays (Sleep, NtDelayExecution) never end before the interval has passed ([fix/timer-wait-early-return](https://github.com/nitroos-org/reactos/commit/4e60f0ddcdc))
- Run the STATUS_UNWIND_CONSOLIDATE callback (C++ catch blocks) from a frame that unwinds to the target context, so a rethrow no longer dispatches through already-unwound frames — PowerShell ... ([fix/amd64-unwind-consolidate](https://github.com/nitroos-org/reactos/commit/931b7b27d5e))

</details>

<details><summary>Kernel: Mm/Cc (36 fixes)</summary>

- RtlEnterCriticalSection spins (up to the section's spin count) before waiting, without barging past queued waiters ([fix/heapmt](https://github.com/nitroos-org/reactos/commit/a11d1d96126))
- NitroPagerDebug (fault injection, pager test commands) is ignored by Release builds unless booted with /NITROPAGERDEBUG, in the kernel and in NTFS-NG (a value planted by any user no longer ... ([mm/pager-dbggate](https://github.com/nitroos-org/reactos/commit/c4461be443f))
- NitroPager values above 2 are clamped to 0 right after the control values are read, before ARM3 phase 0 (a planted value no longer switches the pager on in phase 0 and off in phase 1) ([mm/pager-clamp](https://github.com/nitroos-org/reactos/commit/62dd9b82219))
- NitroPager ON by default on amd64 (off on i386 until its soak gate is met ([mm/pager-default](https://github.com/nitroos-org/reactos/commit/5acf71424c1))
- The section-fault pre-fault holds the page table it makes valid (MmHoldPageTable/MmReleasePageTable) so the 2-level UsedPageTableEntries invariant holds and an unused page table is freed ... ([fix/i386pde](https://github.com/nitroos-org/reactos/commit/2374bfda0db))
- NitroPager P1 (flag-gated, off by default): working-set trimmer with per-process cursors and legacy-consumer share, background modified-page writer with slot runs, paging-file ... ([mm/pager-p1](https://github.com/nitroos-org/reactos/commit/0eaf931ccc8))
- A cut of a file whose cache map is being deleted zeroes the resident pages past the new end, so the pending delete-flush can no longer write old data over a regrown range (stale bytes after ... ([fix/ccflush](https://github.com/nitroos-org/reactos/commit/cb25637ab72))
- NitroPager P0 (flag-gated, off by default) - ARM3 private memory paged out on request: owner-tagged page-file slots, private standby repurpose, EmptyWorkingSet + SystemMemoryListInformation ... ([mm/pager-p0](https://github.com/nitroos-org/reactos/commit/c5d6c754bb3))
- Sessions P1 - per-session namespace for sessions other than 0 (session-tagged BNO, AppContainerNamedObjects, Windows-measured DACLs on \Sessions\<n>, \Sessions\<n>\Windows and BNOLINKS ... ([sess/p1](https://github.com/nitroos-org/reactos/commit/f3d301c15c0))
- Pagersoak, the in-guest memory-pressure and integrity test program for the pager phases (private memory with per-page checksums, trim/purge cycles, file intent/ack log for power-cut checks) ([mm/pager-H](https://github.com/nitroos-org/reactos/commit/90109a84c35))
- The balancer keeps a low-water mark of free pages (1/32 of RAM, 4-32 MB) and allocators wake it below it, so cache views are trimmed before the free list empties (1 GB guests no longer ... ([fix/lowmem](https://github.com/nitroos-org/reactos/commit/03a4a264628))
- PAGE_TARGETS_INVALID / PAGE_TARGETS_NO_UPDATE accepted with execute protections (validated and dropped, as Windows reports the plain protection) in allocations, protection changes and views ... ([fix/nodev8](https://github.com/nitroos-org/reactos/commit/24fc9830a1b))
- IopCloseFile waits for the file object lock before the unlock-all only when a thread of the closing process has a request in progress on it (as measured on Windows) ([fix/closehang](https://github.com/nitroos-org/reactos/commit/893c7bf5b56))
- Sessions P2 review follow-ups - a session leader holding the last reference drops its view, data-page reference and session bit ([sess/p2-fu](https://github.com/nitroos-org/reactos/commit/82881a08a0a))
- Sessions P2 - per-session page tables (processes take their session's tables, smss drops its view on detach), session 1 with a basesrv-only csrss at NitroSessions=4 (test flag), Sm API gate ... ([sess/p2](https://github.com/nitroos-org/reactos/commit/865f2ff3b0f))
- Shutdown gives up on a dirty page whose write keeps failing (8 failures over 5 s, or a device with no successful write) and logs a lost delayed write, instead of looping forever ([fix/shutloop](https://github.com/nitroos-org/reactos/commit/62fbf6becb5))
- Sessions P0, the memory manager runs more than one session (behind NitroSessions, default 0 = today's code path): lazy unmap of the leader's session view, private session page tables on ... ([sess/p0](https://github.com/nitroos-org/reactos/commit/6ec651c0aed))
- NtQueryVirtualMemory classes 1 (working set), 5, 7 and 8 answer as Windows 10 does (psapi QueryWorkingSet works), MemorySectionName statuses and handle type check, VirtualQuery reports a ... ([fix/queryvm](https://github.com/nitroos-org/reactos/commit/6f6aa8d2c3a))
- CreateThread/CreateRemoteThread take the stack size as SIZE_T as in the Windows headers (a 1 TB stack on amd64 was cut to the default and never refused ([fix/commitlim](https://github.com/nitroos-org/reactos/commit/db0c9a406b0))
- The lazy writer leaves a file it could not lock without waiting for the next pass, whole, instead of writing its later views out of order (the file system zero-filled ~90 MB below them ... ([fix/ntdelstall](https://github.com/nitroos-org/reactos/commit/ce2d68a789a))
- A page-in takes no file-system lock when the thread already holds the file's main resource, otherwise the paging resource shared (starve-exclusive, recursive), and no section-creation ... ([fix/mm-pagein-locking](https://github.com/nitroos-org/reactos/commit/f21ec784c99))
- Cc defers uninitializing a closed file's shared cache map (ntfsng opt-in ([fix/cc-lazy-ntfs-only](https://github.com/nitroos-org/reactos/commit/0e2a1bd9875))
- NtQueryVirtualMemory(MemoryRegionInformation, class 3) implemented as Windows 10 (oracle RegionType values, whole-allocation sizes), WoW64 thunk ([fix/memory-region-information](https://github.com/nitroos-org/reactos/commit/319d94fc8b5))
- Placeholder memory (NtAllocateVirtualMemoryEx, NtMapViewOfSectionEx, NtUnmapViewOfSectionEx ([feat/mm-placeholders](https://github.com/nitroos-org/reactos/commit/0926213cbfc))
- A relocated image's code goes back to PAGE_EXECUTE_READ after the fix-ups (was execute-only PAGE_EXECUTE), sections without explicit protection get the section mapper's defaults ([fix/reloc-image-protection](https://github.com/nitroos-org/reactos/commit/31b1e759c3f))
- PDH/perf-data Paging File object, wmic pagefile alias with list/get/format (oracle layout), systeminfo page file location from WMI ([fix/pagefile-gaps](https://github.com/nitroos-org/reactos/commit/c9f85f39e46))
- The console framebuffer covers the view, not the 120x9001 screen buffer (540 MB of CSRSS commit per console window) ([fix/commit-baseline-boot](https://github.com/nitroos-org/reactos/commit/e5f88dbd32f))
- Report CommitLimit as RAM plus paging files (as Windows), AvailPageFile = limit - charge ([fix/commit-limit-windows](https://github.com/nitroos-org/reactos/commit/eee078032bb))
- QPC follow-ups — HalpKvmTscStable cleared per read, KeQueryPerformanceCounter fenced like user mode, Hygon as AMD, DisableUserQpc registry knob ... ([fix/qpc-followups](https://github.com/nitroos-org/reactos/commit/5a5b39c6c11))
- QueryPerformanceCounter in user mode from KUSER_SHARED_DATA (RDTSCP, Windows-style bypass flags) at 10 MHz as on Windows 10 — 97 → 18 ns per call x64, 332 → 23 ns WoW64 ([perf/usermode-qpc](https://github.com/nitroos-org/reactos/commit/33bc5d9cb6e))
- Drop a VirtualLock when the last mapping of a section page goes (one page leaked per locked+unmapped cycle), correct the delete-path assert, test fails cleanly ([fix/mm-section-page-leak-nits](https://github.com/nitroos-org/reactos/commit/48b6c7e39b7))
- Drop the prototype PTE page's share count when a pagefile-backed segment frees a page (one page leaked per section cycle) ([fix/mm-section-page-leak](https://github.com/nitroos-org/reactos/commit/eb0935f3ba3))
- Partially overlapping pins in the cache manager serialize as on Windows (gap BCBs plus an OBCB holding every touched BCB lock in ascending order) ([fix/cc-partial-overlap-pins](https://github.com/nitroos-org/reactos/commit/822e31f719e))
- AnyCPU .NET executables (IL-only PE32 without 32-bit flags) start as native 64-bit processes like on Windows ([fix/dotnet-anycpu-native-x64](https://github.com/nitroos-org/reactos/commit/88cb0a81514))
- System-managed paging files sized like Windows 10 (RAM/8 initial, max(3xRAM, 4 GB) maximum, at most 1/8 of the volume) — a large RAM no longer fills a small NTFS volume ([fix/smss-pagefile-cap](https://github.com/nitroos-org/reactos/commit/54bef1972c1))
- Amd64 uses all RAM (GlobalMemoryStatusEx 64-bit, freeldr cap, pool sizing, system-view PDEs, FAT pagefile cap) ([fix/mm-above-4gb](https://github.com/nitroos-org/reactos/commit/45d30452e5d))

</details>

<details><summary>Kernel: Ob/Se/Ps/Ex/registry (31 fixes)</summary>

- NtSetInformationKey implemented (6 classes, oracle-matched class/length/access/buffer checks, WoW64 passthrough ([fix/smalls19](https://github.com/nitroos-org/reactos/commit/5f828c4b1c5))
- NtAlertThreadByThreadId/NtWaitForAlertByThreadId (Office probes them ([fix/smalls18](https://github.com/nitroos-org/reactos/commit/63f538a69ee))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/smalls10](https://github.com/nitroos-org/reactos/commit/200726fd1f2))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/acotl](https://github.com/nitroos-org/reactos/commit/6776aad7ff1))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/lowboxfu](https://github.com/nitroos-org/reactos/commit/e4fd04104c2))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/lowbox](https://github.com/nitroos-org/reactos/commit/3b3a6cf258d))
- The iphlpsvc PortProxy config thread re-arms its registry change notification only after it fired (a new request was queued every 10 s poll: CmNn grew ~360/h) ([fix/cm-notify-leak](https://github.com/nitroos-org/reactos/commit/d5abc72cc2d))
- CmpLookInCache no longer converts a KCB bucket lock out of order under the shared sorted array (registry/SCM freeze under concurrent opens) ([fix/cm-kcb-lock-order](https://github.com/nitroos-org/reactos/commit/4f96b9109c0))
- BuildLabEx as Windows 10 22H2 (per arch), RegGetValueW/A size query with REG_SZ|REG_EXPAND_SZ and expansion ([fix/registry-small](https://github.com/nitroos-org/reactos/commit/24ef7614c94))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/regacl-sk-recount](https://github.com/nitroos-org/reactos/commit/a2bccc614ee))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/regacl-r7c-timezone](https://github.com/nitroos-org/reactos/commit/d74bc7db3ff))
- A loaded hive frees its file image, its name and the root key keep-alive reference on unload (about 1 MB of paged pool per hive load) ([fix/cm-hive-unload-leak](https://github.com/nitroos-org/reactos/commit/7c5f45e1699))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/regacl-r7-usermode](https://github.com/nitroos-org/reactos/commit/a1ab73529c3))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/regacl-r1-sk-primitives](https://github.com/nitroos-org/reactos/commit/f11d3342e0c))
- Release builds list one NITRO-<version> Win32_QuickFixEngineering row (never a KB number), dev builds none ([fix/qfe-nitro-release-row](https://github.com/nitroos-org/reactos/commit/a09efc1b3aa))
- Partial WNF — NtQueryWnfStateData (Windows 10 answers for the quiet-hours state Thunderbird/Firefox query, NOT_FOUND otherwise) and Rtl(Un)SubscribeWnfStateChangeNotification ([fix/wnf-query-minimal](https://github.com/nitroos-org/reactos/commit/c684ad54c1b))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/token-query-parity](https://github.com/nitroos-org/reactos/commit/d13e598a877))
- NtQueryInformationToken and the NtAccessCheck family accept the Windows 8+ token pseudo handles (-4 process, -5 thread, -6 effective) for query access only, as on Windows 10 (Windows ... ([fix/token-pseudo-handles](https://github.com/nitroos-org/reactos/commit/8960cb6f9bd))
- IoWMIOpenBlock closes its kernel handle ([fix/system-handle-leak-ps7](https://github.com/nitroos-org/reactos/commit/f584e76b03d))
- Accept the AppContainer profile names Windows accepts (oracle table), create and delete never leave Packages ([fix/appcontainer-name-parity](https://github.com/nitroos-org/reactos/commit/a121ad827f5))
- Equal compressed sibling names handled as Windows (second dropped), mkhive and the boot loader use the Unicode case table ([fix/cm-case-table-leftovers](https://github.com/nitroos-org/reactos/commit/8cbb0f0a7ed))
- Bring subkey index hashes and order up to the Unicode case table when a hive is checked ([fix/cm-lh-hash-selfheal](https://github.com/nitroos-org/reactos/commit/b67485aed05))
- Stored case in KeyNameInformation, Unicode case tables as Windows, CmpAddSubKey fails cleanly, rename hardening ([fix/cm-rename-followups](https://github.com/nitroos-org/reactos/commit/6f1f2dbb8bf))
- Implement NtRenameKey (new key cell, index swap, KCB re-key with descendant rehash), RegRenameKey, WoW64 thunk, ZwRenameKey ([feat/cm-ntrenamekey](https://github.com/nitroos-org/reactos/commit/7f5812d24d0))
- The NT 6 token classes report what Windows reports with UAC off (TokenElevationType Default, TokenElevation from the Administrators group or the elevating privileges, TokenLinkedToken ... ([fix/token-elevation-classes](https://github.com/nitroos-org/reactos/commit/4265a3f00c2))
- Win32_QuickFixEngineering with the Windows 11-property schema, populated from installed servicing packages (empty when none) — Get-HotFix ([fix/wmi-qfe-properties](https://github.com/nitroos-org/reactos/commit/d4fc238b112))
- Userenv CreateAppContainerProfile/DeleteAppContainerProfile/GetAppContainerFolderPath/GetAppContainerRegistryLocation (Windows registry and folder layout, validated names, paths confined ... ([feat/appcontainer-profile-api](https://github.com/nitroos-org/reactos/commit/f7f7ad5419d))
- SERVICE_CONFIG_REQUIRED_PRIVILEGES_INFO and SERVICE_CONFIG_TRIGGER_INFO in services.exe/advapi32 (registry-backed, Windows layouts incl ([fix/scmr-small-gaps](https://github.com/nitroos-org/reactos/commit/8ebb1969b3a))
- Registry certificate stores write adds, deletes, replacements and property changes through immediately, honour CERT_STORE_CTRL_AUTO_RESYNC, refuse changes on read-only handles ([fix/crypt32-regstore-write-through](https://github.com/nitroos-org/reactos/commit/3a2d4c282b0))
- QueryServiceConfig2/ChangeServiceConfig2 levels 3/5/7, EnumDependentServices access ([fix/scm-query-config](https://github.com/nitroos-org/reactos/commit/46811eb4543))
- Ws2_32 thread detach + shell32 ProfileList key leak ([fix/thread-handle-leak](https://github.com/nitroos-org/reactos/commit/1eb5895e994))

</details>

<details><summary>I/O + fs libs (8 fixes)</summary>

- FsRtl byte-range locks belong to their file object (and process and key): closing or unlocking through one file object no longer releases locks taken through another ([fix/locksep](https://github.com/nitroos-org/reactos/commit/48bf7d2d803))
- CancelSynchronousIo apitest for the libuv reader-stop loop (no kernel change ([fix/cancelio](https://github.com/nitroos-org/reactos/commit/ee153e34d5f))
- NtCancelSynchronousIoFile keeps at most one pending cancel APC per thread and I/O status block (a caller cancelling in a loop while the target thread could not run kernel APCs queued ... ([fix/cancel-sync-io-apc-flood](https://github.com/nitroos-org/reactos/commit/a906972438e))
- A pending replace over a read-only target clears the attribute and retries also on STATUS_ACCESS_DENIED (what NTFS returns), so delayed updates of read-only files apply ([fix/smss-readonly-rename](https://github.com/nitroos-org/reactos/commit/d56bfbf67e7))
- FindNextFileW no longer drops a directory entry whose name ends on the last byte of its query buffer (rmdir /s, del /s left files behind) ([fix/rmdir-s-leftover](https://github.com/nitroos-org/reactos/commit/7fc6f446124))
- NtQueryInformationFile passes FileIdInformation (59) on, ntfsng answers it as NTFS (std::filesystem::equivalent, Office C2R) ([fix/fileidinfo-equivalent](https://github.com/nitroos-org/reactos/commit/0e6f4c7f38f))
- IoIs32bitProcess decides by the issuing thread's process (create/information/flush/unlock requests from WoW64 got FALSE), NULL-thread IRPs no longer dereferenced ([fix/io-is32bitprocess](https://github.com/nitroos-org/reactos/commit/369df8be0a6))
- Port-only I/O requests survive their issuing thread's exit and complete through the completion port as on Windows (detached table, process-context completion, cancel/close/process-exit ... ([fix/iocp-irps-survive-thread-exit](https://github.com/nitroos-org/reactos/commit/ab83bb41fca))

</details>

<details><summary>NTFS (ntfsng) (26 fixes)</summary>

- CcCopyRead/CcCopyWrite through a file object without a private cache map keep the shared map referenced for the call (the lazy writer deleted an unopened map under the copy's VACB: bugcheck ... ([fix/ng139](https://github.com/nitroos-org/reactos/commit/97ed0ee0988))
- MmCanFileBeTruncated no longer counts the cache manager's own section while CcRosDeleteFileCache flushes it (transient ERROR_USER_MAPPED_FILE on CREATE_ALWAYS/SetEndOfFile under load, NTFS ... ([fix/umapped](https://github.com/nitroos-org/reactos/commit/6d266df19e0))
- NTFS-NG tracks where its resident pages are known zero and only re-zeroes the page the old end sits in (an overwrite by appends re-zeroed every page of the old file at each growth: 60-77 s ... ([fix/tcpfu](https://github.com/nitroos-org/reactos/commit/62f3553ca64))
- A section view fault makes its page tables before it takes the segment lock (lock-order deadlock with the lazy writer at low memory -> bugcheck 0x7A) ([fix/ng7a](https://github.com/nitroos-org/reactos/commit/74454485213))
- NTFS-NG zeroes resident cache pages past the old size before a growth and after a failed purge, so a shrink/regrow can never show old data ([fix/ngstale](https://github.com/nitroos-org/reactos/commit/c9b00e7adde))
- NTFS-NG NgZeroGap re-attaches the file's node before each piece (a paging read could park it during the unlocked transfer of the previous piece -> bugcheck 0x7E under memory pressure) ([fix/ng7e](https://github.com/nitroos-org/reactos/commit/98ec451a5f2))
- NTFS-NG named-stream search contexts go through the base inode ([fix/streamaudit](https://github.com/nitroos-org/reactos/commit/908aef9ea0a))
- NTFS-NG sets the initialized size of a named stream through the base inode (through the stream's private record copy the new size was lost at unmount, so non-resident named streams read ... ([fix/attrhang](https://github.com/nitroos-org/reactos/commit/62a674be3b6))
- NTFS-NG gives a new attribute the first instance number no live attribute of the MFT record carries (the 16-bit counter wrapped after ~43,700 renames between short and long names and every ... ([fix/notifyflaky](https://github.com/nitroos-org/reactos/commit/d7d492f0d9c))
- NTFS-NG zero-fills the gap below a write past the initialized size in 1 MB pieces outside the volume lock (under the file's own paging write lock), raising the initialized size after each ... ([fix/zerofill](https://github.com/nitroos-org/reactos/commit/d80f64b0c22))
- The zero page thread maps, zeroes and unmaps on one processor and flushes only that processor's TLB (x86/x64) ([fix/zeroipi](https://github.com/nitroos-org/reactos/commit/00d803694e1))
- An NTFS-NG extend that cannot fit in the free clusters fails before any change (a retried failing extend wrote a journal transaction each time and leaked a cluster) ([fix/ntfsng-full-extend](https://github.com/nitroos-org/reactos/commit/a50ce1bcee1))
- Ntfsng keeps VOLUME_IS_DIRTY on disk while a session has changes (foreign systems still see an unclean volume) but FSCTL_IS_VOLUME_DIRTY/fsutil and autochk report dirty only for a real flag ... ([fix/ntfsng-dirty-bit-b](https://github.com/nitroos-org/reactos/commit/b910adfca4c))
- POSIX delete for files on ntfsng as Windows 10 ($Extend\$Deleted, purged at mount), DeleteFileW uses FileDispositionInformationEx with fallback ([feat/ntfsng-posix-delete-files](https://github.com/nitroos-org/reactos/commit/1f1713f8db5))
- Idle FCBs with cached data are flushed and purged past FcbCacheMax so they get freed (50k files: 64 MB -> 2.5 MB NP) ([fix/ntfsng-fcb-free](https://github.com/nitroos-org/reactos/commit/257aba4c8c9))
- Journal review nits (acquire loads, documented DONE pin, overflow counter, one fault-stage helper) ([fix/ntfsng-unlocked-commit-nits](https://github.com/nitroos-org/reactos/commit/b69fe2e08d5))
- Chkdsk/autochk check NTFS-NG volumes through FSCTL_NG_CHECK (ntfsng consistency check), safe /f repairs (leaks only), system-volume /f schedules the check at the next boot as Windows ([feat/ntfs-chkdsk](https://github.com/nitroos-org/reactos/commit/8d0858adfae))
- Ntfsng FCB lookups by MFT record use a hash instead of scanning every FCB since boot (small-file delete ~1.3k -> ~11k files/s) ([fix/ntfsng-delete-speed](https://github.com/nitroos-org/reactos/commit/270e951e4f2))
- Ntfsng journal commit I/O runs without CoreLock (seal/IO/reap ([fix/ntfsng-unlocked-commit](https://github.com/nitroos-org/reactos/commit/10a63c0ac0b))
- Clusters allocated ahead of a growing stream (no commit and CoreLock hold per extension), Debug CoreLock hold histogram ([fix/ntfsng-commit-alloc-lock](https://github.com/nitroos-org/reactos/commit/8b137c6ed2c))
- A foreign dirty flag is cleared at mount after a clean $LogFile and a passing consistency check, FSCTL_MARK_VOLUME_DIRTY, a boot volume kept read-only boots with a notice instead of ... ([fix/ntfsng-dirty-boot-volume](https://github.com/nitroos-org/reactos/commit/f06c5c083e6))
- Paging and non-cached reads without CoreLock, unlocked write hardened and fault-tested, non-cached reads wait for in-flight stream writes (race since d530677da6f) ([fix/ntfsng-corelock-followups](https://github.com/nitroos-org/reactos/commit/b18b0f13e44))
- Ntfsng paging writes do their disk transfer without holding CoreLock (file opens no longer wait behind background writers) ([fix/ntfsng-corelock-io](https://github.com/nitroos-org/reactos/commit/d530677da6f))
- Mft_data_pos updated under mftbmp_lock (no lost lowering), user records never get sequence number 0, reuse tests strict + threaded ([fix/ntfsng-mft-reuse-followups](https://github.com/nitroos-org/reactos/commit/de12ba0326a))
- Ntfsng reuses a freed MFT record at once (create/delete churn no longer fills the $MFT page cache in nonpaged pool) ([fix/nonpaged-pool-leak-msi](https://github.com/nitroos-org/reactos/commit/89eaab17466))
- Ntfsng's shim mutex waits only when contended (FAST_MUTEX protocol), the flusher runs at the critical work queue priority, disk completions boost their waiters — NTFS operations stay in ... ([fix/ntfsng-flusher-convoy](https://github.com/nitroos-org/reactos/commit/d1c4bdf765a))

</details>

<details><summary>FAT (11 fixes)</summary>

- Fastfat writes Vcb->VcbState with interlocked OR/AND (55 writers ([fix/fat23b](https://github.com/nitroos-org/reactos/commit/f608f045854))
- Fastfat clears VCB_STATE_FLAG_CREATE_IN_PROGRESS in a finally around FatOpenExistingFcb's flush/purge region (a raise there left the volume flagged and the next create bugchecked 0x23) ([fix/fat23](https://github.com/nitroos-org/reactos/commit/a690f0ba892))
- Below the reserve, a user-mode fault on a section page waits for the balancer like a demand-zero fault, and MmCreateKernelStack waits (bounded) instead of failing: mapped-file churn no ... ([fix/fathang](https://github.com/nitroos-org/reactos/commit/a03b2179aa4))
- Fsregrow reports failures per variant ([fix/mapbeyond](https://github.com/nitroos-org/reactos/commit/96d7415f8a9))
- Fastfat dirties repinned ranges again before unpinning them, so a lazy write between the early dirty and the later change can no longer drop a directory entry's first cluster (lost cluster ... ([fix/fatorph](https://github.com/nitroos-org/reactos/commit/9e216984d12))
- Fastfat clears the tail of the last sector and purges cached pages past the new end when a file is cut (old bytes past the cut were read back after a regrow and reopen) ([fix/fatstale](https://github.com/nitroos-org/reactos/commit/8a2c43f1033))
- R2: fastfat's volume file gets ValidDataLength = FatMaxLarge like its directory and EA files (a dropped cache page of the FAT was re-read as zeros under memory pressure: free-count drift ... ([fix/ccdirty](https://github.com/nitroos-org/reactos/commit/385335d27fb))
- Fastfat metadata pins wait for memory (50 ms retries, up to 60 s) instead of failing half way through an operation with STATUS_NO_MEMORY, as Windows blocks ([fix/fatpress](https://github.com/nitroos-org/reactos/commit/e1b758e3157))
- FsRtl oplocks return STATUS_PENDING for queued requests (Windows contract), no double IntLock release, no walking freed list entries ([fix/fatoplock](https://github.com/nitroos-org/reactos/commit/0fc00ed3f21))
- MmPurgeSegment keeps a dirty page that is only partly in the purge range (a file cut mid-page with its cache views unmapped lost the kept bytes as zeros) ([fix/cc-lazy-fat-r2](https://github.com/nitroos-org/reactos/commit/abf737f9835))
- FAT checker synced to dosfstools 4.2 + later fsck.fat fixes (GPL-3.0-or-later, recorded), autochk repairs dirty FAT volumes, BootExecute 'autocheck autochk *' as Windows ([feat/fat-checker-sync-autochk](https://github.com/nitroos-org/reactos/commit/89ab050ded6))

</details>

<details><summary>win32k/GDI/USER (41 fixes)</summary>

- SetParent works on another process' window as on Windows ([fix/cross-process-parent](https://github.com/nitroos-org/reactos/commit/692d5cd1c62))
- MaskBlt/StretchBlt pattern fills honour the DC brush origin, negative pattern offsets wrap correctly in the 8/16/24/32 bpp blitters ([fix/smalls12](https://github.com/nitroos-org/reactos/commit/b1b6d0b6f65))
- Win32k message behaviour closer to Windows 10 (measured on the oracle): initial power-setting notification, WM_DWMNCRENDERINGCHANGED, owner-group WM_WINDOWPOSCHANGING, no WM_NCPAINT for a ... ([fix/msggaps](https://github.com/nitroos-org/reactos/commit/c1d756e3459))
- D3DKMTCheckOcclusion answers as Windows 10 does without a display miniport (live window: success ([fix/smalls2](https://github.com/nitroos-org/reactos/commit/190c1fb37ca))
- GetGlyphOutline holds the FreeType lock through every read of the glyph slot for all formats (bitmap, gray, native, bezier read it after unlocking: threads drawing glyph outlines of one ... ([fix/ggorace](https://github.com/nitroos-org/reactos/commit/0652c44dbbb))
- Starting 50 windows at once no longer overflows the kernel stack (the z-order call inside a foreground switch activated again and threads took the foreground from each other, one nesting ... ([fix/np50](https://github.com/nitroos-org/reactos/commit/f3e34d10976))
- Font size is set and read under one hold of the FreeType lock in GetOutlineTextMetrics, GetGlyphOutline, GetKerningPairs and ExtTextOut's space measuring (8 threads at different sizes of ... ([fix/fontrace](https://github.com/nitroos-org/reactos/commit/0ef0765d2eb))
- DwmGetWindowAttribute answers like Windows 10 (caption button bounds, extended frame bounds, NC rendering, cloaked and the other DWORD attributes ([fix/office-paint](https://github.com/nitroos-org/reactos/commit/fb55bca6f81))
- UpdateLayeredWindow(ULW_ALPHA) blends each update once over a snapshot of the screen below the window, not over the window's previous frame (repeated updates accumulated ([fix/ulw-alpha](https://github.com/nitroos-org/reactos/commit/253b0bd36aa))
- Riched20 draws a paragraph whose characters the font lacks as plain text through font linking (WordPad and RichTextBox drew CJK as nothing) ([fix/richedit-cjk](https://github.com/nitroos-org/reactos/commit/754bc61c150))
- A failed window creation drops its window station reference (one sandbox window station leaked per failed CreateWindow) ([fix/winsta-leaks](https://github.com/nitroos-org/reactos/commit/80b9b74c999))
- GDI font linking picks linked fonts by face name, not the base font's pitch (fixed-pitch bases such as Notepad's dropped every CJK link: Hangul showed as boxes) ([fix/gdi-hangul](https://github.com/nitroos-org/reactos/commit/edc4a797873))
- A minimal DirectComposition (dcomp.dll device, window targets, visuals, swap chain content) and DXGI CreateSwapChainForComposition (GDI present into the bound window) ([fix/webview2-gpu](https://github.com/nitroos-org/reactos/commit/3a2a1d89e3c))
- Logical-to-device conversion is exact integer arithmetic without scaling and saturates instead of overflowing (an INT_MAX clip rect became INT_MIN..0 and clipped all text: WinForms ... ([fix/clip-intmax](https://github.com/nitroos-org/reactos/commit/a4cedb254cd))
- A realized font reports its own requested style instead of the last request stored in the shared face (font matching no longer drifts ([fix/font-request-state](https://github.com/nitroos-org/reactos/commit/14ab663e3c7))
- Font enumeration reports each face's own weight and style instead of the last request's (GDI+ found 'Arial Italic' first and reported Arial missing to GraphPad Prism) ([fix/arial-enumeration](https://github.com/nitroos-org/reactos/commit/2727b53faec))
- The Display applet (and timedate, sysdm environment, intl) broadcast setting changes with SendMessageTimeout(SMTO_ABORTIFHUNG) so a hung window no longer blocks applying a new resolution ([fix/desk-resolution-hang](https://github.com/nitroos-org/reactos/commit/b6531b40780))
- GraphPad Prism 11 starts (SetWindowRgn no longer raises the window: Prism's sibling walk looped) ([fix/prism](https://github.com/nitroos-org/reactos/commit/a2abdaeac46))
- Firefox popups (downloads panel, app menu, doorhangers) no longer show a black box ([fix/firefox-popup-black](https://github.com/nitroos-org/reactos/commit/f61064e6adf))
- DirectWrite system font fallback maps CJK, Hangul, emoji, symbols, Hebrew/Arabic/Greek/Cyrillic/Devanagari to the fonts NitroOS ships ([fix/dwrite-fallback](https://github.com/nitroos-org/reactos/commit/ce5e7e4d8ea))
- Cross-desktop SetParent fails with ERROR_INVALID_PARAMETER as Windows 10 (oracle) ([fix/setparent-cross-desktop](https://github.com/nitroos-org/reactos/commit/f5429657053))
- Per-desktop lookups instead of the input desktop, class clone chain and callprocs kept valid across desktops, deleted desktop's window freed in CSRSS's context ([fix/win32k-desktop-followups](https://github.com/nitroos-org/reactos/commit/aa7abb7f829))
- Desktop views released at process destroy (desktop+heap+winsta per sandboxed process), RemoveMenu submenu lock, exiting-thread TEB pointer cleared, input desktop handed back on delete, NULL ... ([fix/rotation-object-leaks](https://github.com/nitroos-org/reactos/commit/5d21d568e6f))
- IME/owned-popup windows linked only into their own desktop ([fix/win32k-desktop-lock-underflow](https://github.com/nitroos-org/reactos/commit/245fad78ab1))
- Win32k finds a thread's dirty windows on its own desktop, not the input desktop (windows stopped repainting after a desktop switch) ([fix/ghost-pixels-after-kill](https://github.com/nitroos-org/reactos/commit/806550a1824))
- User32 calls a hook proc in an already-mapped module without resolving it by path (kbswitch's global keyboard hook probed the file system on every key and queued behind disk writers ... ([fix/input-lag-disk-write](https://github.com/nitroos-org/reactos/commit/5f222f739a2))
- Win+Left/Right/Up/Down and Win+Shift+Up tile every top-level window (the hotkey is consumed and the snap runs in the window's thread) ([feat/win-arrow-snap-global](https://github.com/nitroos-org/reactos/commit/6dc9086aef0))
- Original CC0 caption-button glyph font substituted for Segoe MDL2 Assets / Segoe Fluent Icons (Firefox titlebar buttons) ([fix/firefox-caption-buttons](https://github.com/nitroos-org/reactos/commit/a225c02f271))
- EndTask no longer blocks on a hung window (not-responding dialog after 5 s), taskmgr End Task off the UI thread, SendMessageTimeout deadline covers the whole call, featmgr keeps its busy ... ([fix/hung-window-senders](https://github.com/nitroos-org/reactos/commit/df1eb405d5e))
- IntHideDesktop takes no reference to the desktop window (switched desktops leaked their window and USER handle ([fix/desktop-close-window-leak](https://github.com/nitroos-org/reactos/commit/acb8bc63ad4))
- EndTask as Windows 10 (invalid/other-session/non-GUI caller → FALSE/6, unforced waits for the window, forced ends the process under the caller's PROCESS_TERMINATE access) ([fix/endtask-parity](https://github.com/nitroos-org/reactos/commit/b04208876cb))
- GdiPoolAllocate gives the slot back when committing its pages fails (slots leaked under commit pressure, later DCs/brushes/regions got no user attribute ([fix/gdi-pool-dcattr](https://github.com/nitroos-org/reactos/commit/fb14b7662b5))
- Gdi32 tolerates a DC without a DC_ATTR in CreateCompatibleBitmap, CancelDC, Get/SetBrushOrgEx, GetColorSpace (kbswitch tray icon crash) ([fix/kbswitch-gdi-crash](https://github.com/nitroos-org/reactos/commit/d0344042ce1))
- Reuse the EDIT class CallProc instead of adding one per EDIT/COMBOBOX window (one USER object leaked per window) ([fix/edit-child-user-object-leak](https://github.com/nitroos-org/reactos/commit/a2358e5ae0b))
- CALLWNDPROC(RET) CallNextHookEx calls the next hook (it re-ran the current one), WH_DEBUG along CallNextHookEx chains, HCBT_MOVESIZE message order, keyboard size edges/step, injected mouse ... ([fix/win32k-hook-parity-leftovers](https://github.com/nitroos-org/reactos/commit/e9be035d03d))
- HCBT_MOVESIZE sets/cancels the final rect, keyboard move/size, HCBT_ACTIVATE hWndActive, WH_FOREGROUNDIDLE before waits, MSLL supplied time, WH_DEBUG ([fix/win32k-hook-parity](https://github.com/nitroos-org/reactos/commit/b4a049e2232))
- Free the desktop heap and desktop windows on delete, drop leaked window references, no desktop handle leak per SwitchDesktop ([fix/win32k-desktop-heap-leak](https://github.com/nitroos-org/reactos/commit/73a28daeca5))
- 19 user32 exports Windows 10 has (physical-coordinate and DPI helpers, dialog DPI behaviour, GetIconInfoEx, CreateDesktopEx, ShutdownBlockReason*, pointer device queries) ... ([fix/user32-missing-exports](https://github.com/nitroos-org/reactos/commit/0c4e80abd31))
- Gdi32 exports the 40 Uniscribe Script* functions as forwarders to usp10, as Windows 10 does — mingw-w64 binaries that link Script* from GDI32 load ([fix/gdi32-uniscribe-forwarders](https://github.com/nitroos-org/reactos/commit/652bf53db71))
- Wined3d reports the Microsoft Basic Render Driver (1414:008c) for a software GL renderer (llvmpipe/softpipe/swrast), as Windows without a display driver — Chromium/Electron apps choose ... ([fix/electron-generic-swcomp](https://github.com/nitroos-org/reactos/commit/253f20c2b1a))
- GetSystemMetrics SM_MOUSEPRESENT/SM_CMOUSEBUTTONS/SM_MOUSEWHEELPRESENT keep the attached mouse across metrics re-initialisation ([fix/win32k-sm-mousepresent](https://github.com/nitroos-org/reactos/commit/9a686799302))

</details>

<details><summary>Console/csrss (24 fixes)</summary>

- Console-linked programs that own windows get WM_QUERYENDSESSION/WM_ENDSESSION from usersrv at shutdown (consrv no longer kills them first), logoff sends ENDSESSION_LOGOFF ([fix/smalls14](https://github.com/nitroos-org/reactos/commit/83c830669f6))
- The console filters pasted text as Windows 10 does with FilterOnPaste (tabs removed, curly quotes, dashes and non-breaking spaces made plain) ([fix/pastefilter](https://github.com/nitroos-org/reactos/commit/063b98c8aeb))
- The console copies with Ctrl+C when text is selected (otherwise Ctrl+C still breaks), pastes with Ctrl+V, selects all with Ctrl+A and selects with Shift+arrows, as Windows 10 does while the ... ([fix/conkeys](https://github.com/nitroos-org/reactos/commit/fdbde95bd53))
- The console selects with the mouse out of the box (QuickEdit on by default, HKCU\Console defaults as Windows 10) ([fix/quickedit](https://github.com/nitroos-org/reactos/commit/fd9b9f835f0))
- The pseudoconsole host hands the terminal the rows a client printed before the first paint after a start or resize (they were in the server's ring but dropped) ([fix/conpty-early-scrollback](https://github.com/nitroos-org/reactos/commit/a00d3ee13c0))
- Wide characters take two cells in every code page (as Windows 10) ([fix/conpty-wide-char](https://github.com/nitroos-org/reactos/commit/2615e0834f3))
- 256-color and 24-bit colors through the pseudoconsole (CONPTY-colors-quantized-to-16) ([fix/conpty-extended-colors](https://github.com/nitroos-org/reactos/commit/05fe5bf57a5))
- The console server keeps rows that scroll off a buffer for the ConPTY host, which feeds them to the terminal's own scrollback in order at any output speed ([fix/conpty-scrollback](https://github.com/nitroos-org/reactos/commit/f78bf8897f6))
- ConPTY host paints the active screen buffer (nano), sends surrogate pairs as one UTF-8 character, Ctrl+letter keys carry the control character, non-BMP input as two key events ([fix/conpty-surrogate-active-buffer](https://github.com/nitroos-org/reactos/commit/b2776180fd1))
- Featmgr sets VS Code windowsUseConptyDll=false for Scoop vscode installs (TODO CONSOLE-condrv-device) ([fix/scoop-vscode-conpty-default](https://github.com/nitroos-org/reactos/commit/8dc14f3a16a))
- CreatePseudoConsole ignores flags it does not use (as Windows), conhost waits for a terminal that connects its pipe late (node-pty / VS Code terminal) ([fix/vscode-conpty-launch](https://github.com/nitroos-org/reactos/commit/ade562701a0))
- Default console 120x30 on a 120x9001 buffer as on Windows 10 (initial window cut to the largest the display allows), perfdata reads ready threads through the NDK structs ([fix/pagefile-info-console-defaults](https://github.com/nitroos-org/reactos/commit/0553e38946f))
- ENABLE_VIRTUAL_TERMINAL_INPUT — keys enter the input buffer as Windows 10 VT sequences (DECCKM, modifiers, F-keys, Alt prefix), ConPTY passes terminal input through unchanged ([feat/console-vt-input](https://github.com/nitroos-org/reactos/commit/5a5bc97669c))
- A console without a visible window is not limited to the monitor-derived window size, and the headless conhost reads the screen in bands (ConPTY terminals beyond ~100x34 were blank) ([fix/conpty-large-window](https://github.com/nitroos-org/reactos/commit/b9bd829399f))
- Consrv binds a pseudoconsole host to the process that created it with a never-recycled creation serial instead of the recyclable parent process ID ([fix/conpty-attach-binding](https://github.com/nitroos-org/reactos/commit/795a5caded6))
- Pseudoconsole parent-side pipe ends not inherited (close 3 s → ~16 ms), Windows WORD signal frames (sshd resize works), Ctrl+C raises CTRL_C_EVENT, forged-host apitest ([fix/conpty-followups](https://github.com/nitroos-org/reactos/commit/da725243740))
- Pseudoconsole support (CreatePseudoConsole/ResizePseudoConsole/ClosePseudoConsole) with a headless conhost ([fix/conpty](https://github.com/nitroos-org/reactos/commit/bb7d46960c3))
- Perfdata System\Processor Queue Length counter (btop4win died on PDH_CSTATUS_NO_COUNTER via an uncaught C++ exception) ([fix/btop-console](https://github.com/nitroos-org/reactos/commit/e323c6a2ed3))
- End console processes after CTRL_CLOSE (handled or 5 s timeout, STATUS_CONTROL_C_EXIT), Alt+F4 closes a console window ([fix/console-close-and-altf4](https://github.com/nitroos-org/reactos/commit/86b12841a83))
- A new console process keeps its parent's console alive until it connects — 'start /b program' at the end of a batch file no longer kills the program ([fix/console-start-b-orphan](https://github.com/nitroos-org/reactos/commit/c134148ecd5))
- A "cmd /C" child no longer repaints the console (colours already on screen survive) ([fix/cmd-keep-console-colors](https://github.com/nitroos-org/reactos/commit/0902724adff))
- HKEY_PERFORMANCE_DATA reports no subkeys or class, so Registry:: listing and registry tab completion work in PowerShell 7 ([fix/ps7-pester-console-host](https://github.com/nitroos-org/reactos/commit/be307e81e08))
- Console screen buffers interpret virtual terminal sequences (SGR colours, cursor movement, erase, scroll region, alternate screen, title) ([fix/consrv-vt-processing](https://github.com/nitroos-org/reactos/commit/8f4f0c77e2d))
- FindNLSStringEx zero-length source/value semantics as Windows 10 (ConsoleCtrlEventRace: no hang on main) ([fix/consolectrl-race-findnls](https://github.com/nitroos-org/reactos/commit/c86a7fb07f8))

</details>

<details><summary>WoW64 (52 fixes)</summary>

- Legide leaves the legacy IDE channels a compatibility-mode PCI IDE controller serves (since 14ce32b653f it claimed IRQ 14/15 first, pciide could not connect and the bootcd live setup ran on ... ([fix/relfix](https://github.com/nitroos-org/reactos/commit/de36d8488b3))
- WoW64 syscall overhead ~245 -> ~92 ns: plain services skip FXSAVE (APC dispatch and Get/SetThreadContext take the live x87/SSE state), plain stores instead of locked exchanges, far-jump ... ([fix/wowsc](https://github.com/nitroos-org/reactos/commit/c49d25b2402))
- Register the remaining SysWOW64 COM servers (DirectDraw/DirectSound/DirectInput/UI Automation/MSHTML/HTML Help/ADSI) in the 32-bit view ([fix/wow64-com-registration](https://github.com/nitroos-org/reactos/commit/efe69c3e44b))
- IsWow64GuestMachineSupported ([fix/kernel32-wow64-parity](https://github.com/nitroos-org/reactos/commit/8a7536584d6))
- Windows.UI.ViewManagement.UISettings for 32-bit processes (SysWOW64 windows.ui.dll + Wow6432Node activation) ([fix/winrt-uisettings-wow64](https://github.com/nitroos-org/reactos/commit/1bd46aab8c2))
- WoW64 SystemExtendedHandleInformation in the 32-bit layout (32-bit Restart Manager sees file-holding processes) ([fix/wow64-handleinfo](https://github.com/nitroos-org/reactos/commit/236fa8e1761))
- A WoW64 process keeps the logical System32 DllPath (modules report System32 as on Windows), winscard answers like Windows with the Smart Card service stopped ([fix/eid-cardapi-crash](https://github.com/nitroos-org/reactos/commit/7ee789bc5e0))
- A new WoW64 thread starts with reset debug and FP state, 64-bit user EFLAGS sanitized as Windows reads them back ([fix/thread-initial-context](https://github.com/nitroos-org/reactos/commit/f712ac09480))
- WoW64 start-context entry computed from kernel-owned section data only (relocation-safe), discriminating edited-PEB and relocated-image tests, guest stack commit clamp ([fix/wow64-context-followups](https://github.com/nitroos-org/reactos/commit/42edb91b791))
- WoW64 GetThreadContext in 64-bit code and before the guest runs, as on Windows (no retry outside the transition code, kernel-staged main-thread start context at ntdll32!RtlUserThreadStart ... ([fix/wow64-context-x64-mode](https://github.com/nitroos-org/reactos/commit/38714078968))
- WoW64 CreateProcess carries a 32-bit process's pseudoconsole (native-width copy of the HPCON) instead of failing with ERROR_NOT_SUPPORTED ([fix/conpty-wow64](https://github.com/nitroos-org/reactos/commit/a6ea5b63d38))
- WoW64 guest EFlags drop NT/IOPL (IRETQ with NT faulted forever), running guest flags as Windows ([fix/wow64-ntcreatethread-hang](https://github.com/nitroos-org/reactos/commit/4b8105e6ee7))
- User-mode debug API for 32-bit debuggers under WoW64 (wait-event conversion, shared debug object, 32-bit module events, Dbgk PE32 start address) ([fix/wow64-debug-api](https://github.com/nitroos-org/reactos/commit/3d14d4ec07a))
- TEB.WowTebOffset (+0x2000 / -0x2000) for WOW64 threads ([fix/wow64-teb-offset](https://github.com/nitroos-org/reactos/commit/cebaa726713))
- NtSetSystemInformation for the time zone and time adjustment classes under WoW64 ([fix/wow64-set-timezone](https://github.com/nitroos-org/reactos/commit/faf95a0a396))
- Gditools reads the GDI table via the 64-bit PEB under WoW64 ([fix/wow64-gdi32-dcattr](https://github.com/nitroos-org/reactos/commit/6fb304bae58))
- SCSI/ATA pass-through for 32-bit callers (private event/IOSB so the storage drivers see a 32-bit request and parse the 32-bit layout, copied-and-validated header) ([fix/wow64-scsi-ata-passthrough](https://github.com/nitroos-org/reactos/commit/99fa2ac0a4a))
- 336 pointer-free I/O and file system control codes pass unchanged for 32-bit callers, 3 FSCTLs translated (handle widening) ([fix/wow64-ioctl-allowlist](https://github.com/nitroos-org/reactos/commit/d9a9e3ca0fc))
- Translate EndTask, SoundSentry and seven console window CSR requests for 32-bit processes ([fix/wow64-csr-unsupported-apis](https://github.com/nitroos-org/reactos/commit/c0f55a27a9d))
- Ship drwtsn32 in SysWOW64 (Windows reports 32-bit crashes with SysWOW64\WerFault), classic fallback box honours DontShowUI and invisible window stations ([fix/wow64-crash-reporter](https://github.com/nitroos-org/reactos/commit/fb099bab9dd))
- Forward the UserpExitWindowsEx CSR request for 32-bit processes (ExitWindowsEx failed with error 50), reboot/power-off count as shutdown for the console event ([fix/wow64-exitwindowsex](https://github.com/nitroos-org/reactos/commit/a85e8779545))
- CTRL_SHUTDOWN_EVENT at shutdown and services kept when they handle it ([fix/console-logoff-and-wow64-ctrl](https://github.com/nitroos-org/reactos/commit/bf4e0a017d8))
- A failing extra SysWOW64 COM registration is logged, not a setup failure ([fix/syssetup-wow64-extras-nonfatal](https://github.com/nitroos-org/reactos/commit/aceacc74ca4))
- Ship 146 more i386 DLLs and tools in SysWOW64 (all in Windows 10 SysWOW64), register 36 more COM servers in the 32-bit view ([fix/syswow64-missing-dlls](https://github.com/nitroos-org/reactos/commit/cb79ad8808b))
- Harden Wow64WinCallNextHook (mouseData read guarded, zeroed record, cached hook id), HookFamilies chained-hook coverage ([fix/wow64-thread-hooks-followups](https://github.com/nitroos-org/reactos/commit/5f88c11be4a))
- 32-bit processes can set every thread hook family (CBT, MSGFILTER, KEYBOARD, MOUSE, LL, SHELL, FOREGROUNDIDLE) ([fix/wow64-thread-hooks](https://github.com/nitroos-org/reactos/commit/dd765e9f21a))
- Thunk NtGetCurrentProcessorNumber(Ex) for 32-bit processes ([fix/wow64-processor-number](https://github.com/nitroos-org/reactos/commit/0c764d706d6))
- Msi loads apphelp from the process's own system directory (no delay-load through a redirection-disabled System32) and keeps redirection off for every package in a WoW64 client, as Windows ... ([fix/wow64-apphelp-checkpackage](https://github.com/nitroos-org/reactos/commit/f117b9b070e))
- System16Folder is unset on 64-bit systems as on Windows ([fix/msi-wow64-folders](https://github.com/nitroos-org/reactos/commit/6920a4e8b88))
- IsWow64Process2, CalculatePopupWindowPosition, GetAppContainerNamedObjectPath, CompareObjectHandles (NtCompareObjects), CM_Get_DevNode_PropertyW, CancelSynchronousIo ... ([fix/app-import-exports-p1](https://github.com/nitroos-org/reactos/commit/f2586a2343f))
- WoW64 thunks for async NtFlushBuffersFile, pipe impersonation/connection-attribute FSCTLs, DefineDosDevice CSR message, NtFlushVirtualMemory, NtQuery/SetEaFile and mount-manager/storage ... ([fix/wow64-pipe-file-gaps](https://github.com/nitroos-org/reactos/commit/2fca6742e04))
- Wined3d moves contexts off a swapchain being destroyed (Direct2D DC render targets drew nothing after an HWND target was released) ([fix/d2d1-dcrt-wow64](https://github.com/nitroos-org/reactos/commit/2189df99b1f))
- WoW64 converts the file information classes whose 32-bit layout differs (rename/link/completion/tracking and friends, guest fields read once) and passes the rest through ([fix/wow64-file-info-classes](https://github.com/nitroos-org/reactos/commit/985cad4cc27))
- Dxgi_apitest EnumWarpAdapter no longer skips DXGI_ERROR_UNSUPPORTED under WoW64 and checks D3D11 device creation on adapter 0 ([fix/wow64-dxgi-32bit](https://github.com/nitroos-org/reactos/commit/3f7074a0ad0))
- WoW64 passes NtQuerySystemInformation(SystemProcessorPerformanceInformation) through ([fix/perfdata-wow64-cpu](https://github.com/nitroos-org/reactos/commit/83240c4a358))
- 32-bit OpenGL under WoW64 — Mesa3D registered in the Wow6432Node view (as Windows registers 32-bit ICDs) and i386 llvmpipe in SysWOW64 (staged from the pinned artifact, softpipe fallback) ... ([fix/wow64-32bit-mesa-gl](https://github.com/nitroos-org/reactos/commit/220b15cdd06))
- WoW64 thunks for NtCancelIoFileEx, NtNotifyChangeDirectoryFile and FileIoCompletionNotificationInformation — 32-bit CancelIoEx, ReadDirectoryChangesW, SetFileCompletionNotificationModes ([fix/wow64-io-thunks](https://github.com/nitroos-org/reactos/commit/2ac8531f317))
- WoW64 thunks the 32-bit MSV1_0_S4U_LOGON submit buffer (pointers or offsets, captured once) and the LM20 logon profile reply — 32-bit S4U logons ([fix/wow64-lsa-s4u-thunk](https://github.com/nitroos-org/reactos/commit/2fd1c627cfd))
- NtContinue and RtlRestoreContext restore only the register groups a partial CONTEXT names, return to the caller without CONTEXT_CONTROL and return STATUS_SUCCESS without CONTEXT_INTEGER, as ... ([fix/ntcontinue-partial-context](https://github.com/nitroos-org/reactos/commit/3ec74532c43))
- WoW64 NT service thunks capture the guest argument block once (per-service counts), Wow64RaiseException reads NumberParameters once, CSR/BASESRV/LSA port-name capture-once ([fix/wow64-thunk-single-fetch](https://github.com/nitroos-org/reactos/commit/433c9248035))
- Amd64 CONTEXT_XSTATE (AVX/YMM) through Get/SetThreadContext, NtContinue, NtRaiseException, user exception dispatch, RtlRestoreContext and WoW64 guest contexts ([fix/kernel-context-xstate](https://github.com/nitroos-org/reactos/commit/4b4a5b5b323))
- WoW64 converts AFD_GET_CONTEXT by ioctl code only, so other AFD requests with a 140-byte output buffer are no longer mistaken for it ([fix/wow64-afd-getcontext](https://github.com/nitroos-org/reactos/commit/f67afb6396c))
- Ship and register the 32-bit WMI client (wbemprox, wbemdisp, wmiutils) and Windows Script Host (cscript, wscript, vbscript, jscript, scrrun, wshom) in SysWOW64 — 32-bit WMI clients and ... ([fix/wow64-wbemlocator](https://github.com/nitroos-org/reactos/commit/754ae60adaf))
- A relative registry open without a view flag keeps the view of its parent handle (kernel remembers it per key handle ([fix/wow64-registry-relative-view](https://github.com/nitroos-org/reactos/commit/ff86918c3aa))
- 32-bit callers under WoW64 get service enumerations, QueryServiceConfig2 and QueryServiceLockStatus in the 32-bit layout ([fix/advapi32-wow64-scm-structs](https://github.com/nitroos-org/reactos/commit/4f003d377f1))
- 32-bit console programs run their own Ctrl+C/Break/close handlers under WoW64 instead of being terminated ([fix/wow64-console-ctrl-handler](https://github.com/nitroos-org/reactos/commit/7f63ba8ad6a))
- WoW64 translates every console CSR request (input, cursor, attributes, fill/read/write output, scroll, title, aliases, history, AllocConsole), so 32-bit console and TUI programs work ([fix/wow64-console-csr](https://github.com/nitroos-org/reactos/commit/4121d72a9dc))
- WTHelperGetFileHash (wintrust) and ResolveDelayLoadedAPI (ntdll/kernel32) — 32-bit PowerShell no longer hangs on an Entry Point Not Found box when loading the Security module ([fix/wow64-get-acl-hang](https://github.com/nitroos-org/reactos/commit/7585c3c383f))
- WoW64 stores NULL in the 32-bit handle output of a failed open/create/duplicate (as Windows' WoW64 does), so 32-bit code can't close a stale live handle ([fix/wow64-null-handle-on-fail](https://github.com/nitroos-org/reactos/commit/0b87823cba6))
- 16 more 32-bit DLLs in SysWOW64 that .NET assemblies P/Invoke (httpapi, authz, netutils, activeds, odbc32, ...) ([fix/syswow64-dotnet-pinvoke](https://github.com/nitroos-org/reactos/commit/b254e94da23))
- 32-bit PowerShell 7 under WoW64 (SysWOW64 mscoree, sspicli, wevtapi ([fix/wow64-pwsh-x86](https://github.com/nitroos-org/reactos/commit/8f05466db03))
- SysWOW64 uiautomationcore, d2d1 + deps ([fix/syswow64-uia-d2d1](https://github.com/nitroos-org/reactos/commit/8150208fe9f))

</details>

<details><summary>Networking (48 fixes)</summary>

- Security hardening (group G7): fixes in this area, described generically ([sec/g7-net](https://github.com/nitroos-org/reactos/commit/d7fedf4cfbe))
- Firewall filter follow-ups - per-port address file index (inbound owner lookup ~7x cheaper on closed ports), address files pin their creator process (no PID-reuse attribution), interface ... ([fix/fwfu](https://github.com/nitroos-org/reactos/commit/a7e564482ec))
- WSASendMsg extension pointer with UDP_SEND_MSG_SIZE segmentation and IP_ECN, IP/UDP socket options as Windows answers them ([fix/wsamsg](https://github.com/nitroos-org/reactos/commit/69ed5bed245))
- Firewall block prompt (fwalert) when a blocked user program starts listening ([fix/fwprompt](https://github.com/nitroos-org/reactos/commit/8bded0ab56a))
- Wf.msc opens NitroOS Firewall with Advanced Security (wfadv.exe, standalone) ([fix/wfmsc](https://github.com/nitroos-org/reactos/commit/9e5163a8926))
- NitroOS firewall enforces by default ([fix/fwdefault](https://github.com/nitroos-org/reactos/commit/af7e08af230))
- Firewall.cpl, the NitroOS Firewall control panel (status per profile, turn on/off and block all incoming, notification setting, allowed apps with Private/Public, restore defaults, Advanced ... ([fix/fwcpl](https://github.com/nitroos-org/reactos/commit/b6e65aa4474))
- AFD keeps the send-window bytes of a cancelled or immediate send as ghosts in window order, so each queued send completes when its own bytes are sent (they were counted against the next ... ([fix/afdsend](https://github.com/nitroos-org/reactos/commit/ebbb565b481))
- Set-NetIPInterface sets the interface metric (persistent ([fix/ps7net](https://github.com/nitroos-org/reactos/commit/be37d235fe8))
- NitroOS firewall (enforcement still off by default): local traffic is recognised by the frames our own send path loops back, not by the source MAC alone (a spoofed frame with our MAC and IP ... ([fix/fwnext](https://github.com/nitroos-org/reactos/commit/6b9488cd275))
- WM_WINDOWPOSCHANGED gives a child window its position relative to its parent, as Windows does (it was screen coordinates) ([fix/netui-msg](https://github.com/nitroos-org/reactos/commit/ba707483b33))
- NitroOS firewall filter fixes before default-on (enforcement stays off by default): traffic from our LAN address to itself passes, a registry read failure keeps the previous state instead ... ([fix/fwprep](https://github.com/nitroos-org/reactos/commit/92ed4cac14b))
- The TCP receive window closes when the owner does not read, as on Windows (unread data stays bounded instead of growing nonpaged pool without limit), autotunes from 2 MB to 32 MB for an ... ([fix/tcp-receive-window](https://github.com/nitroos-org/reactos/commit/0cd164c5788))
- Revert "Merge fix/tcp-receive-window" (4de549f4a4c): i386 Debug double fault (unbounded DispTdiReceive/RefillSocketBufferEx recursion) and shutdown(SD_SEND) blocking ([cd06bbc45bd](https://github.com/nitroos-org/reactos/commit/cd06bbc45bd))
- The TCP receive window closes while the application does not read and reopens as it reads (a non-reading receiver buffered without limit) ([fix/tcp-receive-window](https://github.com/nitroos-org/reactos/commit/4de549f4a4c))
- Bind conflicts decided per socket pair as Windows 10 (SO_REUSEADDR/SO_EXCLUSIVEADDRUSE, wildcard vs specific ([fix/winsock-quirks](https://github.com/nitroos-org/reactos/commit/e8699cdefb9))
- Msafd no longer keeps or closes AFD's kernel TDI handle values (every connected socket made failed NtCloses at closesocket) ([fix/msafd-context-handles](https://github.com/nitroos-org/reactos/commit/5616fc4a67b))
- Shutdown(SD_RECEIVE) with unread or late data aborts the connection with an RST and later operations fail with WSAECONNABORTED (oracle) ([fix/afd-sdreceive-reset](https://github.com/nitroos-org/reactos/commit/43716d47dcc))
- Loopback answers for all of 127.0.0.0/8, accepted socket reports the SYN's destination address, getsockname before SO_UPDATE_ACCEPT_CONTEXT is WSAEINVAL (oracle) ([fix/tcp-loopback-accept](https://github.com/nitroos-org/reactos/commit/abdd0c9d25c))
- Concurrent first lookups no longer fail with WSAHOST_NOT_FOUND (shared protocol database open), getaddrinfo answers IPv6 literals without an IPv6 stack, no FD_CONNECT for a connect already ... ([fix/ws2-eid-followups](https://github.com/nitroos-org/reactos/commit/31de1890a1d))
- Connect on a connected/connecting socket returns WSAEISCONN/WSAEALREADY as Windows, WSAAsyncSelect no longer loses FD_READ (FD_CONNECT before FD_WRITE), netprofm NetworkListManager class ... ([fix/eid-socket-timeout](https://github.com/nitroos-org/reactos/commit/019cc8089c7))
- Tcpip inbound firewall filter (\Device\NitroFw, policy from mpssvc), enforcement off by default (NitroFwEnforce=1 opt-in ([feat/firewall-inbound-filter](https://github.com/nitroos-org/reactos/commit/62cff6bc15a))
- An accepted TCP socket reports its concrete local address (getsockname, AcceptEx sockaddrs) instead of the listener's 0.0.0.0 ([fix/afd-accepted-getsockname](https://github.com/nitroos-org/reactos/commit/801dd2735b5))
- Ipconfig output, usage, switches and exit codes as Windows 10 22H2 (header 'NitroOS IP Configuration') ([fix/ipconfig-1to1](https://github.com/nitroos-org/reactos/commit/7cf827f57dc))
- Firewall rules in the Windows registry format, mpssvc service, INetFwPolicy2 backed by the store, netsh advfirewall (Windows output) ([feat/firewall-rule-store](https://github.com/nitroos-org/reactos/commit/e20cab90587))
- OnLinkPrefixLength, DDNS flag, loopback Mtu, link speeds, GetPerAdapterInfo DNS mask ([fix/iphlpapi-parity](https://github.com/nitroos-org/reactos/commit/b97e367391a))
- Netsh interface portproxy (byte-identical to Windows 10 22H2) and the iphlpsvc TCP relay service ([feat/netsh-portproxy](https://github.com/nitroos-org/reactos/commit/a71df70ac68))
- GetPerAdapterInfo answers the loopback and sizes/fields as Windows (.NET GetAllNetworkInterfaces regression from d7c004388c8) ([fix/iphlpapi-peradapterinfo-loopback](https://github.com/nitroos-org/reactos/commit/d1c3393950a))
- GetAdaptersAddresses sets IP_ADAPTER_IPV4_ENABLED as Windows (.NET GetIPv4Properties no longer throws) ([fix/dotnet-getipv4properties](https://github.com/nitroos-org/reactos/commit/d7c004388c8))
- TransmitFile/TransmitPackets extension functions (Python asyncio), WSAStringToAddress returns IPv4 address and port in network order ([fix/msafd-transmitfile](https://github.com/nitroos-org/reactos/commit/058db7f43f9))
- Msafd SIO_ADDRESS_LIST_CHANGE (blocking, non-blocking with FD_ADDRESS_LIST_CHANGE, overlapped) and SIO_ADDRESS_LIST_QUERY as Windows (.NET NetworkChange, KROS) ([fix/sio-address-list-change](https://github.com/nitroos-org/reactos/commit/3d77232b5d9))
- The HTTP Server API (httpapi.dll v1+v2) served by an in-process HTTP/1.1 server with IOCP-compatible completions — System.Net.HttpListener works for .NET Framework 4.8 (32/64-bit) and .NET ... ([feat/httpapi-inprocess-server](https://github.com/nitroos-org/reactos/commit/cd6859f2ab1))
- Schannel SECPKG_ATTR_ENDPOINT_BINDINGS/UNIQUE_BINDINGS (RFC 5929 channel bindings as Windows 10 returns them) — .NET Framework channel-binding callers (KROS ALFA plus login) no longer fail ... ([fix/schannel-dotnet-sslstream](https://github.com/nitroos-org/reactos/commit/870aa5d1caa))
- A standard user can ping (Device\Ip grants Everyone execute, as on Windows) and WMI Win32_Process reports processes the caller cannot open (btop as non-admin) ([fix/nonadmin-btop-ping](https://github.com/nitroos-org/reactos/commit/b4c12091de0))
- Net.exe exit codes and error text per Windows (2 on failure, 1 on syntax), net localgroup lists all groups ([fix/net-exe-exit-codes](https://github.com/nitroos-org/reactos/commit/772a8475451))
- WsProcDelete closes the catalog events (2 Event handles leaked per WSAStartup/WSACleanup cycle ([fix/dnscache-handle-leak](https://github.com/nitroos-org/reactos/commit/a5509fa54fc))
- Clean-room NetAdapter, NetTCPIP and DnsClient modules for PowerShell 7 (Windows type names, property sets, views and errors measured on the oracle) ([fix/ps7-net-modules](https://github.com/nitroos-org/reactos/commit/876a191296d))
- Shutdown(SD_RECEIVE/SD_BOTH) keeps pending receives and later data completes them, new receives fail WSAESHUTDOWN, sends keep working after SD_RECEIVE, repeated shutdown succeeds — as on ... ([fix/afd-shutdown-receive-pending](https://github.com/nitroos-org/reactos/commit/ba699c02ad3))
- Msafd posts the completion-port packet when an event is given (unless its low bit is set), closing a stream socket aborts pending receives with STATUS_CONNECTION_ABORTED ... ([fix/io-native-iocp-gaps](https://github.com/nitroos-org/reactos/commit/b398724c73c))
- Interfaces are numbered from 1 as on Windows (loopback = 1), route table and iphlpapi route/neighbor lookups use the real interface index, route add works ([fix/loopback-ifindex](https://github.com/nitroos-org/reactos/commit/4cc63ec2704))
- [IPHLPAPI] GetAnycastIpAddressTable (empty table, as Windows on a host without anycast addresses) — JDK 21 NetworkInterface/SecureRandom, NetBeans ([fix/iphlpapi-anycast-table](https://github.com/nitroos-org/reactos/commit/36810282be8))
- Overlapped stream sends complete whole also on non-blocking sockets, as on Windows ([fix/afd-whole-send-followups](https://github.com/nitroos-org/reactos/commit/17c6147de02))
- Event and completion-port overlapped WSASend on a stream socket completes with the whole length as on Windows (AFD keeps the request queued and refills the send window) ([fix/afd-whole-overlapped-send](https://github.com/nitroos-org/reactos/commit/2cbe3864c10))
- GetAdaptersAddresses fills FirstGatewayAddress for GAA_FLAG_INCLUDE_GATEWAYS — .NET NetworkInterface gateway addresses work ([fix/iphlpapi-gateway-address](https://github.com/nitroos-org/reactos/commit/b227dd2b6a3))
- Reverse DNS lookups work — dnsapi PTR queries, full PTR/CNAME/NS names over the resolver RPC, type-aware resolver cache, mswsock NSP answers getnameinfo and gethostbyaddr, NI_NOFQDN ([fix/ws2-reverse-lookup](https://github.com/nitroos-org/reactos/commit/349dccc0df8))
- Win32-OpenSSH sshd works with password logons (cmd, scp, sftp, PowerShell remoting over SSH) — LogonUserExExW and network-cleartext logon, services log on with the real password read from ... ([fix/openssh-m1](https://github.com/nitroos-org/reactos/commit/1cf18d72f67))
- ApplyControlToken retry flushes instead of duplicating the alert ([fix/schannel-reland-nits](https://github.com/nitroos-org/reactos/commit/fc16c5440ce))
- Re-land SCH_CREDENTIALS pieces (TLS_PARAMETERS mapping, protocol-mask enforcement, ApplyControlToken, IP-literal SNI, version-refused codes, tests) with the root-cause fix (read_config ... ([fix/schannel-v5-reland](https://github.com/nitroos-org/reactos/commit/7932c258e2f))

</details>

<details><summary>Audio/multimedia (3 fixes)</summary>

- Featmgr add-on "aac" (full AAC: LC, HE-AAC, HE-AAC v2 from unpatched FFmpeg 9.0.2's native decoder, as Fedora's ffmpeg-free ships it) next to the LC-only "aac-lc" ([fix/aacfull](https://github.com/nitroos-org/reactos/commit/91cc3e45f7f))
- Opt-in featmgr add-on "AAC audio decoder (AAC-LC)": a Media Foundation AAC decoder transform built from FFmpeg's aac decoder with SBR/PS/USAC removed (Fedora fdk-aac-free scope), hosted ... ([fix/aacmft](https://github.com/nitroos-org/reactos/commit/a7b869e3ed9))
- Featmgr ships the Firefox policy media.wmf.media-engine.enabled=0 (user-changeable) so mp4/H.264 plays out of the box ([fix/firefox-mp4-defaults](https://github.com/nitroos-org/reactos/commit/09f2ad6ed0c))

</details>

<details><summary>Storage/USB/PnP/drivers (20 fixes)</summary>

- Usbport allocates the adapter channel for one transfer at a time (IoAllocateAdapterChannel keeps its WCB in the FDO: two CPUs flushing at once overwrote each other's context, mapped one ... ([fix/wizhang](https://github.com/nitroos-org/reactos/commit/e0ae2c601d5))
- I386 Debug installs again: DrvInstLock is a mutex (a critical section held across a drvinst run hit Debug's CS timeout), and TOKEN_USER buffers are ULONG-aligned (a misaligned stack buffer ... ([fix/drvlock](https://github.com/nitroos-org/reactos/commit/c6cb2941765))
- A driver image load takes its pages only when enough are usable (waits for the balancer, bounded, then fails with STATUS_INSUFFICIENT_RESOURCES): MiRemoveAnyPage's page 0 was mapped as a ... ([fix/mm7e](https://github.com/nitroos-org/reactos/commit/0511536af8a))
- Usbport pops MapTransferList under MapTransferSpinLock (two CPUs flushing at once mapped one transfer twice and linked it into the endpoint's TransferList twice: endless list walk or ... ([fix/usbspin](https://github.com/nitroos-org/reactos/commit/75d05db6be3))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/regacl-r7d2](https://github.com/nitroos-org/reactos/commit/bc016520bff))
- Msxml3 schema cache parses the serialized schema as UTF-8 whatever its declaration says (regression from the Wine-11.21 sync 87360404d1f: IXMLDOMSchemaCollection::add rejected App-V's ... ([fix/offbis](https://github.com/nitroos-org/reactos/commit/4115bfceb3c))
- Setupapi no longer asks for a reboot after installing the same driver the kernel already started (tablet/hub hot-plug showed 'You need to reboot'), and restarts the device stack after any ... ([fix/pnpreenum](https://github.com/nitroos-org/reactos/commit/09660f6865a))
- The HAL's map buffers for 32-bit scatter/gather PCI bus masters above 4 GB are cached (PCI bus-master DMA is coherent on x86/x64 ([fix/cc-write-stalls](https://github.com/nitroos-org/reactos/commit/fbc0c82b639))
- Atapi recovery initializes its status on the timeout/reset path (a stale value could skip completing the failed request) ([fix/ide-stall-recovery](https://github.com/nitroos-org/reactos/commit/c1bc7fa4d7e))
- A request waiting for map registers when a map buffer grow failed is served by a deferred grow retry (10 ms - 1 s backoff) instead of waiting forever ([fix/storport-sg-timeout-r2](https://github.com/nitroos-org/reactos/commit/dc7015f6c91))
- A thread that faults on a cache view of a file whose FCB resource it already holds (NgRead -> CcCopyRead) no longer deadlocks on itself in MiNotPresentFaultSectionView (the 'I/O stall under ... ([fix/storage-io-stall](https://github.com/nitroos-org/reactos/commit/5a0dc7b20e9))
- Partmgr MOUNTDEV queries reject a buffer smaller than the structure (INVALID_PARAMETER), report the structure size on overflow, no suggested link name (as Windows) ([fix/deviceiocontrol](https://github.com/nitroos-org/reactos/commit/58bc0955c40))
- Security hardening (group G1): fixes in this area, described generically ([sec/g1-pnp-access](https://github.com/nitroos-org/reactos/commit/d187834ddb3))
- NVM Express storport miniport (stornvme), storport timeouts with reset/restart escalation, pass-through and timer fixes, HAL processor vectors skipped in the PnP IRQ conflict check ([halsg/nvme-stack](https://github.com/nitroos-org/reactos/commit/14ce32b653f))
- Main-fixes: HAL scatter/gather list of any length + Mm page-in VDL clamp ([halsg](https://github.com/nitroos-org/reactos/commit/34e9f425108))
- Atapi SATL mode data length per SPC (disk.sys rejected the caching page since T74, so no FLUSH CACHE ever reached the drive) ([fix/storage-flush-cache](https://github.com/nitroos-org/reactos/commit/7c851574758))
- Serial.sys takes the COMx name from the devnode's PortName ([fix/serial-com2-stable-names](https://github.com/nitroos-org/reactos/commit/a1372327f74))
- Clean-room Storage module for PowerShell 7 (Get-Volume, Get-Disk, Get-Partition, Get-PhysicalDisk ([fix/ps7-storage-module](https://github.com/nitroos-org/reactos/commit/8f1c41b0c77))
- The root enumerator answers IRP_MN_QUERY_CAPABILITIES with Windows' root capabilities and completes other unhandled minors instead of asserting ([fix/pnproot-query-capabilities](https://github.com/nitroos-org/reactos/commit/e3547154578))
- Floppy answers the mount manager's name and unique-ID queries without a media check, so an empty drive registers on arrival instead of 30 failing queries with head seeks — amd64 boot 4.3 s ... ([fix/mountmgr-floppy-opens](https://github.com/nitroos-org/reactos/commit/4e0f8436515))

</details>

<details><summary>Shell/explorer/common-controls (20 fixes)</summary>

- Comctl32 imagelist synced to Wine 11.21 (completes the comctl32 Wine-following files: comctl32_pending.cfg retired) ([fix/comctl32c](https://github.com/nitroos-org/reactos/commit/b9d853a3813))
- Comctl32 toolbar and propsheet synced to Wine 11.21 (toolbar built v5 + v6 like the other version-specific controls, ReactOS's ToolbarV6 class retired ([fix/comctl32b](https://github.com/nitroos-org/reactos/commit/42cc44e4e6f))
- Comctl32 controls that follow Wine synced to Wine 11.21 (listview, treeview, header, tab, tooltips, rebar, status, ... and their winetests) ([fix/comctl32-wine11](https://github.com/nitroos-org/reactos/commit/e8b84caaf50))
- A file renamed from cmd or PowerShell is renamed on the desktop and in folder windows (FsRtl kept a stale last-record offset when a directory read completed from buffered changes, so ... ([fix/deskrename](https://github.com/nitroos-org/reactos/commit/a6595c3f2ed))
- CreateProcessWithLogonW/runas starts GUI programs on the caller's desktop with the new logon SID granted there (and removed at exit), returns the process information ([fix/runas-gui-window](https://github.com/nitroos-org/reactos/commit/6bc0960099d))
- The Vista-style file dialog accepts forward slashes in typed paths, typed URLs are left alone in all comdlg32 dialogs ([fix/itemdlg-slashes](https://github.com/nitroos-org/reactos/commit/045efb86cbe))
- No Internet item in the Desktop folder enumeration while it is hidden (Windows 10 does not list it ([fix/file-dialog-polish](https://github.com/nitroos-org/reactos/commit/a7f8ee553c1))
- 139 Windows 10 known folder definitions, registered-folder GetPath/SetPath, redirection caps, shellpath winetest 0 failures ([fix/shell32-knownfolder-parity](https://github.com/nitroos-org/reactos/commit/a1317bb0786))
- CLSID_KnownFolderManager is a registered in-proc class of shell32 (ThreadingModel Both) as Windows ([fix/shell32-knownfoldermanager-coclass](https://github.com/nitroos-org/reactos/commit/d8814ce8619))
- Address bar runs command lines on any parse failure ([fix/explorer-addressbar-badpath](https://github.com/nitroos-org/reactos/commit/c644b4495bc))
- IAttachmentExecute (CLSID_AttachmentServices) in shdocvw, Zone.Identifier as Windows 10 writes it, Open File security warning for high-risk Internet files ([feat/attachment-services](https://github.com/nitroos-org/reactos/commit/e9635d242d2))
- Shell32 IFileOperation (CLSID_FileOperation was unregistered, so every Chrome download failed with FILE_FAILED before the file was moved into place) ([fix/chrome-download-error](https://github.com/nitroos-org/reactos/commit/16726127cae))
- One Control Panel item for the feature manager (appwiz.cpl), optionalfeatures.exe launcher, Programs and Features task link ([fix/cpl-features-single-entry](https://github.com/nitroos-org/reactos/commit/242cc097dc6))
- Runas never prompts ([fix/shell32-runas-nonadmin-no-dialog](https://github.com/nitroos-org/reactos/commit/bb686a4af33))
- FolderWindowResources tolerances and bounded close wait, SetDeskBarSite re-entry and failure-path cleanup, combase endpoint error logs the status ([fix/explorer-leak-nits](https://github.com/nitroos-org/reactos/commit/59ce17fa79d))
- Free the Folders-pane close-button image list and the folder window icons, one COM RPC endpoint per process (a pipe and an event leaked per apartment) ([fix/explorer-handle-leaks](https://github.com/nitroos-org/reactos/commit/20b7b7feff9))
- ShellExecute(Ex) report ERROR_NO_ASSOCIATION/SE_ERR_NOASSOC and ERROR_FILE_NOT_FOUND like Windows (rebased onto the landed runas fix) ([fix/shellexecute-noassoc-codes](https://github.com/nitroos-org/reactos/commit/770b4c1f2eb))
- "runas" from an elevated caller (or with SEE_MASK_FLAG_NO_UI) starts the target with the caller's own token like Windows with UAC off ([fix/shell32-runas-admin-no-prompt](https://github.com/nitroos-org/reactos/commit/7e194e75a4a))
- Explorer.exe hands a file or shortcut on its command line to the running shell, which starts it with SW_SHOWDEFAULT as Windows does ([fix/explorer-lnk-forward-showdefault](https://github.com/nitroos-org/reactos/commit/2361d491a58))
- Explorer.exe runs a file or shortcut given on its command line, shortcuts accept the open verb, expand %VAR% in their arguments and return the process handle — as on Windows ([fix/shell-lnk-launch-args](https://github.com/nitroos-org/reactos/commit/8487a09e95b))

</details>

<details><summary>Setup/boot (9 fixes)</summary>

- The C:\Windows junction object gets the Windows directory's protected DACL (set on the reparse point, never its target) ([fix/windir](https://github.com/nitroos-org/reactos/commit/762c5408e24))
- Setup no longer requests or installs Wine Gecko (i386 asked the old package manager for it ([fix/setupgecko](https://github.com/nitroos-org/reactos/commit/be9f824c7d7))
- Product-name strings say NitroOS (one build-time name, BRAND_PRODUCT_NAME ([fix/brand-main](https://github.com/nitroos-org/reactos/commit/90fc821966c))
- COM asks rpcss for a just-started local server's class every 10-100 ms instead of after a fixed second (Edge Update lost its install lock in that second ([fix/webview2-setup](https://github.com/nitroos-org/reactos/commit/abc3ad9ba14))
- Syssetup writes ProgramFilesDir/CommonFilesDir, the (x86) and the W6432 values expanded in both registry views, as Windows 10 ([fix/programfiles-w6432-registry](https://github.com/nitroos-org/reactos/commit/48498d776d6))
- Setup generates a Windows-style DESKTOP-XXXXXXX computer name when unattended setup gives '*' or no name ([fix/computer-name-default](https://github.com/nitroos-org/reactos/commit/d52943a5e4a))
- Unattended setup fails fast on an in-use dir, GUI message actionable, refuse a target inside another system dir ([fix/setup-install-dir-guard-followups](https://github.com/nitroos-org/reactos/commit/f9768b8f5a6))
- New installs default to \Windows ([fix/setup-default-windows-dir](https://github.com/nitroos-org/reactos/commit/9f5d2c90594))
- Setup makes \Windows a junction to the system directory on NTFS ([fix/setup-c-windows-junction](https://github.com/nitroos-org/reactos/commit/eca0fb52979))

</details>

<details><summary>Services/security/profiles (18 fixes)</summary>

- OnlineIdSystemAuthenticator GetTicketAsync: E_INVALIDARG for the default (zero) ApplicationId and E_POINTER for a NULL request as on Windows ([fix/wordticket](https://github.com/nitroos-org/reactos/commit/bc312a865da))
- Windows.Globalization.Language, NetworkInformation, OnlineIdSystemAuthenticator and OnlineIdServiceTicketRequest activatable (Wine 11.21 + RFC 5646 IsWellFormed, oracle-matched defaults ([fix/winrtword](https://github.com/nitroos-org/reactos/commit/29d1cf70d20))
- Password change with an old password of up to 14 characters verifies the NT hash when no LM hash is stored (every such change failed with 86), NULL domain/user = the caller ([fix/smalls13](https://github.com/nitroos-org/reactos/commit/9223984a965))
- Security hardening (group G8): fixes in this area, described generically ([sec/g8-misc](https://github.com/nitroos-org/reactos/commit/32c3aa5c7bd))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/secacl](https://github.com/nitroos-org/reactos/commit/57c2c276858))
- Seclogon gives a CreateProcessWithLogon child the user's own environment (USERPROFILE was SYSTEM's Default) ([fix/profile](https://github.com/nitroos-org/reactos/commit/f491afb7c27))
- Security hardening (group G5): fixes in this area, described generically ([sec/g5-lsa](https://github.com/nitroos-org/reactos/commit/35e555ff9a9))
- Security hardening (group G6): fixes in this area, described generically ([sec/g6-user](https://github.com/nitroos-org/reactos/commit/99fa4bf6a3c))
- Security hardening (group G4): fixes in this area, described generically ([sec/g4-ldr](https://github.com/nitroos-org/reactos/commit/11eb2ad0d68))
- Lsass private bytes, handles and logon sessions stay flat (rpcrt4 frees [in] array/union stub blocks, LSA/SAM handle and SID leaks, a logon session is deleted with its last token, winlogon ... ([fix/lsass-leaks](https://github.com/nitroos-org/reactos/commit/37caac5633a))
- Security hardening (group G2): fixes in this area, described generically ([sec/g2-links](https://github.com/nitroos-org/reactos/commit/bec31b3dafd))
- Security hardening (group G1): fixes in this area, described generically ([sec/g1-followups](https://github.com/nitroos-org/reactos/commit/abe228515ec))
- PackageManager implements IPackageManager3-9 (completed-with-error deployment operations), combase returns the loader error for an in-process server that fails to load (Office 365 C2R ... ([fix/office-c2r-service](https://github.com/nitroos-org/reactos/commit/6a4ffd71ebc))
- Sppc.dll license client (file-backed store, license install/query/enumerate ([osppc](https://github.com/nitroos-org/reactos/commit/c0993c044a7))
- Shlobj.h switches on byte packing only after shtypes.h/shobjidl.h (as Wine), so shobjidl structs (KNOWNFOLDER_DEFINITION, ...) have the Windows layout everywhere (Office C2R service NULL ... ([fix/office-c2r-service-crash](https://github.com/nitroos-org/reactos/commit/ea96363f5e7))
- LSASRV: LsarLookupNames(2): free the per-name SIDs of the internal lookup result ([8c04390a317](https://github.com/nitroos-org/reactos/commit/8c04390a317))
- SCardSvr/CertPropSvc/ScDeviceEnum service entries and triggers, Calais database, winscard stopped-service answers and card queries as Windows (eID Klient) ([fix/scard-service-parity](https://github.com/nitroos-org/reactos/commit/167007f5dfd))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([fix/atsvc-caller-check](https://github.com/nitroos-org/reactos/commit/3a009cab56e))

</details>

<details><summary>User-mode system DLLs (36 fixes)</summary>

- KERNEL32: Ship the Unicode License v3 notice of the CLDR-generated locale tables on the CD (reactos/3rdParty/Unicode-CLDR-LICENSE.txt) ([87c24e29c3a](https://github.com/nitroos-org/reactos/commit/87c24e29c3a))
- IL-only PE32 widening keeps LOAD_CONFIG and refuses a TLS directory like Windows (STATUS_INVALID_IMAGE_FORMAT) ([fix/smalls11](https://github.com/nitroos-org/reactos/commit/a25a9fb74aa))
- Msvcrt, concrt140, msvcp90 and the msvcp140 codecvt test synced to Wine 11.21 (cxx.h 13-argument RTTI ([fix/msvcrt-wine11](https://github.com/nitroos-org/reactos/commit/285314e79a6))
- The loader gives back the references of resolved forwarders when the exporting DLL unloads (every GetProcAddress/FreeLibrary through a forwarder leaked one), names a missing forwarder ... ([fix/ntdllfu](https://github.com/nitroos-org/reactos/commit/1d1d7d83eb8))
- Performance counters for PS7 Get-Counter and typeperf: LogicalDisk, Thread and Processor Information objects, more PhysicalDisk/Processor counters, wildcard counters, counter arrays ... ([fix/pdhfu](https://github.com/nitroos-org/reactos/commit/eb6580b5f43))
- WMI root\StandardCimv2 with read-only MSFT_NetTCPConnection, MSFT_NetUDPEndpoint, MSFT_NetIPAddress, MSFT_NetIPInterface, MSFT_NetRoute, MSFT_NetAdapter, MSFT_DNSClientServerAddress ... ([feat/wmi-standardcimv2](https://github.com/nitroos-org/reactos/commit/a7ab154ae0f))
- Msafd keeps the bind-time address handle on SO_UPDATE_CONNECT_CONTEXT (it leaked one \Device\Tcp handle per ConnectEx socket ([fix/ps7-handle-leak](https://github.com/nitroos-org/reactos/commit/296866ecaa4))
- CreatePrivateNamespace fails with ERROR_ALREADY_EXISTS on an existing namespace and OpenPrivateNamespace asks for MAXIMUM_ALLOWED (a second .NET Framework process got CLR error 80070005) ([fix/second-clr-process](https://github.com/nitroos-org/reactos/commit/7f6f0e1461b))
- Typeperf.exe on pdh (counters, -sc/-si/-cf/-q/-qx/-o/-f CSV|TSV/-y), output 1:1 with Windows 10 22H2 except the NitroOS banner ([feat/typeperf](https://github.com/nitroos-org/reactos/commit/d61b1ee984c))
- NtOpenDirectoryObject, NtCreateKeyedEvent, NtCreateJobObject and NtCreateThread store NULL in the caller's handle on failure (as Windows, oracle) ([fix/null-handle-native](https://github.com/nitroos-org/reactos/commit/e342a412cea))
- The stubless server frees the top-level block it allocated for [in] bogus struct / conformant varying / bogus array reference parameters (amd64 lsass leak on every lookup) ([fix/rpc-server-inparam-leak](https://github.com/nitroos-org/reactos/commit/38084b53352))
- A loaded module's full path is answered from the loaded list without file access (GetModuleHandle no longer queues behind disk I/O) ([fix/ldr-getdllhandle-loaded-first](https://github.com/nitroos-org/reactos/commit/2affdb601d3))
- An exception in the import walk fails the load and sweeps what it mapped (a retry no longer succeeds half-loaded), hard-error text names the import and the module path ([fix/ldr-nested-walk-exception](https://github.com/nitroos-org/reactos/commit/2f6e84618da))
- A collided unwind during exception dispatch no longer marks the record as unwinding (.NET x64 same-method hardware-fault catch) ([fix/rtl-collided-unwind](https://github.com/nitroos-org/reactos/commit/ede1dba3254))
- A forwarded import that cannot be resolved fails cleanly (no unload sweep inside an import walk — the exporting DLL was freed while its forwarder string was read), exception-safe walk ... ([fix/loader-forwarder-failure-uaf](https://github.com/nitroos-org/reactos/commit/7e7c753c632))
- CreateProcessStdHandles checks the child inherited the parent's event, not a handle that happens to have the same value (x64 flake) ([fix/createprocess-stdhandles-x64](https://github.com/nitroos-org/reactos/commit/cc1635788e7))
- NtFlushBuffersFileEx (Windows parameter checks, WoW64 thunk), ZwQuerySystemInformationEx alias ([fix/ntdll-syscalls-app-ranked](https://github.com/nitroos-org/reactos/commit/48e43bd1918))
- Kernel32 duplicate exports removed and rejected at configure time, RtlWow64GetProcessMachines as Windows, RtlFls test layout ([fix/ntdll-export-followups](https://github.com/nitroos-org/reactos/commit/0f089bfc128))
- Wminet_utils.dll (System.Management's native helper) in the Framework dirs ([fix/wminet-utils](https://github.com/nitroos-org/reactos/commit/e50ed348037))
- ~100 Windows 10 ntdll exports (bounds-checking CRT, bitmap Ex, UTF-8/GUID/Ethernet strings, FLS, misc Rtl) ([fix/ntdll-cheap-exports](https://github.com/nitroos-org/reactos/commit/46f46ee83e5))
- Cfgmgr32 property-key, interface/class property, interface-key and CR-mapping functions, CM_Register_Notification delivery, setupapi property functions, advapi32 ... ([fix/cfgmgr32-advapi32-exports](https://github.com/nitroos-org/reactos/commit/9b080bc67c0))
- Kernelbase forwards 82 Windows kernelbase exports to their kernel32/ntdll implementations (stub targets deliberately not forwarded), 8 implemented exports exposed at 0x601 ([fix/kernelbase-forwarders](https://github.com/nitroos-org/reactos/commit/6f560f1ae61))
- RtlVirtualUnwind's second lookup searches only image function tables (no dynamic-table callbacks), defined outputs on NULL returns, indirect targets validated — review follow-ups of ... ([fix/rtl-unwind-followups](https://github.com/nitroos-org/reactos/commit/20a5b2798b5))
- IOCTL_DISK_PERFORMANCE in partmgr, page-fault counters in SystemPerformanceInformation, Network Interface instances named by adapter description, GetThreadUILanguage — real PhysicalDisk and ... ([fix/pdh-followups-counters](https://github.com/nitroos-org/reactos/commit/d11b13ddcf5))
- I386 RtlCaptureContext sets ContextFlags to CONTEXT_FULL (0x10007) as Windows does ([fix/rtl-i386-capturecontext-flags](https://github.com/nitroos-org/reactos/commit/6e6c11832d3))
- HKEY_PERFORMANCE_DATA/TEXT/NLSTEXT in advapi32 (PERF_DATA_BLOCK for the built-in counter sets, Counter/Help tables), PdhFormatFromRawValue, counter sets shared in sdk/lib/perfdata — .NET ... ([fix/hkey-performance-data](https://github.com/nitroos-org/reactos/commit/57ae191b59a))
- Pdh counter sets (Memory, Processor, System, PhysicalDisk, Network Interface, Process), enumeration, wildcard expansion and path parsing, real-time data source binding, Perflib\009 name ... ([fix/pdh-get-counter](https://github.com/nitroos-org/reactos/commit/c7417f35e06))
- ASSOCIATORS OF / REFERENCES OF with all WQL keywords, 11 association classes (disk links joined on real indices, schema pruning before filling), mi.dll ... ([fix/ps7-wmi-associations](https://github.com/nitroos-org/reactos/commit/92a1fe61992))
- Process snapshot functions (PssCaptureSnapshot/QuerySnapshot/WalkSnapshot/…, VA clone unsupported) and the WoW64 SystemHandleInformation thunk — LibreOffice Python macros run ([fix/kernel32-pss-snapshot](https://github.com/nitroos-org/reactos/commit/763e1c2fd68))
- WMI serves root\Interop and the CIM class hierarchy (abstract base classes, superclass chain, class enumeration, method metadata, Win32_Environment), mi.dll class enumeration and Windows ... ([fix/ps7-pester-wmi-cim](https://github.com/nitroos-org/reactos/commit/f449255eb9a))
- Amd64 RtlLookupFunctionEntry/RtlVirtualUnwind follow indirect RUNTIME_FUNCTION entries (cold-code fragments), so 64-bit Microsoft .NET Framework (clr.dll) no longer fast-fails in exception ... ([fix/rtl-unwind-indirect](https://github.com/nitroos-org/reactos/commit/c122524d0fa))
- LsaLookupSids/Names/Names2 return single-block results and free the RPC pieces (no leak) ([fix/lsa-lookup-leak](https://github.com/nitroos-org/reactos/commit/69d9127f807))
- Wbemprox stale-view bounds for __RELPATH/__PATH, mi.dll stale-application-copy safety, worker module pin, ConnectServer outside the lock ([fix/wmi-review2-nits](https://github.com/nitroos-org/reactos/commit/9dc938700b4))
- No hard-error popup for runtime LoadLibrary missing imports ([fix/ldr-no-runtime-harderror](https://github.com/nitroos-org/reactos/commit/2ec8baaa4ae))
- ProcessCommandLineInformation (class 60) + WMI CommandLine ([fix/ps-commandline-info](https://github.com/nitroos-org/reactos/commit/b7de10b7ba5))
- Mi.dll MI client over WMI + wbemprox Win10 classes (Get-CimInstance, Get-ComputerInfo) ([feat/mi-dll-wmi-m1](https://github.com/nitroos-org/reactos/commit/e1ce32a99d5))

</details>

<details><summary>Browser/COM/Wine imports (66 fixes)</summary>

- WINESYNC: Remove a committed Python bytecode cache and ignore __pycache__ ([e2eebbf35f8](https://github.com/nitroos-org/reactos/commit/e2eebbf35f8))
- Msxml3 XPath parses prefixed function calls (the Wine-11.21 engine split ms:string-compare( at the colon) and implements ms:string-compare ([fix/wordapv](https://github.com/nitroos-org/reactos/commit/745688427b2))
- Mapi32, d3d10, d3d10_1, ddrawex, dplayx, dpnet synced to Wine 11.21 (DirectPlay8Create returns real objects) ([fix/winebulk4](https://github.com/nitroos-org/reactos/commit/faaf9611b12))
- WINESYNC: 55 class-(a) modules recorded at Wine-11.21 ([f0e839f9dd9](https://github.com/nitroos-org/reactos/commit/f0e839f9dd9))
- Urlmon and ieframe synced to Wine 11.21 ([fix/urlmon-wine11](https://github.com/nitroos-org/reactos/commit/31d81ea72af))
- Cscript CreateObject works for objects with IObjectWithSite (vbscript site without a host IServiceProvider, Shell.Application keeps its site) ([fix/smalls8](https://github.com/nitroos-org/reactos/commit/dcb0e91af86))
- Mshtml, jscript and the mshtml headers synced to Wine 11.21 (Gecko 2.47.4 kept ([fix/mshtml-wine11](https://github.com/nitroos-org/reactos/commit/ec00f4d925a))
- Msxml3 and msxml4 synced to Wine 11.21 (Wine 11 DOM layer ([fix/msxml3-wine11](https://github.com/nitroos-org/reactos/commit/88f8c7ad971))
- Mshtml extern abort task was freed twice (destructor + task runner) on every download hand-off: heap corruption in Release, heap assertion in Debug ([fix/mhheap](https://github.com/nitroos-org/reactos/commit/93aabe6486c))
- Mshtml synced to Wine 10.0 (upstream PR 9550), Gecko 2.47.4 pins (official WineHQ sha256), detach_inner_window document list fix, SysWOW64 mshtml.tlb, sync XHR works in pages ([fix/mshtml-wine10](https://github.com/nitroos-org/reactos/commit/fdd9acf876e))
- Wine 11.21 header syncs (oleauto CHAR types + oleaut32 vartype, wine/test.h wait_child_process both forms, dbgeng.h + dbgeng, IEnumObjects + actxprxy, wmcodecdsp/mediaobj + mf transform ... ([fix/wineheaders](https://github.com/nitroos-org/reactos/commit/369a8f6f8bd))
- Wine 11.21 sync batch 2 (18 class-A modules) ([fix/winebulk2](https://github.com/nitroos-org/reactos/commit/ccab198426a))
- VBScript FormatDateTime(vbShortTime) 24-hour hh:mm like Windows ([fix/smalls4](https://github.com/nitroos-org/reactos/commit/cc12420d86e))
- Hnetcfg registers the NetFwPublicTypeLib typelib (late-bound HNetCfg.FwPolicy2 works) ([fix/smalls3](https://github.com/nitroos-org/reactos/commit/ac30c701b82))
- Wine 11.21 sync batch 1 (16 class-A modules) ([fix/winebulk1](https://github.com/nitroos-org/reactos/commit/36a4e065843))
- A documented winesync tool against upstream Wine (winewatch.py scan/merge/check, configs for every Wine-derived module, README) ([fix/winesync](https://github.com/nitroos-org/reactos/commit/55b006f96e3))
- Wine Gecko 2.40 (the mshtml engine) can be installed on demand from featmgr (32-bit into SysWOW64 and 64-bit on amd64, same sources and pins as appwiz's add-on prompt, compatibility only ([fix/gecko-featmgr](https://github.com/nitroos-org/reactos/commit/d6dc419bfcf))
- Wintypes RoIsApiContractPresent/RoIsApiContractMajorVersionPresent (Windows 10 22H2 contract table) and combase CoRegisterActivationFilter (Office WINWORD crashed on these stubs ([fix/office-winword](https://github.com/nitroos-org/reactos/commit/4d8647e2436))
- A glass popup that grows after it is shown keeps its backdrop for the part it had and reads only the newly exposed part (Firefox context menu showed a black strip) ([fix/firefox-context-menu](https://github.com/nitroos-org/reactos/commit/bd56d3d453f))
- Msi custom-action API parity (feature cost tree, component cost strings, view errors reported once, deferred actions see only CustomActionData/ProductCode/UserSID) ([fix/msi-winetests](https://github.com/nitroos-org/reactos/commit/c5bad7d15c6))
- The Win32k lockdown mitigation is kept per process, offered in the options mask and applied from the CreateProcess attribute (Firefox's OpenH264 plugin process was set up as unlocked and ... ([fix/firefox-gmp-window](https://github.com/nitroos-org/reactos/commit/6a5c8c62f1e))
- Advapi32 Perf provider, esent and wininet exports msedge.dll delay-loads ([fix/webview2-exports](https://github.com/nitroos-org/reactos/commit/70f555aaff6))
- Iexplore.exe opens the default browser with the URL (Windows 11 model ([fix/iexplore-default-browser](https://github.com/nitroos-org/reactos/commit/19c12ffbb24))
- Native 64-bit thread stacks get a three-page guard region re-armed three pages deep, as on Windows x64 (dav1d's 8 KB-stride stack probe crashed Firefox tabs on explore.microsoft.com) ([fix/firefox-thread-stack](https://github.com/nitroos-org/reactos/commit/0fa7fdacd4c))
- Get_xml no longer modifies the document (thread-safe serialization), undeclared prefix reports 0xc00ce01d, inherited-namespace placement pinned to the oracle ([fix/msxml-inherited-ns](https://github.com/nitroos-org/reactos/commit/d632d08a91b))
- PowerShell 7 preinstalled + headline shell, Firefox installed at first boot as default browser in place of Wine IE ([feat/pwsh-firefox-defaults](https://github.com/nitroos-org/reactos/commit/da43f8274c7))
- Msxml schema cache accepts the msxml \uXXXX/\xXX escapes in xs:pattern (Office C2R AppV configuration schema) ([fix/msxml-xsd-unicode-escape](https://github.com/nitroos-org/reactos/commit/2cd5faaa136))
- Msxml node.xml keeps namespace declarations inherited from outside the subtree ([fix/msxml-removechild](https://github.com/nitroos-org/reactos/commit/575fbb7a8ff))
- Rpcrt4 client association re-binds without a stale group id when an endpoint was taken over (OLE_<pid> reuse) ([fix/qmgr-setnotifyinterface](https://github.com/nitroos-org/reactos/commit/db856b81fd9))
- 32-bit clients can create the BITS manager (WoW64 CLSID view + SysWOW64 proxy/stub), as on Windows ([fix/qmgr-bits-32bit-clsid](https://github.com/nitroos-org/reactos/commit/68c10e51b07))
- Msi InstallFiles reports ACTIONDATA/progress per file while a cabinet extracts (KROS 0% bar) ([fix/msi-cab-progress](https://github.com/nitroos-org/reactos/commit/aa182a9e4e6))
- Dismapi.dll (online image, no provisioned packages ([fix/office-c2r-centennial](https://github.com/nitroos-org/reactos/commit/5ad1e17dd8d))
- BITS writes a ranged file's ranges one after the other in the order given (as documented), progress totals as sums, FileRangesTransferred (IBackgroundCopyCallback3) ([fix/office-c2r-bits-ranges](https://github.com/nitroos-org/reactos/commit/aa55cdbff57))
- Restart Manager (rstrtmgr.dll, oracle-calibrated), combase no longer deadlocks when the last stub of an interface goes away inside its own call ([fix/office-c2r-rstrtmgr](https://github.com/nitroos-org/reactos/commit/768158f8e54))
- A 64-bit child of a WoW64 process gets the native environment view, BITS AddFileWithRanges/GetFileRanges with ranged HTTP transfers ([fix/office-c2r-walls](https://github.com/nitroos-org/reactos/commit/f626b62cb73))
- Ole32 storage reports a full medium instead of retrying the failed growth for every block (msiexec spun on a full disk) ([fix/libreoffice-msi-hang](https://github.com/nitroos-org/reactos/commit/30c5c4301da))
- The API set schema wins over app-local contract copies (Windows 10), forwarder loader tests, ncalrpc needs no security package ([fix/office-c2r-phase2](https://github.com/nitroos-org/reactos/commit/89ec620c049))
- IApplicationActivationManager opens the browser chooser for the Settings 'Default apps' page, per-user RegisteredApplications honoured, bchooser lists per-user browsers ([fix/chrome-make-default](https://github.com/nitroos-org/reactos/commit/0fdb862b967))
- Msi makes installed fonts usable at once (AddFontResource + WM_FONTCHANGE), win32k keeps a loaded font's file open without write/delete sharing, GetSystemFileCacheSize, 32-bit icon paths in ... ([fix/kros-small-followups](https://github.com/nitroos-org/reactos/commit/b5b44e78bca))
- Shell32 honours FileExts UserChoice for extensions (ShellExecute, AssocQueryString), browser chooser adopts Firefox's own client and only takes web associations ([fix/default-browser-url-handlers](https://github.com/nitroos-org/reactos/commit/284ea083373))
- Web browser handlers registered via %ProgramW6432% on amd64, so 32-bit programs can open URLs (ShellExecute of http/https/.html failed with ERROR_PATH_NOT_FOUND — KROS ALFA plus login) ([fix/kros-login-next](https://github.com/nitroos-org/reactos/commit/1687df02a31))
- Msiexec /a of an installed product works (the admin image ignores the registered install location and copies the given package, never the cached one), SFN bit in the admin image word count ([fix/msi-admin-followups](https://github.com/nitroos-org/reactos/commit/2e661d4edac))
- Webservices.dll (Wine 10.0) and a minimal AppXDeploymentClient PackageManager reporting no packages — the Office Deployment Tool no longer crashes at start and downloads Office ... ([fix/office-c2r-phase1](https://github.com/nitroos-org/reactos/commit/cdc6434a718))
- Mscoree vtable-entry exports + IJW DllMain handed to the Microsoft CLR (mixed-mode System.Data), WoW64 NtContinue accepts the exception-state context bits (32-bit CLR resume after catch) — ... ([fix/kros-alfa-install](https://github.com/nitroos-org/reactos/commit/c53c8ba9573))
- WinHTTP accepts response header lines longer than 1460 bytes (the Chrome online installer's ML-DSA-signed update check was truncated → RESPONSE_NOT_TRUSTED) ([fix/chrome-installer](https://github.com/nitroos-org/reactos/commit/a43c806fa11))
- Rapps image overlay (current Firefox + ESR via Mozilla latest redirects, hide Firefox 28/3.6), browser chooser defaults to firefox ([fix/browser-default-modern-firefox](https://github.com/nitroos-org/reactos/commit/a8742fb0f11))
- DwmFlush waits for the next vblank (an immediate return made Firefox 128's vsync thread spin ([fix/firefox-cold-start](https://github.com/nitroos-org/reactos/commit/d5135360447))
- SystemLogicalProcessorInformation reports processor packages (MSVC hardware_concurrency() was 0 ([fix/firefox-captcha](https://github.com/nitroos-org/reactos/commit/6cac5c6842c))
- Msiexec /a names the image directories from the source DefaultDir (scoop MSI extraction layout), honours SHORTFILENAMES ([fix/msi-admin-install-layout](https://github.com/nitroos-org/reactos/commit/fec2175c689))
- Chain winetest does not index past a partial chain when AIA retrieval is unavailable ([fix/crypt32-chain-winetest-av](https://github.com/nitroos-org/reactos/commit/a758b5d30de))
- Rollback of registry keys/values, MoveFiles/PatchFiles and user cancel ([fix/msi-pass6](https://github.com/nitroos-org/reactos/commit/af84d9082c1))
- ProcessHandleTable snapshot with slack (Chrome killed renderers with SBOX_FATAL_CLOSEHANDLES on a racing handle) ([fix/chrome-renderer-handletable-race](https://github.com/nitroos-org/reactos/commit/bdd878f1fa0))
- Roll back failed installs (files, directories, product registration), Environment prefix/suffix removal, package.c fixes (66 -> 29) ([fix/msi-rollback-and-package](https://github.com/nitroos-org/reactos/commit/f40e94c9c3b))
- IDispatch for all Task Scheduler 2.0 objects through the typelib (late-bound PowerShell/VBScript/JScript/.NET dynamic failed with E_NOTIMPL), DISPIDs/_NewEnum/Item in the IDL, optional ... ([fix/taskschd-idispatch](https://github.com/nitroos-org/reactos/commit/4731f460530))
- Registry key paths are not source paths in MsiQueryFeatureState, publish/unpublish on partial maintenance removal, remove the empty product directory ([fix/msi-maintenance-flows](https://github.com/nitroos-org/reactos/commit/7b285d8508d))
- Feature tree and action states like Windows for ADDLOCAL/ADDSOURCE/ADVERTISE/REMOVE, source-only features, VersionMsi/VersionDatabase/ServicePackLevelMinor ([fix/msi-costing-action-state](https://github.com/nitroos-org/reactos/commit/556f095f25d))
- Remove the empty directories a product leaves, delete emptied ini files, VersionNT from the version the process sees ([fix/msi-uninstall-dirs-versionnt](https://github.com/nitroos-org/reactos/commit/da47325e1b9))
- New env vars as REG_SZ, real EstimatedSize, Usage/Patches keys and Assignment, platform list parsing, multi-string removal ([fix/msi-elevated-install-tests](https://github.com/nitroos-org/reactos/commit/9c320512fcb))
- Wined3d waits for the first present of each swapchain, so a window's first frame is on screen when Present/EndDraw returns, as on Windows ([fix/d2d1-first-present](https://github.com/nitroos-org/reactos/commit/81e03563664))
- A ControlCondition Default action makes the control the dialog default, so Enter on a WiX VerifyReadyDlg installs instead of firing the hidden Repair button — full-UI MSI installs register ... ([fix/msi-ui-install-registration](https://github.com/nitroos-org/reactos/commit/82c3f667bec))
- Task Scheduler 2.0 instances, Stop, last/next run and enable over SchRpc, S4U tasks via an LSA network logon (registrant/admin rules unchanged), Windows-shaped TaskCache registry copy ... ([feat/taskschd-phase1](https://github.com/nitroos-org/reactos/commit/693a6bd6089))
- Cscript/wscript honour //S (DisplayLogo/Timeout saved in HKCU and read at startup) and //H:, and split arguments with the Windows Script Host rules ([fix/wsh-arg-splitting](https://github.com/nitroos-org/reactos/commit/f7628aa7920))
- WglMakeCurrent rebinds a context that is already current on the thread to a new DC/window, as Windows does — Direct3D/Direct2D window presents (wined3d swap chains) reach the screen ([fix/npp-scintilla-paint](https://github.com/nitroos-org/reactos/commit/71c4c847ab3))
- Nested job objects as on Windows 8+ (assigning a jobbed process nests the job, per-job accounting, terminate/kill-on-close through the hierarchy, breakaway through the chain) — Chrome and ... ([fix/chrome-headless](https://github.com/nitroos-org/reactos/commit/b11fa5ff61d))
- Wevtapi queries, reads and renders the classic event logs (XPath subset, system values and event XML, message formatting, publisher metadata) ([fix/wevtapi-get-winevent](https://github.com/nitroos-org/reactos/commit/0967d4205ae))
- LibreOffice 26.8 starts — crypt32 CryptExportPublicKeyInfoFromBCryptKeyHandle (+ time stamp entry points), bcrypt key algorithm name, msvcp140 money facet ids, httpapi 2.0 entry points ... ([fix/libreoffice-start](https://github.com/nitroos-org/reactos/commit/d59555f177e))

</details>

<details><summary>Applications/tools (91 fixes)</summary>

- Locale tables (146 .nls + calendar data) regenerated from Unicode CLDR 49.0.0 by the in-tree, deterministic sdk/tools/nlsgen (pinned sha256) ([fix/nlscldr](https://github.com/nitroos-org/reactos/commit/049578fe905))
- NTFS-NG sends a word-aligned (locked, system-mapped) non-cached write buffer to the device directly, up to 1 MB per request, instead of one synchronous 64 KB bounce round trip per piece ... ([fix/ionobuf](https://github.com/nitroos-org/reactos/commit/fe5874fd937))
- A terminating thread runs at LOW_REALTIME_PRIORITY so TerminateProcess of an idle-class process under CPU load completes promptly (faster than Windows ([fix/killff](https://github.com/nitroos-org/reactos/commit/f85f0250480))
- SO_RCVTIMEO applies to datagram sockets too (a UDP recv with a timeout waited forever ([fix/smalls17](https://github.com/nitroos-org/reactos/commit/0ddc96c6196))
- Netsh set/add/delete dns no longer crash netcfgx or turn DHCP off, gwmetric optional ([fix/smalls16](https://github.com/nitroos-org/reactos/commit/f645701afb5))
- Firewall.cpl hides the Domain section when not domain-joined (as Windows) ([fix/smalls9](https://github.com/nitroos-org/reactos/commit/844f25aa97a))
- Cmd dir /r finds streams for any path ([fix/smalls6](https://github.com/nitroos-org/reactos/commit/20625ba08f8))
- NtSaveMergedKeys merges High into Low (values and subkeys) ([fix/smalls7](https://github.com/nitroos-org/reactos/commit/01d53e2f1b7))
- CmSaveMergedKeys takes its two KCB locks in bucket order ([fix/smalls5](https://github.com/nitroos-org/reactos/commit/b743020cf2f))
- Featmgr's GPU pack (Mesa lavapipe/llvmpipe) downloads from https://repo.nitroos.org/featmgr (published and verified 2026-11-05) ([fix/lvpbase](https://github.com/nitroos-org/reactos/commit/6db0a832d06))
- DXGI lists the WARP software adapter after the display adapter, as Windows 10 does (Office looks for a software-flagged WARP adapter) ([fix/office-p23](https://github.com/nitroos-org/reactos/commit/cf4313bb619))
- Get-WinEvent/EventLog gaps: EvtSeek origins, EvtSubscribe on local logs, EvtExportLog/EvtClearLog with backup, publisher HelpLink, registered channel names, manifest publisher metadata ... ([feat/ps7-eventlog](https://github.com/nitroos-org/reactos/commit/1a148ef552c))
- Unsafe catalog cleanup items are dropped with a log line instead of failing the install (otter, siv, wxmedit, x64dbg, diskview, filemon, winobj install) ([fix/featmgr-catalog-compat](https://github.com/nitroos-org/reactos/commit/86f537e60a4))
- The ReactOS Applications Manager is replaced by featmgr (native RAPPS-catalog provider: pinned https catalog, SHA-256/SHA-1 verified silent installs, confined uninstall ([feat/replace-rapps](https://github.com/nitroos-org/reactos/commit/4b639994fd0))
- WScript.Shell shortcuts implement TargetPath (expanded canonical path as Windows 10), Description, FullName, Hotkey, Load, and open an existing .lnk ([fix/sweep5-findings](https://github.com/nitroos-org/reactos/commit/1879ff78a67))
- NitroSetWindowGlass only marks windows of the calling process ([fix/review-followups](https://github.com/nitroos-org/reactos/commit/4087b16f189))
- Featmgr GPU Pack (Mesa llvmpipe/lavapipe) downloads per-file SHA-256/size-pinned payload over https from the NitroOS domain (BaseUrl placeholder until set), removable with a safe in-use ... ([fix/lavapipe-pack-download](https://github.com/nitroos-org/reactos/commit/c43b8344269))
- Featmgr makes scoop WezTerm use the system ConPTY (bundled conpty.dll/OpenConsole.exe disabled) and seeds WezTerm/Alacritty configs with pwsh and an installed font (never over a user ... ([feat/terminal-scoop-defaults](https://github.com/nitroos-org/reactos/commit/2603858539e))
- Shutdown/logoff send WM_QUERYENDSESSION/WM_ENDSESSION to every unowned top-level window of a thread, as Windows (Firefox saved its session only by window-order luck) ([fix/shutdown-endsession](https://github.com/nitroos-org/reactos/commit/41bcdaa5dec))
- SystemLogicalProcessorInformation reports the processor caches from CPUID (RelationCache, as Windows) ([fix/lp-cache-info](https://github.com/nitroos-org/reactos/commit/81583c1af15))
- Component installs serialized by a global mutex with a detect re-check (first boot and a manual install no longer race), msiexec 1618 retried ([fix/featmgr-install-lock](https://github.com/nitroos-org/reactos/commit/93fc583b6b4))
- Fsutil output, usage, errors and exit codes match Windows 10 22H2 (fsutil_apitest) ([fix/fsutil-output-1to1](https://github.com/nitroos-org/reactos/commit/dfd8b40e8f3))
- Register SysWOW64 explorerframe.dll (32-bit Open/Save dialog was blank), hide the Internet Browser desktop icon as Windows 10 ([fix/demo-polish](https://github.com/nitroos-org/reactos/commit/2627a31873c))
- FileDispositionInformationEx with POSIX semantics (RemoveDirectory unlinks a directory at once even with stray handles open, as Windows 10) ([fix/scoop-install-race](https://github.com/nitroos-org/reactos/commit/59796ae9412))
- Windows-style features tree, 'Installing additional components' window, components.ini (https + SHA-256), .NET 4.8 at first boot (AutoInstall=0 switch) ([feat/featmgr-components-ui](https://github.com/nitroos-org/reactos/commit/43d3e697187))
- Refreshenv (cmd and pwsh) brings the current window's PATH up to date after a featmgr install ([fix/scoop-path-refresh](https://github.com/nitroos-org/reactos/commit/e062654ff87))
- Featmgr tells the user to open a new terminal (or refresh $env:Path) after an install changed PATH ([fix/scoop-path-after-install](https://github.com/nitroos-org/reactos/commit/07634439051))
- The Windows 10 system ICU (icu.dll + icuuc/icuin forwarders, ICU4C 64.2, Globalization\ICU\icudtl.dat filtered to the locales the NLS knows) ([feat/system-icu](https://github.com/nitroos-org/reactos/commit/884d84de867))
- Scoop uninstall deletes the machine SCOOP variable instead of leaving it empty ([NullString]::Value under PowerShell 7) ([fix/scoop-uninstall-machine-var](https://github.com/nitroos-org/reactos/commit/a6d53bfd43c))
- Scoop catalog entry, Software tab tip and readme explain that the one-liner refuses to run as administrator here and give the -RunAsAdmin routes ([fix/scoop-admin-hint](https://github.com/nitroos-org/reactos/commit/f2df5ed4c68))
- The C:\scoop lock ACL keeps the installing user's SID (initdb/pg_ctl drop Administrators via CreateRestrictedToken and could not chmod their data dir), live-test for postgresql ([fix/scoop-postgresql-initdb](https://github.com/nitroos-org/reactos/commit/07cca94f851))
- Nitro Features shows progress, offers Cancel (job-object kill ([fix/featmgr-progress-cancel](https://github.com/nitroos-org/reactos/commit/c76669ae379))
- PowerShell 7.6.9 LTS (x64 MSI, pinned + verified at configure) installed during setup on amd64 ([feat/preinstall-powershell7](https://github.com/nitroos-org/reactos/commit/50c9dd5f570))
- CMS key unwrap via CryptDecrypt (incl ([fix/crypt32-cms-decrypt-streaming](https://github.com/nitroos-org/reactos/commit/0a077b41eb1))
- New-/Remove-NetIPAddress, Set-NetIPInterface -Dhcp, Set-DnsClientServerAddress, Set-Volume label, Set-/Export-ScheduledTask ([fix/ps7-write-cmdlets](https://github.com/nitroos-org/reactos/commit/51817b1f141))
- Weekly, monthly and monthly day-of-week triggers in taskschd, schedsvc and schtasks ([fix/schedsvc-weekly-monthly](https://github.com/nitroos-org/reactos/commit/6f3813f9309))
- Clean-room ScheduledTasks module for PowerShell 7 over Schedule.Service (13 commands, Windows types/views/errors ([fix/ps7-scheduledtasks-module](https://github.com/nitroos-org/reactos/commit/93f6745f289))
- Ren splits a full source path safely (unterminated copy gave error 123 on i386), destination must be a bare name, Windows wildcard mask rules and error levels ([fix/cmd-ren-fullpath](https://github.com/nitroos-org/reactos/commit/315991461c4))
- Clean-room Microsoft.PowerShell.LocalAccounts for PowerShell 7 (15 cmdlets, Windows types/properties/errors), machine PSModulePath, netapi32 stores the UF_PASSWD_CANT_CHANGE DACL ([fix/ps7-localaccounts-module](https://github.com/nitroos-org/reactos/commit/1b24fb08783))
- Systeminfo.exe with the Windows field set and formats (LIST/CSV/TABLE, /NH, /S errors), values from the system itself ([fix/systeminfo](https://github.com/nitroos-org/reactos/commit/2fd69a5b5e1))
- NormalizeString and IsNormalizedString with Unicode 11 tables (generated from the UCD), NFKC nameprep in the Idn functions, normaliz forwards ([fix/normalizestring-nfkc](https://github.com/nitroos-org/reactos/commit/82364ed3355))
- BCryptDeriveKey HMAC, TLS PRF and SP800-56A concat KDFs ([fix/bcrypt-derivekey-kdfs](https://github.com/nitroos-org/reactos/commit/9cab9ec4998))
- Drwtsn32 ends the debuggee and needs no answer when nobody can give one ([fix/drwtsn32-unattended-hang](https://github.com/nitroos-org/reactos/commit/e1c960c909e))
- Secur32 invalid handles, i386 PF_FASTFAIL_AVAILABLE, GetModuleFileName truncation error ([fix/stubs-r2-followups](https://github.com/nitroos-org/reactos/commit/cc94a18168f))
- Functions real apps import that were stubs — IdnTo*, ucrtbase _dpcomp/_except1, vcruntime140 helpers, std::_Throw_Cpp_error, Safer* hash/type checks, QueryContextAttributesEx ... ([fix/app-imported-stubs-r2](https://github.com/nitroos-org/reactos/commit/343b8e79697))
- KERNELBASE: Drop the duplicate threadpool callback forwarders from kernelbase_fwd.lst ([e095e9d02f6](https://github.com/nitroos-org/reactos/commit/e095e9d02f6))
- FOS_PICKFOLDERS item dialog behaves as Windows (typed folder navigates first, empty name box returns the current folder, Windows' error messages, leaf name in the name box) ([fix/folder-picker-windows-parity](https://github.com/nitroos-org/reactos/commit/08cc0706ef5))
- Wevtapi reads .evtx files (EvtQueryFilePath, BinXml templates rendered to event XML, XPath on file events), bounds-checked against untrusted input — Get-WinEvent -Path ([feat/wevtapi-evtx-reader](https://github.com/nitroos-org/reactos/commit/945c730f8da))
- Msvcp140 exports match Windows' msvcp140.dll exactly (messages/time_get ids, time_base and time_get<unsigned short> vtables, get_new_handler, x64 _Iosb decoration) ([fix/msvcp140-missing-exports](https://github.com/nitroos-org/reactos/commit/02c51f7bd1f))
- Msvcp140 exports the moneypunct intl constants as Windows does (the facets themselves are header-built on Windows too) ([feat/msvcp-money-facets](https://github.com/nitroos-org/reactos/commit/661498f265b))
- The item dialog with FOS_PICKFOLDERS accepts a typed or selected folder (full pidl instead of a simple pidl for the folder check) ([fix/craft-folder-picker-typed-path](https://github.com/nitroos-org/reactos/commit/4b0d8358407))
- IDXGIFactory4::EnumWarpAdapter returns a software (WARP) adapter with the Basic Render Driver identity, as Windows does ([fix/dxgi-enumwarpadapter](https://github.com/nitroos-org/reactos/commit/2a8fab252a7))
- Llvmpipe staging is atomic and pin-checked on every configure, rclone timeouts, per-arch Mesa3D status line at configure end ([fix/mesa-staging-atomic](https://github.com/nitroos-org/reactos/commit/a215a2a6080))
- AddClipboardFormatListener/RemoveClipboardFormatListener and WM_CLIPBOARDUPDATE as on Windows, a real GetUpdatedClipboardFormats, clipboard sequence number and viewer-chain fixes ([feat/clipboard-format-listener](https://github.com/nitroos-org/reactos/commit/1b950bbd3dc))
- GetCharWidthFloatW returns widths in 1/16 units as on Windows — Git Bash (mintty) lays out its cells correctly ([fix/mintty-text-cells](https://github.com/nitroos-org/reactos/commit/6fe655101eb))
- D3d12.dll for images below 0xA00 whose D3D12CreateDevice reports no D3D12-capable adapter (DXGI_ERROR_UNSUPPORTED), as Windows 10 without one ([fix/d3d12-stub-unsupported](https://github.com/nitroos-org/reactos/commit/12c0ee1ce52))
- [BOOTDATA] default the per-app Direct3D renderer to no3d for Code.exe so Chromium falls back to software compositing (no dcomp.dll) — Visual Studio Code paints ([fix/vscode-paint](https://github.com/nitroos-org/reactos/commit/a823fd50484))
- Wevtutil.exe (im/um manifest registration in the Windows WINEVT registry shape, el/ep/gl/gli/qe over wevtapi, Windows output formats and exit codes) ([feat/wevtutil](https://github.com/nitroos-org/reactos/commit/161e0ee73dc))
- CryptAcquireCertificatePrivateKey leaves the Windows 10 errors when no key is found (NTE_BAD_PROV_TYPE, or STATUS_NOT_FOUND with the NCrypt key spec for NCrypt callers) ([fix/crypt32-ncrypt-test-parity](https://github.com/nitroos-org/reactos/commit/80647377ccf))
- MsV1_0S4ULogon (password-less network logon of a local account ([feat/msv1_0-s4u-logon](https://github.com/nitroos-org/reactos/commit/0a4718850bd))
- CNG (NCrypt) key handles for certificates (CERT_NCRYPT_KEY_HANDLE_PROP_ID, CryptAcquireCertificatePrivateKey NCrypt flags), NCrypt ECC keys, PKCS #8 blobs, NCryptDecrypt, the Windows export ... ([feat/crypt32-ncrypt-key-handle](https://github.com/nitroos-org/reactos/commit/d7360a1259a))
- CertFindCertificateInStore supports CERT_FIND_HASH_STR (thumbprint text, parsed as on Windows) — PowerShell Cert:\...\<thumbprint> Get-Item/Test-Path/Remove-Item work ([fix/crypt32-find-hash-str](https://github.com/nitroos-org/reactos/commit/7e90c5fb426))
- CMS enveloped messages with AES/3DES/DES/RC2/RC4, CMS recipients (issuer+serial, SKI ([feat/crypt32-cms-enveloped](https://github.com/nitroos-org/reactos/commit/cdebcee53c6))
- Native PKCS #12 reader/writer — PFXImportCertStore, PFXExportCertStoreEx, PFXVerifyPassword (3DES/RC2/RC4/AES, PBES2, SHA-1/SHA-256 MAC, Windows iteration cap) ([feat/crypt32-pkcs12](https://github.com/nitroos-org/reactos/commit/efb43f97061))
- WinFsp 2.1 loads (driver imports resolved from system32\drivers), rclone mount and sshfs-win work — sc config binPath, QueryServiceObjectSecurity (services.exe no longer hangs on driver ... ([fix/winfsp-apps](https://github.com/nitroos-org/reactos/commit/c249817b2aa))
- The version-lie shims answer VerifyVersionInfo with the same comparison as RtlVerifyVersionInfo (shared header), against the faked version ([fix/shims-versionlie-verify](https://github.com/nitroos-org/reactos/commit/2074cb0ee84))
- Catalog files (CryptCAT create/enumerate/persist, CDF), the PowerShell script SIP (pwrshsip) and WinVerifyTrust blob subjects with digest verification — PowerShell 7 FileCatalog and ... ([fix/ps7-pester-security](https://github.com/nitroos-org/reactos/commit/de73bebc091))
- RtlVerifyVersionInfo and VerSetConditionMask match Windows 10 on every case of a 278,802-request oracle sweep (SP minor alone, signed major/minor compare, empty condition mask, bit 63) ([fix/verifyversioninfo-sp](https://github.com/nitroos-org/reactos/commit/9f610c0fae8))
- A by-name attribute query of a named pipe or the pipe directory is answered from basic+standard information when the file system refuses FileNetworkOpenInformation, as on Windows — ... ([fix/ps7-pester-hostprocess](https://github.com/nitroos-org/reactos/commit/e3d8976d05b))
- ICMP echo replies always carry a Data pointer and finish at the first reply for a single host, 32-bit callers under WoW64 can ping, IcmpSendEcho2Ex, Windows 10 error codes — PowerShell 7 ... ([fix/ps7-test-connection](https://github.com/nitroos-org/reactos/commit/81cf7d6977b))
- Windows 10 locale data for the 143 shared locales (measured on Windows 10), calendar names/eras/lists, locale-name fixes (neutral, script-tagged, default name length), CAL_ITWODIGITYEARMAX ... ([fix/locale-data-win10](https://github.com/nitroos-org/reactos/commit/db1ef5695cc))
- WQL string comparison and LIKE (with _ and [set]) are case-insensitive as on Windows — Get-CimInstance Win32_Service -Filter "Name='Winmgmt'" finds the service ([fix/wbemprox-wql-case](https://github.com/nitroos-org/reactos/commit/3ac38434e98))
- Microsoft .NET Framework 4.8 is a one-click feature (featmgr dotnet-framework-4.8, SHA-256 verified download) and its official installers get the WIN7SP1 compatibility layer automatically ... ([feat/dotnet48-featmgr](https://github.com/nitroos-org/reactos/commit/7aaeabed9af))
- A future-dated time stamp is accepted when the signer and TSA are valid at that time, as on Windows 10 ([fix/wintrust-future-timestamp-parity](https://github.com/nitroos-org/reactos/commit/ff66f294ae3))
- Featmgr refuses a software install that cannot fit on the system volume with a clear message instead of a bare installer exit code ([fix/featmgr-ps7-install](https://github.com/nitroos-org/reactos/commit/ab1a38bd023))
- Onto current main ([msclr-land](https://github.com/nitroos-org/reactos/commit/6e573f3ff75))
- The machine's own name, its trailing-dot form and its own/loopback addresses resolve locally (dnsapi, ws2_32 getnameinfo) ([fix/ps7-own-hostname](https://github.com/nitroos-org/reactos/commit/606c35a3452))
- CopyFile/CopyFileEx, cmd copy and xcopy carry NTFS alternate data streams (and CreateDirectoryEx template streams) ([fix/copyfile-streams](https://github.com/nitroos-org/reactos/commit/6b516dfd37d))
- WoW64 passes FileStreamInformation through, so FindFirstStreamW (Get-Item -Stream, dir /r) works in 32-bit processes ([fix/ps7-ads-enum](https://github.com/nitroos-org/reactos/commit/03d8faad1f1))
- SystemPageFileInformation returns the paging files (WoW64, WMI ([fix/ps7-pester-utility](https://github.com/nitroos-org/reactos/commit/fba83ba5909))
- InterlockedPushListSListEx, IPHLPAPI GetIpNetEntry2/ResolveIpNetEntry2/compartment IDs, SetCredentialsAttributesA/W (msquic loads), WoW64 honours the 32-bit thread error mode in ... ([fix/ps7-missing-imports](https://github.com/nitroos-org/reactos/commit/a8cbb33b045))
- Alternate data streams (FindFirstStreamW, ntfsng stream handles), scrrun Drives, npfs pipe directory listing, shell FolderItems IEnumVARIANT and typelib names — 15 PS7 Pester tests fixed ([fix/ps7-pester-fs-proc](https://github.com/nitroos-org/reactos/commit/71b0b0a05f9))
- Featmgr Scoop M2 — per-bucket index (fast lists at 4k+ apps), installed-version column, /update and Update button, known-bucket Add dialog (/add-bucket /trust for others), search ([feat/featmgr-scoop-m2](https://github.com/nitroos-org/reactos/commit/b6f265fae7f))
- Icacls.exe (display/grant/deny/remove/inheritance/reset/T/C/Q/save/restore/setowner/findsid, Windows ordering and exit codes) ([feat/cmdutils-icacls](https://github.com/nitroos-org/reactos/commit/aeccd8fa7dc))
- Exit /b N propagates through CALL and cmd /c exactly as Windows (130-check oracle-derived test) ([fix/cmd-exit-b-errorlevel](https://github.com/nitroos-org/reactos/commit/01060518ee1))
- Scoop in featmgr — 'scoop' feature (machine-wide C:\scoop, depends on powershell-7, pinned+hashed installer, admin-only ACL), /import-scoop main|extras into the software catalog ... ([feat/featmgr-scoop](https://github.com/nitroos-org/reactos/commit/6449cb2a4e9))
- Npfs counts only open server handles against MaximumInstances and removes an orphaned pipe's name, so a new instance can be created while old clients drain (Windows 10 semantics) ([fix/npfs-instance-reuse](https://github.com/nitroos-org/reactos/commit/f39b021a0a7))
- System-wide WGPU_BACKEND=gl default (no D3D12 in the image ([fix/deckcraft-launch](https://github.com/nitroos-org/reactos/commit/72cc660ef0e))
- CreateSymbolicLinkW accepts ALLOW_UNPRIVILEGED_CREATE ([fix/symlink-unprivileged](https://github.com/nitroos-org/reactos/commit/1f5e00c0aff))
- Mklink use-after-free of parsed args ([fix/cmd-mklink-junction](https://github.com/nitroos-org/reactos/commit/90f72122e59))
- Attrib /L acts on the link itself ([fix/attrib-l](https://github.com/nitroos-org/reactos/commit/c7b24dec1e6))

</details>

<details><summary>Build/toolchain/API surface (21 fixes)</summary>

- Windows.UI.Composition stages 2-3: visual tree (ContainerVisual, SpriteVisual, VisualCollection, color/surface brushes, InsetClip), CompositionGraphicsDevice from D3D11, drawing surfaces ... ([fix/winui23](https://github.com/nitroos-org/reactos/commit/df3d0341083))
- Windows.UI.Composition stages 0-1: Compositor and Core.CompositorController activatable from dcomp.dll (as on Windows ([fix/winui01](https://github.com/nitroos-org/reactos/commit/28e86b9e73d))
- BAD_POOL_CALLER for a pool call at an invalid IRQL prints the caller's stack (with modules) to the debug port first (diagnostic for the FAT-load 0xC2 seen once) ([fix/bugc2](https://github.com/nitroos-org/reactos/commit/467fb2df76a))
- Amd64 SEH plugin turns off tree VRP in SEH functions (VRP jump threading moved try-block code past the scope range, so __finally blocks did not run: 38 functions in an amd64 Release build ... ([fix/fatcreate](https://github.com/nitroos-org/reactos/commit/2b1a1f0df50))
- Kernel32 exports the Win10 names its API sets resolve to (synchronization barriers, token/ACL helpers, GlobalAddAtomEx, disk space information, time zone conversions, NUMA and threadpool ... ([fix/k32exp](https://github.com/nitroos-org/reactos/commit/e4414dea914))
- Advapi32 audit category lookups, CveEventWrite, dynamic time zone enumeration and the perf counter value calls, as Windows 10 answers them (measured) ([fix/advexp](https://github.com/nitroos-org/reactos/commit/08fbdd0cde9))
- Combase exports the HMONITOR/HRGN wire marshallers, the 64-bit handle marshaller names and the standard stub buffer entry points ([fix/comexp](https://github.com/nitroos-org/reactos/commit/a60b1563c35))
- CoreMessaging.dll with CreateDispatcherQueueController and Windows.System.DispatcherQueue, written from the documented API (Word creates a dispatcher queue on its render thread) ([fix/coremessaging](https://github.com/nitroos-org/reactos/commit/ecc1c32178e))
- OOBEComplete, WerRegisterCustomMetadata, GetTempPath2W/A (SYSTEM gets %SystemRoot%\SystemTemp) and RtlConvertDeviceFamilyInfoToString, which Edge Update looks up (ole32 DllCanUnloadNow left ... ([fix/omaha-exports](https://github.com/nitroos-org/reactos/commit/9b999bf926a))
- GPL-2.0-or-later headers on 92 fork-authored source files that had none (third-party and Wine-derived files untouched) ([chore/license-headers](https://github.com/nitroos-org/reactos/commit/50be1ca16b6))
- Programs and Features strings in all appwiz languages ([l10n/appwiz-programs](https://github.com/nitroos-org/reactos/commit/ba88e5fc1d8))
- Kernel32 exports the real BaseThreadInitThunk (x86 __fastcall as Windows), ntdll resolves it by the Windows name (Firefox x86 hook no longer runs threads at address 0) ([feat/basethreadinitthunk-export](https://github.com/nitroos-org/reactos/commit/47a47931cf6))
- AppPolicyGet*, LoadPackagedLibrary, FromApp/Numa file mappings, threadpool Ex, CtrlRoutine, InitiateShutdownW/A (real shutdown), ucrtbase export typos ([fix/missing-exports](https://github.com/nitroos-org/reactos/commit/9b55ec22003))
- RoResolveNamespace rejects/ignores over-long directories as Windows instead of searching a truncated path ([fix/winmd-followups](https://github.com/nitroos-org/reactos/commit/d8eb35e7153))
- Ipconfig translations carry every string ID of the 1:1 rewrite (no blank lines under a non-English UI language) ([fix/l10n-new-strings](https://github.com/nitroos-org/reactos/commit/111989ac548))
- WinMetadata (Windows.*.winmd generated by widl --winmd), wintypes RoResolveNamespace, combase parameterized-type IIDs (.NET WinRT interop, Office C2R) ([feat/winrt-winmd-metadata](https://github.com/nitroos-org/reactos/commit/fe43656a1bf))
- Qt apps load — the loader leaves read-only shared image sections alone when relocating (every relocated Qt DLL failed), Get/SetThreadDescription at the Win7 export level ... ([fix/qt-platform-plugin](https://github.com/nitroos-org/reactos/commit/4acc95bc7a5))
- RtlCrc64 (CRC-64/NVME), RtlExtractBitMap, RtlGetSystemTimePrecise, RtlGetInterruptTimePrecise per oracle ([fix/ntdll-item4-exports](https://github.com/nitroos-org/reactos/commit/dba97a27ba9))
- NTDLL_APITEST: IoctlAllowlist: fix the i386 build (serial constants defined by both winioctl.h and ntddser.h) ([06ca16f55ef](https://github.com/nitroos-org/reactos/commit/06ca16f55ef))
- Dcomp and bcp47langs built at 0x601 with Windows exports, xinput1_4, forward-only sechost/kernel.appcore/msvcp_win, both arches ([fix/wow64-unbuilt-dlls](https://github.com/nitroos-org/reactos/commit/1f172812f3e))
- Pwrshplugin.dll (System32 + SysWOW64) with Windows' 12 exports that report WSMan as not supported, version resource 10.0.x — the stock PowerShell 7 MSIs (x64 and x86) install by ... ([feat/pwrshplugin-msi](https://github.com/nitroos-org/reactos/commit/7ebf991f498))

</details>

<details><summary>Tests only (6 fixes)</summary>

- TerminateProcess ends a process whatever its threads wait on (21 wait kinds, x64/x86) and a CPU-starved idle-priority child within 180 s (Windows: 33-43 s) ([fix/killff](https://github.com/nitroos-org/reactos/commit/430eea75e62))
- MmFaultFileHeld keeps kmtest.sys loaded when a hook caller is stuck at test end (a later service stop returned it into the unloaded image: STOP 0x50), the Touch->Held wait is bounded ... ([fix/kmtest-faultfileheld](https://github.com/nitroos-org/reactos/commit/aa175209e19))
- Register 14 built-but-unregistered apitests ([fix/apitests-unregistered](https://github.com/nitroos-org/reactos/commit/21fdd35f9c2))
- Security hardening: a group of fixes in this area; details are withheld until users have had time to update ([test/regacl-r0](https://github.com/nitroos-org/reactos/commit/c52a96b3823))
- FramelessCaptionDrag apitest (frameless and NCCALCSIZE-captionless windows, Chromium-style child hit test) ([fix/frameless-caption-drag](https://github.com/nitroos-org/reactos/commit/a37bbe1fbe3))
- ShellExecuteExLnk explorer row matches Windows' interactive behaviour (marker via link arguments ([fix/oracle-verified-tests](https://github.com/nitroos-org/reactos/commit/ec6a6bd8ca9))

</details>
### Limitations
- **Pager:** on by default on amd64 only. i386 has it off. `NitroPager=0` (HKLM\SYSTEM\CurrentControlSet\Control\Session Manager\Memory Management) turns it off on amd64. FAT page files were not reviewed under the pager. On a 1 GB VM, a 1400 MB allocation running at the same time as a `git clone` still fails in 4 of 9 runs (ticket MM-pager-default-1gb-hog-plus-clone-still-fails, not a regression).
- **Locale formats** now come from Unicode CLDR 49 instead of data measured on Windows. Many non-English cultures format dates, numbers and currency differently from Windows (e.g. en-GB, ru-RU, ja-JP, zh-CN long dates; ko-KR, hi-IN, es-ES short dates; ar-SA defaults to the Gregorian calendar with Arabic-Indic digits; en-US negative currency -$2,353.00 instead of ($2,353.00)); .NET apps show these. English (US), German, French and Portuguese (Brazil) match. Closer mapping is planned for 2026.11-2.
- **Live CD desktop:** the live desktop of the boot CD has no 32-bit apps (installed systems are unaffected).
- **Word** stops at its splash screen (Office installs, Word does not start).
- **UIPI is missing:** there is no cross-process window message isolation between integrity levels.
- **VS Code integrated terminal** renders corrupted (only the leftmost part of the canvas shows) with its default WebGL renderer, in about 16 of 18 launches. Workaround: set `terminal.integrated.gpuAcceleration` to `off`, or start VS Code with `--use-angle=swiftshader --enable-unsafe-swiftshader`. Cause: the ANGLE-over-D3D11 path; shared D3D11 resources are not implemented yet (ticket VSCODE-webgl-terminal-glyph-corruption).
- **Installs made before `57c2c276858`** had user-writable system directories (the Windows directory, System32, Program Files, ProgramData, Temp and the drive root). The upgrade boot of this release fixes existing installs.
- **2026.10-5 amd64 binaries** have the SEH `__finally` defect (38 functions across ntoskrnl, ucrtbase, advapi32, kernel32 and fastfat could skip a `__finally` block). This release is built with the fix; upgrade from 2026.10-5.
- Tested under QEMU/KVM only; real-hardware paths (notably the APIC HAL) are not covered.

### Licences
- ReactOS and the fork's own code: GPL-2.0-or-later (0 added files with GPL-2.0-only SPDX identifiers in the release patch).
- Locale data (`kernel32` locale tables and calendar data): generated from Unicode CLDR 49.0.0, Unicode License v3 (Unicode-3.0). The notice ships on the CD and installs as `3rdParty\LICENSE-CLDR` in the system directory (source: `sdk/tools/nlsgen/LICENSE-CLDR`, listed in `media/doc/3rd Party Files.txt`).
- Mesa (MIT), LLVM (Apache-2.0 with LLVM exception) and the Vulkan loader: licence texts ship on the CD next to the DLLs; the DLLs are standalone aggregates.
- Fonts: their licences are in `3rdParty` on the CD.

### Changes since the previous Nitro
This is the first release after 2026.10-5 (published 2026-10-30, `575d4ccb913`). The upstream base is unchanged (`e46f4bb1a1e`); the delta is 592 first-parent changes, all listed under Bug fixes above. The artifacts change too: the ISOs are hosted on repo.nitroos.org, and the source ships as one cumulative patch over `e46f4bb1a1e` instead of a per-topic series.

## reactos-nitro 2026.10-5

**Tagged `nitro-2026.10-5`** (2026-10-30) at fork `main` [`575d4ccb913`](https://github.com/nitroos-org/reactos/commit/575d4ccb91319dc59bdc583c73067556e10a4516). The modern-app release: **Windows 10 is now the default reported identity**, **Chrome and Claude Desktop run** (Chrome with software rendering), **32-bit Firefox renders at the default sandbox again** (32+64-bit side by side), **Firefox 158** and **PowerShell 7** run, and the guest gets a real Task Scheduler, a correct clock and a memory commit cap that stops runaway apps crashing the guest.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.10-5` → [`575d4ccb913`](https://github.com/nitroos-org/reactos/commit/575d4ccb91319dc59bdc583c73067556e10a4516) |
| ReactOS base | upstream [`e46f4bb1a1e`](https://github.com/reactos/reactos/commit/e46f4bb1a1ea7c722f941231565144fe0c286d3e) (2026-10-25, weekly sync #4; 59 upstream commits since the `f53b1d15601` base of 2026.10-2/-3/-4) |
| Patch series | 52 topic patches on `e46f4bb1a1e` (cumulative, whole series); series head `52800c001a5`; applied tree `0ad3bbd2ebde` — verified identical to the release commit. This release's delta over 2026.10-4: 242 changes (236 branch merges + 6 direct commits) plus the upstream sync. |
| Artifacts | amd64-with-WoW64 ISO, i386 ISO, source tarball, patch series |

| Artifact | Size | sha256 |
|---|---|---|
| reactos-nitro-2026.10-5-amd64-wow64-Release.iso | 651165696 | `7664b76950df1138e7a6b06dc0d9624e633dc7eb830d9096867a76fc377319e7` |
| reactos-nitro-2026.10-5-i386-Release.iso | 417333248 | `5ee77829c1ad65c47b217c31c443aab29d64c620a024c71d807d55e4331fe4db` |
| reactos-nitro-2026.10-5-src.tar.gz | 123228851 | `563a941deaadb57449e8b43efdca31e343ff6194fdccc5fccb7fb460eda2281d` |
| nitro-2026.10-5-patch-series.tar.gz | 31016367 | `7917b4e1600d073739c3967e769b9c3e9580f348fe432ca14ac306b85ffed295` |

### Highlights
- **Firefox no longer freezes after a GPU-process crash**: a crashed process now terminates without running DLL shutdown code, as on Windows.
- **PowerShell 7 is usable**: culture-aware sorting and hashing work (jobs, CLIXML, no red errors), HTTPS works through schannel SCH_CREDENTIALS, hostname lookups complete (GetAddrInfoExW), registry tree delete works, and a one-click install is available through the feature manager (`featmgr /install powershell-7`).
- **Scoop works end to end on NTFS**: robocopy, `select()` timeouts and git over HTTPS are fixed; `scoop install 7zip`, `scoop install git` and `scoop bucket add extras` work.
- **WordCraft runs** (`prntvpt.dll`, `windows.data.pdf.dll`), and the **ArtCraft Launcher installs apps** (standard-handle fix).
- **RTL thread pool reworked to behave like Windows** (gradual worker injection, long-function work items, persistent work items).
- **Windows 10 identity by default** (10.0.19045): modern apps that gate on `VersionNT` / Win10 now launch. Backed by a version-gated NT6–Win10 API parity batch (UTF-8 `WideCharToMultiByte`, user32/win32k, shell32, object manager, named pipes, kernelbase exports, Win8 pointer-input exports, `NtOpenKeyEx`, `ProcessHandleTable`, TokenElevation, XState/CONTEXT_EX).
- **Chrome works and is stable for long sessions** — with software rendering (`dcomp.dll` is absent, so Chrome runs with software compositing, set by default policy). Stock Chrome 156 installs (including the enterprise MSI), paints and browses remote sites with no flags; Chrome 3-hour soaks ran with no crashes; QUIC, `GetAddrInfoEx`, NLA network-change, registry change-notification and registered-wait fixes behind it.
- **Claude Desktop works**: installable from the feature manager, renders and connects online, sandboxed and unsandboxed; paints reliably under host load (winmm `timeGetTime` fix); stable in 3-hour soaks.
- **Firefox 32-bit renders at the DEFAULT sandbox again** — "32-bit + 64-bit side by side" is true at default settings (no `security.sandbox.content.level=0` workaround needed). Firefox 158 x86 and x64 start and render; Firefox 128 x64 renders with the sandbox on.
- **PowerShell 7 runs** (.NET 8 CoreCLR): XState/CONTEXT_EX context API, IL-only AnyCPU assembly loading, `FlushProcessWriteBuffers`, `FindNLSStringEx` and locale fixes underneath the usability work above.
- **Task Scheduler 2.0** (`taskschd.dll`, `schedsvc`, triggers) — the Chrome auto-update task fires; real COM surrogate (`dllhost.exe`).
- **Guest clock fix**: the TSC frequency is taken from the hypervisor, drift ≤0.004% under heavy load (was tens of percent).
- **Memory commit cap**: commit is limited to what RAM and pageable memory can back, so a runaway app gets allocation failures instead of crashing the whole guest; critical processes keep a reserve.
- **Optional Features / feature manager** (Control Panel + `featmgr`): install/enable/disable/uninstall with dependencies, software tier (rapps import), GPU pack (lavapipe/llvmpipe) and WinFsp as add-ons; first-login default-browser chooser.
- **WinFsp file systems**: WinFsp 2.x installs (MSI, including its 32-bit custom actions under WoW64) and mounts user-mode file systems on a drive letter and UNC paths. The memfs sample is verified; killing a file-system server cleanly unmounts it and a remount succeeds. Also available as an Optional Feature.
- **Graphics**: Mesa software OpenGL (llvmpipe) and lavapipe Vulkan with an in-box Khronos Vulkan loader on amd64; virtio-gpu 2D display driver.
- **Four new app-compat DLLs**: `tbs`, `wer`, `ndfapi`, `wevtapi`.
- **Many WoW64, networking and kernel fixes** — WoW64 thunk batches (AcceptEx/ConnectEx, LSA, registry notify, console), NDIS/tcpip lifetime and request-serialization fixes, UDP/Winsock semantics, Vista IP-helper APIs, KDBG/NMI robustness on SMP, plus a security hardening batch (described generically below).

### What reactos-nitro adds on top of ReactOS
#### OS identity and API parity
Win10 as the default reported identity (`VERBUMP_TIER=100`) with a version-gated parity layer that keeps NT 5.2 behaviour safe; NT6+/Win8+ semantics in the object manager, named pipes, section mapping, `NtClose`, shell32, appshim/apphelp, kernelbase (≈720 forwarded exports, a real import library, AppContainer moniker APIs), user32 pointer-input APIs and the CRT/ucrtbase.
#### Application compatibility
Chrome (installer, updater, sandbox, QUIC, omnibox/registry-watch, renderer delay-load), Claude Desktop (feature-manager package, per-machine wined3d settings, paint reliability), Firefox (32-bit sandbox under WoW64, 158 x86 dependencies, about:support), PowerShell 7 (CoreCLR prerequisites), a COM surrogate host, Task Scheduler 2.0, and the registered-wait thread pool reworked to Windows semantics (shared wait threads, pool dispatch), the worker thread pool reworked to inject threads like Windows, process-crash semantics without DLL detach, and PowerShell 7 / Scoop support (schannel SCH_CREDENTIALS, culture-aware sort keys and hashing, asynchronous GetAddrInfoExW, RegDeleteTree, robocopy, select() timeouts, a feature-manager entry), plus WordCraft and ArtCraft Launcher support.
#### WoW64
New thunks (`NtOpenKeyEx`, `NtNotifyChangeKey`, AFD AcceptEx/ConnectEx super-accept/connect, datagram receive, LSA logon/sessions, console), 32-bit COM registration, more SysWOW64 DLLs (`cfgmgr32`, `avrt`, `credui`, `oledlg`, `hid`, schannel, games/media), 64-bit-wide NtUserPfn tables, and 32-bit Chromium-style sandboxes.
#### Networking
Reference-counted IP interfaces and neighbour entries, NDIS request serialization/unbind/halt fixes, UDP zero-length/connect/`getsockname` semantics, `WSARecvMsg` with `IP_PKTINFO`, refused-connect `SO_ERROR`, `NotifyIpInterfaceChange`/`NotifyRouteChange2`, Vista interface and unicast tables, NLA provider, ChaCha20-Poly1305 client suites and TLS error codes.
#### Kernel, memory and SMP
Commit cap and critical-process tier, guest timekeeping, ExInterlocked/IPI deadlock fix, KDBG/NMI freeze fixes on amd64/x86 SMP, I/O-manager port-request cancel on close, PnP disable/re-enable persistence, process-quota and cache-manager races, WinFsp support: MUP UNC paths and ECP delivery, FsRtl/Rtl exports, reparse-point and junction handling, and recovery when a file-system server is killed (the terminating-thread APC deadlock fix).
#### Graphics
Mesa llvmpipe/lavapipe + Vulkan loader (amd64), virtio-gpu 2D XDDM driver, wined3d machine-wide configuration.
#### Setup, services and shell
SCM failure actions, bitness-independent service status, real surrogate/RPCSS context rundown, default-browser chooser and `UserChoice` handling, `.lnk` property-store persistence, jump-list COM classes, optional-features CPL.

## Bug fixes

242 changes: one line for each of the 236 branches merged into Nitro main and each of 6 small changes committed directly on main since `nitro-2026.10-4`, grouped by area (click an area to open it). Security-related fixes are described generically on purpose. This is the delta of this release only; it includes everything from `nitro-2026.10-4` (whose section is below). The weekly upstream ReactOS sync (0036d5334c8) is not listed here.

<details><summary>Application compatibility (Chrome, Claude Desktop, Firefox) (34 fixes)</summary>

- advapi32: Chrome enterprise MSI installs run silently; the service-control protocol is now bitness-independent for 32-bit services. ([c783084710a](https://github.com/nitroos-org/reactos/commit/c783084710a2ee3bf7935d3a44754479341aa456))
- advapi32: GetFirmwareType + SystemBootEnvironmentInformation + AddConditionalAce ([8c15c304902](https://github.com/nitroos-org/reactos/commit/8c15c304902155a6d115843a4a4a42cd84ec7a97))
- boot bootdata: ship 32-bit cfgmgr32, avrt, credui in SysWOW64 (Firefox 158 x86 starts) ([5217dc8d9d0](https://github.com/nitroos-org/reactos/commit/5217dc8d9d00a4bd71d79f9480d964efcaa9bbe7))
- boot bootdata: ship 32-bit oledlg.dll in SysWOW64 ([200cf391e58](https://github.com/nitroos-org/reactos/commit/200cf391e58bd6d5bdeca4cf39323dbe864dc10f))
- browserchooser: first-login default-browser chooser ([243fc91265a](https://github.com/nitroos-org/reactos/commit/243fc91265af543318c3540b4f4e3ef88733e083))
- browserchooser: don't block unattended setup on the chooser ([ba1f2a51a17](https://github.com/nitroos-org/reactos/commit/ba1f2a51a17dfe6a249c7b6111e222dd0da98dd3))
- browserchooser: wait for network before RAPPS Firefox install ([fd161017941](https://github.com/nitroos-org/reactos/commit/fd161017941c2d18b8c498bf7b56e5c693617374))
- combase: COM surrogate: review fixes for dead-server retry, external locks and reference tracking at disconnect. ([7a1cec5a965](https://github.com/nitroos-org/reactos/commit/7a1cec5a96565a89a569961932f8a3173d9f2ba2))
- DLLHOST: real COM surrogate (was a stub): /Processid:{CLSID}, hosts the in-proc server; shipped in SysWOW64 too ([7632937a1f2](https://github.com/nitroos-org/reactos/commit/7632937a1f238046db08c781fb8408e9fa6ea7e5))
- featmgr: Feature manager: add a 'claude-desktop' catalog entry that downloads Anthropic's official package at install time (checksum-verified). ([d2637c3b88f](https://github.com/nitroos-org/reactos/commit/d2637c3b88f76051d45e5f86f1fa3231fb928ccf))
- kernel32: honour PROC_THREAD_ATTRIBUTE_JOB_LIST (Chrome sandbox registered-wait leak) ([31fcd2ead00](https://github.com/nitroos-org/reactos/commit/31fcd2ead006c9ea1086e81ee65cc2f1203a8b4d))
- kernel32: PowerShell 7 runs: XState/CONTEXT_EX context API, IL-only AnyCPU assembly loading, FlushProcessWriteBuffers, FindNLSStringEx and locale fixes. ([ef0a0af93ae](https://github.com/nitroos-org/reactos/commit/ef0a0af93aed4db4fafd94fdf0cad7e0233664ea))
- kernel32/ntdll: a crashed process terminates without running DLL detach or atexit code, as Windows does; fixes Firefox freezing after a GPU-process crash. ([607836aada2](https://github.com/nitroos-org/reactos/commit/607836aada22cf19e76930b02e5b386c480eabf8))
- kernelbase: fix Chrome renderer 'Aw, Snap' crashes: QueryUnbiasedInterruptTimePrecise now resolves in the locked-down renderer ([7dd216cf820](https://github.com/nitroos-org/reactos/commit/7dd216cf820d97a46989d83e5684d50230fcb65c))
- msafd: msafd WSARecvMsg (Chrome QUIC works) ([26ed0cd40be](https://github.com/nitroos-org/reactos/commit/26ed0cd40be43689b783416775800f498fd30ff4))
- npfs: record the pipe server process ID and implement GetNamedPipeServerProcessId. ([31ef7501f8d](https://github.com/nitroos-org/reactos/commit/31ef7501f8d62072a3d2edce29667d6be568c882))
- NtNotifyChangeKey: NtNotifyChangeKey resets the caller's event when arming a request, fixing a Chrome omnibox busy loop. ([6cbe625b8ab](https://github.com/nitroos-org/reactos/commit/6cbe625b8ab880c3441865917de17e7490c0478f))
- ntoskrnl config: Implement registry change notification (RegNotifyChangeKeyValue/NtNotifyChangeKey), including the WoW64 thunk. ([fd0898cf566](https://github.com/nitroos-org/reactos/commit/fd0898cf566a79715c5c1a602cb2f08fb5b5834c))
- ntoskrnl ex: Terminate the SystemProcessInformation list correctly, fixing a Firefox about:support crash. ([deae7cf6e5c](https://github.com/nitroos-org/reactos/commit/deae7cf6e5ca517852e7f5d92a635778bd0044db))
- rpcrt4: Chrome 156 installs, paints and browses with no flags; default policy selects software compositing, plus supporting WoW64 and RPC fixes. ([35cef67c493](https://github.com/nitroos-org/reactos/commit/35cef67c49351c3c3f2838b4bd2c71096c57fc41))
- RPCSS: RPCSS and COM: purge a dead surrogate's class registrations and retry dead-server activation with a fresh launch. ([cfcbf5f8cba](https://github.com/nitroos-org/reactos/commit/cfcbf5f8cba22413ffce2f48659d8e4000383c30))
- rtl: fix a sandboxed-browser content-process crash (Firefox 128 renders with the sandbox on) ([e8b88d0afc8](https://github.com/nitroos-org/reactos/commit/e8b88d0afc8831d8e36b63d268df9e19767b267e))
- rtl: registered-wait callbacks are wrapped in SEH so cleanup always runs and an exception cannot leak a wait. ([da636fca9f9](https://github.com/nitroos-org/reactos/commit/da636fca9f9f796e9b80f33d458c6b316571b6b1))
- rtl: registered-wait callbacks run in the pool as Windows (oracle-measured semantics) ([85ed5249d4b](https://github.com/nitroos-org/reactos/commit/85ed5249d4bc92228de331cbef40b3016ddc9e7e))
- rtl: registered waits share wait threads, up to 63 waits to a thread ([b69d22e2da4](https://github.com/nitroos-org/reactos/commit/b69d22e2da42d6fb66673aaef1ce4677f1e14343))
- rtl: registered waits no longer use the capped worker pool; they run on their own wait threads. ([eca063879b3](https://github.com/nitroos-org/reactos/commit/eca063879b3d32a84967eb46c62cbf61a92ce536))
- SHELL32: ShellExecute/AssocQuery honour the user's default-browser choice for URL protocols; browser chooser gains /settings ([39fbf2bd787](https://github.com/nitroos-org/reactos/commit/39fbf2bd787f674598ed0200e6e83624774170da))
- win32k: SC_MAXIMIZE on a hidden top-level window maximizes it without showing it (Chrome --start-maximized). ([fabb257e3df](https://github.com/nitroos-org/reactos/commit/fabb257e3dfeccefaa4c55051fe535879f2f6b57))
- win32k: non-interactive desktop heap now matches Windows, fixing Chrome updater and dllhost DLL-init failures. ([6837ee878dc](https://github.com/nitroos-org/reactos/commit/6837ee878dcd103daa15c85ce23012be50ccbce6))
- win32ss user: SC_MAXIMIZE/SC_MINIMIZE are no-ops when already in that state (Windows); revert keep-hidden ([b56fbda2f2a](https://github.com/nitroos-org/reactos/commit/b56fbda2f2ae7a1873c26d6c2c9ffd672c971c0a))
- wined3d: read machine-wide Direct3D settings when the per-user value is absent, so every user gets a painting Claude window. ([e3fe00c267a](https://github.com/nitroos-org/reactos/commit/e3fe00c267ae3e12250314477fae02cf0b0e3303))
- winmm: timeGetTime always reads interrupt time as Windows does; it stepped backwards and crashed Chromium. ([7bb2ab20134](https://github.com/nitroos-org/reactos/commit/7bb2ab2013480bbcd87ee5010f64fbc95b84e0bd))
- wow64: 32-bit Chromium-style sandboxes work under WoW64 (Firefox 32-bit renders at the default sandbox) ([f455dc3d462](https://github.com/nitroos-org/reactos/commit/f455dc3d462fff7632542c310060345d921ecb97))
- ws2_32: implement GetAddrInfoExW/FreeAddrInfoEx(W) + fix GetAddrInfoW AI_CANONNAME heap under-alloc ([7f835d77b23](https://github.com/nitroos-org/reactos/commit/7f835d77b232615984470c3d398deaf81ec284c9))

</details>

<details><summary>Windows 10 identity and NT6/Win8+ parity (29 fixes)</summary>

- afd: afd.sys accepts both NT5 and NT6 AFD_CREATE_PACKET layouts ([00ec0eb4971](https://github.com/nitroos-org/reactos/commit/00ec0eb49717f1fa9bd30585e03f1426b1d0f453))
- appcompat: appshim and apphelp: Win8 and later conformance. ([f2e3d7fc4ac](https://github.com/nitroos-org/reactos/commit/f2e3d7fc4ac452661b6c3d494cc04a60a7c995f8))
- boot bootdata: Flip main to the Windows 10 identity by default. ([7605b5c9813](https://github.com/nitroos-org/reactos/commit/7605b5c98130520403fc1970821e877e6026ee1f))
- boot bootdata: Add the VC++ runtime registry keys and ucrtbase version information. ([5c4581a31bf](https://github.com/nitroos-org/reactos/commit/5c4581a31bf1c2b2adcd17d10e81a7f6672efcd2))
- include: Make the Windows 10 identity data (version strings and registry values) consistent. ([0e34518569f](https://github.com/nitroos-org/reactos/commit/0e34518569f4004e520a9dc1bd7e5417dd012ab7))
- kernelbase: implement the AppContainer SID and moniker mapping APIs as Windows does. ([0ccd81a148d](https://github.com/nitroos-org/reactos/commit/0ccd81a148d13e2caf64047e5d9e76b2013652f1))
- kernelbase: forward ~720 kernelbase.dll exports to kernel32 ([f44d5b597b0](https://github.com/nitroos-org/reactos/commit/f44d5b597b0647c8f66fd9cb0e1aca0397e99485))
- kernelbase: build a real import library so shlwapi and vbscript load kernelbase.dll statically. ([24184568504](https://github.com/nitroos-org/reactos/commit/241845685040c1bf9b8ed68ab42c89cc04e2eee2))
- msvcrt: Executive, process, memory, I/O and CRT: 36 Windows 10 conformance fixes. ([cefc93b26a3](https://github.com/nitroos-org/reactos/commit/cefc93b26a38e4368f9e3bfb7922062de07c93dd))
- npfs: cache the Vista-or-later check at driver entry and add a prefix-shadow regression test. ([cbb067edbfa](https://github.com/nitroos-org/reactos/commit/cbb067edbfa7de79115d8c00115364b6fb211506))
- npfs: Vista and later named-pipe semantics. ([b3c3631e1ac](https://github.com/nitroos-org/reactos/commit/b3c3631e1ac411717d5f42ffdeee4aae3a07e71d))
- ntdll: Windows 10 object-manager parity. ([7cedf53f358](https://github.com/nitroos-org/reactos/commit/7cedf53f358eec5422e45fec32f8f5ec9b9e3251))
- ntdll: Pick the highest supported-OS version a manifest declares at or below Windows 7, so Burn/WiX installers no longer fail. ([4ff58178197](https://github.com/nitroos-org/reactos/commit/4ff5817819792fcd70517da563cef8ce2ce95a33))
- ntdll: RtlGetNtVersionNumbers honors effective process version ([2ebe6db0fc1](https://github.com/nitroos-org/reactos/commit/2ebe6db0fc188ebcaa0e3d0ee4e5c6461582b2c3))
- ntoskrnl ex: NtSetSystemInformation and SetWindowPlacement: NT 6.1+ parity. ([d54919563b4](https://github.com/nitroos-org/reactos/commit/d54919563b42b33b18e7050b04871c8dd2648b24))
- ntoskrnl ex: RtlCaptureStackBackTrace NULL buffer, Win10 NtClose of pseudo handles, ExRaiseHardError unknown options ([27178a636e4](https://github.com/nitroos-org/reactos/commit/27178a636e4dd38a23723836f83b96059f68d6db))
- ntoskrnl kd64: NtQuery/SetDebugFilterState default mask for out-of-range ComponentId ([997f709de32](https://github.com/nitroos-org/reactos/commit/997f709de3246be11d593cb05c07b538504d202a))
- ntoskrnl mm: section creation and map-view validation as Windows 8+/10 ([8f55b0bb2b0](https://github.com/nitroos-org/reactos/commit/8f55b0bb2b0f103980c75ac1d585239f8108992b))
- ntoskrnl mm: ntoskrnl mm: return plain STATUS_INVALID_PARAMETER for an invalid ZeroBits value at Windows 10. ([f0abb540e39](https://github.com/nitroos-org/reactos/commit/f0abb540e394756e5c39be502d9e3eac3a575ce5))
- ntoskrnl se: NtQueryInformationToken(TokenHasRestrictions) ([70e62f360d1](https://github.com/nitroos-org/reactos/commit/70e62f360d1e68b95c2d0275bece0b4168a7e12c))
- ntoskrnl se: Implement the TokenElevation and TokenElevationType token information classes with Windows semantics. ([f4709241c60](https://github.com/nitroos-org/reactos/commit/f4709241c60cf0065f9d1c0a68591bf65c6b1bfd))
- shell32: CIDLData empty-GetData status + comment nits ([3be9b0eacf5](https://github.com/nitroos-org/reactos/commit/3be9b0eacf5691f01848bd83f224efbf80d4e4b3))
- shell32: NT6+ behaviours. ([39db2208da8](https://github.com/nitroos-org/reactos/commit/39db2208da8c73bb63bc4a88a26eb326c8cf3c8f))
- shlwapi: fix string-function crashes (parser and CRT streamout). ([d527453c843](https://github.com/nitroos-org/reactos/commit/d527453c843cb61b0ec81ad1f743cf709d49dc01))
- user32: fix InternalGetWindowIcon, CopyImage stretching and a non-client-size result. ([ed9c762b93c](https://github.com/nitroos-org/reactos/commit/ed9c762b93cea6d9c9243804ff01654f4206e0da))
- user32: gate five Win8 pointer exports at 0x601 and document ChangeWindowMessageFilterEx behaviour. ([007f31a74a5](https://github.com/nitroos-org/reactos/commit/007f31a74a53ba9f5da2a4124ecba340588c0582))
- WideCharToMultiByte: Vista and later UTF-8 semantics, plus NLS fixes. ([3ce1faee3c6](https://github.com/nitroos-org/reactos/commit/3ce1faee3c60dcbc2bb076a5922ffa896d917415))
- win32ss user: user32 and win32k: Vista to Win8 window, class and character-handling parity, version-gated. ([5acaebcaf8d](https://github.com/nitroos-org/reactos/commit/5acaebcaf8d6434f273518f21886905ed228effa))
- win32ss user: Win8 pointer/input/window-helper user32 exports (0x601 floor) ([ecd015a35a6](https://github.com/nitroos-org/reactos/commit/ecd015a35a6b48e69fbc903cf0c93c700d14dc75))

</details>

<details><summary>Optional Features / feature manager (7 fixes)</summary>

- featmgr: Optional Features / addon manager (first slice) ([06ad7ec9d10](https://github.com/nitroos-org/reactos/commit/06ad7ec9d10558dd103896bdda3c576826132750))
- featmgr: optfeatures two-tier tabs + Install/Enable/Disable/Uninstall + state/guards ([c44075866fa](https://github.com/nitroos-org/reactos/commit/c44075866fa9392db2dd9bfceff0b68cf4695714))
- featmgr: featmgr dependency-aware disable + real uninstall + queryable state + CLI filters ([70136914b1e](https://github.com/nitroos-org/reactos/commit/70136914b1e1426e87c446dea08d7f5e4c4088be))
- featmgr: /import-rapps converter + software-tier schema/state/install ([29e60150044](https://github.com/nitroos-org/reactos/commit/29e60150044d05a45835ae47cd10ee51ce56f93b))
- featmgr: lavapipe GPU pack as an installable Optional Feature ([342b42976f4](https://github.com/nitroos-org/reactos/commit/342b42976f4a78dc7e3606ac93f687678099aed4))
- featmgr: WinFsp as a functional OS-feature addon ([c3c52e04970](https://github.com/nitroos-org/reactos/commit/c3c52e04970af0a485e716db22a58ed11cfe86d7))
- optionalfeatures: Optional Features in Control Panel (optionalfeatures.cpl + appwiz hook) + Windows-native features dialog ([98686a78674](https://github.com/nitroos-org/reactos/commit/98686a78674c96092fbc36d9f021beac127142fa))

</details>

<details><summary>Graphics (Mesa, lavapipe, Vulkan, virtio-gpu) (6 fixes)</summary>

- 3rdparty: lavapipe/llvmpipe as the default GPU (amd64) ([e718b3cd68e](https://github.com/nitroos-org/reactos/commit/e718b3cd68ee601550a6b021eafa85a6e85d2eee))
- 3rdparty: Ship Mesa softpipe as the default OpenGL driver and add llvmpipe and lavapipe Vulkan as an optional image component. ([0d301733f35](https://github.com/nitroos-org/reactos/commit/0d301733f35a25f23d7ffe051df654f846ede604))
- 3rdparty: Ship the in-box Khronos Vulkan loader (v1.4.366), dispatching to llvmpipe/lavapipe. ([0a9736f882d](https://github.com/nitroos-org/reactos/commit/0a9736f882d4c0ac8281896c755509f9d4aeeb1e))
- drivers: fix ([70d1b523c8d](https://github.com/nitroos-org/reactos/commit/70d1b523c8d8e1eb865406b59f8198f68d544952))
- featmgr: featmgr Removable flag; lavapipe-pack non-removable base component ([4540d5d6e54](https://github.com/nitroos-org/reactos/commit/4540d5d6e544a888c75967f48dba039c862886d5))
- win32ss drivers: Add a virtio-gpu 2D display driver (XDDM miniport) that works with the stock framebuffer driver. ([da04826afcc](https://github.com/nitroos-org/reactos/commit/da04826afcc338f5dee594c9cce09eb936435b1b))

</details>

<details><summary>Kernel: Ke, HAL and amd64 (11 fixes)</summary>

- HAL: take the TSC frequency from the hypervisor when it reports one (guest clock drift fix; <=0.004% under heavy load) ([cfa6f71705f](https://github.com/nitroos-org/reactos/commit/cfa6f71705fc79affa6148ed9e2eb4f29b0cab71))
- KD: no time-slip DPC before debugger init, and KdSystemDebugControl is inactive without a debugger. ([12c30bcbf14](https://github.com/nitroos-org/reactos/commit/12c30bcbf14b1b848cc478a5561f6e41fdd36c26))
- KDBG: thread attach and backtrace now work on amd64 and stop safely on bogus frames. ([08ada49d0d2](https://github.com/nitroos-org/reactos/commit/08ada49d0d2afb46b827e8f6f76842a5d29d1b90))
- Ke: spin on a busy ExInterlocked lock with the caller's interrupt state, fixing an IPI deadlock. ([085c7098311](https://github.com/nitroos-org/reactos/commit/085c7098311292eb98f236efc43bd965526797b7))
- ntoskrnl kd64: !gdi.* KDBG commands print through KDBG and no longer hang ([db7ef607da1](https://github.com/nitroos-org/reactos/commit/db7ef607da1bb883d457d989d19185f91281e902))
- ntoskrnl ke: tolerate repeated and simultaneous NMIs while the debugger freezes processors ([271f83b4fb3](https://github.com/nitroos-org/reactos/commit/271f83b4fb35f226b3b609e2556b57f3e31194d9))
- ntoskrnl ke: fix debugger freeze hangs when NMIs arrive during a session on amd64 SMP ([615b10d55e8](https://github.com/nitroos-org/reactos/commit/615b10d55e8b5a11c571729c0b267902334ea930))
- ntoskrnl ke: NMI grace window calibrated, separate grace-drop counter, port guard, KeFreezeNmiDpc test ([6208ac3bcd7](https://github.com/nitroos-org/reactos/commit/6208ac3bcd7595a5cc87d58c506257945d1413a5))
- ntoskrnl ke: Set the bugcheck-callback checksum as Windows does, so non-Reason bugcheck callbacks run. ([d48aeca4aa1](https://github.com/nitroos-org/reactos/commit/d48aeca4aa1850857009d4af9e37739e9e7e27e1))
- ntoskrnl ke: AtDpcLevel spinlock IRQL checks only on checked builds, as Windows ([28a8220c554](https://github.com/nitroos-org/reactos/commit/28a8220c554188da26f84ac3700010c314dffa5b))
- win32ss user: win32k registers its KDBG callback once (DriverEntry) ([ee2a10fc5ff](https://github.com/nitroos-org/reactos/commit/ee2a10fc5ffbd13752b4f4d1d15c4778c0c5072a))

</details>

<details><summary>Kernel: Mm and Cc (6 fixes)</summary>

- cc: fix a race on duplicate buffer-control blocks taking an exclusive pin. ([849db3bac95](https://github.com/nitroos-org/reactos/commit/849db3bac954d4adace5981f2cd12c829e524380))
- cc: CcPinMappedData no longer unpins a NULL buffer-control block. ([84f17b87891](https://github.com/nitroos-org/reactos/commit/84f17b8789146c07b8776cb1b5f49b7f9e037732))
- ntoskrnl cc: fix two regressions from earlier hardening (cache-manager reference count, message-queue callback leak) ([f9ec3197a60](https://github.com/nitroos-org/reactos/commit/f9ec3197a60f1ba996235e02ed9ec487390b319b))
- ntoskrnl cc: serialize Cc BCB PinCount under BcbSpinLock ([f57ab4c50ac](https://github.com/nitroos-org/reactos/commit/f57ab4c50ace0890b0b5be8fcb1037538d7e23b1))
- ntoskrnl mm: Memory manager: commit only what RAM and pageable memory can back, so runaway apps fail allocations instead of crashing the guest. ([224390a00e2](https://github.com/nitroos-org/reactos/commit/224390a00e2488d507ebc15c6b8a5b8b35181641))
- ntoskrnl mm: allow owner reprotect of PEB/TEB NoChange VADs ([bc5e07ac90c](https://github.com/nitroos-org/reactos/commit/bc5e07ac90c7a9edbed127ce25469b0a3ef1ebda))

</details>

<details><summary>Kernel: Ob, Se, Ps, Ex and registry (8 fixes)</summary>

- advapi32: RegDeleteTree(hKey, "") keeps the key handle open as on Windows; fixes PowerShell Remove-Item -Recurse on registry keys. ([be196deddb7](https://github.com/nitroos-org/reactos/commit/be196deddb7be3730ea1aa5cf3822aac5f0e11cf))
- NtFilterToken: SIDs to disable now become deny-only as on Windows. ([28b13e31eb2](https://github.com/nitroos-org/reactos/commit/28b13e31eb232eab0e0508eaa3fa498e9994a70e))
- ntoskrnl config: implement NtOpenKeyEx / ZwOpenKeyEx ([0c3249c2299](https://github.com/nitroos-org/reactos/commit/0c3249c229940d30ffacb624607a5a124328797c))
- ntoskrnl ex: add NOHANDLECACHE boot option as a handle-cache kill-switch ([c4c7cedf479](https://github.com/nitroos-org/reactos/commit/c4c7cedf479cc3690f47ed5990803fec99436b26))
- ntoskrnl include: implement NtQueryInformationProcess(ProcessHandleTable) ([52b2ec398a9](https://github.com/nitroos-org/reactos/commit/52b2ec398a9f9fa7b718e4d4300080624dad182c))
- ntoskrnl ob: Restore Windows DuplicateHandle access-widening semantics (corrects a 2026.10-4 regression) and apply security descriptors given at creation. ([f514b1afe11](https://github.com/nitroos-org/reactos/commit/f514b1afe11dfa69fc345612bd8bd0c148653e32))
- ntoskrnl ps: PspCreateThread no longer wipes the process granted-access mask ([d3687656b8d](https://github.com/nitroos-org/reactos/commit/d3687656b8d1db5f1ff0eac63385cb5be477f197))
- PipGetDriverTagPriority: validate hive-supplied driver group-order data instead of asserting (hardening) ([e0871a89792](https://github.com/nitroos-org/reactos/commit/e0871a89792cff7f51fd43e882d95c649bf7ddf9))

</details>

<details><summary>I/O manager and file-system libraries (11 fixes)</summary>

- I/O: limit a single MDL to 64 MB on 32-bit systems (restores Windows behaviour for large unbuffered writes on i386; 64-bit unchanged). ([71b0d80ee81](https://github.com/nitroos-org/reactos/commit/71b0d80ee81d5427eb460136e11324dd2c711b5b))
- kernel32: CreateFile makes a directory for POSIX+DIRECTORY+CREATE_NEW ([8f17dce29c8](https://github.com/nitroos-org/reactos/commit/8f17dce29c8b551a733b0286aeac17cd37a81c50))
- msi: 1/2): 32-bit MSI custom actions via WoW64 CA server + reparse-point FSCTL passthrough ([5a15e7673c4](https://github.com/nitroos-org/reactos/commit/5a15e7673c4cffc138ea7f0822550ec632f49d87))
- mup: WinFsp UNC paths + ECP delivery ([d24582ebe9e](https://github.com/nitroos-org/reactos/commit/d24582ebe9e8703b32116f435cf4567f0346af9a))
- ntoskrnl fsrtl: WinFsp enablement (kernel/Rtl exports) — WinFsp mounts ([75ebde4a688](https://github.com/nitroos-org/reactos/commit/75ebde4a68857b59a9891a10f598c9662f41051d))
- ntoskrnl io: Cancel a process's port-only requests when it closes its last handle. ([354a3fecc14](https://github.com/nitroos-org/reactos/commit/354a3fecc14aadb8bdcc1bbed80cd4e697d1664e))
- ntoskrnl io: keep a disabled device's node so it can be enabled again ([d265af14616](https://github.com/nitroos-org/reactos/commit/d265af14616b3ac987b30704793804829f846370))
- PnP: a disabled device stays disabled across reboot, and state changes require an administrator. ([9dfc9efc68e](https://github.com/nitroos-org/reactos/commit/9dfc9efc68e99c0a9ddbe19f3dddd89864e1d179))
- PnP: read the driver tag priority from the correct GroupOrderList key. ([2f0d6b50d0e](https://github.com/nitroos-org/reactos/commit/2f0d6b50d0e4ac0f81dfc82ddec1326f60387ebe))
- tests: add an ntfsng reparse-point routing regression test. ([ea137543c13](https://github.com/nitroos-org/reactos/commit/ea137543c1392e78882d176275c486fe59f7144f))
- WinFsp: alert a terminating thread out of an alertable wait so its exit APC runs, fixing a hang when a file-system server is killed. ([a0e34195281](https://github.com/nitroos-org/reactos/commit/a0e34195281933d14281f06e1b0e644bf14fe438))

</details>

<details><summary>win32k, GDI and USER (16 fixes)</summary>

- tests: positive-control tests and logging for the message-handling hardening. ([1d4abd09ad5](https://github.com/nitroos-org/reactos/commit/1d4abd09ad5aa279c36c662c20e120143add29fc))
- win32k: fix a memory-safety bug in hook-chain teardown ([e855f0a5c48](https://github.com/nitroos-org/reactos/commit/e855f0a5c485036db60799f245e1aa568169df75))
- win32k: fix a memory-safety bug in hook installation ([a98f19b446c](https://github.com/nitroos-org/reactos/commit/a98f19b446cc8a19e0daac9691dbbd81018d4364))
- win32k: validate window-position message parameters at the syscall boundary ([b207c4f4f35](https://github.com/nitroos-org/reactos/commit/b207c4f4f354598490e86f97fc2b08ce4dee8a72))
- win32k: menu state hygiene on destroy and focus tracking ([4c8b1be1d4e](https://github.com/nitroos-org/reactos/commit/4c8b1be1d4ee59b46977f960b523707c8db628ee))
- win32k: menu, hook and class hardening ([f78f862089b](https://github.com/nitroos-org/reactos/commit/f78f862089b3df23c7e6f49d197dda501f467985))
- win32k: fix a scroll-bar subclassing regression introduced by the hardening ([60e7287ae62](https://github.com/nitroos-org/reactos/commit/60e7287ae62e06139082dc6b32d44791c38830ef))
- win32k: return NULL instead of a bogus pointer when scroll-bar data is missing; callers already handle NULL. ([8230a926926](https://github.com/nitroos-org/reactos/commit/8230a926926872a621da9f0f322d83858ed8980b))
- win32k: fix a memory-safety bug in message-queue teardown on thread exit. ([371bfe68589](https://github.com/nitroos-org/reactos/commit/371bfe68589de0f69199dbc81897928918c0fb91))
- win32k: security hardening of internal window-message handling (local-privilege class) ([926dde795bf](https://github.com/nitroos-org/reactos/commit/926dde795bfbd04e64b642e24d36cb661afcb062))
- win32k: harden user-pointer handling in message and callback paths ([cce177b56f5](https://github.com/nitroos-org/reactos/commit/cce177b56f5a66f7a98623555a0de11c05c8da32))
- win32k: further hardening of window-procedure dispatch and menu data ([a0b5c28f73c](https://github.com/nitroos-org/reactos/commit/a0b5c28f73cb70383f2c1c3ade1d7b9166ed8fa8))
- win32ss user: deliver cross-thread SendNotifyMessage after sender exits ([1543ea89788](https://github.com/nitroos-org/reactos/commit/1543ea897881a23e987d129e8ff65fda5355e523))
- win32ss user: restore desktop DT_GWL_* slots (B6 regression) + winpos parent-lifetime ([8c8c30d9791](https://github.com/nitroos-org/reactos/commit/8c8c30d9791917889c2b97eeb580ca48fd563810))
- win32ss user: SPI_GETFOREGROUNDLOCKTIMEOUT defaults to 200000 ([5601463dd0d](https://github.com/nitroos-org/reactos/commit/5601463dd0d1443126acc0ab5fad33e54f399f3c))
- wow64: Hardening batch across win32k and system DLLs. ([f51f8c06cce](https://github.com/nitroos-org/reactos/commit/f51f8c06cceef2507e1912d204018bce2964abe8))

</details>

<details><summary>Console and csrss (1 fix)</summary>

- kernel32: GUI processes get NULL standard handles instead of stale ones, and USESTDHANDLES without inheritance gives NULL; ArtCraft Launcher installs apps. ([301a087b4c5](https://github.com/nitroos-org/reactos/commit/301a087b4c518b88991481efa7802b47a6cda345))

</details>

<details><summary>WoW64 (16 fixes)</summary>

- boot bootdata: Ship the 32-bit schannel.dll in SysWOW64 so 32-bit applications get working TLS under WoW64. ([108701fa77f](https://github.com/nitroos-org/reactos/commit/108701fa77f706e6e7e2fbbe29e7f0562217dff2))
- boot bootdata: Register 15 more 32-bit COM DLLs and ship extra 32-bit DLLs, so 32-bit installers find their COM classes. ([a303fcc13ff](https://github.com/nitroos-org/reactos/commit/a303fcc13ffb7a740149fc3eefc5d718d61356e3))
- boot bootdata: ship pdh/msdmo/d3d9/ddraw/wmvcore in SysWOW64 ([fe7c237e652](https://github.com/nitroos-org/reactos/commit/fe7c237e652a930bf60da800006352f0156224e2))
- boot bootdata: Ship the 32-bit hid.dll in SysWOW64; 32-bit user32 tests now run under WoW64. ([6d283e4e3d1](https://github.com/nitroos-org/reactos/commit/6d283e4e3d1415ad38d9b60588dbfa27f9c9cf47))
- msafd: WoW64 ConnectEx (SUPER_CONNECT), AcceptEx short remote-address length → WSAEFAULT ([62acc7c3533](https://github.com/nitroos-org/reactos/commit/62acc7c3533f8faceb16a77540b3bf7abe3603ca))
- wow64: WoW64 IOCTL_AFD_RECV_DATAGRAM thunk ([464928835c2](https://github.com/nitroos-org/reactos/commit/464928835c2c972f6eb31518c95d203495eae3ef))
- wow64: SysWOW64 games/media DLLs + WoW64 ConsolepAttach ([ae59ef23baa](https://github.com/nitroos-org/reactos/commit/ae59ef23baa61dee4fdb5482592fed51412843ec))
- wow64: thunk ConsolepFree/GetConsoleWindow/GetProcessList ([e96d7451c96](https://github.com/nitroos-org/reactos/commit/e96d7451c96dc2b3d6281cd1b98d19add5018b69))
- wow64: WoW64 AcceptEx (SUPER_ACCEPT) and AFD connect-data thunks; native-size GET_CONTEXT ([653ee21742b](https://github.com/nitroos-org/reactos/commit/653ee21742b476d5b8b28e60e943e67270cbe8b6))
- wow64: translate LPC to the LSA authentication port so LogonUser works in 32-bit processes ([2663fac46e3](https://github.com/nitroos-org/reactos/commit/2663fac46e3e5f54f1d52e8ea8551b95aad0f07b))
- WoW64: support logon sessions, MSV1_0 password change and policy notifications for 32-bit processes. ([75b801cf5f8](https://github.com/nitroos-org/reactos/commit/75b801cf5f8decab71793a64461e65f42b4d02e2))
- wow64: WoW64 thunk for NtOpenKeyEx ([fb9f562f339](https://github.com/nitroos-org/reactos/commit/fb9f562f33946cf531c4071fc498f8c02b0368a8))
- WoW64: use 64-bit-wide NtUser callback tables in the 32-bit guest so 32-bit apps get window-procedure stubs like native. ([2b2deb75e7d](https://github.com/nitroos-org/reactos/commit/2b2deb75e7d01b2d952a6b78abef349941eec680))
- wow64: WoW64 P0 syscall thunks (ObjectTypeInformation, AFD send-datagram/get-context, FsFullSize) ([124cfbb6522](https://github.com/nitroos-org/reactos/commit/124cfbb6522bd7ebc0a5fed1f573b60bd80d933c))
- wow64: WoW64 P1 thunk batch (6 verified) ([d8d01fd13d3](https://github.com/nitroos-org/reactos/commit/d8d01fd13d3e7206973b674e31c5ccad97706266))
- wow64: WoW64 P2 trivia thunks (6 verified) ([f1c63dcd1ab](https://github.com/nitroos-org/reactos/commit/f1c63dcd1ab85c0f2983248454ab7b0935b3c49c))

</details>

<details><summary>Networking (40 fixes)</summary>

- AFD: AcceptEx error paths release their buffers and locked pages ([89f15489bc6](https://github.com/nitroos-org/reactos/commit/89f15489bc63af3524911f8c9759b105ead67c50))
- AFD: fix a memory-safety bug on a failed local-address query ([95e7dde5971](https://github.com/nitroos-org/reactos/commit/95e7dde59710cd08a9ce19cd20fdf6321dff08f7))
- AFD: validate output buffers and accept-state handling (hardening) ([df756200873](https://github.com/nitroos-org/reactos/commit/df75620087318454dfca08d7f5982878f84c26c3))
- afd: SO_ERROR after a refused connect as on Windows ([6c816f3d05f](https://github.com/nitroos-org/reactos/commit/6c816f3d05feaa7991224e67c70a5f2a55ff91b3))
- AFD: defensive request validation (hardening). ([e429a3f7d07](https://github.com/nitroos-org/reactos/commit/e429a3f7d07b896693c47c14a21451a046f32db3))
- afd: per-datagram completion + close-waits-all + stub-transport tests ([3ebf636efd3](https://github.com/nitroos-org/reactos/commit/3ebf636efd35e85fa6c0ce86b9f4406b41635f04))
- afd: don't bugcheck on unbound raw datagram sendto ([03c5a77e8c7](https://github.com/nitroos-org/reactos/commit/03c5a77e8c7d9bf4b31f6ea7f6a1c36f223db3d8))
- afd: no-ARP source query, Windows UDP connect/FIONREAD/event semantics ([f58d0b7c0d0](https://github.com/nitroos-org/reactos/commit/f58d0b7c0d0ffa9803fa2b511cb5f883fa8fd62f))
- afd: deliver zero-length UDP datagrams; getsockname after a UDP connect reports the route interface ([515a0816ed2](https://github.com/nitroos-org/reactos/commit/515a0816ed26265d1a18aded6b89cb1c613cab55))
- afd: keep the implicit local binding after a refused connect ([75216b1b406](https://github.com/nitroos-org/reactos/commit/75216b1b406f83a6ffa0cd75bce08e5ef916bc61))
- afd: WSARecvMsg IP_PKTINFO control data, MSG_CTRUNC, truncated datagram byte count ([1409d1a6e05](https://github.com/nitroos-org/reactos/commit/1409d1a6e054c493e6843e8cfa36cc8980dc70cc))
- iphlpapi: Vista interface and unicast address tables ([b72a6598503](https://github.com/nitroos-org/reactos/commit/b72a65985031a3fe7329f05bfb10d96ef1eec84d))
- iphlpapi: add NotifyIpInterfaceChange, NotifyUnicastIpAddressChange and NotifyRouteChange2 with route-change notification. ([9cd2cf8b520](https://github.com/nitroos-org/reactos/commit/9cd2cf8b520ec7f451f5a3a0742a260419c57faf))
- iphlpapi: module lifetime, route key, old tcpip backoff, per-file cap, NotifyRouteChange, WoW64 route ioctl ([e88b0528ac2](https://github.com/nitroos-org/reactos/commit/e88b0528ac229de975a481875a3a280ada8ddfde))
- msafd: SO_RCVBUF and SO_SNDBUF getsockopt return what was set, with no clamping of the caller's value. ([352f42cf08a](https://github.com/nitroos-org/reactos/commit/352f42cf08a824f5ed0e7e940bca3eacaaccb917))
- msafd: reject a negative option length in setsockopt with WSAEFAULT, and extend the receive-buffer tests. ([7ce78b00452](https://github.com/nitroos-org/reactos/commit/7ce78b00452cc7eab0c3c8c07b2f217c5c8bca2a))
- mswsock: NLA Winsock namespace provider + rnr NULL-class fix + WsNqLookupServiceBegin DNS-regression fix ([631ecbf27be](https://github.com/nitroos-org/reactos/commit/631ecbf27be3f71ff6f5d950d073d160b0cdc5ef))
- NDIS: stop raising IRQL over the whole miniport worker, which faulted on paged pool; a regression from an earlier change. ([025318b1f38](https://github.com/nitroos-org/reactos/commit/025318b1f38c4ad6febda5ee8e563ff3dfee0570))
- NDIS: abort pended requests on halt, remove and reset, and preallocate the per-adapter work item. ([2d79fdcb3e8](https://github.com/nitroos-org/reactos/commit/2d79fdcb3e8c052556ff37a450a31522bc73f727))
- ndis: tcpip bind-failure teardown, NDIS fails transfers at halt, ndisuio write length ([14f84490680](https://github.com/nitroos-org/reactos/commit/14f844906801341cabd72309cc46354902d191d0))
- NDIS: on adapter remove or stop, halt the miniport first and then unbind every protocol with reference-counted bindings. ([e2a3a4317ef](https://github.com/nitroos-org/reactos/commit/e2a3a4317ef5f51454a8a517bfd9e0879614d888))
- NDIS: allow only one request at a time per miniport, as on Windows, and make each tcpip NDIS call wait on its own event. ([73ef1bd6738](https://github.com/nitroos-org/reactos/commit/73ef1bd6738f4d508f4871026a96b890bd6e1c63))
- NDIS: fix a hang where a miniport reset waited behind the very request it aborted, and add a fake-miniport test driver. ([ae0e2cebf4b](https://github.com/nitroos-org/reactos/commit/ae0e2cebf4be0b2a67c09d64650c6e78b1d351bf))
- ndisuio: ndisuio send/read/transfer lifetime, NDIS transfer/reset references ([8eff58c78a3](https://github.com/nitroos-org/reactos/commit/8eff58c78a3e96a64c57e3bca3f9231a5a3ffc2b))
- schannel: report the Windows context attributes and answer the ALPN query with "none" (fixes git over HTTPS and Scoop bucket add). ([57ec3a5521c](https://github.com/nitroos-org/reactos/commit/57ec3a5521c0b2fb3067dc0c213092f5a8346a16))
- schannel: first SCH_CREDENTIALS credential support and test coverage (reworked in the updater-safe change listed with it). ([f13b71626a0](https://github.com/nitroos-org/reactos/commit/f13b71626a08725920ed751d98148af7411be484))
- schannel: accept SCH_CREDENTIALS credentials by translating them to the existing credential path, so .NET 8 and PowerShell 7 HTTPS work; keeps the proven TLS data path (fixes intermittent Google updater crashes during Chrome MSI installs). ([9535680b025](https://github.com/nitroos-org/reactos/commit/9535680b025308171246ee07885231249f1a6f18))
- schannel: report untrusted issuer ahead of expiry ([2ee6ddbec6e](https://github.com/nitroos-org/reactos/commit/2ee6ddbec6e672f44703dda254acc79008af7cf8))
- tcpip: serialize looped UDP delivery (fixes datagram drop/recvfrom-hang race) ([b4ab1129898](https://github.com/nitroos-org/reactos/commit/b4ab1129898bbfcdd7082fe4b2fa92a64c6b848f))
- tcpip: NotifyAddrChange and CancelIPChangeNotify now signal on IPv4 address, interface and link changes. ([25ad69e6a49](https://github.com/nitroos-org/reactos/commit/25ad69e6a49c21b5630c1c74c8ba2f28e8e22dff))
- tcpip: validate untrusted network-supplied lengths in the ARP/neighbor code (memory-safety hardening) ([81cc1d95900](https://github.com/nitroos-org/reactos/commit/81cc1d95900eaf73453215336daeb0dc17419e62))
- tcpip: reference-count IP interfaces and neighbour entries, and fix a bucket-lock deadlock and a route-table overrun. ([0ff193b5767](https://github.com/nitroos-org/reactos/commit/0ff193b5767089b0d2e808162128957880944c9d))
- winhttp: surface specific TLS cert error ([1dadf4d4de8](https://github.com/nitroos-org/reactos/commit/1dadf4d4de872d06e4f81a48b1d89e6e0654c720))
- Winsock: WSAEnumNameSpaceProviders returns a valid list again (crashed with the new NLA provider); DNS provider registered under the DNS namespace. ([dee4bd5ca39](https://github.com/nitroos-org/reactos/commit/dee4bd5ca39357706726d1ae67ac6127d5c79c49))
- ws2_32: GetAddrInfoExW overlapped lookups complete on a worker thread as on Windows, fixing .NET and PowerShell 7 hostname hangs. ([1c797601e00](https://github.com/nitroos-org/reactos/commit/1c797601e00eaefd9b4853ccd24a33b122e47beb))
- ws2_32: GetAddrInfoW now fails with WSANOTINITIALISED outside WSAStartup/WSACleanup instead of returning success. ([fbc328ab04e](https://github.com/nitroos-org/reactos/commit/fbc328ab04e6a7c685aecab86f6ec8b5ca6e77e7))
- ws2_32: getservbyname and getservbyport now return the service alias list. ([c5df391d5cf](https://github.com/nitroos-org/reactos/commit/c5df391d5cf4b7071e5b663f51df788e75960b03))
- ws2_32: getaddrinfo accepts trailing whitespace after an IPv4 address, as inet_aton does. ([f40caa6f89b](https://github.com/nitroos-org/reactos/commit/f40caa6f89b56eb1510ba043c22670aaa1e4086b))
- ws2_32: select() accepts every timeout value Windows accepts; fixes git over HTTPS and Scoop bucket add. ([9e19e4735cc](https://github.com/nitroos-org/reactos/commit/9e19e4735ccd2c1334668aa211ec19f41b4a4b83))
- ws2_32: bind returns WSAEFAULT for a bad address and picks an ephemeral port for a TCP wildcard bind. ([3f272041d41](https://github.com/nitroos-org/reactos/commit/3f272041d41cd4edfc5f7df64c2d0d60b4ad6c45))

</details>

<details><summary>Storage, USB, PnP and drivers (1 fix)</summary>

- mouclass/kbdclass: serialize pending-IRP decisions under one spinlock, fixing input stalls under load. ([9fa5d159064](https://github.com/nitroos-org/reactos/commit/9fa5d159064639f58cf4dea434a4b85451ee4c07))

</details>

<details><summary>Shell, explorer and common controls (5 fixes)</summary>

- shell: fix an AssocQueryString/AssocQueryKey crash at the NT6 identity and add NT6 parity. ([29df196f682](https://github.com/nitroos-org/reactos/commit/29df196f6821871e11dfe2702c6f15435866b364))
- shell: don't ASSERT/double-append on dir of a UNC share root ([aafc5fd1b16](https://github.com/nitroos-org/reactos/commit/aafc5fd1b1652b2a6a456f70820ad7aab4f46919))
- shell32: review fixes for shell-link property-store handling, including safer block replacement and parsing. ([79da1aec295](https://github.com/nitroos-org/reactos/commit/79da1aec295743847fedcedec4ef12fa5e1e4c93))
- shell32: add the jump-list COM classes, fixing the 'Failed to begin Jump List transaction' error in Electron apps. ([d89a1851529](https://github.com/nitroos-org/reactos/commit/d89a1851529ff913cf2410a414e12941bed4ce3a))
- shell32: shell links now persist property-store values in the .lnk file. ([0d095a75f83](https://github.com/nitroos-org/reactos/commit/0d095a75f8378d0c3972c51112ba39b3df29d46a))

</details>

<details><summary>Setup and boot (1 fix)</summary>

- rapps: Feature manager: live software-tier install round trip and silent mode for the rapps installer. ([424831fff92](https://github.com/nitroos-org/reactos/commit/424831fff9275b6f449adaaefef28e05fa14f9a0))

</details>

<details><summary>Printing (1 fix)</summary>

- win32ss printing: fix a memory-safety bug when deleting a printer port with jobs in flight ([5ad363d33be](https://github.com/nitroos-org/reactos/commit/5ad363d33beeabcfe87381536747b89ef579a6b7))

</details>

<details><summary>Services, security and profiles (5 fixes)</summary>

- netapi32: NetLocalGroupGetMembers heap corruption, empty-alias and NetUserDel SAM fixes ([3badb842dac](https://github.com/nitroos-org/reactos/commit/3badb842dac68719ce503c65e7501ca94b4a52c8))
- samsrv: NetUserDel does not fail for a domain without alias members ([1fa71fd6ab3](https://github.com/nitroos-org/reactos/commit/1fa71fd6ab36034c04297a34a868461afce6f960))
- Services: use a 32-bit cookie as the service status handle so WoW64 services work and unknown handles fail cleanly. ([7eace4e9e1a](https://github.com/nitroos-org/reactos/commit/7eace4e9e1a030e7185f246c8e1e8ed1c3d3e09e))
- services: Service failure actions: review fixes for services deleted or shut down while an action is pending. ([e41e57fa739](https://github.com/nitroos-org/reactos/commit/e41e57fa73967d73337b690d5028be982095768f))
- services: The service control manager now runs failure actions (restart, run command, reboot) with delays and a reset period. ([ee353e7b5e9](https://github.com/nitroos-org/reactos/commit/ee353e7b5e92954063edd69acc96a0702949d090))

</details>

<details><summary>User-mode system DLLs (11 fixes)</summary>

- kernel32: WriteProcessMemory keeps execute permission on executable ranges, fixing a self-patching regression. ([678c39705c1](https://github.com/nitroos-org/reactos/commit/678c39705c14d959d09f4408bc2cc0b3c3a26043))
- kernel32: implement Boundary Descriptor / Private Namespace family ([2dfd2e6d1d7](https://github.com/nitroos-org/reactos/commit/2dfd2e6d1d7823ed0d111cb4b726b622a6a08bda))
- kernel32: LCMapStringEx sort keys and LCMAP_HASH now work, fixing .NET culture-aware hashing (PowerShell 7 jobs, CLIXML). ([2dc1b9dc1e0](https://github.com/nitroos-org/reactos/commit/2dc1b9dc1e07d3e4056e7495cceb96094ff702df))
- kernel32: Correct WriteProcessMemory comments and test expectations and add a check that writes never gain execute permission. ([1840711a0b2](https://github.com/nitroos-org/reactos/commit/1840711a0b2ee83af1a5c1f3d83f52b2c9287768))
- kernel32/ntdll: implement the XState and CONTEXT_EX context APIs, which PowerShell 7 and CoreCLR need. ([3ede716e4f8](https://github.com/nitroos-org/reactos/commit/3ede716e4f8cbb64d28d1adbf04c8b4ee585d20b))
- msvcrt: export wcstok_s at 0x502, fixing the native NT 5.2 full-tree link. ([e2940f0f076](https://github.com/nitroos-org/reactos/commit/e2940f0f0769fed73d517f8485ed5bd367c4b318))
- ntdll: Version-gated Vista to Win10 API parity fixes that keep NT 5.2 behaviour safe. ([5e7c04653c5](https://github.com/nitroos-org/reactos/commit/5e7c04653c5d4e3b0657d990d5e105c517626c40))
- rtl: activation-context manifest probe reads only the headers and resources it needs (hardening) ([b6671bf92c5](https://github.com/nitroos-org/reactos/commit/b6671bf92c512e4948e39ba8b73355afd37c8bfb))
- rtl: activation-context manifest probe: bound the PE resource-directory walk (hardening) ([df15091dee3](https://github.com/nitroos-org/reactos/commit/df15091dee32ed9313e3188c8a69131e453658a5))
- rtl: the thread pool injects worker threads gradually like Windows (one per CPU, then about one per 160 ms); long-running work gets a thread at once. ([712a32490b8](https://github.com/nitroos-org/reactos/commit/712a32490b8be58c0cb9af2132fb8e1a675c89cd))
- ucrtbase: Implement the ucrtbase lrint family, which crashed codec and audio callers, and make log2 exact for powers of two. ([eecba8ed7d1](https://github.com/nitroos-org/reactos/commit/eecba8ed7d1b64fe931fc32cd17943bad9802bc6))

</details>

<details><summary>Browser, COM and Wine imports (9 fixes)</summary>

- 3rdparty: enable ChaCha20-Poly1305 client cipher suites ([057f375a4df](https://github.com/nitroos-org/reactos/commit/057f375a4dfecbcce502abe19ede3e0cea73fdab))
- cmake: ndfapi.dll Network Diagnostic Framework (17 impl + 7 stubs) ([a6ab370e260](https://github.com/nitroos-org/reactos/commit/a6ab370e26010d30fd4786d415785f34829a9ec1))
- cmake: wer.dll Windows Error Reporting (9 impl + stubs) ([7ca94078a52](https://github.com/nitroos-org/reactos/commit/7ca94078a52089e2cdb8ff09b36989306583b3a5))
- cmake: wevtapi.dll Windows Event Log API (36 impl, Wine 11.19) ([9cd46ace112](https://github.com/nitroos-org/reactos/commit/9cd46ace1124aa4e6c3b995df256bcb08dc634f1))
- mscoree: Groundwork for hosting the Microsoft CLR; .NET Framework apps still do not run (see Limitations). ([49fed9726af](https://github.com/nitroos-org/reactos/commit/49fed9726affd9c69f487d75e8dc4e4d8130a912))
- prntvpt: Add prntvpt.dll (from Wine) and a windows.data.pdf.dll stub, so WordCraft starts. ([35ab2e47b03](https://github.com/nitroos-org/reactos/commit/35ab2e47b0302cb0e2d42228ecb28c59d5f2e11d))
- taskschd: Task Scheduler 2.0: taskschd.dll from Wine, the schedsvc service and triggers; the Chrome auto-update task runs. ([a1802f9ac3d](https://github.com/nitroos-org/reactos/commit/a1802f9ac3def66d155f5da7f9e511a46d231e34))
- tbs: tbs.dll TPM Base Services (fail-like-Windows without TPM) ([7ae40fdcaf7](https://github.com/nitroos-org/reactos/commit/7ae40fdcaf7fa701c9ffc8591afa21ee6180e2ee))
- urlmon: end a protocol on its apartment thread when a handoff cannot be posted. ([8fe5f7f3409](https://github.com/nitroos-org/reactos/commit/8fe5f7f3409502c30181c4611388799777bbc889))

</details>

<details><summary>Applications and tools (5 fixes)</summary>

- appcompat: Application shims may now set only an allowlist of process-parameter flags. ([27d7948466c](https://github.com/nitroos-org/reactos/commit/27d7948466cd02a3ac8ea1de5666c18449b6d00a))
- cmdutils: robocopy.exe implemented; unblocks the Scoop installer. ([194c804ff30](https://github.com/nitroos-org/reactos/commit/194c804ff30be96aac04878502bd92189659654a))
- featmgr: Feature manager: center the Control Panel dialog and fetch the online catalog. ([0cb026648bc](https://github.com/nitroos-org/reactos/commit/0cb026648bc108cbe166abd5a4af40789cc466e6))
- featmgr: Feature manager: add a 'powershell-7' entry that installs the official 7.4.22 MSI (SHA-256 verified); explorer re-reads the environment on change. ([d191031a1e1](https://github.com/nitroos-org/reactos/commit/d191031a1e180e064bc3bfcfd5a03d7da18d3f8a))
- optionalfeatures: Optional Features: license-clean in-tree icon for the Control Panel applet. ([0facf99debe](https://github.com/nitroos-org/reactos/commit/0facf99debeb67b95fa8e01947dd4d20e29785a6))

</details>

<details><summary>Build, toolchain and API surface (1 fix)</summary>

- tools: host-native ex/handle.c stress harness ([9eb6838f926](https://github.com/nitroos-org/reactos/commit/9eb6838f926eed3b10e8e6d718982f1f5eb24bf3))

</details>

<details><summary>Tests only (18 fixes)</summary>

- tests: drop a duplicate AFD packet typedef that broke the ENABLE_ROSTESTS build. ([167c280c8a9](https://github.com/nitroos-org/reactos/commit/167c280c8a9754c344148a6165e3f5cac675f891))
- tests: cover the handoff of a worker's reference when posting fails or the apartment ends. ([2a7ca0e24e9](https://github.com/nitroos-org/reactos/commit/2a7ca0e24e9de614538a8be18ec4309630e75920))
- tests: run the AFD accept-state, connect-options and output-probe tests under WoW64 too. ([4c1ae8e9254](https://github.com/nitroos-org/reactos/commit/4c1ae8e925476e04cd07949e279c85c5573ad4d6))
- tests: stronger regression tests for the window-procedure hardening. ([73ec4062994](https://github.com/nitroos-org/reactos/commit/73ec40629946faa7ed7823fdfe82e9038334e74d))
- tests: add a ws2_32 test that opens many sockets. ([bbcfd8fbd50](https://github.com/nitroos-org/reactos/commit/bbcfd8fbd50f33849c6e23fdd1938b577ada5f29))
- tests: positive and boundary cases for mapping section views. ([ef65da08dbd](https://github.com/nitroos-org/reactos/commit/ef65da08dbdca3ce65036ca8d364ae6f2a11cfd2))
- tests: resolve Vista-and-later APIs at run time so the tests link at 0x502. ([530b21f00ee](https://github.com/nitroos-org/reactos/commit/530b21f00ee3d649ac547ae52c384fefd9f71303))
- tests: map ObTypes expectations to Windows 10 NTDDI levels. ([69d5a21f6f2](https://github.com/nitroos-org/reactos/commit/69d5a21f6f20cb02b598c43c049a5f81112424f2))
- tests: Register upstream's NtUser PFN test with ReactOS-aware expectations. ([4c30242f216](https://github.com/nitroos-org/reactos/commit/4c30242f216deb7ef35ca7006087f94e6e648e88))
- tests: adapt the NtKeyedEvent and ZeroBits tests to Windows 10 behaviour. ([c63526185d0](https://github.com/nitroos-org/reactos/commit/c63526185d0833ceb37337a332a02c41a77c1fcc))
- tests: regression tests for DuplicateHandle on read-only sections. ([267cc9e1666](https://github.com/nitroos-org/reactos/commit/267cc9e166660233a7e70bbfb5e39a4e51707a72))
- tests: Add a test showing that the mscoreei.dll load failure is its own precondition, not a loader bug. ([134bef162d8](https://github.com/nitroos-org/reactos/commit/134bef162d8f7a6b3bbed478e9d6801a3f7f50a3))
- tests: Test fix: the ws2_32 close test binds to an ephemeral port instead of a fixed one. ([0ee2a246784](https://github.com/nitroos-org/reactos/commit/0ee2a246784c107c07ed9e0c2cf4802ec64ec6dc))
- tests: guard a NULL gethostbyname result in the ws2_32 test helper. ([8ac4e723ba6](https://github.com/nitroos-org/reactos/commit/8ac4e723ba6ad2f199baba248d9e83632ca8a470))
- tests: add fmod/fmodf tests for msvcrt and ucrtbase. ([8f2782b4521](https://github.com/nitroos-org/reactos/commit/8f2782b4521136087fd31e6247c2a461ce05729a))
- tests: add a TokenLogonSid test under WoW64. ([44a2b7636a9](https://github.com/nitroos-org/reactos/commit/44a2b7636a9d7281e994e2b37b954d2772d57c4c))
- tests: add a kernel test for the ExInterlocked/IPI deadlock that is safe in the default suite. ([1b42b09e7fd](https://github.com/nitroos-org/reactos/commit/1b42b09e7fd434e34a88ae23dc2f156500ffa9f9))
- tests: add kernel and Winsock tests for dynamic worker-thread growth and pending-I/O teardown. ([982b59e68bb](https://github.com/nitroos-org/reactos/commit/982b59e68bbb7d0e480fbda0e3807288c8507d03))

</details>

### Limitations
- **Chrome runs with software rendering only.** There is no DirectComposition (`dcomp.dll`) and no hardware GPU acceleration; Claude Desktop uses its per-app software renderer configuration. Direct3D/DXGI windowed present over the display driver is not supported.
- **32-bit MFC applications fail at their first window** (WoW64 cross-process global-hook gap, `WIN32K-global-hooks-cross-process`); other 32-bit apps are unaffected.
- **Memory commit is capped at roughly physical RAM** until private memory becomes pageable (working-set trimming and a modified-page writer are not implemented). Size VMs accordingly; **Firefox 128 x64 thrashes when it reaches the cap.**
- **.NET Framework 4.x managed applications still do not run** (`mscoree` is the Wine/Mono implementation; no Microsoft CLR host). PowerShell 7 (CoreCLR) is a separate path and works.
- Extended CPU state (YMM/AVX-512) does not round-trip through `GetThreadContext`/`SetThreadContext` (the user-mode XState API reports it supported; the kernel does not save it).
- **Known open security hardening items, local-privilege class.** A set of local hardening items remains open (including enforcement of some access-control checks in local services and the registry, and the remaining medium/low findings from our internal audits). They require local access to the machine. This is alpha-quality software: do not expose it to untrusted local users or networks.
- Reverse DNS lookups via `getnameinfo` / `gethostbyaddr` fail (WSAHOST_NOT_FOUND) even though `nslookup` resolves them; pre-existing.
- **An 8 GB VM uses only about 3 GB of RAM** (memory above 4 GB is not used yet; fix in progress).
- **DeckCraft does not start** (it needs DirectX 12 only).
- **WMI / CIM cmdlets** in PowerShell 7 are not included yet.
- `attrib /L` is missing (Scoop's installers print "Invalid parameter format - /L" but complete).
- Double-clicking the stock PowerShell MSI shows a WMF message; install PowerShell 7 with `featmgr /install powershell-7` instead.
- GetSystemMetrics reports no mouse (`SM_MOUSEPRESENT` = 0) even though the mouse works; inherited from upstream ReactOS's input-device rework. Apps that check for a mouse may behave as if none is attached.
- WoW64 is amd64 only. Firefox ESR 128 and Firefox 158 are the tested versions (newer versions are expected to work but are untested); the 64-bit sandbox process starts but its restrictions are not fully enforced.
- Carried forward from earlier releases: some 32-bit applications leave redraw artifacts when dragged; everything in upstream ReactOS's own list of known issues also applies.
- **Resolved since 2026.10-4:** the `DuplicateHandle` access-widening regression is corrected; Firefox 32-bit now renders at the default sandbox; end-to-end HTTP browsing works in Chrome.

### Changes since reactos-nitro 2026.10-4
New upstream base `e46f4bb1a1e` (weekly sync #4). This release makes Windows 10 the default identity and adds Chrome, Claude Desktop, Firefox 158/32-bit-at-default-sandbox, a usable PowerShell 7 and Scoop support, Task Scheduler 2.0, the feature manager, Mesa/lavapipe graphics, the guest-clock and memory-commit fixes, a large WoW64/networking/kernel fix batch (242 changes listed above) and a security hardening batch. Shipped as the replayed 52-topic patch series on the new base.


## reactos-nitro 2026.10-4

**Tagged `nitro-2026.10-4`** (2026-10-24) at fork `main` [`be9d31b1b9a`](https://github.com/nitroos-org/reactos/commit/be9d31b1b9a4dcdc3123026d15a3bab5c44c35ea). The app-compatibility release: **Claude Desktop (Electron/Chromium) now runs, renders, and connects to the live service on reactos-nitro**, on the same upstream base as 2026.10-2/-3, plus Firefox 32+64 side-by-side rendering and a kernel security/stability batch.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.10-4` → [`be9d31b1b9a`](https://github.com/nitroos-org/reactos/commit/be9d31b1b9a4dcdc3123026d15a3bab5c44c35ea) |
| ReactOS base | upstream [`f53b1d15601`](https://github.com/reactos/reactos/commit/f53b1d1560120c529763b18963fdee68f39118af) — unchanged from 2026.10-2/-3 |
| Patch set | Cumulative over-base patch `nitro-2026.10-4-over-f53b1d15601.cumulative.patch` (verified: apply on `f53b1d15601` → tree == REL_SHA, diff empty). 3232 commits (2440 non-merge) over upstream, same base as 2026.10-2/-3. Direct-main cut (no replayed topic stack this release). |
| Artifacts | amd64-with-WoW64 ISO, i386 ISO, source tarball, patch (sha256 below) |

| Artifact | Size | sha256 |
|---|---|---|
| reactos-nitro-2026.10-4-amd64-wow64-Release.iso | 550502400 | `dd47c83e75cedaf198c08a55bbea4fcaf2b4b45a5ce41bb1d25e88fa40363d36` |
| reactos-nitro-2026.10-4-i386-Release.iso | 500170752 | `3cf90c74d81509a715bec45aec7d6333218b536ed1955c781c3b62f3886b6aa7` |
| reactos-nitro-2026.10-4-src.tar.gz | 113864152 | `72d72c0a369966113224773e65df1cf58401e4534a082ffd1be64aa8509cc928` |
| nitro-2026.10-4-over-f53b1d15601.cumulative.patch | 44891396 | `14c141906570d7cb54731b4fb5e72e422cabc56ddddc0414c28fec045eb386e4` |

### Highlights
**Claude Desktop runs and renders on reactos-nitro** — the modern Electron/Chromium app class is unlocked. Stock Electron 37.6.0 / Chrome 138 installs (via the extracted app payload), launches, creates its GUI window, and paints its UI through Chromium's SkiaRenderer/GPU compositor over ANGLE→SwiftShader (pure-CPU). Reaching a painted window required a chain of Windows-correctness fixes across win32k, user32, ntdll and the Object Manager — each an app-agnostic multiplier that benefits the whole Electron/Chromium (and GL/D3D) class, not just Claude. Claude Desktop also **connects to the live claude.ai** — the login UI loads, Cloudflare challenge passes, HTTP/2 — over the guest's standard networking (Chromium's own TLS stack; no new OS crypto code required). Also in this release: **Firefox 158** UI + content sandbox (level 1), and **Firefox-ESR 32-bit and 64-bit rendering content side-by-side on a single amd64+WoW64 system** (T104: the WoW64 thread-handle regression that blanked the 32-bit broker is fixed), and a kernel **security batch** (a tcpip type-confusion/UAF regression fix and FsRtl change-notify use-after-free fixes). Gate: 4-config builds rc=0, both ISOs boot to desktop, reproducibility verified (rebased stack tree == main), T0 + targeted suites green. **Correction (post-release):** the full regression suite completed after this tag and found that one change in this release — the `ObDuplicateObject` handle-access change (T100) — is Windows-incorrect; see Limitations.

### What reactos-nitro adds on top of ReactOS
- **Modern Electron/Chromium rendering (Claude Desktop):** `GetDC(NULL)` screen DC now associates with the desktop window (ANGLE EGL display bring-up); Win8 pointer-input `user32` exports (Chromium delay-load); app-manifest OS-version honored in `GetVersion`/`RtlGetVersion` per-process (Crashpad handler spawn); `advapi32` `BuildSecurityDescriptorW/A` implemented + unprivileged mandatory-label set (Crashpad named-pipe SD); `ntdll` `RtlGetUnloadEventTraceEx` implemented + `RTL_UNLOAD_EVENT_TRACE` pointer-width (crashpad dump capture). (An `ObDuplicateObject` change for Chromium read-only shared-memory also shipped but is superseded — see Limitations.) Per-app config (SwiftShader ICD + `no3d`) ships with the Claude app. See the render recipe in the harness docs.
- **32-bit COM / MSXML (WoW64):** 32-bit `msxml3` shipped + registered in SysWOW64 so x86 `CoCreateInstance(DOMDocument30)` works on amd64 — unblocks a broad class of 32-bit installers/apps.
- **Firefox 158**: Win10 per-app identity + Win10 API surface + content-sandbox level 1 (64-bit UI renders). WoW64 Firefox-ESR 32-bit + 64-bit both launch with browser chrome + navigation; side-by-side *content* rendering is limited (broker/sandbox) and tracked under T86.
- **Security hardening:** tcpip `SET_INFORMATION_EX` entity type-check (fixes a non-admin kernel type-confusion/UAF regression); FsRtl change-notify cancel/cleanup races, lost-wakeup and a reuse-UAF closed; GDI `CreateDIBSection` size-math overflow guards. (The `ObDuplicateObject` handle-access change originally listed here is **withdrawn as a security fix** — it was over-broad and Windows-incorrect; see Limitations.)
- **Stability:** process-quota block-switch race (prevents a QUOTA_UNDERFLOW bugcheck); ramdisk AddDevice flag-mask fix; OOM test-hook stripped from Release kernels.

## Bug fixes

<details><summary>App compatibility — Electron/Chromium (Claude Desktop) (8 fixes)</summary>

- WIN32SS/NTUSER: `IntWindowFromDC` returns the desktop window for the windowless screen DC so ANGLE's `eglGetPlatformDisplay(GetDC(NULL))` succeeds — T96 ([437c7de7424](https://github.com/nitroos-org/reactos/commit/437c7de7424))
- WIN32SS/USER32: export Win8 pointer-input APIs (`GetPointerType`/`GetPointerDevice`/`GetPointerPenInfo`/`RegisterPointerDeviceNotifications`) so Chromium delay-load resolves — T100 ([44ce99c2dfd](https://github.com/nitroos-org/reactos/commit/44ce99c2dfd))
- NDK/RTL: `RTL_UNLOAD_EVENT_TRACE.SizeOfImage` pointer-wide (x64) so crashpad records the unloaded-module list — T100 ([64cea71224c](https://github.com/nitroos-org/reactos/commit/64cea71224c))
- NTOS:OB: `ObDuplicateObject` change for Chromium read-only shared-memory — ⚠️ **SUPERSEDED/INCORRECT:** this blanket-blocked user-mode handle-access widening, which is Windows-incorrect (Windows re-evaluates the object's security descriptor and grants when the DACL allows). It over-broadly broke legitimate `DuplicateHandle` elevation and is being corrected next release — T100 ([77bb7949b8d](https://github.com/nitroos-org/reactos/commit/77bb7949b8d)). See Limitations.
- KERNEL32/NTDLL: honor the app-manifest compatibility version in `GetVersion`/`RtlGetVersion` (per-process) so Crashpad's handler spawn succeeds — T94 ([58a90fb603b](https://github.com/nitroos-org/reactos/commit/58a90fb603b))
- ADVAPI32/NTOS:OB: implement `BuildSecurityDescriptorW/A` + allow an unprivileged process to set its own mandatory label, fixing Crashpad's named-pipe security descriptor — T90 ([c092b8f5038](https://github.com/nitroos-org/reactos/commit/c092b8f5038))
- NTDLL/RTL: implement `RtlGetUnloadEventTraceEx` (was a stub returning success without writing its out-pointers → AV in Vista+ callers) — T97 ([d315f811604](https://github.com/nitroos-org/reactos/commit/d315f811604))
- SYSWOW64/SYSSETUP: ship + register 32-bit `msxml3`/`libxslt` so x86 `CoCreateInstance(DOMDocument30)` works on amd64 — T93 ([0c5d91b1606](https://github.com/nitroos-org/reactos/commit/0c5d91b1606))
</details>

<details><summary>Firefox 158 / WoW64 (4 fixes)</summary>

- WOW64: `NtCreateThread` thunk clamps the returned guest handle's access to what the thread object grants (via `NtQueryObject`) instead of requesting `THREAD_ALL_ACCESS` verbatim — fixes WoW64 `CreateThread` failing (the thread generic mapping grants `0x1f0fff`, not `0x1fffff`, so the over-request was rejected), which had blanked 32-bit Firefox's Chromium broker init under WoW64. Enables FF32+FF64 side-by-side content render — T104 ([cd739717eaf](https://github.com/nitroos-org/reactos/commit/cd739717eaf))
- Shim-engine PAGE_READWRITE fix + Firefox 116+ per-app Win10 identity + `QueryUnbiasedInterruptTimePrecise`/`GetSystemCpuSetInformation`/`CM_Register_Notification` ([03f77e1dc84](https://github.com/nitroos-org/reactos/commit/03f77e1dc84))
- KERNEL32: validate+accept `CHILD_PROCESS_POLICY`/`COMPONENT_FILTER`/`JOB_LIST` proc-thread attributes ([41be7cf42c0](https://github.com/nitroos-org/reactos/commit/41be7cf42c0))
- NTOS:MM: `NtReadVirtualMemory` Windows partial-copy semantics (`STATUS_PARTIAL_COPY`) ([9b08b829477](https://github.com/nitroos-org/reactos/commit/9b08b829477))
</details>

<details><summary>Filesystems — FsRtl / ntfsng change-notify (3 fixes)</summary>

- ntfsng: change-notify torn-read race across rename (over-read into watcher output) + drop 64KB/watch alloc — T87 ([efdb9109733](https://github.com/nitroos-org/reactos/commit/efdb9109733))
- NTOS:FSRTL: change-notify cancel/cleanup unlink race + completed-IRP requeue + report-size cluster (bugcheck 0x139 negative control) — T88 ([0715ca13dce](https://github.com/nitroos-org/reactos/commit/0715ca13dce))
- NTOS:FSRTL: change-notify lost-wakeup + reuse-edge use-after-free — T98 ([424e479fc37](https://github.com/nitroos-org/reactos/commit/424e479fc37))
</details>

<details><summary>Networking (1 fix, security)</summary>

- tcpip: `SET/QUERY_INFORMATION_EX` ADDRESS_OBJECT/CONNECTION entity type-check + live reference — fixes a non-admin kernel type-confusion/pool-corruption/UAF regression — T89 ([34fb956b444](https://github.com/nitroos-org/reactos/commit/34fb956b444))
</details>

<details><summary>win32k GDI (1 fix)</summary>

- `DIB_CreateDIBSection` size-math made overflow-safe (64-bit pitch, checked alloc, reject bad dimensions) — T62 ([7016ac5f357](https://github.com/nitroos-org/reactos/commit/7016ac5f357))
</details>

<details><summary>Kernel — Ps / Mm (2 fixes)</summary>

- NTOS:PS: quota block-switch race vs lockless charges (epoch-quiesce; prevents a QUOTA_UNDERFLOW 0x21 bugcheck, Release-affecting) — T57 ([f83de5692f5](https://github.com/nitroos-org/reactos/commit/f83de5692f5))
- NTOS:MM: compile the `MmDbgTestOomRetryBound` test hook out of Release kernels (release-prep) — T61 ([d1b1077cba6](https://github.com/nitroos-org/reactos/commit/d1b1077cba6))
</details>

<details><summary>Drivers & toolchain (2 fixes)</summary>

- ramdisk: `RamdiskAddDevice` clears only `DO_DEVICE_INITIALIZING` (was wiping `DO_DIRECT_IO`/`DO_POWER_PAGABLE`) — T75 ([0e439e7d3e7](https://github.com/nitroos-org/reactos/commit/0e439e7d3e7))
- ADVAPI32: link at DLL 0x502 (guard the `RtlAddMandatoryAce` Vista+ dependency) — T95 ([51a81438119](https://github.com/nitroos-org/reactos/commit/51a81438119))
</details>

### Limitations
- **Claude render requires the per-app config** (SwiftShader ICD + `no3d` + ANGLE launch flags) that ships with the Claude app packaging; it is pure-CPU rendering (no GPU acceleration).
- **Firefox 32+64 side-by-side content render is verified via `file://`**, exercising the full broker → sandbox-target → content-process → renderer → JS pipeline on both browsers simultaneously. End-to-end `http` page fetch inside the test VMs is a current harness/network-profile limitation (not a product gap in the WoW64 broker fix) — live web browsing depends on the same guest networking that the `-5` runtime/crypto work addresses.
- .NET Framework 4.5 enablement is in progress (MSXML/32-bit-COM installer wall cleared this release; the CLR itself is not yet supported — tracked for `-5`).
- ⚠️ **Known regression — `ObDuplicateObject` (T100):** this release's `ObDuplicateObject` change blanket-blocks user-mode `DuplicateHandle` requests that widen access beyond the source handle. That is **Windows-incorrect** — Windows re-evaluates the object's security descriptor and grants the wider access when the DACL permits. As a result, legitimate DACL-granted handle-access elevation is broken in `-4` (surfaced by `NtOpenProcess`/token/handle-duplication tests, including Windows-validated ones). Headline apps (Claude Desktop, Firefox) are unaffected. The correct fix — re-evaluating the security descriptor Windows-style, while still preventing write-elevation of Chromium's restrictive-SD read-only sections — lands in `-5`. (Originally mis-described here as an elevation-of-privilege *fix*; it is not.)

### Changes since reactos-nitro 2026.10-3
Same upstream base. This release adds the Claude Desktop / Electron render chain (win32k/user32/ntdll/Ob), 32-bit MSXML COM, Firefox 158 + sandbox-L1, and a kernel security/stability batch (tcpip type-confusion regression, FsRtl notify UAFs, quota-switch bugcheck, GDI size-math, ramdisk flags; note the `ObDuplicateObject` change is superseded — see Limitations). Shipped as a cumulative over-base patch (3225 commits / 2436 non-merge over f53b1d15601) rather than a replayed topic stack (this window landed direct-to-main).

## reactos-nitro 2026.10-3

**Tagged `nitro-2026.10-3`** (2026-10-22) at fork `main` [`92f4586f849`](https://github.com/nitroos-org/reactos/commit/92f4586f849d3e5bdc2538ff1e9374136b865721). A large security, stability and SMP point release on the same upstream base as 2026.10-2.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.10-3` → [`92f4586f849`](https://github.com/nitroos-org/reactos/commit/92f4586f849d3e5bdc2538ff1e9374136b865721) |
| ReactOS base | upstream [`f53b1d15601`](https://github.com/reactos/reactos/commit/f53b1d1560120c529763b18963fdee68f39118af) (sync #3, 2026-10-20) — unchanged from 2026.10-2 |
| Patch series | 47 topic patches on `f53b1d15601` (`main-rebased-20261022` → `9eeefc87b93`); applied tree `63dc72d7479` (== main) |
| Artifacts | amd64-with-WoW64 ISO, i386 ISO, source tarball, patch series (sha256 below) |

| Artifact | sha256 |
|---|---|
| reactos-nitro-2026.10-3-amd64-wow64.iso | `98f19a091d271e7cd5689c162dd120fe94b3d7fffd6b5583659f8cf6839a572c` |
| reactos-nitro-2026.10-3-i386.iso | `afe05a0ed86c0fb965c165ef88a1a2f0a4e356c16a4c8a1ad4713a664d3fe65f` |
| reactos-nitro-2026.10-3-src.tar.xz | `5b82c65a880ac4744ed20ddba56346c35cee41055dd84c93f2ba1da4b0d7d29b` |
| reactos-nitro-2026.10-3-patch-series.tar.xz | `e6e46c5c02aeff4122bd0d4c85ab180bc06b34d74621d544033d77eb610f69f1` |

### Highlights
A broad security + stability + SMP release on the same base as 2026.10-2. Headline areas: a deep kernel/win32k security sweep (verified attack-surface seams in win32k GDI/USER capture, kernel streaming, AFD, mountmgr, keyboard/mouse class, dbgk/kd64, WoW64), non-admin TCP/UDP sockets, and two SMP throughput levers (per-CPU object-handle cache and per-CPU nonpaged pool). Gate: 4-config builds rc=0, both ISOs boot to desktop, reproducibility verified (rebased stack tree == main), and the T1 regression suite showed only known-flaky entries (0 attributable to this release).

### What reactos-nitro adds on top of ReactOS
- **Security sweep (Astra#2/#3 verified seams):** win32k GDI/USER user-pointer capture and size-math (`ExtEscape`, `CreateDIBSection` ppvBits, clipboard CF_DIB, menu/atom/icon/hook handlers); kernel-streaming user-buffer capture; AFD use-after-free / enum-events overflow / METHOD_NEITHER arbitrary-write / transport-address leak; mountmgr IOCTL validation; keyboard/mouse class pending-IRP handling; dbgk fault-under-mutex + kd64 physical R/W; WoW64 residual cross-process queries.
- **Non-admin networking (T66):** standard users can open `\Device\Tcp` and create/bind/listen/connect TCP plus UDP; privileged control (ARP/route/IP-address writes) stays admin-gated behind an explicit access check.
- **SMP:** per-CPU object-handle FirstFree cache (ABA-safe, kill-switch); per-CPU nonpaged pool descriptors; building on 2026.10-2's pool scaling.
- **Stability/robustness:** ramdisk I/O-range OOB guard; process-quota underflow and limited-quota fixes; bounded OOM fault retry; device query-remove/eject; a real-hardware FreeLdr video-mode fallback (boots where a passed-through/real VBIOS disagrees with INT 10h).

## Bug fixes

<details><summary>Kernel: Ke, HAL and amd64 (2 fixes)</summary>

- NTOS:KE/x64: do not copy undeclared exception parameters to user mode ([c2855982a39](https://github.com/nitroos-org/reactos/commit/c2855982a39))
- SDK/RTL: do not leave the user pointer in `Dest` when `ProbeAndCaptureUnicodeString` fails to allocate ([fa8a0c7a7db](https://github.com/nitroos-org/reactos/commit/fa8a0c7a7db))
</details>

<details><summary>Kernel: Mm and Cc (10 fixes)</summary>

- NTOS:MM: bound the `MmAccessFault` OOM retry taken under a held lock, so a low-memory fault can no longer spin forever ([fix/mm-mdl-oom-bounded](https://github.com/nitroos-org/reactos/commit/8267776f1825dcc46e362795c100c969176e34bf))
- NTOS:MM: enforce a copy-on-write-aware maximum protection for image views ([6c3f58ed7ed](https://github.com/nitroos-org/reactos/commit/6c3f58ed7ed))
- NTOS:MM: enforce the section maximum protection in `MmProtectSectionView` ([ef493c744eb](https://github.com/nitroos-org/reactos/commit/ef493c744eb))
- NTOS:MM: do not trust the user buffer header in `MemorySectionName` ([efc948abe40](https://github.com/nitroos-org/reactos/commit/efc948abe40))
- NTOS:MM: preserve both boundary pages in `MmZeroSegmentRange` (`CcZeroData`) ([059d9068f2f](https://github.com/nitroos-org/reactos/commit/059d9068f2f))
- NTOS:EX/MM: true per-processor nonpaged small-block pool lookaside lists ([8cbd43795e2](https://github.com/nitroos-org/reactos/commit/8cbd43795e2))
- NTOS:MM: per-descriptor nonpaged pool spinlock + descriptor array (slice 1/4) ([fc189f7bc18](https://github.com/nitroos-org/reactos/commit/fc189f7bc18))
- NTOS:MM: wire nonpaged pool per-descriptor selection + header `PoolIndex` (slices 2+3/4) ([a1d5be35d5b](https://github.com/nitroos-org/reactos/commit/a1d5be35d5b))
- NTOS:MM: activate per-CPU nonpaged pool descriptors (slice 4/4) ([aab06648164](https://github.com/nitroos-org/reactos/commit/aab06648164))
- NTOS:EX/MM: restore lookaside depth adjustment, make the page-walk check DBG-only ([c01821e7e04](https://github.com/nitroos-org/reactos/commit/c01821e7e04))
</details>

<details><summary>Kernel: Ob, Se, Ps, Ex and registry (14 fixes)</summary>

- NTOS:OB/EX: per-CPU object-handle `FirstFree` cache, ABA-safe, behind a kill-switch (SMP lever) ([fix/handle-percpu-cache](https://github.com/nitroos-org/reactos/commit/44b34bde1cb4eff496f71f35c14a76aaf9aaa3be))
- NTOS:PS: fix a process-quota underflow on a self-block switch ([fix/ps-quota-selfblock-underflow](https://github.com/nitroos-org/reactos/commit/bfe5e8b940bc3e9fb33f72ea5072272e9499f951))
- NTOS:OB: remove now-unused `Total` locals (fix i386 Debug `-Werror`) ([d461572b669](https://github.com/nitroos-org/reactos/commit/d461572b669))
- NTOS:OB: per-processor cache-line-padded object-type counters ([475b1853035](https://github.com/nitroos-org/reactos/commit/475b1853035))
- NTOS:PS: do not drop the process reference on quota-block allocation failure ([6f285d389ab](https://github.com/nitroos-org/reactos/commit/6f285d389ab))
- NTOS:PS: honor requested pool limits in `PspSetQuotaLimits` ([9b8fd94d56e](https://github.com/nitroos-org/reactos/commit/9b8fd94d56e))
- NTOS:PS: use the matching return threshold for paged and nonpaged pool quota ([e78f377052c](https://github.com/nitroos-org/reactos/commit/e78f377052c))
- NTOS:PS: fix a wild write and uninitialized quota block in the limited-quota path ([a5d8172e23c](https://github.com/nitroos-org/reactos/commit/a5d8172e23c))
- NTOS:PS: charge and return default-block pool quota without `PspQuotaLock` ([cc478a6962d](https://github.com/nitroos-org/reactos/commit/cc478a6962d))
- NTOS:EX: do not trust the output buffer in `SystemProcessInformation` ([a3a0524b2be](https://github.com/nitroos-org/reactos/commit/a3a0524b2be))
- NTOS:PS: reject a cross-process thread in `NtGetNextThread` ([a72b2cb8ee1](https://github.com/nitroos-org/reactos/commit/a72b2cb8ee1))
- NTOS:PS: probe the user TLS slot in `ThreadZeroTlsCell` ([32a31cbba77](https://github.com/nitroos-org/reactos/commit/32a31cbba77))
- NTOS:dbgk/kd64: fix a `SetInformation` fault taken under a mutex + the kd64 physical read/write command ([fix/kd64-dbgk-capture](https://github.com/nitroos-org/reactos/commit/8be3bf4b6a7e761bbccac47b98d614e769ca5b15))
- SDK:CMLIB: reject undersized/unaligned hive cells before linking them (registry) ([cfe545a521e](https://github.com/nitroos-org/reactos/commit/cfe545a521e))
</details>

<details><summary>I/O manager and file-system libraries (3 fixes)</summary>

- NTOS:IO: serialize PnP property-change events with the queue lock ([745246dd841](https://github.com/nitroos-org/reactos/commit/745246dd841))
- MSFS: probe and capture `ReadTimeout` in `FileMailslotSetInformation` ([214bd796cb1](https://github.com/nitroos-org/reactos/commit/214bd796cb1))
- NPFS: fix an output overflow and a PEPROCESS leak in `FSCTL_PIPE_QUERY_CLIENT_PROCESS` ([8bab9c5b36d](https://github.com/nitroos-org/reactos/commit/8bab9c5b36d))
</details>

<details><summary>win32k, GDI and USER (8 fixes)</summary>

- WIN32K:GDI: user-pointer capture and size-math hardening (Astra#2) ([fix/win32k-gdi-usercapture](https://github.com/nitroos-org/reactos/commit/0bc42fa3afce25319b05be838a47bc1766c856e0))
- WIN32K:GDI: `NtGdiCreateDIBSection` capture + `ppvBits` arbitrary-write fix ([fix/win32k-dibsection-capture](https://github.com/nitroos-org/reactos/commit/90f6d75990b47cc67c54afa317cba03e5f766a3b))
- WIN32K: clipboard CF_DIB size check + `FamInfo` NULL-init ([fix/win32k-clipboard-faminfo](https://github.com/nitroos-org/reactos/commit/8112aa606f4c6a9476b58a1f4f80277180ec7db1))
- WIN32K:USER: `NtUserGetAtomName` double-fetch ([fix/useratom-doublefetch](https://github.com/nitroos-org/reactos/commit/499b8487bd7602c03690c80226a8a18b137b69ca))
- WIN32K:USER: `NtUserGetIconInfo` probe + leak; `SetWindowsHookEx` `ModuleName.Length` OOB ([fix/ntuser-geticon-hook](https://github.com/nitroos-org/reactos/commit/0938fcc82440a5196104ae973002605a76567ec4))
- WIN32K:USER: `IntSetMenuInfo` kernel-pointer type-confusion EoP ([fix/menu-typeconfusion](https://github.com/nitroos-org/reactos/commit/b9ac8118a69d10b584966de921c9b6bfd3a1bfae))
- WIN32SS:NTUSER: `NtUserSetWindowWord` OOB write when `cbwndExtra < 2` (unsigned underflow) ([0aeb445daec](https://github.com/nitroos-org/reactos/commit/0aeb445daec))
- WIN32SS:ENG: reject an overflowing bitmap size in `SURFACE_AllocSurface` ([258179096ed](https://github.com/nitroos-org/reactos/commit/258179096ed))
</details>

<details><summary>WoW64 (2 fixes)</summary>

- WoW64: amd64 fibers + `NtQuerySystemInformationEx` + wow64 test crashes ([fix/wow64-fiber-threadexit](https://github.com/nitroos-org/reactos/commit/cfcc82290cb59c031c40a09be468391b493a88e8))
- WoW64: residual cross-process queries — `ProcessImageInformation`, `ThreadDescriptorTableEntry` ReturnLength, amd64 `Win32StartAddress` ([fix/wow64-residual-queries](https://github.com/nitroos-org/reactos/commit/ae88a070738a704844a15edb3c01a1e4a29a13cd))
</details>

<details><summary>Networking (4 fixes)</summary>

- AFD: window-size SET_INFO use-after-free + enum-events overflow + METHOD_NEITHER arbitrary-write + transport-address leak ([fix/afd-cluster](https://github.com/nitroos-org/reactos/commit/09c310fbc8bc2e5292dccada6adc1490c157c1ad))
- AFD: `AfdAccept` length + requestor-mode checks, `LockBuffers` probe, `AfdCreateSocket` EA over-read ([fix/afd-input-validation](https://github.com/nitroos-org/reactos/commit/52c66667ac3776306e261fc7400151ea69a30e98))
- TCP/IP: non-admin TCP/UDP via an Everyone ACE + an explicit control-access gate for privileged requests ([fix/tcp-nonadmin-dacl](https://github.com/nitroos-org/reactos/commit/6d1cf318108fddd8f11a6162b304294f98e0b86f))
- Network: time-bound the receive DPC so one pass cannot hold DISPATCH_LEVEL for seconds ([47b12cdea20](https://github.com/nitroos-org/reactos/commit/47b12cdea20))
</details>

<details><summary>Audio and multimedia (1 fix)</summary>

- KS (kernel streaming): user-buffer capture — method/property/event double-fetch + type-confusion ([fix/ks-userbuffer-capture](https://github.com/nitroos-org/reactos/commit/53adfb2fadadf0e9d1a67a77c736cff5b01034a6))
</details>

<details><summary>Storage, USB, PnP and drivers (4 fixes)</summary>

- mountmgr: IOCTL input validation ([fix/mountmgr-p1-ioctl-validation](https://github.com/nitroos-org/reactos/commit/701bb72d90524a2d0fa546f12dafebcf7284f22c))
- ramdisk: `RamdiskReadWrite` OOB guard + NULL-MDL / uninit-relations / self-deadlock / loader-block / PnP-IRP fixes ([fix/ramdisk-native-bundle](https://github.com/nitroos-org/reactos/commit/91a039cb373ff4190693db851f468d2a2b99cf93))
- kbdclass/mouclass: a second read no longer orphans a pending IRP ([fix/kbdmou-pendingirp](https://github.com/nitroos-org/reactos/commit/3732b730437d1958aaf6c6b0e58f1844c24cb73a))
- PnP: device query-remove / eject / disable / uninstall, with correct veto (`CR_REMOVE_VETOED`) ([unit/queryremove](https://github.com/nitroos-org/reactos/commit/34d861c96fb6a1aa29c749a08543c1e495a95611))
</details>

<details><summary>Setup and boot (1 fix)</summary>

- FreeLdr: do not assert on a BDA-vs-INT-10h video-mode mismatch, so it boots on real hardware / a passed-through GPU VBIOS ([fix/freeldr-pcvideo-bda](https://github.com/nitroos-org/reactos/commit/743b3ae0f9b2453c0d9dc55e34a8ed8375c3185c))
</details>

<details><summary>Browser, COM and Wine imports (1 fix)</summary>

- MSHTML: do not re-set an unchanged link media, fixing an IE hang and runaway memory on `loadCSS` pages ([b8fc159f5ca](https://github.com/nitroos-org/reactos/commit/b8fc159f5ca))
</details>

<details><summary>Tests only (6 fixes)</summary>

- kmtest: fix a `PsQuotaLimitedTrim` double-eval that tripped a teardown ASSERT (test-only) ([fix/quota-trim-bugcheck](https://github.com/nitroos-org/reactos/commit/1f283a97d74648cfcddf38729052a53897f56073))
- KMTESTS: `PsQuotaLimited` tests for private quota blocks ([a80df7f7dc4](https://github.com/nitroos-org/reactos/commit/a80df7f7dc4))
- MSFS_APITEST: `FileMailslotSetInformation` contract test ([4d9acd1d170](https://github.com/nitroos-org/reactos/commit/4d9acd1d170))
- NPFS_APITEST: `FSCTL_PIPE_QUERY_CLIENT_PROCESS` contract test ([e85e6df6324](https://github.com/nitroos-org/reactos/commit/e85e6df6324))
- NTDLL_APITEST: `SystemProcessInformation` image-name and fault tests ([ee26d6920f0](https://github.com/nitroos-org/reactos/commit/ee26d6920f0))
- NTDLL_APITEST: `NtQueryVirtualMemory` `MemorySectionName` tests ([9a261367d2a](https://github.com/nitroos-org/reactos/commit/9a261367d2a))
</details>

### Limitations
- 32-bit Firefox renders blank at the default sandbox (WoW64 sandbox limitation).
- APIC HAL: single I/O-APIC, active-high; MADT polarity overrides not honored (real-hardware risk; QEMU-tolerated).
- `accept()` returns `WSAEACCES` for all users — no inbound TCP servers yet; outbound/client TCP works.
- Cross-process `WriteProcessMemory`/`VirtualProtectEx` into a remote process's image data sections fails — a side-effect of the W^X image-protection hardening in this release (breaks sandboxed Chromium/Electron children and code injectors; the hardening is kept, the remote-write path is fixed in a follow-up).
- OS identity is `5.2.3790` (Server 2003); applications that require Windows 7 (e.g. current Firefox ESR) will refuse to run.

### Changes since the previous Nitro
On the same upstream base as 2026.10-2 (no new upstream sync). 56 changes on `main`'s first-parent spine since the `nitro-2026.10-2` tag: 22 reviewed fix-branch merges plus 34 direct commits — a kernel/win32k security sweep, SMP pool and handle-cache work, quota and Mm hardening, and storage/networking fixes (grouped above).

## reactos-nitro 2026.10-2

**Tagged `nitro-2026.10-2`** (2026-10-20) at fork `main` [`054e4af6a88`](https://github.com/nitroos-org/reactos/commit/054e4af6a88f283b3e149103ded67ac211562ba2). A security + upstream-sync point release on top of 2026.10-1.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.10-2` → [`054e4af6a88`](https://github.com/nitroos-org/reactos/commit/054e4af6a88f283b3e149103ded67ac211562ba2) |
| ReactOS base | upstream [`f53b1d15601`](https://github.com/reactos/reactos/commit/f53b1d1560120c529763b18963fdee68f39118af) (sync #3, 2026-10-19) |
| Patch series | 52 cumulative topic patches on `f53b1d15601` (2026.10-1's 48 + the 4 new this release, listed under Bug fixes); applied tree `e0cf06866f46` (== main) |
| Artifacts | amd64-with-WoW64 ISO, i386 ISO, source tarball, patch series |

### Highlights
4 security fixes plus upstream sync #3 (Wine-10.0 DCOMP/TBS/WEVTAPI/BCP47LANGS import + a basic IShellItem2). Gate 8/8, zero T1 regressions over the identical base.

### What reactos-nitro adds on top of ReactOS
#### Upstream sync (#3)
Merged ReactOS master up to `f53b1d15601`: Wine-10.0 import of DCOMP, TBS, WEVTAPI and BCP47LANGS, plus a basic IShellItem2. The fork kernel is kept byte-identical to the previous release (one upstream KE change set aside to preserve the fork's cross-processor lock handling).

## Bug fixes

<details><summary>Kernel: Ke, HAL and amd64 (2 fixes)</summary>

- NTOS:KE amd64: mask user-supplied MXCSR to the processor-supported bits before load, so a reserved-bit thread context can no longer GP-fault the kernel on `NtContinue`/`SetThreadContext` return-to-user ([fix/amd64-mxcsr-sanitize](https://github.com/nitroos-org/reactos/commit/5c8a2ac7e054fea52e646251c8416c38be9a695b))
- NTOS:KE/EX: bounds-check the kernel profiling object — reject the exclusive endpoint and compute the bucket count as SIZE_T, preventing an out-of-bounds counter write ([fix/ke-profile-bounds](https://github.com/nitroos-org/reactos/commit/77dbdcff4eba391b844a8359caeb8db3cf62baad))
</details>

<details><summary>Kernel: Ob, Se, Ps, Ex and registry (1 fix)</summary>

- NTOS:SE/OB: return a mandatory-label SACL on process and thread objects, as Windows does; also fixes an object-manager use-after-free in the insert-cleanup path and removes a stopgap that failed every label query ([fix/se-process-thread-integrity-label](https://github.com/nitroos-org/reactos/commit/1b6aa10b6e09d59b2d2789ea0f173898da88f0c0))
</details>

<details><summary>win32k, GDI and USER (1 fix)</summary>

- WIN32K:GDI: initialize the `ExtEscape` result so the failure paths cannot return uninitialized kernel stack bytes to user mode ([fix/gdi-extescape-result-init](https://github.com/nitroos-org/reactos/commit/4748c129fd8b3e69f8317cba6ac7e89a41c7dfef))
</details>

### Limitations
Unchanged from 2026.10-1 — including that 32-bit Firefox under WoW64 renders only with its content sandbox disabled.

### Changes since the previous Nitro
This is a point release: the section above lists only what's **new in 2026.10-2** (upstream sync #3 + 4 security fixes). **2026.10-2 includes everything from 2026.10-1** — the full ~554 fixes and all feature tracks are in the [2026.10-1 section below](#reactos-nitro-20261). Gate 8/8; T1 (154 shards) zero batch-introduced regressions.

## reactos-nitro 2026.10-1

**Tagged `nitro-2026.10-1` (private) on 2026-10-19**, annotated tag at fork `main` [`c203b29276c`](https://github.com/nitroos-org/reactos/commit/c203b29276c5e7d4fc54177d8d999c54d5cb2a45). Gated green (both ISOs boot-tested; TC 32/64, WoW64-GUI, Firefox 64-bit, NTFS 4h soak, licence-clean all PASS). **Not yet public** — publication is held pending the FF32-under-WoW64 render fix (see Known limitations), a trademark check of the "reactos-nitro" name, and the NTFS driver licence-statement clean-up.

| Item | Value |
|---|---|
| Release tag | `nitro-2026.10-1` → [`c203b29276c`](https://github.com/nitroos-org/reactos/commit/c203b29276c5e7d4fc54177d8d999c54d5cb2a45) (private fork) |
| ReactOS base | upstream [`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e30438dedbc1a2216db8ca8682f5fc871f) "[DISKPART] Sort the volumes list", committed 2026-10-18 11:12 UTC |
| Patch series | 48 topic patches on `ac1ab9e3043`, series head [`926768aba66`](https://github.com/nitroos-org/reactos/commit/926768aba66); applied tree byte-identical to the tag (`94e948f52aad`) |
| Artifacts | amd64-with-WoW64 ISO (444,596,224 B), i386 ISO (391,118,848 B), source tarball, per-topic patch series — rebuilt from the series at release time (see RELEASE-PROCESS) |

### Highlights

547 fix branches and several feature stacks, 2,316 non-merge commits on top of upstream ReactOS `ac1ab9e3043`.

- Run 32-bit Windows programs on the 64-bit build (WoW64); Total Commander and Firefox ESR, each as 32-bit and 64-bit side by side, are the proof. Upstream has no WoW64.
- A new NTFS driver, built on the Linux kernel's `fs/ntfs` with our own journal and power-cut recovery; NTFS is the default file system.
- Btrfs: WinBtrfs 1.10 (upstream ReactOS ships 1.8.1).
- Multi-processor support on x86 and amd64, installed by default; upstream's amd64 kernel does not start extra processors.
- Smooth window dragging on AMD hosts (shadow framebuffer, USB polling and pointer fixes).
- Faster and sturdier networking: a reworked receive path and 57 networking fixes.
- Setup and profiles: setup preselects NTFS, upstream's C:\Users layout with Windows-style legacy folder links, working profile deletion.
- Memory manager and cache hardening, including commit charging with a commit limit.
- Desktop and tools: LCD text rendering, bundled open fonts, crash reports with a Windows 7-style dialog, Disk Management.
- Not yet: the Firefox sandbox starts on 64-bit but does not restrict anything (see Limitations).

### What reactos-nitro adds on top of ReactOS

For each area: what upstream ReactOS has at the base commit, then what reactos-nitro adds.

#### WoW64: 32-bit programs on 64-bit ReactOS

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- Not supported: there is no `dll/wow64`, and process creation reports "WOW64 is not supported yet" ([CORE-17655](https://jira.reactos.org/browse/CORE-17655)).

**reactos-nitro 2026.10-1:**
- 32-bit Windows programs run on the 64-bit build (amd64 only; on in the WoW64 ISO).
- SysWOW64, system-call and win32k thunks, file-system and registry redirection, and 32-bit consoles, windows, threads and process creation.
- Total Commander 11.58 and Firefox ESR 128, each 32-bit and 64-bit, run side by side in one session.

#### NTFS

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- The original ReactOS NTFS driver, with install support and write enabled by default on a normal install. It is still labelled experimental (the enabling registry value is named `MyDataDoesNotMatterSoEnableExperimentalWriteSupportForEveryNTFSVolume`), partial (several operations still return STATUS_NOT_IMPLEMENTED), and has no journaling or power-cut recovery.

**reactos-nitro 2026.10-1:**
- `ntfsng`, a read/write NTFS driver built on the Linux kernel's `fs/ntfs` ([Linux v7.3-rc6](https://github.com/nitroos-org/reactos/commit/77c12ef7d52bc291a0243ef5aeac1fa79c8b69cd), imported unmodified; GPL-2.0-or-later except two MIT files), running through a compatibility layer.
- Journaling with replay after a power cut, and a boot-time consistency check.
- NTFS is the default system file system, and setup preselects it.

#### Btrfs

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- WinBtrfs 1.8.1.

**reactos-nitro 2026.10-1:**
- [WinBtrfs 1.10](https://github.com/maharmstone/btrfs#changelog), which brings in 1.8.2, 1.9 and 1.10:
-   - the block group tree from Linux 6.1;
-   - writing free-space bitmaps and compressed inline files;
-   - better handling of removable devices and of out-of-memory/out-of-space errors;
-   - fixes for crashes when moving files across subvolumes or creating many files at once;
-   - fixes for snapshot extent-tree corruption, a hard-link deadlock and a hang under heavy load.
- Our own fixes on top ([`fix/btrfs-sync-1.10-main`](https://github.com/nitroos-org/reactos/commit/54e35c388a2617297197655bdbae650d6e0092f5)): volumes from current btrfs-progs mount, `format /FS:BTRFS` works, and drive letters stick.

#### Display

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- The VBE/Bochs `framebuf` driver draws straight into video memory.

**reactos-nitro 2026.10-1:**
- A shadow framebuffer: drawing goes to a cached surface and only changed areas are copied to video memory, which makes window dragging smooth and cheap.
- USB UHCI polling and software-pointer fixes, so pointer movement doesn't flicker.

#### SMP and kernel

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- amd64: the processor start-up routines (`KeStartAllProcessors`, `HalStartNextProcessor`) are stubs, so amd64 runs on one processor.
- i386: an MP kernel and HAL are built, but setup selects the single-processor kernel.

**reactos-nitro 2026.10-1:**
- Multi-processor kernels on x86 and amd64; setup installs the MP kernel and HAL on ACPI machines.
- Tested from 1 to 16 vCPUs, with long soaks on AMD and Intel hosts.
- Much faster cross-processor thread hand-off and wake-up.
- A fix for the root cause of an Intel-only STOP 0x7E.
- Fixes for x87/FPU state handling, cross-processor TLB flushes (batched and targeted), and amd64 interrupt, NMI and exception delivery.
- 32 kernel fixes in the list below.

#### Networking

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- The lwIP-based TCP/IP driver and AFD.

**reactos-nitro 2026.10-1:**
- A reworked receive path: lwIP core lock, in-order TCP receive per adapter, fewer thread hops and reassembly locking.
- 57 networking fixes: AFD connect, accept and cancel paths, TCP/IP, Winsock and iphlpapi.

#### Setup and user profiles

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- NTFS install support (formatter and boot sector) and the C:\Users profile layout.

**reactos-nitro 2026.10-1:**
- The graphical setup preselects NTFS.
- The C:\Users layout, with fixes for shell calls that crash in upstream's stubs, and a read-only Downloads folder.
- Windows-style legacy links (`Documents and Settings`, `Default`, `ProgramData`).
- `DeleteProfile` works and refuses to delete a loaded profile. Upstream's version cannot succeed.

#### Disk Management

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- Only the `diskmgmt.msc` console file; there is no Disk Management implementation.

**reactos-nitro 2026.10-1:**
- Disk Management (`diskmgmt.msc`) as a standalone application with a Windows-like disk list and graphical layout view. It isn't built on ReactOS's in-progress MMC; porting it to MMC is planned.
- Covers basic, extended and GPT disks, SAS disks and optical drives.
- Disk operations:
  - initialize a disk (MBR or GPT);
  - create, delete and format volumes;
  - shrink and extend volumes in place;
  - change drive letters and mount points.
- Windows 7-style dialogs and wizards.
- Write safety: changes are planned against the disk layout the user saw, and are re-checked before writing.
- `SetVolumeMountPointW` and `DeleteVolumeMountPointW` implemented in kernel32.

#### Internet Explorer and the web stack

**ReactOS master ([`ac1ab9e3043`](https://github.com/reactos/reactos/commit/ac1ab9e3043)):**
- Wine-based `iexplore` with mshtml/urlmon/wininet. Wine Gecko is not provided on amd64.

**reactos-nitro 2026.10-1:**
- Wine Gecko is provided on amd64, and `iexplore` offers to install Gecko when it's missing.
- File downloads work: download dialogs and engine in ieframe, `DoFileDownload` from shdocvw, and content the page can't show is handed to the download path.
- Fixes:
  - urlmon tasks queued during a read are now run;
  - wininet fails stalled reads after the timeout and reports damaged gzip bodies like Windows;
  - raw HTTP headers are read as ANSI;
  - saving an Internet shortcut whose properties are open works.

#### Other

**reactos-nitro 2026.10-1:**
- ARM3 commit charging with a commit limit, so over-commit fails with STATUS_COMMITMENT_LIMIT, plus special-pool debugging.
- LCD text rendering and bundled open fonts.
- Crash dumps, Application Error event 1000 and a Windows 7-style crash dialog.
- Wine syncs (Media Foundation, kernel32 profile, setupapi) and upstream sync #2.

### Fixed upstream ReactOS JIRA reports

These reactos-nitro fixes address bugs reported in the [ReactOS JIRA](https://jira.reactos.org). They're listed here to make porting easier. The list includes only reports that clearly describe the same bug. Some reports were already closed upstream, for example as *Won't Fix*. Fixes with possible but unconfirmed matches are not listed.

| Upstream report | Summary (status at lookup) | Fixed in reactos-nitro by |
|---|---|---|
| [CORE-8717](https://jira.reactos.org/browse/CORE-8717) | ConvertStringSidToSid succeeds for empty string and other invalid SIDs / Reopened / Unresolved | [fix/advapi32-convert-string-sid](https://github.com/nitroos-org/reactos/commit/9bb9005936e7f4f25b4672c3eeaf7e4200f30a2c) |
| [CORE-12498](https://jira.reactos.org/browse/CORE-12498) | telnet is looking for telnet.ini which is not distributed with ReactOS; Reopened, no resolution | [fix/telnet-install-config](https://github.com/nitroos-org/reactos/commit/b5e19db1e584c47709cc4a7b25b1e65b1ead7206) |
| [CORE-12604](https://jira.reactos.org/browse/CORE-12604) | ReactOS executes extensionless files in PATH / Open / Unresolved | [fix/cmd-search-extensionless](https://github.com/nitroos-org/reactos/commit/a2cf87a2385c45912696d67519e596a4174dca56) |
| [CORE-14795](https://jira.reactos.org/browse/CORE-14795) | CMD ECHO - incorrect text output to file / Untriaged / Unresolved | [fix/cmd-redirect-ansi](https://github.com/nitroos-org/reactos/commit/25a3be3914f44d06b7225f2e21cdac91bb22e5a6) |
| [CORE-15934](https://jira.reactos.org/browse/CORE-15934) | REGRESSION: Resizing a themed window causes a classic frame to be drawn temporarily and makes the caption blink (Resolved/Fixed) | [fix/win32k-framechanged-screen-region](https://github.com/nitroos-org/reactos/commit/65fdcb4306f4ab6641b71bf3e03df3dffcd2a6bd) |
| [CORE-16061](https://jira.reactos.org/browse/CORE-16061) | Vista Paint and Minesweeper cannot locate RegisterApplicationRestart in KERNEL32.DLL - Resolved/Postponed | [fix/kernel32-application-restart](https://github.com/nitroos-org/reactos/commit/632cc8034617b0b37c1363e672e32208f73efb34) |
| [CORE-16273](https://jira.reactos.org/browse/CORE-16273) | IniFileMapping is not implemented - Untriaged | [fix/kernel32-profile-sync](https://github.com/nitroos-org/reactos/commit/9b644b68fd6cd4cde766f50f9efd43dd874e9690) |
| [CORE-16444](https://jira.reactos.org/browse/CORE-16444) | Shell Find Fails on some Folders using Shell Extensions (RECYCLED or fonts) (Open) | [fix/shellfind-font-folder-results-v2](https://github.com/nitroos-org/reactos/commit/c56e3d5307a30e75516230022181244aa92c9468) |
| [CORE-17317](https://jira.reactos.org/browse/CORE-17317) | [Kernel32] Implement missing I64 flag in format_message / Untriaged / Unresolved | [fix/kernel32-formatmessage-int64](https://github.com/nitroos-org/reactos/commit/a96335568d79b05b0ee8277326c64ab540f7d2ac) |
| [CORE-18390](https://jira.reactos.org/browse/CORE-18390) | SPI_GETWHEELSCROLLCHARS incorrectly reported as invalid - Resolved/Postponed | [fix/win32k-wheel-scroll-chars](https://github.com/nitroos-org/reactos/commit/1e51c969ad44e733c335feea6ef3a0cd9b95120b) |
| [CORE-18789](https://jira.reactos.org/browse/CORE-18789) | FILE_APPEND_DATA not handled correctly in NtCreateFile & friends; Untriaged/None | [fix/append-write](https://github.com/nitroos-org/reactos/commit/678833d1e2cd9a26c1b099354419977cf393455e) |
| [CORE-19707](https://jira.reactos.org/browse/CORE-19707) | Inno Setup 6 based installers do not work / Untriaged / Unresolved | [fix/ntdll-actctx-loadfrom](https://github.com/nitroos-org/reactos/commit/53e2c8a0ee496debe89db83ff5ae52e794d8a368) |
| [CORE-19855](https://jira.reactos.org/browse/CORE-19855) | Shortcut's 'Start in' field treated incorrectly - Open | [fix/shell32-exec-context-menu-directory](https://github.com/nitroos-org/reactos/commit/8d089d7697b4e47b9b0937297caf9c76e75397f4) |
| [CORE-20067](https://jira.reactos.org/browse/CORE-20067) | [MAGNIFIER] Help button should be grayed out (Resolved, Won't Fix) | [fix/help-unavailable-disabled](https://github.com/nitroos-org/reactos/commit/5a03092962cdd75111e756a8604d5c4da784d3ec) |
| [CORE-20129](https://jira.reactos.org/browse/CORE-20129) | Broken file operations when using folder starting by '...' - Open | [fix/shlwapi-path-dotdot-prefix](https://github.com/nitroos-org/reactos/commit/2264a530e0fc1ef84956ed1c9f945407adbb4670) |
| [CORE-20687](https://jira.reactos.org/browse/CORE-20687) | [COMCTL32] Bugs when setting the title of property sheets or wizards - Untriaged | [fix/comctl32-propsheet-title](https://github.com/nitroos-org/reactos/commit/d99b70541d359a58f062d3fac4840812991db9c6) |
| [CORE-20756](https://jira.reactos.org/browse/CORE-20756) | Notepad > Save as 'All files' adds the extension anyway - Untriaged | [fix/comdlg32-defext-keep-extension](https://github.com/nitroos-org/reactos/commit/a14b21ad5a83a3be5ef1e0b441a10b1ebb6343a2) |

## Bug fixes

554 fixes: one line for each of the 547 fix branches merged into Nitro main and each of 7 small fixes committed directly on main, grouped by area (click an area to open it). The wording comes from the fix's own commit message; security-related fixes are described only generically. Each branch name links to its last commit on GitHub, and a ReactOS JIRA ticket is named where we found a clear match.

<details><summary>Kernel: Ke, HAL and amd64 (32 fixes)</summary>

- HAL: Make the DMA lock exclude other threads ([fix/hal-dma-32bit-bounce](https://github.com/nitroos-org/reactos/commit/10bd01a90bd42528682d7451609ff5ebb1e42eb5))
- HALX86: Refuse ports outside the PCI configuration range in the AMLI handler ([fix/hal-amli-pci-handler](https://github.com/nitroos-org/reactos/commit/c75f7702b8e0e45d98753652c250de2cee294a3d))
- HALX86: Send the APC interrupt EOI before enabling interrupts ([fix/hal-apc-eoi](https://github.com/nitroos-org/reactos/commit/239f92ea5cc37d6c58a49d779482f80a130c9bb3))
- HALX86: Count lost RTC periods in the APIC HAL clock interrupt ([fix/hal-clock-lost-ticks](https://github.com/nitroos-org/reactos/commit/f7a2c6672ae31354db510517a45fd6e10a201b90))
- HALX86: Reset the map register index for each queued channel grant ([fix/hal-dma-queued-channel](https://github.com/nitroos-org/reactos/commit/f6989394c945c684ed0d92c4db210d1af3b8a8f3))
- HALX86: Write a redirection entry's destination before unmasking it ([fix/hal-ioapic-destination-order](https://github.com/nitroos-org/reactos/commit/2c1e0e009e5e1db870445b4ae820b2aefeba1092))
- HALX86: Do not read the I/O APIC when deferring an interrupt ([fix/hal-ioapic-vector-atomic](https://github.com/nitroos-org/reactos/commit/e0321c602a08173391a14aeb539e51ca8caa765b))
- HALX86: Take the CMOS lock to acknowledge the RTC clock interrupt ([fix/hal-rtc-ack-lock](https://github.com/nitroos-org/reactos/commit/8f6ce562564491926c2f65ee60224ea7e4a0081c))
- HALX86: Read RTC register C after enabling the clock interrupt ([fix/hal-rtc-register-c](https://github.com/nitroos-org/reactos/commit/f170a6d4208a954456463e901130db12648db1de))
- HALX86: Do not reset the TSC during calibration ([fix/hal-tsc-no-reset](https://github.com/nitroos-org/reactos/commit/1e0ba781a47ffc3c5be81ca8435b550b1148e336))
- HALX86:APIC: Lower the lazy IRQL with interrupts disabled ([fix/hal-apic-lazy-irql-lower](https://github.com/nitroos-org/reactos/commit/8e53fe18c4c6e656a25bdb13c95de384041b6c0d))
- HALX86:APIC: fix a security-related bug ([fix/hal-apic-profile-trap](https://github.com/nitroos-org/reactos/commit/dc551055776e7dd297683dce8e9e0f5f0d295a32))
- NTOS:EX: Report a keyed event pairing to the side whose wait just timed out ([fix/ke-keyed-event-timeout-race-v2](https://github.com/nitroos-org/reactos/commit/d1e415ade66f7d20f31aa0efe45289e82c847b1c))
- NTOS:EX: Return the cycle time of each process in SystemProcessInformation ([fix/ntos-cpu-usage-info-v2](https://github.com/nitroos-org/reactos/commit/07c6e88531a0cf1337c30db1178c7d442fc10c77))
- NTOS:KE: Let one processor report an unclaimed NMI on i386 ([fix/amd64-nmi](https://github.com/nitroos-org/reactos/commit/778999c6b4582c46c6cdced532c253577b4cccb3))
- NTOS:KE: Return STATUS_NOT_IMPLEMENTED from NtSetLdtEntries on amd64 ([fix/amd64-setldtentries-stub](https://github.com/nitroos-org/reactos/commit/3efcaaa6e695173100d8f3d3ed66da55c28864ab))
- NTOS:KE: Set the Inserted state in KeInsertByKeyDeviceQueue ([fix/devqueue-insert-by-key](https://github.com/nitroos-org/reactos/commit/da9c28ce8cdb5046318a58678487b0e8056ed565))
- NTOS:KE: Deliver a user mode fast fail as a second chance exception ([fix/fastfail-second-chance](https://github.com/nitroos-org/reactos/commit/c15cf6d6ae9b294cb43d8baa6b9ff4531f529048))
- NTOS:KE: Read the thread's queue under the dispatcher lock in KeWaitForGate ([fix/ke-gate-wait-queue](https://github.com/nitroos-org/reactos/commit/8bd04dc388dc7686bb142d830e565ad35bd7ff94))
- NTOS:KE: Clear a processor from the idle summary when it gets a thread ([fix/ke-idle-summary](https://github.com/nitroos-org/reactos/commit/123d2b8c4874a5dc41f9b6dff1696d7c842d0635))
- NTOS:KE: Read the thread state once in KiSetPriorityThread ([fix/ke-setpriority-state](https://github.com/nitroos-org/reactos/commit/61be28cac6e6a307f0d9e7c6c51e84764680a1da))
- NTOS:KE: Place deferred ready threads before choosing the next thread in KiSwapThread ([fix/ke-swap-deferred-ready](https://github.com/nitroos-org/reactos/commit/1ac8c3ce0f019e673cc2478f227737f7712e815c))
- NTOS:KE/NDK: fix a security-related bug ([fix/amd64-syscall-17-args](https://github.com/nitroos-org/reactos/commit/03fbea61318d2ba9aee3220f4761a584ce980444))
- NTOS:KE/x64: Deliver a user-mode stack fault as an exception ([fix/amd64-stack-fault-v2](https://github.com/nitroos-org/reactos/commit/ba212840961bd6f404d0d9f56601ab84e3ac2cd9))
- NTOS:KE/x64: Enable interrupts in trap handlers that can wait ([fix/amd64-trap-interrupts-main](https://github.com/nitroos-org/reactos/commit/95fe0f3940edcdf560bdddcbb3ca20f30442b090))
- NTOS:KE/x64: Send an EOI for an unexpected interrupt only when it is in service ([fix/amd64-unexpected-int-eoi](https://github.com/nitroos-org/reactos/commit/6abb8f88e5a1cb053c4ebeea72a2515a845f6cfb))
- NTOS:KE/x64: amd64 kernel delivers STATUS_STACK_OVERFLOW to the program instead of killing it when its stack runs out ([fix/ke-amd64-dispatch-stack-overflow-retry](https://github.com/nitroos-org/reactos/commit/f5dad9688000af58cf9ebe7321eb72c656ed7853))
- NTOS:KE/x64: Handle __fastfail (INT 29h) ([fix/ke-amd64-fastfail](https://github.com/nitroos-org/reactos/commit/fe5c75384c984a9a190fbd785bd669b95e51dca7))
- NTOS:MM: Size the amd64 paged pool like the x86 one ([fix/amd64-paged-pool-size](https://github.com/nitroos-org/reactos/commit/5e10b13e133f998898b7762bf6da96a5af939345))
- PSEH: Preserve amd64 funclet call frames and run scope cleanup ([fix/amd64-pseh-flags](https://github.com/nitroos-org/reactos/commit/61f1d6da5c0d159442ca859e3d6a5ffc0d061d41))
- PSEH: Keep x64 GCC handlers of try blocks that never complete ([fix/amd64-pseh-noreturn-try](https://github.com/nitroos-org/reactos/commit/c040901ca922f7ccf573f84e5b0436a4d29ec400))
- SDK:ASM: Lay out the amd64 user-mode system call stubs as Windows does ([fix/amd64-ntdll-stub-layout](https://github.com/nitroos-org/reactos/commit/c08bfc06aa9c9bdd4f98ccb0c075a9a52997bdb6))

</details>

<details><summary>Kernel: Mm and Cc (48 fixes)</summary>

- NTDLL:LDR: Do not refuse a relocated EXE that has a start context ([fix/mm-image-high-base](https://github.com/nitroos-org/reactos/commit/f2f40deb153c4367b1182deafe172017e53e41ce))
- NTOS:CC: Reference the shared cache map while CcFlushCache uses it ([fix/cc-flush-reference](https://github.com/nitroos-org/reactos/commit/f299f728af2d63032c54535724cdbb3a292f2d47))
- NTOS:CC: Fix the VACB range test in CcPurgeCacheSection ([fix/cc-purge-overlap](https://github.com/nitroos-org/reactos/commit/c3d34d7a2811036a117647be7d459a986ebd35ad))
- NTOS:CC/NTOS:MM: CcZeroData keeps mapped data when a file grows, OOM-safe [pick] ([main/uf23-cc-zero](https://github.com/nitroos-org/reactos/commit/435ad17941d59f1a42a615a3f8e5afcb7bc9289a))
- NTOS:CM: Read the special pool tag from the registry ([fix/mm-special-pool-tag-registry](https://github.com/nitroos-org/reactos/commit/af197ebd6a60c2bcce5b589d35df6dc63108d1c2))
- NTOS:KE: Retire DPCs on the DPC stack in the x86 idle loop ([fix/mm-idle-dpc-stack](https://github.com/nitroos-org/reactos/commit/8b9008304f7bf4694611f395ea760a0da49af8cc))
- NTOS:MM: Compute the next PTE from the PXE when skipping an empty PXE ([fix/mm-amd64-empty-pxe](https://github.com/nitroos-org/reactos/commit/b4c7fdc1b4b28e73f40baf1425be824a3ce8ec7d))
- NTOS:MM: Free the amd64 hyperspace page tables of a deleted process ([fix/mm-amd64-hyperspace-leak](https://github.com/nitroos-org/reactos/commit/37179bd152b5643e0b6ce1afffa3eea7510c9d06))
- NTOS:MM: Drop the LRU walk's page reference when the trim wraps around ([fix/mm-balancer-lru-reference](https://github.com/nitroos-org/reactos/commit/0d8c5d4b050da907fb633eb5ddb591075ed88244))
- NTOS:MM: Retry for free pages when the cache copies file data ([fix/mm-cache-page-in-wait](https://github.com/nitroos-org/reactos/commit/f66f6259db6a9beeac6fe45362f5e68bdca10e01))
- NTOS:MM: Throttle page requests only when pages or the cache are under pressure ([fix/mm-consumer-throttle](https://github.com/nitroos-org/reactos/commit/96bd31303c8949ddf2488e61d35ddf9392b11ea9))
- NTOS:MM: Make the private copy of a copy-on-write page writable on SMP ([fix/mm-cow-smp-write](https://github.com/nitroos-org/reactos/commit/b346641a808bc71112ef7268ca8a4459dd79d7b4))
- NTOS:MM: Make a copy-on-write view page writable once it is private ([fix/mm-cow-view-region](https://github.com/nitroos-org/reactos/commit/5ca9a1f960edde695f9c485295511848ccb2503c))
- NTOS:MM: Free pages in transition when decommitting them ([fix/mm-decommit-transition](https://github.com/nitroos-org/reactos/commit/969a8da8d03eead29931d3d1647cac40b096d2cc))
- NTOS:MM: Flush the TB once per page-table run when deleting virtual addresses ([fix/mm-delete-va-tb-batch](https://github.com/nitroos-org/reactos/commit/e5a7a55f29eabf0e038c0c1b79a81b33e0856465))
- NTOS:MM: Refuse a data section view with nothing to map ([fix/mm-extend-section-rounding-v3](https://github.com/nitroos-org/reactos/commit/a19716f2f52a038694ea0b8495efa5bbe951657f))
- NTOS:MM: Wait for TB flushes without holding the PFN lock ([fix/mm-flush-outside-pfn-lock](https://github.com/nitroos-org/reactos/commit/d3b23c5fd84e248bc669d5bb01167b5e46140427))
- NTOS:MM: Write adjacent dirty pages of a file with one paging write ([fix/mm-flush-write-clusters](https://github.com/nitroos-org/reactos/commit/05d888150c56363b55e075f0113774abcdfa814b))
- NTOS:MM: Return STATUS_IMAGE_MACHINE_TYPE_MISMATCH for a foreign image view ([fix/mm-image-machine-mismatch](https://github.com/nitroos-org/reactos/commit/65bd363f23ce52e924fa9b6c2cb876ef2aec4fcf))
- NTOS:MM: fix a memory-safety bug ([fix/mm-image-unmap-uaf](https://github.com/nitroos-org/reactos/commit/b397b92d605d3b82c37a2cd2ccdba0a614e460ec))
- NTOS:MM: fix a security-related bug ([fix/mm-image-validation](https://github.com/nitroos-org/reactos/commit/cbc5dbd60675518a336f27cd07d61e0231b4eb2a))
- NTOS:MM: Tear down user mappings of locked MDLs at process exit ([fix/mm-mdl-view-exit](https://github.com/nitroos-org/reactos/commit/98fec594f131c454da9b42180ca2ff073329c5c3))
- NTOS:MM: Fail a paged pool expansion when too few pages are available ([fix/mm-pagedpool-expand](https://github.com/nitroos-org/reactos/commit/eb34142a6af68925547659c232a43de9894ea5d7))
- NTOS:MM: fix a security-related bug ([fix/mm-pagingfile-map-free](https://github.com/nitroos-org/reactos/commit/ab29b388276b4e1dd15a69909a44afe303b7a7fc))
- NTOS:MM: Fail a prototype PTE fault with STATUS_NO_MEMORY ([fix/mm-proto-fault-no-memory](https://github.com/nitroos-org/reactos/commit/21cb2fadbc338ef078cd984fc84bd13914f34b1e))
- NTOS:MM: Keep MEM_MAPPED for ARM3 section views in NtQueryVirtualMemory ([fix/mm-queryvm-section-view](https://github.com/nitroos-org/reactos/commit/69ddbf5f1130d357f33395cf039d94fa34d10be5))
- NTOS:MM: Map ordinary RAM cached: give its PFNs the MiCached attribute ([fix/mm-ram-cache-attribute-v2](https://github.com/nitroos-org/reactos/commit/43745bdaf7f5ce79dc35a04db58047925a9d62bd))
- NTOS:MM: Do not wait for the balancer while holding address space locks ([fix/mm-rebalance-wait-locks](https://github.com/nitroos-org/reactos/commit/2fa185eb5d883de51edee21cc92f1a305bd05213))
- NTOS:MM: Charge commitment once per committed page ([fix/mm-recommit-charge](https://github.com/nitroos-org/reactos/commit/bf7ae60bee7ac3f2b9347c4f2b6a5c35bb2fe5b3))
- NTOS:MM: Take the rmap entry of a section fault before mapping the page ([fix/mm-rmap-alloc-wait](https://github.com/nitroos-org/reactos/commit/b15617905a77e90d9b22ae3642dff7dcc370ac94))
- NTOS:MM: Return STATUS_SECTION_TOO_BIG for sections larger than they may be ([fix/mm-section-too-big](https://github.com/nitroos-org/reactos/commit/330e4bcdb6e88d3a66f4b12c2facd3a8f9e7baa7))
- NTOS:MM: Purge and flush a data section up to its highest page table ([fix/mm-segment-range](https://github.com/nitroos-org/reactos/commit/f6cfb1956dea647792246cb02bc023486b301c6c))
- NTOS:MM: Check for a single-entry import list before reading its count ([fix/mm-single-import](https://github.com/nitroos-org/reactos/commit/683e988267e16659bb4908f34be786aba8a889ab))
- NTOS:MM: fix a memory-safety bug ([fix/mm-stack-guarantee](https://github.com/nitroos-org/reactos/commit/488a6e8833112b240821f61152bae3dc20837c46))
- NTOS:MM: Forget the saved swap entry of a page whose write failed ([fix/mm-swap-bitmap](https://github.com/nitroos-org/reactos/commit/246e8084dfbe6b8195801745e4ff14da8a5f2e9d))
- NTOS:MM: Bring a locked page back from transition without unlinking it ([fix/mm-transition-original-pte](https://github.com/nitroos-org/reactos/commit/4ab6a69d9768d83e8a7522221b63d05d7762d028))
- NTOS:MM: Do not let a file be truncated under a mapped view ([fix/mm-truncate-mapped-view](https://github.com/nitroos-org/reactos/commit/8ebff34b520e7ba9f6a9b07efa45ac03cecfd629))
- NTOS:MM: Wait for paging file I/O on a view before freeing it ([fix/mm-unmap-wait-entry](https://github.com/nitroos-org/reactos/commit/9c62d2ecac20b50834d5ed396acb0e54155d4cc0))
- NTOS:MM: Flush decommitted and deleted user pages on the process's processors only ([fix/mm-user-tb-flush-targets](https://github.com/nitroos-org/reactos/commit/956de32e504b6aeaec26b298ab80a0f2c91b1577))
- NTOS:MM: Unlock a VirtualLock'd page made inaccessible ([fix/mm-virtuallock-delete](https://github.com/nitroos-org/reactos/commit/50531cdb0b1fe0ff933a79b4f673f0ea7d12a63f))
- NTOS:MM: Resolve a transition fault without requiring free pages ([fix/mm-zero-free-pages](https://github.com/nitroos-org/reactos/commit/02de0dbbf85cdd08dd1593515f286ffa37d9134e))
- NTOS:MM: Zero free pages through a cached mapping and flush them ([fix/mm-zero-pages-cached](https://github.com/nitroos-org/reactos/commit/c84aea2c9192bbcfa0350169a076123ac4385ec0))
- NTOS:MM: Do not put the active processors into a new process's PEB affinity mask ([fix/process-affinity-peb](https://github.com/nitroos-org/reactos/commit/22f27fd354716bc45e9aabf588c7b1fb667f5d59))
- NTOS:MM: snapshot PagesUsed in the consumer trim branch ([fix/uf22-balancer-trim-target-v2](https://github.com/nitroos-org/reactos/commit/7c2b8266c89e7232e51846874119d86810e615fa))
- NTOS:MM: Mark files with writable sections from a handle as user-mapped ([fix/uf23b-fatloss-evict-v2](https://github.com/nitroos-org/reactos/commit/b68629e9ff8e1b0e19cea74292c8ae42fe484d48))
- NTOS:MM: Do not wait for the balancer while holding AddressCreationLock [pick] ([main/mm-wait-address-lock](https://github.com/nitroos-org/reactos/commit/3e9b5634349286b1f99434efe37fbcff993d1bc9))
- ntoskrnl mm: Mm: retry a transient in-page read before bugchecking ([fix/mm-inpage-retry](https://github.com/nitroos-org/reactos/commit/a2aace7a77d1871a88c4eb10d706b29db7386e16))
- ntoskrnl mm: mm: balance segment reference on MiRosUnmapViewOfSection claim-loop early return ([fix/mm-section-segment-ref-leak](https://github.com/nitroos-org/reactos/commit/30c8a1035c11c23d4492ccc7bc9bebb8489227e4))

</details>

<details><summary>Kernel: Ob, Se, Ps, Ex and registry (38 fixes)</summary>

- CMLIB: fix a security-related bug ([fix/cmlib-amd64-recovery](https://github.com/nitroos-org/reactos/commit/f3c54e419c1251d97df9020f631c0b7abdbed64f))
- CMLIB: Mark every block of a cell dirty ([fix/cmlib-mark-cell-dirty](https://github.com/nitroos-org/reactos/commit/aa9b4df9e81a48029bbb469d3ad40adbc7f85dc8))
- NTOS:CM: fix a security-related bug ([fix/p2-ntoskrnl-misc](https://github.com/nitroos-org/reactos/commit/139849ec47082be3fe2ce9a0b61e3582879920c5))
- NTOS:CM/SDK:CMLIB: Report a failed hive flush ([fix/cm-flush-failure](https://github.com/nitroos-org/reactos/commit/9e9e08af954db07bba5b80e35fc35856f71e77ba))
- NTOS:EX: Restore the default timer resolution on the last release ([fix/ex-timer-resolution](https://github.com/nitroos-org/reactos/commit/0a194e77e4acf15e4d80ed5c99937838853d1510))
- NTOS:EX: fix a security-related bug ([fix/kernel-dst-transition](https://github.com/nitroos-org/reactos/commit/c2cb8b8769f57ae4e3e518db2ff829ea8a3752a5))
- NTOS:EX/NTOS:PS: Report the private commit charge in bytes ([fix/ntos-process-private-bytes](https://github.com/nitroos-org/reactos/commit/5ddcb3f4fc04e80b88203d39ab15dc1f0abee6ec))
- NTOS:FSRTL: Keep paged FILE_LOCK fields out of the range spin lock ([fix/fsrtl-filelock-internal-sync](https://github.com/nitroos-org/reactos/commit/a66dc6138fcde3898b3d77b37da6fb2ce7d60630))
- NTOS:FSRTL: Compare byte-range lock offsets as unsigned ([fix/fsrtl-filelock-signed-compare](https://github.com/nitroos-org/reactos/commit/c566feb82d45b8ea605804603d098c99a9615737))
- NTOS:FSRTL: Lock per-stream contexts by FCB header version, as Windows ([fix/fsrtl-teardown-ctx](https://github.com/nitroos-org/reactos/commit/f2a88140ef58d045c0b92efe837fef5b1051db14))
- NTOS:IO: Keep the end-of-file offset of append-only synchronous writes ([fix/append-write](https://github.com/nitroos-org/reactos/commit/678833d1e2cd9a26c1b099354419977cf393455e)) — fixes [CORE-18789](https://jira.reactos.org/browse/CORE-18789)
- NTOS:IO: Implement FileIoCompletionNotificationInformation ([fix/io-completion-notification-modes](https://github.com/nitroos-org/reactos/commit/8840b64162cbb0b927a94a5384f93eec1474fd51))
- NTOS:IO: Answer FileFsDeviceInformation without the file object lock ([fix/io-getfiletype-deadlock](https://github.com/nitroos-org/reactos/commit/26571b9c7009a3d3174682c897f4e250a1d7f317))
- NTOS:IO/NTOS:OB: Balance object lifetime in the cancel APC and unnamed handle count ([fix/p2-io-ob-lifetime](https://github.com/nitroos-org/reactos/commit/1813c6d6582c06cdc41461cf9e1ab74ae74f47db))
- NTOS:KD: Release the time refresh lock only when the time-slip work item got it ([fix/kd-timeslip-lock](https://github.com/nitroos-org/reactos/commit/cf7d7f60dcda27401aec55d20abaf42c48fe98e2))
- NTOS:KDBG: Keep the full stack limit across a debugger entry ([fix/kdbg-stack-limit](https://github.com/nitroos-org/reactos/commit/b3a6a9a7060cb2cca96a2b47670f1c659119400e))
- NTOS:LPC: fix a security-related bug ([fix/lpc-callback-validation](https://github.com/nitroos-org/reactos/commit/23a80a6f1048b62944fd93adb6c29a16a01227c7))
- NTOS:LPC: Free the reply message of an exiting thread ([fix/lpc-exit-thread](https://github.com/nitroos-org/reactos/commit/70c406400be146088d8d86dbc3c7766d59b7f013))
- NTOS:LPC: Match every reply-semaphore release with exactly one wait ([fix/lpc-reply-wait-window](https://github.com/nitroos-org/reactos/commit/fa6075cc9248e861523581dc3830a04c0e694e04))
- NTOS:MM: Flush the address of a trimmed working set entry ([fix/kernel-misc](https://github.com/nitroos-org/reactos/commit/42c2b80fdc279413e663583ae0da0e9cb7c23659))
- NTOS:OB: Initialise the handle returned by NtCreateDirectoryObject ([fix/ob-createdir-handle](https://github.com/nitroos-org/reactos/commit/308273b4c3ef1f759ca711b6484a084dc7a38ab9))
- NTOS:OB: Unlock the handle entry on a write reference type mismatch ([fix/ob-write-ref-unlock](https://github.com/nitroos-org/reactos/commit/d8edb96ddbbcf441ad67a894243e5924a43c3244))
- NTOS:PNP: Protect the user-mode PnP event queue with a lock ([fix/pnp-event-queue-lock](https://github.com/nitroos-org/reactos/commit/6b2cd8c63f14e3b38cb96a2c80840580e9b4abf5))
- NTOS:PO/KERNEL32: Implement power request objects ([fix/kernel32-power-requests](https://github.com/nitroos-org/reactos/commit/7b8f54832589c8d8b04d788452aab39b1e9fb700))
- NTOS:PS: Answer ThreadAmILastThread from the active thread count ([fix/exit-last-thread](https://github.com/nitroos-org/reactos/commit/15c4dc745c8ca6182ac4cae16f94b266cab1e43c))
- NTOS:PS: Grant PROCESS_QUERY_LIMITED_INFORMATION and accept it for the limited query classes ([fix/openprocess-limited-query-v2](https://github.com/nitroos-org/reactos/commit/b09cf3c11cbc6b250d4854068dc7084a96791630))
- NTOS:PS: Attach to the target process when writing another thread's impersonation TEB info ([fix/teb-impersonation-attach](https://github.com/nitroos-org/reactos/commit/ab8f9a2713f8753ceb792c13ee5816d4cca2cc38))
- NTOS:SE: fix a security-related bug ([fix/se-accesscheck-capture](https://github.com/nitroos-org/reactos/commit/6f5b0176e0fc03b040d38774ec9b26988e5d4ca4))
- NTOS:SE: Honour the auto-inheritance flags in SeAssignSecurityEx ([fix/se-auto-inherit](https://github.com/nitroos-org/reactos/commit/0b474e55aa48cb0b4a26756c4aca2c7522a591ed))
- NTOS:SE: Copy the restricting SIDs into a filtered token ([fix/se-restricted-sids-copy](https://github.com/nitroos-org/reactos/commit/fa3207cff016188f520adabe48a9e356296eafcd))
- NTOS:SE/NTOS:OB: fix a security-related bug ([fix/se-token-integrity-label](https://github.com/nitroos-org/reactos/commit/f6cde1a5ae669896581906f80884117b02e48f93))
- NTOS:SE/WOW64: fix a security-related bug ([fix/se-token-logon-sid](https://github.com/nitroos-org/reactos/commit/14b2bc93270c37c90a880637ffe1ad80306eae39))
- PS/CONSRV: fix a security-related bug ([fix/kernel-handle-list-inherit](https://github.com/nitroos-org/reactos/commit/57435902888c7551f885dd1af0103bb5396a2b54))
- SDK:CMLIB: Stop the dirty-block walks at the hive's last block ([fix/cmlib-dirty-walk-bound-v2](https://github.com/nitroos-org/reactos/commit/cbe683b1f081a3326bd3ff0f31eb84834b538bcb))
- SDK:CMLIB: Flush a hive's base block before writing its bins ([fix/cmlib-flush-base-block](https://github.com/nitroos-org/reactos/commit/cf19e20e3160e48198257906c8f6a923c8c47816))
- SDK:CMLIB: Refuse a hive with a cell of size 0 or past its bin ([fix/cmlib-zero-size-cell](https://github.com/nitroos-org/reactos/commit/8f93ed53ef28cade2f593ea029aea63879da3893))
- SDK:CMLIB/NTOS:CM: Serialize hive cell allocation and keep replaced block lists ([fix/cmlib-concurrent-hive-growth](https://github.com/nitroos-org/reactos/commit/b2b6bc5d6976cbec540b53d9b9b75bf3fc0ccab6))
- SDK:CMLIB/NTOS:CM: fix a security-related bug ([fix/cmlib-hive-log-rules](https://github.com/nitroos-org/reactos/commit/c6d3de9f435c65a3c7159da99403b3f09da0d646))

</details>

<details><summary>I/O manager and file-system libraries (2 fixes)</summary>

- HIDPARSER: Clear the description on failure; no report ID byte for absent reports ([fix/hidparse-description](https://github.com/nitroos-org/reactos/commit/1ba7d06b275deca11a9c23270a1726cf72e286b7))
- SPTILIB: Clear the output tail of the caller's IRP, not of the new one ([fix/sptilib-output-buffer-irp](https://github.com/nitroos-org/reactos/commit/e2ab8a90d8cfd81f8d58480e362b7e20d3a51bf4))

</details>

<details><summary>NTFS (ntfsng) (11 fixes)</summary>

- BOOTDATA: Register untfs.dll as the NTFS format provider ([fix/ntfs-format-provider](https://github.com/nitroos-org/reactos/commit/3031af1bd64329554c6206829ce30886c6d80123))
- NTFSLIB: Write the cluster bitmap in pieces of about 1 MB ([fix/ntfslib-bitmap-chunked-write](https://github.com/nitroos-org/reactos/commit/f5cdaa7286e4dfa031fdb4c98097cb6c3c88f484))
- NTFSNG: Pass PnP requests on to the storage device, dismount at its removal ([fix/dmshrink-pnp-dup](https://github.com/nitroos-org/reactos/commit/b5c321d32a30bbfe38f500a836679a7a54cea75e))
- NTFSNG: Round-2: fix release lock regression + harden diagnostic gating ([fix/fs-release-hygiene](https://github.com/nitroos-org/reactos/commit/5362f3fa6946938a90802f5d9927bfed19938a7d))
- NTFSNG: Read whole sectors when a device read is not sector-aligned ([fix/ntfsng-aligned-device-read](https://github.com/nitroos-org/reactos/commit/a2d853aae7801bdfe0f6e54c17ed40f09f4a066f))
- NTFSNG: fix a security-related bug ([fix/ntfsng-managevolume-privgate](https://github.com/nitroos-org/reactos/commit/678f85e01acc4d9e01cf484a47dde732aeeab7e5))
- NTFSNG: fix a security-related bug ([fix/ntfsng-relative-open-fcb](https://github.com/nitroos-org/reactos/commit/0a713d4fc1afb42f0938920158c1c621da9d3d8c))
- NTFSNG: Report FILE_PERSISTENT_ACLS later, reparse points on NTFS 3.x only ([fix/ntfsng-report-reparse-support](https://github.com/nitroos-org/reactos/commit/e9ccb06e9669556989d23741d47761270473f2cf))
- NTFSNG: fix a memory-safety bug ([fix/ntfsng-security-cluster](https://github.com/nitroos-org/reactos/commit/ed8d0f1c52373051775e91bc1181cd4a56b36096))
- NTFSNG: fix a security-related bug ([fix/ntfsng-volume-open-dacl-parity](https://github.com/nitroos-org/reactos/commit/41329bf981e67f2b987c7b16dfafc6eeebb82fa5))
- NTFSNG: read an immutable cluster size on the paging-file path ([fix/uf22-ntfsng-pagefile-divzero-v2](https://github.com/nitroos-org/reactos/commit/27cb71f7d881c49563c58f59cbf8d77b3550483f))

</details>

<details><summary>FAT (3 fixes)</summary>

- FASTFAT: Purge at shutdown also when a fat write failed ([fix/fastfat-fat-write-race](https://github.com/nitroos-org/reactos/commit/ebef9d5d6b43b5094cd5d343127952a08220cdf4))
- FASTFAT: Answer FileAttributeTagInformation ([fix/fs-allinfo-attrtag](https://github.com/nitroos-org/reactos/commit/207fd41338d8055ee95f3151fbe32073fea162fb))
- FORMAT: Stop at a wrong volume label and at the end of input ([fix/fat32-format](https://github.com/nitroos-org/reactos/commit/5e368205524a96f2acfbf8549e0668134f3625fe))

</details>

<details><summary>Btrfs and other file systems (7 fixes)</summary>

- BTRFS: Refuse a volume with an unfinished block group tree conversion ([fix/btrfs-block-group-tree](https://github.com/nitroos-org/reactos/commit/f51001308c2d645e1caf38712d99a70a39c984c5))
- BTRFS: Write the whole free space info item on 32-bit ([fix/btrfs-free-space-info-size](https://github.com/nitroos-org/reactos/commit/ff658f47d352117cb475eeec9cf5cb4e8a2d12f5))
- BTRFS: Sync to v1.10 ([fix/btrfs-sync-1.10-main](https://github.com/nitroos-org/reactos/commit/54e35c388a2617297197655bdbae650d6e0092f5))
- BTRFS: Small robustness fixes from the filesystem P2 sweep ([fix/p2-fs](https://github.com/nitroos-org/reactos/commit/63296a3096539a1ec636327d6ff24a740b0d07a0))
- NPFS: Fix the name, index number and short buffers of FileAllInformation ([fix/npfs-query-info](https://github.com/nitroos-org/reactos/commit/d8473eaba5fafe7f7986b6ab97efe3292fa8e4cd))
- NTFS: Accept NTFS volumes on GPT partitions ([fix/gpt-volumes](https://github.com/nitroos-org/reactos/commit/a378470c20f90576e3735219d5b62f6fa74d1c57))
- VFATLIB/CHKDSK: Do not report a mounted volume's normal state as damage ([fix/vfat-chkdsk-live-volume](https://github.com/nitroos-org/reactos/commit/9b6a1295c54d784d2af1b65ee9433395f6c74dc6))

</details>

<details><summary>win32k, GDI and USER (49 fixes)</summary>

- BOCHSMP: Map the frame buffer write-combined ([fix/framebuffer-write-combined](https://github.com/nitroos-org/reactos/commit/156732102a7b6a605684a6898ad2260234efc68d))
- FRAMEBUF: Never let the engine draw past the shadow ([fix/framebuf-shadow-surface-v2](https://github.com/nitroos-org/reactos/commit/748681206bbdf0ea6983e5e1fd124342a62f5a4b))
- GDI32: Size theme image margins and resize theme images as Windows does ([fix/gdi32-drawstream-margins](https://github.com/nitroos-org/reactos/commit/89b767567c0ff8c9ce19fd329e45f0f84b782a15))
- GDI32: Let GdiDrawStream draw a theme image another DC holds ([fix/gdi32-drawstream-shared-bitmap](https://github.com/nitroos-org/reactos/commit/189604cc1265688d919016140862c522de94451f))
- GDI32: Form the size of a PolyPatBlt batch in a wide type ([fix/gdi32-polypatblt-batch-size](https://github.com/nitroos-org/reactos/commit/8fbf70bde27f9f83afe450038f2d6025de1fde74))
- GDI32/WIN32K: GetCharacterPlacementW applies pair kerning on its own ([fix/uf29-extent-no-kerning-v3](https://github.com/nitroos-org/reactos/commit/2b4dac4d0de94d795e152144c97f1d26e6cd4f8f))
- LOCALSPL: State the limit of the SetJob priority rollback ([fix/p2-win32k-deadcode](https://github.com/nitroos-org/reactos/commit/22ed80445abd61f7424806265b5a1ce0935b6efc))
- NTUSER: Track a right press in the caption only on the frame's own caption ([fix/nc-rbutton-hittest](https://github.com/nitroos-org/reactos/commit/4ba6ba7595077021b0b3aeb66aa23f7947f3ac19))
- NTUSER: fix a security-related bug ([fix/ntuser-buildhwndlist-probe](https://github.com/nitroos-org/reactos/commit/c173bc99cd9bedc032e8415040bdd1fc4ebe6ca2))
- NTUSER: UpdateLayeredWindow changes geometry and content with no callback in between ([fix/ntuser-ulw-cross-thread](https://github.com/nitroos-org/reactos/commit/a99b05ff921782487c1237822bfd23a5e4b0a01f))
- NTUSER: PrintWindow: pin the render DC; keep the image's palette ([fix/ntuser-wmprint-printwindow](https://github.com/nitroos-org/reactos/commit/b39cfa0a0585c182e097a653467d9108adbb2236))
- NTUSER: Erase the frame of a frame change in place in screen coordinates ([fix/win32k-framechanged-screen-region](https://github.com/nitroos-org/reactos/commit/65fdcb4306f4ab6641b71bf3e03df3dffcd2a6bd)) — fixes [CORE-15934](https://jira.reactos.org/browse/CORE-15934)
- NTUSER/USER32_APITEST: Do not make a queue of another desktop the foreground queue ([fix/win32k-foreground-other-desktop](https://github.com/nitroos-org/reactos/commit/1ff6944f68ff918042d5d06dd800359d2a5dcabb))
- NTUSER/USER32_APITEST: Flash state, not WNDS_ACTIVEFRAME, keeps the flashed frame active ([fix/win32k-ncpaint-active-frame](https://github.com/nitroos-org/reactos/commit/4c6f350834763955417f6ce9d8fe3c8b99729546))
- NTUSER/USER32_APITEST: Drawing the caption and the frame leaves the client area alone ([fix/win32k-ncpaint-exclude-client](https://github.com/nitroos-org/reactos/commit/bf5d0fd9dce4ebb87b4c31177a9cbf6e0c888781))
- NTUSER/USER32_APITEST: Restore a minimized or maximized window from its screen rectangle ([fix/win32k-restore-ncframe-v3](https://github.com/nitroos-org/reactos/commit/cb1910d389a0169c107690778b5ca29dff3471ac))
- SYSMAIN: Firefox: make the Windows 7 SP1 version answer a default that explicit layers override ([fix/text-rendering-firefox](https://github.com/nitroos-org/reactos/commit/8277c8301d1f124c70a198b7a901b6f98efcee64))
- USER32: Load PNG compressed icon images from resources ([fix/user32-loadimage-png-icon](https://github.com/nitroos-org/reactos/commit/407806fa3899b9f9b7fc3f83caace44d04000c3f))
- USER32: Add SetCoalescableTimer, IsWindowArranged, RegisterSuspendResumeNotification and GetAutoRotationState, export the rest of the Windows 8 ones ([fix/user32-missing-exports](https://github.com/nitroos-org/reactos/commit/a8c2f482da03ca9526977743f8cc85848d141eee))
- USER32: The padded border of SystemParametersInfo and SystemParametersInfoForDpi follows the frame ([fix/user32-padded-border-metric](https://github.com/nitroos-org/reactos/commit/0bc52fb7a40e36c77a2c70c4248adfc776e97a8d))
- USER32: Keep the allocation checks of MsgiUnicodeToAnsiMessage ([fix/user32-wtoa-message-inline](https://github.com/nitroos-org/reactos/commit/964e32d499655cd2b9b7283938a0b4a96d00b1f6))
- USP10/USER32_APITEST: Draw fallback-font text in EDIT controls ([fix/edit-linked-glyphs](https://github.com/nitroos-org/reactos/commit/b18ffc61b543038558a8735c3f6ce041d2658fff))
- UXTHEME: fix a security-related bug ([fix/win32k-apihook-unload-once](https://github.com/nitroos-org/reactos/commit/5b4fc134ebb88ff525dd1dcccb68b3d35391b2b7))
- WIN32K: Keep wake bits truthful so MWMO_INPUTAVAILABLE waits can block ([fix/msgwait-wake-bits](https://github.com/nitroos-org/reactos/commit/9f999748cee6d78eb03d41e7d78629a1f9a02c19))
- WIN32K: Update the visible region of a DC that another process holds when a window moves ([fix/win32k-dce-foreign-visrgn](https://github.com/nitroos-org/reactos/commit/5acfab119bdd5109c81fc0007f611b8f0f8d4fbd))
- WIN32K: Serialize the monitor list of a graphics device ([fix/win32k-enumdisplaydevices-race](https://github.com/nitroos-org/reactos/commit/4074aef101b19cf57289ff12f210aa9ace3652ea))
- WIN32K: Pointer: show it after a switch also for a driver that hands it to the engine; convert only with a translation ([fix/win32k-pointer-flicker-v2](https://github.com/nitroos-org/reactos/commit/4a50965f493ed8f843ce897749374a1eee6899f9))
- WIN32K: Do not read the destination in StretchBlt when the ROP does not use it ([fix/win32k-stretchblt-dest-read](https://github.com/nitroos-org/reactos/commit/ffe18e86bbd70248c7f70084d3c83f23b7549a81))
- WIN32K/GDI32_APITEST: Add a Debug-only region allocation failure injection and tests ([fix/win32k-region-alloc-failure](https://github.com/nitroos-org/reactos/commit/0a806e7d568b87cfffbbcca0b1e37a2ef417d84b))
- WIN32K/GDI32_APITEST: fix a security-related bug ([fix/win32k-text-draw-lone-surrogate](https://github.com/nitroos-org/reactos/commit/3c80cc64a67806106a045898ffe9609f790958fa))
- WIN32K/GDI32_APITEST: Measure text extents from the glyph advance, not from a rendered bitmap ([fix/win32k-text-extent-no-raster](https://github.com/nitroos-org/reactos/commit/075d582c0b680524d9a3190372a610161963bb20))
- WIN32K/USER32: Post WM_MOUSEHWHEEL for horizontal wheel input ([fix/win32k-mousehwheel-v2](https://github.com/nitroos-org/reactos/commit/9307a750d9a2c90d23496501ed896c2b2971d6b9))
- WIN32K:GDI: fix a security-related bug ([fix/dwrite-fontface-from-hdc-private](https://github.com/nitroos-org/reactos/commit/13d9ac63bf9bbd8526f9518ca36cdca6a893b6ea))
- WIN32K:NTGDI: Keep the bitmap of a DC marked as selected across RestoreDC ([fix/gdi-restoredc-bitmap-owner](https://github.com/nitroos-org/reactos/commit/d1f31e82de197c7619325ed638588a5a6087602e))
- WIN32K:NTGDI: Free a font when its resource is removed ([fix/win32k-font-creator-ref-removal](https://github.com/nitroos-org/reactos/commit/fdfe0d4c8a458af4a2261ce1efe5d7e6deed4219))
- WIN32K:NTUSER: Keep the full pointer-sized menu item data ([fix/ntuser-menu-itemdata-64bit](https://github.com/nitroos-org/reactos/commit/038224c1aac4f40874db3193737f7824f6f13a68))
- WIN32K:NTUSER: Do not truncate the module handle of a WinEvent hook on x64 ([fix/ntuser-winevent-hook-module-x64](https://github.com/nitroos-org/reactos/commit/7d8438b08b15e5878018c694d465ccc8a0707cf4))
- WIN32K:NTUSER: Judge hung threads as Windows does ([fix/win32k-hung-window-v3](https://github.com/nitroos-org/reactos/commit/7c3c5f60801f73b9909db27414651a90b37ff67f))
- WIN32K:NTUSER: Zero the KBDLLHOOKSTRUCT before it is filled ([fix/win32k-kbdhook-zero-fill](https://github.com/nitroos-org/reactos/commit/6bd9d8242a8a99ed24d0f8897121ebc31a7b9219))
- WIN32K:NTUSER: Implement SPI_GETWHEELSCROLLCHARS and SPI_SETWHEELSCROLLCHARS ([fix/win32k-wheel-scroll-chars](https://github.com/nitroos-org/reactos/commit/1e51c969ad44e733c335feea6ef3a0cd9b95120b)) — fixes [CORE-18390](https://jira.reactos.org/browse/CORE-18390)
- WIN32SS:DIB: Do not step a negative-height StretchBlt flip through the source stride ([fix/win32k-stretchblt-negative-height-v2](https://github.com/nitroos-org/reactos/commit/5cdbec32ed6d86bc5c798fbd1ed6fea9a4ef591c))
- WIN32SS:NTGDI: Release the SharedFace creator reference for private fonts ([fix/win32k-font-sharedface-leak-v2](https://github.com/nitroos-org/reactos/commit/e8af6e5b83438ab486b985151c5b896e131f034e))
- WIN32SS:NTUSER: Store the mouse sonar and vanish settings in UserPreferencesMask ([fix/ntuser-mouse-vanish-sonar](https://github.com/nitroos-org/reactos/commit/1b8f087eb2c9242a3aaae649c9dc13c2e3606434))
- WIN32SS:NTUSER: Free a withdrawn sent message instead of parking it for the receiver ([fix/uf19-attach-queue-v2](https://github.com/nitroos-org/reactos/commit/822498ef95c84613c52b5b861fc65bddc489a865))
- WIN32SS:NTUSER: Fail the process callout when the process is terminating ([fix/win32k-process-terminating](https://github.com/nitroos-org/reactos/commit/9ad27b19d5de58129c2acf58cdea8b62ea155810))
- WINED3D: Release the adapter when OpenGL adapter initialisation fails ([fix/wined3d-gl-adapter-leak](https://github.com/nitroos-org/reactos/commit/f92138dc6b8def54d70ad54d6e24defbe0ffb477))
- WINED3D/DDRAW: Do not show the no 3D notice for DirectDraw ([fix/ddraw-no3d-sw-gl](https://github.com/nitroos-org/reactos/commit/79d7677c61177b27a6804e83e857590d3524f5d5))
- WINED3D/DDRAW: Fail quietly without OpenGL 2.0, as Windows does without a 3D driver ([fix/wined3d-quiet-no-3d](https://github.com/nitroos-org/reactos/commit/90dc6656728b7ec9d05fe02af742853e9d5d9c7e))
- WINHTTP/QUARTZ: Do not call a function inside HRESULT_FROM_WIN32 ([fix/winerror-hresult-from-win32-single-eval](https://github.com/nitroos-org/reactos/commit/86231bed87f9721f5a8b9dc9f760eccf90350c56))

</details>

<details><summary>Console and csrss (7 fixes)</summary>

- CONSRV: Bring the cursor into the view after output that only moved it ([fix/consrv-view-follow-cr](https://github.com/nitroos-org/reactos/commit/fa882940169ec0faa2f0cb3d3a29b3950fe4862c))
- CONSRV: Limit the console window repaints while output streams ([fix/consrv-view-follow-repaint-limit](https://github.com/nitroos-org/reactos/commit/9e1bce9eb5980a44c303a80df12d516b6c758fbb))
- CONSRV: fix a security-related bug ([fix/consrv-write-stall-v2](https://github.com/nitroos-org/reactos/commit/ee428ea768d77588e9031faf50b4a82cf6d48f7b))
- CONSRV/KERNEL32: csrss survives a client crash in console control-event delivery [pick] ([main/csrss-survive-alone](https://github.com/nitroos-org/reactos/commit/6d7a4195dbb36b8aa2fb5652ddf22ad07fc08370))
- CSRSRV: fix a memory-safety bug ([fix/csrsrv-thread-refcount](https://github.com/nitroos-org/reactos/commit/748b6642ff52444d0f8e2a8523ed859e0f9319ad))
- WINLOGON: Keep EWX_FORCE for the logoff that starts a shutdown ([fix/shutdown-hang-with-force](https://github.com/nitroos-org/reactos/commit/f38398670646b8633c00bab1122a6f94ceeb030a))
- WINSRV: Accept hard errors that come without a CSR thread ([fix/winsrv-harderror-null-thread](https://github.com/nitroos-org/reactos/commit/a4290dcbf54bba7259eb70e68b788542ea04e295))

</details>

<details><summary>WoW64 (36 fixes)</summary>

- CMAKE: Keep WoW64 table generation out of default native builds ([fix/wow64-native-i386-stubs](https://github.com/nitroos-org/reactos/commit/427fc062520d7e3b17ff659b3069c161e2e53d29))
- KERNEL32: Accept the DEP mitigation attribute from a WOW64 guest on amd64 ([fix/kernel32-wow64-dep-attribute](https://github.com/nitroos-org/reactos/commit/7656641d8873930456bf62bf09a7dceb394a5cb7))
- MSI: Treat a failed window enumeration like an incomplete list ([fix/msi-wow64-ca-honest](https://github.com/nitroos-org/reactos/commit/30b77862d886031f32fa6c5a93011c462c8a9da3))
- NTDLL: Initialize the native TLS list in WoW64 processes ([fix/wow64-tc32-tlslist](https://github.com/nitroos-org/reactos/commit/c8ac8e964823995f0372e99d61140a4ed1045552))
- NTDLL/WOW64: Keep the guest APC routine out of the callee's home space ([fix/wow64-ff32-apc-home-space](https://github.com/nitroos-org/reactos/commit/029c1d6e96cac503d72d1e0f0ad09364afd70b83))
- NTDLL/WOW64: Give the guest system call stubs the NT 5.2 x64 WOW64 layout ([fix/wow64-guest-stub-layout](https://github.com/nitroos-org/reactos/commit/0e7370f326e999ed65f7dd791462344ad87de2d6))
- NTOS:KE: Load the WoW64 FS base of a thread attached to another process ([fix/wow64-tc32-cmteb](https://github.com/nitroos-org/reactos/commit/6a317eb5731f82f6c6f6f873245359b3637cb378))
- NTOS:PS: Declare the WoW64 flag of PspSetProcessTlsInformation only where it is used ([fix/wow64-ff32-dynamic-tls](https://github.com/nitroos-org/reactos/commit/5f549a72d6f88fb0f25ff3e42df4f5f12a47a86d))
- NTUSER: Keep the client area when the frame changes in place ([fix/wow64-tc32-lister-framechanged](https://github.com/nitroos-org/reactos/commit/e124449b5127881897433df4335e711f0408a26d))
- RTL: Report the 32-bit modules of a WOW64 process in the debug buffer ([fix/tasklist-wow64-modules](https://github.com/nitroos-org/reactos/commit/483f4066939838fd03aa888fc74d12d1a82c959e))
- SYSWOW64: Install dwrite.dll and user32_vista.dll for 32-bit programs ([fix/wow64-ff32-syswow64-deps](https://github.com/nitroos-org/reactos/commit/a97cf79b13568e0c6d2a6db4897b3331170a2c9f))
- USER32: Align the MsgWaitForMultipleObjectsEx wait structure ([fix/wow64-idle-msgloop-spin](https://github.com/nitroos-org/reactos/commit/34fc0328e8efc8fc43c4af3d36c316e9d87a9f04))
- WOW64: Translate console screen buffer, code page, language and shutdown CSR calls ([fix/wow64-console-csr-batch](https://github.com/nitroos-org/reactos/commit/ae268e8250677a0c6e6bd80d04be4918dce1d763))
- WOW64: Check and copy the guest attribute values before creating the process ([fix/wow64-ff32-attribute-list](https://github.com/nitroos-org/reactos/commit/556dfced79703616d04199baef8f59413c1290e0))
- WOW64: Grow the guest stack before any local of the exception dispatch is written ([fix/wow64-ff32-exception-stack-limit](https://github.com/nitroos-org/reactos/commit/5d6a5dd48e6cfae42e620e2884c82ac119b42712))
- WOW64: Give the first guest thread a growable stack with a guard page ([fix/wow64-first-thread-stack-guard](https://github.com/nitroos-org/reactos/commit/ed5408f5a26ecb9b3e9e2ed33243ca2075ae324c))
- WOW64: Read the job information arguments once ([fix/wow64-job-information](https://github.com/nitroos-org/reactos/commit/38b135e2ab8bba9bc60fa22250077980ccfdbd74))
- WOW64: Translate NtPowerInformation for the fixed-size records ([fix/wow64-power-information](https://github.com/nitroos-org/reactos/commit/c4e9fc60a4a44c30a806618d3174e19e7dfb418c))
- WOW64: Translate NtQueryInformationProcess image file name classes ([fix/wow64-process-image-name](https://github.com/nitroos-org/reactos/commit/1c8ab233ecce06819e25febdbced51c7845178e5))
- WOW64: Translate more NtQueryInformationProcess classes ([fix/wow64-query-information-process](https://github.com/nitroos-org/reactos/commit/fef0409cfb8d6a30cd13881b9a411044a282cc6c))
- WOW64: Translate NtQueryVirtualMemory(MemorySectionName) ([fix/wow64-query-virtual-memory](https://github.com/nitroos-org/reactos/commit/7eb62166fbfe8187e13cf6cb58ea42dd4893802d))
- WOW64: Translate NtRaiseHardError ([fix/wow64-tc32-crashreport](https://github.com/nitroos-org/reactos/commit/c9c523c631b56034f622ec27f36c93805d64503e))
- WOW64: fix a security-related bug ([fix/wow64-token-dacl-label](https://github.com/nitroos-org/reactos/commit/ac2fecbf6d6654c59df726552d8d7f4e5da8c1a6))
- WOW64: Name the untranslated request in the unsupported diagnostics ([fix/wow64-unsupported-diag](https://github.com/nitroos-org/reactos/commit/52134ff90e129f02148c4b8f10ccb8ccec9b960e))
- WOW64/USER32: Review follow-up for the idle message loop test ([fix/wow64-idle-loop-followups](https://github.com/nitroos-org/reactos/commit/c57e3f7cbae890d97d1a29106ae6a354d3fc97ec))
- WOW64WIN: Keep the transition guard set on a popped callback frame ([fix/wow64-callback-return-intransition](https://github.com/nitroos-org/reactos/commit/1cc03ad63d92ef02ce15d6234fc67c0c1cd6b3e4))
- WOW64WIN: Guard checked-build-only services instead of dropping them ([fix/wow64-p3-l1-gen-dbg](https://github.com/nitroos-org/reactos/commit/133d8804260790900b2d9d63b33d8c98b4a2a6a5))
- WOW64WIN: fix a security-related bug ([fix/wow64-p3-l2-ime-probe](https://github.com/nitroos-org/reactos/commit/610e5567882d0e33c528e1db8b2dcfc9c53ee87a))
- WOW64WIN: Never forward an unreadable guest structure in its 32-bit layout ([fix/wow64-p3-l3-display](https://github.com/nitroos-org/reactos/commit/23aeabdaa0e5f340b691be9acab65f0bf711455c))
- WOW64WIN: Snapshot guest GDI structures and fix EnumObjects copy-back ([fix/wow64-p3-l4-gdi-extra](https://github.com/nitroos-org/reactos/commit/044bc060ca0bce2d902c1ef31430f4658abcc4f4))
- WOW64WIN: Copy back every mouse point the kernel fills ([fix/wow64-p3-l5-mousemove](https://github.com/nitroos-org/reactos/commit/c0bd55ad421aa59a1f49d20022e596de66293c9c))
- WOW64WIN: fix a security-related bug ([fix/wow64-p3-l6-rawinput](https://github.com/nitroos-org/reactos/commit/55bb168a2160a3003166dbd39867efa92562c65a))
- WOW64WIN: Refuse native HID preparsed data for 32-bit callers ([fix/wow64-p3-l7-misc-preparsed](https://github.com/nitroos-org/reactos/commit/b0b34895a40a1dc26c665e2610345a55d245d49b))
- WOW64WIN: Translate WM_MEASUREITEM and WM_DRAWITEM ([fix/wow64-tc32-ownerdraw](https://github.com/nitroos-org/reactos/commit/45d2e03ecf23a12b6cb75a638d77ce7fb80ee394))
- wow64win: wow64win: list the 39 bucket services in the generator's manual set [pick] ([main/wow64win-bucket-manual-set](https://github.com/nitroos-org/reactos/commit/9502f19be6c2b8b45e1947fb856f47ef2347d060))
- wow64win: wow64win: single generator regen after s1-s5 bucket merges; drop three reconciled duplicate thunks [pick] ([main/wow64win-stage1c-regen](https://github.com/nitroos-org/reactos/commit/1f53c219d25ef0bc67ed893e668c2aaf1ad19674))

</details>

<details><summary>Networking (57 fixes)</summary>

- AFD: Wait for in-flight transport requests before freeing a closed socket ([fix/afd-close-inflight](https://github.com/nitroos-org/reactos/commit/5466bb0f712709c4df4d09ec499dd912cf0d51f7))
- AFD: Complete a cancelled connect only after its transport connect, close the old endpoint on listen ([fix/afd-connect-cancel](https://github.com/nitroos-org/reactos/commit/bc2ba8b5023356cde36e6c108d0748017f8aa022))
- AFD: Issue the first listen from a work item and retry failed listens ([fix/afd-listen](https://github.com/nitroos-org/reactos/commit/b49924191a5557a904dbec84a0de6296b75d006c))
- AFD: Honour the listen backlog ([fix/afd-listen-backlog](https://github.com/nitroos-org/reactos/commit/a8f46b6d34404d7f5d78a930824fc78f7f6862b1))
- AFD: Release the buffers of a cancelled datagram receive ([fix/afd-recvdatagram-cancel-cleanup](https://github.com/nitroos-org/reactos/commit/6c16f86142e989c7f1d746a49e5327229ee81d6a))
- AFD: Scatter received datagrams over all buffers of the request ([fix/afd-recvfrom-multibuf](https://github.com/nitroos-org/reactos/commit/a52f46350bd0062d3cbbae0d96e57926ef946b24))
- AFD: fix a memory-safety bug ([fix/afd-security-core](https://github.com/nitroos-org/reactos/commit/eb2fbb213354746b55f9ba797d7550cf27eda473))
- AFD: Complete a select request whose poll could not be allocated ([fix/afd-select-alloc-failure](https://github.com/nitroos-org/reactos/commit/99d435d6ae181e65453cc738ba263c33f9b9d0c6))
- AFD: Check select requests and reference only sockets ([fix/afd-select-handles](https://github.com/nitroos-org/reactos/commit/bb23ac1a8fc3d338d28ba64ede20d933c6e2ad5e))
- AFD: Allocate the receive work item before opening the address ([fix/afd-udp-recv-rearm](https://github.com/nitroos-org/reactos/commit/fd9d19a90d7bc0986a8a706d790a2bc781925905))
- AFD/MSAFD: Put the AcceptEx initial data at the start of the buffer ([fix/afd-acceptex-initial-data-m8b1](https://github.com/nitroos-org/reactos/commit/892b4a8838dc9c255876177b77957f0debf8aeb8))
- AFD/MSAFD: Fail a second ConnectEx instead of freeing the buffer the first one uses ([fix/afd-connectex-overlap](https://github.com/nitroos-org/reactos/commit/21aa363d94e8545008cd6782b8f8e7226ce1d433))
- E1000: Reclaim every finished transmit descriptor ([fix/e1000-tx-reclaim-all](https://github.com/nitroos-org/reactos/commit/af06b043205de5ccfc9c5ad977419a152aba3904))
- IPHLPAPI: GetAdaptersAddresses: fill the interface luid and report the Windows 7 structure size ([fix/iphlpapi-adapters-luid-bestinterface](https://github.com/nitroos-org/reactos/commit/f19ca93b6da89a28a9c28f76a7069dd66ef11d11))
- IPHLPAPI: Implement GetBestRoute2 for IPv4 ([fix/iphlpapi-getbestroute2](https://github.com/nitroos-org/reactos/commit/9b7647ff5bc0ad55e28bbd6837ecc0be560bbcd1))
- IPHLPAPI: The Vista IP table getters fail instead of reporting success with no table ([fix/iphlpapi-ip-table-not-supported](https://github.com/nitroos-org/reactos/commit/1e2402a2b71015e4bf6b4e6f7fa7c2fdd8ed4aa3))
- IPHLPAPI: Add NotifyIpInterfaceChange and CancelMibChangeNotify2 ([fix/iphlpapi-ipinterface-change](https://github.com/nitroos-org/reactos/commit/d59e978ea5685811565942feb8d84b99d5e89bd3))
- IPHLPAPI: Add NotifyRouteChange2 and NotifyUnicastIpAddressChange ([fix/iphlpapi-notify-route-change2](https://github.com/nitroos-org/reactos/commit/2dc47e66875e763adbdeabf77b9fdc77b2c5002d))
- IPHLPAPI/IPHLPAPI_APITEST: List every TCP and UDP socket in the table functions ([fix/iphlpapi-tcpudp-all-rows](https://github.com/nitroos-org/reactos/commit/79bc675ad5b2e3295ca581d8724393bc5f67a7fd))
- MSAFD: Return INVALID_SOCKET from every WSPAccept failure exit ([fix/msafd-accept-invalid-socket](https://github.com/nitroos-org/reactos/commit/138bb32622cfd59f2ed210559dac63c53f08e939))
- MSAFD: Time out a receive only where it can be cancelled alone ([fix/msafd-socket-timeouts](https://github.com/nitroos-org/reactos/commit/73ca54872d03355f6f43e1a40d28e048ec4575a3))
- MSAFD: Fail rejected SIO_UDP_CONNRESET requests also when overlapped ([fix/net-udp-connreset-v2](https://github.com/nitroos-org/reactos/commit/bede2eac13fc886f4a9084c3a54623354e92cfd1))
- MSAFD: Leave the byte count of a failed send unchanged ([fix/tcpip-abortive-close](https://github.com/nitroos-org/reactos/commit/2641a1980a3f7153d059345253bfcc9cc078c0ae))
- MSAFD/WS2_32_APITEST: Let SO_UPDATE_CONNECT_CONTEXT run after getpeername ([fix/msafd-getpeername-connect](https://github.com/nitroos-org/reactos/commit/210e02b15f9c024692fec7996e725fa1566f927a))
- NDIS: Do not send queued packets from the interrupt DPC ([fix/ndis-dpc-send-budget](https://github.com/nitroos-org/reactos/commit/dc35710e39a62b1e84559c5e3945f801502ff9ff))
- NDIS: Pass the miniport's own context to MiniportHalt ([fix/ndis-halt-context](https://github.com/nitroos-org/reactos/commit/1686b1f7044eafc889512ecda69fafd60fcd2acb))
- NDIS: fix a security-related bug ([fix/p2-net](https://github.com/nitroos-org/reactos/commit/6576554d9f48d48619ab8b3287a3f3704fe6e146))
- NET: NET SHARE: accept printer and serial ports and the other paths Windows takes ([fix/net-share-device-path](https://github.com/nitroos-org/reactos/commit/3dc79c9398072e6e38de3ed82f1502c93e611f9c))
- NET: net start lists the started services and reports results like Windows ([fix/net-start-list](https://github.com/nitroos-org/reactos/commit/662f5a001535dd8a331bdfcddc7d44d4bf91b78e))
- NET: Implement NET VIEW and rewrite NET SHARE to match Windows ([fix/net-view-share](https://github.com/nitroos-org/reactos/commit/be71022d1f9459615d71b48d728fe0e66869d4ef))
- NETAPI32: Add NetGetAadJoinInformation and NetFreeAadJoinInformation ([fix/netapi32-missing-exports](https://github.com/nitroos-org/reactos/commit/8be6c1874c060109867562f1d38291c7cb03884e))
- NETCFGX: Fix the indentation of a trace in ExtractParameterValue ([fix/netcfgx-gcc13-indent](https://github.com/nitroos-org/reactos/commit/3f9d46eccc526aef1f177fb6169a247218ab27c0))
- RPCRT4: Let the reading thread cancel its own pipe read on server stop ([fix/rpcrt4-np-close-read](https://github.com/nitroos-org/reactos/commit/7cd8533b469dad676db9768852ad4d38c1992c63))
- RPCSS: Create and signal Global\ScmCreatedEvent ([fix/rpcss-scm-created-event](https://github.com/nitroos-org/reactos/commit/262f964815abdba01d7294a5b2b3cc787e241072))
- schannel: fix a security-related bug ([fix/schannel-cert-check-ordering](https://github.com/nitroos-org/reactos/commit/af2e84dfcd003864ca77d6a0d0f832c9d8634da8))
- SCHANNEL: fix a security-related bug ([fix/schannel-server-cert-validation](https://github.com/nitroos-org/reactos/commit/5f4ab40f29a24218f06ab1265c1d114c43737023))
- SRVSVC: NetrServerGetInfo: allocate the server name on its own ([fix/net-localgroup-server-info-v2](https://github.com/nitroos-org/reactos/commit/3f76980ef57f2d691829c8fd47c2d8330ce64760))
- TCPIP: Do not revive a closing address file in AddrFindShared ([fix/p2-tcpip-memsafety](https://github.com/nitroos-org/reactos/commit/dd52ec799acec04d05a816712a0c6467c47abbe1))
- TCPIP: Do not revive a dying address file in the receive search ([fix/tcpip-addrfile-ref](https://github.com/nitroos-org/reactos/commit/28babc677f4cc89034508d3fe2789d0f47e313d2))
- TCPIP: Do not touch a request the cancel routine does not own ([fix/tcpip-cancel-request](https://github.com/nitroos-org/reactos/commit/bf2b7021a565c38311837d5df4708c6e6354079f))
- TCPIP: Report exhausted ephemeral TCP ports as WSAENOBUFS ([fix/tcpip-ephemeral-port](https://github.com/nitroos-org/reactos/commit/53312e67db49bc57f3c5e12a2a44c8aaf5c405ab))
- TCPIP: fix a security-related bug ([fix/tcpip-icmp-options](https://github.com/nitroos-org/reactos/commit/57f4d2849c173853199fb8242f006b0f94f71027))
- TCPIP: Take only the ICMP replies that answer the echo request ([fix/tcpip-icmp-reply-match](https://github.com/nitroos-org/reactos/commit/6269b14ad2925bec9522f7a41ff44be2c561699a))
- TCPIP: fix a memory-safety bug ([fix/tcpip-ipv4-reasm-bounds](https://github.com/nitroos-org/reactos/commit/c5b6d432b5f00fb4915cf2d32bef2dec6bdc8759))
- TCPIP: fix a security-related bug ([fix/tcpip-ipv4-reasm-total](https://github.com/nitroos-org/reactos/commit/10ef9a6a9707f86ef3776da715a2d88b9d535d15))
- TCPIP: Keep the unspecified address of an address file across a connect ([fix/tcpip-listener-after-cancel](https://github.com/nitroos-org/reactos/commit/d01a34546ae7f8a69b559c94bcf9e2085d8df947))
- TCPIP: Coalesce media status changes in one worker per adapter ([fix/tcpip-media-status-order](https://github.com/nitroos-org/reactos/commit/9c7bd667dc069db2762fe6b277d9f700e0e27fb7))
- TCPIP: Return TCP ports in network order from the lwIP glue ([fix/tcpip-peer-port-order](https://github.com/nitroos-org/reactos/commit/c9e5bed199737326a0a1ce9bb62c4e2ecc81b381))
- TCPIP: Publish an interface's three TDI entities together ([fix/tcpip-socket-scale](https://github.com/nitroos-org/reactos/commit/44338a8e1cada51df6c9fcf57eaacb35359793e4))
- TCPIP: Let a SYN reopen a connection in TIME-WAIT ([fix/tcpip-timewait-reopen](https://github.com/nitroos-org/reactos/commit/3ef0e081c0bcd1fe56880cb38c9c44edf23704f0))
- TCPIP/AFD: Discard unread data when the peer resets the connection ([fix/tcpip-abortive-close-data](https://github.com/nitroos-org/reactos/commit/f1468a9a209c7a86013149ccbbedc966f8ab41d6))
- WININET: Fail a stalled read after the receive timeout, and report a damaged gzip body like Windows ([fix/wininet-gzip-stall-v2](https://github.com/nitroos-org/reactos/commit/7d45027d8a9f1570f8bd219acde7f72e555f9a60))
- WS2_32: gethostname: fail instead of returning an untouched or unterminated name ([fix/ws2_32-gethostname-errors](https://github.com/nitroos-org/reactos/commit/bec84ed077129dedd83f4c67aebdb862e6cf1740))
- WS2_32: Add GetHostNameW and GetAddrInfoExCancel ([fix/ws2_32-missing-exports](https://github.com/nitroos-org/reactos/commit/7350867149eddb98956033bc44eaaa07846e59d0))
- WS2_32: Size the query-set buffer with the alignment the copy uses ([fix/ws2_32-queryset-align](https://github.com/nitroos-org/reactos/commit/9453b74cc229d27cb75167ca12fe33195180942c))
- WS2_32: Retry WSAPoll only for a confirmed stale socket, and without waiting ([fix/ws2_32-wsapoll](https://github.com/nitroos-org/reactos/commit/57a1c6a72e5dd75b3e4ad6064a6dff5d155552e6))
- WS2_32: WSASendMsg: reserve the completion context before sending, leave the event alone when a routine is given ([fix/ws2_32-wsasendmsg](https://github.com/nitroos-org/reactos/commit/46ccaf4e64896c91ea89e92095c464a6fbf0fd24))

</details>

<details><summary>Audio and multimedia (6 fixes)</summary>

- MMSYS: Keep the volume tray icon when OK changes nothing ([fix/mmsys-tray-icon-unchanged](https://github.com/nitroos-org/reactos/commit/ac57e989fb963aeae9f51407f94ac2f003251223))
- SNDREC32: Do not hang on exit when the recording device failed to open ([fix/sndrec32-close-hang](https://github.com/nitroos-org/reactos/commit/abdd107b6613a3cfe213901db55ed50a75114804))
- SNDREC32: Say once that there is no recording device ([fix/sndrec32-no-input-device-v3](https://github.com/nitroos-org/reactos/commit/4db60c2901a2b03d982db1f733279a55c9ee7fb3))
- WINMM: Load the multimedia drivers on first use, not in DllMain ([fix/winmm-lazy-drivers](https://github.com/nitroos-org/reactos/commit/f10b55a7ff07e55c2dcaacd83b69ebbb09ee42b8))
- WINMM: Hold the system timer resolution while timeBeginPeriod is active ([fix/winmm-timebeginperiod-resolution](https://github.com/nitroos-org/reactos/commit/6693aa6d63a6e2a0a34073e5408c1e47309db0bf))
- WINMM: Read the QPC frequency once in timeGetTime ([fix/winmm-timegettime-div0](https://github.com/nitroos-org/reactos/commit/f2301e5030a1f60126d2a391b6d8511255fda11b))

</details>

<details><summary>Storage, USB, PnP and drivers (6 fixes)</summary>

- ATAPI: Flush the write cache after a FUA write on disks without NCQ ([fix/atapi-fua-flush](https://github.com/nitroos-org/reactos/commit/8360dcbfdfb5a8eee876be05988a0d4326570e3f))
- hid: fix a security-related bug ([fix/hidparser-descriptor-bounds-r2](https://github.com/nitroos-org/reactos/commit/237085375d07b0d1cf45238899e6a82fd5a0575c))
- MOUHID/NTUSER: Fix absolute pointer scaling and the move to (0, 0) ([fix/abs-pointer-mapping](https://github.com/nitroos-org/reactos/commit/188ca9fa0bfcc9988f164e9508758f0966253cb9))
- MOUNTMGR: Link one stored volume name, and keep offline and saved links right ([fix/mountmgr-stored-links](https://github.com/nitroos-org/reactos/commit/1c7dd9992ef828296054e96dbfca5338b1c49416))
- PCI: Make BAR-sizing failure handling safe against the two-pass query ([fix/pci-bar-sizing-decode-off](https://github.com/nitroos-org/reactos/commit/91f3e15da57697c293e1a24d7a3f8e70c3e35980))
- USBUHCI: Poll interrupt endpoints at their period ([fix/usbuhci-drag-interrupt-poll](https://github.com/nitroos-org/reactos/commit/e02645c587f2c15894e44e58911c9a39f99eeaf5))

</details>

<details><summary>Shell, explorer and common controls (50 fixes)</summary>

- BROWSEUI: Keep the last results and the final status of a finished search ([fix/shellfind-search-complete](https://github.com/nitroos-org/reactos/commit/4b089240d68d289edb6c003eb078aa093c7ab2ae))
- BROWSEUI/EXPLORER: Keep the taskbar toolbars across logons ([fix/taskbar-toolbars-persist-v3](https://github.com/nitroos-org/reactos/commit/32d75e0450ce5d6e90b68a1cdc4a9bc61e6ced04))
- BROWSEUI/FONTEXT: Search: list the items of the Fonts folder ([fix/shellfind-font-folder-results-v2](https://github.com/nitroos-org/reactos/commit/c56e3d5307a30e75516230022181244aa92c9468)) — fixes [CORE-16444](https://jira.reactos.org/browse/CORE-16444)
- BROWSEUI/SHELL32: Ask for a disk when opening an empty drive ([fix/explorer-insert-disk](https://github.com/nitroos-org/reactos/commit/cbe26fad60ee04a40f3881ac105a56a7b72c6383))
- CMD: Keep the console cursor size at the prompt ([fix/cmd-cursor-size](https://github.com/nitroos-org/reactos/commit/29ecd7336e27ab511a44e7db162d0ea448c7a73b))
- CMD: Add the ftype internal command ([fix/cmd-ftype](https://github.com/nitroos-org/reactos/commit/01737a9fe0c2596838dbc2443416b0a7fd644dec))
- CMD: Start the external programs of a pipeline directly ([fix/cmd-pipe-direct-exec](https://github.com/nitroos-org/reactos/commit/9876d73dcef72b890ae424af9395f8a4f60393b8))
- CMD: Write redirected output in the console code page by default ([fix/cmd-redirect-ansi](https://github.com/nitroos-org/reactos/commit/25a3be3914f44d06b7225f2e21cdac91bb22e5a6)) — fixes [CORE-14795](https://jira.reactos.org/browse/CORE-14795)
- CMD: Run only files with a PATHEXT extension for a name without one ([fix/cmd-search-extensionless](https://github.com/nitroos-org/reactos/commit/a2cf87a2385c45912696d67519e596a4174dca56)) — fixes [CORE-12604](https://jira.reactos.org/browse/CORE-12604)
- CMD: start: give the program its name as typed ([fix/cmd-start-command-line](https://github.com/nitroos-org/reactos/commit/34efc0ffe44ab8d3e79ce4730433613d36226fe0))
- COMCTL32: Implement ImageList_WriteEx ([fix/comctl32-missing-exports-v2](https://github.com/nitroos-org/reactos/commit/f264240c6f5daa5b83af68d62709bcd47fc447e5))
- COMCTL32: Keep the wizard caption on a page that has no title ([fix/comctl32-propsheet-title](https://github.com/nitroos-org/reactos/commit/d99b70541d359a58f062d3fac4840812991db9c6)) — fixes [CORE-20687](https://jira.reactos.org/browse/CORE-20687)
- COMCTL32: Export TaskDialog and TaskDialogIndirect, number the version 6 icon exports like Windows ([fix/comctl32-v6-ordinals](https://github.com/nitroos-org/reactos/commit/1c5a339c22147105eff7af161e14549f8ed1d938))
- COMCTL32: Send a full NMITEMACTIVATE for Enter in the list-view ([fix/listview-enter-itemactivate](https://github.com/nitroos-org/reactos/commit/07fdcc5f1a9b76e72936eab9ed1e5c438021afd1))
- COMCTL32: Toolbar: forward the notifications of its child controls to the parent ([fix/toolbar-forward-child-notify](https://github.com/nitroos-org/reactos/commit/424776c69fca2c96b33248738e0de4acc0eb3b77))
- COMDLG32: fix a memory-safety bug ([fix/comdlg32-canonical-path-overflow](https://github.com/nitroos-org/reactos/commit/9fb0c558b8b2a09f7083a5660573972032ffdd6d))
- COMDLG32: Add the default extension only to a name that has none ([fix/comdlg32-defext-keep-extension](https://github.com/nitroos-org/reactos/commit/a14b21ad5a83a3be5ef1e0b441a10b1ebb6343a2)) — fixes [CORE-20756](https://jira.reactos.org/browse/CORE-20756)
- COMDLG32: Fall back to the personal folder as documented ([fix/comdlg32-save-dialog-folder](https://github.com/nitroos-org/reactos/commit/78de99821d70c7bd25887ab176c36efcec67d14f))
- EXPLORER: Make "Show Quick Launch" show the Quick Launch toolbar ([fix/explorer-show-quick-launch](https://github.com/nitroos-org/reactos/commit/96117a2f8ff0b6ccfc18269339cbc75a3f22782a))
- EXPLORER: Never wait for another process's window on the shell thread ([fix/shell-no-blocking-sends](https://github.com/nitroos-org/reactos/commit/d81ea6eb3f95b2f6600bca20d06ea246bab68a0a))
- EXPLORER: Notice a full-screen window that moves or resizes and keeps its handle ([fix/shell-tray-topmost-fullscreen](https://github.com/nitroos-org/reactos/commit/2f00c35e48e26beb6ee237603e059f7b5c240313))
- IEFRAME: Save an Internet shortcut whose icon properties are still held open ([fix/ieframe-urlsave-open-properties](https://github.com/nitroos-org/reactos/commit/cdd934436dee6004aa97110932e20b026ea55f6a))
- KERNEL32: Fail foreign-machine images on 64-bit without a hard error ([fix/kernel32-amd64-foreign-image](https://github.com/nitroos-org/reactos/commit/dbdf7c33a0ac0a766bfdc4ff9d95e1160466329f))
- NETSHELL: Report that Repair is not supported from the folder menu ([fix/netshell-status-repair](https://github.com/nitroos-org/reactos/commit/0a72aefb849cef7d6285b8a16d4a7ce7eb944b35))
- NETSHELL/APPHELP: fix a security-related bug ([fix/p2-dlls-shell-print](https://github.com/nitroos-org/reactos/commit/430df20cb91478e490f7a9f057b7d3ef8e44627c))
- NTOBJSHEX: Show a Properties page for NT objects ([fix/ntobjshex-properties-v2](https://github.com/nitroos-org/reactos/commit/311117ce937b7257722c836c45b58fc92f640d6d))
- PROPSYS: Implement VariantCompare ([fix/propsys-variantcompare-v2](https://github.com/nitroos-org/reactos/commit/21d06586e5b66fd81fb92d7f27d52ee8ffbed027))
- SHELL32: Report a failed rename in a folder view ([fix/defview-rename-error-box](https://github.com/nitroos-org/reactos/commit/6e90e9541ff0abbcfc13150ffb2fdc76b108c79c))
- SHELL32: Count the size of items of other folders in the status bar ([fix/defview-statusbar-item-size](https://github.com/nitroos-org/reactos/commit/3920df73de1ded54bb9440a930d4d2c061299802))
- SHELL32: Let the Properties of several files change their attributes ([fix/filedefext-multi-attributes](https://github.com/nitroos-org/reactos/commit/b9d7f580d05dce1bffc0e1ccac6e62fdc1e6cd37))
- SHELL32: Implement IApplicationAssociationRegistration ([fix/shell32-app-assoc-registration](https://github.com/nitroos-org/reactos/commit/bea734aeaab150ce307138feaaea91dfa10ff4c6))
- SHELL32: Show no error box when the user cancels a copy ([fix/shell32-copy-cancel-silent](https://github.com/nitroos-org/reactos/commit/b5b1098edf879f0cffe4b8eb4f28185b7acea289))
- SHELL32: Do not set an unchanged drive label on OK ([fix/shell32-drive-label-unchanged-m](https://github.com/nitroos-org/reactos/commit/600f4fe60bf9a91057f7dd270100f807ab947c8d))
- SHELL32: Report the result of the drive Tools buttons ([fix/shell32-drive-tools-honest](https://github.com/nitroos-org/reactos/commit/869e1175f5026bd9c46de8b780ef42bc30919bee))
- SHELL32: Pass the ShellExecuteEx directory to the context menu handler ([fix/shell32-exec-context-menu-directory](https://github.com/nitroos-org/reactos/commit/8d089d7697b4e47b9b0937297caf9c76e75397f4)) — fixes [CORE-19855](https://jira.reactos.org/browse/CORE-19855)
- SHELL32: Fonts folder shortcut: bind the font shell extension ([fix/shell32-fonts-folder-fontext](https://github.com/nitroos-org/reactos/commit/524f53e771c54432145d5057100651b7bfd0e2a2))
- SHELL32: Expand a default-user known folder value that starts with another variable ([fix/shell32-known-folder-defs](https://github.com/nitroos-org/reactos/commit/4f392b70c80e21a9bce7fcc18d84d70b4d1b4937))
- SHELL32: Implement SHGetKnownFolderPath and related functions ([fix/shell32-known-folder-path](https://github.com/nitroos-org/reactos/commit/3dcc19baa955b0e42c674e34a6982586e1019b2d))
- SHELL32: Make Yes the default of the Empty Recycle Bin question ([fix/shell32-recycle-confirm-default](https://github.com/nitroos-org/reactos/commit/bb582f86133556ef9e57fc6f9907eaddb11439d8))
- SHELL32: Honor CMIC_MASK_NOASYNC for Recycle Bin item properties ([fix/shell32-recycle-item-props](https://github.com/nitroos-org/reactos/commit/0e4bacb8262d56113e935a9b4743e877af07537c))
- SHELL32: Keep the icon and save the comment of a shortcut ([fix/shell32-shortcut-comment-icon](https://github.com/nitroos-org/reactos/commit/976378b860678d57e67456d2d7838a3e5f7d809f))
- SHELL32: Implement SHGetStockIconInfo and stop the NT 6 stubs from killing callers ([fix/shell32-vista-stubs](https://github.com/nitroos-org/reactos/commit/f64c9661ff0aa852bca62bf244ff53a40dd2e53e))
- SHELL32: Add SHGetPropertyStoreForWindow ([fix/shell32-window-property-store](https://github.com/nitroos-org/reactos/commit/1e64c43806f3836e56d6b3d803a04d609abdebc9))
- SHELL32: Do not set folder attributes when reading them failed ([fix/shellpath-attr-read-check](https://github.com/nitroos-org/reactos/commit/abe63f45ba6f98b8f360bbf0054bebbaf655147f))
- SHELL32/USRMGR: Run as on program shortcuts; enable Reset Password ([fix/shortcut-runas-reset-password-v2](https://github.com/nitroos-org/reactos/commit/4dc803a91336157d4947a697746c9d34b9baeb7c))
- URLMON: fix a memory-safety bug ([fix/browser-heap-corruption](https://github.com/nitroos-org/reactos/commit/78dc648bad2eab7eb3d5d8d3373f3382d6c24f7f))
- USER32: Keep icon identifiers apart from the handle array on 64-bit ([fix/pickicon-sparse-grid](https://github.com/nitroos-org/reactos/commit/1b7a175ec8d46c549293eecc254c3eb76f33568c))
- UXTHEME: Free the window contexts on uahStop, not on uahShutdown ([fix/uxtheme-defer-hook-shutdown-cleanup](https://github.com/nitroos-org/reactos/commit/81255dca8fd43023c7812736c3b343e5888b3fad))
- UXTHEME: Add BeginPanningFeedback, UpdatePanningFeedback and EndPanningFeedback ([fix/uxtheme-panning-feedback](https://github.com/nitroos-org/reactos/commit/dec7e1677609bbc0bce395124732ffe46a062e91))
- UXTHEME: Number the named functions as Windows 10 does ([fix/uxtheme-win10-ordinals](https://github.com/nitroos-org/reactos/commit/f192df9f4f2e2d7afc6cc2a84e1dd96e9d0a971f))

</details>

<details><summary>Setup and boot (24 fixes)</summary>

- BOOTDATA: Default "Show Control Panel in My Computer" to checked ([fix/folderopts-cpl-default](https://github.com/nitroos-org/reactos/commit/54d788b35991637e1a763ad99e544dacfc1c3f0c))
- BOOTDATA/KERNEL32_APITEST: Drop internal project names from comments ([fix/remove-internal-names](https://github.com/nitroos-org/reactos/commit/fddaeeeb42574801bf9e034c9af72f127c3281ec))
- DEVMGR: Report a failure to enable or disable a device ([fix/devmgr-disable-honest](https://github.com/nitroos-org/reactos/commit/6c08280a20a363c2597fb20736fc49f2748c3f46))
- DEVMGR: Give the focus to OK when the problem button loses it ([fix/devmgr-troubleshoot-button](https://github.com/nitroos-org/reactos/commit/29d0fb267d0a851b838b3e75595cb5daad26403e))
- FREELDR: Apply a hive log only to the interrupted write it belongs to ([fix/freeldr-hive-log-rules](https://github.com/nitroos-org/reactos/commit/4cd2c3bee221a4ceb2984f6f092bab6ee57d4954))
- FREELDR: Read hive log dirty blocks from after the dirty vector ([fix/freeldr-log-offset](https://github.com/nitroos-org/reactos/commit/c6cc7434638a2507f66558d8fa331ffd05e95151))
- FREELDR: Check the NTFS attribute list context allocation ([fix/freeldr-ntfs-attribute-extents](https://github.com/nitroos-org/reactos/commit/ddf5d247a53391230bff61ece6fc573a9b858855))
- FREELDR: fix a memory-safety bug ([fix/freeldr-stall-calibration](https://github.com/nitroos-org/reactos/commit/a8f56d53e7c3ee0f4ba259070c04e4c9528e1ec1))
- HDWWIZ: Fail the search when a device that has a name does not answer ([fix/hdwwiz-search-honest-v3](https://github.com/nitroos-org/reactos/commit/369699aa19c15874ab1bb1184dba12085fc1952e))
- RAPPS: Say once that a 32-bit installer cannot run on 64-bit without WoW64 ([fix/rapps-amd64-32bit-installer](https://github.com/nitroos-org/reactos/commit/966166d99131653b77d241d95aaeafc7664e2ed6))
- RAPPS: Skip packages whose dependency did not install ([fix/rapps-dependency-failure](https://github.com/nitroos-org/reactos/commit/c3e6f1c79b3c0edf645fc38c5030a9596d64b897))
- RAPPS: Retry a busy server and report the HTTP status ([fix/rapps-download-retry](https://github.com/nitroos-org/reactos/commit/e3d89a394ede8e12ae51215415ec4ea97ab1b947))
- RAPPS: Do not call SHGetKnownFolderPath on NT5 ([fix/rapps-generate-nt5](https://github.com/nitroos-org/reactos/commit/856b15254e6ffc56c2bffaf3168c74585b74cc15))
- RAPPS: Count a cancelled installer as not completed ([fix/rapps-installer-exit-code](https://github.com/nitroos-org/reactos/commit/9a03473d8ee0385bf898a1998a0391c4cb227295))
- RAPPS: Ask before running a download that is a console program ([fix/rapps-standalone-program](https://github.com/nitroos-org/reactos/commit/1019fddfaa14cf122748573554c234ac298bae32))
- REACTOS/BOOTDATA: Default to NTFS in the graphical installer too ([fix/guisetup-ntfs-default](https://github.com/nitroos-org/reactos/commit/d23861e424f5e045b260803aa93f834dc41c209e))
- SETUPAPI: fix a security-related bug ([fix/setupapi-device-property-v2](https://github.com/nitroos-org/reactos/commit/9135a160b628c31ea6f007363579e978c7cdc738))
- SETUPAPI: Implement the disk space list drive and INF section functions ([fix/setupapi-diskspace-sections](https://github.com/nitroos-org/reactos/commit/9645971598c8eaae1ff54bd8624c12c9054c9515))
- SETUPAPI: Implement SetupAddToDiskSpaceList and SetupQuerySpaceRequiredOnDrive ([fix/setupapi-diskspace-sync](https://github.com/nitroos-org/reactos/commit/c522fad70bc26b130de19eddd5b22a0c26d9dec1))
- SETUPAPI: Ask for a restart when a running device gets its driver again ([fix/setupapi-reinstall-running-device](https://github.com/nitroos-org/reactos/commit/d057ed442fdf782345fe7be7bc40e1109fc8b2bb))
- SETUPAPI: Do not ask for a restart after the first install of a device that keeps its drivers ([fix/setupapi-started-first-install](https://github.com/nitroos-org/reactos/commit/b944a87d8faa7516fb6f6cba5fa03e5acb3ef393))
- SYSDM: Show the small dump for a CrashDumpEnabled value the dialog does not know ([fix/sysdm-crashdump-values](https://github.com/nitroos-org/reactos/commit/be277623784ec99ef8c35aff3a1d3ed106ca4fa9))
- SYSDM: Grey out the Error Reporting button ([fix/sysdm-error-reporting-disabled](https://github.com/nitroos-org/reactos/commit/70573d89f357da63f9d49bbddf8e3f627c48f915))
- SYSDM: Implement the processor scheduling radios of Performance Options ([fix/sysdm-processor-scheduling](https://github.com/nitroos-org/reactos/commit/c52abed52647e4aefb97c70a1ee8f92e91515fd4))

</details>

<details><summary>Printing (6 fixes)</summary>

- COMDLG32/NOTEPAD: Report a printer device context that cannot be created ([fix/print-dc-failure-honest](https://github.com/nitroos-org/reactos/commit/ce0e343058ed60392f955cb17ceef74063603fe8))
- LOCALSPL: Schedule a job only through the handle that added it ([fix/localspl-addjob-other-handle-v2](https://github.com/nitroos-org/reactos/commit/cd0aa56fc4eec29df6233f50c76aeddeec13d08b))
- LOCALSPL: Keep every job at its own sorted place in the printer queue ([fix/localspl-delete-printer](https://github.com/nitroos-org/reactos/commit/ed076b39229e3c9638326f78a5040673c1c626cf))
- LOCALSPL/WINSPOOL: Print a document into the output file given to StartDocPrinter ([fix/localspl-print-to-file](https://github.com/nitroos-org/reactos/commit/77168743aa3164d52c73300174089da4b2a6de9a))
- SHELL32: Add a context menu for printers in the Printers folder ([fix/printers-folder-verbs](https://github.com/nitroos-org/reactos/commit/cedadb919efc5d7b6d698da601c882529d54de4f))
- WINSPOOL: AbortPrinter: keep a spooled document whose abort failed ([fix/printers-abortprinter-v3](https://github.com/nitroos-org/reactos/commit/a2a7b18ca2364c7b108791cb1bd7c47fb632bf19))

</details>

<details><summary>Services, security and profiles (22 fixes)</summary>

- ADVAPI32: Implement CloseTrace ([fix/advapi32-closetrace](https://github.com/nitroos-org/reactos/commit/ec804b17f9953a92b766836a1855a07ec01c11c4))
- ADVAPI32: Parse the S-R-I-S string of ConvertStringSidToSidW strictly ([fix/advapi32-convert-string-sid](https://github.com/nitroos-org/reactos/commit/9bb9005936e7f4f25b4672c3eeaf7e4200f30a2c)) — fixes [CORE-8717](https://jira.reactos.org/browse/CORE-8717)
- ADVAPI32: Fail EncryptFile instead of reporting success without encrypting ([fix/advapi32-encryptfile-honest](https://github.com/nitroos-org/reactos/commit/28eb46379e5730660776a315a809efe5ae710af8))
- ADVAPI32: Return the key class from RegEnumKeyExA ([fix/advapi32-enumkey-class](https://github.com/nitroos-org/reactos/commit/6e9774c0a4af6d4a70753af57e6f3eb2c7e7a495))
- ADVAPI32: fix a security-related bug ([fix/advapi32-equaldomainsid](https://github.com/nitroos-org/reactos/commit/4c04275525dc1845043fa1a235112e16a07d1541))
- ADVAPI32: fix a security-related bug ([fix/advapi32-regenumvalue-terminator](https://github.com/nitroos-org/reactos/commit/baa909277716f4d7ed941cb96dcb1633aed04b1c))
- ADVAPI32: fix a security-related bug ([fix/advapi32-reggetvalue-expand](https://github.com/nitroos-org/reactos/commit/e07c5b358855d4b886a839d9e729bf556d3573c3))
- ADVAPI32/ADVAPI32_APITEST: Export the event provider functions ([fix/advapi32-event-provider](https://github.com/nitroos-org/reactos/commit/e7fcfc3800b191c95b9539f8ce3232ef5b796dcf))
- ADVAPI32/ADVAPI32_APITEST: fix a security-related bug ([fix/sddl-rights-numeric](https://github.com/nitroos-org/reactos/commit/cb3ced5fdc24a7c14a1f079d839be480f7494862))
- LSASRV: Unlink the deregistered logon context, not its successor ([fix/lsa-deregister](https://github.com/nitroos-org/reactos/commit/f3e1aa617e65578f0a416483a27a2e620a08f2da))
- NTDLL/ADVAPI32: Add EtwEventSetInformation and EnableTraceEx2 ([fix/advapi32-missing-exports](https://github.com/nitroos-org/reactos/commit/c9a266ba16dfb6f6484b54167cf5346324ad0bd6))
- NTMARTA/ADVAPI32_APITEST: Honour ACE inheritance flags and inherit from the parent on unprotected DACLs ([fix/ntmarta-inherit-acl](https://github.com/nitroos-org/reactos/commit/9e0655f183f9bfce772c89a73f9890f247dee133))
- NTMARTA/ADVAPI32_APITEST: fix a security-related bug ([fix/ntmarta-setentries-oldacl](https://github.com/nitroos-org/reactos/commit/3c877f3af0c9b7755d82bd000f01339f4d55f9c9))
- SERVICES: Store the FailureActions value in the layout Windows uses ([fix/hivesys-recovery-defaults](https://github.com/nitroos-org/reactos/commit/fb22433006f43f240e98c5baf6e630153fc85bf4))
- SERVICES: Start every own-process service in a process of its own ([fix/scm-own-process-image-v2](https://github.com/nitroos-org/reactos/commit/e6a8c02b33259d860353d2e9ebfb283527f3f0c7))
- TELNETD: Clear the stop flag of a run after the shutdown flag ([fix/telnetd-stop](https://github.com/nitroos-org/reactos/commit/45c1061970877993e385a3a538f596e6909e261c))
- UMPNPMGR: Initialize the notification lock before starting threads ([fix/umpnpmgr-init-order](https://github.com/nitroos-org/reactos/commit/5f3430ad626cf47dd20493fdc909cba8ac6476ed))
- UMPNPMGR: Report no dock station when there is no docking information ([fix/umpnpmgr-no-dock-info](https://github.com/nitroos-org/reactos/commit/55314903197aa04deab83dcbf84280f6105d4471))
- USERENV: Remove directory trees through handles ([fix/userenv-deleteprofile-check](https://github.com/nitroos-org/reactos/commit/bc71ac61a515ae307d411b64925a3eceb7c9e577))
- USERENV: Create the legacy profile junctions on NTFS ([fix/userenv-legacy-profile-junctions](https://github.com/nitroos-org/reactos/commit/ad207d52732f16d534a5c9734d930f745e564082))
- USERENV: Add DeriveAppContainerSidFromAppContainerName ([fix/userenv-missing-exports](https://github.com/nitroos-org/reactos/commit/1fc4df69931e47827d8ba735b40092dbef271676))
- USERENV/SHELL32: Take upstream's Vista profile layout series as it is ([fix/upstream-users-profile-layout](https://github.com/nitroos-org/reactos/commit/2c5c6e27bae09219a62dca251e9fb88b8786f80c))

</details>

<details><summary>User-mode system DLLs (67 fixes)</summary>

- CMAKE: Regenerate sdk/cmake/baseaddress.cmake: the i386 image of kernel32 no longer fits below ntdll ([fix/kernel32-volume-mountpoint-r1015](https://github.com/nitroos-org/reactos/commit/fe236f8237f13f2867886b629ff3c166e7ffe60b))
- CRT: Do not give DLLs a TLS directory they do not need ([fix/dll-no-crt-tls-directory](https://github.com/nitroos-org/reactos/commit/d8804816b3a429774d1bc5a633a709703a85a1e8))
- KERNEL32: EnumUILanguages: list the installed UI languages only ([fix/enumuilanguages-installed](https://github.com/nitroos-org/reactos/commit/2f8e0a9bff28ac8c4e004bb94448f3a914b8461d))
- KERNEL32: Always release gcsAppCert after the application certification setup ([fix/kernel32-appcert-lock-race](https://github.com/nitroos-org/reactos/commit/ebfec408b94dd24d8f01873bf8419927424fa93e))
- KERNEL32: Application recovery registration; restart settings as measured on Windows ([fix/kernel32-application-recovery](https://github.com/nitroos-org/reactos/commit/9e9b4f561da6132d4ae2a283d8f6a538595e4cb7))
- KERNEL32: Implement application restart registration ([fix/kernel32-application-restart](https://github.com/nitroos-org/reactos/commit/632cc8034617b0b37c1363e672e32208f73efb34)) — fixes [CORE-16061](https://jira.reactos.org/browse/CORE-16061)
- KERNEL32: Implement CreateEventExA/W and CreateMutexExA/W ([fix/kernel32-create-event-mutex-ex](https://github.com/nitroos-org/reactos/commit/5c957f560d794d11c7f4f4f25486cb256afb808f))
- KERNEL32: fix a security-related bug ([fix/kernel32-createfile-sqos](https://github.com/nitroos-org/reactos/commit/a2fadb3ff7902345aee8990e422b29594da1582d))
- KERNEL32: Implement CreateRemoteThreadEx ([fix/kernel32-createremotethreadex](https://github.com/nitroos-org/reactos/commit/bbf2938ad7ce70d6fefbba21b22fde7ad4353db4))
- KERNEL32: Implement QueryIdleProcessorCycleTime, QueryProcessCycleTime and QueryThreadCycleTime ([fix/kernel32-cycle-time](https://github.com/nitroos-org/reactos/commit/6e58a31aa1bc23c471a993d05b5b58752d5c05bb))
- KERNEL32: GetDynamicTimeZoneInformation: empty key names, result of GetTimeZoneInformation ([fix/kernel32-dynamic-time-zone](https://github.com/nitroos-org/reactos/commit/30577d877dc7f5f2805a62e7e0551d48f5727e60))
- KERNEL32: Honour FILE_FLAG_FIRST_PIPE_INSTANCE in CreateNamedPipeW ([fix/kernel32-first-pipe-instance](https://github.com/nitroos-org/reactos/commit/6687a834ee527baca7a2e976ea7a121018ae4237))
- KERNEL32: Read an I64 FormatMessage argument as 64 bits on 32-bit systems ([fix/kernel32-formatmessage-int64](https://github.com/nitroos-org/reactos/commit/a96335568d79b05b0ee8277326c64ab540f7d2ac)) — fixes [CORE-17317](https://jira.reactos.org/browse/CORE-17317)
- KERNEL32: Report the binary type of an image as Windows does ([fix/kernel32-getbinarytype](https://github.com/nitroos-org/reactos/commit/071d816c830882ed1ce3974554b145aab0b7881f))
- KERNEL32: Implement GetLogicalProcessorInformationEx ([fix/kernel32-logical-processor-ex](https://github.com/nitroos-org/reactos/commit/6b368cd4a50bc155918509e7d24b1101db5026c1))
- KERNEL32: Accept the mitigation policy process attribute ([fix/kernel32-mitigation-policy-attribute](https://github.com/nitroos-org/reactos/commit/a6012db2b2193e7db45041c3c83f232bf2eb6775))
- KERNEL32: Refuse PROC_THREAD_ATTRIBUTE_HANDLE_LIST instead of emulating it ([fix/kernel32-proc-thread-attribute-list](https://github.com/nitroos-org/reactos/commit/5856f2c746d1bd91135f82656f404852ff257115))
- KERNEL32: Sync profile.c with Wine 11.19 and map INI files through IniFileMapping ([fix/kernel32-profile-sync](https://github.com/nitroos-org/reactos/commit/9b644b68fd6cd4cde766f50f9efd43dd874e9690)) — fixes [CORE-16273](https://jira.reactos.org/browse/CORE-16273)
- KERNEL32: Implement ResolveLocaleName ([fix/kernel32-resolvelocalename](https://github.com/nitroos-org/reactos/commit/3e7e6a20743232576e687809b2db4148cdf89215))
- KERNEL32: Implement SetEnvironmentStringsW ([fix/kernel32-setenvironmentstrings](https://github.com/nitroos-org/reactos/commit/c1d8b0170fff8c93d25c772aa6c5b7624e38c399))
- KERNEL32: Implement SetFileInformationByHandle ([fix/kernel32-setfileinformationbyhandle](https://github.com/nitroos-org/reactos/commit/5476c605eebefed0b657b0e421a516187590856c))
- KERNEL32: Implement SetThreadErrorMode and GetThreadErrorMode ([fix/kernel32-thread-error-mode](https://github.com/nitroos-org/reactos/commit/476b3569f4db7c053fa3320d0a24aba12ed0a5b4))
- KERNEL32: GetTimeZoneInformationForYear: do not read a year value of more than 44 bytes ([fix/kernel32-timezone-for-year](https://github.com/nitroos-org/reactos/commit/4bc508d10a607ef311acf3fd734ded619be54c79))
- KERNEL32: Export the token functions that Windows 7 exports ([fix/kernel32-token-forwarders](https://github.com/nitroos-org/reactos/commit/4b0645fc9fd881560309dffab3447b7b1dfdc249))
- KERNEL32: Add WerRegisterRuntimeExceptionModule and WerUnregisterRuntimeExceptionModule ([fix/kernel32-wer-runtime-exception-module](https://github.com/nitroos-org/reactos/commit/3919a3b6cda59c8f0ca4bb2b12eefee5772d0bd8))
- KERNEL32: Add GetMaximumProcessorGroupCount, GetProcessGroupAffinity and SetWaitableTimerEx ([fix/kernel32-win7-thread-processor](https://github.com/nitroos-org/reactos/commit/af41ff507ad67fe3544d3e595814360f26b818ca))
- KERNEL32: Take the parent UI languages from the locale data ([fix/preferred-ui-languages](https://github.com/nitroos-org/reactos/commit/29dfa9100e15c09dd51c95cb6388b41418f7be00))
- KERNEL32: Report fail fast exceptions like unhandled ones ([fix/raisefailfast-report](https://github.com/nitroos-org/reactos/commit/b4ad2a8faf5ee0bc961fd43529e68a5e062a48ff))
- KERNEL32/KERNEL32_APITEST: Do not zero the tail of WIN32_FIND_DATA in FindFirstFile/FindNextFile ([fix/findfirstfile-keep-tail](https://github.com/nitroos-org/reactos/commit/89940c947af3d1880a6feb8153c80050488394c4))
- KERNEL32/KERNEL32_APITEST: Share the process UI languages with kernel32_vista, test the full language list and processors above 31 ([fix/kernel32-missing-exports](https://github.com/nitroos-org/reactos/commit/3a8e80a936801f7275423d13978679d9d2a2d968))
- KERNEL32/KERNELBASE: Export WaitOnAddress and WakeByAddress* from kernelbase only ([fix/waitonaddress-kernelbase-only](https://github.com/nitroos-org/reactos/commit/d8c1e90568699adcc0b3ea29f8fa3b418430952a))
- KERNEL32_VISTA: Implement GetFileMUIInfo ([fix/kernel32-getfilemuiinfo](https://github.com/nitroos-org/reactos/commit/3df03b4f16e589eaa58acfd66d3d60334ec4d28c))
- KERNEL32_VISTA: Require a file handle for the absorbed priority hint class ([fix/p2-usermode-kernel32](https://github.com/nitroos-org/reactos/commit/ed4147866471311babb9cb2cbdf20a0f455ffdf1))
- KERNELBASE: fix a security-related bug ([fix/kernelbase-interrupt-time](https://github.com/nitroos-org/reactos/commit/b9a5f86893da916be39012b6cf1b2794324fb85b))
- KERNELBASE: PathCanonicalizeW: only treat a whole ".." segment as a parent reference ([fix/shlwapi-path-dotdot-prefix](https://github.com/nitroos-org/reactos/commit/2264a530e0fc1ef84956ed1c9f945407adbb4670)) — fixes [CORE-20129](https://jira.reactos.org/browse/CORE-20129)
- NTDLL: Dynamic TLS: guarded header reads, a failed thread frees its stack ([fix/ldr-dynamic-tls](https://github.com/nitroos-org/reactos/commit/b539ffb4b75aa1e1b23835233aa34f0ea5bcf7f5))
- NTDLL: Unlink the FLS data of an exiting thread before freeing it ([fix/ldr-fls-before-tls-v3](https://github.com/nitroos-org/reactos/commit/54178f6d7d2902ecc990ac584143b473f238b12a))
- NTDLL: Honor the loadFrom path of a manifest file element in DLL redirection ([fix/ntdll-actctx-loadfrom](https://github.com/nitroos-org/reactos/commit/53e2c8a0ee496debe89db83ff5ae52e794d8a368)) — fixes [CORE-19707](https://jira.reactos.org/browse/CORE-19707)
- NTDLL: RtlQueryPerformanceFrequency always writes its output; relax the time test ([fix/qpc-unbiased-interrupt-time](https://github.com/nitroos-org/reactos/commit/766e6db02f95c8661c5b94a542b122499ca84c75))
- NTDLL: Heap walk: the ranges of a segment must be in ascending order and inside it, so a damaged list ends the walk ([fix/rtl-walk-heap](https://github.com/nitroos-org/reactos/commit/c56c49b05883800046399da8057b9edb82e03fff))
- NTDLL/ADVAPI32: fix a security-related bug ([fix/advapi32-add-mandatory-ace](https://github.com/nitroos-org/reactos/commit/929225ff09bbdb998800c4bcc62fece7213b5781))
- NTDLL/ADVAPI32: Implement the manifest-based event provider functions ([fix/etw-event-provider](https://github.com/nitroos-org/reactos/commit/f547ebc518fd00ac4e8b4e3043d16a4c44665fd1))
- NTDLL/KERNEL32: Restore the fiber checks inverted by the NT5-isms change ([fix/msvcrt-thread-detach-free](https://github.com/nitroos-org/reactos/commit/d71feff634d5d6d592adbf11b4d8e65b11e4ad35))
- NTDLL/KERNEL32: List the heaps of a process for the Toolhelp heap functions ([fix/toolhelp-heaps](https://github.com/nitroos-org/reactos/commit/cbb0effeb2e31732187fa26ca7625da71453ff14))
- NTDLL/NTDLL_APITEST: Report only the API set contracts the loader resolves, keep the shared UTF-8 decoder as it was ([fix/ntdll-missing-exports](https://github.com/nitroos-org/reactos/commit/d715d0f379c47e0ef31a8a3f3a4fc9f77dec7430))
- PSEH: Do not let a call before an x64 GCC try block return into it ([fix/x64-gcc-pseh](https://github.com/nitroos-org/reactos/commit/31d8fba88a49b0f102b188531158e7805cab3877))
- RTL: Do not lose condition variable wake-ups ([fix/rtl-condvar-lost-wakeups](https://github.com/nitroos-org/reactos/commit/dac3a7287a64f24773f96dcdb0ab8b428760d50f))
- RTL: Claim static critical section debug entries atomically ([fix/rtl-critsect-debuginfo-race](https://github.com/nitroos-org/reactos/commit/a3b056366437e59a14bf85254ee1d235ff9475b7))
- RTL: Copy environment variable values whole or not at all in RtlExpandEnvironmentStrings ([fix/rtl-expandenv-small-buffer](https://github.com/nitroos-org/reactos/commit/e0450ae0550c6b84e4db375648db42b5ad3612ae))
- RTL: Fix the cached walk in RtlGetElementGenericTable ([fix/rtl-generictable-walk](https://github.com/nitroos-org/reactos/commit/8463844c8667f974dac8d4eb7b925d672617a291))
- RTL: Do not commit past the end of a handle table reservation ([fix/rtl-handle-table-end](https://github.com/nitroos-org/reactos/commit/cb7ca8ea6316025b274a0a133f52610686c11dc2))
- RTL: Fill the whole tail pattern on 64-bit ([fix/rtl-heap-tail-pattern](https://github.com/nitroos-org/reactos/commit/0acb926f2639d71d737e14170eeb41e8131f856e))
- RTL: Answer RtlIsRangeAvailable for a window with Start above End ([fix/rtl-range-available-reversed](https://github.com/nitroos-org/reactos/commit/dd6742567c840bed31952921d4f0991425fa3fb7))
- RTL: fix a security-related bug ([fix/rtl-remote-modules-bound](https://github.com/nitroos-org/reactos/commit/6b332ccfa6a48f8633dde1dd56a0ea0f8a5d89b9))
- RTL: Block SRW lock waiters on a keyed event instead of sleeping in ticks ([fix/rtl-srw-backoff-convoy](https://github.com/nitroos-org/reactos/commit/3f120eca95f9fb81ed88837adde147f5e8fa99c1))
- RTL: Let SRW lock waiters give the processor away ([fix/rtl-srw-wait-backoff](https://github.com/nitroos-org/reactos/commit/2c0fc8da3ab60d83aaa142d5d05e7cd55f079fbe))
- RTL: Take the SRW wait block lock only on a lock word that has wait blocks ([fix/rtl-srw-wait-block-lifetime](https://github.com/nitroos-org/reactos/commit/45258a10b8666c8cf97e9a6b82fb1640819f6b9f))
- RTL: Do not start a wait callback after the wait was cancelled ([fix/rtl-wait-deregister](https://github.com/nitroos-org/reactos/commit/423a581b9a2a4095bfc45f6ea251c7800e6d57c0))
- RTL: Fix the shared count encoding in RtlTryAcquireSRWLockShared ([fix/srw-try-shared](https://github.com/nitroos-org/reactos/commit/52979b8c3b7c8f85d0d87793247693bc89cfbde3))
- RTL/NTDLL: Implement RtlAddGrowableFunctionTable, RtlGrowFunctionTable and RtlDeleteGrowableFunctionTable ([fix/ntdll-growable-function-tables](https://github.com/nitroos-org/reactos/commit/7850c61328b5806dfd6e223f82e7244dde06cd77))
- RTL/x64: Set EXCEPTION_TARGET_UNWIND after a collided unwind ([fix/rtl-amd64-collided-unwind](https://github.com/nitroos-org/reactos/commit/1290624eb8c02cb5523ab6e9bc7937b5ff396931))
- SDK/KERNEL32: Use the Windows layouts of the Toolhelp structures ([fix/toolhelp-x64-structs](https://github.com/nitroos-org/reactos/commit/9a33b3af64d0e605cd4e0ec600238196b24d1d95))
- SDK:RTL: Fail a NULL string default in RtlQueryRegistryValues ([fix/rtl-query-registry-default](https://github.com/nitroos-org/reactos/commit/056dfc4b60d6d0fa3ddff900b227b4347ef94bbe))
- UCRTBASE: Raise the exceptions of the C99 math functions ([fix/ucrtbase-c99-math](https://github.com/nitroos-org/reactos/commit/0ef691b3bc72d3578a9f8f4ac0fc8dd1370c965f))
- UCRTBASE: Load the x87 control word through the environment image ([fix/ucrtbase-fenv](https://github.com/nitroos-org/reactos/commit/faed9f5f2128561bcfdb00439118e982e3768574))
- UCRTBASE: lgamma(0) raises divide-by-zero; the _o_ gamma and logb variants leave errno alone ([fix/ucrtbase-gamma-logb](https://github.com/nitroos-org/reactos/commit/cfab89b8d75b10648d4da589b907078393e53a91))
- UCRTBASE: Report the math errors of the legacy functions like Windows ([fix/ucrtbase-math-errno](https://github.com/nitroos-org/reactos/commit/e8d8502ab207f1281855253f7a02f8210786c834))

</details>

<details><summary>Browser, COM and Wine imports (14 fixes)</summary>

- APISETS: Resolve the WinRT apisets to combase ([fix/apisets-winrt-combase](https://github.com/nitroos-org/reactos/commit/5d2d3b66f0a4cde0eb29aaa2a68bb1827d4d8407))
- CRYPTBASE: Add cryptbase.dll forwarder DLL ([fix/cryptbase-forwarder](https://github.com/nitroos-org/reactos/commit/ed7e480a123842e879f066d018f1690ddf7227c3))
- IFMON: Show the lease of a DHCP adapter in "show config" ([fix/ifmon-show-dhcp-config](https://github.com/nitroos-org/reactos/commit/8c740f01d7eff86f308c0bec93518fc9d4cd8713))
- KTMW32/NTDLL: Add ktmw32 and fail transactions cleanly ([fix/ktmw32-transactions](https://github.com/nitroos-org/reactos/commit/83fb6fec74596288346c30904b8c4b27dd369962))
- MSHTML: Read the raw HTTP headers as the ANSI text they are ([fix/mshtml-http-headers-ansi](https://github.com/nitroos-org/reactos/commit/e18fda464e0d89d4fd23cdb635d51f378ace5b9f))
- MSI: Give a package with ALLUSERS the all-users Start Menu and Desktop folders ([fix/msi-allusers-folders](https://github.com/nitroos-org/reactos/commit/e8b4ed38f2a539cc558592269f8ef21941dbd590))
- MSI: Publish the first feature to the texts that follow a SelectionTree ([fix/msi-seltree-initial-events](https://github.com/nitroos-org/reactos/commit/98e789b488c183ebd2247c8a6b8da788afa1b8c9))
- MSI/MSIEXEC: Log why a package was refused before its log opened ([fix/msi-early-failure-log-v2](https://github.com/nitroos-org/reactos/commit/f2ad212695e51bcaf196c865dbb1ffb89f88a753))
- NETID: Disable the Network ID button ([fix/netid-network-id-disabled](https://github.com/nitroos-org/reactos/commit/3d0bceb827a0e12ffd13e7066adc5b6ad58c6acd))
- PSAPI/PSAPI_APITEST: Read the lists of a WOW64 process again when they grow, signal the test child from the child ([fix/psapi-missing-exports](https://github.com/nitroos-org/reactos/commit/5784e0ef523d0369bbbaba549daa4d65ca0b4683))
- SHCORE/APISETS: Add GetFeatureVariant, RecordFeatureUsage, RecordFeatureError and UnsubscribeFeatureStateChangeNotification ([fix/shcore-missing-exports](https://github.com/nitroos-org/reactos/commit/721903e0b7470ddd28d40ffeae0b752835efa639))
- TDH/SDK: Import tdh.dll from Wine-11.19 ([fix/tdh-import](https://github.com/nitroos-org/reactos/commit/d926ceed6230ab36a49ad5ede0120607d675c83c))
- UIAUTOMATIONCORE: Add UiaDisconnectAllProviders ([fix/uiautomationcore-missing-exports-v2](https://github.com/nitroos-org/reactos/commit/9ede0086b67defee8dc138b4fad4ba4c0b41b249))
- URLMON: Run protocol tasks that were queued during a client Read ([fix/urlmon-read-task-queue-v2](https://github.com/nitroos-org/reactos/commit/a29b8321636bc32727a587d4de188a481f0bcef5))

</details>

<details><summary>Applications and tools (33 fixes)</summary>

- ACCESS: Fill the High Contrast color scheme list ([fix/access-high-contrast-schemes](https://github.com/nitroos-org/reactos/commit/63fd56cc41c87b0aca9974d24ab976b7f021306e))
- ACGENRAL: Import uxtheme only when a shim uses it ([fix/msvcrt-lock-recursion](https://github.com/nitroos-org/reactos/commit/4c76ce831d34ca5156e50d197e56da0ca174209b))
- APPWIZ/SYSSETUP: Provide Wine Gecko on amd64 ([fix/gecko-amd64](https://github.com/nitroos-org/reactos/commit/46307bf334cfccbde4256f05e7b58c08f73e5468))
- AT: Take the rest of the command line as the command ([fix/at-command-rest-of-line](https://github.com/nitroos-org/reactos/commit/6968d144c1fd716f27fe9f8a680342ce5301a683))
- CACLS: Refuse volumes without ACLs and report errors ([fix/cacls-fat-no-acls](https://github.com/nitroos-org/reactos/commit/e04c672cb6bb86d957198a53db561ca322765f3b))
- CHARMAP: Implement Search in the advanced view ([fix/charmap-search](https://github.com/nitroos-org/reactos/commit/56f44646a65550f33669e10fc56ba4847c23ca0d))
- CLEANMGR: Do not ask to delete files when nothing is ticked ([fix/cleanmgr-nothing-selected](https://github.com/nitroos-org/reactos/commit/38e2895d22f61df9982a9f34e4ba91c00c07d1ab))
- DISKMGMT: Shrink Volume shrinks the partition in place ([fix/dmshrink-dm-grow-r1015b](https://github.com/nitroos-org/reactos/commit/2e58894df95e0b7fcb1bfad10e9047e761b179b2))
- DISKPART: Clear the volume focus on create, keep numbers across all reads ([fix/diskpart-create-selects-volume](https://github.com/nitroos-org/reactos/commit/796b99bcb4ba607afef934df41c5ee562f30d6a6))
- DISKPART: Do not wait for a volume after resizing a partition without one ([fix/p2-usermode-cli](https://github.com/nitroos-org/reactos/commit/e6733a6857c725a0b921f2e14691bb84bbf7f77a))
- FIND: Never match an empty search string ([fix/find-empty-string](https://github.com/nitroos-org/reactos/commit/296151085b3e95812f86aaf67e0f6a2d25bf2a1d))
- FINDSTR: Scan only new input for line ends and report standard input read errors ([fix/findstr](https://github.com/nitroos-org/reactos/commit/2fe3b3380bcd457b088dcf6bf1e0ab0422f03e0c))
- JOY: Disable the Troubleshoot button ([fix/joy-troubleshoot-disabled](https://github.com/nitroos-org/reactos/commit/fb01838d7f518d045c796db681b38c36739234dd))
- KERNEL32/NTMARTA: fix a security-related bug ([fix/usermode-security-cluster](https://github.com/nitroos-org/reactos/commit/8d80b221ffa46d32cbe0371047cef8c07b13f39b))
- MAGNIFY: Disable the Help button, there is no help file ([fix/help-unavailable-disabled](https://github.com/nitroos-org/reactos/commit/5a03092962cdd75111e756a8604d5c4da784d3ec)) — fixes [CORE-20067](https://jira.reactos.org/browse/CORE-20067)
- MSCONFIG: Disable the startup selection that cannot be saved ([fix/msconfig-general-honest](https://github.com/nitroos-org/reactos/commit/f585dde006332f39cb379c5793d53d609e43fb2f))
- MSI/MSIEXEC: Report a package that cannot be opened as Windows does ([fix/msi-open-failure-codes](https://github.com/nitroos-org/reactos/commit/106fbcdf6c7b5c716d2ac08ac87d9ee297dc86e1))
- NOTEPAD: Warn before saving Unicode text as ANSI ([fix/notepad-ansi-save-warning](https://github.com/nitroos-org/reactos/commit/b6c4742886fbf175fe7e4aceb7faa8fde8e0117f))
- NOTEPAD: Make Replace All linear and undoable in one step ([fix/notepad-replace-all-linear](https://github.com/nitroos-org/reactos/commit/17d264ab5f802ed8d3eb19dcf8fd096d4917d188))
- REGEDIT: Pass the key path to the permissions dialog ([fix/regedit-permissions](https://github.com/nitroos-org/reactos/commit/31278d89eddbe5b1a9a1f3375dd38fbe8adcc75e))
- SCHEDSVC: Check stored schedules, arm the timer in UTC of the start date, lock at start ([fix/at-hang](https://github.com/nitroos-org/reactos/commit/c28c72a3d7c0e808c14f9e891a578eee139d0620))
- SCHTASKS: Report that the Task Scheduler is not available instead of doing nothing ([fix/schtasks-honest](https://github.com/nitroos-org/reactos/commit/123341247be5be783e6bed00697c6b53f61e0ac4))
- SERVMAN: Show the pending and paused service states ([fix/servman-pending-status](https://github.com/nitroos-org/reactos/commit/34ecb64433e275aa28e826afaf46ed01fffa135d))
- SERVMAN: fix a security-related bug ([fix/servman-recovery-save](https://github.com/nitroos-org/reactos/commit/b7be8dfcb79e844049455323d63a354f8f0cb678))
- SORT: Sort the named file and take the Windows options ([fix/sort-file-argument-v2](https://github.com/nitroos-org/reactos/commit/63cf20763a07a700317eb06090fd68cebfede961))
- TASKLIST: Accept the largest 64-bit filter value ([fix/tasklist-switches-v3](https://github.com/nitroos-org/reactos/commit/4467c08999ac00edaeda84bc5940ad4d318952dc))
- TASKMGR: Do not close on Enter ([fix/taskmgr-enter](https://github.com/nitroos-org/reactos/commit/015aab0b0d0c04e30caf28483a5c1d47c98eb083))
- TASKMGR: Show one CPU usage history graph per processor ([fix/taskmgr-per-cpu-graphs](https://github.com/nitroos-org/reactos/commit/049839771a03e3c57e49dd237615acb6dd3030b9))
- TELEPHON: Say that Phone and Modem Options is not available ([fix/telephon-not-available](https://github.com/nitroos-org/reactos/commit/b8a7abedfd969f0e07862669c39e5ca2dc255ef8))
- TELNET: Install telnet.ini and telnet.cfg ([fix/telnet-install-config](https://github.com/nitroos-org/reactos/commit/b5e19db1e584c47709cc4a7b25b1e65b1ead7206)) — fixes [CORE-12498](https://jira.reactos.org/browse/CORE-12498)
- TIMEOUT: End the wait only on a key press, not on a key release ([fix/timeout-wait](https://github.com/nitroos-org/reactos/commit/0e95215b82c61dc1769d86996d174694b4fd2d04))
- USER32: IsDialogMessageW: Stop the mnemonic search after one full pass ([fix/user32-dialog-accel-loop](https://github.com/nitroos-org/reactos/commit/ae102eefbd17144f8697093eed28a3aca34b7727))
- WORDPAD: Say that printing is not available instead of blank pages ([fix/wordpad-print-honest](https://github.com/nitroos-org/reactos/commit/af1dbff8c6d67cc6e938c5b02b9447c3ec3391cf))

</details>

<details><summary>Build, toolchain and API surface (10 fixes)</summary>

- APISETS: fix a security-related bug ([fix/apisets-real-hosts](https://github.com/nitroos-org/reactos/commit/b229be0aa30a1833363d455f6adc203ed950df35))
- APISETS: Host the shcore contracts that shcore implements in shcore.dll ([fix/apisets-shcore-hosts](https://github.com/nitroos-org/reactos/commit/b4d75640680f176f52ca9db5cb1bbedfea07acc2))
- APISETS/NTDLL: Ignore the minor version and the manifest when resolving API sets ([fix/apisets-minor-manifest](https://github.com/nitroos-org/reactos/commit/3ad4c066e85b6ac494e793c5791f594fc8c35825))
- include: About: keep the upstream version lines and fit the Nitro lines ([fix/nitro-version-string](https://github.com/nitroos-org/reactos/commit/75a6134fb6aa46ad3625efae9c13880d7cf90bbb))
- PSDK/CABINET_APITEST: Do not pack FDINOTIFICATION to 4 bytes on x64 ([fix/cabinet-fdi-x64-layout](https://github.com/nitroos-org/reactos/commit/2a6e7f5b31bef3c04a393d458c5f06adf736af9b))
- RTL/KERNEL32: Implement RtlFormatMessageEx and format messages through it ([fix/formatmessage-rtl-v2](https://github.com/nitroos-org/reactos/commit/9edb16a53513c90c1ed2b2e56517118fb7670f5b))
- RTL/TZLIB: Identify the current time zone by its key name alone ([fix/auto-dst-disabled](https://github.com/nitroos-org/reactos/commit/67694f3c2b21eafce9b6c68702b53914ce61ec03))
- SDK: Name the revision only from a build tag ([fix/version-revision-date-tag](https://github.com/nitroos-org/reactos/commit/b814861d5826e502b904b750df456046a1d78e0b))
- SDK:MC: Print whole addresses in the hard error texts on 64-bit ([fix/hard-error-address-amd64](https://github.com/nitroos-org/reactos/commit/d61f0afecf3951e52fa740c3b4761e59ae3bf312))
- VCRUNTIME: Fix _AddressOfReturnAddress for x64 GCC ([fix/x64-gcc-return-address](https://github.com/nitroos-org/reactos/commit/2aa7d91b4dcf0b8f081681c4ef361885f4e79374))

</details>

<details><summary>Tests only (26 fixes)</summary>

- ADVAPI32_APITEST: tests for a security-related fix [test-only] ([fix/logon-user-processes](https://github.com/nitroos-org/reactos/commit/1f5ab40693d094654ee904f131bca926fdff82cd))
- APITESTS: Link WoW64 services in static RTL tests [test-only] [pick] ([main/wow64-rtl-unittest-link](https://github.com/nitroos-org/reactos/commit/7426aa673f03210c7d54b155b8d4ee380e14c6bc))
- CRT_APITEST: strlen: clear the direction flag before calling ok() [test-only] ([fix/rosautotest-pipe-nul-m](https://github.com/nitroos-org/reactos/commit/27a1ad93210ba2a9fd7d00c95ae9d186f6eeb0ea))
- GDI32_APITEST: tests for a security-related fix [test-only] ([fix/d3dkmt-dcmem-probe](https://github.com/nitroos-org/reactos/commit/66bdb43cacd68820b0ece7d7422d9f506c850cc4))
- GDI32_WINETEST: Skip the font name checks for FontSubstitutes aliases [test-only] ([fix/gdi32-font-alias-families](https://github.com/nitroos-org/reactos/commit/957f72a208e45f2e05f06529dee6fb27f27d99ee))
- KERNEL32_APITEST: Expect the NTSTATUS in the BindIoCompletionCallback error code [test-only] ([fix/rtl-iocompletion-callback](https://github.com/nitroos-org/reactos/commit/b02e5a87455b7c2342ea00178375634d203cae20))
- KMTESTS:CC: Run the CcLazyWriteDelete test on ReactOS only [test-only] ([fix/cc-lazywrite-dirty-list](https://github.com/nitroos-org/reactos/commit/91f2c6249db853396d8040fe88c34593138e3615))
- KMTESTS:CC: Test concurrent exclusive pins in CcPinRead [test-only] ([fix/cc-pin-lost-race](https://github.com/nitroos-org/reactos/commit/3097d087d36e4c9d419d966c887cdb5266608a90))
- KMTESTS:CC: Do not pass NULL for required CcCopyRead parameters [test-only] ([fix/kmtest-cccopyread-contract](https://github.com/nitroos-org/reactos/commit/484b23f8e0669c582bccdae06214e95c0cb7b247))
- KMTESTS:IO: Call IoFastQueryNetworkAttributes from a system thread [test-only] ([fix/io-deletefile-handle-leak](https://github.com/nitroos-org/reactos/commit/0887a658f96d41351d0a2270c2946c0c9c47c194))
- MSI_WINETEST: Restore the end of test_selectiontree_events [test-only] [pick] ([main/msi-seltree-merge-fix](https://github.com/nitroos-org/reactos/commit/b6a4289b8b292596c158d52c5cc24ce280deffb2))
- NTDLL_APITEST: Do not expect a missed change for a watcher without a buffer [test-only] ([fix/fsrtl-notify-delete](https://github.com/nitroos-org/reactos/commit/eb8bb780232b2e6f2e5d27792738d55e3aaf7ceb))
- NTDLL_APITEST: tests for a security-related fix [test-only] ([fix/io-write-mdl-status](https://github.com/nitroos-org/reactos/commit/9a8182da2fc4699dd83dd976a56af8058351d610))
- NTDLL_APITEST: BadSegmentFault: accept the faulting instruction as the address [test-only] ([fix/ke-amd64-badss-record-leak](https://github.com/nitroos-org/reactos/commit/0ca6e3ef5b0609b23db6bd1f1b6c54570fb8e0cb))
- NTDLL_APITEST: tests for a security-related fix [test-only] ([fix/timezone-privilege](https://github.com/nitroos-org/reactos/commit/bca92924137c9aaffea0c7c89691bbd028aa263e))
- NTFS_APITEST: Expect what Windows does on the empty-name junction reopen [test-only] ([fix/ntfsng-relopen-junction-acl](https://github.com/nitroos-org/reactos/commit/23614592a13c90e022c1d13f18af787051d25fd9))
- ROSAUTOTEST: Keep the --list for a module pattern that ends in "test" [test-only] ([fix/rosautotest-named-test](https://github.com/nitroos-org/reactos/commit/3aa9063d912a8970cc74089e0df617a7e2726626))
- ROSAUTOTEST: Do not lose the rest of a run to a pipe left open by a test [test-only] ([fix/rosautotest-unique-pipe](https://github.com/nitroos-org/reactos/commit/9ebb183b5479b072e3b06356e382f02ed71cde0f))
- SETUPAPI_APITEST: tests for a security-related fix [test-only] ([fix/pnproot-double-free](https://github.com/nitroos-org/reactos/commit/7814ea2076dfdddd3c3c5aaf0406b8a488645fdc))
- stackoverflow-amd64-frame: tests for a security-related fix [test-only] ([fix/stackoverflow-amd64-frame](https://github.com/nitroos-org/reactos/commit/d3855aa29e0afa2af91be4cbafc76cddabc496f8))
- stackoverflowthread-t1-timeout: tests for a security-related fix [test-only] ([fix/stackoverflowthread-t1-timeout](https://github.com/nitroos-org/reactos/commit/a9524479ba1002b57379c4559b6b52a2dec8f475))
- USERENV_APITEST: Delete read-only, hidden and system entries in the DeleteProfile test [test-only] ([fix/userenv-deleteprofile-test-attrs](https://github.com/nitroos-org/reactos/commit/44a0a189344bafb96d8f47787be4e2d9adec5887))
- USERENV_APITEST: DeleteProfile: use todo_if(is_reactos()) for the loaded-hive check [test-only] ([fix/userenv-deleteprofile-todo](https://github.com/nitroos-org/reactos/commit/12a4463321e093a864ffc3285017d3a6d507d098))
- WIN32U_APITEST: tests for a security-related fix [test-only] ([fix/dxg-createsurface-probe](https://github.com/nitroos-org/reactos/commit/b3aadc547daf08981de5d91c4ec916ab02471798))
- WOW64_APITEST: Give the win32k test stubs a native i386 path [test-only] ([fix/wow64-test-stubs-native-gate](https://github.com/nitroos-org/reactos/commit/cc6d95668f6aef81f142cf0f6d78efc51a52aa86))
- WS2_32_WINETEST: Query the completion notification modes before closing the socket [test-only] ([fix/ws2-winetest-iocn-query](https://github.com/nitroos-org/reactos/commit/7ecaa32d7b71dc142c2e36c53a736b8bc18d4b28))

</details>


### Limitations

- Firefox sandbox: on 64-bit it starts at default levels but restrictions are not enforced (a test that tries to create files in 5 places: all denied on Windows 10, all allowed here). Do not treat the build as sandboxed. 32-bit Firefox runs with the sandbox off.
- Firefox ESR 140 and later do not fully run yet: `cryptbase.dll` is now provided, but they still need `QueryUnbiasedInterruptTimePrecise`, which ReactOS does not implement. ESR 128 is the tested version. The Firefox installers (NSIS) only run with the Windows 10 compatibility layer set.
- Known flaky areas: 32-bit Firefox https tab sometimes never loads (2 of about 8 runs); 64-bit Firefox parent spun at 95.7% CPU in 1 of 8 runs; about 3 of 45 boots hang in ipconfig before the network is up; the full test run shows 16 regressions against upstream, no bugchecks.
- WoW64 is amd64 only and opt-in; some 32-bit system calls are not thunked yet (about 250 debug messages per Firefox run), some console calls from 32-bit console programs fail, CreateProfile fails in 32-bit processes, and the 32-bit Total Commander installers use `Program Files`.
- NTFS: no repair tool beyond journal replay; a junction in the middle of a path returns an error; persistent-ACL support is not reported.
- SMP: more processors do not always mean more throughput (8 versus 4 vCPUs was within noise on Intel and not measurable on AMD hosts); cached parallel reads fall as vCPUs rise; i386 on AMD hosts is far slower than amd64 because every interrupt-priority change exits to the host.
- Display: the shadow framebuffer is one paged-pool block (about 33 MB at 4K); 3200x2400 can break into the kernel; 8 bpp and real VESA hardware are untested.
- Memory: private memory is not paged out, so heavy memory pressure can stall instead of failing cleanly.
- Btrfs: volumes spanning several disks (RAID, multi-device) are not mounted; Check Disk is not supported.
- Installing onto Btrfs from the graphical setup hangs or fails.
- Some reported kernel issues are still under investigation.

### Changes since the previous Nitro

This is the first Nitro release, so there is no previous Nitro to compare with. The complete list of what it contains is the Bug fixes section above (one line per fix branch) together with the tracks. For context, relative to the last internal changelog (main `44e1aa62b1d`, 2026-10-18):
- The upstream base moved from `6ba28adc72c` to `ac1ab9e3043` (two merges, not rebases); upstream's own C:\Users layout was adopted.
- Main moved on by six integration batches, to `23dd8f7e336`.
- The first patch series has 47 topics; a branding patch set is kept aside, and reactos#9618 is merged upstream and no longer counts as a fork change.
- Six experimental branches (an NTFS check tool, several Windows 6 API sets, a software OpenGL) were closed without merging.
