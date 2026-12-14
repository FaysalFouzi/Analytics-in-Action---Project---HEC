# Crowd Flow Optimization at the Alhambra (Geneva)

A simulation study of the entry phase of a sold-out concert, built in FlexSim.

**Course:** Analytics in Action: Operations Management through Simulation, Antoine Hayek and Elwin Freudiger, HEC Lausanne (UNIL), 2026
**Team:** Gabriel Mercier, Rayan Jaouli, Yu Lin, Faysal Fouzi
**Presented:** 3 June 2026

## Files

| File | Content |
|---|---|
| [`Alhambra_Summary.pdf`](Alhambra_Summary.pdf) | Two-page summary of the project |
| [Final presentation](ALHAMBRA%20GENEVA%20CROWD%20FLOW%20OPTIMIZATION%20OPTIMIZATION%20Presented%20by%20Gabriel%20Mercier%2C%20Rayan%20Jaouli%2C%20Yu%20Lin%20%26%20Faysal%20Fouz-3.pdf) | Final presentation (23 slides) |
| [`Alhambra_Simulation.mp4`](Alhambra_Simulation.mp4) | 30-second recording of the FlexSim model running |

## The question

The Alhambra is a concert hall owned by the city of Geneva. Its goals are not profit but attendee experience and safety. At sold-out concerts, up to 1,100 people enter within a 90-minute window, and a recurring bottleneck forms at the cloakroom on the -1 floor, spilling into the foyer. We asked: **how can the venue remove this bottleneck with realistic, low-cost changes?**

---

## Step 1. Collect the data

We scraped public data on 32 sold-out concerts (2024-2025) from the official Alhambra website. The venue coordinator, David Schindler, gave us the operational data: arrival patterns, cloakroom usage, how demand splits between the two bars, staffing, and the constraints we had to respect (building layout, floor capacity, at least one bar open, a single cloakroom).

## Step 2. Map the attendee journey

We drew the process flow every attendee follows: arrival in the street, security check, ticket scan, then cloakroom, restrooms and bar, and finally the concert hall.

## Step 3. Build the FlexSim model

Starting from the 2D building plan, we reproduced the venue's spatial layout and processes in FlexSim. The model's parameters come from the coordinator, the scenario document and the literature: for example, 50% of attendees use the cloakroom, 20% go to the bar (65% to the 2nd-floor bar, 35% to the 1st-floor bar), and 3 staff work at the cloakroom.

## Step 4. Layer the scenarios: stress, mitigate, re-stress

Each scenario is a controlled change from the previous one, so every difference in the results can be traced to one cause.

| Layer | Scenario | Attendees | What changes |
|---|---|---|---|
| 0 | Baseline | 880 (80% of capacity, a normal concert) | Current layout |
| 1 | Stress test | 1,100 (sold out) | Nothing: same layout under full load |
| 2 | Solution | 1,100 | Cloakroom moved to the 2nd floor, +1 cloakroom staff, 2nd-floor bar closed |
| 2+ | Robustness test | 1,100 | Solution with bar demand doubled (20% to 40%) |

## Step 5. Measure the results

We tracked waiting times at each queue (median, average, maximum), how busy each resource is (utilization), and heatmaps of crowd density across the building.

| KPI | Baseline (880) | Stress (1,100) | Solution (1,100) |
|---|---|---|---|
| Cloakroom median wait | 6.1 min | 16.7 min | 6.3 min |
| Cloakroom maximum wait | 17.3 min | 37.9 min | 15.2 min |
| Cloakroom average wait | n/a | 17.4 min | 6.6 min (-62%) |
| Share waiting more than 30 min | n/a | 25.5% | 0% |
| Cloakroom utilization | n/a | 83.9% | 62.2% |
| Bar 1 utilization | n/a | 19.3% | 53.5% |

Under stress, the cloakroom is used above the 80% level where queues explode, and a quarter of its users wait more than 30 minutes. With the solution, the cloakroom drops to 62% utilization, the longest wait is even shorter than at a normal concert, and the remaining bar absorbs the extra customers without saturating. The heatmaps confirm that the bottleneck is dissolved, not moved somewhere else. The only side effect is a slightly longer queue at the women's restrooms (3.6 min on average), to monitor.

## Step 6. Recommend

We recommend three changes to the Alhambra:

| Change | Why |
|---|---|
| Move the cloakroom to the 2nd floor | Takes the queue out of the narrow lower level and the foyer |
| Add one cloakroom staff member | Handles the peak of arrivals |
| Close the 2nd-floor bar and serve from the 1st-floor bar | Frees two bar staff, and the main bar has the capacity |

These changes need no construction work, use one more staff member at the cloakroom while freeing two at the bar, and match how the venue already operates, since it adapts bar openings to attendance. They improve both the attendee experience and safety.
