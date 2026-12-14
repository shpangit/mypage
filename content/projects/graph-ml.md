+++
date = '2026-07-14T22:52:03+09:00'
draft = false
title = 'ML Surrogate Models for Injection Molding'
description = 'Replacing slow injection molding simulations with machine learning models that learn from 3D point clouds.'
selected = true
image = "images/pointcloud.jpeg"
weight = 1
period = ''   # TODO: e.g. '2023 – 2025'
role = 'Project lead, AMSquare'
tags = ['surrogate models', 'geometric deep learning', 'point clouds', 'simulation']
math = false

[links]
code = ''
paper = ''
slides = ''
demo = ''
+++

## Problem

Injection molding simulation software such as Moldflow predicts how a plastic part will fill, cool and deform before any mold is built. These simulations are accurate but slow: every new geometry or process setting needs another long run, which limits how many design options engineers can explore.

A machine learning **surrogate model** learns from past simulations and gives an approximate answer in a fraction of the time, so engineers can screen many options quickly and keep full simulations for the most promising ones.

## Approach

For a manufacturing client, I led the development of ML surrogate models trained on Moldflow simulation data.

- **3D point clouds:** each part's geometry is represented as a point cloud, a format that works for any shape without hand-made features.
- **Geometric deep learning:** models that operate directly on the point cloud learn to predict the simulation outputs.

<!-- TODO (not shown on the page), add what you can share:
     - Which outputs the model predicts (e.g. fill time, pressure, warpage)
     - Which model family (e.g. PointNet-style, graph neural network)
     - Data: how many simulations / parts
     - A figure: predicted vs. simulated field on one part -->

<!-- TODO: uncomment and fill these sections when ready (comments are not shown on the page)

## Results

e.g. prediction error compared with Moldflow, time per prediction vs. time per simulation,
how the client used the model.

## What I learned

One or two honest takeaways from leading an industrial ML project.
-->
