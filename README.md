# 02 · Testing pedestrian detection for automated emergency braking in bad weather

A research case study from the Cooperative and Autonomous Systems course at TH Deggendorf (WS 2024/25). The question was how well a standard object detector still finds pedestrians in snow, rain, fog and darkness, the situations where automated emergency braking (AEB) is most likely to fail and which the standard test protocols hardly cover.

For me it was as much about learning how to plan a test and write it up properly as about the result itself.

`Autonomous Vehicles` `AEB` `YOLO` `Object Detection` `IEEE Paper`

## What is in this repo

* `individual-paper.pdf`: "Robust Testing in Automotive Safety: Designing Critical Edge Case Scenarios", the six page paper I wrote on my own. In this course everyone first researches and writes alone before the group work starts. My focus was snow.
* `group-paper.pdf`: "Designing Critical Edge Case Scenarios for Pedestrian Road Safety", written with two teammates. It extends the same idea to rain and fog and adds a literature review on millimetre wave radar.
* `group-presentation.pptx`: the slides for the group paper.

## The problem

Around 20% of road deaths in Europe are pedestrians. The Euro NCAP test protocol for AEB defines a fixed set of pedestrian scenarios, but real traffic has many rare situations that are not in it: bad weather, poor light, people partly hidden behind objects. There is no standard way to test a system against all of these.

## What I did

* **Test scenarios:** based on the Euro NCAP 2016 AEB pedestrian protocol (crossing from the near side or far side, hidden crossing, different speeds), extended with bad weather versions.
* **Measurement:** I ran YOLO on pedestrian footage and compared the detection confidence in normal and degraded conditions. For my individual paper I filmed people in snow in Deggendorf, wearing white, black and grey clothes, at 5 to 25 m distance, by day and by night. Distance was estimated in two different ways to cross check.
* **Results:** the confidence dropped clearly with distance and in bad conditions, down to about 0.36 to 0.42 in the worst cases. White clothing was detected best by day, black best at night, and grey was the hardest overall. That supports the main point of the paper: the current test standards do not test these conditions enough.
* **Group paper:** added rain and fog and a review of radar as a second sensor for low visibility.

## What I learned

* How to turn a broad safety question into a test that I could actually run with a phone camera and a pretrained model.
* That detection results depend a lot on details like the colour of a jacket.
* How to write and structure a paper in IEEE format and how to give and take peer reviews.

## Context

The individual paper is my own work. The group paper and presentation were done with two teammates, who are named as co authors in the paper and on the title slide. Course guidelines and the peer reviews are not included.

## License / use

Course project, shared here as part of my portfolio. The papers were written for the course and are not published anywhere.
