---
name: bcm-playbook
description: >-
  Build a free Business Continuity Management (BCM) module on Semantius. Use
  for requests to build a BCM, business impact analysis, continuity planning
  or disaster recovery planning system, in any wording. Typical entities:
  Continuity Plan, Business Process, Department, Employee, Business Impact
  Analysis, Impact Rating, Exercise, Recovery Team, Recovery Team Member, Plan
  Template, Plan Section, Plan Template Section, Process Dependency, IT
  Application, Location, Vendor, Plan Review, External Contact, Continuity
  Risk, Corrective Action, After-Action Review, Disruption, Application
  Recovery Test. Agent-first system of record: entities, relationships, roles,
  permissions, rules and business logic, from a data model driven by metadata.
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
  Employee. Enums: Plan Type.
- Business impact analysis. Entities: Business Impact Analysis, Impact
  Rating, Business Process, Department, Employee. Enums: Impact Category,
  Impact Timeframe.
- Exercises. Entities: Exercise. Enums: Exercise Type.
- Recovery teams. Entities: Recovery Team, Recovery Team Member, Employee.
  Enums: Recovery Role.
- Plan templates. Entities: Plan Template, Plan Section, Plan Template
  Section. Enums: Plan Type.

**Common:**

- Dependency mapping. Entities: Process Dependency, Business Process, IT
  Application, Location, Vendor.
- Plan review and approval. Entities: Plan Review, Employee.
- IT disaster recovery planning. Entities: Continuity Plan, IT Application,
  Employee.
- External emergency contacts. Entities: External Contact. Enums: Contact
  Type.
- Continuity risk assessment. Entities: Continuity Risk, Business Process,
  Location. Enums: Threat Category.
- Corrective actions. Entities: Corrective Action, Employee.
- After-action reviews. Entities: After-Action Review, Disruption, Exercise.
- IT recovery tests. Entities: Application Recovery Test, IT Application.

**Also available:**

- Call trees. Entities: Call Tree, Call Tree Entry, Employee.
- Alternate work sites. Entities: Alternate Site, Location.
- Recovery resource requirements. Entities: Resource Requirement, Business
  Process. Enums: Impact Timeframe, Resource Type.
- Crisis message templates. Entities: Crisis Message Template. Enums:
  Audience.
- Recovery strategies. Entities: Business Process, Loss Scenario, Recovery
  Strategy. Enums: Strategy Type.
- Site emergency action plans. Entities: Emergency Action Plan, Emergency
  Warden, Employee, Location.
- Stand-ins for key roles. Entities: Employee, Key Role, Role Backup.
- Supplier continuity assessments. Entities: Supplier Continuity Assessment,
  Vendor.

**On request:**

These features are not part of the setup or the questionnaire. Do not offer
them or ask about them. When the user asks for one, in the initial request
or later, build it with these entities as the starting point. Reuse the ones
the module already has.

- Disruption records. Entities: Disruption, Location.
- Impact analysis questionnaires. Entities: BIA Question, BIA Answer,
  Business Impact Analysis, Business Process.
- Continuity policy. Entities: Continuity Policy.
- Exercise attendance. Entities: Employee, Exercise, Exercise Participant.
- Vital records. Entities: Business Process, Vital Record.
- Threat library. Entities: Business Process, Continuity Risk, Location,
  Threat.
- Exercise objectives. Entities: Exercise, Exercise Objective.
- Impact analysis cycles. Entities: BIA Cycle, Business Impact Analysis,
  Business Process, Department.
- Incident decision log. Entities: Disruption, Incident Log Entry.
- Continuity training. Entities: Continuity Training, Employee, Training
  Completion.
- Ready steps in plan templates. Entities: Plan Template, Plan Template
  Step, Recovery Step.
- Review findings. Entities: Exercise, Finding.
- Critical services. Entities: Business Process, Critical Service, Service
  Process.
- Employee safety check-ins. Entities: Disruption, Employee, Location,
  Safety Check, Safety Response.
- Standards compliance. Entities: Continuity Standard, Standard
  Requirement.
- Affected processes and systems. Entities: Affected Asset, Business
  Process, Disruption, IT Application, Location.
- Crisis communication log. Entities: Crisis Message, Disruption,
  Employee.
- Exercise scenario library. Entities: Exercise, Exercise Scenario.
- Live recovery task tracking. Entities: Disruption, Employee, Plan
  Activation, Recovery Step, Recovery Task.
- Management reviews. Entities: Management Review.
- Stakeholder groups. Entities: Employee, Stakeholder Group.
- Plan acknowledgement. Entities: Employee, Plan Acknowledgement.
- Incident templates. Entities: Disruption, Incident Template.
- Program objectives. Entities: Continuity Objective.
- Regulatory incident notifications. Entities: Disruption, External
  Contact, Regulatory Notification.
- Repeated compliance assessments. Entities: Continuity Standard,
  Requirement Assessment, Standard Requirement.
- Disruption costs. Entities: Disruption, Disruption Cost.
- Several impact questionnaires. Entities: BIA Answer, BIA Question, BIA
  Questionnaire, Business Impact Analysis, Business Process.
- Seat allocation at alternate sites. Entities: Alternate Site,
  Department, Workspace Allocation.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Emergency Mass Notification
- Enterprise Risk Management (IT Application)
- IT Service Management (Department, Employee, IT Application, Location,
  Vendor)
- Cybersecurity Incident Response (IT Application)
- Third-Party Risk Management (Vendor)
- Human Resources (Department, Employee, Location)
- Workplace Safety (Employee, Location)
- Insurance and Claims Management
- Threat Intelligence Monitoring

Similar products: Everbridge 360 Prepare, Fusion Risk Management, Mitratech
Preparis, Riskonnect Business Continuity Management, Quantivate Business
Continuity, ServiceNow Business Continuity Management, Continuity2, Motorola
Solutions Business Continuity (Noggin), Onspring, ParaSolution.

**Notes (modeling facts the build applies):**

- An IT disaster recovery plan is a Continuity Plan with its own Plan Type;
  IT Application links to the plan that restores it and holds its restore
  order, recovery method and recovery site.
- IT Application records how critical it is (health privacy law, HIPAA).
- Recovery Team Member records the date of the last continuity training
  (hospital emergency and New York financial cybersecurity rules).
- Disruption holds the time it was found to be serious and the time the
  regulator was told (bank incident notification rule).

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
   left to the companion skill. Do not present entities,
   relationships, states, cardinalities or roles before this step.
   The companion skill shows the decided entity list once, before
   anything is created.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now."

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Dependency mapping, Plan review
   and approval, IT disaster recovery planning, External emergency contacts,
   Continuity risk assessment, Corrective actions, After-action reviews, IT
   recovery tests), and apply any feature choices already named in the
   request. Also available features (Call trees, Alternate work sites,
   Recovery resource requirements, Crisis message templates, Recovery
   strategies, Site emergency action plans, Stand-ins for key roles,
   Supplier continuity assessments) are included only when the request or
   questionnaire chooses them.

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
