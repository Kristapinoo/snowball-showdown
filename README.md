# Snowball Showdown

A small multiplayer snowball fight for friends, each playing from home. Top-down pixel-art backyard with snow forts, pine trees, snowmen, a slippery frozen pond and practice snowbots.

**Play:** https://kristapinoo.github.io/snowball-showdown/

## Playing with friends

1. Send your friends the game's link. Everyone who opens it lands in the same yard (room `YARD`). No sign-up needed.
2. Pick a name and hat color, then click **Jump in**.

Anyone who has the plain link can join the `YARD` room, up to 10 players. For a private game, type your own room code on the start card, click **Jump in**, then click **Invite friends** to copy that room's link (it ends with `#` and your code).

## Controls

| | Keyboard and mouse | Phone or tablet |
|---|---|---|
| Move | WASD or arrow keys | Drag on the left half of the screen |
| Throw | Aim with the mouse, then click or press Space | Drag on the right half to aim, let go to throw |
| Reload | Stand still to pack snow, up to 5 | Same |

Three hits snow someone in for a moment. The first to 10 hits wins the round, and a new round starts by itself.

## How it works

- It's one static page with no backend of its own, connected the same way as the Curve Clash game: WebRTC through [PeerJS](https://peerjs.com) and its free public signaling server, with Google STUN servers and the free Open Relay TURN servers as a fallback for strict routers.
- The first player in a room becomes its host automatically, and everyone else connects to them. If the host leaves, another player takes over within a few seconds.
- Up to 10 players per room.
- Each player shares only their own position, throws and the hits they took, and each player decides whether a snowball hit them.
- Very strict networks, such as some workplaces or schools, can block player-to-player connections.

## Hosting on GitHub Pages

Settings → Pages → Build and deployment → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → Save. The game appears at `https://<your-username>.github.io/<repository-name>/` after a minute or two.

## Credits

- Pixelify Sans font by the Pixelify Sans Project Authors, SIL Open Font License 1.1 (see `OFL.txt`). It is embedded in `index.html`.
- PeerJS by Michelle Bu, Eric Zhang and contributors, MIT License (see `PEERJS-LICENSE.txt`).
