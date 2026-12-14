---
layout: post
title: "The Border Is a Bit Broader"
date: 2026-12-15 00:00:00 +1100
categories: [platform-engineering]
---

What is the border of your environment? Your perimeter firewalls? Your WAF? How many entry points are there truly into your environment?

If your mental model of "the perimeter" still looks like a network diagram from ten years ago, you're missing most of the picture. The border is wider than that diagram suggests, and it can be perforated with surprising ease. A firewall rule that lets a CI runner reach a repository, or an egress route opened for a workload, may look like a narrow exception. But those paths can carry software into developer environments, CI jobs, and production, whether that software was explicitly approved or slipped through a gap no one thought was a problem.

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

## Set Rules for What Crosses

Before writing rules, understand your risk appetite and what is already in the environment. Map the repositories, registries, packages, and routes people and workloads actually depend on, and identify where those artifacts end up. Work from that detail upward, then tighten controls in steps with the teams who rely on them. A top-down policy built on assumptions can break builds and services, and no one will thank you for that.

Be explicit about which repositories and registries your organisation trusts. Decide what should be mirrored internally, which sources developers and build systems may use, and what must never be pulled directly into production. Make approved mirrors the normal path, and require teams to justify new sources or packages instead of letting every developer, pipeline, or AI tool install whatever it finds.

You cannot govern what you cannot see. Track what is being pulled, from which source, by which identity, and where it is used. Record enough provenance to trace an artifact from its upstream source through the build and into the runtime. A package that is acceptable in a disposable development environment is not automatically acceptable in a production image.

Trust the infrastructure as carefully as the software. Some environments, especially shared or externally managed CI runners, should be treated as low trust. Keep runners ephemeral, isolate them from production networks and credentials, restrict their egress, and monitor their activity. Treat anything they produce as untrusted until it has been checked and deliberately promoted. If low-trust infrastructure is not recognised and contained as such, it becomes another hole in the perimeter.

## Treating the Whole Supply Chain as Your Perimeter

If you want to actually secure modern delivery, you have to stop treating the supply chain as a single checkpoint right before production. Your border exists everywhere external code enters your ecosystem:

1.  **The developer workstation and AI sandbox:** Where local tools, MCP servers, and AI-assisted installs happen.
2.  **The CI/CD pipeline:** Where ephemeral build containers pull dependencies at machine speed.
3.  **The artifact registry:** Your actual front gate for base images, OS packages, and third-party libraries, backed by strict controls on who can pull and from where.
4.  **Production runtime:** Where minimal, hardened images should strip away everything an application doesn't strictly need to run.

Follow the chain from laptop to production, including every human or AI actor and every boundary software crosses. That visibility matters for another reason: only when you know what entered, where it runs, and what it can reach can you judge what a vulnerability finding means in practice.

## Understand the Actual Risk in Your Supply Chain

A vulnerability score is a useful starting point, but it can't tell you the whole story. Is the affected package even in your environment? Where does it run, and what can it reach? The same flaw can mean very different things in a short-lived CI runner and in a production service. And don't assume "non-prod" means harmless. A dev system might still have valuable credentials or access to your source code and build systems.

This is where environmental context helps. Our FIRST overlords and masters of CVSS recommend adding it to the score. The spec doesn't require it, but from a platform and app perspective, I say it should be non-negotiable. If that context is left undefined, it doesn't mean someone checked your environment and decided the risk was low. It means the score doesn't include it.

And no, this isn't just a production versus non-production checkbox. Look at what's actually there, how it's exposed, what protections are in place, and what could happen if it were compromised. Even if it was, how confident are you of your environment segregation? Security, platform, and app teams each know different parts of that story, so talk it through. Pinging someone with "fix this" isn't helpful without a conversation about the actual risk and the options. Chasing every high or critical finding like it's the same emergency will burn people out and bury the issues that matter most. Know what's in your chain, understand the real risk, and prioritize from there.

---

*Opinions are my own and do not represent the views of my employer.*
