# Home Pricing Analysis Approach

## Step 1: Gather Subject Property Details

**Primary source: King County Assessor Records**

URL pattern: `https://blue.kingcounty.com/Assessor/eRealProperty/Detail.aspx?ParcelNbr=XXXXXXXXXX`

Find the parcel number via:
- Ownerly (search by address)
- Web search for "{address} parcel number King County"

Extract:
- Year built
- Bedrooms / bathrooms (full, 3/4, half)
- Total finished sqft (above-grade + basement separately)
- Lot size
- Stories
- Grade and condition
- Garage size
- Special features (daylight basement, fireplace count, etc.)
- Assessed value (land + improvements)
- Last sale date and price
- Zoning
- Lot notes (greenbelt, waterfront, etc.)

**Fallback sources** (Redfin/Zillow often return 403):
- Web search snippets often contain bed/bath/sqft in search result titles
- Homes.com, RealtyTrac, Estately may be fetchable
- City-data.com has tax assessment history

## Step 2: Organize the Comps

From the realtor's comp sheet or MLS data, extract for each comp:
- MLS number
- Status (Sold, Pending, Active)
- Sale price
- Address
- Beds / baths
- Square footage
- Lot size
- Price per sqft

## Step 3: Research Each Comp Individually

For each comp, search for:
- Year built
- Special features (lake views, custom builder, wine cellar, etc.)
- Sale date (how recent?)
- Lot characteristics (acreage, greenbelt, waterfront)
- Condition / renovation status
- Neighborhood context

**Red flags to note:**
- Comps older than 2 years (stale)
- Pending status (not confirmed sale price)
- Luxury/custom features not present in subject
- Significantly different lot sizes
- Lake/mountain views when subject doesn't have them

## Step 4: Adjusted Comp Analysis

For each comp, assess how it differs from the subject property and estimate adjustments:

### Adjustment Categories

| Factor | Typical Adjustment Range |
|--------|--------------------------|
| Square footage difference | $400-$650/sqft marginal (varies by market) |
| Basement vs above-grade sqft | Basement = 50-75% of above-grade value |
| Lake/mountain views | +$150K-$250K+ |
| Lot size difference | $5-$15/sqft for residential lots (diminishing returns above ~15K sqft) |
| Extra bedroom | +$20K-$40K |
| Extra bathroom | +$15K-$30K |
| Year built (newer) | +$10K-$20K per year (diminishing) |
| Condition (Average vs Good) | -$100K to -$200K |
| Recently renovated | +$100K-$300K depending on scope |
| Greenbelt adjacency | +$25K-$75K |

### Process

For each comp:
1. Start with comp's sale price
2. Add/subtract adjustments to estimate what the SUBJECT would be worth
3. Note confidence level (high/medium/low) based on how similar the comp is

## Step 5: Price Per Square Foot Analysis

Calculate two scenarios:
1. **Total sqft method**: Subject total sqft x average comp $/sqft
2. **Split method**: (Above-grade sqft x full $/sqft) + (Basement sqft x 60% of $/sqft)

The split method is more accurate when the subject has significant basement space.

## Step 6: Synthesize Final Estimate

1. **Remove outlier comps** (luxury customs, stale sales, very different properties)
2. **Weight remaining comps** by similarity to subject
3. **Cross-check** against King County assessed value
4. **Produce a range** (typically $150K-$250K wide)
5. **Best single-point estimate** at the center of the most likely range

## Step 7: Buyer vs Seller Guidance

- **If buying**: Offer range = bottom of FMV range minus 3-5%
- **If selling**: List price = top of FMV range (expect negotiation toward middle)

## Data Checklist: What to Provide

Before starting an analysis, gather as much of the following as possible. Items are ranked by impact on accuracy.

### Must-Have
- [ ] **Property address** (subject property)
- [ ] **Comp list** (screenshot or export from realtor/MLS) with price, sqft, beds, baths, lot size

### High Impact (ask your realtor for these)
- [ ] **Full MLS listing sheet for the subject** - 1-2 page PDF with photos, agent remarks, above-grade vs below-grade sqft breakdown, and asking price
- [ ] **Full MLS listing sheets for each comp** - Agent remarks describe renovations, views, and condition invisible in summary tables
- [ ] **CMA (Comparative Market Analysis) report** - Agents generate these with built-in adjustments; saves significant guesswork
- [ ] **Your knowledge of the property** - Does it have views? Has anything been renovated? Current interior condition? Why are you interested?

### Medium Impact
- [ ] **Listing photos** of the subject property (screenshots or links) - Helps assess condition, finishes, and views
- [ ] **Sale dates for each comp** - Determines how stale the data is
- [ ] **Whether you are buying or selling** - Changes how the estimate is framed
- [ ] **Any inspection reports or disclosures** - Reveals issues that affect value

### Nice-to-Have
- [ ] **Neighborhood context** - HOA fees, school district, walkability, planned developments nearby
- [ ] **Your target price or budget** - Helps calibrate guidance
- [ ] **Multiple comp sources** - Different agents may pull different comps; more data = better estimate

### What NOT to worry about
- MLS API access - King County Assessor records are more reliable for specs and freely accessible
- Zillow Zestimates - Automated valuations are noisy; comp-based analysis is superior
- Appraisal reports - Useful if you have one, but not needed for a fair market estimate

---

## Common Pitfalls

1. **Basement sqft confusion**: MLS may report above-grade only while assessor reports total. Always clarify.
2. **View premiums**: Lake/mountain views can add $200K+ but are easy to miss in comp data.
3. **Stale comps**: Markets shift. Comps older than 12-18 months need appreciation adjustment.
4. **Lot size diminishing returns**: Going from 10K to 20K sqft adds value. Going from 40K to 80K adds much less.
5. **Pending vs Sold**: Pending prices are asking prices, not confirmed sales.
6. **Custom/luxury features**: Wine cellars, home theaters, etc. are hard to value and often don't return full cost.
