# AI voice agent

Reading, typing and searching through menus is hard work for many farmers. In KrishiBondhu, the farmer presses one microphone button on any screen and talks, or types if they prefer. The agent answers in Bangla or English, as voice and text.

> **Status:** design stage. The agent is not built yet.

## What it can do

1. **Answer farming questions** about crops, disease, fertilizer, irrigation, weather, disasters and markets, from checked farming knowledge.
2. **Talk in Bangla and English**, and accept mixed speech where the speech service supports it.
3. **Use the farmer's own data.** It reads the fields, crops, history, spending and sales this farmer is allowed to see.
4. **Know the current screen.** If a flood warning is open and the farmer asks "এখন আমার কী করা উচিত?" (What should I do now?), it answers about that warning.
5. **Guide and do tasks**, such as registering land, reporting damage, recording spending, setting reminders, making listings and following orders.
6. **Give personal guidance.** It turns NDVI, soil pH and loss ranges into simple steps.

## How it works

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300}}}%%
flowchart TB
    A["<b>1. Listen</b><br/>speech becomes text the farmer can correct"]
    B["<b>2. Understand</b><br/>text, current screen and selected field give a task"]
    C["<b>3. Use a tool</b><br/>a fixed backend function finds the numbers"]
    D{"Does it save, publish<br/>or accept something?"}
    E["<b>4. Confirm</b><br/>repeat the details and wait for a clear yes"]
    G["<b>5. Answer</b><br/>a short reply, spoken and shown"]
    A --> B --> C --> D
    D -->|"yes"| E
    D -->|"no"| G
    E -->|"farmer says yes"| G
    E -->|"farmer corrects it"| B
    classDef green fill:#1F5A3F,stroke:#1F5A3F,color:#FFFFFF
    classDef gold fill:#F0C878,stroke:#C8912E,color:#1B2A20
    classDef blue fill:#3D6B7D,stroke:#3D6B7D,color:#FFFFFF
    classDef sand fill:#ECE5D6,stroke:#B9AD92,color:#1B2A20
    class A,G blue
    class B,C green
    class D sand
    class E gold
```

**The numbers never come from the model's own memory.** They come from the field record or a named data source, through fixed backend functions. The agent uses the same functions as the buttons in the app.

## What farmers can say

| The farmer asks | Meaning | The agent |
|---|---|---|
| আমার জমিতে কোন ফসল ভালো হবে? | Which crop suits my land? | Explains suitable crops from the field's land report |
| Explain my soil report. | | Describes the soil in simple English |
| আজ সারে ৫০০ টাকা খরচ হয়েছে, লিখে রাখো। | I spent 500 taka on fertilizer today. Note it down. | Shows the entry, then saves it after a yes |
| What does the red area on my map mean? | | Explains the weak patch and asks for a leaf photo |
| বন্যার পরে এখন কী করব? | What do I do after the flood? | Explains the loss range and the recovery steps |
| Create a listing for 500 kg of potatoes. | | Asks for the missing details, then publishes after a yes |

## Example: selling rice by voice

| | Bangla | English |
|---|---|---|
| **Farmer** | আমার ধান বিক্রি করতে চাই। | I want to sell my rice. |
| **Agent** | আপনার উত্তর জমিতে ২,৯০০ থেকে ৩,৪০০ কেজি হতে পারে। কত কেজি বিক্রি করবেন? | Your north field may give 2,900 to 3,400 kg. How much will you sell? |
| **Farmer** | তিন হাজার কেজি, ৩৮ টাকা। | 3,000 kg, 38 taka. |
| **Agent** | ৩,০০০ কেজি, কেজি ৩৮ টাকা। লিস্ট করব? | 3,000 kg at Tk 38 a kg. Shall I list it? |
| **Farmer** | হ্যাঁ। | Yes. |

The listing then goes live and three matching buyers appear. This is a sample conversation.

## Safety rules

- It opens only the data this farmer has permission to use.
- It does not invent forecasts, prices, treatments or loss figures.
- It never makes up a pesticide dose. It sends that question to an agriculture officer.
- If it is unsure, it says so and asks again.
- Touch buttons always stay available.

## A known risk

Bangla speech recognition still makes mistakes. A BRAC University study measured a word error rate of 0.353 with a small Whisper model, which is about one wrong word in three [[6]](../CREDITS.md#references).

This is why KrishiBondhu shows the text, limits the agent to known tasks and confirms every number. We will test larger models with real farm phrases and local accents.

## How it differs from other voice tools

Voice advice for farmers already exists, for example KissanAI in India [[7]](../CREDITS.md#references) and the KrishokBondhu research project in Bangladesh [[8]](../CREDITS.md#references). Our agent works inside the farmer's own field record, so it can answer about this field and complete the task.

## At the final

In the 24-hour final, the agent will support three tasks. The target for the later pilot is 90% of test commands done correctly after confirmation.

---

[Back to README](../README.md)
