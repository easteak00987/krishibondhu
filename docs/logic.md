# The logic

This page shows each calculation in KrishiBondhu, with its worked example.

> **All numbers here are sample data** for one 2-acre rice field. The formulas are our design. The weights and damage values will be reviewed with an agriculture officer before use.

1. [Crop score](#1-crop-score)
2. [Crop health (NDVI)](#2-crop-health-ndvi)
3. [Crop loss](#3-crop-loss)
4. [Expected harvest](#4-expected-harvest)
5. [Buyer matching](#5-buyer-matching)
6. [Budget and profit](#6-budget-and-profit)

## 1. Crop score

**Question:** which crop suits this land in this season?

**Inputs:** the land report, climate risk history, planting window, water available, cost and price.

Crops that cannot work on the land are removed first, for example one that ripens after the usual flood date. Crop length is checked here. Past crops are checked in the rotation plan. Each crop that is left gets a score:

```math
\text{Score} = 30\,s + 25\,f + 20\,n + 15\,w + 10\,c
```

Here *s* is soil, *f* is flood risk, *n* is season, *w* is water, and *c* is cost and price. Each one is between 0 and 1, and 1 is best. For flood risk, 1 means the safest.

**Example: early Boro rice**

| Part | Reason | Value | Weight | Points |
|---|---|---:|---:|---:|
| Soil | Clay loam holds water | 0.87 | 30 | 26 |
| Flood risk | Ready before most floods | 0.80 | 25 | 20 |
| Season | Right planting window | 1.00 | 20 | 20 |
| Water | Enough for irrigation | 0.93 | 15 | 14 |
| Cost and price | | 0.80 | 10 | 8 |
| **Total** | | | **100** | **88** |

26 + 20 + 20 + 14 + 8 = **88 of 100**. The values for soil and water are rounded.

**Confidence:** each value in the land report has its own source, range and confidence level. A real soil test replaces the map estimate.

**Limit:** the weights are a starting point and will be tuned with an agriculture officer. The farmer sees more than one crop and makes the choice.

## 2. Crop health (NDVI)

**Question:** which part of the field needs a visit?

**Inputs:** the near infrared and red light in a Sentinel-2 image, cut to the field border.

```math
\text{NDVI} = \frac{\text{near infrared} - \text{red}}{\text{near infrared} + \text{red}}
```

Healthy leaves reflect more near infrared light, so a higher value means greener and denser plants.

**Example:** the [satellite screen](../assets/screens/08-satellite-crop-health.webp) shows a value of **0.71**. Turning the formula around shows what this means:

```math
\frac{\text{near infrared}}{\text{red}} = \frac{1 + 0.71}{1 - 0.71} \approx 5.9
```

So these leaves reflect about 5.9 times as much near infrared light as red light.

**How much can the satellite see?** A 2-acre field is about 8,094 m². One Sentinel-2 square is 10 m × 10 m, or 100 m². That gives 8,094 ÷ 100 ≈ **81 squares**. This is enough to see patches, but not single plants.

**Confidence:** KrishiBondhu compares the value with earlier dates and with nearby fields. An unusual drop leads to a request for a leaf photo. Very small fields get low confidence.

**Limit:** a low value is not proof of disease. Crop stage, water, soil and clouds also change it.

## 3. Crop loss

**Question:** how much of the crop did the flood take?

**Inputs:** the field border, Sentinel-1 radar, photos, days under water, crop and growth stage.

Flooded land is not the same as lost crop. The damage depends on water depth, days under water, rice variety and growth stage. KrishiBondhu splits the field into three zones and adds up the loss of each one:

```math
\text{Loss share} = \sum_{\text{zones}} \frac{\text{area of zone}}{\text{field area}} \times \text{damage of zone}
```

**Example**

| Zone | Area | Share of field | Damage | Part of loss |
|---|---:|---:|---:|---:|
| Healthy | 0.8 acre | 40% | 0% | 0% |
| Partly damaged | 0.7 acre | 35% | 40% | 14% |
| Badly damaged | 0.5 acre | 25% | 90% | 22.5% |
| **Field** | **2.0 acres** | **100%** | | **36.5%** |

0% + 14% + 22.5% = **36.5%**. The damaged area is 0.7 + 0.5 = 1.2 acres. The farmer sees a range of **32 to 42%**, not a single exact number.

**Confidence**

| Level | When |
|---|---|
| High | Radar, photos and the farmer's report agree |
| Medium | Two of the three agree, or an image is a few days old |
| Low | Little evidence, so KrishiBondhu asks for a field visit |

If the sources disagree, the range gets wider, the confidence goes down and an officer is asked to check.

**Limit:** damage values will come from published flood studies for each growth stage, and an officer can correct them. The exact rule for the width of the range is still to be agreed. The result is not an insurance-grade report unless someone checks the field.

## 4. Expected harvest

**Question:** how much will the farmer have to sell?

**Inputs:** field area, usual yield, crop health and the loss share from step 3.

```math
\text{Expected harvest} = \text{area} \times \text{usual yield} \times \text{crop health} \times (1 - \text{loss share})
```

**Example:** before the flood, the first three parts together gave 5,000 kg.

| Loss used | Calculation | Harvest |
|---|---|---:|
| Middle, 36.5% | 5,000 × (1 − 0.365) | **3,175 kg** |
| High end, 42% | 5,000 × (1 − 0.42) | **2,900 kg** |
| Low end, 32% | 5,000 × (1 − 0.32) | **3,400 kg** |

The farmer sees **2,900 to 3,400 kg**.

**Confidence:** medium in this example, the same as the loss estimate. The range updates when new images, photos or damage reports arrive.

**Limit:** it is an estimate, not a guarantee.

## 5. Buyer matching

**Question:** which buyer fits this harvest best?

**Inputs:** the farmer's listing and the buyers' demands.

There are six factors. The first is the crop, and it must match. The other five give points:

```math
\text{Match} = \text{quantity}_{30} + \text{price}_{25} + \text{distance}_{20} + \text{date}_{15} + \text{grade}_{10}
```

The small number is the most points each factor can give.

**Example: Rice mill A**

| Factor | Most points | Rice mill A |
|---|---:|---:|
| Quantity needed and available | 30 | 30 |
| Price and buyer budget | 25 | 22 |
| Distance | 20 | 18 |
| Harvest and pickup date | 15 | 15 |
| Grade | 10 | 9 |
| **Total** | **100** | **94** |

30 + 22 + 18 + 15 + 9 = **94 of 100**.

**Neighbours can sell together.** If a mill needs 5,000 kg and one farmer has 3,000 kg, the gap is 2,000 kg. KrishiBondhu suggests a nearby farmer who can fill it.

**Confidence:** a match has a score and a reason, not a confidence level. It uses the harvest range, so it changes when the harvest estimate changes.

**Limit:** the best match is not always the highest price. The AI never closes a sale. People decide.

## 6. Budget and profit

**Question:** did this crop make money?

```math
\text{Profit} = \text{quantity sold} \times \text{price} - \text{real spending}
```

| Cost | Planned | Real |
|---|---:|---:|
| Seed | Tk 5,000 | Tk 4,800 |
| Fertilizer | Tk 13,000 | Tk 11,400 |
| Water | Tk 11,000 | Tk 9,600 |
| Labour | Tk 19,000 | Tk 16,900 |
| Pesticide and other | Tk 4,000 | Tk 3,500 |
| **Total** | **Tk 52,000** | **Tk 46,200** |

- Spending is 52,000 − 46,200 = **Tk 5,800** below the plan.
- The sale is 3,000 kg × Tk 37 = **Tk 111,000**.
- The profit is 111,000 − 46,200 = **Tk 64,800**.

The real costs are from the [money dashboard screen](../assets/screens/15-money-dashboard.webp).

**Limit:** the result is only as complete as the diary. A cost that is not written down is not counted.

---

[Back to README](../README.md)
