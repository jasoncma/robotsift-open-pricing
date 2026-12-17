# RobotSift Open Commercial Robot Pricing & Procurement Dataset

Structured regional pricing observations, specification benchmarks, and free B2B procurement CSV worksheets maintained by **[RobotSift](https://robotsift.com)**.

- **Coverage:** **82 robot models** and **162 dated regional seller listings** across **17 regional markets plus Worldwide**, paired with **21 head-to-head buyer comparisons**.
- **Review window:** `2026-12-12` to `2026-12-16`
- **Website & interactive finder:** [robotsift.com](https://robotsift.com) | [Find & Filter Robots](https://robotsift.com/find) | [Public JSON API](https://robotsift.com/api)
- **License:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (attribution to RobotSift + link to `https://robotsift.com`)

---

## What is inside this repository

| File | Description | Live web equivalent |
| :--- | :--- | :--- |
| [`data/prices.csv`](data/prices.csv) | Full normalized table of 162 regional dealer & manufacturer price observations across 82 commercial, logistics, hospitality, cleaning, quadruped, and humanoid robots. | [robotsift.com/prices.csv](https://robotsift.com/prices.csv) |
| [`data/catalog-summary.json`](data/catalog-summary.json) | Machine-readable JSON index of all 82 models (`minimum_passage_cm`, `rated_payload_kg`, `origin_country`, `company_backing`, `deployment_stage`, regional counts, markets, and canonical URLs). | [robotsift.com/catalog.json](https://robotsift.com/catalog.json) |
| [`worksheets/12-line-commercial-scrubber-rfp.csv`](worksheets/12-line-commercial-scrubber-rfp.csv) | Standardized 12-line RFQ/RFP template separating robot hardware, charging/water docks, freight, mapping, VAT/tax, consumables, and service SLAs. | [Procurement Tools](https://robotsift.com/procurement-tools) |
| [`worksheets/lease-exit-clause-calculator.csv`](worksheets/lease-exit-clause-calculator.csv) | Spreadsheet template with live formulas computing scheduled remaining lease payments when a site cleaning contract ends before a 36-month or 60-month robot lease. | [Scrubber Lease Cost](https://robotsift.com/scrubber-lease-cost) |
| [`worksheets/6-question-dealer-quote-packet.csv`](worksheets/6-question-dealer-quote-packet.csv) | Mandatory 6-question quote packet + 4 pre-PO checks forcing dealers to itemize docks, BrainOS/autonomy renewal lock-ins, technician SLAs, and exit clauses. | [Procurement Tools](https://robotsift.com/procurement-tools) |
| [`worksheets/hospital-scrubber-tender-spec.csv`](worksheets/hospital-scrubber-tender-spec.csv) | Brand-neutral 12-line healthcare & NHS/YPO floor scrubber specification covering dB(A) noise, IEC 63327, offline navigation mode, and SLA tiers. | [Hospital Cleaning Robots](https://robotsift.com/hospital-cleaning-robots) |
| [`worksheets/hotel-lift-integration-checklist.csv`](worksheets/hotel-lift-integration-checklist.csv) | Owner-assigned hotel elevator & door integration checklist covering contractor signoff, interface modules, floor mapping, and acceptance trials. | [Hotel Lift Cost](https://robotsift.com/hotel-robot-lift-cost) |

---

## Selected verified benchmark findings (Dec 2026)

Every figure below comes directly from published manufacturer specs, dated seller pages, or written dealer confirmations compiled in `data/prices.csv`:

1. **UK commercial scrubber lease vs purchase exposure ([UK guide](https://robotsift.com/commercial-cleaning-robots-uk)):**
   - GO Robotics lists a large indoor floor scrubber starting at **GBP 25,870** to buy or **GBP 945/month** on a 60-month term (excl. VAT). Adding illustrated installation (GBP 1,500) and five years of consumables (GBP 500/yr) reaches **GBP 60,700** over five years vs **GBP 29,870** cash purchase before ongoing servicing. Ending a site contract at month 24 leaves **36 scheduled payments (GBP 34,020)** on the lease schedule.
2. **Germany workstation & station pricing gaps ([Germany prices](https://robotsift.com/cleaning-robots-germany)):**
   - ServBotics lists the **KEENON Kleenbot C40** at **EUR 13,350** (charger) vs **EUR 14,685** (water workstation), excluding 19% VAT, freight (EUR 350), and optional commissioning (EUR 750). Innobotics lists the **PUDU CC1** at **EUR 19,000** excl. VAT (hardware only, station extra).
3. **UAE deposit-only vs published AED listings ([UAE sourcing](https://robotsift.com/cleaning-robots-uae)):**
   - Desert Horizon lists the **PUDU CC1** with an **AED 2,000** preorder deposit without a published turnkey total, while Robotix Market lists the **KEENON Kleenbot C40** at **AED 55,250** excluding 5% UAE VAT and without a workstation.
4. **Hotel elevator integration multiplier ([Hotel lift cost](https://robotsift.com/hotel-robot-lift-cost)):**
   - Glatte lists the **KEENON BUTLERBOT W3** at **EUR 15,749** excl. VAT (lift work extra). Alpha11 lists elevator interface engineering at **EUR 4,900** plus **EUR 150/month per lift** in cloud control (EUR 13,900 over five years for one lift).
5. **Humanoids & frontier quotes ([Unitree G1 real cost](https://robotsift.com/unitree-g1-real-cost)):**
   - **Unitree G1** starts at **US$13,500** for the base unit excluding tax, shipping, and EDU/SDK developer upgrades (~2 kg arm capacity, total payload unpublished). **1X NEO** lists early access at **$20,000** purchase or **$499/month** subscription excl. tax. Most other frontier humanoids remain quote-only.

---

## Interactive tools & country guides on RobotSift

- **Calculators & Sizer:** [Ungated Commercial Robot Sizer](https://robotsift.com/commercial-robot-sizer) | [Scrubber ROI & Payback Calculator](https://robotsift.com/scrubber-roi-calculator) | [Lease Exit Cost Calculator](https://robotsift.com/scrubber-lease-cost) | [Hotel Lift Integration Cost](https://robotsift.com/hotel-robot-lift-cost) | [Side-by-Side Offer Comparison](https://robotsift.com/quotes)
- **EMEA Buying Guides:** [UK Cleaning Robots](https://robotsift.com/commercial-cleaning-robots-uk) | [UAE Cleaning Robots](https://robotsift.com/cleaning-robots-uae) | [UAE Hotel Delivery](https://robotsift.com/hotel-delivery-robots-uae) | [Saudi Arabia Sourcing](https://robotsift.com/cleaning-robots-saudi-arabia) | [Germany Prices](https://robotsift.com/cleaning-robots-germany) | [Portugal Prices](https://robotsift.com/cleaning-robots-portugal)
- **Vertical Buyer Guides:** [Hospital Cleaning Robots](https://robotsift.com/hospital-cleaning-robots) | [Warehouse & Factory AMRs](https://robotsift.com/warehouse-amr-buyers-guide) | [Mall & Airport Scrubbers](https://robotsift.com/mall-airport-cleaning-robots)
- **For Dealers & OEMs:** [Submit or claim your local listing (Free)](https://robotsift.com/partners) | [Commercial Independence Charter](https://robotsift.com/how-we-make-money)
- **Machine-Readable Endpoints:** [`llms.txt`](https://robotsift.com/llms.txt) | [`llms-full.txt`](https://robotsift.com/llms-full.txt) | [`openapi.json`](https://robotsift.com/openapi.json)

---

## Citation

If you use this dataset or worksheet templates in research, tenders, or software, please cite:

> RobotSift (2026). *Open Commercial Robot Pricing & Specifications Dataset (82 models, 162 regional listings)*. https://robotsift.com
