# MAX4: Native Desktop AI Resident (Showcase)

> **This is a showcase repository.** The MAX4 source code is private. This repo holds the overview, architecture and screenshots. MAX4 is in active development, so this page separates what works today from what is planned.

MAX4 is the Windows desktop edition of MAX. It applies the lessons of [MAX3](https://github.com/newellnarco/MAX3-Showcase) to a native architecture. It is not a port: it is rebuilt to enforce MAX's rules in compiled code. One MAX runs per PC, fully offline.

## Stack

- **Shell:** Rust and Tauri 2
- **Interface:** Preact
- **Local AI:** its own Ollama model; nothing needs the internet to work
- **Data:** DuckDB and Qdrant, on the machine

## Working today

- Local voice in and out
- Speaker-specific memory
- Learning from what it is taught and from a MAX3 export
- Guarded DuckDB migrations and encrypted imports
- A health view where MAX4 reports on itself
- A Clinic preview of [MARA](https://github.com/newellnarco/MARA-Showcase), using invented patients only

## Why it matters

MAX4 is the proving ground. It has to carry about 90% of what the household edition (MAX5) and the clinical edition (MARA) need, including the security and compliance controls, built and tested here first.

## Architecture

```mermaid
flowchart TB
    subgraph PC[One Windows PC, offline]
        UI[Preact interface] <--> SH[Rust / Tauri 2 shell]
        SH <--> LR[In-process learner]
        SH <--> OL[Ollama model]
        LR <--> DB[(DuckDB)]
        LR <--> QD[(Qdrant)]
        SH --> HV[Health view]
    end
    EX[MAX3 export] -->|encrypted import| SH
```

## Screenshots

**Home**

![Home](docs/screenshots/home.png)

**Home, dark theme**

![Home, dark theme](docs/screenshots/home-dark.png)

**Launch screen**

![Launch screen](docs/screenshots/launch.png)

## Planned, not yet built

Graph-first retrieval, outcome grading and the full audit chain are designed and on the roadmap. They are not described here as finished.
