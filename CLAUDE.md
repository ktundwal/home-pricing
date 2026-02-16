# Home Pricing Analysis Project

This project is used to analyze fair market value of residential properties using comparable sales (comps).

## Workflow

1. **Gather subject property details** from King County Assessor records (most reliable source for specs)
2. **Collect comps** from realtor, MLS screenshots, or web searches
3. **Research each comp** individually for year built, views, lot features, sale date, condition
4. **Run adjusted comp analysis** accounting for differences in sqft, lot size, views, condition, age, bed/bath count
5. **Produce a fair market value range** with a best single-point estimate

## Key Data Sources

- **King County Assessor**: `https://blue.kingcounty.com/Assessor/eRealProperty/Detail.aspx?ParcelNbr=XXXXXXXXXX` (most reliable for specs: sqft, beds, baths, lot, year built, grade, condition, assessed value)
- **Redfin / Zillow / Homes.com**: Listing details, sale history (often blocked by 403 - use web search as fallback)
- **Ownerly**: Parcel numbers, basic property info
- **RealtyTrac**: Property details and estimated values for nearby addresses

## Analysis Conventions

- Finished basement sqft is valued at **50-75% of above-grade $/sqft** (use 60% as default)
- NWMLS typically reports above-grade sqft separately from below-grade
- Comps older than 2 years should be flagged as potentially stale
- Lake/mountain views add **$150K-$250K+** premium in Sammamish
- Always note comp adjustments: size, lot, views, condition, age, bed/bath count
- King County assessed value is a useful sanity check but can lag the market

## File Structure

```
analyses/          - Individual property analysis reports
  {address}/
    analysis.md    - Full comp analysis and FMV estimate
process/           - Reusable methodology docs
  approach.md      - Step-by-step analysis approach
  adjustments.md   - Adjustment factors and guidelines
```
