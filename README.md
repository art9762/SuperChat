# ![SuperChat Messenger · P2P and relay](docs/header.svg)

**Exchange messages and files from a Python terminal.**

[Installation](#installation) · [File transfers](#file-transfers) · [Architecture](PROJECT.md) · [Tests](#tests) · [Roadmap](ROADMAP.md)

SuperChat uses urwid for the terminal interface and SQLite for local storage. Clients first try a direct IP connection. If that fails, they send messages through a relay. Both routes support encrypted attachments up to **10 MiB**.

> [!IMPORTANT]
> This prototype does not verify peer keys, sign messages or prevent registration impersonation on the relay. It lacks delivery receipts and an offline queue. It does not implement the Signal protocol.

## Installation

### Relay server

With Docker installed, start the published image and allow incoming TCP traffic on port 8888 for the intended clients.

```bash
docker run -d -p 8888:8888 --name superchat-server ghcr.io/art9762/superchat:latest
```

To upgrade, pull the latest image and replace the existing container. This interrupts active connections.

```bash
docker pull ghcr.io/art9762/superchat:latest
docker rm -f superchat-server
docker run -d -p 8888:8888 --name superchat-server ghcr.io/art9762/superchat:latest
```

### Client

Install Python 3 and Git. Review the [macOS and Linux installer](install.sh) or [Windows installer](install.ps1) before executing downloaded code. The scripts install into `~/.superchat`, create an isolated Python environment, install dependencies and expose the `superchat` command.

**macOS and Linux**

```bash
curl -fsSLO https://raw.githubusercontent.com/art9762/SuperChat/main/install.sh
bash install.sh
```

**Windows PowerShell**

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/art9762/SuperChat/main/install.ps1 -OutFile install.ps1
.\install.ps1
```

For a custom relay, set `SERVER_HOST` and `SERVER_PORT` in [client/ui.py](client/ui.py) before launching. Start the client with `superchat`.

## File transfers

Enter `/send` followed by a local path in the message box.

```
/send /Users/myname/Desktop/photo.jpg
```

The client uses RSA and Fernet for file transfers. Received files go to `~/.superchat/downloads/`.

- **Limits.** Both clients and the relay must be up to date. Older versions have a network limit of about 64 KiB. Current versions allow 10 MiB per file and 32 MiB per protocol line including encryption and Base64.
- **Names.** Incoming paths are reduced to filenames. Existing files and symbolic links are preserved. Duplicates become `name (1).ext`, then `name (2).ext`. Invalid names, malformed Base64 and oversized files are rejected.
- **Delivery.** A local failure appears in the UI without adding a sent entry to history. Success means the transport accepted the data. The recipient may still be offline or unable to decrypt it.
- **Timeouts.** Direct connections have five seconds to connect and writes have 30 seconds to complete. A stalled peer triggers relay fallback. A stuck close is aborted after one second. A relay timeout fails the send and resets the connection.

## Local builds

Run `make build-amd64` for x86-64 Linux or `make build-arm64` for Apple Silicon and 64-bit Raspberry Pi systems. See the [Makefile](Makefile) for the image targets.

## Tests

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r client/requirements.txt
.venv/bin/python -m unittest discover -s tests -v
```

On Windows, use `.venv\Scripts\python.exe`. Tests use loopback, temporary keys, a temporary database and generated files. They transfer encrypted 256 KiB files over direct and relay connections and a 10 MiB file through the local relay. No public server or personal files are needed.
