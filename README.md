> **Moved.** This project now lives in [`hardening-labs/strata`](https://github.com/Unskilled0ne/hardening-labs/tree/main/strata) with its full history. This repository is archived.

# strata

**SBOM diff, vulnerability delta, and VEX — proving in CI that a dependency bump removed a real CVE and that a VEX statement is honoured.**

A software bill of materials is only useful if you can see how it *changes*.
`strata` takes an app across a single dependency bump and proves three things on
every push:

```
SBOM(before) + grype  ─► CVE-2020-14343 PRESENT      → vulnerable
SBOM(after)  + grype  ─► CVE-2020-14343 GONE         → remediated by the bump
sbom_diff(before,after) ─► pyyaml 5.3.1 → 6.0.1       → the change, in one line
vex_apply(before, VEX)  ─► CVE-2020-14343 SUPPRESSED  → with a written justification
```

The vulnerable version (`PyYAML==5.3.1`) carries a stable, well-known advisory
(**CVE-2020-14343 / GHSA-8q59-q68h-6hv4**); bumping to `6.0.1` clears it. The
test asserts on that specific advisory id, so the result does **not** drift as
the vulnerability database grows.

## The pieces

- **Syft** generates an SBOM for the before and after app
  ([`app/before`](app/before), [`app/after`](app/after)).
- **Grype** scans each SBOM. The before scan must contain the advisory; the
  after scan must not.
- [`tools/sbom_diff.py`](tools/sbom_diff.py) diffs the two SBOMs and reports
  added / removed / version-changed packages.
- [`tools/vex_apply.py`](tools/vex_apply.py) consumes an
  [OpenVEX](https://openvex.dev/) document
  ([`vex/pyyaml-not-affected.json`](vex/pyyaml-not-affected.json)) and suppresses
  findings a statement marks `not_affected`, keeping the justification — then
  gates on whatever high/critical findings remain *active*.

A VEX statement records a human decision — "this CVE does not apply to us,
because …". `strata` keeps that decision as data, applies it to the scan, and
shows the reason alongside the suppressed finding instead of silently dropping
it.

## Run it

Requires Docker.

```bash
bash tests/run_supplychain.sh
```

Expected tail:

```
 strata supply-chain: 5 passed, 0 failed
```

## Layout

```
app/before, app/after    the app across one dependency bump
vex/pyyaml-not-affected.json  an OpenVEX not_affected statement + justification
tools/sbom_diff.py        diff two Syft SBOMs
tools/vex_apply.py        apply OpenVEX to a Grype result and gate on active high/crit
tests/run_supplychain.sh  the proof (delta both ways, diff, VEX)
.github/workflows/        CI: the supply-chain proof + shellcheck
```

## Limits (what this does and does not prove)

- **The VEX applier here is deliberately small and auditable.** It matches on
  vulnerability id (primary or related CVE) and package PURL, and honours
  `not_affected`/`fixed`. It is a readable reference consumer, not a full VEX
  implementation — scanners such as Grype consume VEX natively (`grype --vex`),
  and production pipelines should prefer that plus signed VEX provenance.
- **A VEX `not_affected` is only as good as its justification.** Suppressing a
  finding is a claim that must be true (here: the app uses `safe_load`, never
  `load`/`full_load`). `strata` preserves the justification so it can be
  reviewed; it does not verify the claim against the code.
- **The posture check is scoped to one advisory on purpose.** Asserting "zero
  findings after the bump" would be flaky as new CVEs are published; asserting
  that *this* advisory is present before and absent after is stable and is the
  real thing a bump is meant to prove.
- **The app is a one-line fixture.** It exists to carry a real, known advisory
  through a real SBOM/scan pipeline, not to be a service.

## License

MIT — see [LICENSE](LICENSE).
