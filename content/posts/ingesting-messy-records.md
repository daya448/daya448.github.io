---
title: What "just index it" misses when your records come in six formats
date: 2026-12-30
draft: true
summary: Fingerprinting, upserts, and mount-strategy trade-offs when unifying heterogeneous records into one searchable, deduplicated store.
tags: [Ingestion, Deduplication, Logstash]
---

Most ingestion designs assume the data arrives clean and in one shape. Mine arrived in half a dozen formats, with the same interaction often recorded more than once. Getting it into a single searchable, deduplicated store meant solving the parts the whiteboard version skips.

## The problem

## Fingerprinting and upserts

## Mount strategy trade-offs

## What I'd do again
