# Useful Tools

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
  <img src="https://img.shields.io/badge/Dependencies-stdlib%20only-success?style=flat-square" alt="Standard library only">
  <img src="https://img.shields.io/badge/Interface-CLI-informational?style=flat-square" alt="Command-line tools">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License: MIT">
</p>

A small collection of practical command-line scripts I use for day-to-day file management and home-network administration. Each tool is standalone, dependency-light, and built to solve a real annoyance rather than a hypothetical one.

| Tool | Purpose | Language |
|---|---|---|
| [`organize.py`](organize.py) | Sort screenshots/photos into date-based folders using EXIF data | Python 3 |
| [`router_reboot.py`](router_reboot.py) | Scheduled auto-reboot of a Huawei EG8145V5 ONT router | Python 3 |

---

## organize.py

Sorts images into dated folders. Prefers the **EXIF capture date** (`DateTimeOriginal` → `DateTimeDigitized` → `DateTime`), and falls back to the earlier of a file's creation/modification time when EXIF is missing. Never overwrites: colliding names get `_1`, `_2`, … suffixes.

### Requirements

- Python 3.8+
- **Optional:** [Pillow](https://pillow.readthedocs.io/) for EXIF reading. Without it, the script falls back to filesystem timestamps and prints a notice.

```bash
pip install Pillow   # optional, enables EXIF-based dating
```

### Usage

```bash
python organize.py                          # organize the folder the script lives in
python organize.py /path/to/source          # organize a specific folder
python organize.py /path/to/source /path/to/dest
python organize.py /path/to/source --dry-run
python organize.py /path/to/source --move
python organize.py /path/to/source --by-month
python organize.py /path/to/source --flat
```

### Options

| Flag | Effect |
|---|---|
| `--dry-run` | Show what would happen without touching any files |
| `--move` | Move files instead of copying them |
| `--by-month` | Group by month only: `YYYY/MM-MonthName/` |
| `--flat` | Flat layout: `YYYY-MM-DD/` |

### Folder layouts

```
Default (day):     2024/03-March/15/photo.jpg
--by-month:        2024/03-March/photo.jpg
--flat:            2024-03-15/photo.jpg
```

### Example output

```text
Source:      C:\Pictures
Destination: C:\Pictures
Layout:      day
Found 3 image(s) to organize.

[Copy] photo1.jpg  ->  2024\03-March\15\photo1.jpg
[Copy] photo2.png  ->  2024\03-March\16\photo2.png
[Copy] shot.jpeg  ->  2023\11-November\02\shot.jpeg

==================================================
Processed: 3
Errors:    0
(Dry run - no files were actually modified.)
```

Supported image extensions: jpg, jpeg, png, gif, bmp, tiff, tif, webp, heic, heif, raw, cr2, nef, arw.

---

## router_reboot.py

A scheduled-restart tool for a **Huawei EG8145V5** ONT (fiber modem) router. It logs into the router's HTTP management interface, issues the board-restart command, waits for the device to come back online, and repeats on a fixed cooldown — useful for keeping a flaky ISP line fresh without babysitting it.

### How it works

1. Fetches a one-time login token from `/asp/GetRandCount.asp`.
2. Authenticates via `/login.cgi` (password is sent base64-encoded, as the router's own web UI does).
3. Retrieves an authenticated session token from `/html/ssmp/common/GetRandToken.asp`.
4. Posts the `ResetBoard` command. A dropped HTTP connection at this step is treated as **success** — the router went down mid-request, which is exactly the expected behavior.
5. Polls the router every 5 s until it responds, then waits the cooldown interval.
6. Loops forever; on any failure it prints the error and retries in 30 s.

### Requirements

- Python 3 (standard library only — no third-party packages)
- Access to the router's admin interface on the local network

### Configuration

Edit the constants at the top of the file:

```python
ROUTER_IP = "192.168.100.1"   # your router's admin IP
USERNAME  = "root"            # your router admin username
INTERVAL  = 300               # seconds to wait after each reboot (300 = 5 min)
```

**The router password is never stored.** It's prompted at runtime via `getpass`, so it never appears in the file, in shell history, or in any log.

### Usage

```bash
python router_reboot.py
```

```text
Huawei EG8145V5 automatic reboot
--------------------------------
Router: 192.168.100.1
Interval after reboot: 5 minutes

Router password: ********
Connecting to router...
Getting login token...
Logged in successfully.
Getting reboot token...
Sending RESTART command...
Router stopped responding — reboot command was triggered.
Waiting for router to come back online...
Router is back online.

Waiting 5 minutes before the next restart...
```

> ⚠️ This script **reboots your internet connection on a timer**. Run it intentionally, and confirm the interval is what you want before leaving it running.

---

## Project Structure

```
useful-tools/
├── organize.py         # EXIF/timestamp-based image organizer
├── router_reboot.py    # Huawei EG8145V5 scheduled reboot utility
└── LICENSE             # MIT
```

## License

MIT — see [LICENSE](LICENSE).
