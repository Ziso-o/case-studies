# Deep Blue Eye

Maritime safety

| | |
|---|---|
| Client | National IT Industry Promotion Agency, Korea Coast Guard |
| Contract term | 2026.04 ~ 2027.12 |
| Status | Won (KRW 2.5B) |
| Key figures | 20 aircraft in scope |

## Context

The Korea Coast Guard flies 25 aircraft from 10 air stations. Each sortie brings back about 500 photos and 50 videos, and crews read them by eye. Radar, AIS and cameras ran as separate units, vessels with AIS switched off were hard to identify, and footage could not reach the ops room during flight.

## My role

I owned the technical part of the proposal and built the technical slides for the evaluation pitch. That covered the target system, the overall architecture, the AI model stack and the training data scheme. Another division wrote the business part, other engineers designed the on-board hardware, and the delivery team now runs the program.

## What I did

- Designed one on-board AI unit per aircraft that takes EO/IR video together with AIS, V-Pass and radar, so the crew works from one screen instead of several separate units.
- Built the AI stack around the mission. Sea fog and backlight correction, YOLOv11 with ByteTrack for small vessels and people in the water, OCR and a VLM to judge illegal fishing, and Re-ID to find Chinese vessels running without AIS.
- Turned the data requirements in the RFP into a training data scheme of 7 vessel classes with about 34 sub-classes, plus 5 classes for people and pollution.

## System I shaped

![System I shaped](../assets/05-deep-blue-eye.svg)

## Result

Won as lead of a two-company consortium and selected as one of the government's Top 10 AI Projects for Public Welfare. The program funds KRW 2.5B in 2026 and 2027 to fit the system to 20 Coast Guard aircraft.

[Full case on the portfolio site](https://e-portfolio.jinwpark.workers.dev/work/deep-blue-eye/) · [All cases](../README.md)
