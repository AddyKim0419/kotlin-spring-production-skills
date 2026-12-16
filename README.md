# Kotlin/Spring Boot Production Skills for Claude Code & Codex

Free AI-agent skills that catch the Spring Boot problems that only show up in production: JPA N+1 queries, Kafka duplicate delivery, and transactional-outbox mistakes.

Each skill is a plain `SKILL.md` — checks in order, output format, and the mistakes to refuse. No invented numbers, no "exactly-once" claims.

## What's here

| Skill | What it does | Availability |
|---|---|---|
| [`jpa-n1-detector`](skills/jpa-n1-detector/SKILL.md) | Detects JPA N+1 queries and proposes the smallest fix (fetch join, EntityGraph, batch fetch, or projection), with a Testcontainers test to prove it | **Free, in this repo** |
| `outbox-checklist` | Reviews transactional outbox + idempotent consumer code: atomicity, idempotency keys, ordering, relay, retry/DLQ | Free download (below) |
| `kafka-consumer-reviewer` | Reviews Kafka consumer config, deserialization, ack mode, idempotency, retry/DLQ, rebalance, observability | Free download (below) |

## Use it

Copy a skill folder into your agent's skills directory (`.claude/skills/<skill-name>/SKILL.md` in the project, or `~/.claude/skills/`), then ask:

> Use the jpa-n1-detector skill to review `OrderService.listOrders`.

The markdown is portable — it works in Codex with minor adaptation.

## Get the other two skills (free)

The full free sample pack (all three skills) is here — downloading it also joins the waitlist for the AI-Ready Kotlin/Spring Boot Starter:

**https://adrianstudio3.gumroad.com/l/dbtsyg**

## The playbook

The patterns behind these skills, written up symptom → diagnosis → fix → checklist with copy-pasteable Kotlin: N+1, Kafka duplicates, slow queries, Redis idempotency, incident response, testing/deployment.

- English (26 pages, $21): https://adrianstudio3.gumroad.com/l/efeojl — [Chapter 1 free](https://adrianstudio3.gumroad.com/l/bzsno)
- 한국어 (25페이지, $21): https://adrianstudio3.gumroad.com/l/vcorza — [1장 무료](https://adrianstudio3.gumroad.com/l/wqsai)
- Both editions ($29): https://adrianstudio3.gumroad.com/l/yhbpxcs

Storefront: https://addykim0419.github.io/

## Clean-room note

These skills encode general JPA/Hibernate and Kafka patterns from public documentation and common production practice. No employer code, internal data, or non-public designs.

By Adrian Studio — a Kotlin/Spring Boot backend engineer.
