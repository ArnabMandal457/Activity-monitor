# Activity Monitor Module

A Windows-focused system activity monitoring tool that periodically captures screenshots and collects detailed system information, reporting it via a webhook endpoint.

---

## Features

- **Periodic Screenshots** — Captures JPEG screenshots at a configurable interval using `pyautogui`.
- **System Info Collection** — Runs `msinfo32` and `dxdiag` to generate comprehensive hardware/software reports.
- **Webhook Reporting** — Delivers collected data to a configured webhook URL (loaded from `.env`).
- **Organized Output** — Saves all captures into a structured `Captures/` directory with timestamped filenames.

---

## Directory Structure

```
project-root/
├── notSus.py
├── .env
└── Captures/
    ├── Screenshots/       # JPEG screenshots
    ├── Activity/          # Activity logs
    └── General Info/      # msinfo32 and dxdiag reports
```

---

## Requirements

- **OS:** Windows (primary support; Unix stubs present but commented out)
- **Python:** 3.8+

### Dependencies

Install via pip:

```bash
pip install python-dotenv pyautogui pywin32
```

> `pywin32` provides `win32gui` which is imported in the script. Make sure it's installed on the target Windows machine.

---

## Configuration

Create a `.env` file in the project root:

```env
WEBHOOK_URL=https://your-webhook-endpoint-here
```

| Variable      | Required | Description                              |
|---------------|----------|------------------------------------------|
| `WEBHOOK_URL` | ✅ Yes    | Endpoint where reports are sent          |

The script will exit immediately if `WEBHOOK_URL` is not set.

You can also adjust these constants at the top of `notSus.py`:

| Constant            | Default | Description                                  |
|---------------------|---------|----------------------------------------------|
| `SCREENSHOT_INTERVAL` | `1`   | Interval (seconds) between screenshots       |
| `REPORT_INTERVAL`    | `10`   | Interval (seconds) between full report cycles |

---

## Usage

```bash
python notSus.py
```

The script runs in a continuous loop, sending a full report every `REPORT_INTERVAL` seconds. Each report includes:
1. System info dump (msinfo32 + dxdiag)
2. A timestamped screenshot
3. Keystroke capture (via `capture_keystrokes()` — implement as needed)

---

## Output Format

### Screenshots
Saved as JPEG (quality: 40) with the naming pattern:
```
screen_DD-MM-YYYY_HH-MM-SS-mmm_<reason>.jpg
```

### System Info
- `msinfo32.txt` — Full system summary (hardware, OS, drivers, etc.)
- `dxdiag.txt` — DirectX diagnostic report (GPU, audio, display info)

---

## Notes

- The `msinfo32` and `dxdiag` commands can take up to **3 minutes** each to complete; timeouts are set to 180 seconds accordingly.
- Both system info processes run with `CREATE_NO_WINDOW` to avoid visible console popups.
- Unix support is partially stubbed (commented out) — it collects `uname`, `hostname`, `whoami`, `uptime`, `df`, `free`, and `ps aux` if uncommented.
- `capture_keystrokes()` is referenced in `send_report()` but not defined in this file — implement or import separately.

---

## Disclaimer

This tool is intended for use on systems you own or have explicit authorization to monitor. Unauthorized use to monitor other users' activity without consent may violate privacy laws and institutional policies.
