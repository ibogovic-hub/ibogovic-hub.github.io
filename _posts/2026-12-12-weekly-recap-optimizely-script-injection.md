---
title: "Weekly recap: a poisoned A/B testing script, a busy KEV week and AI-shaped layoffs"
tags: Security
---

I'm Ivan Bogović. I've spent more than 15 years working in networks, security and infrastructure, and these days I manage an engineering team. Most mornings I build a small tool and test it properly before it goes on bogovic.dev. Here is what I'd want an IT manager or security lead to know from this week.

## The story of the week

This week's story is about third-party JavaScript. Researchers reported that attackers had injected malicious code into scripts served by Optimizely, the A/B testing and experimentation platform. Scott Helme of Report URI told [Newsweek](https://www.newsweek.com/cyber-attack-websites-affected-12725863) that they found at least 188 infected Optimizely projects across 178 organisations, including the BBC, CNN, Zoom, HSBC, Salesforce and Equifax. He described what the code could do: steal payment card details, swap cryptocurrency wallet addresses, capture cookies and screenshots, and redirect older iPhones and iPads to an exploit kit.

Optimizely's statement says it identified the incident on 16 November 2026. An unauthorised party had exploited a vulnerability in Optimizely Experimentation to add malicious JavaScript to some customer projects. The company says the vulnerability is fixed and the injected code has been removed. It also reported thousands of attempts to guess employee email addresses before the attacker got in. Salesforce published a [security advisory](https://status.salesforce.com/generalmessages/20000274) and disabled Optimizely scripts across its preview and production instances. Equifax told Newsweek it had stopped using Optimizely. Helme made a careful point: the 178 organisations are potentially affected websites, not 178 confirmed breaches.

I think this matters more than the usual breach of the week because none of these companies were breached in the normal sense. Their servers, pipelines and code reviews may all have been fine. They had added a `<script src>` tag pointing at someone else's infrastructure, and that vendor's code runs in the customer's browser with the same access as the company's own code. Most organisations treat a tag like that as marketing tooling rather than a production dependency. In many companies the people who add these tags are not engineers and never open a change ticket.

There is a governance problem here as well. Ask most security teams how many third-party scripts run on their checkout or login pages and you get a long pause. Then someone opens the browser dev tools. Experimentation platforms make this worse because they exist to change page behaviour without a deploy. Skipping the deploy is the feature marketing pays for, and it is also what made this attack possible.

Here is what I would do on Monday:

- **Build the inventory.** List every external script domain loaded on your public sites, starting with login, checkout and account pages. A headless browser crawl or your CSP report logs will give you the list faster than asking each team.
- **Ask who owns each script.** Every script needs a named owner and a business reason. If nobody claims it, remove it.
- **Keep third-party scripts off sensitive pages.** Experiments rarely need to run on the payment form. Use page-level rules so that tag managers and testing tools never load there.
- **Use CSP in report-only mode first.** A Content Security Policy with a reporting endpoint shows you what actually loads before you start blocking anything. Subresource Integrity helps with static vendor files, but it does not work for scripts that change on purpose, and an A/B testing script changes on purpose.
- **Change how vendor reviews work.** The vendor questionnaire should ask how the provider protects its ability to push code to your users. Ask how employee accounts are protected, given that this attack started with guessed employee addresses.

This incident will become a regular example in supply chain discussions, alongside package repositories and build systems. Code your users run is part of your attack surface, wherever it was served from.

## Security

**A heavy week for KEV additions.** On 9 December CISA [added six vulnerabilities](https://www.cisa.gov/news-events/alerts/2026/12/09/cisa-adds-six-known-exploited-vulnerabilities-catalog) to the Known Exploited Vulnerabilities catalog, including a .NET Framework code injection flaw. A [separate addition](https://www.cisa.gov/news-events/alerts/2026/12/07/cisa-adds-one-known-exploited-vulnerability-catalog) covered a Microsoft Exchange Server cross-site scripting bug. On-prem Exchange keeps appearing in this catalogue. If you still run it, you need a patch plan with dates, not just a migration roadmap.

**A water utility tests NIS2 reporting in public.** EPAL, Lisbon's water utility, confirmed a cyberattack on 8 December. Water supply was not affected. [This write-up](https://ampyxcyber.com/blog/epal-cyberattack-nis2-reporting) compares what has been confirmed with the early-warning and notification steps NIS2 requires. It is worth reading next to your own incident runbook. The NIS2 deadlines are short, so you need to know in advance who submits the report and from which system, in case your primary systems are down.

**Vendor-held marketing data keeps leaking.** Newsweek also reported that a ransomware group published about 16,000 email addresses, phone numbers and account IDs belonging to customers of JPMorgan Chase's invitation-only Reserve card. The bank said attackers had accessed marketing data held by vendors. This has the same root cause as the main story: data and code you hand to a vendor are still your exposure.

## Management

**Layoffs, with AI named as the reason.** [InformationWeek's tracker](https://www.informationweek.com/it-staffing-careers/2026-tech-company-layoffs), updated 8 December, notes that tech layoffs in 2026 have already exceeded the 2025 total, and that AI is frequently given as the reason. [Quartz lists 15 companies](https://qz.com/companies-cutting-most-jobs) that have explicitly linked cuts to AI. My view as a manager: if you can't name the specific tasks the AI tool now does, "AI" in the announcement probably means a budget decision. Your remaining team will be able to tell.

**The cost of rehiring.** On a [CIO.com podcast](https://www.cio.com/podcast/2077867/tech-layoffs-continue-while-ai-prevents-them-from-getting-new-jobs-quickly.html), the discussion covers how AI-driven screening slows re-employment for people who were laid off. If you hire, look at your own funnel. Filters tuned on keywords will reject the experienced operators you say you can't find.

**Hiring for communication.** The same InformationWeek piece says the skills IT teams most need are versatility and the ability to explain the business outcome of a technology investment. The Optimizely incident shows why. Telling marketing that its favourite tool is now a security dependency is mostly a communication problem, not a technical one.

## From my bench

This week's challenges went from automation tooling, through leadership and security, to a Friday packaging exercise. That last one was a firewall config drift kit: an Ansible playbook that pulls FortiGate and Cisco configs, plus a Python diff against a git baseline that produces a readable report. On the product side I worked on an Entra app registration audit and an automation ROI calculator. Neither is ready to link yet.
