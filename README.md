# 02 · Testing pedestrian detection for automated emergency braking in bad weather

A research case study from the Cooperative and Autonomous Systems course at TH Deggendorf (WS 2024/25). The question was how well a standard object detector still finds pedestrians in snow, rain, fog and darkness, the situations where automated emergency braking (AEB) is most likely to fail and which the standard test protocols hardly cover.

For me it was as much about learning how to plan a test and write it up properly as about the result itself.

`Autonomous Vehicles` `AEB` `YOLO` `Object Detection` `IEEE Paper`

## What is in this repo

* `individual-paper.pdf`: "Robust Testing in Automotive Safety: Designing Critical Edge Case Scenarios", the six page paper I wrote on my own. In this course everyone first researches and writes alone before the group work starts. My focus was snow.
* `group-paper.pdf`: "Designing Critical Edge Case Scenarios for Pedestrian Road Safety", written with two teammates. It extends the same idea to rain and fog and adds a literature review on millimetre wave radar.
* `group-presentation.pptx`: the slides for the group paper.
* `figures/`: test pictures and graphs taken from the papers.

## The problem

Around 20% of road deaths in Europe are pedestrians. The Euro NCAP test protocol for AEB defines a fixed set of pedestrian scenarios, but real traffic has many rare situations that are not in it: bad weather, poor light, people partly hidden behind objects. There is no standard way to test a system against all of these.

## What I did

* **Test scenarios:** based on the Euro NCAP 2016 AEB pedestrian protocol (crossing from the near side or far side, hidden crossing, different speeds), extended with bad weather versions.
* **Measurement:** I ran YOLO on pedestrian footage and compared the detection confidence in normal and degraded conditions. For my individual paper I filmed people in snow in Deggendorf, wearing white, black and grey clothes, at 5 to 25 m distance, by day and by night. Distance was estimated in two different ways to cross check.
* **Results:** the confidence dropped clearly with distance and in bad conditions, down to about 0.36 to 0.42 in the worst cases. White clothing was detected best by day, black best at night, and grey was the hardest overall. That supports the main point of the paper: the current test standards do not test these conditions enough.
* **Group paper:** added rain and fog and a review of radar as a second sensor for low visibility.

## Test pictures (individual paper)

The same person in a black, white and gray jacket at 5 m, by day and by night, with the YOLO detection and its confidence score.

<table>
<tr>
<th></th><th>Black jacket</th><th>White jacket</th><th>Gray jacket</th>
</tr>
<tr>
<td><b>Day</b></td>
<td><img src="figures/day_black_5m.jpg" width="230"></td>
<td><img src="figures/day_white_5m.jpg" width="230"></td>
<td><img src="figures/day_gray_5m.jpg" width="230"></td>
</tr>
<tr>
<td><b>Night</b></td>
<td><img src="figures/night_black_5m.jpg" width="230"></td>
<td><img src="figures/night_white_5m.jpg" width="230"></td>
<td><img src="figures/night_gray_5m.jpg" width="230"></td>
</tr>
</table>

## Confidence score vs distance

| Distance (m) | Day, white | Day, black | Day, gray | Night, white | Night, black | Night, gray |
|---|---|---|---|---|---|---|
| 5 | 0.89 | 0.91 | 0.89 | 0.92 | 0.90 | 0.91 |
| 10 | 0.86 | 0.84 | 0.82 | 0.80 | 0.84 | 0.80 |
| 15 | 0.70 | 0.72 | 0.75 | 0.69 | 0.80 | 0.66 |
| 20 | 0.68 | 0.69 | 0.61 | 0.48 | 0.67 | 0.67 |
| 25 | 0.71 | 0.63 | 0.55 | 0.36 | 0.46 | 0.42 |

<p align="center">
  <img src="figures/confidence_vs_distance_day.png" width="45%">
  <img src="figures/confidence_vs_distance_night.png" width="45%">
</p>

Up to 10 m all three jackets are detected with about 0.80 or more. After that the confidence drops. By day the white jacket stays highest at 25 m (0.71). At night it is the other way round: white falls to 0.36 at 25 m, while black holds best (0.46). Gray is the weakest case overall.

## Rain test idea (group paper)

For the group paper we planned a mobile rain simulator (height adjustable between 3 and 5 m, area 5 x 2 m) that a test vehicle drives through towards a pedestrian target.

<p align="center">
  <img src="figures/rain_simulator_setup.png" width="70%">
</p>

## What I learned

* How to turn a broad safety question into a test that I could actually run with a phone camera and a pretrained model.
* That detection results depend a lot on details like the colour of a jacket.
* How to write and structure a paper in IEEE format and how to give and take peer reviews.

## Context

The individual paper is my own work. The group paper and presentation were done with two teammates, who are named as co authors in the paper and on the title slide. Course guidelines and the peer reviews are not included.

## License / use

Course project, shared here as part of my portfolio. The papers were written for the course and are not published anywhere.
