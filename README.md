# Sindoh model survey

A USB stick that maps out a Sindoh 3D printer's hardware and firmware, so
we can bring the [Klipper port](https://github.com/catawalks/sindoh-klipper) and
the [boot logo tool](https://github.com/catawalks/sindoh-boot-logo) to more
models. It **only reads**. It changes nothing on the printer, and the printer
boots normally afterwards.

The printer's own USB update runs it, so you don't need a serial cable, a
root shell or any extra software. It saves one text file on the stick. Send
us that file.

> **Status:** v1.3 fixes a fault that made v1.0 to v1.2 save **nothing**
> on the DP200 family and the 3DWOX 1 (reported by a 3DWOX 1 owner; if
> you tried before and got no file, please try again with v1.3). It runs
> on real hardware on a 3DWOX 1X and a 2X: a complete report in 15 to 25
> seconds, with the printer's screen and programs untouched. An owner's
> 3DWOX 1 sent a complete report too (v1.3, 2026-12-30). The DP200
> family and 7X are waiting for their first report. See
> [Tested so far](#tested-so-far).

## Supported printers

| Model | USB folder |
|---|---|
| DP200 / DP201 / Model 1 (Sindoh, Stanley, Leon3D, Mimaki) | `_update_rodin` |
| 3DWOX 1 | `_update_rodin_up` |
| 3DWOX 2X | `_update_rodin_prime` |
| 3DWOX 1X | `_update_rodin_1x` |
| 3DWOX 7X | `_update_rodin_h` |
| 3DWOX 30X | not yet: its update key is unknown |

Each printer only looks in its own folder. So one stick with all five
folders works on every model above.

## How to use it (Windows)

1. **Get the files.** On this page, click *Code* → *Download ZIP*. Unzip it.
   The ready-made folders are in `stick\`.
2. **Prepare a USB stick** formatted as **FAT32**. Most sticks up to 32 GB
   come that way. To check, right-click the stick in *This PC* →
   *Properties* and look at *File system*. To format, right-click → *Format...*
   → *File system: FAT32* → *Start*. **Formatting erases the stick.** Windows
   doesn't offer FAT32 for sticks over 32 GB, so use a smaller one.
3. **Copy the folders.** Copy all the `_update_...` folders from `stick\` to
   the top level of the stick, not into another folder. The stick should look
   like this:
   ```
   E:\
     _update_rodin\unmistakable_model_survey.she
     _update_rodin_up\unmistakable_model_survey.she
     _update_rodin_prime\unmistakable_model_survey.she
     _update_rodin_1x\unmistakable_model_survey.she
     _update_rodin_h\unmistakable_model_survey.she
   ```
   Make sure those folders hold **no other files**, especially no Sindoh
   `update.she`. The printer runs a firmware update right after the
   survey if it finds one.
4. **Eject the stick** in Windows (*Safely Remove Hardware*), then plug it
   into the printer while the printer is on, idle and not printing.
5. **Leave the stick in for 3 minutes.** **Nothing changes on the screen**:
   it looks like nothing is happening, but the survey is running in the
   background. Don't touch the printer meanwhile.
6. **Pull the stick out** after the 3 minutes. Nothing on the printer needs to
   be restarted.
7. **Find the report.** Put the stick back in your PC. The report is at the
   top level of the stick, named like
   `survey_RODUP_220111_1_3DWOX1_20261120-153000.txt` (firmware, model
   code, date). If it isn't there, look for `survey_started.txt`: the
   survey writes that note when it starts and removes it when the report
   is saved. Plug the stick into the printer again, leave it in for 5
   minutes, and if there is still no report, send us that note (or tell
   us that not even the note appeared). No note at all means the printer
   never started the survey: check that the folders are at the top level
   of the stick, and that the stick has a normal partition (a stick that
   Windows shows as one FAT32 drive is fine; if in doubt, delete its
   partition in Disk Management, create a new one and format it FAT32).
8. **Send us the file.** Open an issue on this repository and attach it,
   and say which printer it is (model and brand). Read it first if you
   like: it's plain text.

You can run it again at any time; each run makes a new file.

## What it collects

All of this describes the printer, not you:
- **Firmware:** the version tag from `/snapshot_version.sh` (read as text;
  the survey never runs it), the model variant (`RODIN_SUB`), the board name,
  the `auto_update.sh` version, and the busybox, OpenSSL and sqlite versions
  with the list of busybox commands.
- **The printer's database `/app/nvram/karas.db`:** its table layout, the
  row count of each table, and the contents of the machine and settings
  tables (`INST_MACHINE`, `CONF_*`, `MCONF_*`). Those hold the model code
  and the motion, temperature and fan settings. The survey reads a copy in
  memory, never the database itself. History and log tables are not read.
  The path is the same on every model: the DP200 / 3DWOX 1 `auto_update.sh`
  and the 2X, 1X and 7X `update.sh` all read it there. Sindoh's updates
  don't ship the database, though, so only the DP200's tables are known so
  far. The table layout in the report shows what the other models have.
- **Chip and kernel:** `/proc/cpuinfo`, memory, kernel version and boot
  command line, the memory map, interrupts, drivers and modules, the device
  tree (node names and `compatible` strings), and the kernel build config.
- **Storage:** the flash partitions (`/proc/mtd`, `/proc/partitions`, UBI
  volumes, mounts, free space) and the size and type of each disk. It
  records an **md5 checksum** of the first 256 KB of the boot partition, to
  tell boot loader builds apart. It never copies the data itself.
  It also lists the size of each folder at the top of the root and in
  `/app` (sizes only), to see what fills the flash.
- **U-Boot settings:** `fw_printenv` (read-only).
- **Hardware:** serial ports and which programs use them, `/dev`,
  `/sys/class`, buses, USB devices, I²C adapters (the list only; it doesn't
  scan the bus), and on the DP200 / 3DWOX 1 chip only, the GPIO input,
  output and direction registers (plain reads).
- **Software:** the running programs (`ps`), network interfaces, and the
  program and library file names. It lists the file names and sizes under
  `/app`, with an md5 checksum of each program there, and gives each
  folder's size. File contents are not copied.
- **The kernel log** (`dmesg`).

### What is hidden before the file is written

- **Wi-Fi:** network names (SSIDs) and keys. `wpa_supplicant.conf` and the
  saved-network table are never read. Anything after "ssid", "psk",
  "password", "passkey", "secret" or "token" is replaced with `<masked>`.
- **Accounts:** user ID and password, e-mail and SMTP settings, cloud and
  job-log server addresses, recently printed file names, location.
- **Serial numbers:** only the first half is kept (the start usually gives
  the model and production batch).
- **MAC addresses:** only the first half (the maker), `00:50:43:xx:xx:xx`.
- **IP addresses:** only the first two numbers, `192.168.x.x`.
- **Print files:** names ending in `.gcode`, `.gco`, `.3dw` or `.stl` become
  `<print file>`.
- **Printer id:** an 8-character checksum of the serial number and MAC. It
  lets us tell two reports from the same printer apart, and it can't be
  turned back into either.

### What it never does

- write to the flash (NAND or eMMC), an mtd partition, the U-Boot settings
  (no `fw_setenv`), `karas.db` or the filament cartridge chip;
- copy a flash image or any firmware file;
- move a motor, heat anything, reboot, scan for Wi-Fi or probe the I²C
  bus;
- run any of Sindoh's scripts;
- touch the screen or any running program. It shows no message (no
  `display.sh` or `tinydebug`, no LED) and never stops or restarts the
  touch screen program.

### Why there is no message on the screen

The printer's touch screen program (`/app/appBrowser`) draws over any
text a script shows, so a message is only visible if the survey stops it.
Builds that did stop it (shown as stock updates do, and started it again
afterwards) worked on a 1X, but the restarted touch screen stayed stuck at
"Booting: Please wait until booting is complete" and the printer needed a
power cycle. So the survey leaves the screen alone and runs in the
background.

The script is [`unmistakable_model_survey.sh`](unmistakable_model_survey.sh).
Every command in it has a time limit, and a failing command doesn't stop the
rest. The only files it writes are its report on the stick and scratch files
in `/tmp` (memory), which it deletes again.

## How it works

Every Sindoh model above has a stock `/app/auto_update.sh` that runs when a
USB stick is plugged in. It looks in the model's folder on the stick and,
for each `unmistakable*.she` file, decrypts it with the model's update key,
unpacks it to `/tmp` and runs the script inside. Then it runs a firmware
update if there is an `update.she`. The boot logo tool uses the same route.

`pack.py` makes those files: it packs the script (tar + bzip2) and encrypts
it with each model's key (Triple DES for the DP200 and 2X, AES-256 for the
others). It then decrypts each file again to check it. The keys are the ones
each model's `/app/crypto_key.dat` holds, and they are already public.

To rebuild the `stick\` folders after changing the script (Python 3.8 or
newer, nothing else needed):
```
python pack.py
```
`--out DIR` writes them elsewhere. The same script always gives the same
files.

## Tested so far

- `pack.py`: every `.she` decrypts with `openssl` (`des3 -md md5` and
  `aes-256-cbc -K -iv`, the way each model's `auto_update.sh` does it) and
  unpacks to the exact script.
- The script passes `sh -n` and ran under `dash` and `bash --posix` against
  a fake printer folder, which held a real DP200 `karas.db` and fake mtd,
  U-Boot, network and serial data. Checks:
  - no private value from that database (Wi-Fi names and keys, account,
    serial), MAC, IP or print file name appeared in the report;
  - a command that hangs is stopped after its time limit, and the rest
    still runs;
  - the script always exits 0, which the stock update needs, and cleans up
    `/tmp`;
  - when two copies start at once, the second does nothing. Some printers'
    USB hotplug runs the update twice for one stick (the 1X's
    `media.connect` runs it for `sda` and again for `sda1`). The running
    copy keeps the stick busy until its report is written. It writes only
    if the stick is still mounted, never into the printer's own `/mnt` folder.
    "Mounted" means the stick's own device: the 1X can list `/mnt/sda1`
    twice, a stale entry under the current one;
  - a stick pulled during the survey stops it at once, with no report;
  - with a fake running touch screen program, no screen program is
    started, and the fake one is left running untouched.
- **On printers:** on a 3DWOX 1X (`ROD1X_200916_2`), five runs, each
  with a complete report. **v1.1**: the report was on the
  stick within about 15 seconds, the screen stayed as it was, and the
  printer worked normally after the stick was pulled. (Two test builds
  that showed messages on the screen left it stuck at "Booting"; that is
  why v1.1 shows nothing.)
- **v1.2 (this release)** adds the size of each folder at the top of the
  root and in `/app` (to see what fills a 3DWOX 1's flash); that part
  ran on the 1X by hand (28 folders, a few seconds). The rest is v1.1.
- **v1.3 (this release)** fixes the check for "is the stick still in":
  it looked for the stick under `/sys/class/block`, which the 3.2 kernel
  of the DP200 family and the 3DWOX 1 does not have (it is built with
  the old sysfs layout, `CONFIG_SYSFS_DEPRECATED`). So on those printers
  v1.0 to v1.2 took the stick for pulled at the first step and saved
  nothing. The check now also looks in `/sys/block` and
  `/proc/partitions`, and the survey leaves `survey_started.txt` on the
  stick until the report is saved. Tested on the PC against each layout,
  and the whole v1.3 survey ran on a 2X, started by hand with its SD card
  standing in for the stick (`PRIME_210419_2`, 22 seconds,
  670 KB report). **First run on a 3.2 kernel printer: 2026-12-30**, an
  owner's 3DWOX 1 (`RODUP_200730_4`), a complete report in 41 seconds.
- **Known gap in v1.3:** the kernel log part shows the serial number of
  the USB stick itself (not the printer's) in full.
- The DP200 family and 7X have not run it yet. A DP200 that
  runs other firmware (for example a Klipper conversion) won't run it at
  all: it needs Sindoh's own firmware, whose USB updater starts it.

## License

GPL-3.0-or-later; see [LICENSE](LICENSE). `she_crypto.py` is copied from
[catawalks/sindoh-boot-logo](https://github.com/catawalks/sindoh-boot-logo).
