---
draft: false
title: "Can a Coding Agent Write a Retriever That Beats Embeddings?"
short_description: "We reran an AI-written keyword search on SciFact and new citation data to see if it really beats embedding models."
description: "GPT-6.2 Astra's hand-written keyword search beats the embedding model from the original claim on SciFact, and memorization doesn't explain it. On citation data newer than every model, current embedding models beat it by 0.05 to 0.07 nDCG@10."
preview_image: /blog/ai-written-search-vs-embeddings/hero.jpg
social_preview_image: /blog/ai-written-search-vs-embeddings/preview/social_preview.jpg
title_preview_image: /blog/ai-written-search-vs-embeddings/preview/title.jpg
small_preview_image: /blog/ai-written-search-vs-embeddings/preview/preview.jpg
date: 2026-12-10
author: Dylan Couzon, Anush
author_profile: dylan-couzon
featured: false
tags:
  - embeddings
  - hybrid search
  - benchmark
  - ai-agents
---

Jack Morris [posted](https://x.com/jxmnop/status/2129696948122943677) a result with a [gist](https://gist.github.com/jxmorris12/e46b73b75415f98a3e25c435a5d6f8d8). He pointed OpenAI's GPT-6.2 Astra at a retrieval benchmark called SciFact and had it write the retriever by hand. The result is plain Python that ranks with no neural network inside. In his words, it "outperformed prior state-of-the-art embedding models".

A lot of teams would like that to be true, since a keyword retriever is cheap and easy to debug and embedding models cost money to run. So we reran it, and then we tried Astra's code on data it couldn't have seen and against the embedding models people use today.

## Reproducing the Gist's Result

In SciFact each query is a scientific claim, and the system has to find the paper abstract that supports or refutes it (scores go from 0 to 1). The gist had Astra's code at 0.756 and CDE, an embedding model from October 2024, at 0.728.

Astra got what the gist gave it: the corpus, 809 labeled training claims, and a scorer to run on them. It couldn't use neural models or the network, and it couldn't hard-code answers for particular queries.

In the gist the agent could check its test score while it worked, and that makes it easy to overfit without noticing. We ran it both ways. Astra scored 0.758 with that feedback (right on the gist's number) and 0.762 with the test set hidden until the end, so peeking isn't what got it there. The score moves between runs, though. Two more hidden-test runs got 0.762 again and 0.719, for an average of 0.748 across all three, which is still above CDE's 0.728.

## Has Astra Memorized SciFact?

Astra has almost certainly read SciFact, which has been public since 2020. Asked with no tools which paper each test claim came from, it got 37% right from memory. We audited every program it wrote and didn't find any stored answers. Still, a model that remembers a dataset can guess which tricks will pay off on it.

To check, we built a new set from biomedical papers published in November and December 2026, using the same recipe as SciFact. A query is a sentence that cites one earlier paper, and its answer is that paper's abstract. Astra's code beat BM25 (the standard keyword baseline) by 0.06 there, the same margin as on SciFact. So memorization doesn't explain the score.

## Against Current Embedding Models

The gist's CDE number is for the unsupervised version in the CDE paper, trained without labeled data. That's an easy baseline, and you wouldn't pick that model today. We put three current embedding models through the same test sets.

{{< chart id="coding-agent-retriever/ndcg" caption="Built from papers published after every model here was released." caption2="The benchmark from the gist." >}}

On the new data each of them is 0.05 to 0.07 ahead of Astra's code, and none of those gaps are noise. That includes text-embedding-3-large, released nine months before CDE. The gist simply compared against a weak baseline.

## Why the Code Gets as Far as It Does

A lot of it is the labels. Astra's code learned from SciFact's labels and the embedding models never saw them, so the comparison is lopsided.

Inside Astra's best program there's BM25, a hand-written list of biomedical synonyms and a small ranker trained on those labels. When we replaced the trained weights with equal ones it fell to 0.733 from 0.762, which is about where CDE sits. A standard learning-to-rank setup that we built on the same labels only reached 0.702, so the other 0.06 is domain knowledge Astra wrote into the code.

## Other Coding Agents

We tried two other coding agents with the same setup. Claude Fable 5.2 got close to Astra on both datasets. GLM-5.3 barely beat BM25.

## What We'd Do

For a retriever you're picking today, we'd start with a strong current embedding model. On data none of these systems had seen, all three beat every program the agents wrote, without any tuning.

If you have several hundred labeled queries in a specialized domain, an agent-written keyword retriever is cheap enough to try (Astra took under an hour). Just test it on queries the agent never saw, against the embedding model you'd otherwise use.

And when a leaderboard number looks too good, ask whether the system saw the test set, how strong its baseline was, and whether it trained on labels the baseline didn't get.
