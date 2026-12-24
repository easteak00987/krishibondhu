# Features

KrishiBondhu has 18 modules and one AI agent. All of them read from and write to the same field record.

> **Status:** design stage. Nothing on this page is built yet. All names, prices and results in the examples are sample data.

| Stage | Modules |
|---|---|
| [Before cultivation](#before-cultivation) | 1 to 5 |
| [During cultivation](#during-cultivation) | 6 to 11 |
| [During disasters](#during-disasters) | 12 to 15 |
| [After harvest](#after-harvest) | 16 to 18 |
| [Everywhere](#everywhere) | AI agent |

## Before cultivation

Modules 1 to 5 together form the main feature, **GIS-Based Smart Land Intelligence**. It answers one question: what is this land good for, and what could go wrong here?

### 1. Land registration and mapping

The farmer finds the place by GPS, or picks the district, upazila and village. Then they tap each corner of the field on a map and drag a point to fix it. KrishiBondhu works out the area and links the crop to the field.

The border is stored as a polygon in PostGIS, a database extension for maps. Every satellite image, soil map and flood map is later cut to that exact shape.

**Limit:** a GPS point cannot show where a field ends, so the farmer always confirms the border. The border is not proof of ownership.

### 2. Soil profile

The land report shows soil texture, pH, organic carbon, drainage, height, slope and the low side of the field. Nutrients appear only where reliable data exists. Each value has a source, a range and a confidence level.

**Limit:** global soil maps are too coarse for one small plot. They help to compare crops. Exact fertilizer doses need a real soil test, and a test result replaces the estimate.

### 3. Crop choice and rotation

KrishiBondhu first removes crops that cannot work on the land, for example one that ripens after the usual flood date. It scores the rest out of 100 and shows the reason. The method is in [logic.md](logic.md#1-crop-score).

It then suggests the order of the next seasons. It checks crop family and past disease, nutrients used and returned, the planting window, and water need.

**Sample plan:** mustard from November to January, early Boro rice from January to April, then the water season from May to October.

### 4. Climate risk history

The farmer sees ten years of floods, heavy rain, drought, heat and cold for this field, and whether the risk is rising. The low side of the field gets a higher risk than the high side.

**Sample result:** April floods reached this field in 6 of the last 10 years, so choose an early rice and plan to cut before 25 April.

### 5. Budget plan

After choosing a crop, the farmer gets an estimated cost from the field area, the crop's needs and local prices. Every amount can be changed. The plan is saved and later compared with real spending.

**Limit:** it is a planning estimate, not a promise of cost or profit.

## During cultivation

### 6. Crop disease detection

The farmer takes a photo of the plant. A small image model gives the most likely disease and how sure it is. The advice comes from a checked library, and the AI only explains it. Blurred or dark photos are sent back with a tip. Unsure cases go to an agriculture officer.

**Limit:** this is a first check, not a professional diagnosis. The first crop is rice.

### 7. Satellite crop health

Sentinel-2 passes every few days and sees the field in 10-metre squares. KrishiBondhu draws healthy and weak zones, compares them with earlier dates and nearby fields, and asks for a leaf photo where it sees an unusual drop.

The satellite shows **where** to look. The photo helps to show **what** it is.

**Limit:** a low value is not proof of disease. Crop stage, water, soil and clouds also change it.

### 8. Irrigation and fertilizer advice

The farmer gets an irrigation schedule, and the right time and way to apply fertilizer. Both use crop needs, growth stage, soil and the forecast. Each piece of advice gives its reason, for example "rain is likely on Monday, so do not irrigate today".

**Limit:** KrishiBondhu never claims to measure soil moisture without a sensor.

### 9. Weather alerts

The forecast is checked against the place, height, crop and growth stage of each field. It covers heavy rain, waterlogging, storms, drought, heat and cold. Alerts arrive in the app, as a push message and as a Bangla SMS. Each one shows its source and time.

### 10. Farming calendar

After a crop is chosen, KrishiBondhu makes a schedule from land preparation to harvest. Reminders come before each task, dates move with the weather, and finished work is saved.

### 11. Farm diary and money

Seed, fertilizer, water, labour, pesticide, disease notes, harvest and sales are kept for each field and crop. The money dashboard compares planned and real cost, shows where the money went, and gives profit or loss.

## During disasters

### 12. Early disaster warning

The warning says which day the danger may come, how serious it is and what to do first.

**Example:** two fields get the same rain. One is on high land with young plants. The other is low and ready to cut. Only the second farmer is told to cut the south side first.

### 13. Damage report

The farmer chooses the field and crop, takes a few photos from different sides, and says how many days the water stayed. The report is saved without signal and sent later.

### 14. Crop loss estimate

KrishiBondhu combines Sentinel-1 radar, the photos and the farmer's report. It splits the field into healthy, partly damaged and badly damaged zones, then shows a loss range with a confidence level. The method is in [logic.md](logic.md#3-crop-loss).

With the farmer's permission, officers and NGOs can see damage reports on one map.

**Limit:** it supports a decision. It is not an insurance-grade report unless someone checks the field.

### 15. Recovery advice

| Situation | What KrishiBondhu suggests |
|---|---|
| Water still on the field | Where to drain first, and when it is safe to enter |
| Plants alive | Which parts can recover, and what to check in the next days |
| Ripe crop at risk | What to cut first and how to dry it |
| Crop lost early in the season | Replant, with the next planting window |
| Too late to replant | Another crop that still fits the season and the soil |

## After harvest

### 16. Yield estimate

Before harvest, the farmer sees a harvest range and likely harvest dates. The range changes when new images, photos or damage reports arrive. The method is in [logic.md](logic.md#4-expected-harvest).

**Limit:** it is an estimate, not a guarantee.

### 17. Market prices

Farmers compare prices across markets and see the trend. Each price shows its market, date, unit, price type and source. If there is no live price, KrishiBondhu says so and shows the last checked one.

### 18. Marketplace

Farmers, groups and cooperatives sell. Mills, traders, shops, restaurants and food companies buy.

1. **List a crop** with quantity, price, grade, photos and dates.
2. **Post a demand** with what is needed, how much, by when, where and at what price.
3. **Get matched**, with a reason for every rank. The method is in [logic.md](logic.md#5-buyer-matching).
4. **Make an offer**, then accept, reject or send a counter-offer.
5. **Track the order**: quantity, final price, total value, pickup and payment status.

If a mill needs more than one farmer has, KrishiBondhu suggests a nearby farmer who can fill the rest.

**Limit:** the AI suggests a match but never closes a sale. At first, payments are only recorded, and farmer and buyer arrange transport themselves.

## Everywhere

### AI agent, by voice or text

One microphone button works on every screen, in Bangla and English. The agent answers from the farmer's own field record, does tasks, and asks before it saves anything. See [voice-agent.md](voice-agent.md).

---

[Back to README](../README.md)
