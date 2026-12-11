# TV Remote

A voice remote for the Samsung TV at 192.168.1.66, with English, Hindi and Haryanvi commands.

Open https://ronitchawla21.github.io/tv-remote/ in Chrome on a phone that is on the home Wi-Fi.

First time on a new phone:
1. Open https://192.168.1.66:8002/api/v2/ and tap Advanced, then Proceed.
2. Open the remote, tap Connect, and choose Allow on the TV.

## Smart checks

The remote checks its own work using what the TV reports back:

- **Typing:** after typing, the remote reads back what the TV's on-screen keyboard shows and retries if it doesn't match. Apps with their own keyboard (YouTube, Netflix) don't report a search box, so the remote offers to open the search on your phone (then Cast), use Samsung search, or type anyway.
- **Open app:** the remote confirms the app is on screen and relaunches it if not. This only works when the remote runs from the TV's own address. Use the `tvsmart` bookmark described in the app ("Turn on app checks").

Steps are marked ✓ TV confirmed, ✓ you confirmed, → sent (not checkable), or ✗ failed.
