**This is a plan. No API is running yet.**

# API design

These are the endpoints we plan for the FastAPI backend. Names and paths may change during the final. The **Final** column marks what belongs to the one path we plan to build in the 24 hours. The rest comes after the event.

## Rules for every endpoint

- A user sees only the data they are allowed to see. The server checks this, not the app.
- Every estimate comes back with its source, date, unit and confidence.
- Prices, totals and scores are calculated on the server.
- The voice agent calls the same endpoints as the buttons.
- Sample data is always marked as sample.

## Accounts

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| POST | `/auth/login` | Sign in | Yes |
| GET | `/me` | Profile, role and language | Yes |
| PUT | `/me/permissions` | Choose who may see field data, and allow or refuse use for training | |

## Before cultivation

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| POST | `/fields` | Save a field border and work out its area | Yes |
| GET | `/fields/{id}` | Read the field record | Yes |
| PATCH | `/fields/{id}` | Correct the border or name | Yes |
| GET | `/fields/{id}/land-report` | Soil, height and drainage with confidence | Yes |
| POST | `/fields/{id}/soil-tests` | Add a real soil test that replaces the estimate | |
| GET | `/fields/{id}/crop-options` | Crops ranked with scores and reasons | |
| GET | `/fields/{id}/rotation` | Suggested order of the next seasons | |
| GET | `/fields/{id}/climate-risk` | Ten years of risk for this field | |
| POST | `/fields/{id}/crop-plans` | Choose a crop and planting date | |
| PUT | `/crop-plans/{id}/budget` | Save the planned cost | |

## During cultivation

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| POST | `/fields/{id}/disease-checks` | Send a leaf photo and get a likely disease | |
| GET | `/fields/{id}/crop-health` | NDVI map, trend and weak patches | |
| GET | `/crop-plans/{id}/advice` | Irrigation and fertilizer advice with reasons | |
| GET | `/fields/{id}/alerts` | Weather and disaster alerts for this field | Yes |
| GET | `/crop-plans/{id}/activities` | Farming calendar | |
| PATCH | `/activities/{id}` | Mark work as done or move it | |
| POST | `/crop-plans/{id}/expenses` | Add a cost to the diary | |
| GET | `/crop-plans/{id}/money` | Planned and real cost, profit or loss | |

## During disasters

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| POST | `/fields/{id}/damage-reports` | Send photos and days under water | Yes |
| GET | `/damage-reports/{id}` | Read a report and its progress | Yes |
| POST | `/damage-reports/{id}/loss-estimates` | Estimate the loss from radar, photos and report | Yes |
| PATCH | `/loss-estimates/{id}` | An officer corrects the estimate | |
| GET | `/loss-estimates/{id}/recovery` | Recovery steps that fit the damage | |
| GET | `/damage-map` | Shared reports for officers and NGOs, with farmer permission | |

## After harvest

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| GET | `/crop-plans/{id}/yield` | Harvest range, updated after a loss | Yes |
| GET | `/prices` | Prices by crop, market and date | |
| POST | `/listings` | List a crop for sale | Yes |
| POST | `/demands` | Post what a buyer needs | Yes |
| GET | `/listings/{id}/matches` | Buyers ranked with reasons | Yes |
| GET | `/demands/{id}/matches` | Sellers ranked with reasons | |
| POST | `/matches/{id}/offers` | Make an offer or counter-offer | Yes |
| PATCH | `/offers/{id}` | Accept or reject an offer | Yes |
| GET | `/orders/{id}` | Quantity, price, pickup and payment status | Yes |

## Voice agent

| Method | Path | Purpose | Final |
|---|---|---|:---:|
| POST | `/agent/speech` | Turn speech into text the farmer can correct | Yes |
| POST | `/agent/messages` | Send text, current screen and field; get an answer or a task to confirm | Yes |
| POST | `/agent/actions/{id}/confirm` | Carry out a task after a clear yes | Yes |

---

[Back to README](../README.md)
