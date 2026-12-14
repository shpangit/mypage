+++
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
date = '{{ .Date }}'
draft = true

# One sentence: shown under the title and on the project cards
description = ''

# Cover image in static/images/ (no leading slash), e.g. 'images/my-project.jpg'
image = ''

# true = also shown on the homepage
selected = false

# Order on the Projects page (lower comes first)
weight = 10

# Optional: shown under the title when filled in
period = ''   # e.g. '2023 – 2024'
role = ''     # e.g. 'Project lead'
tags = []

# true = render LaTeX ($...$ inline, $$...$$ display)
math = false

# Leave a link empty to hide its button
[links]
code = ''
paper = ''
slides = ''
demo = ''
+++

<!-- Aim for a 3–5 minute read. Text inside these comments is not shown on the page.
     Projects are written in English only: Korean and French visitors see this same page. -->

## Problem

<!-- What problem, for whom, and why it matters. Confidential work: describe it in general terms. -->

## Approach

<!-- Data, method and key decisions. One figure helps a lot. -->

## Results

<!-- Numbers if you can share them (accuracy, speed-up, impact); otherwise what changed thanks to the work. -->

## What I learned

<!-- One or two honest takeaways. This is what makes a case study personal. -->
