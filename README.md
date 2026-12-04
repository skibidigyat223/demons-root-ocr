# demons-root-ocr

A background dialogue OCR tool with a clipboard queue for **Demons Roots** on Linux.

Built for Hyprland and XWayland. It captures dialogue directly from the game window, extracts text using Tesseract OCR, and manages detected dialogue through a FIFO clipboard queue.

## Features

- Background game window capture using `xwd`
- Automatic window ID detection using `xdotool`
- Dialogue extraction using Tesseract OCR
- Image preprocessing with ImageMagick
- OCR stability checking to reduce inconsistent results
- Text filtering and duplicate detection
- FIFO clipboard queue to prevent unread dialogue from being overwritten
- Automatic clipboard updates when advancing the queue
- Dialogue history saved to a text file
- Desktop notifications for OCR events
- Background worker with start/stop toggle

## Requirements

- Linux
- Hyprland
- XWayland
- Bash
- Python 3
- xdotool
- xwd
- ImageMagick
- Tesseract OCR
- wl-clipboard
- libnotify
- util-linux (`flock`)

## Installation

Install the required dependencies on Arch Linux or CachyOS:

```bash
sudo pacman -S xdotool imagemagick tesseract wl-clipboard libnotify util-linux
```

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/demons-root-ocr.git
cd demons-root-ocr
```

Make the script executable:

```bash
chmod +x ocr-live
```

Install it locally:

```bash
mkdir -p ~/.local/bin
cp ocr-live ~/.local/bin/
```

## Configuration

The default configuration is designed for Demons Roots:

```bash
WINDOW_NAME="Demons Roots"
CROP="1380x130+280+875"
```

- `WINDOW_NAME`: Game window title used for automatic window detection.
- `CROP`: Dialogue region captured from the game window.

The window ID is searched automatically during each capture cycle, so restarting the game does not require manually updating the window ID.

The crop coordinates may need adjustment depending on the game resolution and dialogue layout.

## Usage

Start or stop the OCR worker:

```bash
~/.local/bin/ocr-live
```

The script runs in the background.

The first detected dialogue is copied to the clipboard immediately. Subsequent dialogues are stored in a queue until the current dialogue is advanced.

Get the next dialogue:

```bash
~/.local/bin/ocr-live --next
```

This moves the next queued dialogue into the clipboard.

## Hyprland Keybindings

Example configuration:

```lua
hl.bind("F8", hl.dsp.exec_cmd("~/.local/bin/ocr-live"))
hl.bind("DELETE", hl.dsp.exec_cmd("~/.local/bin/ocr-live --next"))
```

- `F8`: Toggle the OCR worker.
- `Delete`: Advance to the next queued dialogue.

## Output

Dialogue history:

```text
~/Documents/live_ocr.txt
```

Runtime data:

```text
$XDG_RUNTIME_DIR/ocr-live-$UID/
```

The runtime directory contains:

- `current.txt`: Currently active clipboard dialogue.
- `queue/`: Pending dialogue queue.
- `pid`: Background worker PID.
- `lock`: Queue synchronization lock.

## Reset Data

To clear the dialogue history, current dialogue, and pending queue:

```bash
STATE="${XDG_RUNTIME_DIR:-/tmp}/ocr-live-$UID"

rm -f "$HOME/Documents/live_ocr.txt"
rm -f "$STATE/current.txt"
rm -f "$STATE/queue/"*
wl-copy --clear
```

## Limitations

- Currently designed specifically for Demons Roots.
- Requires an XWayland game window.
- Uses fixed dialogue crop coordinates.
- Short or noisy OCR results may be filtered out.
- OCR accuracy depends on image quality and text visibility.
- The clipboard queue and history are stored locally.

## License

No license specified yet.
