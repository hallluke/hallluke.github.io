---
title: "Adjective Disorder"
date: 2026-11-30
status: "Completed"
draft: false
tags:
  - JavaScript
  - Tracery
  - Generative
  - Creative Coding
  - Linguistics
featured: false
description: "A procedurally generated zine exploring English adjective order, designed for screen and print."
project_url_slug: "adjective-disorder"
project_link_label: "Read the zine"
gallery:
  - src: "front-cover.png"
    alt: "The Adjective Disorder zine cover showing a generated title and ."
    caption: "An experimental linguistic publication"
    featured: true
    thumbnail:
      zoom: 2.21
      x: 49
      y: 57
  - src: "spread-one.png"
    alt: "A two-page spread containing generated adjective-order exercises."
    caption: "Run through a dusty old photocopier a few times"
    thumbnail:
      zoom: 2.24
      x: 92
      y: 22
  - src: "spread-two.png"
    alt: "A reference table and diagrams illustrating conventional English adjective order."
    caption: "Making the unwritten rules visible"
    thumbnail:
      zoom: 2.06
      x: 99
      y: 55
  - src: "spread-three.png"
    alt: "Two pages illustrating changes from the conventional adjective order and the distinction between compound words and separate adjectives"
    caption: "Comparing and contrasting multiple adjectives"
    thumbnail:
      zoom: 2.72
      x: 90
      y: 92
  - src: "back-cover.png"
    alt: "The final page showing one common arrangement and the zine credits."
    caption: "A final reminder from v1.0, edition 4292906456"
    thumbnail:
      zoom: 2.25
      x: 49
      y: 34
---

Adjective Disorder is a generative miniature zine created for the Lingthusiasm podcast's [Linguistics Zine Challenge](https://lingthusiasm.com/post/829947863269294080/announcing-the-linguistics-zine-challenge). It explores the largely unspoken rules governing adjective order in English: why _a small blue car_ sounds perfectly ordinary, but _a blue small car_ sounds somehow wrong. The eight-page booklet presents a series of linguistic specimens, inviting readers to recognise patterns they probably already use without consciously knowing the rules.

{{< project-gallery label="Preview an edition" >}}

I used Tracery to develop a generative grammar that combines vocabulary from nine adjective categories, producing different examples and explanations for each edition. The project also involved balancing grammatical accuracy with playful combinations, creating diagrams to illustrate adjective ordering and building a browser-based reader that reproduces editions from a user-supplied seed. A small collection of specially written editions can also be discovered through particular seed values.

{{< project-gallery label="Learn some grammar" image="spread-two.png" >}}

The finished zine can be read online or printed onto a single sheet of A4, then folded and cut into an eight-page booklet. The reader includes an optional photocopy effect, created using SVG filters to simulate printing imperfections that vary between editions. The printable version uses a separate layout designed for the physical format. Both versions share the same generated content, allowing readers to revisit an edition or share it with someone else.
