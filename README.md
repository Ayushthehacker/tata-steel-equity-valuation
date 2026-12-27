# Tata Steel: equity valuation

Valuation of Tata Steel Limited (NSE: TATASTEEL) as of 17 June 2026, when the share price was INR 199. It covers three
years of reported results (FY2024 to FY2026) and three years of projections (FY2027E to FY2029E).

## Result

The two methods disagree, and the reasons why are the main finding.

| Method | Value per share | Basis |
|---|---:|---|
| DCF | INR 98 to 103 | 12.0% WACC, 3.5% terminal growth |
| Trading comparables (used for the INR 215 target) | INR 159 to 271, midpoint 215 | 8x to 12x FY2026 EBITDA, 10x midpoint |
| Market price | INR 199 | 17 June 2026 |

![Implied value per share by method](football_field.png)

- **Reverse DCF:** the market price implies a cost of capital of about 9.0%, against 12.0% in the model.
- **Relative value:** Tata Steel trades at 9.4x EV/EBITDA against 14.4x for JSW Steel, a gap of about five turns. It
  reflects risk in the Netherlands and UK businesses and higher leverage.
- **Earnings:** EBITDA is projected to grow 20%, from INR 34,848 crore in FY2026 to INR 41,879 crore in FY2029E. Net
  debt falls from 2.3x to 1.5x EBITDA.

## Files

| File | Contents |
|---|---|
| `1_Tata_Steel_Data.xlsx` | Three years of reported financial and segment data, with sources |
| `2_Tata_Steel_Three_Statement_Model.xlsx` | Linked income statement, balance sheet and cash flow, with debt, working capital and asset schedules |
| `3_Tata_Steel_DCF.xlsx` | Free cash flow, WACC, two terminal value methods, reverse DCF, sensitivities and scenarios |
| `4_Tata_Steel_Comps.xlsx` | Indian and global peers, implied value and football field |
| `Tata_Steel_Business_Summary.docx` | Business overview, risks and reasoning behind the assumptions |

Blue cells are inputs and black cells are formulas. To change the projections, start with `Assumptions` in file 2.

## Limitations

- File 3 holds the projections from file 2 as values, so a change in file 2 has to be copied across.
- The DCF has only three explicit years, and terminal value is about 83% of enterprise value.
- The DCF exit multiple (5.5x) is well below the 10x midpoint used in the comparables. This explains much of the gap
  between the two results.
- "Other assets" and "other liabilities" are balancing figures held flat in the projections.
- Peer data comes mainly from Screener.in and other secondary sources.

Built from public information for educational purposes. Not investment advice, and not affiliated with Tata Steel.
