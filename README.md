# Hi, I'm Marcin

Lead software engineer in Copenhagen, with 7 years of shipping production systems for large organisations. I work with AI agents and put them into the software lifecycle and the design system, as a software factory: a ticket or a brief goes in, specialised agents do the work, and tests, evals and verification checks decide what reaches a human for review. TypeScript-first.

**[marcinsieradzki.com](https://marcinsieradzki.com)**

## What I work on

**Grundfos** · Lead Software Engineer · Dec 2024 to present

- **Grundfos design system.** Built from zero on React Aria, and I own its technical direction as lead in a team of 5: 65 components, adoption around 70%. It is made for agents as much as for people: registries say what exists, and a validator blocks unknown components and invented tokens.
- **GDS Studio**, my own idea. A designer writes a brief and an AI agent builds a working React prototype from the real design system components and tokens. In a pilot with about 20 designers: 150 prototypes, minutes instead of hours.
- **Software factory.** A ticket goes in, specialised agents run with evals, tests and verification skills, and a human-reviewed pull request comes out. Another developer and I build GDS Studio with it.
- **Component Factory.** An agreed Figma component and its docs page go in, and a draft pull request with code, tests, stories and docs comes out. 18 components merged, each in about 60 minutes.
- **The system decides, not the agent.** Every pass goes through a validator, typecheck, build and runtime sweep, with two fix rounds, in a sandbox where permissions fail closed. An eval harness with dev and holdout sets measures every release.

**Maersk** · Senior Software Engineer · Nov 2021 to Dec 2024

- **[Maersk Design System](https://designsystem.maersk.com).** Third-largest contributor (2,600+ commits): 70 framework-agnostic Lit web components from one token source for 5 brands, used in 467+ UI repositories with 90% adoption. I led the v1 to v2 upgrade with codemods and a migration guide.
- **Schedules on Maersk.com**, one of the most visited pages on the site with millions of views every day.

That work is internal, so the code isn't on this profile. What's public is below.

## Built in my own time

**[Live market view](https://github.com/marcin-sieradzki/live-market-view)** · [live app](https://market.marcinsieradzki.com/)

A live crypto trading screen for ten markets on Coinbase's public feed, built to show what it takes to keep a trading UI smooth when the data never stops: a candlestick chart drawn by hand on Canvas 2D with no chart library, an order book that changes many times a second, replay of a recorded session at 1x, 5x and 20x, a paper trading account with leverage, take-profit and stop-loss, and a performance panel with FPS, frame time and messages per second.

- **The main thread only paints.** Everything that touches the market runs in a Web Worker. Once per animation frame the view asks the worker what changed and gets just that, so a burst of messages becomes one paint instead of a queue.
- **React draws the shell, not the prices.** Live values go straight into canvases and DOM cells: the chart redraws only its top layer each frame, and the order book writes only the cells that changed.
- **Measured, not guessed.** A Stress mode replays a recording at 1x, 10x and 50x its message rate with each optimisation switched off and on, and the first load is held to a 150 KB gzipped budget.
- **Honest when the feed breaks.** A skipped sequence number marks the order book as stale and rebuilds it from a fresh snapshot, and paper trading pauses until it is live again.
- 19 architecture decision records, WCAG 2.2 AA in dark and light themes, React 19, TypeScript, Zustand, Vite, hosted as a static site on Vercel.

**Frontend: main thread**

```mermaid
flowchart LR
  subgraph MT["Browser main thread"]
    LOOP["Frame loop<br/>one requestAnimationFrame loop<br/>pulls once per frame"]
    subgraph PAINT["Painters: write canvas and DOM directly"]
      CHART["Candlestick chart<br/>Canvas 2D, two layers<br/>pan · zoom · crosshair"]
      BOOK["Order book<br/>changed cells only"]
      OTHER["Trades · depth chart<br/>top bar · perf panel"]
    end
    SHELL["React 19 shell<br/>layout, tabs, dialogs"]
    STORE["Zustand store<br/>UI state only:<br/>market, interval, tab, theme"]
    subgraph LAZY["Loaded after the first live frame"]
      TRADE["Paper trading UI<br/>ticket · positions · toasts"]
      PICK["Market picker"]
    end
  end
  WK["Web Worker<br/>see the data side below"]

  LOOP ==>|"pull: market and tab on screen"| WK
  WK ==>|"frame update: changes only, or null"| LOOP
  LOOP --> CHART & BOOK & OTHER
  LOOP --> TRADE
  STORE --> LOOP
  SHELL <--> STORE
  SHELL -.->|ref callbacks| PAINT
  TRADE -.->|"orders · exits · cancel"| WK
```

**Data side: no server, the browser talks to Coinbase**

There is no backend of my own. Coinbase's market data is public, so the app is a static build and the Web Worker plays the role a backend would: it holds the connection, the market state, the recording and the paper account.

```mermaid
flowchart LR
  subgraph CB["Coinbase (public, no account)"]
    WS(["Advanced Trade WebSocket<br/>ticker · trades · level2 order book"])
    REST(["Exchange REST API<br/>increments · 1-minute candles"])
  end
  subgraph WK["Web Worker"]
    ADAPT["Feed adapter<br/>parse · sequence check · watchdog<br/>reconnect with backoff"]
    STATE["Market state<br/>order books, trades, candles<br/>integer ticks, no I/O"]
    REC["Recording<br/>last 5 min + snapshots"]
    REPLAY["Replay<br/>a second market state,<br/>same code as live"]
    ACCT["Paper account<br/>positions · orders · margin<br/>liquidation on every trade"]
    FU["Frame updater<br/>diffs what was last sent"]
  end
  IDB[("IndexedDB<br/>saved paper account")]
  FILE[("Recording file<br/>.lmvr, gzipped columns")]
  MT["Main thread<br/>frame loop"]

  WS -->|raw messages| ADAPT
  REST -->|"backfill on start"| STATE
  ADAPT -->|market events| STATE
  ADAPT --> REC
  REC --> REPLAY
  REC <--> FILE
  STATE --> ACCT
  STATE -->|live| FU
  REPLAY -->|replaying| FU
  ACCT --> FU
  ACCT <--> IDB
  FU ==>|"once per frame"| MT
```

**[Mylder](https://github.com/marcin-sieradzki/mylder)** · [live app](https://mylder.marcinsieradzki.com/en)

A live map of Copenhagen's buses, S-tog, metro and trains that is honest about how fresh each position is: every vehicle is Live, Ageing, Estimated, Timetable only or No signal, and the map never dresses one up as another. Built on Perron.

**[Perron](https://github.com/marcin-sieradzki/perron)** · [docs](https://perron.marcinsieradzki.com)

Mylder's design system, published as [`@mylder/perron`](https://www.npmjs.com/package/@mylder/perron): 54 components, 14 patterns and 280 design tokens on the W3C DTCG spec, React 19 on Base UI, in four languages. Its MCP server, [`@mylder/perron-mcp`](https://www.npmjs.com/package/@mylder/perron-mcp), lets coding agents read the tokens and docs directly.

All three are built solo with coding agents, through the same kind of factory: a spec goes in, and reviewed pull requests come out.

## Stack

TypeScript, React, Vue 3, Lit, Node.js, Electron · Claude Code, Claude Agent SDK, GitHub Copilot SDK, MCP, eval harnesses · Vitest, Playwright, Cypress, Storybook, GitHub Actions

## Contact

[marcinsieradzki.com](https://marcinsieradzki.com) · [LinkedIn](https://www.linkedin.com/in/marcin-sieradzki-5a9774150/) · marcin.sieradzki97@gmail.com
