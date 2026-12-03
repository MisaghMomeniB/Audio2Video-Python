# Python Multimedia File Converter

A Tkinter desktop interface for FFmpeg-powered media conversion. Despite the repository name, the application supports multiple audio and video output containers.

## Features
- Input and destination selection using file dialogs.
- Output choices: MP4, MP3, GIF, AVI, MOV, WAV, FLV, MKV, WEBM, AAC and OGG.
- Background conversion thread, cancellation and activity indicator.
- Input checks and completion/error dialogs.

## Installation

Install Python 3, Tkinter and the FFmpeg executable. Confirm FFmpeg is on PATH with `ffmpeg -version`.

```bash
git clone https://github.com/MisaghMomeniB/Audio2Video-Python.git
cd Audio2Video-Python
python -m venv .venv
source .venv/bin/activate
pip install ffmpeg-python
python src/source_code.py
```

On Ubuntu, system dependencies can be installed with `sudo apt install ffmpeg python3-tk`.

## Usage

Select an input file, choose the output format, choose a new destination path, and click Convert. For example, extract audio from an MP4 into MP3. Cancel requests termination of the running conversion.

## Implementation

[src/source_code.py](src/source_code.py) connects the GUI to an FFmpeg subprocess through ffmpeg-python.

## Limitations

Format availability depends on installed codecs and source streams. Audio-only inputs do not automatically gain a visual track. Progress is indeterminate, not a measured percentage. Cancellation may leave partial output. The current implementation updates Tkinter widgets from a worker thread; thread-safe scheduling would improve reliability.

## Contributing and license

Include FFmpeg version, input format and target format when reporting errors. See [LICENSE](LICENSE).
