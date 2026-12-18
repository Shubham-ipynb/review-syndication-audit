# Proving Review Syndication Across 15 Retailers

An audit platform that checked **215,355 SKU × review pairs** across **40,505 listed SKUs** on **15
retailers**, with page-level proof for every claim — and found that only **85.3%** of reviews a brand had
paid to syndicate were actually rendering.

> Design write-up. The implementation belongs to my employer and is not published here.
>
> ---
>
> ## The problem
>
> A brand syndicates its product reviews to the retailers that sell it. The syndication vendor reports
> success. Retailers display what they display. Nobody checks whether the two agree.
>
> The question sounds simple — *"is review X visible on retailer Y's page for SKU Z?"* — and is not:
>
> - Every retailer identifies products differently (UPC, retailer SKU, TCIN, internal IDs).
> - - Some expose a public JSON review feed; others render reviews client-side; others paginate.
>   - - A review can exist but sit on page 7, or be attributed to a different product in the same review group.
>     - - "Not found" has at least four causes, and they need different fixes.
>      
>       - ## Approach
>      
>     - ```
 master SKU list ──► per-retailer resolver ──► review fetch ──► match ──► proof
       (recap)          UPC / TCIN / search       API or DOM     by ID +    page
                                                                       full text  capture
                                                                       ```

                                                                       **One resolver per retailer, one matcher for everyone.** Product identity is retailer-specific and messy;
                                                                       review identity is universal (review ID plus full text plus nickname). Separating the two kept 15
                                                                       integrations from becoming 15 bespoke pipelines.

                                                                       **Public APIs where they exist, browser automation only where they don't.** Three retailers exposed usable
                                                                       JSON endpoints; the rest needed rendering. Cheapest correct method per retailer, not one method everywhere.

                                                                       **Proof, not assertion.** Every "live" verdict stores the evidence that produced it. When the client
                                                                       challenged a number — and they did — the answer was a stored page, not an argument.

                                                                       **Quarantine over guessing.** When a product couldn't be resolved unambiguously, it went to a
                                                                       "not verified" bucket rather than being counted either way. A defensible 85.3% beats a confident 92%.

                                                                       ## Results

                                                                       | | |
                                                                       |---|---|
                                                                       | Retailers audited | 15 |
                                                                       | SKUs listed | 40,505 |
                                                                       | SKUs with reviews | 24,615 |
                                                                       | SKU × review checks | 215,355 |
                                                                       | Live | 183,597 (85.3%) |
                                                                       | Range across retailers | 55.6% – 94.4% |

                                                                       The spread was the finding. One retailer at 55.6% was a configuration problem worth real money; the brand
                                                                       had been told everything was fine.

                                                                       ## What I would do differently

                                                                       - **Version the master list.** It changed under me mid-audit and reconciling took a day.
                                                                       - **Store raw responses from the first run**, not just parsed verdicts — re-deriving conclusions without
                                                                         re-fetching is worth the storage.
                                                                         - **Treat "not found" as a typed error** from the start: out of stock, delisted, unresolvable ID, blocked.
                                                                           I added the taxonomy late and had to re-run.

                                                                           ## Stack

                                                                           Python · requests · BeautifulSoup · browser automation · pandas · pickle/parquet intermediates · per-retailer
                                                                           rate limiting
                                                                           
