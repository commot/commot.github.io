---
layout: post
title: "The Border Is a Bit Broader"
date: 2026-12-15 00:00:00 +1100
categories: [platform-engineering]
---

What is the border of your environment? Your perimeter firewalls? Your WAF? How many entry points are there truly into your environment?

If your mental model of "the perimeter" still looks like a network diagram from ten years ago, you're missing most of the picture. The border isn't a neat line around a network anymore: a single firewall rule giving a CI runner access to a repository can open a floodgate of packages and artifacts no one was prepared to govern. And if cloud egress isn't explicitly governed, a workload or team can create its own route out—bypassing the controls you assumed defined the perimeter. In modern software delivery, a healthy supply chain is essential to a happy life, because we are pulling external software across our borders constantly.

Container images, OS packages, CLIs, language libraries. You name it, someone is pulling it, no matter what your security policy says on paper. And we've just poured fuel on that fire with AI. We are now squarely in the era of *"Hey Mr. AI, I need this working, find a way to install it,"* or worse, Mr. AI deciding on its own to pull down a package or script just to run something else.

The border of your environment is so much broader than most teams realise, and your supply chain touches far more surfaces than it ever used to.

## "Not Malicious" Isn't the Same as "Belongs Here"

Right now, most organisations are so hung up on raw CVE ratings and exploitability scores that they rarely stop to ask a basic question: does that vulnerability or exploitability even apply to this use case?

By obsessing over static severity ratings in a vacuum, teams miss the bigger picture of what is actually crossing their borders and where it lands. Context matters. A package that has no business being on your production Kubernetes cluster adds just as much risk, if not more, than a critical vulnerability running inside an ephemeral container on a CI runner.

A container image or CLI tool might have no malware and no high or critical vulnerabilities today. That still does not mean it belongs in your fleet. You have to ask:

*   **Where is this actually being deployed?** Does a production runtime image on Kubernetes really need `curl`, `apt`, or a full compiler toolchain sitting inside it?
*   **What is the blast radius and lifecycle?** A critical flaw in a short-lived build container that gets torn down after two minutes has a very different risk profile than an unnecessary tool sitting permanently in production. If an attacker gets a foothold in that pod, what capabilities did we just hand them for free?

Security is not just blocking known bad or chasing high and critical vulnerabilities blindly. It is being intentional about what you allow through the door, and understanding the context of where it runs.

## The Laptop vs. Container Blind Spot

Here is the irony I see everywhere: organisations will lock down end-user laptops to the extreme. Strict endpoint management, blocked admin rights, approved software catalogues. You can't even install a browser extension without a ticket.

Yet those exact same organisations have almost no control over what gets pulled into a container image, a CI runner, or a local DevContainer. I can't install a CLI on my corporate laptop, but I can pull an unvetted base image, `exec` into a container, and do my thing without anyone blinking.

We're deadbolting the front door while leaving the loading dock wide open.

## Don't Blindly Trust Curation

When organisations finally wake up to container and package sprawl, the default move is often to switch on an automated curation process in front of their artifact registry and call it solved.

Blindly trusting curation is not a strategy. Most curation gates simply automate the exact same CVE and malware checks we already talked about. They do not understand your architecture, and they will not stop someone from pulling a technically "clean" tool into an environment where it has no business running.

Instead of treating curation as a silver bullet, you have to actively control **who** can pull and **where** they can pull from:

*   **Control where they pull from:** Govern software ingress by enforcing strict network egress rules and registry policies so developers, CI runners, and clusters cannot bypass your internal registries and fetch directly from the public internet. Separate your internal repositories by trust level so a package allowed into a build cache is not automatically pullable by production.
*   **Control who can pull:** Scope access tightly by identity and workload. Your local dev environments, CI pipelines, and production clusters do not all need access to the same upstream proxies. Only trusted build pipelines should be pulling from external caches, while production clusters should only pull verified, immutable artifacts from a locked-down internal repository.

## Treating the Whole Supply Chain as Your Perimeter

If you want to actually secure modern delivery, you have to stop treating the supply chain as a single checkpoint right before production. Your border exists everywhere external code enters your ecosystem:

1.  **The developer workstation and AI sandbox:** Where local tools, MCP servers, and AI-assisted installs happen.
2.  **The CI/CD pipeline:** Where ephemeral build containers pull dependencies at machine speed.
3.  **The artifact registry:** Your actual front gate for base images, OS packages, and third-party libraries, backed by strict controls on who can pull and from where.
4.  **Production runtime:** Where minimal, hardened images should strip away everything an application doesn't strictly need to run.

It's time to think through the full supply chain: every border, every internal user (human or AI), and every step from laptop to production. Because if you aren't controlling what crosses those borders, someone (or something) else is.

## One Last Note on Severity vs. Risk

If anyone from security is listening, junior, mid, or senior, please, please, please realise this: **a high or critical vulnerability is not automatically a high risk.**

A high risk is a vulnerability sitting in a position where it can actually be exploited and where it genuinely adds to your attack surface. Context is, and will always be, king. If you blindly prioritise every high and critical vulnerability that walks through the door without looking at where it runs or how it can be reached, you will burn out your engineers and destroy trust with your app teams.

In a modern world where AI is actively probing and attacking perimeters at machine speed, chasing every raw vulnerability rating is a losing game. If we keep prioritising every vulnerability in isolation rather than fully understanding and controlling our end-to-end supply chain, we have already lost.

---

*Opinions are my own and do not represent the views of my employer.*
