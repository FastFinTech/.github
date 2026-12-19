# FastFinTech | Trading & Market Data Infrastructure

**Low-latency systems for trading teams, market-data providers, and exchanges.**

I’m Benjamin Boyle, a software engineer and founder of FastFinTech. I build the systems underneath trading and research: getting market data into an application, turning it into reliable state, and making that state recoverable when something fails. My current systems work is in Rust, backed by years of building trading platforms and services in C#/.NET.

[FastFinTech.dev: research and partnerships](https://fastfintech.dev) · [YouTube: engineering walkthroughs](https://www.youtube.com/@fastfintech) · [Get in touch](https://fastfintech.dev/#contact)

## Start with the work

- **[Rust Transaction Log: Episode 01](https://youtu.be/lE4KXO9QLMk)** — a new Rust build for high-throughput, event-sourced applications, inspired by work I first did for the FairTrading exchange backend. The recorded benchmark processed over **220 million records per minute** through the full write/read path with 500-byte payloads on local TCP loopback, including encoding, decoding, and validation. It did not measure disk persistence or replication. [Watch the full build](https://youtu.be/9O8Jupni7kU) for the design decisions and benchmark setup. The code for this build is not yet on GitHub.
- **[Earlier Rust transaction log](https://github.com/FastFinTech/transaction_log)** — a separate public implementation with binary record I/O, indexed file appends, and parallel stream recovery. It is not the code shown in Episode 01.
- **[FairTrading](https://fairtrading.tech/)** — futures trading and simulation work. I led prototype development for an exchange simulator and built the test harness first so we could check performance as the system evolved.

## From market data to research

[FastFinTech.dev](https://fastfintech.dev) covers the research side: what institutional options flow can tell us about market structure and volatility, and which hypotheses are worth testing. GitHub is where I show the engineering behind that work. I’m interested in the full path from feed ingestion to repeatable research, as well as the order and execution systems that have to behave correctly when a connection drops or a process restarts.

## How I got here

- **Systems engineering.** I started in aerospace avionics, building a satellite operations console and debugging ground and onboard software. I hold a first-class honours engineering degree in Aerospace Avionics with a Systems Engineering minor.
- **Trader to builder.** I traded derivatives, futures, and FX, then wrote tools for the parts of the job where I could feel the friction: backtesting, order entry, and handling execution updates. That work led to Apex Investing.
- **CTO, Apex Investing (2011–2019).** I led development of C# trading tools and backend services, including NinjaTrader integrations and a custom Nadex platform for the team’s order workflows.
- **FairTrading and FastFinTech.** I returned to hands-on engineering with an exchange simulator prototype. Today my focus is on market-data pipelines, event-sourced systems, and tools that make trading research easier to test and reproduce.

## Work with me

I’m open to senior engineering roles and contracts with market-data providers, quant teams, and exchanges. If you’re building a feed, a replay or research pipeline, or an exchange backend, [get in touch](https://fastfintech.dev/#contact). You can also reach me on Discord as `fast_fin_tech`.
