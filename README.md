# Claude Certification Roadmap

A free, practical map of Anthropic's Claude certifications: which exam fits you, the free official courses to take for each one, free practice resources, and a one-week study sprint.

Maintained by **Silla Mulandi** ([Upeo Labs](https://upeolabs.com), a Claude Partner Network member). I passed the Claude Certified Associate (CCAO-F) with 752 after scoring 0% on the prompting objective. The exam rewards judgment, and judgment is learnable.

> **Links verified: 13 December 2026.** Exams and courses change. If a link breaks or a guide is updated, open an issue or a pull request.

---

## 1. Pick your exam

| Exam | Code | Best for | Technical? |
|---|---|---|---|
| Claude Certified Associate – Foundations | **CCAO-F** | Analysts, managers, marketers, operations and consulting staff who use Claude at work | No coding |
| Claude Certified Developer – Foundations | **CCDV-F** | Engineers building applications, integrations and agents on Claude | Yes |
| Claude Certified Architect – Foundations | **CCAR-F** | Solution architects designing production systems with Claude | Yes (widely reported as the hardest Foundations exam) |
| Claude Certified Architect – Professional | **CCAR-P** | Senior architects owning integration, governance and lifecycle at enterprise scale | Yes |
| Claude Certified Developer – Professional | **CCDV-P** | Engineers running Claude agents and workflows in production | Yes |

**Who can sit the exams:** the exams are offered through the Claude Partner Network. You register with a work email from an organization in the network. If your employer isn't a member yet, ask whoever runs your technology partnerships; joining is free for organizations bringing Claude to market.

**CCAO-F at a glance (exam guide v1.1, in effect from 7 Dec 2026):** 70 questions, 120 minutes, scaled pass mark 720 of 1000. Six areas: task definition & prompting (15%), output evaluation & quality control (20%), capability, model & context selection (15%), workflow design & integration (18%), configuration & knowledge management (15%), responsible use, data protection & governance (17%).

Always check the current official exam guide for your exam before you study. Weights and formats change.

---

## 2. Free official courses (Anthropic Academy)

All of these are free at [anthropic.skilljar.com](https://anthropic.skilljar.com/). The mapping to exams is my recommendation, not Anthropic's.

### CCAO-F (Associate)
- [Claude 101](https://anthropic.skilljar.com/claude-101): core features for everyday work. Start here.
- [AI Fluency: Framework & Foundations](https://anthropic.skilljar.com/ai-fluency-framework-foundations): the 4Ds (Delegation, Description, Discernment, Diligence). The base of the whole exam.
- [AI Capabilities and Limitations](https://anthropic.skilljar.com/ai-capabilities-and-limitations): when to trust output and when to check it.
- [Introduction to Claude Cowork](https://anthropic.skilljar.com/introduction-to-claude-cowork): working alongside Claude on real files.
- [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills): reusable instructions, useful for the configuration area.

### CCDV-F (Developer)
- [Claude Platform 101](https://anthropic.skilljar.com/claude-platform-101)
- [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)
- [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol)
- [Claude Code 101](https://anthropic.skilljar.com/claude-code-101)
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action)

### CCAR-F (Architect)
- Everything in the Developer list, plus:
- [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)
- [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents)
- [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills)

### CCAR-P (Architect, Professional)
- Everything in the Architect list, plus:
- [Deploying Claude Enterprise with Confidence](https://anthropic.skilljar.com/deploying-claude-enterprise-with-confidence)
- [Claude with Amazon Bedrock](https://anthropic.skilljar.com/claude-in-amazon-bedrock) or [Claude on Google Cloud](https://anthropic.skilljar.com/claude-with-google-vertex), for the platform your clients use

### CCDV-P (Developer, Professional)
- [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action): long, hands-off sessions, hooks, headless runs and verification
- [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents)
- [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)
- [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## 3. Free practice

| Resource | Exam | Notes |
|---|---|---|
| [Upeo Prep free check](https://prep.upeolabs.com/?utm_source=github&utm_medium=readme&utm_campaign=roadmap) | CCAO-F | 20 original scenario questions on the 7 Dec 2026 guide, a score for each of the six areas, explanations for every option. (Mine.) |
| [Tutorials Dojo free CCAO-F sampler](https://portal.tutorialsdojo.com/courses/free-claude-certified-associate-foundations-ccao-f-practice-exams-sampler/) | CCAO-F | 20 questions, timed and review modes. Check which guide version it follows. |
| [Tutorials Dojo free CCAR-F sampler](https://portal.tutorialsdojo.com/courses/free-claude-certified-architect-foundations-ccar-f-practice-exams-sampler/) | CCAR-F | 20 questions, timed and review modes. |
| [CyberSkill free CCAR-F mock](https://ccaf.cyberskill.world) | CCAR-F | Free, no login. |

Candidates also widely recommend Matthew Purcell's free practice sets and his honest review of all the exams (search his LinkedIn).

---

## 4. The one-week sprint (CCAO-F)

Most people can commit for a week, not a month. About an hour a day, no coding.

| Day | Focus | Do this |
|---|---|---|
| 1 | Baseline | Take a free practice check cold. Note your two weakest areas. |
| 2 | Checking the output (20%) | Ask Claude for a summary with sources. Check every figure against the source yourself. |
| 3 | Workflow design (18%) | Map one weekly process. Mark each step: AI does it, AI drafts and you check, or you keep it. |
| 4 | Responsible use & data (17%) | Write your team's three "never paste" rules. Review what your approved tools are. |
| 5 | Prompting + tools & models (15% + 15%) | Rewrite one real request with audience, format and one constraint that can't move. Pick a tool and model for three tasks and say why. |
| 6 | Setup & knowledge (15%) | Build one Project with clear instructions and one source of truth. Test it on five real cases. |
| 7 | Timed practice | Do a timed set at exam pace (about 1 min 43 s per question). Review every miss: why each wrong option is wrong. |

**Three study habits that work:**
1. **Answer before you look.** Cover the options, decide your answer, then reveal them. Recognizing an answer isn't the same as knowing it.
2. **Study your misses, not your hits.** Keep a list of every question you got wrong and redo it two days later.
3. **Train for the clock.** The v1.1 exams are long scenarios under time pressure. Practice untimed first, then timed.

---

## Want more?

- **Full CCAO-F revision desk** (140 original questions, two 70-question timed mocks, recall mode, missed-question queue), $15: [sillam.gumroad.com/l/qbjdw](https://sillam.gumroad.com/l/qbjdw)
- **Desks for CCAR-F, CCDV-F, CCAR-P and CCDV-P:** join the waitlist at [sillam.gumroad.com/l/yflemb](https://sillam.gumroad.com/l/yflemb)
- **YouTube:** [How I passed CCAO-F in 3 days, and the 2-week plan](https://www.youtube.com/watch?v=FhkerZ7NmtQ)

---

*Independent resource by Upeo Labs. Not affiliated with or endorsed by Anthropic. "Claude" and the certification names are Anthropic's. No real exam content appears here or in any linked Upeo material.*

Content licensed under [CC BY-NC 4.0](LICENSE): share and adapt with credit, not for commercial use.
