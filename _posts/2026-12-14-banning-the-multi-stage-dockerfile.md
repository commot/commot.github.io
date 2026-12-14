---
layout: post
title: "Banning the Multi-stage Dockerfile"
date: 2026-12-14 09:00:00 +1100
categories: [platform-engineering]
---

Multi-stage Dockerfiles are often presented as the default answer to building smaller, safer container images. In practice, they can hide build complexity and push important supply-chain decisions into a pattern every team interprets differently.

This article starts a discussion from the platform trenches: when multi-stage builds help, when they create more risk than they remove, and what a platform team might standardize instead.
