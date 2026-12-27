---
tags: "@tag:diy-sync @tag:marusya-api @tag:cabinet @tag:vk-login @tag:hook-token"
---

# `docs/implementation/`

Как устроена интеграция `marusya_diy` внутри: части и их зависимости, два вида записей,
жизненный цикл аккаунта, синхронизация и принятые решения.
Родитель: [`../index.md`](../index.md).

- [`README.md`](README.md) — назначение и граница, части, записи, синхронизация, решения.
- [`structure.puml`](structure.puml) — части интеграции и кто от кого зависит.
- [`account-states.puml`](account-states.puml) — состояния аккаунта и переходы между ними.
- [`sync.puml`](sync.puml) — последовательность синхронизации аккаунта, включая откат.
