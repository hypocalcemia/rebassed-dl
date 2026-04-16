# rebassed-dl

CLI tool for searching and downloading tracks from Rebassed.com with basic tagging and file organization.

## Disclaimer

This project is not affiliated with Rebassed.com.

Use at your own responsibility and only where you have the right to access content.

## What it does

- Prompts you for a search term (artist or track)
- Shows matching results in a selectable list
- Downloads the selected track
- Saves it locally with metadata
- Repeats until you exit

Exit by typing `quit` or `exit`.

## Features

- Interactive search using Rebassed API
- Arrow-key selection menu
- Streaming download with progress bar
- Automatic folder structure:
artist/album/track.mp3

- ID3 tagging (title, artist, album)
- Cover art embedding when available
- Filename sanitization for safe saving

## Technical details

Built with:
- `reqwest` for HTTP requests
- `dialoguer` for prompts and selection UI
- `indicatif` for download progress
- `colored` for terminal output
- `id3` for metadata tagging

## Behavior

- Keeps running in a loop until explicitly exited
- Handles network/API errors without crashing
- Falls back if image download fails
- Continues on non-fatal metadata errors

## Requirements

- Internet connection
- Access to Rebassed.com content
- Permission to write files in the working directory

## No warranty

Provided “as is” with no guarantees.

No responsibility is taken for:
- Account restrictions
- Data loss or corrupted files
- Third-party service changes or failures

## Legal

By using this tool, you agree that:
- You will follow applicable laws and platform rules
- You only download content you are allowed to access
- You are responsible for how you use the output
