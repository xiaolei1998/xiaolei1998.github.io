---
layout: page
title: Body-channel authentication
description: Biometric verification using changes in signal strength across frequencies.
img: assets/img/bca/bca.png
importance: 3
category: work
---

I measured how much a signal weakens as it travels through the body at different frequencies. I then trained a model to recognise individual patterns in these measurements.

{% include figure.liquid path="assets/img/bca/bca_arch.png" alt="Architecture of the body-channel authentication model" class="img-fluid" %}

In the project evaluation, the false rejection rate was 1.25% and the false acceptance rate was 0%. I also designed a multi-stage model for multi-user verification and evaluated its runtime on microprocessors.
