# demons-root-ocr

A background dialogue OCR tool with a clipboard queue for **Demons Roots** on Linux.

Built for Hyprland. It captures the game window directly using `grim`, extracts dialogue text with Tesseract OCR, and manages detected dialogue through a FIFO clipboard queue.

## Features

- Direct game window capture using `grim -T`
- Automatic game window detection using Hyprland and `hyprctl`
- No manual window ID configuration required
- Dialogue extraction using Tesseract OCR
- Image preprocessing with ImageMagick
- Automatic OCR polling every 0.3 seconds
- OCR stability checking to reduce incomplete or inconsistent results
- Text filtering and duplicate detection
- FIFO dialogue queue to prevent unread dialogue from being overwritten
- Automatic clipboard updates when advancing the queue
- Automatically clears the current dialogue when the queue is empty
- Dialogue history saved to a text file
- Desktop notifications for OCR events
- Background worker with start/stop toggle

## Requirements

- Linux
- Hyprland
- Bash
- grim
- jq
- ImageMagick
- Tesseract OCR
- wl-clipboard
- libnotify
- util-linux (`flock`)

## Installation

Install the required dependencies on Arch Linux or CachyOS:

```bash
sudo pacman -S grim jq imagemagick tesseract wl-clipboard libnotify util-linux
```

Clone the repository:

```bash
git clone https://github.com/skibidigyat223/demons-root-ocr.git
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

The default configuration is designed for Demons Roots.

The script identifies the game window using its window class and title:

- Window class: `demons-roots`
- Window title: `Demons Roots v1.02`

The window ID is detected automatically during capture cycles. Restarting the game does not require manually updating the window ID.

The dialogue crop uses fixed coordinates:

```bash
CROP="1380x130+280+875"
```

The crop coordinates may need adjustment depending on the game resolution and dialogue layout.

## Usage

Start or stop the OCR worker:

```bash
~/.local/bin/ocr-live
```

The script runs in the background.

The first detected dialogue is copied to the clipboard immediately. Subsequent dialogues are stored in a queue until the current dialogue is advanced.

Advance to the next dialogue:

```bash
~/.local/bin/ocr-live --next
```

When the queue contains another dialogue, it immediately replaces the current one.

When the queue is empty, the current dialogue is cleared and the worker waits for new dialogue.

## Hyprland Keybindings

This project uses Hyprland keybindings configured in the [End-4 Dotfiles](https://github.com/end-4/dots).

Add the following bindings to your `binds.lua`:

```lua
hl.bind("F8", hl.dsp.exec_cmd("~/.local/bin/ocr-live"))
hl.bind("DELETE", hl.dsp.exec_cmd("~/.local/bin/ocr-live --next"))
```

- `F8`: Toggle the OCR worker.
- `Delete`: Advance to the next dialogue or clear the current dialogue when the queue is empty.

### Related Configuration

- [End-4 Dotfiles](https://github.com/end-4/dots) — Hyprland configuration and keybinding framework used as a reference.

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

- `current.txt`: Currently active dialogue.
- `queue/`: Pending dialogue queue.
- `pid`: Background worker PID.
- `lock`: Queue synchronization lock.
- `worker.log`: Worker activity log.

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
- Requires Hyprland for automatic window detection.
- Uses fixed dialogue crop coordinates.
- Short or noisy OCR results may be filtered out.
- OCR accuracy depends on image quality and text visibility.
- The clipboard queue and history are stored locally.
- 
## Demo

https://github.com/user-attachments/assets/7121e3fb-2ae9-4b63-8ad7-52ca7dbf953e

*Note: The OCR may occasionally produce imperfect punctuation or minor character recognition errors, but the overall sentence recognition is generally good and readable.*

## License

No license specified yet.
