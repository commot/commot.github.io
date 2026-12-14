---
layout: post
title: "Banning the Multi-stage Dockerfile"
date: 2026-12-14 09:00:00 +1100
categories: [platform-engineering]
---

Hope you liked the clickbait title.

Look to your left, look to your right—the multi-stage Dockerfile is still the gold standard taught in almost every course and tutorial. And honestly? They’re great. On paper, a multi-stage Dockerfile is a thing of beauty: a complete, self-contained record from source code to final artifact, with reusable stages that work the exact same way on your machine as they do on mine.

What’s not to love?

Well, as soon as you open up multi-stage Dockerfiles across dozens of consumer repositories in an enterprise, you don't get container nirvana. You get CI hell.

## The Hidden Cost: CI Hell

When the entire build, test, and package lifecycle gets shoved inside a `Dockerfile`, your CI/CD pipeline loses visibility into what’s actually happening.

Want to run a SAST scan, publish unit test results, or capture code coverage in your pipeline? Now you’re either duplicating the build outside the container (defeating the whole point) or rigging up fragile workarounds to extract artifacts out of intermediate Docker stages. Hope you enjoy maintaining custom instrumentation for every single repo.

And then there’s governance. Trying to lint and enforce security policies across dozens of bespoke, 80-line multi-stage Dockerfiles is a nightmare. You end up writing increasingly complex linting rules just to figure out which `FROM` statement is the build environment and which one is actually shipping to production.

## The Way Forward: Shift Left the Multi-stage

When you hit this wall, the usual industry advice is to reach for Cloud Native Buildpacks. They work great if you have a massive platform org or a heavily standardized, single-language estate. If you’re a small platform team wrangling a messy polyglot environment behind private registries and CI gates? Maintaining custom builders, debugging opaque lifecycle failures, and still having to duplicate builds for SAST and test reports just isn't going to fly.

The actual way forward is simpler: **shift the multi-stage pattern left.**

Leave the complex multi-stage Dockerfiles to the people who actually want to maintain them—the platform team. Instead of using multi-stage builds to compile applications, use them to organize, version, and maintain your **golden images**.

In this model, the platform team owns a central repository with a clear multi-stage Dockerfile that produces a matched set of golden containers: **Build**, **Dev**, and **Runtime**. Each stage has one job:

*   **Build** is the CI workhorse. It contains the SDKs, compilers, organization certificates, internal tooling, and dependencies required to run CI tasks and build, test, and package the application.
*   **Dev** powers local DevContainers and the developer inner loop. It can add interactive tools—such as Git, shell utilities, and editor helpers—on top of the build foundation, without bloating the CI builder with tools CI does not need.
*   **Runtime** starts from a minimal production base and contains only the published application and the dependencies required to run it. Strip out everything else: no SDK, compiler, package manager, or kitchen sync.

> **WARNING:** Lack of SHA pinning might trigger some audiences.

```dockerfile
# Platform Team's Golden Image Repo
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
# Add org certs, internal tooling, and dependencies required for CI and builds

FROM build AS dev
# Add interactive tools (git, shell utilities, editor helpers) for DevContainers

FROM mcr.microsoft.com/dotnet/aspnet:8.0-chiseled AS runtime
# Minimal hardened production base; no SDK or build toolchain
```

From there, your CI/CD pipeline (whether Azure DevOps or GitHub Actions) executes its build, test, and scan tasks *inside* the golden builder container. You still get environment and architecture parity, but your native CI tasks work out of the box. Once the artifact is built and tested, it gets dropped into a dead-simple, single-stage runtime Dockerfile in the application repo (don't hate me! Wrangling non-root users and workspace mounts from CI steps into the runtime image isn't always dead-simple, but it's only a few angry keyboard taps away!):

```dockerfile
# Application Repo (Single-stage Runtime)
FROM registry.internal/golden/dotnet-runtime:8.0
WORKDIR /app
COPY ./publish .
ENTRYPOINT ["dotnet", "MyService.dll"]
```

## The Benefits

*   **One source of truth for the fleet:** Golden containers live in one place with a clear lineage across build, dev, and runtime. The platform team owns them, maintains them, and knows *exactly* what is running in production.
*   **Effortless linting and security:** Because application repos only contain a thin runtime Dockerfile targeting a slim or distroless base image, linting becomes trivial. You’re only checking for deviations in a 5-line file.
*   **App teams don't need to be Docker experts:** Non-root users, hardened defaults, and minimal footprints are baked into every runtime image by default. Developers can focus on shipping features instead of fighting `Dockerfile` syntax.
*   **Native CI just works:** SAST, test reporting, and security gates in Azure DevOps and GitHub Actions run cleanly without weird Docker-in-Docker hacks or per-repo instrumentation.

## The Trade-offs (Let’s Be Honest)

No platform decision is free, and this one comes with real trade-offs:

*   **The Dockerfile is no longer an end-to-end local build:** You lose the ability for a developer to clone a repo, run `docker build`, and get a full build-to-prod run on their laptop. *Wait—how often do engineers in an enterprise actually do that?* From my sample size of teams I’ve asked: zero. Not a single one was running the multi-stage build locally anyway. So why pay the CI tax for a workflow nobody uses?
*   **Another layer of abstraction:** Hiding the build plumbing can deskill engineers on container fundamentals and shifts more ownership onto the platform team.
*   **Builder image configuration:** Running CI jobs inside your golden builder isn't completely zero-effort. You still have to configure and maintain those images to meet your CI runner's baseline requirements—like compatible libraries for the agent and clean non-root workspace permissions.
*   **Package friction:** When an app team needs a new OS package or tool in the builder image, they can’t just add an `apt-get` line to their repo—they have to wait on the platform team. The fix here is cultural and architectural: either allow teams to cleanly extend your builder images, or build an inner-source model where app teams feel comfortable opening PRs directly to the golden image repo.

## When Does Multi-stage Actually Make Sense?

There *are* cases where a multi-stage Dockerfile still makes sense—mainly with interpreted languages (like Python or Ruby). Because tests and SAST can run directly against the source code and lockfiles without a heavy upfront compilation step, you don't need extra CI instrumentation and can let the Dockerfile handle the end-to-end build with much less friction.

**A word of warning, though:** the moment you start handing out escape hatches early, you will never stop. Every team will convince themselves they are the special case.

Save the exceptions for the genuine edge cases. For everyone else? Ban the multi-stage.

---

*Opinions are my own and do not represent the views of my employer.*