# Mega-cap equity valuation models

DCF, reverse DCF and Monte Carlo workbooks for 10 of the largest US companies (excluding NVIDIA). Prices as of the Dec 27, 2026 MetaCap data. Built with AI assistance (Claude, made by Anthropic). Educational work, not investment advice.

| Company | Price | Bear | Base | Bull | Monte Carlo median | Model WACC | Market-implied WACC |
|---|---|---|---|---|---|---|---|
| [Apple](AAPL/) | $343.76 | $124 | $154 | $189 | $147 | 10.1% | 6.2% |
| [Alphabet](GOOGL/) | $290.16 | $109 | $173 | $259 | $160 | 10.0% | 7.4% |
| [Microsoft](MSFT/) | $463.73 | $218 | $312 | $433 | $292 | 10.1% | 7.9% |
| [Amazon](AMZN/) | $274.04 | $93 | $160 | $247 | $145 | 10.4% | 7.7% |
| [SpaceX](SPCX/) | $154.47 | $12 | $43 | $103 | $37 | 12.4% | 6.2% |
| [Anthropic](ANT/) | $154.16 | $33 | $80 | $181 | $73 | 12.6% | 8.1% |
| [Broadcom](AVGO/) | $404.12 | $169 | $292 | $489 | $269 | 10.9% | 8.8% |
| [Meta Platforms](META/) | $729.11 | $248 | $435 | $698 | $396 | 10.5% | 7.8% |
| [Tesla](TSLA/) | $385.83 | $15 | $41 | $93 | $35 | 12.8% | 4.2% |
| [Eli Lilly](LLY/) | $1,346.24 | $656 | $941 | $1,321 | $858 | 8.7% | 7.1% |

## Reading the results
Every base case is below the market price. Treat that as a finding to interrogate, not ten sell calls: results depend heavily on a 4.88% risk-free rate, estimated betas, a five-year forecast that then drops to 3% growth, and judgment-based margin and capex paths. The reverse DCF shows what the market price requires instead.

## Method
- **DCF:** unlevered free cash flow, CAPM-based WACC, Gordon-growth terminal value, bear/base/bull cases and a sensitivity grid.
- **Reverse DCF:** solves for the implied growth, margin, WACC and terminal growth with formula-based bisection.
- **Monte Carlo:** 5,000 triangular-distribution trials with fixed random draws.

## Company selection
Apple, Alphabet, Microsoft, Amazon, SpaceX, Anthropic, Broadcom, Meta, Tesla and Eli Lilly. Berkshire Hathaway ranks above Lilly but is left out because a free-cash-flow DCF suits an insurance conglomerate poorly. Non-US listings such as TSMC are excluded.

## Limitations
Data comes largely from earnings releases and third-party filing summaries; verify against the original filings. Some inputs are estimates and are flagged in each workbook's Guide and Inputs sheets. SpaceX and Anthropic have very short public histories.
