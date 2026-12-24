# Data and AI

> **Status:** we have chosen the data sources. We have not trained a model or run a pilot yet. Every target on this page is a target, not a result.

Each AI model starts with open data from several sources, then learns from our own data from Bangladeshi fields.

## Data sources

We start with open data, so the same system can work in another district or country.

| Data | Source | Detail | Used for |
|---|---|---|---|
| Optical images | Copernicus Sentinel-2 | 10 m | Crop health, yield |
| Radar images | Copernicus Sentinel-1 | 10 m pixels | Flood area |
| Soil | SoilGrids 2.0, ISRIC [[5]](../CREDITS.md#references) | 250 m | Land report, crop score |
| Land height | Copernicus DEM | 30 m | Low side, water path |
| Weather | Open forecast and history services | Several km | Alerts, climate risk |
| Maps | OpenStreetMap | Vector | Places, roads, distance |
| Leaf photos, voice | Open sets, listed below | See below | Disease, voice agent |
| Market prices | Public market records, checked by hand at first | By market and day | Price view |
| Farmer data | Border, photos, diary, soil test | By field | Everything |

We do not claim access to any official or paid service until it is agreed. Until then, the app will show sample or hand-checked data with a clear label.

## Datasets

| Number | What it counts |
|---:|---|
| **23,132** | Rice leaf photos in five open sets, before we remove duplicates |
| **6,907** | Of those, photos from the four sets made in Bangladesh |
| **4,831** | Radar image tiles from 11 floods in one open flood set |
| **1,728** | District rice records covering 64 districts and 9 years |

The fifth rice set, Paddy Doctor, has 16,225 photos in 13 classes: 16,225 + 6,907 = 23,132.

| AI model | Open data we start with | What we add from the field | What it learns |
|---|---|---|---|
| **Crop disease** | Rice: [Paddy Doctor](https://arxiv.org/pdf/2205.11108), [Dhan-Shomadhan](https://data.mendeley.com/datasets/znsxdctwtt/1), [RiceLeafBD](https://data.mendeley.com/datasets/kx9rx8p2mz), [RiceLeafDisease-BD5](https://data.mendeley.com/datasets/sjkptpgv79), [RiceyLeafDisease](https://data.mendeley.com/datasets/t46kkgh2yw/1). Other crops: [PlantVillage](https://arxiv.org/abs/1604.03169), 54,306 photos of 14 crops | Phone photos of local crops, with the disease named by an agriculture officer | Leaf signs in real light, mud and blur |
| **Flood area** | [Sen1Floods11](https://github.com/cloudtostreet/Sen1Floods11): 446 tiles labelled by hand, the rest labelled by computer | Flooded field borders checked by farmers and officers | Which part of a field is under water |
| **Crop loss** | [Published studies](https://nhess.copernicus.org/articles/26/925/2026/nhess-26-925-2026-supplement.pdf) of rice loss by flood depth, days under water and growth stage | Damage reports: border, stage, days, depth, photos and the real harvest afterwards | How much of the crop is really lost |
| **Yield** | [District rice yields with rain and temperature](https://data.mendeley.com/datasets/h94z4ftts2/1), 2015–16 to 2023–24, and Sentinel-2 images | Final harvest weight from the farm diary | Normal harvest and how this season differs |
| **Bangla voice** | [Bengali Common Voice](https://arxiv.org/abs/2206.14053), over 400 hours, and [Ben-10](https://arxiv.org/abs/2510.23252), 78 hours of regional speech from 10 regions | Short farming questions in local accents, recorded with permission | Farm words, dialects and field noise |
| **Crop advice and buyer matching** | No good open set, so we begin with clear rules from official crop guides and our six-factor score | Which crop or buyer people choose, and how it turns out | Better weights for each factor |

### Why several sources matter

One study trained a model on PlantVillage photos taken in controlled settings. It scored **99.35%** on similar photos but only **31.4%** on photos taken in other conditions [[17]](../CREDITS.md#references). A farmer's photo has shadow, mud and other leaves in it, so we mix sources and collect our own.

The authors of Paddy Doctor reached an F1 score of 97.5% with ResNet34 on their own test images [[9]](../CREDITS.md#references). That is their result, not ours.

## Training steps

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 260, "nodeSpacing": 30, "rankSpacing": 36}}}%%
flowchart TB
    A["<b>Collect</b><br/>open and field data"] --> B["<b>Clean</b><br/>fix and remove"]
    B --> C["<b>Label</b><br/>expert check"]
    C --> D["<b>Train</b><br/>start from a ready model"]
    D --> E["<b>Test</b><br/>on new places"]
    E --> Q{"Better on the<br/>same fixed test?"}
    Q -->|"yes"| R["<b>Release</b><br/>the new version"]
    Q -->|"no"| K["<b>Keep the old version</b><br/>collect more data"]
    R --> U["<b>Unsure result</b><br/>an officer gives the answer"]
    U -->|"saved with permission"| A
    K --> A
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    classDef sand fill:#ECE5D6,stroke:#B9AD92,color:#1B2A20
    class A,B,C,D,E green
    class Q,K sand
    class R gold
    class U blue
```

1. **Check the licence.** We keep a list of every dataset with its owner, licence, date and place. We use only data we are allowed to use, and we credit it.
2. **Clean and join.** Different sets use different names for the same disease, so we map them to one list. We remove blurred, wrong and repeated photos.
3. **Label with experts.** Agriculture officers name the disease. Two people label a part of the photos separately. If they disagree, a third person decides.
4. **Balance the classes.** Rare diseases have few photos. We collect more of them and give them more weight in training.
5. **Copy real field conditions.** We add changes in light, angle, blur and background to photos, and field noise to voice clips.
6. **Start from a trained model.** MobileNet or EfficientNet already knows shapes and colours from millions of images. We teach it plant diseases, first with open data and then with local data.
7. **Test on places it has never seen.** We split data by field, place and season, so photos of one plant are never in both training and testing. One district is kept only for the final test.
8. **Teach it to say "I am not sure".** We add photos that are not leaves and diseases it does not know. We also check that 80% confidence means it is right about 8 times out of 10.

If a new version does worse in any crop or district, we keep the old one and collect more data there.

## Tests and targets

| Part | Test | Target for the pilot |
|---|---|---|
| Disease model | F1 score on held-out images, then on new field photos | 90% on held-out images; field result reported separately |
| Flood overlap | Compare with published flood maps and officer checks | Report the difference for every field |
| Loss range | Share of checked fields where the real loss is inside our range | At least 80% |
| Yield range | Share of harvests inside our range | At least 80% |
| Voice agent | Correct task after confirmation, by accent and noise level | 90% of test commands |
| Matching | Buyer picked from the top three matches | Better than sorting by price |

These are targets and not results.

## What we plan to collect in the pilot

These are goals. Nothing has been collected yet.

| Data | Goal | How we collect it |
|---|---|---|
| Field photos | 2,000 labelled photos | Farmers and students take photos in the app, then an officer names the disease |
| Voice clips | 1,000 clips from about 50 farmers | Farmers read or ask common questions during field visits |
| Checked fields | 100 fields with flood or harvest records | Field visit, satellite image and final harvest weight for the same border |

## How the sources work together

One source can be wrong, so important results use more than one. For crop loss, radar shows where the water is, the field border gives the area, the diary gives the growth stage, and photos show the real condition of the plants.

**If the sources disagree, the range gets wider, the confidence goes down and an officer is asked to check.**

## The farmer's permission comes first

- Photos, voice and field data are used for training only if the farmer says yes.
- Names and phone numbers are removed, and exact locations are never published.
- A farmer can say no and still use every feature.

## Who does this work

| Member | Part |
|---|---|
| Mirazum | Image data and training |
| Rifa | Satellite and weather data |
| Easteak | Safe storage and version records |
| Naima | Field photo and voice collection with farmers |

---

[Back to README](../README.md)
