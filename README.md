![Team Leader: AI team collaboration, feedback, and experience](assets/cover.en.svg)

[English](README.md) · [繁體中文](README.zh-Hant.md) · [简体中文](README.zh-CN.md)

**Codex · Astra** | **v0.5.32** | **MIT**

[Install latest](#start) · [Update](#update) · [Use](#use) · [How it works](#loop) · [Supervision and iteration](#iteration) · [Feedback](#feedback)

**Team Leader is an AI team working method packaged as a Skill. It organizes work around your goal, corrects results through feedback, connects project leads directly, and brings experience into the next decision.**

You set the goal and important tradeoffs; the lead takes responsibility for coordination and delivery. When maintaining the Skill, its development lead can also follow actual use, find gaps between the design and execution, and organize improvements. The aim is to reduce progress chasing, message relaying, repeated explanations, and line-by-line checking.

## How it helps get the work done

- **Carry work through toward the goal.** Clarify each role's contribution, compare actual results with requirements, coordinate corrections, and check the revised result.
- **Connect the right project leads.** Coordinate specialists within a project and contact suitable existing leads in other projects. Exchange questions and context, then apply their contributions to the current task.
- **Build experience and use it again.** Keep the conditions, reasons, and results. Retrieve similar cases, compare conditions before adapting a method, and revise the experience when new results warrant it.
- **Follow use and improve the method.** The Skill's development lead combines user feedback with actual work, checks whether the rules are being carried out, organizes revisions, and follows the effect of the update.

Together, these arrangements support complete delivery across continuing projects, research, reports, and practical work. Simple tasks can remain solo. Cross-project communication and observation require host tools and appropriate access. Smoother use over time is a design goal; long-term effects still need evidence from real situations.

[Read the complete design article: collaboration, feedback, and experience](https://aidesign996.github.io/ai-practice/article-team-leader.html)

**Current formal release: [0.5.32](https://github.com/aidesign996/team-leader/releases/tag/team-leader-v0.5.32) · 2026-12-04.** Check the actual downstream result and any recovery path. The delivery clock includes intake, review and handoff. [Changes and upgrade notes](CHANGELOG.md).

<a id="start"></a>

## Install the latest release

Give this instruction to an AI tool with web and file access:

> Read https://github.com/aidesign996/team-leader, check the latest stable release at https://github.com/aidesign996/team-leader/releases/latest, and install its complete Team Leader Skill package. Tell me the version actually installed.

The host must support installing and reading Skills. Complete any required permissions or settings when prompted. Use the formal release ZIP, not the development branch or only `SKILL.md`.

<details>
<summary>Manual installation</summary>

1. Open the [latest formal release](https://github.com/aidesign996/team-leader/releases/latest). Under Assets, download `team-leader-VERSION.zip` and extract the complete `team-leader` folder.
2. Put it in your personal `~/.agents/skills/` or the project's `.agents/skills/`, preserving references, templates, and relative paths. Avoid an extra nested folder.
3. Select Team Leader or mention `$team-leader` in a project conversation. Confirm that it can read the version in `SKILL.md`; reopen the conversation or restart Codex if it is not discovered. Use the public ZIP for installation. Its 22 files are the 21 core Skill files plus the original MIT license at `team-leader/LICENSE`. The public manifest covers all 22.

</details>

<a id="update"></a>

## Already installed? Update it explicitly

**Publishing a release does not automatically update your installed Skill.**

> Check Team Leader's latest formal release. Back up the old package and custom changes, then update the complete Skill. Preserve project records, accepted decisions, and unfinished work. Check the installed version, have the existing lead adopt relevant changes, and continue toward the original goal.

Read the [change history](CHANGELOG.md) since your installed version, including impact and upgrade requirements. Compare custom changes before merging them. Installation and the rules actually adopted by a project are separate states; record adoption after migration.

### Upgrading from public 0.5.27

Public 0.5.27 users receive the changes from 0.5.28 through 0.5.32 in one update. The accepted 0.5.31 candidate is the parent of this release.

- **0.5.28 · Handoff.** Keep the existing lead and accepted decisions. A research-only stage limits what the lead may do now; a continuing assignment still carries responsibility for the project. A one-off review grants only the requested review.
- **0.5.29 · Workspace.** Locate the authoritative project root and the user’s entry point before creating or moving a workspace. Check host-controlled paths and protect uncommitted, untracked and important ignored files. Verify what packaging and sync tools collect.
- **0.5.30 · Time.** State the start, estimated range and finish times for the stage and overall delivery. Report a likely miss promptly and report the variance at the original upper bound. Unless the owner specifies otherwise, allow at most 20% of the original upper duration as a buffer. At the first applicable hard stop, stop and review before resuming. Retries retain the original clocks. Report actual elapsed time even on early delivery.
- **0.5.31 · Delivery.** Define the intended use and tradeoffs, choose a feasible method, produce the result, check the delivered version against that use, and hand it over with its state and editable source or recovery path. Compare relevant prior work with current conditions before reusing a method. Apply these steps proportionately in solo and team work.
- **0.5.32 · Check the handoff.** Start timing with the first substantive reading and include review and handoff. Bound long calls where the host supports it and report any late return. At a decision point, check whether the conditions behind an earlier method still hold. If a generator breaks, test the recovery path through the output the user will actually use. Identify any required professional sign-off separately. Check available usage and documented model/tool capabilities before committing more resources.

<a id="use"></a>

## Hand over the project in one sentence

Select Team Leader or mention `$team-leader` in your project conversation, then say:

> Please take responsibility for this and keep it moving. Retain useful experience as we go; when something similar comes up, look it up and consider how to use it.

The lead should recover the goal, existing context, and unfinished work, then arrange the next step. It asks for essential missing requirements while you focus on making the result better.

<a id="coordination"></a>

**Reuse an appropriate existing professional owner, including a lead in another project.**

Cross-project work requires communication tools and access to the necessary materials. When a new team is needed, ask: “Please establish the complete team for this project and coordinate its work.” With authorization, establish six visible responsibilities and activate those needed for each task. Suitable solo work can deliver a complete result; existing professional ownership remains in place.

<a id="loop"></a>

## Two kinds of feedback: correction and experience

The design draws on feedback in *Thinking in Systems*. The two loops have different roles:

- **Balancing feedback checks results against the goal.** The lead identifies gaps, coordinates specialist corrections, and checks the updated result.
- **Reinforcing feedback supports further learning from experience.** Accumulated experience informs refinement and validation; newly established useful experience adds to that accumulation. Filtering and revision matter, since mistaken interpretations can also be reinforced.

<p align="center"><img src="assets/loop.en.png" width="470" alt="Balancing feedback: the lead compares goals and results, coordinates specialist corrections, and checks again."></p>

The diagram above shows balancing feedback: it helps close the gap between the goal and the result.

<p align="center"><img src="assets/reinforcing.en.png" width="470" alt="R: accumulated experience feeds directly into refinement and validation, adding useful experience to the stock."></p>

The reinforcing loop above serves a different purpose: accumulated experience informs refinement and validation, and newly established useful experience adds to that accumulation. Both are working-method concepts, not a calibrated system dynamics model or a claim of automatic capability growth.

Early work can explore alternatives before selecting an implementation against goals and constraints. The lead needs to inspect real outputs; a completion report alone cannot establish that the goal has been met.

<a id="experience"></a>

## Let experience inform the next decision

### Compare conditions before choosing an approach

Start a new task by recovering the user goal, role responsibilities, and effective requirements, then retrieve related cases. Compare why an earlier choice was made and what is different now; decide whether to reuse, adapt, or skip the old method.

<p align="center"><img src="assets/experience.en.png" width="470" alt="Goals guide the choice; results return to current work and to the original case."></p>

The two return paths serve different purposes: **correct current work if the problem remains; refine the original experience when there is a new finding.** User feedback and the AI's actual attempts can both provide evidence. Unverified explanations remain hypotheses.

For example, making an article easy to understand is the goal; paragraph breaks and bold text are possible methods. A buried point may need its own paragraph and a little emphasis. If almost everything is bold next time, less emphasis may help. The same goal can lead to different choices. This illustrates reasoning, rather than reporting an effectiveness experiment.

### Give each kind of information a stable home

The Skill specifies how to read and update knowledge; project files hold the content. Effective requirements and case experience have separate homes connected by references. The lead retrieves what is relevant to the current problem.

| Content | Home | What it keeps |
| --- | --- | --- |
| Shared rules | `AGENTS.md` | Agreements about reading project information and collaborating. |
| Role responsibilities | `roles/` | Each role's responsibility and goal. |
| Effective agreements | Product, technical, and acceptance documents | Confirmed requirements and decisions. |
| Case experience | `docs/METHODOLOGY.md` | An experience index linking methods, cases, and results. |
| Current status | `README.md`, `PROGRESS.md` | Unfinished work and the next step. |

The table shows the knowledge responsibilities in the bundled templates; existing projects can keep their own effective entry points. Cases retain the original conditions, reasons for a choice, actual results, and limits of applicability. Update the original record when new evidence arrives; unrelated or duplicate material need not become another entry.

**What is worth retaining is a method or lesson that can improve a later decision.** Success and failure can both provide experience; explanations that have not been verified stay marked as hypotheses. The experience index links to specific records, and later evidence revises the original case so the next retrieval remains comparable and traceable.

**Goals and effective requirements are binding; old cases can be adapted.** A one-time requirement applies to that task without automatically becoming a permanent rule. Saving files must be followed by actual retrieval, comparison, and use. This does not retrain the model or guarantee omission-free behavior over time.

<a id="iteration"></a>

## Supervise actual use and keep improving the Skill

A design written into the Skill still needs evidence that it is being carried out. If leads are expected to retain experience, for example, check both whether useful experience was saved and whether later similar work actually drew on it.

The development lead talks with users and, within existing access, examines earlier work records and outputs. Observing without first listing the exact checkpoints makes ordinary behavior easier to see. A lead saying that something was done still needs support from the actual work.

<p align="center"><img src="assets/supervision.en.png" width="500" alt="The Skill development lead uses discussion and observation to check whether project leads retain and use experience."></p>

When a gap appears, distinguish an execution omission, information that is hard to find, and an unclear rule. Correct project-specific problems in the project; return shared-method problems to the Skill, where the development lead organizes a revision and follows its effect.

<p align="center"><img src="assets/iteration.en.png" width="500" alt="The user sets the goal; the development lead follows revision, installation, updates, reading, and use; observation and verification feed the next revision."></p>

After an update, project leads read the applicable changes and continue their original work. First observe whether they can adjust relevant arrangements from the new rules, then check whether later tasks actually use those changes. **Installation, an acknowledgment of reading, an active adjustment, and sustained good use are different levels of evidence.**

If you maintain a Skill, you can tell its development lead:

> Follow how this Skill is actually used. Combine user feedback with actual work, identify which parts of the design are not being carried out, propose improvements, and follow the effect after the update.

State which projects may be accessed, which leads may be contacted, and what may be changed this time. Check work around a concrete problem, an important result, or a version update. Installing the Skill alone does not create background monitoring.

**The user sets the goal and direction; the development lead continues to observe, verify, and improve.** The Skill and working method are what iterate, allowing problems from use to inform the next revision. There is evidence of limited adoption and revision; whether this reduces reminders and improves results consistently still needs longer observation. [Read the complete analysis and practice](https://aidesign996.github.io/ai-practice/article-team-leader.html#section-6)

## One lead, five specialist responsibilities

| Role | Responsibility |
| --- | --- |
| **0 · Team Leader** | Organize work around the user goal, identify gaps, and coordinate delivery. |
| **1 · Environment setup** | Prepare and check reproducible working conditions. |
| **2 · Product design** | Clarify needs, workflows, and user experience. |
| **3 · Technical design** | Define architecture, interfaces, and implementation boundaries. |
| **4 · Development** | Build, self-check, and correct. |
| **5 · Independent AI review** | Check results through a role that did not produce that work. |

In team mode, establish all six visible responsibilities when authorized, then activate the roles needed for each task. Map these responsibilities to the actual deliverable, including research, assessments, reports, and services. The lead also organizes requirements, product and technical decisions, progress, and experience into findable project documents. Records must be read and applied in later work; saving them alone is not automatic memory.

<a id="fit"></a>

## Fit and effort

- **Primarily designed around Astra in Codex.** Sol has some specialist-role experience, but there is no comparable evaluation of a complete Sol team.
- **Multi-role work can use substantial quota.** Explicit user model and effort choices come first. When automatic allocation is authorized, the lead usually starts at high; specialist effort follows complexity and checks stay proportionate to actual risks.
- **Simple tasks can remain solo.** Package integrity, extraction into a clean directory, and basic structure were checked. A complete first run on a new account, long-term correction, and quota savings have not been evaluated systematically.
- **Supervision and iteration also consume resources.** Reading records, locating problems, revising, and verifying all take effort. Focus them on concrete gaps, reuse unchanged evidence, and avoid repeated checking for its own sake.

[Read the complete principles and practice](https://aidesign996.github.io/ai-practice/article-team-leader.html) · [Release notes and checksums](https://github.com/aidesign996/team-leader/releases/latest)

<a id="feedback"></a>

## Bring back a real work situation

**One message is enough:** what you were doing, what actually happened, and what would have worked better. The model and a relevant output excerpt can help explain the issue; remove private information before sharing.

For example: “I asked the lead to take over an existing project. It wrote another plan but did not resume unfinished work. I would prefer it to recover the continuation point, finish that work, and then propose changes.” This is an illustrative feedback scenario.

[View public GitHub discussions](https://github.com/aidesign996/ai-practice/discussions/1) · [Leave a comment in the shared thread](https://aidesign996.github.io/ai-practice/article-team-leader.html#comments)

The website's English, Traditional Chinese, and Simplified Chinese editions use the same discussion mapping. Comments remain public in their original language. I will use real situations to review the method and describe completed changes in future release notes.

---

The Team Leader Skill uses the [MIT License](team-leader/LICENSE), credited to AI Design 996. Article text and illustrations are separate. [Design references](SOURCES.md)
