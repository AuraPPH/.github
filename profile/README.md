# AuraPPH

**Mothers don't die from lack of care. They die from a 50% guess.**

Open-source, fully offline estimation of postpartum haemorrhage (PPH) blood
loss from a maternity-pad photo — for nurses and ASHA/ANM workers in
low-resource settings. No servers. No internet permission. Photos processed
in memory on the phone and deleted.

> Student research prototype. **Not a certified medical device.** Bench
> validation planned; clinical testing not started. Pad-free, synthetic-data
> validation only. No accuracy claims before measurement.

## The method — TRIVENI
1. **OPTICS** — channel-ratio indices from a flash / no-flash photo pair.
2. **AMOUNT** — stain area x penetration x calibration tables.
3. **CLINICAL LEDGER** — deterministic rules + vitals; sticky escalation;
   BLUE / AMBER / RED / DARK RED (deliberately no "safe" state).

## Repositories
- [aurapph](https://github.com/AuraPPH/aurapph) — project website, method, validation plan
- [aurapph-mobile](https://github.com/AuraPPH/aurapph-mobile) — offline Android app
- [aurapph-triveni-backend](https://github.com/AuraPPH/aurapph-triveni-backend) — TRIVENI engine, calibration, property tests

## Contributors wanted

We are unfinished and want genuine GitHub contributors: TypeScript engine
tests, Android/Capacitor, accessibility, Hindi/regional translations, docs,
and capture-quality gates.

- [Call for contributors](https://github.com/AuraPPH/aurapph-triveni-backend/issues/4)
- [Backend good first issues](https://github.com/AuraPPH/aurapph-triveni-backend/labels/good%20first%20issue)
- [Mobile good first issues](https://github.com/AuraPPH/aurapph-mobile/labels/good%20first%20issue)
- [Website good first issues](https://github.com/AuraPPH/aurapph/labels/good%20first%20issue)

Comment on an issue to claim it. Maintainers aim to respond within 48 hours.
PRs should include a short screen recording of the test/demo. Read
CONTRIBUTING first — safety rules are non-negotiable.

Built for Health Hackathon 3.0, VIT Bhopal x Johns Hopkins.
Team: Kartikey Singh (Lead), Dhyey Patel, Shagun, Kislay Kumar, Snehil Sahay.
Website: https://aurapph.vercel.app/
