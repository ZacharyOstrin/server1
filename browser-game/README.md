# Block Buddies

A small browser-based block-building prototype. Open `index.html` in a modern browser.

## Controls
- WASD / arrow keys: move
- Left-click a nearby tile: place the selected block
- Right-click a nearby tile: remove a block
- Select blocks from the palette
- Host a room to get a room code; friends enter that code to join

## Multiplayer note
Multiplayer uses PeerJS's public signaling service and a browser peer-to-peer connection. It may not work on networks that block the CDN, signaling service, or peer connections. This project does not bypass network restrictions. Ask the network administrator to allow the game if appropriate.

This is an early prototype: worlds are saved locally in each browser; authoritative shared-world persistence and server moderation are not implemented yet.
