# Adversarial Evolution Arena

**Two agent swarms fight over a live system topology. The graph physically rewires itself to survive, and every structural change is hash-chained.**

**Live demo: [adversarial-evolution-arena.vercel.app](https://adversarial-evolution-arena.vercel.app/)**

> **SIMULATED** — modeled attack patterns against a modeled architecture, not live traffic. Hardening results apply to the simulation; review any exported topology before production use.

## What it does

A force-directed graph represents a multi-agent system (gateway, auth, orchestrator, agents, tools, LLM API, vector DB, customer DB, queue, cache). Over 100 rounds:

- **Red swarm** — attackers spawn at the edge of the canvas and fly into nodes with `INJECTION`, `OVERLOAD`, `PRIVESC`, `POISONED_TOOL` attacks, and `ZERO_DAY` attacks after round 40. High-degree hubs are targeted more often.
- **Blue swarm** — defenders do not just block requests; they mutate the topology:

| Mutation | What happens |
|---|---|
| `SPAWN_AIRLOCK` | Inserts a zero-trust guard node into an attacked edge |
| `SPLIT_NODE` | Splits an overloaded node into a load-balanced pair |
| `SEVER_EDGE` | Cuts an edge to stop contagion between damaged nodes |
| `QUARANTINE_NODE` | Isolates a compromised node |
| `REBUILD_NODE` | Replaces a quarantined node, reconnected behind airlocks |
| `REWIRE_PATH` | Restores connectivity if the network is ever split |

The graph stretches, fractures under attack, grows airlocks, and settles back into equilibrium.

## Cryptographic replay

Every mutation is appended to a ledger:

```
hash = SHA-256( prev_hash | round | type | payload )
```

A timeline slider replays the topology at any round, so you can see the exact moment the architecture adapted to a threat. SHA-256 is implemented in plain JavaScript (no dependencies) and verified against Node's `crypto` module.

## Export the hardened topology

- **LangGraph boilerplate (`.py`)** — nodes, edges, and airlock guard functions, with the ledger head hash in the header.
- **Topology + ledger (`.json`)** — the full surviving graph and every ledger entry.

## Run it

Open `index.html` in a browser. No build step, no dependencies, no backend. Use the 8x button to watch all 100 rounds in about 7 seconds.

## Stack

Single HTML file. Canvas 2D, custom force-directed physics, vanilla JavaScript. Zero frameworks.

## Roadmap

- Zero-config ingestion: paste a repo URL or JSON schema and turn it into the starting topology
- Terraform and SentinelOS config export
- Pluggable attack models

## Author

Ramon Cortez, AI Architect. [LinkedIn](https://www.linkedin.com/in/ramon-cortez-a227a2112)

## License

MIT
