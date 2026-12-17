# eRes
My research on Energy Resilience through Renewables, on how electrification and domestic clean power could reduce India’s exposure to oil shocks. It is a work in progress and under review, so its figures and conclusions may change.

> **Status: under review.** Core sections are complete. An extension of the problem statement may be added.

**[Read my research](Energy_Resillience_through_Renewables.pdf)**

## The question

India imports most of its energy. In 2024-25 it imported about **89% of its crude oil, half of its natural gas and a quarter of its coal**. This makes our economy vulnerable to events it cannot control. The 2026 Strait of Hormuz crisis showed this clearly: India's crude basket peaked near $157 a barrel and the rupee fell to about 94 per dollar. Extra fossil-fuel import costs reached about $22 billion between March and August 2026.

This project evaluates if **electrifying the economy and generating that electricity from renewable/non-traditional sources** (sunlight, wind and, over time, nuclear) can protect India's economy as well as its climate.

## The central idea: buying fuel vs investing in technology

- **Fuel is a flow.** It is burned once and must be bought again every day, at whatever price the world market sets.
- **Equipment is a stock.** A solar panel is bought once and produces electricity for about 25 years, whatever happens to fuel prices.

Here is a worked example. 1 GW of solar in India produces about 1.62 TWh a year. Over 25 years, allowing for panels losing 0.5% of output a year, that totals about **38 TWh**, the sum of a geometric series. Producing the same electricity from imported LNG would cost **$3.1–8.8 billion** in fuel. The solar hardware costs about **$0.10–0.12 billion**, or 1–4% of the fuel it replaces.

## Key findings so far

1. **Energy imports are a large, recurring cost.** India's gross fossil-fuel import bill is roughly 5% of GDP.
2. **Clean power is now cheaper than new coal.** Solar plus batteries, available at peak times, has been contracted at **₹5.25/kWh for 25 years**. New coal costs ₹5.38–6.30/kWh.
3. **Coal gets more expensive as it runs less.** When a coal plant runs less, its fixed costs are spread over fewer units: `AC = v + F / (8,760 × PLF)`. At 69% utilisation coal costs about ₹4.80/kWh. At 55% it rises to ₹5.28, and at 40% to ₹6.18.

 <img width="1280" alt="coal_average_cost" src="figures/coal_average_cost.png" />
   *Figure 1. Average cost of coal electricity against plant load factor. The fuel cost per unit stays flat, but the average cost rises steeply as the plant runs less. My calculation, based on Ember data.*
   
4. **The outcome depends on how fast India builds.** In the scenario model, a high-ambition path cuts coal's share of electricity from 71% to about **15% by 2047**. Its average generation cost ends about **17% lower** than a stalled path. A stalled path would need roughly **150–600 GW of new coal** (central estimate about 380 GW).
5. **The bottlenecks are the grid and manufacturing, not generation cost.** About 470 GWh of renewable power was curtailed in January–March 2026. India still imports about 100% of its polysilicon and 98% of its solar wafers.
6. **Oil shocks mostly don't reach consumer prices, because they are absorbed elsewhere.** About three-quarters of a crude price rise reaches wholesale fuel prices within seven months, but pump prices have not moved with crude since 2022. Over the whole period headline inflation hardly changes, but in the last few years the effect looks bigger (see below).

## Scenario model

A year-by-year Python model, 2025–2047. Clean supply = capacity × capacity factor. Coal fills the remaining demand. The model then computes cost, emissions and the oil saved by electric vehicles.

| Result in 2047 | Stalled | Current policy | Electrotech |
|---|---|---|---|
| Coal share of electricity (71% in 2025) | 64% | 46% | 15% |
| Average generation cost (₹/kWh) | 4.55 | 4.23 | 3.76 |
| New coal needed beyond today's pipeline | ≈380 GW | ≈240 GW | 0 |
| Oil saved by EVs, 2025–2047 | 4.1 bn bbl | 7.9 bn bbl | 12.1 bn bbl |

These are projections that depend on the model's assumptions, not forecasts.

<img width="1280" alt="coal_generation_scenarios" src="figures/coal_generation_scenarios.png" />


*Figure 2. Coal electricity generation under the three scenarios. At today's pace coal generation roughly doubles by 2047; only the high-ambition path makes it decline. My scenario model.*

## Oil → inflation regression (initial results)

When global oil prices rise, how much of the rise shows up in Indian prices, and how quickly? Economists call this share the **pass-through**. If electrification protects the economy, the pass-through should get smaller as more vehicles and households switch from oil to electricity. I have carried out the first round of this study; the results below are initial and may change as I refine the data and method.

**Method.** Monthly data, Jan 2013 – Sep 2026. Each price index is regressed on the current and previous six months' changes in the rupee price of India's crude basket. The controls are past inflation, month effects, RBI repo-rate changes and, in one version, food prices. The **sum of the oil coefficients** is the pass-through: the share of a crude-price change that reaches each price within seven months. A value of 1 means the whole rise is passed on; 0 means none of it is. I ran the same regression for each step between crude oil and the consumer.

| Price | Pass-through | What it means |
|---|---|---|
| Wholesale petroleum products | **0.75** | About three-quarters of a crude price rise is passed on |
| Wholesale prices, all goods | 0.09 | The rise gets spread thin across all wholesale goods |
| Petrol and diesel at the pump (2014–25) | **0.22–0.24** | 0.20–0.27 before 2022; about 0 since 2022 |
| Consumer fuel and light | 0.05 | Cooking gas, kerosene and electricity |
| Core consumer prices (excluding food and fuel) | ≈ 0 | No sign yet of oil costs spreading to other prices |
| Headline consumer inflation (food-controlled) | 0.006 | About 0.05 percentage points per 10% oil rise. Not clearly different from zero, and higher in recent years (see below) |

*Table 4. Initial pass-through estimates: the share of a 1% rise in the rupee price of crude oil that reaches each price within seven months. My regression, January 2013 – September 2026.*

<img width="1440" alt="oil_passthrough_ladder" src="figures/oil_passthrough_ladder.png" />

*Figure 3. Initial pass-through estimates. Dots show my estimates and lines show 95% confidence intervals.*

**What this shows.**
- **Oil reaches wholesale prices almost fully.** About three-quarters of every rise in crude prices shows up in wholesale petroleum prices within seven months.
- **Pump prices take only part of it, and since 2022 none of it.** Crude is only part of what a litre of petrol costs, and taxes are a fixed amount per litre, so even in normal times only about a fifth to a quarter of a crude price rise reached the pump. Pass-through to petrol was 0.20 when prices were revised every fortnight and 0.27 when they were revised daily, but about zero from 2022, when prices were held fixed.
- **Over the whole period, consumer inflation barely moves.** Petrol and diesel are only about 2.3% of the consumer price basket, so a 10% rise in oil adds only about 0.05 percentage points to consumer prices. My headline estimate with food prices controlled for (0.006) matches this check.

Over the whole period, this is much lower than the RBI research estimate quoted in the paper (about 0.20 percentage points per 10% rise), which assumes the shock fully reaches retail fuel prices. It also changes how I read the 2026 crisis: pump prices did not change until mid-May, and about three-quarters of the rise in inflation between February and May came from food prices. The oil shock did not disappear, though. It was absorbed by the state oil companies, by an excise-duty cut and by businesses paying market prices for fuel. In September 2026 wholesale inflation was **11.39%** while consumer inflation was **5.54%**.

**But the effect may be getting bigger.** When I run the same food-controlled regression on 5-year windows, the windows ending in 2025 and 2026 give about 0.015–0.02, and their 95% intervals don't include zero. That is about 0.15–0.2 percentage points per 10% oil rise, close to the RBI's estimate. So my number for the whole period may be hiding a change in the last few years. I don't know the reason yet.

<img width="1440" alt="headline_passthrough_rolling" src="figures/headline_passthrough_rolling.png" />

*Headline pass-through over 5-year windows, food-controlled. The line is my estimate and the shaded band is the 95% interval.*

**Data.** I checked every series against published figures, for example CPI inflation of 5.54% and WPI inflation of 11.39% in September 2026, and RBI's core inflation of 4.2% in August 2026. Sources:
- **Prices:** MoSPI CPI and WPI.
- **Repo rate:** RBI Handbook of Statistics, Table 40.
- **Crude and exchange rate:** FRED (IMF/EIA crude, INR/USD) and PPAC (Indian crude basket).

**Limits.** Before 2026 I used Dated Brent instead of India's crude basket, which matches PPAC's official yearly averages to within about 2.5%. My petrol and diesel price series end in December 2025.

## Next steps (being worked on)
- Oil → inflation: the electric-vehicle test. Adding a Δoil × EV-share term (using VAHAN registrations) to see whether oil's effect on prices is shrinking as EVs spread
- Find out why the headline pass-through looks bigger in recent years, for example by running the EV test on the same 5-year windows
- Further Grid Analysis

## Main sources

Ember (2026) on India's transition, coal costs and transmission. MoSPI *Energy Statistics India 2026*. CREA (2026) on the cost of the Hormuz crisis. RBI Bulletin (Jul 2025) on oil and inflation. PIB (2026) on solar manufacturing. CERC (2025) on grid frequency. MoSPI CPI and WPI data, RBI Handbook of Statistics, FRED and PPAC for the regression. The full reference list is in the white paper.
