---
title: "Weekly recap: a big cloud outage, thin teams and a backup product in KEV"
tags: Security
---

I'm Ivan Bogović. I have spent more than 15 years in networks, security and infrastructure, and these days I lead an engineering team. Most mornings I build small, tested tools and write about them at bogovic.dev. This is my Saturday pass over the week.

## The story of the week

On Thursday a large Microsoft service outage left businesses and government agencies without services they depend on. Most of the coverage stuck to the usual questions: what broke, for how long, who was hit. Fast Company asked a less comfortable one. Its piece, [Microsoft's massive outage puts its AI-driven layoffs under scrutiny](https://www.fastcompany.com/91642223/microsofts-massive-outage-puts-its-ai-driven-layoffs-under-scrutiny), lists the year's headcount moves: buyout offers to 9,000 US employees in April, buyouts offered to 60,000 employees in four countries in October, and 4,800 layoffs in July. Over the same year, capital spending was projected at roughly $190 billion, much of it for AI and cloud.

The article says plainly that there is no evidence the workforce cuts or the AI spending caused Thursday's disruption. I'm repeating that because the story will get shared without it. It's also why I picked this as the story of the week. The interesting part isn't who to blame for one outage. It's a question every IT manager will be asked in a budget meeting next year: if we cut experienced people and lean on AI tooling, what happens to reliability?

My answer from running operations teams: you usually don't find out at the moment of the cut. You find out months later, during an incident at 02:00, when the one person who knew why that route map has a strange exception has already taken the package. Systems carry history. Some of that history is in documentation. Much of it is in people's heads: the old bug you work around, the vendor support contact who actually answers, the reason a failover test is never run on a Tuesday. A buyout program with a generous offer tends to attract exactly the senior people who can most easily leave, and they are often the ones holding that history.

None of this is an argument against AI tooling or against restructuring. I use AI assistance every day, and some teams really are overstaffed for the work they do now. My argument is about order. Capture the knowledge before you reduce the people who hold it, and measure whether recovery got worse after the change instead of assuming it didn't.

On Monday I would do four things.

First, name the single points of knowledge. For each critical service, ask the team who they would call at 02:00 if it broke in a way that isn't in the runbook. If the answer is one name, that's a risk on the register, not trivia.

Second, check the runbooks against reality. Pick two critical services and have someone who doesn't normally run them walk through recovery on paper. Where they get stuck is where the documentation has gaps.

Third, add a resilience check to any headcount or tooling change. Before a role is cut or an AI tool takes over part of a workflow, write down which incidents that role or workflow helped resolve in the last year, and who will handle them next.

Fourth, decide your own dependency posture. If your organisation stopped working on Thursday because one provider was down, the lesson isn't about Microsoft's staffing. It's about your own continuity plan. Which communication channel do you use when email and chat are down? Is it written down anywhere people can reach without email and chat?

Under NIS2 and DORA, "our provider was down" is not a complete answer to a regulator. Neither is "we cut the team that knew". Expect both questions.

## Security

**Acronis Backup in the KEV catalog.** On 3 December CISA [added CVE-2026-87887](https://www.cisa.gov/news-events/alerts/2026/12/03/cisa-adds-one-known-exploited-vulnerability-catalog), an incorrect authorization vulnerability in Acronis Backup, based on evidence of active exploitation. Ransomware operators target backup systems first, because a backup that still works is what lets a victim refuse to pay. If you run it, patch it this week and check who can reach its management interface. If the answer is "most of the LAN", change that too.

**A wide Qilin wave.** Breachsense's [December tracker](https://www.breachsense.com/breaches/) lists a long run of new Qilin victims published on 4 December alone: logistics firms, a regional bank, software houses, a biotech company and IT service providers across several continents. The spread across industries is the point. This is an operation working at volume, not a targeted campaign. Small and mid-sized software and IT service vendors on the list are also a supply-chain question for their customers.

**AI-assisted intrusion against an ISP.** Infosecurity Magazine reports that [CyberStrikeAI was used to compromise an ISP and reach customer data in minutes](https://www.infosecurity-magazine.com/news/cyberstrikeai-isp-customer-data/). I'm not going to add details beyond the headline. The direction is clear, though: the time between initial access and data access keeps shrinking. Detection and response metrics measured in hours are starting to look like a reporting format rather than a defence.

## Management

**AI-attributed layoffs at scale.** A [summary of 2026 tech job cuts](https://www.latintimes.com/ai-cited-us-tech-layoffs-2026-601307) puts the total above 206,000 for the year and cites Goldman Sachs estimating AI-attributed layoffs at major US employers at more than 16,000 a month. Whatever the exact figures are, "AI" is now a standard reason given in a layoff announcement. As a manager, I want a measurable productivity change behind that reason before it shows up in my own plan, not after.

**The rehire pattern.** The Fast Company piece links to earlier reporting on firms that replaced experienced roles with AI and then brought people back. Rehiring costs more than retaining: the people come back as contractors at higher rates, and the context that was lost doesn't come back with them. If you're under pressure to show savings, a slower, knowledge-first transition is easier to defend than a reversal twelve months later.

**Continuity is a management deliverable.** Thursday's outage is a good, cheap prompt for a tabletop exercise. Thirty minutes with the team: "Email, chat and the identity provider are down for six hours. Go." The gaps you find cost nothing to discover now and a lot to discover during the real thing.

## From my bench

This week's morning challenges covered automation tooling, a leadership exercise, a security build and a Friday "sellable output" session aimed at turning a small script into something someone else could run. Nothing new went live this week. The work went into hardening what's already there.
