# Space Invaders Game

[![CI](https://github.com/adrianeyre/space-invaders/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/adrianeyre/space-invaders/actions/workflows/ci.yml?query=branch%3Amaster)
[![Coverage](https://codecov.io/gh/adrianeyre/space-invaders/graph/badge.svg?branch=master)](https://codecov.io/gh/adrianeyre/space-invaders)
[![Release](https://github.com/adrianeyre/space-invaders/actions/workflows/release.yml/badge.svg?branch=master)](https://github.com/adrianeyre/space-invaders/actions/workflows/release.yml)
[![Pages](https://img.shields.io/github/deployments/adrianeyre/space-invaders/github-pages?label=pages&logo=github)](https://space-invaders.adrianeyre.co.uk/)
[![Latest release](https://img.shields.io/github/v/release/adrianeyre/space-invaders?sort=semver)](https://github.com/adrianeyre/space-invaders/releases/latest)
[![Node](https://img.shields.io/badge/node-%3E%3D26-339933?logo=node.js&logoColor=white)](package.json)
[![pnpm](https://img.shields.io/badge/pnpm-%3E%3D12-F69220?logo=pnpm&logoColor=white)](package.json)
[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org)
[![semantic-release](https://img.shields.io/badge/semantic--release-conventionalcommits-e10079?logo=semantic-release)](https://github.com/semantic-release/semantic-release)

#### Technologies: TypeScript, React 19, SCSS, Vite, Vitest

Space Invaders is a fixed shooter in which the player controls a laser cannon by moving it horizontally across the bottom of the screen and firing at descending aliens. The aim is to defeat five rows of eleven aliens—although some versions feature different numbers—that move horizontally back and forth across the screen as they advance toward the bottom of the screen. The player's laser cannon is partially protected by several stationary defense bunkers—the number also varies by version—that are gradually destroyed from the top and bottom by blasts from either the aliens or the player.

The player defeats an alien and earns points by shooting it with the laser cannon. As more aliens are defeated, the aliens' movement and the game's music both speed up. Defeating all the aliens on-screen brings another wave that is more difficult, a loop which can continue endlessly. A special "mystery ship" will occasionally move across the top of the screen and award bonus points if destroyed.

The aliens attempt to destroy the player's cannon by firing at it while they approach the bottom of the screen. If they reach the bottom, the alien invasion is declared successful and the game ends tragically; otherwise, it ends generally if the player's last cannon is destroyed by the enemy's projectiles.

## Index
* [Installation and Run](#Install)
* [Scripts](#Scripts)
* [Screen Shots](#Shots)
* [Play Space Invaders](#Play)

## <a name="Install">Installation and Run</a>

Node 26 or newer and pnpm 12 or newer are required.

* To clone the repo and run the game
```shell
$ git clone https://github.com/adrianeyre/space-invaders
$ cd space-invaders
$ pnpm install
$ pnpm start
```

## <a name="Scripts">Scripts</a>

| Script | What it does |
| --- | --- |
| `pnpm start` | Run the Vite dev server |
| `pnpm build` | Typecheck, then build the production site into `dist/` |
| `pnpm preview` | Serve the built site locally |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm lint` | ESLint over the whole repository |
| `pnpm format:check` | Verify Prettier formatting |
| `pnpm test` | Run the Vitest suite once |
| `pnpm test:watch` | Run Vitest in watch mode |
| `pnpm test:coverage` | Run the suite once with V8 coverage (`coverage/lcov.info`) |

The site is built with a base path of `/` because it is served from the custom domain
[space-invaders.adrianeyre.co.uk](https://space-invaders.adrianeyre.co.uk/), whose root is
the site itself. To build for a different mount point — a `github.io` project page, say,
where the repository name is part of every URL — set `VITE_BASE`:

```shell
$ VITE_BASE=/space-invaders/ pnpm build
```

## <a name="Shots">Screen Shots</a>
[![Screenshot](https://raw.githubusercontent.com/adrianeyre/space-invaders/master/src/images/screenshot1.png)](https://raw.githubusercontent.com/adrianeyre/space-invaders/master/src/images/screenshot1.png "Game View")

[![Screenshot](https://raw.githubusercontent.com/adrianeyre/space-invaders/master/src/images/screenshot2.png)](https://raw.githubusercontent.com/adrianeyre/space-invaders/master/src/images/screenshot2.png "Game View")

## <a name="Play">Play Space Invaders</a>
* [Space Invaders](https://space-invaders.adrianeyre.co.uk/)
