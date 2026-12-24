# Roadmap

All 18 modules and the voice agent are the full product. In the 24-hour final we build the one path that proves the idea.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 220, "nodeSpacing": 24, "rankSpacing": 30}}}%%
flowchart LR
    A["<b>Map a field</b><br/>GIS and land report"] --> B["<b>Flood hits</b><br/>warning and report"]
    B --> C["<b>Loss range</b><br/>radar and photos"]
    C --> D["<b>New harvest</b><br/>2,900 to 3,400 kg"]
    D --> E["<b>Buyer match</b><br/>offer and order"]
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    class A,D green
    class B blue
    class C,E gold
```

## Before the final: preparation only

The event rules ask that all core application code is written during the event. Until then we prepare only open data, designs and documents.

- Talk with farmers, buyers and an agriculture officer, and test the screens on paper
- Choose one test area in Sunamganj and collect its open data
- Agree on crop rules, damage values and matching points
- Collect Bangla farm phrases to test the voice agent

| Member | Prepares |
|---|---|
| Rifa | Satellite, soil and weather data for the test area |
| Mirazum | Damage values, photo data, voice test phrases |
| Easteak | Database design, matching points, API plan |
| Naima | Screen tests with farmers, Bangla wording |

## During the 24 hours

The final is on 19 and 20 February 2027.

| Hours | What we build | Lead |
|---|---|---|
| 0 to 4 | Database, login, field map and land report | Easteak, Rifa |
| 4 to 9 | Weather alert, damage report form and photo upload | Naima, Rifa |
| 9 to 15 | Flood overlap, loss range and harvest update | Mirazum, Rifa |
| 15 to 20 | Buyer matching, offers, and voice agent for three tasks | Easteak, Mirazum, Naima |
| 20 to 24 | Testing, fixes, sample data labels and rehearsal | Whole team |

## After the event

| Phase | Goal | Done when |
|---|---|---|
| 1. Complete the app | Add crop planning, disease check, calendar, diary and prices | All modules work with one field record |
| 2. Small pilot | One crop in one haor area, with one officer team and a few mills | Loss ranges and prices are checked against real results |
| 3. Grow | More crops and districts, more languages, payments in the app | The pilot targets are met |
| 4. Beyond Bangladesh | Flood-prone farming areas in India and the region | Local partners and rules are in place |

## How it can keep running

- **Free for farmers.** Land report, alerts, voice help and damage reports cost nothing.
- **Buyers pay a small fee**, only when an order is completed.
- **Partner dashboards.** NGOs and cooperatives can pay for area maps and reports, with farmer permission.

---

[Back to README](../README.md)
