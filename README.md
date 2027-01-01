# Which Data Center Load Counts: How Six PJM States Screen Large-Load Requests

How Pennsylvania, Virginia, Ohio, Maryland, New Jersey, and Illinois screen data center electricity requests before they count in the load forecasts that set PJM's capacity needs: forecast review, contract terms, collateral, duplicate-request disclosure, and public reporting. Current as of January 1, 2027.

**Interactive version:** [jphoebus.github.io/large-load-screening](https://jphoebus.github.io/large-load-screening/)

**All projects:** [jphoebus.github.io](https://jphoebus.github.io/)

## Why this comparison

PJM's capacity auctions buy enough supply to meet a forecast, and data center requests now drive much of that forecast. Utilities submit their expected large loads to PJM, but much of the screening that separates real projects from speculative ones happens in state law, commission orders, and utility tariffs. This comparison puts those state tools side by side for six PJM states. It is a companion to [Who pays for data center power](https://jphoebus.github.io/large-load-tariffs/), which compares large-load tariffs, and asks a different question of the same terms: what they do to the forecast.

## How PJM decides what counts

- **PJM's test.** Under Manual 19, Revision 39 (effective June 30, 2026), load counts as firm for capacity auction years only with "an ESO or CC or long-term supply commitment (with new or existing resources) plus a financial commitment (such as credit/collateral support or infrastructure investment)." On Dec. 17, 2026, FERC accepted PJM's third compliance filing in its co-located load proceeding and said PJM's Nov. 16 filings will be addressed in a later order.
- **The state step.** Utilities must record when they shared their submission with the state regulator and what feedback came back, with the regulator's verification. The review is voluntary for the regulator, and PJM makes the final determination.
- **What's at stake.** PJM's Independent Market Monitor attributes $6.3 billion of the $16.4 billion in 2028/2029 capacity charges (38.2%) to data center load. In September, the monitor also reported that 42% of forecast data center growth through 2028/29 had been canceled or delayed. On Dec. 22, PJM said it is proposing a reliability backstop procurement in March, upon FERC approval, and developing an Interim Resource Adequacy Framework for new large loads.

## What stands out

- **Tariff terms do most of the screening.** Minimum bills, long contracts, collateral, and paid studies make a speculative request expensive to hold. In Ohio, about 13,000 MW of paid study requests produced 5,642 MW of signed agreements after AEP Ohio's tariff took effect, as reported.
- **The terms are converging.** Tariff thresholds run from 25 to 50 MW, bracketing PJM's own 50 MW line. Where minimum bills are set, they cluster at 80 to 85 percent of contracted demand.
- **Pennsylvania has gone furthest on forecast review.** Pennsylvania is the only one of the six states whose commission reviews utility forecasts to PJM under statute, with the underlying contracts in hand.
- **New Jersey and Maryland moved first on duplicate requests.** New Jersey and Maryland require developers to disclose duplicate requests at other utilities. Both requirements are still being implemented, and PJM's forecast process now asks a similar question.
- **States are on different timelines.** Ohio's tariff has been in effect since July 2025, and Illinois' deposit schedule since March 2026. In Pennsylvania, PPL's tariff was approved in June 2026. Virginia's rate class starts in January 2027, Maryland's tariffs are before its commission now, and New Jersey's are due around 2028. PJM's firm standard applies to the 2027 forecast.

## What to watch

- January 1, 2027: Virginia's GS-5 rate class takes effect.
- January 8, 2027: Post-hearing comments due at the Maryland PSC on the utilities' proposed large-load tariffs (PC 72).
- January 2027: PJM's 2027 long-term load forecast, after its Load Analysis Subcommittee reviews utilities' requested large-load adjustments. The forecast feeds the backstop procurement target (as reported).
- February 28, 2027: PJM's reliability backstop procurement takes effect, with cost allocation still before FERC.
- March 1-28, 2027: PJM's proposed bid window for the reliability backstop procurement, with the final procurement target set April 28 and results May 10, if FERC accepts the amended filing.
- March 1, 2027: Deadline for Virginia's SCC proceeding on utility load forecasting, as reported.
- Mid-2027: Pennsylvania PUC's second annual Act 45 report; New Jersey BPU standards; first DEP data center reports in Pennsylvania (July 1).
- Pending: FERC’s order on PJM’s Fast Energization filing (filed Nov. 16, 2026, Docket ER27-531-000; PJM asked for an order within 120 days); FERC’s Dec. 17 co-location order said these filings will be addressed in a later order.
- Pending: Publication of the Pennsylvania PUC's proposed interconnection rules (Docket L-2025-3059032) in the Pennsylvania Bulletin, which starts the 90-day comment period.

The question I expect to shape the next cycle: how states coordinate with one another so the same data center isn't counted in more than one territory.

## About the data

The full comparison is in [large-load-screening.csv](large-load-screening.csv), with one row per state and 11 columns: commission review of load forecasts, size threshold, contract term and minimum bill, collateral and deposits, studies and queue rules, duplicate-request disclosure, public pipeline reporting, status, sources, and last updated. Facts are drawn from statutes, commission orders, utility tariffs, and PJM documents wherever possible. Where a detail rests on a secondary source, the file says "as reported." This comparison is for policy analysis and is not legal or regulatory advice.

On FERC's October 9, 2026 order: [FERC order, PJM Interconnection, L.L.C., 197 FERC ¶ 61,019, Docket ER26-3515-000 (Oct. 9, 2026)](https://elibrary.ferc.gov/eLibrary/docinfo?accession_number=20261009-3055); Utility Dive, ["FERC rejects PJM large-load plan,"](https://www.utilitydive.com/news/ferc-pjm-large-load-interconnection-iras-byonc/832716/) October 12, 2026.

On the consumer advocates' request to postpone the 2029/30 capacity auction: [Utility Dive, consumer advocates' request to postpone the 2029/30 capacity auction](https://www.utilitydive.com/news/ratepayer-advocates-pjm-market-monitor-capacity-auction/875165/), Nov. 19, 2026; [PJM Board response to consumer advocates](https://www.pjm.com/-/media/DotCom/about-pjm/who-we-are/public-disclosures/2026/20261125-board-response-to-the-consumer-advocates-letter-urging-postponement-of-upcoming-bra.pdf), Nov. 25, 2026; [PJM answer, Docket EL27-21-000](https://www.pjm.com/-/media/DotCom/documents/ferc/filings/2026/20261130-el27-21-000.pdf), Nov. 30, 2026; [FERC notice establishing comment period, Docket EL27-21-000](https://public-inspection.federalregister.gov/2026-24850.pdf), Dec. 3, 2026; [Maryland Matters](https://marylandmatters.org/2026/12/09/pjm-power-auction-proceeds-despite-pleas-for-delay-from-maryland-other-states/), Dec. 9, 2026.

On the 2029/2030 auction results and FERC's co-location order: [PJM news release, Dec. 22, 2026](https://www.pjm.com/-/media/DotCom/about-pjm/newsroom/2026-releases/20261222-pjm-capacity-auction-underscores-urgent-need-for-new-electricity-supply.pdf); [FERC order, Docket EL25-49-003 (Dec. 17, 2026)](https://www.ferc.gov/sites/default/files/2026-12/EL25-49-003.pdf).

## Related projects

- [Who pays for data center power](https://jphoebus.github.io/large-load-tariffs/)
- [What states changed on data centers in 2026](https://jphoebus.github.io/data-center-legislation-2026/)
- [State data center incentives, compared](https://jphoebus.github.io/state-incentive-comparison/)
- [What counts as exempt data center equipment](https://jphoebus.github.io/data-center-exempt-equipment/)
- [How states check their tax incentives](https://jphoebus.github.io/tax-incentive-evaluation/)
- [DOE's SPARK grid selections, tracked](https://jphoebus.github.io/spark-grid-tracker/)
- [Are state rules ready for quantum computing?](https://jphoebus.github.io/quantum-readiness/)

## About me

I'm Joshua Phoebus. I spent seven and a half years in Pennsylvania state government, including four years as Director of Performance and Transformation in the Office of Governor Tom Wolf, where I led the Commonwealth's performance-based budgeting engagement across twenty-nine executive agencies and guided agencies on compliance with the tax credit reviews required under Act 48.

- LinkedIn: [linkedin.com/in/joshuaphoebus](https://www.linkedin.com/in/joshuaphoebus)
- Website: [joshuaphoebusllc.com](https://www.joshuaphoebusllc.com)
