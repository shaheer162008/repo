# Python Keylogger - Educational Purpose

⚠️ **WARNING**: This tool is for educational purposes only. Use it only on systems you own or have explicit permission to monitor.

## Features

1. **Automatic Keylogging**: Starts logging immediately when run
2. **Dual Format Logging**: 
   - Raw logs with timestamps (raw_logs.txt)
   - Readable format (readable_logs.txt)
3. **Internet Control**: Disable/Enable network adapters on command
4. **Easy Stop Control**: Multiple ways to stop the keylogger
5. **Persistent Logging**: Terminal stays open, logs continuously
6. **Admin Execution**: Batch file for automatic admin privileges

## Installation

1. Install required packages:
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install pynput
```

## Usage

### Method 1: Using Batch File (Recommended)
Simply double-click `run_keylogger.bat`. It will:
- Request administrator privileges automatically
- Run the keylogger with proper permissions

### Method 2: Manual Run
1. Open Command Prompt as Administrator
2. Navigate to the folder
3. Run: `python keylogger.py`

## Keyboard Shortcuts (Controls)

| Shortcut | Action |
|----------|--------|
| **F12 + Home** | Disable Internet (turns off network adapters) |
| **F12 + End** | Enable Internet (turns on network adapters) |
| **F12 + Delete** | Stop Keylogger (exits the program) |

## How It Works

- **Keylogs Folder**: Created automatically in the same directory
- **Raw Logs**: Timestamps + raw key data (raw_logs.txt)
  - Format: `YYYY-MM-DD HH:MM:SS.ffffff|Key.name`
  - Example: `2025-11-01 14:30:45.123456|Key.a`
- **Readable Logs**: Human-readable format (readable_logs.txt)
  - Shows actual characters typed
  - Special keys shown as `[KEY_NAME]`
  - Example: `Hello World[ENTER]`

## Files Generated

```
keylogs/
├── raw_logs.txt       (Timestamped raw key data)
└── readable_logs.txt  (Human-readable format)
```

## Important Notes

- Requires **administrator privileges** to control network adapters
- Console window stays open (can be minimized if needed)
- Logs are saved continuously in real-time
- **To Stop Keylogger**:
  - Method 1: Press **F12 + Delete** keys together
  - Method 2: Close the terminal window
  - Method 3: Open Task Manager and end the Python process

## Legal Disclaimer

This software is provided for educational purposes only. The creator is not responsible for any misuse or damage caused by this program. Always obtain proper authorization before monitoring any system.

## System Requirements

- Windows OS
- Python 3.6+
- Administrator privileges
# repo
