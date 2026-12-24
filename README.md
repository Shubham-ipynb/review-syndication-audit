# Proving Review Syndication Across 15 Retailers

![checks](https://img.shields.io/badge/checks-215%2C355-0A66C2)
![skus](https://img.shields.io/badge/SKUs-40%2C505-0A66C2)
![retailers](https://img.shields.io/badge/retailers-15-0A66C2)
![live rate](https://img.shields.io/badge/reviews%20live-85.3%25-E8A317)
![proof](https://img.shields.io/badge/evidence-page%20level-2EA44F)
![python](https://img.shields.io/badge/Python-requests%20%7C%20BeautifulSoup-3776AB?logo=python&logoColor=white)

An audit platform that checked **215,355 SKU x review pairs** across **40,505 listed SKUs** on **15
retailers**, with page-level proof for every claim, and found that only **85.3%** of the reviews a brand
had paid to syndicate were actually rendering.

> Design write-up. The implementation belongs to my employer and is not published here.

---

## Results

| Metric | Value |
|---|---:|
| Retailers audited | 15 |
| SKUs listed | 40,505 |
| SKUs carrying reviews | 24,615 |
| SKU x review checks | 215,355 |
| Reviews confirmed live | 183,597 (**85.3%**) |
| Best retailer | 94.4% |
| Worst retailer | **55.6%** |

The spread was the finding. One retailer at 55.6% was a configuration problem worth real money, and the
brand had been told everything was fine.

---

## The problem

A brand syndicates its product reviews to the retailers that sell it. The syndication vendor reports
success. Retailers display what they display. Nobody checks whether the two agree.

The question sounds simple — *is review X visible on retailer Y's page for SKU Z?* — and is not:

- every retailer identifies products differently (UPC, retailer SKU, TCIN, internal IDs)
- some expose a public JSON review feed, others render client-side, others paginate
- a review can exist but sit on page 7, or be attributed to a different product in the same review group
- "not found" has at least four causes, and they need different fixes

## Architecture

```mermaid
flowchart LR
    M["Master SKU list<br/>(activation recap)"] --> R

    subgraph R["Per-retailer resolver"]
        R1["UPC search"]
        R2["TCIN / retailer ID"]
        R3["Site search fallback"]
    end

    R --> F

    subgraph F["Review fetch"]
        F1["Public JSON feed"]
        F2["Browser automation"]
    end

    F --> MATCH["Universal matcher<br/>review ID + full text + nickname"]
    MATCH --> V{"Resolved<br/>unambiguously?"}
    V -- "no" --> Q["Quarantine<br/>counted as neither"]
    V -- "yes" --> PR["Verdict + stored page proof"]
    PR --> OUT["Per-retailer gap report"]
```

---

## Approach

**One resolver per retailer, one matcher for everyone.** Product identity is retailer-specific and messy.
Review identity is universal: review ID plus full text plus nickname. Separating the two kept 15
integrations from becoming 15 bespoke pipelines.

**Public APIs where they exist, browser automation only where they do not.** Three retailers exposed usable
JSON endpoints. The rest needed rendering. Cheapest correct method per retailer, not one method everywhere.

**Proof, not assertion.** Every "live" verdict stores the evidence that produced it. When the client
challenged a number — and they did — the answer was a stored page, not an argument.

> **Quarantine over guessing.** When a product could not be resolved unambiguously it went to a
> "not verified" bucket rather than being counted either way. A defensible 85.3% beats a confident 92%.

---

## What I would do differently

- **Version the master list.** It changed under me mid-audit and reconciling cost a day.
- **Store raw responses from the first run,** not just parsed verdicts. Re-deriving conclusions without
  re-fetching is worth the storage.
- **Type the failures from the start:** out of stock, delisted, unresolvable ID, blocked. I added that
  taxonomy late and had to re-run.

## Stack

`Python` `requests` `BeautifulSoup` `browser automation` `pandas` `Parquet intermediates`
`per-retailer rate limiting`
