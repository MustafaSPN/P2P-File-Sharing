# P2P File Sharing

A simple peer-to-peer file sharing application written in Python, built as a team project for a university computer networks course.

Every peer on the local network can host files, discover what other peers are sharing, and download a file by fetching its chunks from whichever peers have them.

## How it works

Each peer runs four components (all in [`classes.py`](classes.py)):

| Component | Protocol | What it does |
|---|---|---|
| `Chunk_Announcer` | UDP broadcast, port 5001 | Splits the hosted file into 5 chunks under `chunks/` and broadcasts the chunk names to the network every 2 seconds. |
| `Content_Discovery` | UDP, port 5001 | Listens for announcements and keeps a `content_dict.txt` mapping each chunk to the IPs that have it. |
| `Chunk_Uploader` | TCP, port 5000 | Serves requested chunks to other peers and logs each upload under `logs/`. |
| `Chunk_Downloader` | TCP, port 5000 | Asks the user for a file name, downloads each chunk from an available peer, merges them into `downloads/`, and logs each download. |

Requests between peers are JSON messages, for example:

```json
{"requested_content": "painting_1"}
```

## Requirements

- Python 3 (standard library only, no extra packages)
- Peers on the same local network, with UDP 5001 and TCP 5000 allowed through the firewall

## Usage

```bash
python3 main.py
```

1. Enter the path of the file you want to host (e.g. `painting.png`). It is split into chunks and announced.
2. Choose whether to upload, i.e. serve your chunks to other peers.
3. Choose whether to download. Enter the content name without its extension (e.g. `painting`), and the chunks are fetched from peers and merged in `downloads/`.

The broadcast address is set in `Chunk_Announcer` (`self.broadcast_address`). Change it to match your network's broadcast address, or use `255.255.255.255`.

## Project structure

```
main.py          entry point, starts a Peer
classes.py       announcer, discovery, uploader, downloader, and Peer
painting.png     sample files for testing
painting2.jpg
```

Files created at runtime (`chunks/`, `downloads/`, `logs/`, `content_dict.txt`) are ignored by git.
