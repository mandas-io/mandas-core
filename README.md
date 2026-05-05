# Mandas Core

**Stop emailing banks to test your integrations.**

---

## The problem

Every fintech team building on top of a banking partner hits the same wall.

Bank sandboxes exist — but they only cover happy paths. The moment you need 
to trigger a payment return, a rejection, a mandate failure, or any 
non-happy flow, you're sending an email to the bank and waiting. Days, 
sometimes weeks.

That blocks your developers. That blocks your QA. That means payment edge 
cases go untested until they hit production.

This is the normal. It shouldn't be.

---

## What Mandas does

Mandas is an open source SEPA and SWIFT payment simulation engine you can 
run locally. Full ISO 20022 message support. Triggerable R-transactions on 
demand. Stateful payment lifecycle simulation. No email required.

```bash
docker pull mandasio/mandas-core
docker run -p 8080:8080 mandasio/mandas-core
# Simulator running at localhost:8080

# Trigger a payment return in one call
curl -X POST localhost:8080/simulate/return \
  -d '{ "paymentId": "...", "reasonCode": "AM04" }'
```

Zero to a running simulator in under 5 minutes. One API call to trigger 
the R-transaction your bank would take a week to arrange.

---

## What's coming

Mandas Core is in active development. Here's what's being built:

**Phase 1 — Core engine**
- [ ] ISO 20022 message parsing and validation
- [ ] SEPA Credit Transfer (pacs.008, pain.001)
- [ ] SEPA Direct Debit (pain.008, camt.054)
- [ ] R-transactions on demand — returns, rejects, refusals, reversals
- [ ] Full SEPA reason code support (AC01, AM04, MD01, MS02 and more)
- [ ] Docker image — zero to running in under 5 minutes
- [ ] REST API for triggering simulations programmatically

**Phase 2 — Platform**
- [ ] TypeScript and Python SDKs
- [ ] GitHub Actions integration
- [ ] Hosted cloud environment with dashboard
- [ ] Scenario builder — visual, no-code test configuration

**Phase 3 — Coverage**
- [ ] SWIFT MT103 and pacs.008 MX flows
- [ ] API skins — drop-in emulation of PagoNxt, Berlin Group, STET
- [ ] Community scenario library

---

## Why open source

The ISO 20022 engine is Apache 2.0 — free to use, free to contribute to, 
no licence friction. The moat is not the code. It's the fidelity of the 
simulation, the scenario library the community builds, and the hosted 
experience on top.

If you've built internal mocks of banking APIs and want to contribute them 
to something maintained and shared — this is the place.

---

## Follow progress

This repository is the right place to watch.

- ⭐ **Star this repo** to follow development
- 👁 **Watch** for releases and updates
- 💬 **[Discussions](https://github.com/mandas-io/mandas-core/discussions)** — 
  questions, ideas, and war stories about banking integrations welcome

If you've lived this problem — emailing banks, waiting for test failures, 
shipping payment integrations without proper edge case coverage — 
[open a discussion](https://github.com/mandas-io/mandas-core/discussions) 
and tell us about it. That feedback shapes what gets built first.

---

## Licence

Apache 2.0 — see [LICENSE](./LICENSE)

---

*Mandas — Simulate payments. Ship with confidence.*  
[mandas.io](https://mandas.io) · [github.com/mandas-io](https://github.com/mandas-io)
