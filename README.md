# Hamid Naeem Khan

Backend engineer in Peshawar, Pakistan. I write Go and Python, mostly around Kubernetes operators, databases and developer tooling, and I learn by fixing real bugs in open source projects.

B.Sc. Software Engineering at UET Peshawar. Co-organizer of CNCF Community Peshawar.

<p>
  <a href="https://hamidnaeemkhan.tech/"><img src="https://img.shields.io/badge/Portfolio-hamidnaeemkhan.tech-111?style=flat-square" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/hamid-naeem-khan-278413402/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://leetcode.com/u/hamidkhan1001/"><img src="https://img.shields.io/badge/LeetCode-1c1c1c?style=flat-square&logo=leetcode&logoColor=ffa116" alt="LeetCode" /></a>
</p>

## Open source

I read a codebase until I know why it is shaped the way it is, then fix what is actually broken. Where I can, I write the test that fails before the fix.

**[OpenEverest](https://github.com/openeverest/openeverest)** (Go, Kubernetes): database provisioning on Kubernetes. Three merged PRs in the core repo, all about errors that were swallowed or unhelpful, plus a merged change in the MongoDB provider.
- [#3118](https://github.com/openeverest/openeverest/pull/3118): name the real assignee and likely cause when a delegated assign fails, instead of a generic error.
- [#2943](https://github.com/openeverest/openeverest/pull/2943): return previously dropped errors from the monitoring instance handler so failures reach controller-runtime.
- [#2945](https://github.com/openeverest/openeverest/pull/2945): the same fix for the monitoring config secret update, backported to v2.
- [provider-percona-server-mongodb#107](https://github.com/openeverest/provider-percona-server-mongodb/pull/107): map Backup and Restore timestamps from the operator's real status instead of guessing.

**[PyRIT](https://github.com/microsoft/PyRIT)** (Python, Microsoft's AI red-teaming toolkit): two merged PRs. [#4718](https://github.com/microsoft/PyRIT/pull/4718) declares the audio input a target needs, so a text-only target is rejected up front and not halfway through a run. [#5060](https://github.com/microsoft/PyRIT/pull/5060) makes a helper's parameters keyword-only.

**[Privateer](https://github.com/privateerproj) (OpenSSF)**: an open docs PR that documents the exit codes of `pvtr run` ([pvtr#407](https://github.com/privateerproj/pvtr/pull/407)). I also traced why catalog warnings showed up in the GitHub repo scanner to a plugin built against an older SDK (fixed upstream in v0.34.0). Nothing merged there yet.

**[tldr-pages](https://github.com/tldr-pages/tldr)**: merged pages for `docker-container-restart`, `docker-restart` and `brew-deps` ([#25445](https://github.com/tldr-pages/tldr/pull/25445), [#25417](https://github.com/tldr-pages/tldr/pull/25417)).

**[AOSSIE](https://github.com/AOSSIE-Org)**: open PRs on EduAid (a setup audit, and an invalid PyTorch version pin that broke fresh installs).

I write up what I learn, including review comments and my own mistakes: [Tales of OpenEverest](https://github.com/HamidKhan1001/TalesOfOpenEverest) and [Open Source Journey](https://github.com/HamidKhan1001/opensource-journey).

## Projects

| Project | What it is |
|---|---|
| [Decoy](https://github.com/HamidKhan1001/Decoy_security) | Opens a suspicious link, file or QR code in a throwaway browser as a fake you, and blocks only when the fake data is seen reaching a stranger's server. The README lists what it cannot catch. |
| [Time-Travel DB](https://github.com/HamidKhan1001/Time-Travel_db_and_bug_rewinder) | Recover a corrupted database without losing the good writes made after the crash. Rewinds a clone, merges, and applies the fix only after human approval. |
| [system-design-distributed-cache](https://github.com/HamidKhan1001/system-design-distributed-cache) | LRU and LFU with O(1) operations, a stampede shield and a sharded wrapper, with benchmarks. The README says plainly where it is not a real distributed system. |
| [system-design-rate-limiter-cluster](https://github.com/HamidKhan1001/system-design-rate-limiter-cluster) | Redis token bucket, one atomic Lua script per decision. Measured on a real Redis: exactly the bucket's capacity is allowed with 32 threads on one key. |
| [url_shortner](https://github.com/HamidKhan1001/url_shortner) | URL shortener in Go: Gin, PostgreSQL, Redis cache, Docker Compose, CI, graceful shutdown. |

More in the [system-design series](https://github.com/HamidKhan1001?tab=repositories&q=system-design).

## Stack

<p>
  <img src="https://skillicons.dev/icons?i=go,py,ts,kubernetes,docker,linux,postgres,redis,fastapi,nodejs&perline=10" alt="Go, Python, TypeScript, Kubernetes, Docker, Linux, PostgreSQL, Redis, FastAPI, Node.js" />
</p>

I like boring, predictable software, the kind that fails loudly instead of quietly.
