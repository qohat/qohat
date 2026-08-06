<h1 align="center">Qohat Pretel Polo</h1>

<p align="center">
  <b>Software architect · Distributed backends · Functional programming</b><br/>
  <sub>Bogotá, Colombia 🇨🇴 · remote across the Americas</sub>
</p>

<p align="center">
  <i>I design systems that stay correct when millions of people hit them at once.<br/>
  Ten years in. These are the seven that explain the most.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white" />
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Arrow--kt-2E4E80?style=flat-square&logo=kotlin&logoColor=white" />
  <img src="https://img.shields.io/badge/Haskell-5D4F85?style=flat-square&logo=haskell&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Bedrock-01A88D?style=flat-square&logo=amazonwebservices&logoColor=white" />
  <img src="https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white" />
  <img src="https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white" />
</p>

---

## The arc

```mermaid
timeline
    title From mobile screens to media streaming and AI agents at scale
    2019 : Creativivo — Ionic + Firebase, freelance
         : Scotiabank Colpatria — credit products, build to go-live
    2019—2020 : Colfondos — the company's first microservices architecture
    2020—2021 : Lulo Bank — core banking for a digital-first bank
    2021 : S4N @ Starbucks — untangling a retail-scale promotions engine
    2021—2026 : Xebia — SiriusXM / Pandora playback across 3 AWS regions
              : Xebia — Banno / Jack Henry, Kafka for community banking
    2024—now : Answering — AI and RAG over regulated corpora, in production
    2026 : Independent — agent harnesses, doc-driven codegen, product infra
```

<table align="center">
<tr>
<td align="center"><b>~20×</b><br/><sub>storage cost cut,<br/>zero API changes</sub></td>
<td align="center"><b>3</b><br/><sub>AWS regions<br/>served live</sub></td>
<td align="center"><b>millions</b><br/><sub>of listeners<br/>on the hot path</sub></td>
<td align="center"><b>100s</b><br/><sub>of banks &<br/>credit unions</sub></td>
<td align="center"><b>10 yrs</b><br/><sub>in regulated &<br/>high-scale systems</sub></td>
</tr>
</table>

---

## The story

> Open a chapter to read it. Each one is a real system and what it cost to get right.

<details>
<summary><b>2019 · "just be creative, man"</b> — mobile apps, and learning that shipping is the point</summary>

<br/>

**Creativivo** (freelance) — El Dorado App, built with Ionic and Firebase Realtime DB. No architecture committee, no runbook: an idea, a deadline, and a thing in people's hands.

**Scotiabank Colpatria** — months later I was inside a bank, on the full build-to-production launch of major Colombian credit products, including the **Cencosud credit card** for Almacenes Jumbo. First lesson in what "go-live" means when money moves.

*Takeaway: velocity is a skill. So is the moment you realize velocity alone isn't enough.*

</details>

<details>
<summary><b>2019—2020 · Colfondos</b> — a company's first microservices architecture, inside regulation</summary>

<br/>

I built **Colfondos' first microservices architecture**, covering the member affiliation process and the filing of other core financial products — in a regulated pension-fund environment where "we'll fix it later" isn't available to you.

This is where service boundaries stopped being a diagram and became a decision with consequences: who owns which data, what happens when a downstream is down, what an auditor gets to see.

*Takeaway: architecture is mostly about choosing what you're allowed to be wrong about.*

</details>

<details>
<summary><b>2020—2021 · Lulo Bank</b> — core banking, where correctness is not negotiable</summary>

<br/>

Core banking microservices in **Java + Spring Boot** for one of Colombia's first fully digital banks. The brief was narrow and unforgiving: reliability and **financial correctness**.

You cannot round wrong. You cannot double-apply. You cannot lose a message. Retries have to be idempotent because they *will* happen.

*Takeaway: I stopped trusting comments and started trusting types. Everything below this line in my career follows from that.*

</details>

<details>
<summary><b>2021 · S4N @ Starbucks</b> — making a system possible to change again</summary>

<br/>

As a consultant I joined the team behind the **promotions engine** — one of the highest-complexity systems in Starbucks' stack, running at retail scale across thousands of locations.

It had grown unwieldy: the kind of system where every change is a negotiation with the past. My contribution wasn't features. It was **subtraction** — simplifying the architecture, cutting accidental complexity, making it evolvable again.

*Takeaway: the hardest engineering work often shows up as a smaller diff, not a bigger one.*

</details>

<details>
<summary><b>2021—2026 · Xebia</b> — audio for millions, and event streaming under hundreds of banks ⭐</summary>

<br/>

Four and a half years consulting across high-scale product engineering teams in the US and Colombia.

### SiriusXM / Pandora — software architect on media streaming

The center of it was the **Playback Service** (**Scala 3**) — the system that sequences and delivers audio to millions of listeners across **3 AWS regions**. I worked from the architecture level: service boundaries, data modeling, latency, consistency, availability — the four-way trade every streaming decision lands on.

| | |
|---|---|
| 🗜️ **~20× storage cost reduction** | Redesigned compressed data structures in **DynamoDB** — with **zero changes to public API contracts**. The kind of win nobody downstream ever has to know about. |
| 🌉 **Telemetry Bridge** | A **DynamoDB Streams → Kinesis** event pipeline with full **Datadog** observability across every environment and region. |
| 🎵 **Recommendation engine** | Contributed to DMCA-compliant ranking over DynamoDB, plus several event-driven services. |
| 📐 **Contracts & infra** | API contracts in **Smithy / Smithy4s**; infrastructure as code with **Terraform** and **AWS CDK**; CI/CD on **GitHub Actions**. |

### Banno / Jack Henry — digital banking

Contributed to modernizing digital banking infrastructure serving **hundreds of community banks and credit unions** across the US, working with **Kafka**-based event streaming for core banking flows.

Same discipline as Lulo, an order of magnitude wider: event ordering, replay, and the fact that a stream is a contract you can't take back.

*Takeaway: at this scale, cost, latency and correctness stop being three conversations and become one.*

</details>

<details>
<summary><b>2024—now · Answering</b> — AI and RAG in a domain that audits you 🤖</summary>

<br/>

The AI thread in my work isn't new and it isn't a demo — it has been running in production for years, in exactly the kind of domain that punishes hand-waving: **regulated Colombian institutions**, where an answer cites a *radicado*, an *expediente*, and a normative corpus, and an oversight body can ask you why.

### `ai-service` — Kotlin, since 2024

Where the thread starts. Recommendation and dispatch over LLMs, and then the unglamorous half that makes it real: **tracing and observability**, **OpenTelemetry**, streaming responses, load testing. An AI feature is a distributed system with a stochastic component — it needs the same instruments as any other.

### `kb-rag-agent` — the current generation

Multi-tenant RAG on **AWS Bedrock** with **S3 Vectors** and serverless document processing. This is the one that has everything in it.

**The part I care about most:** it's a **hexagonal architecture**, and the LLM lives on the outside. The domain — requirements, deadlines, control entities, criticality, competence routing, retrieval scope, document validity — is **pure, typed TypeScript with unit tests and zero AWS imports**. Retrieval, Bedrock, DynamoDB, S3 and the external process API sit behind **ports**, implemented as adapters. Ten years of "make illegal states unrepresentable", pointed at agents.

| | |
|---|---|
| 🧠 **Agents** | **Strands Agents SDK** over **Bedrock** (Amazon Nova). A graph — not a prompt chain: decision router, disambiguation node, and specialized classifier / case / writer / escalation / conversational agents behind a registry, configurable **per organization**. |
| 📚 **Retrieval** | Bedrock Knowledge Bases behind a `kb-retriever` port, with **tenant-scoped retrieval as a domain type** — the filter is modeled, not stringly-typed in a query. |
| 📄 **Ingestion** | **Python + boto3 Lambdas**: OCR through **Textract**, KB sync, and a dedicated ingestion-failure handler — because a pipeline without a failure path is a demo. |
| 🏗️ **Infra** | **AWS CDK** in TypeScript, split by concern: Bedrock, DocumentProcessing, DynamoDB, **Guardrails**, Monitoring, Security, ECS Fargate. |
| 🔭 **Observability** | **OpenTelemetry** traces + metrics (OTLP, Prometheus), `pino`, and a **cost table with a usage recorder** — token spend is a first-class metric, not a monthly surprise. |
| ✅ **Evals** | **LLM-as-judge** with scoring, fixtures and concurrency, running in **GitHub Actions**, reporting to Discord, with regression reports committed to the repo. Plus golden snapshot tests for rendered documents. |
| 🌊 **Transport** | **Fastify** + **Zod** schemas, **SSE** streaming with heartbeats so a long agent run outlives the load balancer's idle timeout. |

The test tree says the rest: `unit/` for the domain, `integration/` for the wiring, `golden/` for rendered output, `eval/` for the model. Four different questions, four different kinds of test.

Most of what I've learned here is a restatement of the banking lesson:

- **Retrieval scope is an access-control boundary.** A tenant filter that's too tight makes the corpus unreachable; too loose and you've leaked. Both are bugs, only one is a headline.
- **Shared mutable state comes back.** One agent instance shared across tenants is context bleed with extra steps.
- **A confident wrong answer is worse than no answer.** So: evals, structured output, and never letting a stack trace reach a citizen.

*Takeaway: an LLM doesn't relax any of the invariants. It just makes them harder to see.*

</details>

<details>
<summary><b>2026 · Now</b> — automating the loop I've been running by hand for a decade</summary>

<br/>

I turned the same architectural instincts toward AI-assisted engineering — not chat wrappers, but **harnesses**: pipelines with contracts, review gates and reproducible output.

- **[code-from-docs](https://github.com/qohat/code-from-docs)** — doc-driven code generation. `docs/` is the source of truth; one workflow turns specs into a GitHub issue backlog, another writes the code on a branch and opens a PR. The thing being built is a functional agent harness in **Rust**, small enough to watch the whole loop work.
- **[claude-assistant](https://github.com/qohat/claude-assistant)** — a multi-agent orchestrator over Telegram on the Claude Agent SDK: routing, per-agent queues with a journal, cron scheduling, persistent memory over SQLite + FTS5 via MCP.
- **[product-launcher](https://github.com/qohat/product-launcher)** — one repo, one deploy, N products. Each product is a config file; launching is four commands.
- **[gh-workflows](https://github.com/qohat/gh-workflows)** — typed CI/CD with **Scala** and **Pkl**, because YAML shouldn't be the last untyped thing in the stack.

*Takeaway: same job as always — find the boundary, make it explicit, let the machine do the rest.*

</details>

---

## Why functional, and why Arrow

Different companies, one obsession: **make illegal states unrepresentable, then make the system cheap and fast.**

That isn't aesthetics. In pensions, payments and playback, the bug you ship is a bug someone else pays for. A type is the cheapest place to catch it, a test is the second cheapest, and production is where it costs the most.

Which is why **[Arrow-kt](https://arrow-kt.io)** is my favorite thing to hand to a team that already knows Kotlin. It doesn't ask anyone to learn category theory or leave the ecosystem — it just makes the failure path *part of the signature*, and suddenly a whole class of 3am pages becomes a compile error:

```kotlin
// The errors are in the type. The happy path reads like the spec.
fun Raise<TransferError>.transfer(from: Account, to: Account, amount: Money): Receipt {
    ensure(amount.isPositive)      { InvalidAmount(amount) }
    ensure(from.balance >= amount) { InsufficientFunds(from.id) }
    ensure(to.isActive)            { InactiveAccount(to.id) }
    return post(from, to, amount)
}
```

No `null` sneaking through. No exception thrown three layers down and swallowed two layers up. No comment that says *"assumes amount > 0"* — because the compiler says it instead, and the compiler doesn't get tired at the end of a sprint.

Same idea, other dialects: `Either` and `Raise` in Kotlin, `cats-effect` and `fs2` in Scala, `Smithy4s` so the contract is generated rather than remembered, and Haskell and F# for the times I wanted to learn the idea somewhere it couldn't be diluted.

And it's the same idea that makes agents survivable. In the RAG system above, the model is the *least* trustworthy component in the stack — so it goes on the outside, behind a port, and the domain stays pure and typed. **A non-deterministic dependency is still just a dependency.** Functional architecture had an answer for those long before anyone called them agents.

---

## Learning in public

I've been learning out loud on this profile for years, and a lot of it started as material for other people:

- **[haskell-for-newbies](https://github.com/qohat/haskell-for-newbies)** — everything a newcomer needs to get past the first wall
- **[practical-fp-book-scala](https://github.com/qohat/practical-fp-book-scala-qohat.pretel)** · **[cats-effects](https://github.com/qohat/cats-effects)** · **[trying-shapeless](https://github.com/qohat/trying-shapeless)** — working the Scala FP canon in the open
- **[arrow-ktor](https://github.com/qohat/arrow-ktor)** · **[delivery-app-arrow](https://github.com/qohat/delivery-app-arrow)** — Arrow in real service shapes, not toy examples
- **[remember-java](https://github.com/qohat/remember-java)** — relearning Java 21 through tests, because that's the only way it sticks
- **[mu-haskell-grpc](https://github.com/qohat/mu-haskell-grpc)** · **[mu-haskell-graphql](https://github.com/qohat/mu-haskell-graphql)** — typed contracts, pushed to the extreme

If you're a Kotlin dev who's been eyeing Arrow and wondering whether it's worth it: **it is**, and I'll happily talk you through the first hour.

<details>
<summary><b>Stack, honestly labeled</b></summary>

<br/>

| | |
|---|---|
| **Daily driver** | Scala 3 · Kotlin · TypeScript · Java |
| **Reach for often** | Rust · Python · Go |
| **Love language** | Arrow-kt · cats-effect · fs2 · Haskell · F# |
| **AI in production** | AWS Bedrock (Knowledge Bases, Guardrails, Nova) · S3 Vectors · Strands Agents SDK · Claude Agent SDK · MCP · agent graphs & routing · multi-tenant RAG · Textract ingestion · LLM-as-judge evals · token-cost accounting |
| **Data & events** | DynamoDB · Kafka · Kinesis · PostgreSQL · RabbitMQ |
| **Cloud & ops** | AWS (multi-region) · ECS Fargate · Terraform · AWS CDK · GitHub Actions · Datadog |
| **Contracts** | Smithy / Smithy4s · gRPC · GraphQL · Pkl |
| **Domains** | Media streaming · Digital banking · Pensions · Retail at scale · GovTech |

</details>

---

<p align="center">
  <a href="https://www.linkedin.com/in/qohat-pretel-polo-871a02134/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:qohatpp@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

<p align="center"><sub>Ask me about multi-region trade-offs, shrinking a DynamoDB bill, why your event schema is already an API, or how to get typed errors into a Kotlin codebase without a rewrite.</sub></p>
