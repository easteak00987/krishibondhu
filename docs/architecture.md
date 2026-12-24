# Architecture

> **Status:** planned design. No part of this system is running yet, and details may change during the final.

## Layers

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 420, "nodeSpacing": 24, "rankSpacing": 40}}}%%
flowchart TB
    A1["<b>Farmer app</b><br/>touch, voice, offline"]
    A2["<b>Buyer website</b><br/>demands, offers"]
    A3["<b>Officer, NGO map</b><br/>damage reports"]
    A4["<b>SMS and push</b><br/>alerts, reminders"]
    V["<b>Voice agent</b><br/>speech to text, AI agent, text to speech"]
    B["<b>Backend: FastAPI</b><br/>accounts, fields, listings, offers, orders, alerts, jobs"]
    E1["<b>Land and crop</b><br/>rules and scores"]
    E2["<b>Crop health</b><br/>photo AI, NDVI"]
    E3["<b>Loss and yield</b><br/>flood, stage, photos"]
    E4["<b>Matching</b><br/>six factors"]
    R[("<b>Field record: PostgreSQL with PostGIS</b><br/>one history for each field border")]
    D1["<b>Sentinel-1, 2</b><br/>flood, plant health"]
    D2["<b>Soil, height</b><br/>SoilGrids, DEM"]
    D3["<b>Weather</b><br/>forecast, history"]
    D4["<b>Prices</b><br/>checked records"]
    A1 --> V
    V --> B
    A1 & A2 & A3 & A4 --- B
    B --> E1 & E2 & E3 & E4
    E1 & E2 & E3 & E4 <--> R
    R --- D1 & D2 & D3 & D4
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    classDef sand fill:#ECE5D6,stroke:#B9AD92,color:#1B2A20
    class A1,A2,A3,A4,D1,D2,D3,D4 sand
    class V blue
    class B,E1,E2,E3,E4 green
    class R gold
```

| Layer | What it does |
|---|---|
| **People** | Farmers use an installable web app that also works offline. Buyers use a website. Officers and NGOs see a damage map. SMS reaches phones without internet. |
| **Voice agent** | Turns speech into a task. It calls the same functions as the buttons and confirms every change. |
| **Backend** | One FastAPI service checks who is asking, what they may see, and which engine to run. |
| **Engines** | Four parts that calculate: land and crop, crop health, loss and yield, matching. |
| **Field record** | One history for each field border. Photos are kept in object storage. |
| **Outside data** | Open satellite, soil, height and weather data, plus checked price records. |

We use simple rules where rules are enough and AI where it helps, instead of one model for everything.

## The field record

Every field has one permanent identity on the map. Each stage reads the record and adds to it, so the next stage starts with better information.

Every engine writes its result back with three things: **the date, the source and the confidence**. This lets the app show where a number came from, and keeps estimates apart from measured facts.

## How a flood moves through the system

```mermaid
sequenceDiagram
    actor F as Farmer
    participant A as App
    participant B as Backend
    participant S as Sentinel-1 radar
    participant E as Loss and yield engine
    participant R as Field record
    participant M as Matching engine
    F->>A: Photos and "3 days under water"
    Note over A: Saved on the phone if there is no signal
    A->>B: Send the damage report
    B->>R: Save the report and photos
    B->>S: Find a radar image for these dates
    S-->>B: Flood area
    B->>R: Cut the flood area to the field border
    B->>E: Estimate loss from radar, photos and report
    E->>R: Read border, crop and growth stage
    E->>R: Save loss 32 to 42%, medium confidence
    E->>R: Save new harvest 2,900 to 3,400 kg
    B->>M: The harvest has changed
    M->>R: Read the harvest, place and grade
    M-->>B: Buyers ranked again, with reasons
    B-->>A: Loss, recovery steps, harvest and buyers
    A-->>F: Shown on screen and read aloud
```

The numbers are sample data. The calculation is in [logic.md](logic.md).

## Main records

**Planned design, may change during the final.** Field names show the idea and are not a final database design.

```mermaid
erDiagram
    FARMER ||--o{ FIELD : registers
    FARMER ||--o{ AGENT_ACTION : asks
    FIELD ||--o{ SOIL_REPORT : has
    FIELD ||--o{ CROP_PLAN : grows
    FIELD ||--o{ OBSERVATION : "is watched by"
    FIELD ||--o{ ALERT : receives
    FIELD ||--o{ AGENT_ACTION : "is changed by"
    CROP_PLAN ||--o| BUDGET : plans
    CROP_PLAN ||--o{ ACTIVITY : schedules
    CROP_PLAN ||--o{ EXPENSE : costs
    CROP_PLAN ||--o{ DAMAGE_REPORT : suffers
    CROP_PLAN ||--o{ YIELD_ESTIMATE : expects
    DAMAGE_REPORT ||--o{ LOSS_ESTIMATE : "leads to"
    LOSS_ESTIMATE ||--o| RECOVERY_PLAN : suggests
    LOSS_ESTIMATE |o--o{ YIELD_ESTIMATE : updates
    YIELD_ESTIMATE |o--o{ LISTING : supports
    LISTING ||--o{ MATCH : "is ranked in"
    DEMAND ||--o{ MATCH : "is ranked in"
    MATCH ||--o{ OFFER : opens
    OFFER ||--o| ORDER : becomes

    FARMER {
        id id
        text name
        text language
    }
    FIELD {
        id id
        text name
        polygon border
        number area
    }
    SOIL_REPORT {
        text texture
        number ph
        number organic_carbon
        text drainage
        text confidence
    }
    CROP_PLAN {
        text crop
        date planted_on
        text growth_stage
        number score
    }
    BUDGET {
        number planned_total
    }
    ACTIVITY {
        text task
        date due_on
        bool done
    }
    EXPENSE {
        text category
        number amount
        date spent_on
    }
    OBSERVATION {
        text kind
        date seen_on
        number value
        text source
    }
    ALERT {
        text hazard
        text level
        date expected_on
        text source
    }
    DAMAGE_REPORT {
        date reported_on
        number days_under_water
        text photos
    }
    LOSS_ESTIMATE {
        number low
        number middle
        number high
        text confidence
    }
    RECOVERY_PLAN {
        text situation
        text steps
    }
    YIELD_ESTIMATE {
        number low_kg
        number middle_kg
        number high_kg
        text confidence
    }
    LISTING {
        number quantity_kg
        number price
        text grade
    }
    DEMAND {
        text buyer
        text crop
        number quantity_kg
        number price
        date needed_by
    }
    MATCH {
        number score
        text reasons
    }
    OFFER {
        number price
        number quantity_kg
        text status
    }
    ORDER {
        number total
        date pickup_on
        text payment_status
    }
    AGENT_ACTION {
        text heard_text
        text tool
        bool confirmed
    }
```

## Planned technology

| Part | Tools | Why we chose it |
|---|---|---|
| App and website | React, Next.js, installable web app | One codebase for phone and computer, with offline forms |
| Maps | Leaflet, OpenStreetMap, GeoJSON | Free and open, with drawing tools |
| Backend | Python, FastAPI, task queue | Same language as the AI and map processing |
| Database | PostgreSQL with PostGIS | Can measure how much of a field a flood covers |
| Image AI | PyTorch with MobileNet or EfficientNet | Small and fast enough for low-cost servers |
| Voice | Whisper or similar, a language model with tool calling, text to speech | Parts can be swapped if another service hears Bangla better |
| Satellite | Sentinel-1 radar, Sentinel-2 images | Free, and radar works through clouds |
| Alerts | Firebase Cloud Messaging, SMS gateway | SMS reaches phones without internet |

The planned endpoints are in [api-design.md](api-design.md).

---

[Back to README](../README.md)
