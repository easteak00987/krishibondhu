<img src="assets/banner.jpg" alt="KrishiBondhu banner: one digital record for every field, from the first map to the final sale. Two prototype phone screens over a rice field." width="100%">

<div align="center">

# KrishiBondhu (কৃষিবন্ধু)

**AI and GIS land intelligence that follows a farmer from choosing a crop to finding a buyer, with a voice agent in Bangla and English**

![Status: design stage](https://img.shields.io/badge/status-design%20stage-F0C878)
![Event: Inceptrix 3.0](https://img.shields.io/badge/event-Inceptrix%203.0-1F5A3F)
![Global goals: SDG 2 and SDG 13](https://img.shields.io/badge/global%20goals-SDG%202%20and%2013-3D6B7D)
![Languages: Bangla and English](https://img.shields.io/badge/languages-Bangla%20and%20English-1F5A3F)
![License: MIT](https://img.shields.io/badge/license-MIT-6B6B6B)

[Proposal (PDF)](docs/proposal.pdf) &nbsp;|&nbsp; [Features](docs/features.md) &nbsp;|&nbsp; [Architecture](docs/architecture.md) &nbsp;|&nbsp; [Logic](docs/logic.md) &nbsp;|&nbsp; [Data and AI](docs/data-and-ai.md) &nbsp;|&nbsp; [Roadmap](docs/roadmap.md)

</div>

**This is a design-stage project by Team FOUR04.** You will find documents, diagrams, screens and plans here, but no app yet. We will write the core code during the 24-hour final on 19 and 20 February 2027, as the event rules ask.

## In one minute

**The problem.** Farmers in Bangladesh choose crops without knowing the soil, learn about floods too late, and sell without knowing who needs their harvest. Good tools exist for single steps, but each one starts again with no memory of the field.

**What KrishiBondhu does.** The farmer draws a field once on a map, and that field gets its own digital record. Soil data, satellite images, AI and a two-sided marketplace all work from this record, and a voice agent explains it in Bangla or English.

**What is new.** One record links every stage of the season. When a flood damages a field, KrishiBondhu updates the harvest estimate and ranks the buyers again.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 220, "nodeSpacing": 26, "rankSpacing": 46}}}%%
flowchart TB
    A["<b>Plan</b><br/>land report, crop choice,<br/>climate risk, budget"]
    B["<b>Grow</b><br/>disease check, crop health,<br/>calendar, diary"]
    C["<b>Protect</b><br/>warning, damage report,<br/>loss, recovery"]
    D["<b>Sell</b><br/>harvest range, prices,<br/>buyers, orders"]
    R[("<b>One field record</b><br/>with a voice agent on every screen")]
    A <--> R
    B <--> R
    C <--> R
    D <--> R
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    class A,B,D green
    class C blue
    class R gold
```

## The problem

| Fact | Figure |
|---|---:|
| Rice lost to severe floods worldwide each year, 1980 to 2015 [[1]](CREDITS.md#references) | 18 million tons |
| Area hit by the 2026 haor flood, estimated by the Centre for Policy Dialogue [[2]](CREDITS.md#references) | 122,016 ha |
| The same area, estimated by the Department of Agricultural Extension [[2]](CREDITS.md#references) | 49,073 ha |
| Share of the shop price of medium rice that reaches the farmer [[3]](CREDITS.md#references) | 50.8% |
| People in Bangladesh who work in or around farming [[4]](CREDITS.md#references) | 30.8 million |

The two flood estimates are about 2.5 times apart. When official numbers differ this much, a single farmer has little chance to show what was lost.

**A farmer can lose the season at four points:**

1. **Before planting.** Two fields in the same village can differ in soil, height and drainage. Many farmers repeat last year's crop or copy a neighbour.
2. **While growing.** Disease and weak patches are easy to miss from the edge of a field.
3. **In a flood.** There is no trusted figure for the loss, so help is slow and the next step is unclear.
4. **After harvest.** Farmers meet buyers late, and buyers cannot see how much rice is coming.

## One flood changes the whole plan

This is the heart of KrishiBondhu. Follow one 2-acre rice field. Before the flood, the farmer expects 5,000 kg.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420, "nodeSpacing": 30, "rankSpacing": 38}}}%%
flowchart TB
    F["<b>Flood</b><br/>1.2 of 2 acres hit"]
    F --> S1["<b>Sentinel-1 radar</b><br/>where the water is"]
    F --> S2["<b>Field photos</b><br/>how the plants look"]
    F --> S3["<b>Farmer's report</b><br/>days under water"]
    S1 --> L
    S2 --> L
    S3 --> L
    subgraph R["<b>One field record</b>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;"]
        direction TB
        P["<b>Harvest plan: 5,000 kg</b><br/>saved before the flood"]
        L["<b>Loss: 36.5%</b><br/>shown as 32 to 42%, medium confidence"]
        H["<b>New harvest: 2,900 to 3,400 kg</b><br/>middle estimate 3,175 kg"]
        B["<b>Buyers ranked again</b><br/>Rice mill A needs 3,000 kg, match 94 of 100"]
        P --> H
        L --> H
        H --> B
    end
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    classDef sand fill:#ECE5D6,stroke:#B9AD92,color:#1B2A20
    class P,H,B green
    class L gold
    class F blue
    class S1,S2,S3 sand
    style R fill:transparent,stroke:#C8912E,stroke-width:2px
```

Without a shared record, the farmer fills in a damage form in one place, guesses the new harvest, and looks for a different buyer alone. Here, the loss updates the harvest and the harvest updates the buyers.

<sub>Sample data. The full calculation is in <a href="docs/logic.md">docs/logic.md</a>.</sub>

<details>
<summary><b>What already exists, and what we add</b></summary>

<br>

| Tool or project | What it does well | What KrishiBondhu adds |
|---|---|---|
| Khamari, by BARC [[10]](CREDITS.md#references) | Suitable crops and fertilizer advice by land | The plan stays with one field and is compared with real cost and yield |
| Dr. Chashi [[11]](CREDITS.md#references) | Disease detection and weather advice | Photo results are read together with satellite health for the same field |
| iFarmer [[12]](CREDITS.md#references) | Farm finance, supply chain and satellite monitoring | Farmers and buyers find each other and agree on a price directly |
| KissanAI [[7]](CREDITS.md#references) and KrishokBondhu [[8]](CREDITS.md#references) | Voice advice in local languages | Voice that knows the field and completes tasks |
| Government damage surveys [[2]](CREDITS.md#references) | Counting by local officers | Radar, photos and reports for each field, ready for an officer to check |

Based on public descriptions of these tools, checked on 24 December 2026. They may offer more than we could see.

</details>

## Main feature: GIS-Based Smart Land Intelligence

GIS means working with data on a map. This feature answers one question: **what is this land good for, and what could go wrong here?**

<table>
<tr>
<td width="25%"><img src="assets/screens/02-mark-field.webp" alt="Mark your field: a 2.0 acre field drawn on a map with four corner points"></td>
<td width="25%"><img src="assets/screens/03-land-report.webp" alt="Land report: clay loam soil, pH 5.8, slow drainage and height, each with confidence dots"></td>
<td width="25%"><img src="assets/screens/04-best-crops-and-rotation.webp" alt="Best crops: early Boro rice scores 88, long Boro rice 64, maize 47, with a crop rotation below"></td>
<td width="25%"><img src="assets/screens/05-climate-risk.webp" alt="Climate risk: April floods in 6 of the last 10 years, with a month by month chart"></td>
</tr>
<tr>
<td align="center"><sub>Draw the field once</sub></td>
<td align="center"><sub>Land report with confidence</sub></td>
<td align="center"><sub>Crops ranked, then rotated</sub></td>
<td align="center"><sub>Ten years of risk</sub></td>
</tr>
</table>

- **Map.** The farmer taps each corner of the field. Every satellite, soil and flood map is then cut to that exact shape.
- **Land report.** Soil, drainage, height and the low side of the field. Each value shows its source, range and confidence.
- **Crop choice.** Crops that cannot work are removed. The rest get a score out of 100, with the reason.
- **Rotation.** The field remembers what grew before, and KrishiBondhu suggests the order of the next seasons.
- **Climate risk.** Ten years of floods, heavy rain, drought, heat and cold for this field.
- **Budget.** An estimated cost before spending, later compared with real cost. The sample plan is Tk 52,000 for 2 acres.

**Example: why early Boro rice scores 88 of 100**

| Soil | Flood risk | Season | Water | Cost and price | Total |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 26 of 30 | 20 of 25 | 20 of 20 | 14 of 15 | 8 of 10 | **88 of 100** |

**An honest limit.** Global soil maps are too coarse for one small plot. We use them to compare crops, and ask for a real soil test before giving exact fertilizer doses.

## AI voice agent

<img src="assets/screens/06-voice-agent.webp" alt="Voice agent screen: the farmer asks in Bangla, and the agent asks for a yes before it saves a Tk 500 fertilizer cost" width="250" align="right">

Many farmers do not like to read or type. In KrishiBondhu they press one microphone button on any screen and talk in Bangla or English.

The agent can:

- answer farming questions from checked knowledge
- use the farmer's own field data
- understand which screen is open
- fill in forms, record spending and make listings
- turn numbers such as soil pH into simple steps

| The farmer says | Meaning |
|---|---|
| আমার জমিতে কোন ফসল ভালো হবে? | Which crop suits my land? |
| এখন আমার কী করা উচিত? | What should I do now? |
| বন্যার পরে এখন কী করব? | What do I do after the flood? |
| আমার ধান বিক্রি করতে চাই। | I want to sell my rice. |

**It asks before it changes anything**, and it never makes up a price, a loss figure or a pesticide dose.

<br clear="right">

**One request, step by step.** The farmer says "আজ সারে ৫০০ টাকা খরচ হয়েছে, লিখে রাখো।" (I spent 500 taka on fertilizer today. Note it down.)

```mermaid
sequenceDiagram
    actor F as Farmer
    participant S as Speech to text
    participant A as AI agent
    participant T as Expense tool
    participant R as Field record
    participant V as Text to speech
    F->>S: আজ সারে ৫০০ টাকা খরচ হয়েছে, লিখে রাখো।
    S-->>F: Show the text, so the farmer can correct it
    S->>A: Text, current screen, selected field
    A->>T: Prepare expense: fertilizer, Tk 500, North field, today
    T-->>A: Draft entry, not saved
    A-->>F: এটা কি ঠিক আছে? (Is this correct?)
    F->>A: হ্যাঁ (Yes)
    A->>T: Confirmed
    T->>R: Save the expense
    R-->>A: Saved
    A->>V: Short reply in Bangla
    V-->>F: Spoken and shown on screen
```

How it handles mistakes, and all safety rules: [docs/voice-agent.md](docs/voice-agent.md)

## All features

There are 18 modules and one AI agent. Each is explained in [docs/features.md](docs/features.md).

| Stage | Module | What the farmer gets |
|---|---|---|
| **Before** | 1. Land registration and mapping | A field border and its area |
| | 2. Soil profile | Soil, drainage and height with confidence |
| | 3. Crop choice and rotation | Crops ranked with reasons, and the next seasons in order |
| | 4. Climate risk history | Ten years of risk for this field |
| | 5. Budget plan | Expected cost before spending |
| **During** | 6. Crop disease detection | A likely disease from a photo, and checked advice |
| | 7. Satellite crop health | Weak patches inside the field |
| | 8. Irrigation and fertilizer advice | What to apply and when, with the reason |
| | 9. Weather alerts | A warning that fits the field, crop and stage |
| | 10. Farming calendar | Tasks and reminders that move with the weather |
| | 11. Farm diary and money | Costs, sales, and profit or loss |
| **Disasters** | 12. Early disaster warning | Which day, how serious, and what to do first |
| | 13. Damage report | A short report with photos that works without signal |
| | 14. Crop loss estimate | A loss range with proof and confidence |
| | 15. Recovery advice | What to save, replant or switch |
| **After harvest** | 16. Yield estimate | A harvest range and likely dates |
| | 17. Market prices | Prices by market, with date and source |
| | 18. Marketplace | Listings, demands, matches, offers and orders |
| **Everywhere** | AI agent | Voice and text help in Bangla and English |

## App screens

**Prototype designs. All names, prices and results are sample data.**

<table>
<tr>
<td width="20%"><img src="assets/screens/01-home.webp" alt="Home screen with field summary, weather and today's tasks"></td>
<td width="20%"><img src="assets/screens/02-mark-field.webp" alt="Map screen for drawing the field border"></td>
<td width="20%"><img src="assets/screens/03-land-report.webp" alt="Land report with soil and height values"></td>
<td width="20%"><img src="assets/screens/04-best-crops-and-rotation.webp" alt="Ranked crops and a yearly rotation"></td>
<td width="20%"><img src="assets/screens/05-climate-risk.webp" alt="Ten years of flood risk for one field"></td>
</tr>
<tr>
<td align="center"><sub>1. Home</sub></td>
<td align="center"><sub>2. Mark the field</sub></td>
<td align="center"><sub>3. Land report</sub></td>
<td align="center"><sub>4. Crops and rotation</sub></td>
<td align="center"><sub>5. Climate risk</sub></td>
</tr>
<tr>
<td><img src="assets/screens/06-voice-agent.webp" alt="Voice agent chat in Bangla with a confirmation card"></td>
<td><img src="assets/screens/07-disease-check.webp" alt="Disease check showing rice blast at 87 percent with next steps"></td>
<td><img src="assets/screens/08-satellite-crop-health.webp" alt="Satellite crop health map with one weak patch"></td>
<td><img src="assets/screens/09-flood-warning.webp" alt="Flood warning for one field with a Bangla SMS"></td>
<td><img src="assets/screens/10-damage-report.webp" alt="Damage report with photos and days under water"></td>
</tr>
<tr>
<td align="center"><sub>6. Voice agent</sub></td>
<td align="center"><sub>7. Disease check</sub></td>
<td align="center"><sub>8. Crop health</sub></td>
<td align="center"><sub>9. Flood warning</sub></td>
<td align="center"><sub>10. Damage report</sub></td>
</tr>
<tr>
<td><img src="assets/screens/11-crop-loss.webp" alt="Crop loss of 32 to 42 percent in three zones"></td>
<td><img src="assets/screens/12-harvest-and-prices.webp" alt="New harvest range of 2,900 to 3,400 kg and paddy prices"></td>
<td><img src="assets/screens/13-buyer-matches.webp" alt="Ranked buyers with Rice mill A as the best match at 94 percent"></td>
<td><img src="assets/screens/14-offer-and-order.webp" alt="Offer chat with an agreed price of Tk 37 a kg"></td>
<td><img src="assets/screens/15-money-dashboard.webp" alt="Money dashboard with a profit of Tk 64,800"></td>
</tr>
<tr>
<td align="center"><sub>11. Crop loss</sub></td>
<td align="center"><sub>12. Harvest and prices</sub></td>
<td align="center"><sub>13. Buyer matches</sub></td>
<td align="center"><sub>14. Offer and order</sub></td>
<td align="center"><sub>15. Money dashboard</sub></td>
</tr>
</table>

## Architecture

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 460, "nodeSpacing": 24, "rankSpacing": 32}}}%%
flowchart TB
    A["<b>People</b><br/>farmer app, buyer website, officer and NGO map, SMS and push"]
    V["<b>Voice agent</b><br/>speech to text, AI agent, text to speech"]
    B["<b>Backend: FastAPI</b><br/>accounts, fields, listings, offers, orders, alerts"]
    E1["<b>Land and crop</b><br/>rules and scores"]
    E2["<b>Crop health</b><br/>photo AI, NDVI"]
    E3["<b>Loss and yield</b><br/>flood, stage, photos"]
    E4["<b>Matching</b><br/>six factors"]
    R[("<b>Field record</b><br/>PostgreSQL with PostGIS")]
    D["<b>Outside data</b><br/>Sentinel-1 and 2, soil, height, weather, prices"]
    A -->|"voice"| V
    A -->|"touch"| B
    V --> B
    B --> E1 & E2 & E3 & E4
    E1 & E2 & E3 & E4 <--> R
    D --> R
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    classDef sand fill:#ECE5D6,stroke:#B9AD92,color:#1B2A20
    class A,D sand
    class V blue
    class B,E1,E2,E3,E4 green
    class R gold
```

The voice agent calls the same functions as the buttons, so both follow the same rules. Every engine writes its result back to the field record with **the date, the source and the confidence**. We use simple rules where rules are enough and AI where it helps.

| Part | Planned tools | Why we chose it |
|---|---|---|
| App and website | React, Next.js, installable web app | One codebase for phone and computer, with offline forms |
| Maps | Leaflet, OpenStreetMap, GeoJSON | Free and open, with drawing tools |
| Backend | Python, FastAPI, task queue | Same language as the AI and map processing |
| Database | PostgreSQL with PostGIS | Can measure how much of a field a flood covers |
| Image AI | PyTorch with MobileNet or EfficientNet | Small and fast enough for low-cost servers |
| Voice | Whisper or similar, a language model with tool calling, text to speech | Parts can be swapped if another service hears Bangla better |
| Satellite | Sentinel-1 radar, Sentinel-2 images | Free, and radar works through clouds |
| Alerts | Firebase Cloud Messaging, SMS gateway | SMS reaches phones without internet |

More detail: [flood flow and database design](docs/architecture.md), [planned API](docs/api-design.md)

## The logic

Each result comes from a formula that anyone can check. These are the five main ones, with the sample field.

**1. Crop score.** Which crop suits this land? Each letter is a value from 0 to 1 for soil, flood risk, season, water, and cost and price.

```math
\text{Score} = 30\,s + 25\,f + 20\,n + 15\,w + 10\,c \qquad 26 + 20 + 20 + 14 + 8 = 88
```

**2. Crop health.** Which part of the field needs a visit? A higher value means greener and denser plants.

```math
\text{NDVI} = \frac{\text{near infrared} - \text{red}}{\text{near infrared} + \text{red}}
```

**3. Crop loss.** Flooded land is not the same as lost crop, so each zone counts by its area and its damage.

```math
\text{Loss} = \sum \frac{\text{zone area}}{\text{field area}} \times \text{damage} \qquad 0 + 14 + 22.5 = 36.5\ \text{percent}
```

**4. Expected harvest.** How much is left to sell?

```math
\text{Harvest} = \text{area} \times \text{usual yield} \times \text{crop health} \times (1 - \text{loss}) \qquad 5000 \times 0.635 = 3175\ \text{kg}
```

**5. Buyer matching.** The crop must match first. Then quantity, price, distance, date and grade give up to 100 points.

```math
\text{Match} = 30 + 22 + 18 + 15 + 9 = 94
```

Every step, confidence rule and limit: [docs/logic.md](docs/logic.md)

## Data and AI

We start with open data: **Sentinel-1** radar for floods, **Sentinel-2** images for crop health, **SoilGrids** for soil, **Copernicus DEM** for height and **OpenStreetMap** for places. Then we add our own data from Bangladeshi fields, with the farmer's permission.

| Open data for training | Amount |
|---|---:|
| Rice leaf photos in five open sets, before we remove duplicates | 23,132 |
| Of those, photos from the four sets made in Bangladesh | 6,907 |
| Radar image tiles from 11 floods | 4,831 |
| District rice records, 64 districts and 9 years | 1,728 |

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 200, "nodeSpacing": 24, "rankSpacing": 30}}}%%
flowchart LR
    A["<b>Collect</b><br/>open and field data"] --> B["<b>Clean</b><br/>fix and remove"]
    B --> C["<b>Label</b><br/>expert check"]
    C --> D["<b>Train</b><br/>from a ready model"]
    D --> E["<b>Test</b><br/>on new places"]
    E --> F["<b>Improve</b><br/>learn from mistakes"]
    F --> A
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    class A,B,C,D green
    class E blue
    class F gold
```

A new version replaces the old one only if it does better on the same fixed test. Datasets, links and all eight training steps: [docs/data-and-ai.md](docs/data-and-ai.md)

## Designed, planned and sample

This is where each part stands today.

| Part | Designed | Screen made | Data source chosen | Code written | Model trained |
|---|:---:|:---:|:---:|:---:|:---:|
| Land map, soil and climate risk | Yes | Yes | Yes | Not yet | Not needed |
| Crop choice and rotation | Yes | Yes | Rules to be agreed | Not yet | Not needed at first |
| Budget, diary and money | Yes | Yes | Farmer's own entries | Not yet | Not needed |
| Calendar, irrigation and fertilizer advice | Yes | Part, on the home screen | Rules to be agreed | Not yet | Not needed |
| Crop disease detection | Yes | Yes | Yes | Not yet | Not yet |
| Satellite crop health | Yes | Yes | Yes | Not yet | Not needed |
| Weather alerts and disaster warning | Yes | Yes | Type chosen, service open | Not yet | Not needed |
| Damage report and crop loss | Yes | Yes | Yes | Not yet | Not yet |
| Recovery advice | Yes | Part, on the loss screen | Rules to be agreed | Not yet | Not needed |
| Yield estimate | Yes | Yes | Yes | Not yet | Not yet |
| Market prices | Yes | Yes | Public records, checked by hand at first | Not yet | Not needed |
| Marketplace and matching | Yes | Yes | User listings and demands | Not yet | Not needed at first |
| AI voice agent | Yes | Yes | Yes | Not yet | Not yet |

**Sample data:** the farmer, field, buyers, prices, scores and results in the screens and worked examples are made up to explain the idea.

## How we will measure success

**These are targets, not results.** We have not trained a model or run a pilot.

| Part | Test | Target for the pilot |
|---|---|---|
| Disease model | F1 score on held-out images, then on new field photos | 90% on held-out images; field result reported separately |
| Flood overlap | Compare with published flood maps and officer checks | Report the difference for every field |
| Loss range | Checked fields where the real loss is inside our range | At least 80% |
| Yield range | Harvests inside our range | At least 80% |
| Voice agent | Correct task after confirmation, by accent and noise level | 90% of test commands |
| Matching | Buyer picked from the top three matches | Better than sorting by price |

<details>
<summary><b>What we will measure for farmers</b></summary>

<br>

| Goal | What we measure | Compare with |
|---|---|---|
| Better planning | Farmers who change or confirm a crop after the land report | Their usual choice |
| Trusted loss figures | Gap between our loss range and a field visit | Officer's result |
| Faster help | Days from flood to finished damage report | Usual local process |
| Fairer price | Price per kg received through a match | Local market on the same day |
| Easy to use | Tasks completed by voice without help | Same tasks by touch |

KrishiBondhu supports **SDG 2** (higher income for small farmers and farming that can stand up to disasters) and **SDG 13** (better preparation for climate hazards).

</details>

## Roadmap

| Step | Goal |
|---|---|
| **Now:** proposal, 24 December 2026 | Idea, screens, design and plan are ready |
| **Before the final:** preparation only | Talk with farmers and buyers, collect open data for one area in Sunamganj, agree on rules and damage values |
| **The final:** 19 and 20 February 2027 | One working path in 24 hours |
| **Phase 1:** complete the app | All 18 modules work with one field record |
| **Phase 2:** small pilot | One crop in one haor area, with one officer team and a few mills |
| **Phase 3:** grow | More crops, districts and languages |
| **Phase 4:** beyond Bangladesh | Flood-prone farming areas in India and the region |

**The 24-hour plan.** We build one working path: map a field, flood it, estimate the loss, update the harvest and match a buyer, with voice on top.

```mermaid
%%{init: {"themeVariables": {"taskBkgColor": "#1F5A3F", "taskBorderColor": "#1F5A3F", "taskTextColor": "#FFFFFF", "taskTextLightColor": "#FFFFFF"}, "gantt": {"barHeight": 30, "fontSize": 14, "sectionFontSize": 14, "leftPadding": 90}}}%%
gantt
    title The 24-hour final, in hours from the start
    todayMarker off
    dateFormat HH:mm
    axisFormat %H:%M
    tickInterval 3hour
    section Map
        Field map, land report         :a, 00:00, 4h
    section Flood
        Alert, damage report           :b, after a, 5h
    section Loss
        Overlap, loss, new harvest     :c, after b, 6h
    section Sell
        Matching, offers, voice        :d, after c, 5h
    section Finish
        Test, rehearse                 :e, after d, 4h
```

| Hours | What we build | Lead |
|---|---|---|
| 0 to 4 | Database, login, field map and land report | Easteak, Rifa |
| 4 to 9 | Weather alert, damage report form and photo upload | Naima, Rifa |
| 9 to 15 | Flood overlap, loss range and harvest update | Mirazum, Rifa |
| 15 to 20 | Buyer matching, offers, and voice agent for three tasks | Easteak, Mirazum, Naima |
| 20 to 24 | Testing, fixes, sample data labels and rehearsal | Whole team |

What finishes each phase: [docs/roadmap.md](docs/roadmap.md)

## Limits and responsible AI

**What it cannot do**

- A satellite sees a 2-acre field as about 81 squares. That shows patches, not single plants. Very small plots depend more on photos.
- A weak patch is not proof of disease, and the photo check is not a professional diagnosis.
- The loss range is not an insurance-grade report unless someone checks the field.
- Bangla speech recognition still makes mistakes. One study measured about one wrong word in three with a small model [[6]](CREDITS.md#references). So the agent shows the text and confirms every change.

**How we use AI with care**

- **People decide.** The AI suggests and explains. Farmers, buyers and officers choose.
- **The farmer owns the data.** Sharing it, or using it for training, needs the farmer's permission.
- **No false certainty.** Results show a range, a confidence level and the evidence.
- **Free for farmers.** Voice, SMS and officer support help people who cannot read or have no smartphone.

All risks and our answers: [docs/risks-and-ethics.md](docs/risks-and-ethics.md)

## Team FOUR04

We are four computer science students from Ahsanullah University of Science and Technology in Dhaka, Bangladesh.

| Member | Owns | Modules |
|---|---|---|
| **Easteak Ahmed**, team lead | Backend, database and marketplace | Land registration, budget plan, market prices, marketplace |
| **Rifa Rafia Tarin** | Maps, satellite and weather | Soil profile, climate risk history, satellite crop health, weather alerts, early disaster warning |
| **Mirazum Munira Mahi** | AI and estimates | Crop choice and rotation, disease detection, crop loss estimate, yield estimate, the agent's understanding |
| **Naima Sultana** | App, voice screens and farmer support | Irrigation and fertilizer advice, farming calendar, farm diary and money, damage report, recovery advice, the agent's conversation |

Each member also reviews one other member's part. How we work together: [CONTRIBUTING.md](CONTRIBUTING.md)

## References and credits

All 22 references, the datasets, the tools and every photo credit are in [CREDITS.md](CREDITS.md). Found a leaked key or personal data? Follow [SECURITY.md](SECURITY.md).

**Name.** KrishiBondhu means "friend of farming". Our project is independent. It is not connected to the Krishok Bondhu 3331 phone service in Bangladesh, the Krishak Bandhu scheme in West Bengal, or the KrishokBondhu research project.

**Use of AI.** AI tools helped with research, drafting, the prototype screens and preparing this repository. The team chose the idea and the features, then reviewed and edited the content.

**License.** Our own text and future code are under the [MIT License](LICENSE). It does not cover the photos inside the banner, the screens and the proposal. They keep their own licences, listed in [CREDITS.md](CREDITS.md#pictures).
