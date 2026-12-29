---
title: Recovering from a storage failure on Kubernetes without losing data
date: 2026-12-30
draft: true
summary: Working through a live storage-layer incident, then turning it into a repeatable migration to durable storage classes.
tags: [Kubernetes, ECK, Storage, Incident response]
---

When the storage under a cluster fails, the first job is stopping the damage and the second is making sure it can't happen the same way again. This is what I learned doing both: the live remediation, and the zero-data-loss migration to durable storage classes that followed.

## What went wrong

## Stabilising the cluster

## Planning a migration with no data loss

## The recovery pattern I'd reuse
