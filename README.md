# RTracker

RTracker is a compact Windows win/loss tracker for Valorant competitive matches. It displays wins, losses, and win rate in a tiny always-on-top overlay and writes an OBS-friendly text file for streaming.

## Features

- Compact always-on-top overlay
- Tracks competitive wins and losses
- Calculates win rate
- Saves stats locally
- Writes `valorant_obs_counter.txt` for OBS
- Right-click menu controls
- Drag-to-move overlay
- First-run baseline protection to avoid counting old matches

## Important

RTracker is an external personal stats tool. It does not inject into Valorant, read game memory, automate gameplay, or modify game files.

It reads Riot Client session data and match history while Riot Client/Valorant are running.

## Requirements

For source-code use:

- Windows
- Python 3.8+
- Riot Client and Valorant installed
- Python packages:
  - requests
  - urllib3

Install packages:

```powershell
python -m pip install requests urllib3
