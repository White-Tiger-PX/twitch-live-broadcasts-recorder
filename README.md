# Twitch Live Broadcasts Recorder

A Python desktop application that monitors selected Twitch channels and records their live broadcasts automatically with [Streamlink](https://streamlink.github.io/).

The program checks the Twitch Helix Streams API, starts a separate recording worker when a monitored channel goes live, and saves the resulting MP4 file to a configured storage location.

[Русская документация](README.ru.md)

## Features

- Monitor multiple Twitch accounts by user ID.
- Detect currently live broadcasts through the Twitch Helix API.
- Record streams with Streamlink using the `best` quality option.
- Disable Twitch ads in the Streamlink invocation where supported by Streamlink.
- Select a configured storage directory only when its disk has the required free space.
- Keep a separate output folder for each streamer.
- Show active recordings in a small Tkinter window with streamer name, start time, and elapsed duration.
- Store stream ID, channel ID, channel name, title, and recording start time in SQLite.
- Write timestamped application logs.

## Requirements

- Windows or another platform supported by Python and Streamlink.
- Python 3.10 or newer is recommended.
- Streamlink available as the `streamlink` command.
- Python packages: `requests` and `psutil`.
- Tkinter, normally included with the standard Python distribution on Windows.

Install the Python dependencies:

```powershell
py -m pip install requests psutil streamlink
```

## Configuration

Edit `config.py` before the first run.

1. Create an application in the [Twitch Developer Console](https://dev.twitch.tv/console/apps/).
2. Set `client_id` and `client_secret` to the credentials of that application. Do not publish real credentials.
3. Add the numeric Twitch user IDs to `user_ids`. Numeric IDs are preferable to logins because a channel login can change.
4. Configure one or more `storages` entries. Each entry contains:
   - `path` — an existing or creatable destination directory;
   - `required_free_space_gb` — the minimum free space required before that storage is selected.
5. Set `database_path`, `log_folder`, and `utc_offset_hours` as needed.

Example of the relevant settings:

```python
client_id = "YOUR_TWITCH_CLIENT_ID"
client_secret = "YOUR_TWITCH_CLIENT_SECRET"

user_ids = [
    "123456789",
    "987654321",
]

storages = [
    {"path": "D:/Twitch Recordings", "required_free_space_gb": 80},
    {"path": "E:/Twitch Recordings", "required_free_space_gb": 40},
]

database_path = "streams.db"
log_folder = "logs/live_broadcasts"
utc_offset_hours = 3
```

## Run

From the repository directory:

```powershell
py twitch_live_broadcasts_recorder.py
```

The application window displays currently active recordings. The program continues checking the configured channels until it is stopped.

## Output

For each streamer, the program creates a separate directory under the selected storage. Recording filenames include the UTC recording start time, Twitch stream ID, a `broadcast` marker, and the channel login. The SQLite database and logs are stored at the paths configured in `config.py`.

## Important

- Recording requires a valid Twitch Client ID and Client Secret.
- A storage directory is selected only if it meets its configured free-space threshold.
- Keep `config.py` and any real credentials private.
- Only record streams that you are allowed to save, and follow Twitch's terms and the creators' rights.