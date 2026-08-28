### Krish Saxena

I like building the things most projects just import.

---

**[minidb](https://github.com/KRISH123no/minidb)** — a relational database engine, from disk pages up

SQL text goes in, rows come out. A paged storage layer, an on-disk B+ tree, a hand-written parser,
a query planner that decides whether to use an index, and an executor that streams one row at a
time. 104 tests. The index makes a point lookup **753×** faster than a scan, and there is a
benchmark in the repo that measures it on your machine rather than asking you to believe me.

**[crawlrank](https://github.com/KRISH123no/crawlrank)** — a web crawler and a search engine

Crawls a site politely — robots.txt, one request per host at a time, backoff when a server
struggles — then ranks the pages with BM25. Includes a complete Porter stemmer, checked against all
76 worked examples from the 1980 paper. TypeScript, zero runtime dependencies, 153 tests that run
offline in under a second.

**[raftlab](https://github.com/KRISH123no/raftlab)** — distributed consensus, and proof it holds

Raft, the algorithm behind etcd and Kubernetes, implemented from the paper. The interesting half is
the test rig: a simulated network that drops packets, splits the cluster and kills nodes mid-write,
with a checker that re-verifies Raft's safety guarantees after every tick. 500 seeded runs, no
violations. One test deliberately breaks the implementation to prove the checker can actually fail.

**[airlock](https://github.com/KRISH123no/airlock)** — a gateway that makes LLM traffic survivable

Every request from an app to a model passes through it: retries scoped to failures that can
actually succeed, an ordered fallback chain across providers, a circuit breaker per provider,
per-key spending limits enforced *before* the call, exact and semantic caching, reversible PII
redaction, prompt-injection screening, JSON Schema repair, and a trace of every attempt. Ships an
OpenAI-shaped API and a live dashboard. 146 tests, all offline — the network is a constructor
argument, so a provider can be scripted to fail twice and then recover.

**[gameboy](https://github.com/KRISH123no/gameboy)** — a Game Boy, in Python, from nothing

The Sharp LR35902 with all 512 opcodes, decoded from the instruction set's bit layout rather than a
512-entry table. Cycles are charged where they are spent, which is what the scanline graphics chip
runs on. Cartridge bank switching, a disassembler and a stepping debugger. Ships a demo cartridge
assembled in the repository — the emulated CPU copies its own tiles into video memory and animates
a sprite. 555 tests, no downloaded test ROMs, and it runs slightly faster than the real hardware.

---

---

Everything above is written from scratch with no runtime dependencies (airlock uses FastAPI only for its optional server), tested, and green in CI
across three language versions and two operating systems.
