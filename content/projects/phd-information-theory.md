+++
date = '2023-01-01T00:00:00+01:00'
draft = true   # set to false when ready to publish
title = 'Information Theory for Financial Data'
description = 'Total Correlation and the Information Bottleneck applied to credit default prediction and financial time series.'
selected = false
image = ''     # TODO: e.g. a figure from one of the papers, in static/images/
weight = 2
period = '2019 – 2023'
role = 'Ph.D. candidate, University of Reims Champagne-Ardenne & CMG Consulting'
tags = ['information theory', 'information bottleneck', 'time series', 'finance']
math = true

[links]
code = ''
paper = ''     # TODO: link to the ITW 2022 paper
slides = ''
demo = ''
+++

## Problem

Financial data is high-dimensional, noisy and often sequential. To predict well from it, a model needs a representation that keeps the information relevant to the target and discards the rest. Information theory gives a precise language for that trade-off.

My Ph.D. (*Data mining on financial data and deep learning architectures*) was carried out with the financial consulting firm CMG Consulting, so the methods had to answer concrete industry questions.

## Approach

I followed two directions, both rooted in information theory:

- **Total Correlation for dimensionality reduction.** Using the CorEx (Correlation Explanation) algorithm to extract features for credit default prediction and data analysis. Presented at GRETSI 2022 (in French).
- **The Information Bottleneck for sequences.** Combining the Deep Variational Information Bottleneck with recurrent neural networks to build indicators from financial time series: the *Recurrent Variational Information Bottleneck for Time Series Trend Prediction*, presented at the Information Theory Workshop (ITW) 2022.

<!-- TODO (not shown on the page), ideas to add:
     - The Information Bottleneck objective in one line, e.g.  $$\min_{p(z|x)} \; I(X;Z) - \beta \, I(Z;Y)$$
     - One figure from the ITW paper
     - Data used (public datasets / client data in general terms) -->

<!-- TODO: uncomment and fill these sections when ready

## Results

Key findings from the two papers, in plain words.

## What I learned

e.g. what it was like doing research inside a company.
-->
