<h1 align="center">Qohat Pretel Polo</h1>

<p align="center">
  <b>Software architect · Distributed backends at scale</b><br/>
  <sub>Bogotá, Colombia 🇨🇴 · remote across the Americas</sub>
</p>

<p align="center">
  <i>I design systems that stay correct when millions of people hit them at once.<br/>
  Lately I've been building systems that build systems.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Haskell-5D4F85?style=flat-square&logo=haskell&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" />
</p>

---

## The arc

```mermaid
timeline
    title Seven years, from mobile screens to media streaming at planetary scale
    2019 : Creativivo — Ionic + Firebase, freelance
         : Scotiabank Colpatria — credit products, build to go-live
    2019—2020 : Colfondos — the company's first microservices architecture
    2020—2021 : Lulo Bank — core banking for a digital-first bank
    2021 : S4N @ Starbucks — untangling a retail-scale promotions engine
    2021—2026 : Xebia @ SiriusXM / Pandora — Playback Service, Scala 3, 3 AWS regions
              : Xebia @ Banno / Jack Henry — Kafka streaming for community banking
    2026 : Independent — agent harnesses, doc-driven codegen, product infrastructure
```

<table align="center">
<tr>
<td align="center"><b>~20×</b><br/><sub>storage cost cut,<br/>zero API changes</sub></td>
<td align="center"><b>3</b><br/><sub>AWS regions<br/>served live</sub></td>
<td align="center"><b>millions</b><br/><sub>of listeners<br/>on the hot path</sub></td>
<td align="center"><b>100s</b><br/><sub>of banks &<br/>credit unions</sub></td>
<td align="center"><b>7 yrs</b><br/><sub>in regulated &<br/>high-scale systems</sub></td>
</tr>
</table>

---

## The story

> Open a chapter to read it. Each one is a real system and what it cost to get right.

<details>
<summary><b>2019 · "just be creative, man"</b> — mobile apps, and learning that shipping is the point</summary>

<br/>

**Creativivo** (freelance) — El Dorado App, built with Ionic and Firebase Realtime DB. No architecture committee, no runbook: an idea, a deadline, and a thing in people's hands.

**Scotiabank Colpatria** — three months later I was inside a bank, on the full build-to-production launch of major Colombian credit products, including the **Cencosud credit card** for Almacenes Jumbo. First lesson in what "go-live" means when money moves.

*Takeaway: velocity is a skill. So is the moment you realize velocity alone isn't enough.*

</details>

<details>
<summary><b>2019—2020 · Colfondos</b> — building a company's first microservices architecture, inside regulation</summary>

<br/>

I built **Colfondos' first microservices architecture**, covering the member affiliation process and the filing of other core financial products — in a regulated pension-fund environment where "we'll fix it later" isn't available to you.

This is where service boundaries stopped being a diagram and started being a decision with consequences: who owns which data, what happens when a downstream is down, what an auditor gets to see.

*Takeaway: architecture is mostly about what you're allowed to be wrong about.*

</details>

<details>
<summary><b>2020—2021 · Lulo Bank</b> — core banking where correctness is not negotiable</summary>

<br/>

Core banking microservices in **Java + Spring Boot** for one of Colombia's first fully digital banks. The brief was narrow and unforgiving: reliability and **financial correctness**.

You cannot round wrong. You cannot double-apply. You cannot lose a message. Retries have to be idempotent because they *will* happen.

*Takeaway: I stopped trusting comments and started trusting types and invariants. This is where the functional programming thread in my work begins.*

</details>

<details>
<summary><b>2021 · S4N @ Starbucks</b> — making a system possible to change again</summary>

<br/>

As a consultant I joined the team behind the **promotions engine** — one of the highest-complexity systems in Starbucks' stack, running at retail scale across thousands of locations.

It had grown unwieldy: the kind of system where every change is a negotiation with the past. My contribution wasn't features. It was **subtraction** — simplifying the architecture, cutting accidental complexity, and making it evolvable again.

*Takeaway: the hardest engineering work often shows up as a smaller diff, not a bigger one.*

</details>

<details>
<summary><b>2021—2026 · Xebia @ SiriusXM / Pandora</b> — audio for millions, across three regions ⭐</summary>

<br/>

Four and a half years as **software architect on media streaming at massive scale**. The center of it was the **Playback Service** (Scala 3) — the system that sequences and delivers audio to millions of listeners across **3 AWS regions**.

I worked from the architecture level: service boundaries, data modeling, latency, consistency, availability — the four-way trade every streaming decision lands on.

**What I built and drove:**

| | |
|---|---|
| 🗜️ **~20× storage cost reduction** | Redesigned compressed data structures in **DynamoDB** — with **zero changes to public API contracts**. The kind of win nobody downstream ever has to know about. |
| 🌉 **Telemetry Bridge** | A **DynamoDB Streams → Kinesis** event pipeline with full **Datadog** observability across every environment and region. |
| 🎵 **Recommendation engine** | Contributed to DMCA-compliant ranking over DynamoDB, plus several event-driven services. |
| 📐 **Contracts & infra** | API contracts in **Smithy / Smithy4s**; infrastructure as code with **Terraform** and **AWS CDK**; CI/CD on **GitHub Actions**. |

*Takeaway: at this scale, cost, latency and correctness are the same conversation.*

</details>

<details>
<summary><b>2021—2026 · Xebia @ Banno / Jack Henry</b> — event streaming under hundreds of US banks</summary>

<br/>

Contributed to modernizing digital banking infrastructure serving **hundreds of community banks and credit unions** across the US, working with **Kafka**-based event streaming for core banking flows.

Same discipline as Lulo, one order of magnitude wider: event ordering, replay, and the fact that a stream is a contract you can't take back.

*Takeaway: in event-driven banking, your schema is your API and your history is your source of truth.*

</details>

<details>
<summary><b>2026 · Now</b> — automating the loop I've been running by hand for seven years</summary>

<br/>

After Xebia I turned the same architectural instincts toward AI-assisted engineering — not chat wrappers, but **harnesses**: pipelines with contracts, review gates and reproducible outputs.

- **[code-from-docs](https://github.com/qohat/code-from-docs)** — doc-driven code generation. `docs/` is the source of truth; one workflow turns specs into a GitHub issue backlog, another writes the code on a branch and opens a PR. The thing being built is a functional agent harness in **Rust**, small enough to watch the whole loop work.
- **[claude-assistant](https://github.com/qohat/claude-assistant)** — a multi-agent orchestrator over Telegram on the Claude Agent SDK: routing, per-agent queues with a journal, cron scheduling, persistent memory over SQLite + FTS5 via MCP.
- **[product-launcher](https://github.com/qohat/product-launcher)** — one repo, one deploy, N products. Each product is a config file; launching is four commands (Stripe + DB sync, GH Actions → VPS).
- **[gh-workflows](https://github.com/qohat/gh-workflows)** — typed CI/CD with **Scala** and **Pkl**, because YAML shouldn't be the last untyped thing in the stack.

*Takeaway: same job as always — find the boundary, make it explicit, let the machine do the rest.*

</details>

---

## The through-line

Different companies, one obsession: **make illegal states unrepresentable, then make the system cheap and fast.**

That's why the languages on my profile look the way they do — Scala 3, Kotlin + Arrow, Haskell, F#, Rust. Not preference for its own sake: in payments, pensions and playback, the compiler catching it at 2pm beats a pager catching it at 2am.

<details>
<summary><b>Stack, honestly labeled</b></summary>

<br/>

| | |
|---|---|
| **Daily driver** | Scala 3 · Kotlin · Java · TypeScript |
| **Reach for often** | Rust · Python · Go |
| **Love language** | Haskell · F# · Arrow-kt · cats-effect · fs2 |
| **Data & events** | DynamoDB · Kafka · Kinesis · PostgreSQL · RabbitMQ |
| **Cloud & ops** | AWS (multi-region) · Terraform · AWS CDK · GitHub Actions · Datadog |
| **Contracts** | Smithy / Smithy4s · gRPC · GraphQL · Pkl |
| **Domains** | Media streaming · Digital banking · Pensions · Retail at scale |

</details>

---

<p align="center">
  <a href="https://www.linkedin.com/in/qohat-pretel-polo-871a02134/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:qohatpp@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center"><sub>Ask me about multi-region trade-offs, shrinking a DynamoDB bill, or why your event schema is already an API.</sub></p>
