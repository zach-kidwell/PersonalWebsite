---
title: Induction heads in transformers
weight: 1
summary: I trained a small transformer to predict repeating patterns, then disabled individual attention heads to see which ones it relied on.
---
Given `A B C D … A B C`, can a transformer use the earlier pattern to predict `D`?

I built a two-layer, attention-only transformer in PyTorch and tested it on 1,024 sequences. When I disabled both attention heads in the second layer, next-token accuracy on consecutive repeats fell from 99.49% to 1.53%.

[Explore the induction heads demo](https://zach-kidwell.github.io/InductionHeadsInTransformers/)
