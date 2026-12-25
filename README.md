# bomberman-dom

An Egyptian-themed multiplayer Bomberman for the browser. Everything on screen is a DOM element: there is no canvas and no game engine. Rendering, state, events and routing run on a small framework we wrote for it.

![A two-player match](docs/screenshots/game.png)

![Lobby with two players waiting](docs/screenshots/lobby.png)

## Features

- Up to 4 players over Socket.IO, with a lobby and chat
- 3 lives each, destructible blocks and a map generated from a shared seed
- Power-ups for more bombs, longer flames and faster movement

## Run it

You need Node.js.

```bash
git clone https://github.com/mmahmood233/bomberman-dom.git
cd bomberman-dom
npm install
npm --prefix server install
```

Start the game server and the client in two terminals:

```bash
npm run server    # http://localhost:3000
npm run dev       # http://localhost:5173
```

Open http://localhost:5173 in one browser window per player. The game starts its countdown when four players have joined.

**Controls:** arrow keys to move, space to drop a bomb.

## How it is organised

```
framework/         virtual DOM, events, router and state store
src/game/          game loop, map, bombs, collisions, power-ups, lobby
src/multiplayer/   socket client and chat
server/            Socket.IO game server
```

## Team

[aalsaati](https://github.com/aalsaati), [IALANSARI7](https://github.com/IALANSARI7), mmahmood233, walaa and wamohamed.
