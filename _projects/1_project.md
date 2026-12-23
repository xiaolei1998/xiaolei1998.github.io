---
layout: page
title: Meta-Office
description: A Unity workspace that mirrors arm movements and objects on a real desk.
img: assets/img/metaOffice/arm.png
importance: 1
category: work
---

I built a virtual desk in Unity 3D. An inertial measurement unit tracks the user’s arm, while a camera and a convolutional neural network identify objects on the desk.

{% include figure.liquid path="assets/img/metaOffice/arm.png" alt="Arm tracking in the virtual workspace" class="img-fluid" %}

An Arduino Mega collects motion data. Multithreaded components written in C, Python and C# communicate over serial and TCP connections to update the scene in real time.

{% include figure.liquid path="assets/img/metaOffice/pipeline.png" alt="Data flow from the sensors to Unity" class="img-fluid" %}

[View the project on GitHub](https://github.com/xiaolei1998/Meta-Office)
