---
name: bcm-playbook
description: >-
  Build a free Business Continuity Management (BCM) module on Semantius. Use
  for requests to build a BCM, business impact analysis, continuity planning
  or disaster recovery planning system, in any wording. Typical entities:
  Continuity Plan, Business Process, Department, Location, Plan Section,
  Business Impact Analysis, Impact Rating, Recovery Tier, Continuity Exercise,
  Process Dependency, Application, Vendor, Recovery Team, Recovery Team
  Member, Employee, Plan Review, Corrective Action, Threat, Threat Assessment,
  Emergency Contact, Disruption, Plan Activation, Disaster Recovery Plan,
  After-Action Review, Recovery Task. Agent-first system of record: entities,
  relationships, roles, permissions, rules and business logic, from a data
  model driven by metadata.
---

# BCM Playbook

Build a Business Continuity Management (BCM) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Continuity plans. Entities: Continuity Plan, Business Process, Department,
  Location, Plan Section. Enums: Plan Type.
- Business impact analysis. Entities: Business Impact Analysis, Business
  Process, Impact Rating, Department, Recovery Tier. Enums: Impact Category,
  Impact Time Frame.
- Exercises. Entities: Continuity Exercise, Continuity Plan. Enums: Exercise
  Type.
- Process dependencies. Entities: Process Dependency, Application, Business
  Process, Location, Vendor.
- Recovery teams. Entities: Recovery Team, Recovery Team Member, Continuity
  Plan, Employee. Enums: Recovery Role.

**Common:**

- Plan review and approval. Entities: Plan Review, Continuity Plan.
- Corrective actions. Entities: Corrective Action.
- Threat assessment. Entities: Threat, Threat Assessment, Location. Enums:
  Threat Category.
- Emergency contacts. Entities: Emergency Contact. Enums: Emergency Contact
  Type.
- Disruption response. Entities: Disruption, Plan Activation, Continuity
  Plan, Location. Enums: Disruption Type.
- IT disaster recovery plans. Entities: Application, Disaster Recovery Plan.
- After-action reviews. Entities: After-Action Review, Continuity Exercise,
  Disruption. Enums: Disruption Type.
- Recovery task checklists. Entities: Recovery Task, Continuity Plan.

**Also available:**

- Disaster recovery testing. Entities: Disaster Recovery Test, Application,
  Disaster Recovery Plan.
- Plan templates. Entities: Plan Template, Template Section, Continuity
  Plan, Plan Section. Enums: Plan Type.
- Recovery resource requirements. Entities: Resource Requirement, Business
  Process. Enums: Impact Time Frame, Resource Type.
- Recovery strategies. Entities: Recovery Strategy, Business Process, Loss
  Scenario. Enums: Strategy Type.
- Exercise participation. Entities: Exercise Participant, Continuity
  Exercise, Employee.
- Crisis message templates. Entities: Message Template. Enums: Message
  Audience.
- Vendor continuity reviews. Entities: Vendor Continuity Review, Vendor.
- Incident log. Entities: Incident Log Entry, Disruption. Enums: Disruption
  Type.

**Automations and requirements (not part of the build):**

What has to happen besides people entering records. An integration brings
data from another system or sends it there. An automation repeats, or
follows from a change in another record. A feature with either works without
it, with records entered by hand. A requirement is a tool that Semantius
does not have, and without it the feature does nothing. Set none of them up
during the build. Step 5 writes them down for the user.

- Process dependencies: integration, keep the IT systems and vendors in
  sync with the tools where IT and purchasing maintain them.
- Recovery teams: integration, keep employees and their phone numbers in
  sync with the HR system.
- Plan review and approval: automation, when a plan's next review date is
  reached, open the review for its owner.
- IT disaster recovery plans: integration, keep the applications in sync
  with IT's system inventory.
- Plan templates: automation, when a plan is started from a template, copy
  the template sections into it.
- Vendor continuity reviews: integration, get vendors from the purchasing
  or vendor management system.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Continuity training. Entities: Continuity Training, Employee, Training
  Completion.
- Incident response tasks. Entities: Continuity Plan, Disruption, Plan
  Activation, Recovery Task, Response Task.
- Alternate work sites. Entities: Alternate Site Assignment, Alternate
  Work Site, Business Process, Location.
- Key staff and backups. Entities: Business Process, Employee, Key Staff
  Backup.
- Emergency messaging. Entities: Emergency Message, Employee, Message
  Recipient.
- Management reviews. Entities: Management Review.
- Products and services. Entities: Business Process, Business Service,
  Service Process.
- Vital records. Entities: Business Process, Vital Record.
- BIA questionnaires. Entities: BIA Answer, BIA Question, BIA Template,
  Business Impact Analysis.
- Call trees. Entities: Call Tree, Call Tree Entry, Employee.
- Situation reports. Entities: Disruption, Situation Report.
- Actual recovery times. Entities: Application, Business Process,
  Disruption, Disruption Impact.
- Exercise objectives. Entities: Continuity Exercise, Exercise Objective.
- Standards self-assessment. Entities: Continuity Standard, Requirement
  Assessment, Standard Requirement.
- BIA cycles. Entities: BIA Cycle, Business Impact Analysis, Business
  Process, Department.
- Critical equipment. Entities: Business Process, Equipment, Process
  Dependency.
- Disruption templates. Entities: Continuity Plan, Disruption, Disruption
  Template.
- Exercise scenario library. Entities: Continuity Exercise, Exercise
  Scenario, Scenario Event.
- Risk mitigation measures. Entities: Location, Mitigation Measure,
  Threat, Threat Assessment.
- Succession for key positions. Entities: Designated Successor, Employee,
  Key Position.
- Plan acknowledgment. Entities: Continuity Plan, Employee, Plan
  Acknowledgment.
- Disruption costs. Entities: Disruption, Disruption Cost.
- Regulatory notices. Entities: Disruption, Regulatory Notice.
- Approvals in several stages. Entities: Approval Decision, Approval
  Stage, Continuity Plan.
- Customer recovery commitments. Entities: Customer, Customer Recovery
  Commitment.
- Damage assessments. Entities: Damage Assessment, Disruption, Location.
- Insurance policies. Entities: Insurance Policy.
- Threat alerts. Entities: Disruption, Location, Threat Alert.
- Mutual aid agreements. Entities: Mutual Aid Agreement.
- Exercise findings. Entities: Continuity Exercise, Exercise Finding.
- Recovery test results. Entities: Application, Disaster Recovery Plan,
  Disaster Recovery Test, Recovery Test Result.
- Stakeholder messages. Entities: Disruption, Message Template,
  Stakeholder Message.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Enterprise Risk Management (Application, Department)
- IT Service Management (Application, Department, Employee, Location,
  Vendor)
- Cybersecurity Incident Response (Application)
- Third-Party Risk Management (Application, Department, Vendor)
- Human Resources (Department, Employee, Location)
- Workplace Safety (Employee, Location)
- Insurance Management (Insurance Policy, Vendor)
- Internal Audit
- Emergency Mass Notification (Employee)
- Threat monitoring

Similar products: Everbridge 360 Prepare, Fusion Risk Management, Mitratech
Preparis, Riskonnect, Quantivate, Noggin, ServiceNow Business Continuity
Management, LogicManager, Onspring.

**Notes (modeling facts the build applies):**

- Recovery Task records the phase of the recovery it belongs to.
- Application records how critical the application and its data are (HIPAA
  contingency planning).
- Disruption records when it was determined to be reportable and when the
  regulator and the affected bank customers were told (bank incident
  notification rule).

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `bcm` ("Business Continuity Management") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Continuity training, Incident response tasks, Alternate work sites, Key
   staff and backups, Emergency messaging and 27 more. Just ask if you want
   to see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Plan review and approval,
   Corrective actions, Threat assessment, Emergency contacts, Disruption
   response, IT disaster recovery plans, After-action reviews, Recovery task
   checklists), and apply any feature choices already named in the request.
   Also available features (Disaster recovery testing, Plan templates,
   Recovery resource requirements, Recovery strategies, Exercise
   participation, Crisis message templates, Vendor continuity reviews,
   Incident log) are included only when the request or questionnaire chooses
   them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Business Continuity Management" with slug `bcm`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.

   Before that response, write `bcm-automations-requirements.md` for the
   included features listed under "Automations and requirements", in the
   folder you work in, or hand it to the user as a file when there is none.
   For each one: the kind, what has to happen, which entities it writes to,
   how the work is done by hand until then, and what is to be decided (the
   tool, the connection, how often). Set nothing up and ask nothing. When no
   included feature is listed there, write no file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without the integrations and automations.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
