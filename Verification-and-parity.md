# Verification and parity

The claim of this repository is reproducibility, so the tests are the product.

```bash
npm test            # no network (live checks skipped)
CC_LIVE=1 npm test  # adds the live parity checks
```

## Byte parity with the service

Each `.quotable.json` fixture holds the output of one real scan at crawlcheck.io — the service's own numbers, unaltered, with the scan id, score version and build sha they came from. The page is not committed; the fixture stores `page_sha256` of the exact response the scan read. The live test re-fetches with the same user-agent and Accept, refuses to compare unless the bytes are identical, and only then checks that the module reproduces every recorded field.

Drift is loud, not silent: a digest mismatch says the site changed, not the reader, and the fixture needs recapturing. One fixture (`emmanuelorta.com`) is deliberately marked `reproducible: false` because that page renders live figures hourly; it stays because its recorded reading disagrees with the other fixture's, which proves the reader does not flatten one site into another.

## Robots semantics cross-checked against a reference parser

The robots module was run over eleven live robots.txt files × eight crawler agents × eight paths and every verdict compared with `protego` (Google longest-match semantics): **704 of 704 agree, zero divergences.** The deliberate limits listed on [Modules](Modules) are inside that agreement because the paths exercised do not depend on `$` anchors or mid-path wildcards.

## What a green run means

CI runs the offline suite on every push to `main` and every pull request. It proves the readers still return what the service returned when the fixtures were captured. It does not prove the live sites have not changed — that is what `CC_LIVE=1` is for, and a failure there is information, not a bug.
