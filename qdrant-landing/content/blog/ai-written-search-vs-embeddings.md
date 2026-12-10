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

Embedding models cost money to run, and a keyword retriever is cheap and easy to debug, so a lot of teams would like that to be true. We reran it, then tested it on data Astra couldn't have seen and against the embedding models people use today.

## Reproducing the Gist's Result

SciFact asks a system to find the paper abstract that supports or refutes a scientific claim, and scores run from 0 to 1. The gist reported 0.756 for Astra's code, against 0.728 for CDE, an embedding model from October 2024.

We gave Astra the same setup: the corpus, 809 labeled training claims, and a scorer it could run on them. It couldn't use neural models or the network, or hard-code answers for particular queries.

In the gist, the agent could check its score on the test set while it worked, which makes it easy to overfit without noticing, so we ran it both ways. With test feedback, Astra hit 0.758, right on the gist's number. With the test set hidden until the end it got 0.762, so the peeking isn't where the score came from.

The score does move between runs. Two more runs with the test set hidden scored 0.762 again and 0.719, which puts the mean of the three at 0.748, still above CDE's 0.728.

## Has Astra Memorized SciFact?

SciFact has been public since 2020, so Astra has almost certainly read it. Asked with no tools which paper each test claim came from, it named the right one 37% of the time. We audited every program it wrote, and none had answers stored in it. A model that remembers a dataset can still guess which tricks will pay off on it, though.

To rule that out, we built a new set from biomedical papers published in November and December 2026. Each query is a sentence that cites one earlier paper, and the answer is that paper's abstract, which is also how SciFact was built.

On the new data, Astra's code beat BM25, the standard keyword baseline, by 0.06. That's the same margin it had on SciFact, so memory doesn't explain its score.

## Against Current Embedding Models

The gist's CDE number is the unsupervised version from the CDE paper, which was trained without any labeled data. That's an easy baseline and not a model you'd pick today, so we ran three current embedding models through the same test sets.

{{< chart id="coding-agent-retriever/ndcg" caption="Built from papers published after every model here was released." caption2="The benchmark from the gist." >}}

On the new data, every one of them beats Astra's code by 0.05 to 0.07, and none of those gaps are noise. That includes text-embedding-3-large, which is nine months older than CDE. The gist's baseline was just a weak one.

## Why the Code Gets as Far as It Does

Plain keyword search got this far mostly because the comparison is lopsided: Astra's code learned from SciFact's labels, and the embedding models never saw them.

Look inside Astra's best program and you'll find BM25, a list of hand-written biomedical synonyms, and a small ranker trained on those labels. When we swapped the trained weights for equal ones, it fell from 0.762 to 0.733, about level with CDE. A standard learning-to-rank setup we built on the same labels reached only 0.702. The other 0.06 comes from the domain knowledge Astra wrote into its code.

## Other Coding Agents

We gave two other coding agents the same setup. Claude Fable 5.2 came close to Astra on both datasets, while GLM-5.3 barely beat BM25.

## What We'd Do

If you're picking a retriever today, start with a strong current embedding model. On the data none of these systems had seen, each of the three beat every program the agents wrote, without any tuning.

If you have several hundred labeled queries in a specialized domain, an agent-written keyword retriever is a cheap thing to try. It took Astra under an hour. Test it on queries the agent never saw, against the embedding model you'd otherwise use.

When a leaderboard number looks too good, check whether the system saw the test set, how strong the baseline was, and whether it trained on labels the baseline never got. For the gist, the test set wasn't the problem. The weak baseline and the labels explain the rest.
