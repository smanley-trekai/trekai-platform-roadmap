# TrekAI platform roadmap · Speaker rehearsal notes

Open the deck beside these notes. The slide links take you directly to the screen you want to practice. Each heading matches the slide title. The paragraph beneath it is suggested wording you can say aloud. Italic cues are for you.

For a first rehearsal, pick one topic. Say its opening in your own words, explain one example without looking down, then ask the closing question and pause for an answer. In the combined deck, press **R** to replay the reveals or **A** to see the whole slide.

The main numbers follow the 100-slide combined deck. Each section also gives the local slide numbers for its standalone copy. The optional AI team exercise starts its own numbering at 1.

## Jump to a topic

- [Opening](#opening) · combined slides 1–2
- [01 · Monorepo](#topic-01) · combined slides 3–15
- [02 · QA environments](#topic-02) · combined slides 16–25
- [03 · Terraform deployment automation](#topic-03) · combined slides 26–36
- [04 · GitOps standardization](#topic-04) · combined slides 37–45
- [05 · Observability and alerting](#topic-05) · combined slides 46–59
- [06 · Microsoft Entra ID and privileged access](#topic-06) · combined slides 60–77
- [07 · Documentation](#topic-07) · combined slides 78–88
- [08 · Security](#topic-08) · combined slides 89–100
- [09 · AI guide roadmap](#topic-09) · guide slides 1–33

<a id="opening"></a>

## Opening

*Give the room a moment to picture a recent release before showing the agenda.*

### [1 · TrekAI team improvement plan](index.html#slide-1)

Imagine QA asks us to test a fix before a customer sees it. Could we say exactly which version to test, give QA a safe place to run it, and tell whether the fix worked? I’ll use that question to walk through the proposals. I’d like us to leave with a first trial we can describe and a way to judge its result.

### [2 · Presentation topics](index.html#slide-2)

If you’re most interested in one decision, we can go straight to that topic. Taken together, the first eight follow a change from source code to a running service and the people who support it. The ninth opens a separate practice session on working with AI agents.

<a id="topic-01"></a>

## 01 · Monorepo

*On slide 6, trace the top row to the release tag. Pause there before moving to the selected environment in the bottom row.*

### [3 · Monorepo](index.html#slide-3) · local 1

Think about a change that touches two repositories. When would it help to review both edits together? We’ll look at that question three times, because the answer for DevOps can differ from the answer for either product.

### [4 · DevOps: current setup](index.html#slide-4) · local 2

Suppose a change needs both a cloud resource and new deployment settings. Today a reviewer may need one Terraform repository to see the resource and a GitOps repository to see how the app uses it. We should inventory the scripts and Ansible code before drawing the boundary of a move.

### [5 · DevOps: proposed setup](index.html#slide-5) · local 3

Picture one pull request showing the infrastructure edit alongside the deployment configuration it affects. The folders would make that relationship visible. Each environment would still have its own state and permissions, and we’d keep code with different read-access rules in separate repositories.

### [6 · DevOps: Terraform change to Infrastructure](index.html#slide-6) · local 4

Follow the diagram in two passes. Across the top, reviewers decide whether the code is ready to merge. Across the bottom, someone selects a target, inspects its final plan and authorizes that exact change. If the plan goes stale, we need a fresh plan and review before applying it.

### [7 · DevOps: promote a Terraform release](index.html#slide-7) · local 5

Follow the tested code version from development into an isolated QA environment. QA records its results before the version moves to staging. Staging has its own resources and settings, so we generate a staging plan and check what it would change there. A release tag tells us which code we chose. Promotion also needs a reviewed change to the next target.

### [8 · DevOps: how we get there](index.html#slide-8) · local 6

I’d try one small development area first. After the move, can its workflow still find the code, can Argo CD find the new path, and can we recover if something breaks? Once a path moves, everyone needs to know the one place where edits belong.

### [9 · Hub/LMS: current setup](index.html#slide-9) · local 7

Now switch to Trek Learning, which the slides call Hub/LMS. A learner sees one application, but a single action can cross the web interface, authentication and several backend services. That’s why a change that looks small on screen can take coordination across repositories.

### [10 · Hub/LMS: proposed setup](index.html#slide-10) · local 8

In the proposed product repository, the web interface and the service it calls could change together. Each service would still publish its own image and release on its own schedule. Developers and DevOps would need to agree where application work ends and pipeline or database work belongs.

### [11 · Hub/LMS: how we get there](index.html#slide-11) · local 9

Pick one service, or two that actually depend on each other. Build and deploy them in development, then follow a real user journey across the UI and API. If we touch a shared package, we also need to test the services that depend on it.

### [12 · CAP/TrekFinder: current setup](index.html#slide-12) · local 10

TrekFinder is the application people use. TrekCAP is its adaptive engine. Some people working on the application can use an approved engine build without having permission to read its source. That distinction determines which repositories could be combined.

### [13 · CAP/TrekFinder: proposed setup](index.html#slide-13) · local 11

Here’s the question to ask before adding any folder. Is everyone who can read this repository allowed to read that code? If the answer is no, the source stays separate and an authorized build supplies a versioned package or image.

### [14 · CAP/TrekFinder: how we get there](index.html#slide-14) · local 12

We could try the TrekFinder UI and backend together in RD once their owners confirm compatible access. Pin the engine dependency, exercise a user journey and rehearse recovery. That tells us whether the new layout helps developers while preserving the existing source boundary.

### [15 · How we start](index.html#slide-15) · local 13

Which of these trials would teach us the most at the lowest cost to undo? Before moving anything, I’d like us to name the current code owners, agree who can read the destination, and describe how we’d recover. Next, let’s look at where QA could test a release.

<a id="topic-02"></a>

## 02 · QA environments

*On slide 20, point to the person or system doing each step. Ask a tester what they need to know before opening the URL.*

### [16 · QA environments](index.html#slide-16) · local 1

Imagine a tester says, “I need yesterday’s release with this set of test data until Friday.” Could they request it and know when it’s ready? That’s the job we want a QA environment to do.

### [17 · QA: current setup](index.html#slide-17) · local 2

The roadmap documents development, staging and production for Trek Learning. RD is the documented target for TrekCAP/TrekFinder. Before adding a lab, we should ask QA to show us any instances they already use and how they reset them.

### [18 · QA: proposed setup](index.html#slide-18) · local 3

Under this proposal, QA would choose an approved template, version, size and expiry. DevOps would review the final plan during the pilot. Automation would build the environment and return a URL and status so QA could start testing.

### [19 · Choosing what to test](index.html#slide-19) · local 4

Think of the release manifest as the answer to “Can you recreate my test?” It records the exact versions, settings, data references and lifecycle choices. Another tester could use it to work out why two runs gave different results.

### [20 · How QA creates an environment](index.html#slide-20) · local 5

Follow one request across the arrows. QA asks for a release, DevOps reviews the proposed target, and a scoped automation identity does the provisioning. QA gets the URL after readiness checks. A failed setup goes back to DevOps with a status QA can see.

### [21 · QA: who owns each part](index.html#slide-21) · local 6

If a test exposes an application defect, QA records the result. If the environment never comes up or fails to clean up, DevOps investigates the workflow. Making that distinction now saves the tester from having to diagnose infrastructure before anyone takes the problem.

### [22 · QA: how approvals evolve](index.html#slide-22) · local 7

For the first trial, DevOps would review every final plan. Later, the team could allow a routine request to proceed automatically after proving its limits on cost, data, size and expiry. A request outside those limits would still need a decision from the responsible owner.

### [23 · Isolation and environment lifecycle](index.html#slide-23) · local 8

An expiring QA lab and a client pilot have different promises attached to their data. For a QA cleanup, stop reconciliation first so the deployment tool won’t recreate deleted workloads. For an active pilot, agree retention with its owner before changing or removing anything.

### [24 · QA: how we get there](index.html#slide-24) · local 9

Start with one QA environment using the repositories we already have. The demonstration should include a successful request, a failed setup and an expiry that leaves no unexpected resources or charges. Those are the checks we can use to decide whether to expand.

### [25 · QA: decisions for the team](index.html#slide-25) · local 10

Which release would give QA a meaningful first test? What has to be isolated for that test, and who gets called if cleanup fails? Once we can answer those questions, we can examine the Terraform workflow that would actually build the lab.

<a id="topic-03"></a>

## 03 · Terraform deployment automation

*On slides 29 and 30, pause at the merge. Ask what could have changed between the first preview and the final plan.*

### [26 · Terraform deployment automation](index.html#slide-26) · local 1

Terraform describes infrastructure in code. A plan previews what would change, and an apply makes the change. Keep those two actions in mind as we look at where review should happen.

### [27 · Current process](index.html#slide-27) · local 2

The workflow documented for this review already runs some checks and previews development changes on pull requests. Apply happens separately. A useful first question is whether editing a shared module produces a preview for every environment that depends on it.

### [28 · Proposed improvements](index.html#slide-28) · local 3

Imagine a shared change that looks harmless in development but would replace a staging resource. We want the reviewer to see that effect before merging. Then we want an authorized run and an agreed test for the environment we actually change.

### [29 · Before the code is merged](index.html#slide-29) · local 4

On the pull request, ask the reviewer to identify anything Terraform would create, modify or remove. If the preview surprises them, the developer can revise the code while the change is still a proposal. The revised code gets fresh checks.

### [30 · After the code is merged](index.html#slide-30) · local 5

After merge, take the exact merged code and plan against the selected target’s current state. Someone reviews that final plan under the target’s rules. After apply, try the behavior the change was meant to enable, such as connecting the application to its database.

### [31 · Who approves what](index.html#slide-31) · local 6

There are three decisions here. Can we merge the code? Can we apply this plan to this environment? Did the result meet the service requirement? During the proposed QA pilot, DevOps reviews the final QA plan. The team still needs to assign approval for each other target and decide whether development qualifies for automatic apply.

### [32 · Moving changes between environments](index.html#slide-32) · local 7

After the change passes development tests, QA requests an isolated environment for the release identified in the manifest. QA runs the agreed tests and records the results. Once they pass, staging selects that tested version and generates its own plan. Production follows with its own plan, approval and checks.

### [33 · How we test the change](index.html#slide-33) · local 8

Choose a test that could reveal a mistake. For an access change, try one action the user should be able to perform and one they should be denied. For a backup change, agree whether demonstrating a restore is part of acceptance.

### [34 · When something goes wrong](index.html#slide-34) · local 9

If apply fails halfway, first establish what actually changed. Prepare and review the repair against that state before running another apply. If apply succeeds but the service test fails, hold promotion while the team investigates.

### [35 · Implementation plan](index.html#slide-35) · local 10

I’d ask DevOps to walk through a real development change from review to verification. Use what we learn to pilot the new workflow, including a denied approval and a failed test. Extend the pilot to QA, then staging and production, with a plan and approval rules for each target.

### [36 · Decisions needed from the team](index.html#slide-36) · local 11

Which development target can we safely learn on, who can authorize its plan, and what test result would you accept? Terraform gets the infrastructure ready. The next question is how we deliver the application version that belongs there.

<a id="topic-04"></a>

## 04 · GitOps standardization

*On slide 42, trace one image through three targets. Ask the audience to identify what stays the same and what each target supplies.*

### [37 · GitOps standardization](index.html#slide-37) · local 1

GitOps means keeping the intended deployment in Git so a controller can bring the environment into line with it. We want to be able to answer a practical question after every release. Which application version should be running here, and is it healthy?

### [38 · GitOps: current setup](index.html#slide-38) · local 2

We already have GitHub Actions building images and Argo CD using deployment configuration. The documented Hub/LMS UI workflow builds separately for different environments. I’d trace one service first to see where its artifact and settings change along the way.

### [39 · GitOps: proposed standards](index.html#slide-39) · local 3

Imagine opening any agreed target and finding its exact versions, release checks and responsible owner in a familiar place. A common layout would help us do that. Each product would keep its own target permissions and source-access rules.

### [40 · The release manifest](index.html#slide-40) · local 4

The manifest ties a source revision to the exact image we intend to run. If a release also changes a schema, record that dependency and the previous compatible version. That information matters when someone has to decide whether it’s safe to go back.

### [41 · The standard deployment flow](index.html#slide-41) · local 5

Start at the build and follow the artifact. CI publishes it, a GitOps change selects it for the target, then Argo CD deploys it. Before calling the release successful, check which version is serving and try a user journey.

### [42 · Promoting the tested release](index.html#slide-42) · local 6

With Trek Learning, QA could test the exact image built in development and record the result. Staging would deploy that same image with its own settings before production approval. We’d agree any additional TrekCAP/TrekFinder targets separately from its documented RD environment.

### [43 · Failures and recovery](index.html#slide-43) · local 7

If the running version differs from Git, find out whether someone made an intentional change and bring it through review. If recovery means reverting a release, check database compatibility first. Changing a Git reference cannot restore data altered by a migration.

### [44 · GitOps: how we get there](index.html#slide-44) · local 8

Choose one service and trace its real build and deployment steps with the people who run them. In development, demonstrate a working release, a failed one and recovery from a mismatch with Git. That gives the team evidence before retiring any existing step.

### [45 · GitOps: decisions for the team](index.html#slide-45) · local 9

Which service should go first, and who responds if its running version drifts from Git? After we know what should be running, we need a way to notice when the learner’s experience goes wrong. That takes us to monitoring.

<a id="topic-05"></a>

## 05 · Observability and alerting

*On slide 51, let the room prioritize the classroom example before revealing the suggested matrix.*

### [46 · Observability and alerting](index.html#slide-46) · local 1

Imagine a learner submits work and gets an error. How long would it take us to notice, find the affected release and tell that learner the service is working again? That’s the thread to follow through this section.

### [47 · Current setup](index.html#slide-47) · local 2

The configuration review found dashboards, alert rules and an email route. It also found a staging collector configured to discard incoming signals. That gives us a specific path to test. We still need a live delivery check for each relevant environment.

### [48 · Proposed improvements](index.html#slide-48) · local 3

The first improvement I’d ask for is an alert someone can act on. It should identify the affected service, reach a responder during agreed support hours, and lead to a check that the user can work again. We can use that trial to decide where our tools need attention.

### [49 · What we monitor](index.html#slide-49) · local 4

Pick one thing a learner needs to do, such as submitting an assignment. Work backwards through the API, queue and database to identify signals that would explain a failure. Include a check that tells us when the monitoring pipeline itself goes quiet.

### [50 · How the team investigates](index.html#slide-50) · local 5

A metric might tell us submissions started slowing down at ten. A trace follows one slow request across services. A log can explain what the slow service was waiting for. Match those signals to the environment and deployed version before drawing a conclusion.

### [51 · Incident priority](index.html#slide-51) · local 6

Suppose a whole class can’t submit work just before a deadline. Compare that with one user who has a safe workaround. Ask the room which case needs action first and why. The priority matrix is a starting proposal, and the service owners still need to agree its definitions.

### [52 · From an alert to recovery](index.html#slide-52) · local 7

Walk the room through one incident. Check that the alert is fresh, record who is affected, and get the incident to a responder. After a fix, repeat the failed user action. If it still fails, keep the incident open and continue updates.

### [53 · Incident records and communication](index.html#slide-53) · local 8

Imagine you’re taking over an incident halfway through. One record should tell you the affected release, what people are experiencing, what’s been tried and who is sending updates. Support hours and response times are decisions we need to agree with service owners.

### [54 · Proving that alerts work](index.html#slide-54) · local 9

I’d rehearse three moments people often miss. Does the real recipient acknowledge the test alert? If they’re unavailable, does a backup receive it? When the service recovers, can we show a fresh successful user journey and close the record?

### [55 · Environment and data rules](index.html#slide-55) · local 10

A noisy QA exercise might justify a short silence on that test instance. Give it an expiry and prove the silence ends. People using production or an active client pilot still need their own alert route, and diagnostic data needs agreed access and retention.

### [56 · Learning from incidents](index.html#slide-56) · local 11

Once people can use the service again, close the recovery work with evidence. If the failure keeps returning, open a linked investigation for its cause. That gives longer-term corrective work an owner while keeping the incident timeline clear.

### [57 · How we measure improvement](index.html#slide-57) · local 12

Start by measuring how long it takes someone to acknowledge an alert and how long it takes to restore the user journey. Count repeated failures, duplicate alerts and missed incidents too. We need that baseline before agreeing credible improvement targets.

### [58 · How we get there](index.html#slide-58) · local 13

Pick one important service. Have a developer, a tester and a DevOps responder follow the same controlled fault from signal to recovery. Where that exercise breaks tells us what to fix before adding the next service.

### [59 · Decisions for the team](index.html#slide-59) · local 14

Which user journey should we use for the first trial? Who will receive the alert, who backs them up, and who tells affected users what’s happening? The next topic is closely related because a responder may need temporary access to investigate.

<a id="topic-06"></a>

## 06 · Microsoft Entra ID and privileged access

*On slide 73, ask a responder what should happen when their temporary access expires. Give them time to describe how they would check.*

### [60 · Microsoft Entra ID and privileged access](index.html#slide-60) · local 1

Think of a person who can do their everyday job but needs extra access for one incident. We want to know who they are, which task justifies that extra access, and when it goes away. That’s the connection between Entra ID and privileged access management.

### [61 · Current setup](index.html#slide-61) · local 2

The roadmap records existing GitHub teams and direct access, Google Cloud role grants, and some previously created RD entitlements. We still need to see the effective permissions of real users and test what happens after an entitlement expires. Keep an administrative recovery route available during that work.

### [62 · Define the team structure first](index.html#slide-62) · local 3

Start with the work people actually do. A lead who reads release reports and occasionally debugs a service has two different needs. Ask which responsibilities belong to that person, then map the access for each. The team structure on the slide is proposed for discussion.

### [63 · Turn responsibilities into access](index.html#slide-63) · local 4

Take a QA tester who needs to inspect one development release. Identify the product, environment and allowed actions, then map them to a group and scoped platform role. Record eligibility for any temporary sensitive task separately, along with who can authorize it.

### [64 · Proposed access model](index.html#slide-64) · local 5

Entra would verify the person signing in. GitHub or Google Cloud would decide what that person can do on a particular resource. A delivery pipeline runs under its own identity, so we’d review its permissions separately from the developer who started the run.

### [65 · Normal access by team and task](index.html#slide-65) · local 6

Read across the QA row. Testing an approved release might require access to its diagnostics. Investigating sensitive production data is a separate task. We should do the same exercise for developers, DevOps and leadership before granting routine permissions.

### [66 · GitHub: sign-in and account model](index.html#slide-66) · local 7

For GitHub there’s a real choice between using existing personal accounts with organization single sign-on and provisioning managed work accounts. Which model fits depends on the plan, current accounts and collaboration needs. Once chosen, map groups to explicit repository roles.

### [67 · GitHub: how we get there](index.html#slide-67) · local 8

Pilot one group on one suitable repository. Ask someone to use both the browser and their normal Git tools, then remove the membership and test again. Direct grants, tokens and SSH credentials are worth checking if access persists.

### [68 · Google Cloud: connecting Entra ID](index.html#slide-68) · local 9

Google Cloud offers two paths on this slide. We could use managed Google accounts with Entra sign-in, or federate workforce identities through a pool. Test console access, command-line access and the services the pilot group needs before choosing a model.

### [69 · Google Cloud: how we get there](index.html#slide-69) · local 10

Look at what the pilot user can really do after the mapping. A role inherited from a parent resource or access through another group might allow more than the new role suggests. Test a permitted task, a denied task and emergency recovery before retiring the old path.

### [70 · Joining, moving and leaving](index.html#slide-70) · local 11

Moving between teams is a useful test. Can the person start the new job, and have we removed the old privileges and elevation eligibility? For someone leaving, measure when access actually ends at each destination, including any still-valid sessions.

### [71 · Normal access and temporary elevation](index.html#slide-71) · local 12

Eligibility means a person can request a predefined privilege. A grant is the period when they can actually use it. Ask a listener to explain what the user can do before approval, during the grant and after expiry.

### [72 · PAM: the mechanism for each platform](index.html#slide-72) · local 13

For Google Cloud we’d test its Privileged Access Manager against a scoped IAM role. For GitHub we’d need to prove whether temporary Entra group membership reaches the intended team and disappears on expiry. Directory administration has its own Entra mechanism.

### [73 · Example: temporary production log access](index.html#slide-73) · local 14

Suppose a responder needs logs from one production project. The slide illustrates an approved grant of up to thirty minutes. Ask who should authorize that request, what data the role exposes, and how we’d prove access ended. The duration is an example for discussion.

### [74 · How temporary access works](index.html#slide-74) · local 15

Trace one request from justification through expiry. During the grant, try the intended task in the approved scope. Afterwards, try it again. If it still works, stop privileged work and check the other grants or sessions that might explain it.

### [75 · How we prove access works](index.html#slide-75) · local 16

Have a real pilot user run each case. Their daily work should succeed, a declined request should grant nothing, and an expired privilege should disappear while daily work still succeeds. Record how long changes take to reach the target.

### [76 · How we get there](index.html#slide-76) · local 17

Begin with one group, a small repository scope and an agreed cloud scope. Prove ordinary access and removal first, then a narrow temporary grant. Exercise emergency access and departure handling before inviting more users into the pilot.

### [77 · Decisions for the team](index.html#slide-77) · local 18

Which group can represent a real task, and who is authorized to approve its extra access? Those are decisions for the room. Once agreed, a responder needs one place to find the procedure, which brings us to documentation.

<a id="topic-07"></a>

## 07 · Documentation

*On slide 86, ask someone who has never created the QA environment to talk through the handoff. Listen for the first place they would need help.*

### [78 · Documentation](index.html#slide-78) · local 1

Imagine it’s your first week and you need to recover a failed QA environment. Where do you start, and how do you tell whether the instructions apply to this version? Let’s use that as the test of the documentation proposal.

### [79 · Documentation: where it is today](index.html#slide-79) · local 2

Confluence has architecture and operating guides. GitHub has instructions beside the code. The 2nd Brain helps people find research and historical context. A new teammate needs a starting page that points them to the maintained procedure for their task.

### [80 · Documentation: what needs to improve](index.html#slide-80) · local 3

In the November review, the Operations & Runbooks structure existed and the Deployment & Release index still needed an owner. Start by trying a common task using the linked instructions. That will tell us whether a page needs correction, a better link or a new owner.

### [81 · Documentation: where we want it to live](index.html#slide-81) · local 4

Here’s how that could work on a release. Start in the Confluence DevOps home, follow its link to the repository for version-specific commands, and use the 2nd Brain when you need background. A maintainer would update one primary guide when a command changes.

### [82 · What the DevOps home should cover](index.html#slide-82) · local 5

Ask a new teammate to find three things from that home page. Which environment is this, how does a release get there, and who can help if it fails? Organizing around those questions connects architecture to everyday work.

### [83 · What every operating guide should include](index.html#slide-83) · local 6

A usable guide tells me what access I need, what result to expect and when to stop. I also want to see who owns it and when someone last tried it successfully. If it needs a secret, it should point me to the approved reference.

### [84 · How documentation changes](index.html#slide-84) · local 7

Imagine a deployment change renames a configuration field. Update the guide alongside that change and have a second person follow the revised procedure. If they get stuck, improve the instructions before publishing and linking the replacement.

### [85 · How we keep documentation current](index.html#slide-85) · local 8

A system change or incident can make a guide stale overnight, so update affected instructions as part of that work. The slide also suggests monthly checks for critical runbooks and quarterly checks for reference pages. Ask owners which cadence they can sustain.

### [86 · First example: a temporary QA environment](index.html#slide-86) · local 9

Let’s try the temporary QA environment as the first guide. Give another engineer the manifest and instructions, then let them request the environment, check readiness, run a test and verify cleanup. Each time the author has to explain a missing step, mark where the guide needs work.

### [87 · Documentation: how we get there](index.html#slide-87) · local 10

Inventory the tasks people repeat or struggle with most. Choose one guide and measure whether someone else can find it and complete the task from it. That gives us a better first milestone than counting rewritten pages.

### [88 · Documentation: decisions for the team](index.html#slide-88) · local 11

Who could try the QA guide without coaching, and who could review any corrections? With a place for maintained instructions, we can tackle the next question. How do we show that a security control actually works on a particular system?

<a id="topic-08"></a>

## 08 · Security

*On slides 90–91, say what the November evidence actually showed. On slide 96, ask what you would need to see today to call one target verified.*

### [89 · Security](index.html#slide-89) · local 1

Imagine being asked whether a particular production workload is protected today. What evidence would you want to see, and who would respond if protection failed? Keep that one workload in mind as we go from inventory to verification.

### [90 · Security: current setup](index.html#slide-90) · local 2

In the November 23 review, device guidance required Falcon, and a cloud-posture ticket reported monitoring across 64 Google Cloud projects. These are two different kinds of evidence. For a specific device or workload, we still need its enrollment, active policy and a recent successful check.

### [91 · Security: gaps to close](index.html#slide-91) · local 3

The review found an open Hub/LMS cluster sensor rollout, a workstation canary in progress and registry access code that still needed a working scan test. The November 2 audit also recorded access and logging concerns. Ask what has since been verified for each exact target.

### [92 · Security: responsibilities](index.html#slide-92) · local 4

The records describe MOXFIVE helping with incident response and security review, and At-Bay helping with hardening. If an alert arrives today, who receives it and who has authority to contain the affected system? Confirm the current partner agreements and internal authority before assigning that role.

### [93 · Security: proposed baseline](index.html#slide-93) · local 5

Walk through a single application release. Who can deploy it? Was its image scanned? Does the workload report the expected signals? Would anyone receive the alert? Those questions connect access, protection and response, and give us a way to document exceptions.

### [94 · Security coverage by environment](index.html#slide-94) · local 6

Give each target its own record. For example, we might have configuration for a Hub/LMS staging cluster and still need a live check on its workloads. Keep TrekCAP/TrekFinder RD separate, and record a workstation container and its host separately when assessing coverage.

### [95 · Security control rollout](index.html#slide-95) · local 7

Start with a supported staging target. Review the change and recovery path, apply the pilot under the agreed process, and verify both workload health and security events. If either check fails, correct or roll back the pilot before expanding.

### [96 · What successful coverage means](index.html#slide-96) · local 8

Pick one deployed image and follow its exact digest to a scan result and the person responsible for findings. For a sensor, use a safe test and look for the expected event from that target. These observations give us a defensible date to mark a control verified.

### [97 · Security alerts and incident response](index.html#slide-97) · local 9

Suppose a useful alert arrives. The agreed responder assesses impact, records the incident and follows the authorized containment process. Someone must also keep affected users informed and verify recovery. Confirm partner handoffs and support hours while designing the process.

### [98 · Security in the QA environment template](index.html#slide-98) · local 10

Bring this back to the QA request. Before handing over the URL, the workflow would check the applicable protection, logging and isolation requirements. If a required check fails, hold the handoff and follow the agreed exception process. At expiry, verify cleanup and end temporary access.

### [99 · Security: how we get there](index.html#slide-99) · local 11

Where should we start verifying? The deck points to Hub/LMS staging and production sensing, the workstation canary, and high-impact access, logging and scanning gaps. Choose one target, confirm its current state and agree what evidence would justify the next rollout.

### [100 · Security: decisions for the team](index.html#slide-100) · local 12

Before we close, which gap should we verify first, who can confirm the evidence, and what decision will that let us make? Across the roadmap, I’d like us to leave with one named pilot, the people who need to review it and a check they agree would show it worked.

<a id="topic-09"></a>

## 09 · AI guide roadmap

*Use this section when you open topic 09. Its 36 slides have their own counter. On guide slides 20 and 26, let the audience choose an answer before discussing it.*

### [Guide 1 · AI agents in software development and cloud DevOps](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-1)

This is a fictional catalog API. We’ll follow one request from a ticket to a working endpoint, then see what happens when staging returns an error. As we go, listen for which decisions the engineer keeps and which checks an agent can help carry out.

### [Guide 2 · How to work through a ticket with an agent](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#roadmap)

The seven stages all use the same ticket. If you know the tools already, we can jump straight to the staging failure. If you’re new to agents, start with what the agent can see, what it can do and when it should stop.

### [Guide 3 · How does an agent work?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-1)

Imagine asking why a CI test failed. Give the agent permission to read the run, tell it which result to find, and ask for the evidence. Once it can answer that question, it has reached its stopping point.

### [Guide 4 · What changes when an agent can act?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-2)

Now give it a branch and a test it can run. It can change the handler, run the test and bring the engineer a diff and the observed IDs. The engineer still decides whether that fulfills the contract and is ready for review.

### [Guide 5 · Where an agent gets its evidence](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#evidence)

A runbook tells us where the catalog is supposed to read its data. An old ticket might suggest a bucket mismatch. To learn what happened this time, we need the current request, the serving revision and its logs. Ask which source supports each statement.

### [Guide 6 · What exactly is the task?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-2)

What would convince QA that this ticket is done? Write that outcome down, find the guidance for the API module and check which settings apply in this workspace. Now the agent and the engineer can work toward the same test.

### [Guide 7 · Write a prompt a teammate could execute](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-3)

Read the sample prompt aloud. Then ask someone to name the expected success response, the failure case and the point where work stops. If those answers differ, the team can settle the ticket before any edits begin.

### [Guide 8 · Who shares these settings?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#configuration)

Imagine a setting works on my laptop and fails on yours. Is it a personal preference, a shared project setting or an organization control? That’s the distinction to remember here. The slide gives us the paths when we need to look one up.

### [Guide 9 · Scope instructions to the module](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#large-projects)

Keep the rules everybody needs near the repository root and put the API contract checks next to the API. A person changing one handler should be able to find the relevant guidance without reading every infrastructure runbook.

### [Guide 10 · How much guidance gets loaded?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#instruction-loading)

Ask what the agent will actually load when it starts in this directory. A long root file can crowd out details, and rules for a sibling module may need to be opened explicitly. Keep the shared guidance short and point to the exact reference the job needs.

### [Guide 11 · Which tools does this task need?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-3)

Before adding a tool, ask which missing fact it would help us find. If we need a CI log, identify the connection, account and repositories it can reach. Check whether that exact version and scope have already been reviewed.

### [Guide 12 · Do we need a skill, a connection, or a plugin?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-4)

A skill can tell us how to review a plan. A connection can fetch the plan for this run. A plugin might package both. Ask the audience which of those they need if the plan is already attached to the ticket.

### [Guide 13 · What the catalog and audit project provide](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#catalog)

A catalog entry helps us find a candidate and its source. The audit project describes ways to inspect one. The team still needs evidence that this exact candidate is appropriate for the task and worth enabling.

### [Guide 14 · Inspect the workspace with existing access](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-3-continued)

Before editing, use existing permitted tools to find the handler, a similar test and the fixture. Ask what the current account could change. A read-only request needs permissions that actually enforce that boundary.

### [Guide 15 · Match access to the job](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-7)

Follow the identities in the example. A developer edits a branch, a deployment identity changes the environment, and the running API reads a fixture. If the service only needs one bucket, check what that runtime identity can actually read.

### [Guide 16 · Is the tool safe, and does it help?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-4)

First ask whether we can safely test this exact version in isolation. Then give it a representative task and compare the result with the current workflow. We need both answers before deciding to enable it.

### [Guide 17 · Inspect the inactive candidate](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#audit-intake)

Inspect a candidate while it’s inactive. What runs, what credentials could it use, what data could leave, and which operations should be denied? The answers tell us what to check in an isolated trial.

### [Guide 18 · Compare the candidate with the current workflow](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#audit-evaluation)

Use the same input and success criteria for the trial with and without the tool. Include one case where leaving the tool idle is the right behavior. Count correct results, review effort, cost and any unexpected actions.

### [Guide 19 · Can we use this tool again?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#review-record)

Suppose a tool passed last month and now asks for access to another repository. Pull up the review record and compare the version, account, permitted task and data. A change of scope calls for another decision.

### [Guide 20 · Would you enable this CI plugin?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-5)

Give everyone a moment to choose. The existing review covers development, while this task needs staging logs. What extra evidence would we need? While the new scope is reviewed, an already approved log excerpt could answer the immediate question.

### [Guide 21 · Make the change and test it](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-5)

Now make the smallest change that can satisfy the ticket. Review the diff, run the contract tests and keep the output. Once deployment is authorized, QA should call the endpoint in the agreed environment and compare the response with the fixture.

### [Guide 22 · Get one request working in dev](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-6)

Trace the handoff. The developer supplies a tested image digest, DevOps reviews the development target and its identity, and QA calls the deployed API. Ask which observation proves that the intended revision actually returned the two IDs.

### [Guide 23 · Follow one image across environments](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-8)

Follow the same image digest from development into QA. After the catalog tests pass there, promote it to staging and repeat the smoke test with staging data. Settings and identities still differ between targets. Each target needs its own configuration review and a check that the running service behaves as expected.

### [Guide 24 · Review the evidence and hand it off](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-6)

Give a fresh reviewer one question they can answer from evidence. Ask them which bucket the service can read and where that permission appears. Save the verified answer, the revision and the remaining uncertainty for the person who takes over.

### [Guide 25 · Ask the reviewer to check one thing](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#independent-review)

Read the review assignment aloud. A useful answer names the principal, the resource and the permission, then points to the relevant line. That gives a human reviewer something concrete to confirm before the release decision.

### [Guide 26 · Staging returns 503. What do you check next?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-9)

Pause before advancing. The API returns 503 and the log says a storage read was denied. What two settings would you compare before editing anything? Listen for the bucket reference and the identity used by the serving revision.

### [Guide 27 · The staging service is reading the wrong bucket](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-10)

In this example the image digest and identity are unchanged. The new staging manifest points at the development bucket. Correct the reference through review, then repeat the same smoke test and record the returned IDs and serving revision.

### [Guide 28 · Save context in the shared repository](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-11)

Imagine someone sees the same symptom next month. They should be able to start at the repository index, search by service or symptom, and find the change, its test and the current runbook. Save enough context for them to check whether today’s case is different.

### [Guide 29 · Try the handoff in a fresh session](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-12)

Try the handoff with a fresh session and leave out the filename. Can it find the earlier incident, explain what was verified then and name what it would check now? If it struggles, the index or record needs another pass.

### [Guide 30 · What is worth repeating?](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#stage-7)

Which part of this ticket actually recurred? Package a procedure after it has helped on comparable work. Track review time, rework and cost alongside the result before giving an agent more autonomy.

### [Guide 31 · Package a procedure after it proves useful](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#skill-location)

If the team agrees to reuse the review procedure, store it where its intended users can discover it. Put the checks and references with the skill, then verify that a fresh client finds the right version. Keep personal experiments in personal scope.

### [Guide 32 · A project skill lives with the code](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#project-skills)

Imagine QA repeats this smoke test after every catalog change. Trace the tree from the repository down to SKILL.md. If the expected response changes, the team can review the reference and the check alongside the code.

### [Guide 33 · A personal skill follows you across projects](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#personal-skills)

Point to the tilde. Either branch starts at your home directory. The two branches show the location for each client. A teammate cloning the catalog repository would need a project copy to discover this checklist there.

### [Guide 34 · A plugin can bundle a skill with tools](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#plugin-skills)

Start with the skill file, then point to .mcp.json. The procedure explains what to compare, while the connection supplies the evidence. Show the manifest last to explain how these components travel together. This tree illustrates Claude Code plugin source. [Claude Code plugin documentation](https://code.claude.com/docs/en/plugins/overview)

### [Guide 35 · Choose how the work starts and stops](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#autonomy)

For an unfamiliar task, work interactively until the acceptance check is clear. For a scheduled or event-triggered task, agree what starts it, what stops it and who sees failures. Use a registered hook for a recurring check that belongs at a specific lifecycle event.

### [Guide 36 · Team reference guides](../ai-guide-roadmap/visuals/ai-agents-team-presentation.html#slide-13)

Close by asking each person to name one bounded ticket they could try, what evidence would show success and who would review it. That gives them a reason to return to the field guide when they do the work.

## Evidence behind the talking points

The current-state descriptions reflect the material reviewed for the November 2026 roadmap. When someone asks whether something works today, identify the recorded evidence and the check that would establish its current status. The November 12 discussion gives the original review context. The progress log records later clarifications on QA, access and security. [Meeting discussion](../meeting-2026-11-12-090251.md) · [Dated progress log](../progress.md) · [November 23 security research](../proposals/12/research-notes.md)
