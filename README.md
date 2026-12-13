# Base Fighter

A browser fighting game on Base.

![Base Fighter](screenshot.png)

Play it at [base-fighter.vercel.app](https://base-fighter.vercel.app).

## What it is

Base Fighter is a single-player fighting game that runs in the browser. You fight a computer opponent in a pixel-art arena. Each round ends when one fighter's health reaches zero. The first to win two rounds wins the match.

You can play without an account. Signing in with a browser wallet stores wins on a public leaderboard. Recording those wins on the Base chain is optional and costs gas.

## How to play

Press **Fight** to start a round.

| Action | Keyboard | On-screen button |
|--------|----------|------------------|
| Move left | ← | ◀ |
| Move right | → | ▶ |
| Jump | ↑, W, or Space | ▲ |
| Punch | A | Punch |
| Kick | S | Kick |
| Block | D | Block |

Punch or kick while in the air for a stronger jumping attack. Block stops an incoming hit.

Easy, Medium, and Hard change how quickly and how aggressively the computer fights. Switch difficulty with the buttons above the arena.

After a match, press **Fight** again for a rematch. **Rankings** opens the leaderboard. **Sign in to rank** connects a wallet so wins are saved. **Record your wins on Base chain** sends an optional transaction on Base (chain id 8453).

## Tech stack

- The game is [`index.html`](index.html): HTML5 Canvas and plain JavaScript.
- The Firebase JavaScript SDK, loaded from Google's CDN, stores the leaderboard in Firestore.
- A browser wallet (`window.ethereum`, for example MetaMask) handles optional sign-in and Base transactions.
- The site is hosted on [Vercel](https://vercel.com).

Optional on-chain records go to [`0xF3D403B94C4fee3957d331E49b83631227A1706C`](https://basescan.org/address/0xF3D403B94C4fee3957d331E49b83631227A1706C). The page also sets a Base app id.

## Run locally

```bash
git clone https://github.com/geokapo/base-fighter.git
cd base-fighter
```

Open `index.html` in a browser.

The fight runs from that file. The leaderboard and Base calls need a network connection. Wallet features need a browser wallet on Base.

### Firebase API key

`index.html` includes a Firebase web API key. GitHub secret scanning may flag it. That key is meant for a browser app. Restrict it to your site under [Google Cloud credentials](https://console.cloud.google.com/apis/credentials) (an HTTP referrer restriction such as `https://base-fighter.vercel.app/*`) so other sites cannot use it.

## Contributing

Open an issue or a pull request. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

This project is released under the [MIT License](LICENSE).

Copyright (c) 2026 geokapo ([@tzogirl](https://x.com/tzogirl)).
