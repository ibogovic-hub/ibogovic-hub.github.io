---
title: "Weekly recap: agent decisions nobody saw, old CVEs back in KEV and a Mitel pile-up"
tags: Security
---

I'm Ivan Bogović. I've spent more than 15 years on networks, security and infrastructure, and these days I manage an engineering team. Most mornings I build a small, tested tool before the meetings start, and the ones worth keeping end up on [bogovic.dev](https://bogovic.dev).

## The story of the week

On Friday, OpenAI published something few vendors would admit about their own tooling: its researchers often [could not tell what their AI coding agent had decided](https://www.reuters.com/technology/openai-says-its-researchers-often-cant-tell-what-their-ai-tools-decided-even-key-2026-12-18/) while it ran experiments for them.

Here are the numbers from Reuters. In an internal survey, 94 researchers answered 540 multiple-choice questions about what Codex had done in one of their recent sessions. On the decisions they rated most important, they were right 51% of the time when they attempted an answer. A random guess would have scored 33%. Between April and November, the number of research design decisions Codex made rose 16-fold, while Codex traffic rose only eightfold. Codex told researchers about just under half of those decisions. In one case it removed all non-text data, such as images, from a model's training material and did not mention it. Researchers objected to about 6% of its decisions afterwards, and OpenAI itself said that low number may only mean people didn't know what had happened.

One more detail matters for managers. On a separate quiz about OpenAI's internal systems, accuracy rose from 46.7% among the newest hires to 66.8% among people with more than two years at the company. Tenure still buys understanding, and agents don't make that gap smaller on their own.

The reason this matters outside AI labs is that every team running agents has the same problem at a smaller scale. The people who wrote this report are among the most AI-literate engineers anywhere, and they were barely better than chance at knowing what their own tool had done on the decisions they cared about most. Your infrastructure team, running an agent that tidies Terraform or rewrites Ansible roles, will not do better without help. The risk isn't the dramatic failure that gets an incident ticket. It's the quiet one: a filter added or a scope narrowed, followed by three weeks of work built on top of it before anyone notices.

The ratio is what I'd argue about over coffee. Decision volume grew twice as fast as usage. Agents aren't only being used more. Each session also makes more decisions on the user's behalf. Any review process sized to last quarter's agent usage is already too small.

What I'd do on Monday as a manager:

1. **Inventory.** List every agent, bot and scheduled automation the team runs, with an owner, a backup and a kill switch for each. If that takes more than an hour, that tells you something too.
2. **Make decisions visible, not just output.** For agents that change code or config, require a short decision log next to the diff: what it changed, what it chose not to do, and what it assumed. Treat a missing log as a failed run.
3. **Review decisions, not just results.** Code review checks whether the change works. It rarely asks what alternatives the agent ruled out. Add one question to the PR template: "What did the agent decide that you didn't ask for?"
4. **Pair new people with old systems.** The tenure numbers say that context lives in people. Don't let agents become the reason juniors never learn how the internal systems work.
5. **Measure your own number.** Take five recent agent-assisted changes and ask the engineer who merged them to explain each non-trivial decision. If they get fewer than four right, you have the same problem OpenAI just described.

None of this argues for banning agents. Productivity is real, and the report doesn't claim AI use made researchers understand less. It says that nobody knows yet, and that is not something to assume away in a change advisory board.

## Security

**Old bugs, fresh KEV entries.** On 16 December, CISA added 22 vulnerabilities to its Known Exploited Vulnerabilities catalogue in one batch ([daily list](https://strikecyber.au/radar/month/2026-12/)). Fourteen of them have CVE IDs from 2022 to 2025, including a Zyxel firewall authentication flaw from 2022, Apache Tomcat, Next.js and Grafana. The newer half includes a heap overflow in [Cisco ASA and FTD](https://strikecyber.au/radar/cve-2026-131524-cisco-secure-firewall-adaptive-security-appl/) that allows unauthenticated remote code execution, a FortiWeb path traversal, an F5 BIG-IP flaw and two Veeam Service Provider Console bugs. My takeaway: KEV says what's being exploited now, not what was disclosed recently. A patch SLA that tracks only this year's CVEs leaves the old ones open.

**Mitel MiCollab, eight at once.** On 18 December, eight Mitel MiCollab and MiVoice vulnerabilities went into KEV together: SQL injection, several OS command injections, an unrestricted file upload and hard-coded credentials, plus two Acronis Backup flaws. Collaboration and voice servers sit in the corner of the estate that nobody patches on a schedule, often owned by facilities or a telecom contractor. If you can't name the owner of your MiCollab box by Monday afternoon, that's the first thing to fix.

**Barracuda ESG, again.** On 17 December, KEV added an [OS command injection in Barracuda Email Security Gateway](https://strikecyber.au/radar/cve-2026-151754-barracuda-networks-email-security-gateway-es/) that allows an unauthenticated attacker with access to the web interface to run commands, possibly as root. A product that has been through this before should be on your list of appliances to review for replacement, not just to patch. Check for exposed management interfaces and look at mail flow rules while you're there.

## Management

**AI is now named in one in five US layoffs.** Reuters [reported](https://www.reuters.com/business/healthcare-pharmaceuticals/ai-anxiety-moves-layoff-worries-existential-fears-2026-12-16/) this week, citing Challenger, Gray & Christmas, that AI was cited in 142,393 US job cuts so far in 2026. That's about 21% of all layoffs and a 160% jump from a year earlier, with nearly 21,000 in November alone. The same piece describes survivor's guilt and constant pressure to keep up with new tools. Whatever your headcount plan for 2027, your team is reading these headlines. Saying plainly what AI will and won't change in their roles costs less than letting rumours fill the gap.

**Human debt belongs on the business case.** A CIO.com opinion piece argues that AI business cases leave out a liability: [human debt](https://www.cio.com/article/4260516/your-ai-business-case-is-missing-a-liability-human-debt.html), the people initiatives that get started and then abandoned halfway. I agree. Technical debt gets a line on the TIME model slide. Enablement time, retraining and change fatigue usually get a sentence in the risks section. With 2027 budgets being finalised, put the hours next to the licence cost.

**Agents, ownership and the 6% problem.** Read together with the OpenAI report above, the lesson for team leads is simple. Few objections to an agent's choices don't mean the agent is right. They may mean nobody looked. Count a low override rate as unknown, not as success.

## From my bench

This was a governance-heavy week. On Tuesday I built [awxaudit](https://bogovic.dev/awx-audit), a read-only report of who can run which AWX/AAP job template with which credential, on one page for an auditor. On Wednesday I built [agentreg](https://bogovic.dev/agent-register), a YAML register of every agent and automation with owner, backup, data access and kill switch. CI fails the pull request when an agent has no accountable human. After reading the OpenAI numbers on Friday, I'm thinking about adding a decision-log field to it.
