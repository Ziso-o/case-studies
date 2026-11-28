# Apron AI Video Analytics Pilot

Aviation

| | |
|---|---|
| Client | Incheon International Airport Corporation |
| Proposal | 2025.05 ~ 2025.10 |
| Contract term | 2026.01 ~ 2026.12 |
| Status | Won (KRW 1.14B) |
| Key figures | 93 stands analysed |

## Context

Ground handling progress at Incheon Airport was tracked from what airlines and handlers reported, so delays were spotted late and shared slowly. The pilot called for AI video analysis at 10 or more Terminal 2 stands that predicts when each aircraft will be ready to leave and how late it will be.

## My role

I wrote the whole software part of the proposal. The in-house AI lab wrote the AI part, covering the detection models and their training. Delivery is run by the delivery team.

## What I did

- Analysed all 93 Terminal 2 stands by stand type, camera position and aircraft class, and chose pilot stands and cameras that cover the conditions a full rollout will face.
- Designed the prediction flow. Video events such as equipment arriving and leaving are matched against the manufacturer turnaround chart for each aircraft type to produce POBT and PDLT, the predicted off-block time and delay.
- Designed the interfaces and networks. Schedules come from IIS and A-CDM over EAI/ESB, video from the smart apron control platform, and results reach airport staff and external airlines and handlers on separate networks through a stand map and a turnaround timeline.

## System I shaped

![System I shaped](../assets/04-apron-ai-video-pilot.svg)

## Result

The pilot contract was won. It is a 12 month build meant as the first step toward every stand at Incheon.

[Full case on the portfolio site](https://e-portfolio.jinwpark.workers.dev/work/apron-ai-video/) · [All cases](../README.md)
