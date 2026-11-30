# Level 4

## Table of Contents: Test Management

- [Test Strategy and Test Approach](#test-strategy-and-test-approach)
- [Risk Management and Risk-Based Testing](#risk-management-and-risk-based-testing)
- [Test Prioritization and Scheduling](#test-prioritization-and-scheduling)
- [Test Estimation and Resource Allocation](#test-estimation-and-resource-allocation)
- [Test Reporting Strategy and Escalation](#test-reporting-strategy-and-escalation)
- [Test Coordination and Communication](#test-coordination-and-communication)

**Test Management Level 4** focuses on making and coordinating decisions that guide the testing effort toward project or product objectives while balancing product risks, available resources, and delivery constraints. As conditions change, those responsible for managing testing use the available evidence to reassess decisions, adjust the testing effort, and communicate the implications to relevant stakeholders. The starting point is **Test Strategy and Test Approach**, which examines how testing objectives and context guide decisions about the scope, methods, and organization of testing.

## Test Strategy and Test Approach

A **test strategy** establishes the general direction and principles that guide testing within an organization, project, or product. It helps align testing objectives and decisions across the relevant work, including how testing should respond to product risks and delivery constraints. A strategy may remain relatively stable across releases, but it can be revised when objectives, risks, or conditions change.

A **test approach** applies that direction to a particular testing context. It describes how testing will be carried out to achieve the selected objectives, taking account of the product, its risks, the development model, available resources, and other constraints. The **test plan** organizes and controls the testing effort in that context by recording its objectives, scope, approach, responsibilities, resources, schedule, and relevant criteria. The strategy, approach, and plan therefore serve related purposes rather than acting as alternatives. They may be documented separately or together, depending on the needs of the organization and the testing effort.

When selecting a test approach, the test manager works with relevant stakeholders to determine what evidence is needed and how it can be obtained within the available time and resources. This involves choosing an appropriate combination of **test levels, test types, and test techniques**, as well as deciding which checks are suitable for automation and which require manual evaluation. The choices should reflect the objectives and risks rather than an expectation that every feature receives the same testing. For example, a change to checkout calculations may justify extensive component checks of business rules, integration checks of the values exchanged between services, and selected UI flows that verify what the customer sees. The test manager considers what each activity can establish, where coverage may overlap, and which important risks would remain insufficiently examined.

The approach also identifies the environments, test data, tools, and skills needed to carry out the selected activities. Tool selection is a management decision about suitability for the testing objectives, integration with the existing workflow, maintenance effort, team capability, and cost. An automation tool may support repeatable regression checks, for example, but its value depends on whether the team can create, maintain, and interpret those checks effectively. Where a required environment, service, or skill is unavailable, the test manager considers alternatives and makes the resulting limitations visible.

The **Testing Quadrants** can help the team discuss the purposes of different testing activities when developing the approach. The model distinguishes business-facing from technology-facing testing and activities that support development from those that evaluate the product.

![Testing Quadrants showing business-facing and technology-facing testing activities that support development or evaluate the product](./assets/images/test_quadrants.png)

The diagram illustrates how the **Testing Quadrants** bring different testing purposes and perspectives into the discussion when selecting a test approach. A test manager can use the model with the team to consider whether the proposed activities provide the evidence needed to support development and evaluate the product from both business and technical perspectives. For example, automated checks of checkout calculations may support development, while exploratory testing may reveal problems in the customer journey that those checks do not address. The quadrants help identify perspectives that may have been overlooked, but they do not prescribe a testing sequence or require equal effort in each area. The appropriate combination of activities depends on the testing objectives, product risks, and constraints, and covering all four quadrants does not establish that testing is sufficient.

The test strategy may set general expectations for **entry and exit criteria**, while the approach and plan establish criteria appropriate to the particular testing effort. Entry criteria identify the conditions needed to begin an activity meaningfully, such as having a suitable build, prepared test data, and an available environment. Exit criteria provide a basis for assessing whether the activity has met its objectives, using defined measures such as required coverage, completed checks, and the status of significant defects. The test manager uses these criteria to monitor progress and communicate any unmet conditions or residual risks. Meeting exit criteria supports a completion or release decision, but does not itself authorize a release.

!!! example "Selecting a test approach for an online shop release"

    An online shop is preparing a release that changes how discounts are applied during checkout. The product's **test strategy** calls for testing to reflect product risk and for repeatable checks of important business rules to be automated where appropriate. For this release, the test manager and team select a **test approach** that includes component checks of discount calculations, API integration checks of cart and checkout totals, and selected UI flows that verify the amount presented to the customer. They also select regression checks for existing discount rules and consider whether changes to shared checkout components require broader testing.

    The **test plan** records the selected scope, responsibilities, environment needs, schedule, and completion criteria. If the payment test environment becomes unavailable, the team reassesses which checks can proceed, which evidence remains missing, and whether the approach or plan needs to change. The test manager communicates the limitation and its implications to the relevant stakeholders. The strategy continues to guide these decisions without prescribing every individual test.

The selected test approach should reflect the risks that could affect product quality and the testing effort. The following section examines **Risk Management and Risk-Based Testing** and how testers assess risks to guide the scope, depth, and priority of testing.

## Risk Management and Risk-Based Testing

**Risk management** involves identifying, assessing, and controlling risks that could affect product quality or the achievement of project objectives. In test management, the distinction between **product risks** and **project risks** helps determine what action is appropriate. Product risks concern possible adverse effects on the quality or use of the product, such as a customer being charged twice for one order. Project risks threaten project objectives or the testing effort, such as an unavailable payment test environment delaying planned integration testing. The same dependency can give rise to both kinds of risk, but the actions needed to address them may differ. Risk management includes **risk analysis**, through which the team identifies and assesses risks, and **risk control**, through which it selects actions, monitors their results, and reviews the remaining risk. These activities continue as new evidence becomes available, with risk information maintained throughout the process.

```mermaid
flowchart LR
    A[Identify the risk and its consequences] --> B[Assess likelihood and impact]
    B --> C[Determine the risk level using agreed criteria]
    C --> D[Select risk-control actions]
    D --> E[Carry out actions, including risk-based testing where appropriate]
    E --> F[Review evidence and residual risk]
    F --> G{Further action needed?}
    G -->|Yes| B
    G -->|No| H[Record the authorized decision and continue monitoring]
    H -->|New evidence or changed conditions| A
    R[Maintain the risk register throughout analysis and control]
    R -.- A
    R -.- D
    R -.- F
```

During **risk identification**, the team describes a possible failure or unwanted event and its potential consequence, rather than naming a dependency or problem area alone. The test manager works with relevant stakeholders to identify risks using available information about requirements, changes, dependencies, previous incidents, and the product's intended use. For example, an online shop may depend on an external payment service, but that dependency alone does not describe what could go wrong. The team identifies the risk by considering the unwanted event and the consequence that matters to stakeholders.

| Risk identification field | Example                                                                           |
|---------------------------|-----------------------------------------------------------------------------------|
| Feature                   | Payment processing                                                                |
| Dependency                | External payment service                                                          |
| Unwanted event            | The payment succeeds at the provider, but the shop does not receive the response. |
| Potential consequence     | The shop may create a duplicate charge or show an incorrect order status.         |

During **risk assessment**, the team evaluates the likelihood of each identified risk occurring and the impact if it occurs. It uses an agreed method to judge and combine these factors into a risk level, which may be expressed through categories such as High, Medium, and Low. The meaning of those categories depends on the assessment method, so Medium likelihood and High impact do not produce a universal risk level. Recording the reasons for an assessment helps stakeholders understand the decision and review it when new evidence becomes available. The following table compares three illustrative product risks under one team's agreed assessment criteria.

| Risk ID | Product risk                                                                   | Likelihood | Impact | Assessed risk level |
|---------|--------------------------------------------------------------------------------|------------|--------|---------------------|
| R-01    | A lost payment response leads to a duplicate charge or incorrect order status. | Medium     | High   | High                |
| R-02    | An accepted discount is calculated incorrectly at checkout.                    | Medium     | Medium | Medium              |
| R-03    | A saved profile display preference is not retained.                            | Low        | Low    | Low                 |

**Risk control** uses the assessment to guide decisions about how to address each risk. It involves selecting and carrying out actions, monitoring their status, and reviewing whether they remain appropriate. Testing can reveal defects associated with a product risk and provide evidence about the likelihood or consequences of failure. Development and operational actions, such as changing payment recovery behavior, are separate risk-control decisions that may themselves introduce risks and require testing. The test manager coordinates the testing actions and communicates limitations, while the relevant risk owner remains responsible for ensuring that the risk is addressed through the agreed process. For R-01, the team may therefore agree on several complementary actions rather than treating testing as the only response.

| Action                 | Example for R-01                                                                                               |
|------------------------|----------------------------------------------------------------------------------------------------------------|
| Development mitigation | Review and, where needed, change how the shop recovers from an uncertain payment outcome.                      |
| Testing action         | Simulate a lost response and check duplicate-charge prevention and transaction-state handling.                 |
| Contingency            | Use an agreed recovery or reconciliation procedure if the payment outcome cannot be established automatically. |
| Monitoring             | Review payment test results and relevant incidents to reassess the risk.                                       |

The contingency in this example would need to be defined and approved for the actual payment system, and completing any of the actions would not by itself establish that the risk had been reduced to an acceptable level. A **risk register** helps the team maintain the information needed to review such decisions throughout analysis and control. It can record the risk description, assessment and its basis, owner, planned actions, status, and review date or trigger. The team updates the register as decisions are made and evidence becomes available, rather than waiting until mitigation has been defined or completed. Its format and status values depend on the organization's needs, but the information must remain sufficiently current and accessible for those who need to act on it.

**Risk-based testing** uses information about product risks to guide the testing effort. Risk can influence test objectives and scope, the depth of coverage, the selected test levels, types, and techniques, and the effort allocated to test data and environments. It can also influence execution order, although dependencies and other constraints must be considered. The selected checks should address the particular failure and its consequences, so the testing response may differ even between risks with the same assessed level. For the three product risks identified earlier, the team selects the following responses to obtain relevant evidence.

| Risk ID | Risk level | Selected testing response                                                                              |
|---------|------------|--------------------------------------------------------------------------------------------------------|
| R-01    | High       | Simulate uncertain payment outcomes and check duplicate-charge prevention, recovery, and order status. |
| R-02    | Medium     | Check discount calculations and whether the accepted discount is carried into checkout.                |
| R-03    | Low        | Check that the selected profile preference is saved and displayed correctly.                           |

These responses show how risk informs what is tested without prescribing a fixed execution order. As testing progresses, the test manager uses results and other new information to reassess the risks and adapt the approach. The following example follows R-01 through that process, showing how the team maintains the risk record, prepares relevant tests, and reviews the evidence that remains unavailable.

!!! example "Using a payment risk to guide testing"

    An online shop is preparing a release that changes its integration with an external payment service. The team records R-01 in its risk register so that the assessment, responsibilities, planned actions, and review trigger remain visible throughout the work.

    | Risk register field | Example                                                                                               |
    |---------------------|-------------------------------------------------------------------------------------------------------|
    | Risk ID             | R-01                                                                                                  |
    | Risk type           | Product risk                                                                                          |
    | Description         | An uncertain payment outcome may lead to a duplicate charge or incorrect order status.                |
    | Likelihood          | Medium                                                                                                |
    | Impact              | High                                                                                                  |
    | Risk level          | High under the team's agreed assessment criteria                                                      |
    | Assessment basis    | The integration is changing, and incorrect recovery could have financial and customer consequences.   |
    | Risk owner          | Checkout product owner                                                                                |
    | Planned actions     | Review payment recovery behavior and test timeout, duplicate-request, and transaction-state handling. |
    | Status              | Open                                                                                                  |
    | Review trigger      | Payment integration test results become available or the integration changes.                         |

    The team uses R-01 to adapt its **test approach**. It prepares an environment in which relevant payment responses and failures can be simulated, selects integration tests for uncertain payment outcomes, and checks whether the shop maintains the specified transaction and order states. Selected UI tests examine what the customer is told when the payment outcome is uncertain. In designing these checks, the team does not assume that automatically retrying a request is a safe solution. If the first request succeeded but its response was lost, a retry could create a duplicate charge unless the payment design prevents it. Any proposed change to retry or recovery behavior is therefore assessed and tested against that design.

    When the results become available, the team reviews R-01. If the selected checks pass but an important provider failure condition could not be tested, the team records the missing evidence and reassesses the **residual risk**, meaning the risk that remains after the actions taken. The risk owner and authorized decision-makers use this information to determine whether further action is needed or the remaining risk can be accepted. Passing the selected tests does not automatically close the risk.

Risk review continues as the product, project conditions, and available evidence change. The test manager communicates changes in risk levels, outstanding actions, and residual risks so that stakeholders can make informed decisions about the testing effort. These decisions help establish which tests deserve earlier attention, while dependencies and available resources affect when those tests can run. The following section examines **Test Prioritization and Scheduling** and how teams establish relative test priorities and use them to prepare a feasible execution schedule.

## Test Prioritization and Scheduling

**Test prioritization** establishes the relative importance of selected tests so that the team can direct attention toward the testing objectives that matter most. **Test scheduling** uses those priorities together with execution prerequisites and available resources to determine when tests can actually run. A high-priority test may need to wait for an environment or dependency without becoming less important. The test manager works with the team and relevant stakeholders to make these decisions visible and organize a feasible execution schedule.

The team uses assessed product risks, requirement importance, and available coverage information to assign priorities. **Risk-based prioritization** considers how effectively a test can provide evidence about an identified product risk. A test does not automatically receive the same priority as the risk it addresses, since several tests may address that risk in different ways or provide overlapping evidence. **Requirement importance** is a separate consideration that reflects business or stakeholder priorities, including any mandatory obligations. It may be related to product risk, but it is not interchangeable with it.

**Coverage-based prioritization** considers the coverage a test provides against a defined criterion, such as specified requirements or code branches. Depending on the criterion, coverage information may come from requirements traceability, test design, previous execution, or code analysis. The team can consider both a test's total coverage and the **additional coverage** it would provide beyond tests already selected or executed. For example, the team is measuring coverage of five specified requirements. A test covering R1 and R2 has already been selected, so the team compares the additional coverage offered by two candidate tests.

| Candidate test | Requirements covered | Total coverage | Additional coverage |
|----------------|----------------------|----------------|---------------------|
| T-02           | R1, R2, R3           | 3 requirements | 1 requirement       |
| T-03           | R4, R5               | 2 requirements | 2 requirements      |

T-02 covers more requirements in total, but T-03 adds more coverage beyond the test already selected. The team considers this difference alongside the importance and product risks of the individual requirements, since a test covering many requirements is not necessarily more important than one covering a single critical requirement.

Teams may use a **weighted scoring model** to combine selected prioritization factors. For example, a team may assign High, Medium, and Low ratings values of 3, 2, and 1, then give a test's risk-related rating twice the weight of requirement importance. The team agrees how ratings, weights, ties, and mandatory tests will be handled and checks that related factors do not unintentionally count the same business impact twice. The following example applies the agreed model to three selected tests.

| Selected test                                             | Risk-related rating | Requirement importance | Weighted score |
|-----------------------------------------------------------|---------------------|------------------------|----------------|
| Check payment handling when the provider response is lost | High (3)            | High (3)               | 2 × 3 + 3 = 9  |
| Check that an accepted discount is carried into checkout  | High (3)            | Medium (2)             | 2 × 3 + 2 = 8  |
| Check an unchanged profile display preference             | Low (1)             | Low (1)                | 2 × 1 + 1 = 3  |

The payment test receives the highest score under this model. The ratings are illustrative team assessments, and the risk-related rating reflects the test's contribution to addressing product risk rather than automatically copying the risk level. The score is a team-defined decision aid, not an objective measurement, and it does not override mandatory obligations or execution prerequisites.

When preparing the **test schedule**, the team uses the assigned priorities to propose an execution order and identifies the prerequisites and resources needed for the selected tests. A genuine **execution dependency** exists when the selected execution arrangement requires an earlier activity to produce a state or result that a later test consumes. A required starting condition does not automatically create a dependency on another test case. Where practical, independently prepared starting conditions make tests easier to schedule and rerun.

| Test                                  | Required starting condition                                                | Execution dependency                              |
|---------------------------------------|----------------------------------------------------------------------------|---------------------------------------------------|
| T-10 Complete checkout                | An eligible cart and the required checkout services are available          | No preceding test is required in this arrangement |
| T-11 Cancel the created order         | The specific order created by T-10 exists and is eligible for cancellation | T-10 must complete successfully first             |
| T-12 Check a saved profile preference | A suitable account is prepared as test data                                | No dependency on an account-creation test         |

The team adjusts the proposed order to respect these dependencies and considers environment and test data availability, people, tools, expected duration, and opportunities for parallel execution. A high-priority test may therefore be scheduled after a lower-priority prerequisite or remain blocked while other ready tests proceed. The team records significant blockers and reviews the schedule as conditions change without automatically changing the affected tests' priorities.

!!! example "Prioritizing and scheduling tests for an online shop release"

    An online shop is preparing a release that changes discount calculations and payment handling. The team has assigned High priority to the selected payment and discount tests and Low priority to the profile preference test. It now considers which tests can actually run.

    | Selected test                  | Assigned priority | Current condition                          | Scheduling decision                                                      |
    |--------------------------------|-------------------|--------------------------------------------|--------------------------------------------------------------------------|
    | Payment response lost          | High              | Payment simulation environment unavailable | Record the blocker and address the prerequisite                          |
    | Discount carried into checkout | High              | Ready                                      | Execute while the payment test is blocked                                |
    | Profile display preference     | Low               | Ready                                      | Execute when capacity is available without delaying higher-priority work |

    If the discount test reveals an incorrect checkout total, the team reviews related tests and any coverage gaps to determine whether they deserve earlier attention. When the payment environment becomes available, the team updates the schedule to include the blocked test. The payment test remains at High priority throughout the delay.

The team reviews test priorities and the execution schedule as defects, coverage gaps, changes in risk, and blockers become known. Keeping the schedule feasible also requires an understanding of the effort involved and the resources available to perform the selected activities. The following section examines **Test Estimation and Resource Allocation** and how teams use estimates to plan testing work and allocate the resources needed to carry it out.

## Test Estimation and Resource Allocation

**Test estimation** forecasts the effort, duration, and cost required to carry out a defined scope of testing. These estimates help the team prepare a feasible test schedule and determine which resources are needed. Estimation, prioritization, scheduling, and resource allocation influence one another, so the team may revise its decisions as the scope, risks, or delivery conditions change.

**Effort** represents the amount of work required, commonly expressed in person-hours or person-days. **Duration** represents the elapsed time needed to complete that work, taking account of availability, dependencies, and activities that can run in parallel. **Cost** reflects the resources used, including people and any relevant environment, tool, or service costs. An estimate of 40 person-hours therefore does not, by itself, establish when testing will finish.

The team defines what the estimate includes before selecting an estimation technique. Depending on the testing scope, this may include test analysis and design, preparing test data and environments, executing tests, investigating failures, performing confirmation and regression testing, reporting results, and completing testing activities. Larger activities can be broken into smaller tasks that are easier to estimate and review. The team records important assumptions and uncertainties so that changes to the estimate can be understood.

**Metrics-based estimation** uses relevant historical data or measurements from the current testing effort. One method is **ratio-based estimation**, where the team applies a relationship observed in comparable work.

$$
\text{Estimated testing effort} =
\text{Estimated development effort}
\times
\frac{\text{Historical testing effort}}
{\text{Historical development effort}}
$$

For example, previous projects may have required 2 person-days of testing for every 3 person-days of development. Applying that ratio to a development estimate of 600 person-days gives an initial testing estimate of 400 person-days.

$$
\text{Estimated testing effort} =
600 \times \frac{2}{3}
= 400 \text{ person-days}
$$

The team checks whether the historical ratio remains appropriate for the current scope, risks, technology, and definition of testing effort.

**Extrapolation** uses observed progress to estimate remaining work. For comparable tasks, the team can calculate an average from the effort already spent.

$$
\text{Average effort per task} =
\frac{\text{Observed testing effort}}
{\text{Number of completed comparable tasks}}
$$

For example, if a team spent 40 person-hours completing a representative group of 20 comparable testing tasks, the observed average is 2 person-hours per task.

$$
\text{Average effort per task} =
\frac{40}{20}
= 2 \text{ person-hours}
$$

The team can then apply that average to the number of comparable tasks remaining.

$$
\text{Estimated remaining effort} =
\text{Average effort per task}
\times
\text{Number of remaining comparable tasks}
$$

If 30 comparable tasks remain, the initial estimate is 60 person-hours.

$$
\text{Estimated remaining effort} =
2 \times 30
= 60 \text{ person-hours}
$$

The team reviews this estimate if the remaining tasks differ in complexity or if the observed work excluded activities such as defect investigation and confirmation testing.

**Expert-based estimation** uses the knowledge and judgement of people familiar with the work. In **Wideband Delphi**, participants prepare independent estimates, discuss differences and assumptions, and estimate again as needed. For example, initial estimates of 8, 10, and 12 hours may reveal different assumptions about test data preparation. After resolving those assumptions, the participants may agree on an estimate or retain a range where uncertainty remains.

**Three-point estimation** considers an optimistic estimate \(O\), a most likely estimate \(M\), and a pessimistic estimate \(P\). One method uses the PERT-weighted formula, which gives greater weight to the most likely estimate.

$$
\text{PERT-weighted estimate} =
\frac{O + 4M + P}{6}
$$

If the optimistic estimate is 6 hours, the most likely estimate is 9 hours, and the pessimistic estimate is 18 hours, the weighted estimate is 10 hours.

$$
\text{PERT-weighted estimate} =
\frac{6 + 4 \times 9 + 18}{6}
= 10 \text{ hours}
$$

The PERT approximation for **standard deviation** uses the difference between the pessimistic and optimistic estimates to provide an indication of uncertainty under the method's assumptions.

$$
\text{Estimated standard deviation} =
\frac{P - O}{6}
$$

For the same estimates, the result is 2 hours.

$$
\text{Estimated standard deviation} =
\frac{18 - 6}{6}
= 2 \text{ hours}
$$

This result does not guarantee completion within 8 to 12 hours. The team considers the underlying risks and the confidence needed when deciding how much contingency to allow.

**Resource allocation** assigns the people, capacity, environments, tools, and other resources needed for the planned testing. The team considers the skills required, actual availability, competing responsibilities, and any constraints on shared resources. Adding testers does not necessarily reduce duration in direct proportion, since some activities depend on earlier results or cannot be performed concurrently. The team uses the effort estimates and these constraints to assess whether the proposed schedule is feasible.

!!! example "Estimating and allocating resources for checkout testing"

    An online shop is preparing a release that changes discount calculations and payment handling. The team breaks the selected testing work into activities and prepares the following initial effort estimate.

    | Testing activity                                                                 | Estimated effort    |
    |----------------------------------------------------------------------------------|---------------------|
    | Analyze the changes and prepare the selected tests                               | 8 person-hours      |
    | Prepare test data and the payment simulation environment                         | 6 person-hours      |
    | Execute the selected discount and payment tests                                  | 14 person-hours     |
    | Investigate failures and perform anticipated confirmation and regression testing | 10 person-hours     |
    | Report results and complete the planned testing activities                       | 2 person-hours      |
    | **Total**                                                                        | **40 person-hours** |

    The team allocates a tester with payment integration experience to the payment checks and another tester to the discount checks. Some execution can proceed in parallel, but the payment tests require the simulation environment to be ready. The 40 person-hours represent estimated effort rather than a commitment to complete testing in 20 elapsed hours with two testers.

    If the payment environment becomes unavailable or the release requires more confirmation testing than anticipated, the team updates the remaining effort estimate and schedule. It communicates the effect on planned coverage and completion to the relevant stakeholders rather than assuming that the original estimate still applies.

Estimates are reviewed as actual effort, test results, scope changes, and resource availability become known. Comparing estimated and actual effort also provides information that can improve future estimates. The following section examines **Test Reporting Strategy and Escalation** and how teams decide which testing information to communicate, to whom, and when issues require further action.

## Test Reporting Strategy and Escalation

A **test reporting strategy** defines how information about testing will be communicated to support monitoring, control, and stakeholder decisions. It establishes who needs the information, what they need to know, when and how it will be provided, and who is responsible for preparing and acting on it. The team plans reporting and escalation alongside the testing effort and reviews these arrangements when project conditions change.

**Test deliverables** provide the evidence on which reporting is based. Depending on the testing scope, they may include test plans, test cases, execution records, defect reports, traceability information, and test progress and completion reports. The reporting strategy identifies which information must be maintained and shared rather than requiring every stakeholder to receive every artifact. Responsibilities for preparing, reviewing, and receiving reports are agreed for the project and may be assigned differently across teams.

The team selects **reporting content** according to the audience and the decisions it needs to make. People coordinating daily testing may need detailed information about blocked tests, environment availability, and defects awaiting investigation. Product and delivery stakeholders may need a concise view of progress against the plan, coverage of important requirements and risks, significant unresolved issues, and the forecast for completing the selected testing. Reports identify the relevant scope, build, and reporting period, and distinguish observed results from estimates or conclusions about product quality.

**Reporting frequency** may be based on a regular schedule, a milestone, or an event. A team may use a dashboard for current execution information, a regular test progress report for reviewing deviations from the plan, and a test completion report to summarize outcomes, limitations, and residual risks at the end of a testing effort. The reporting strategy also identifies the communication channels and the people responsible for keeping the information current. A report supports a decision but does not, by itself, authorize a release. The reporting strategy brings these decisions together so that each audience receives information suited to its responsibilities. For example, an online shop team may agree the following reporting arrangements for a release that changes checkout and payment handling.

| Reporting arrangement  | Audience                                                                      | Information provided                                                                              | Timing and channel                                                                 | Responsibility                                              |
|------------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|-------------------------------------------------------------|
| Execution dashboard    | Testers and test lead                                                         | Current execution status, blocked tests, and linked defects                                       | Updated as execution records change in the test management tool                    | Testers maintain records and the test lead reviews progress |
| Test progress report   | Test lead, product owner, and delivery stakeholders                           | Progress against plan, coverage of important risks, significant blockers, and completion forecast | Daily during the agreed checkout test period through the project reporting channel | Test lead prepares and shares the report                    |
| Test completion report | Stakeholders responsible for evaluating test completion and release readiness | Testing performed, results, limitations, unresolved issues, and residual risks                    | At completion of the selected testing effort in the agreed report repository       | Test lead prepares the report for stakeholder review        |
| Urgent escalation      | Environment owner and authorized delivery decision-makers                     | Blocker, supporting evidence, impact on the testing objective, and decision required              | When the agreed escalation trigger is met through the urgent project channel       | Test lead initiates and follows up on the escalation        |

**Escalation** brings an issue to someone who can make or coordinate a decision when the issue cannot be adequately resolved within the team's agreed responsibilities or time constraints. The team defines escalation triggers according to the testing objectives, product risks, delivery commitments, and any applicable obligations. Triggers may include a defect presenting an unacceptable product risk, a blocker threatening an agreed milestone, or a delay that exceeds an agreed resolution target. Urgent issues are communicated through the agreed escalation route without waiting for the next routine report.

An escalation communicates the issue, the supporting evidence, its known or potential impact, actions already taken, and the decision or assistance required. It identifies the responsible recipient and the time by which a response is needed. The team records the resulting decision and follows up on agreed actions. If the issue remains unresolved, it uses the next agreed escalation route. Decisions to change scope, accept residual risk, or proceed with a release remain with the people authorized to make them.

!!! example "Escalating a blocked payment test"

    An online shop is preparing a release that changes checkout and payment handling. The test reporting strategy requires the team to report progress against the selected high-risk checkout tests and to escalate any blocker that threatens completion of those tests before the release readiness review.

    The payment simulation environment becomes unavailable, preventing the team from testing how the shop handles a lost payment-provider response. The tester records the affected test as blocked and preserves the relevant environment evidence. The test lead determines that the blocker threatens the agreed testing objective and communicates the escalation through the agreed project channel.

    | Escalation field  | Example                                                                                                                    |
    |-------------------|----------------------------------------------------------------------------------------------------------------------------|
    | Issue             | The payment simulation environment is unavailable                                                                          |
    | Affected scope    | Selected checkout test for a lost payment-provider response on Build A                                                     |
    | Evidence          | Blocked execution record and linked environment incident                                                                   |
    | Impact            | The team cannot obtain the planned evidence about duplicate-charge prevention and order status before the readiness review |
    | Actions taken     | Recorded the blocker, contacted the environment owner, and continued other ready tests                                     |
    | Decision required | Confirm whether the environment can be restored in time or whether the testing schedule needs to change                    |
    | Recipient         | Environment owner and authorized delivery decision-makers                                                                  |
    | Response needed   | Before the release readiness review                                                                                        |

    If the environment is not restored in time, the team reports the missing evidence and residual risk. The authorized stakeholders decide how to proceed, and the team records the decision and any follow-up actions. The blocked test is not reported as passed or treated as evidence that the payment risk has been resolved.

A reporting strategy makes testing information available for the decisions it is intended to support, while escalation provides a route for issues requiring timely action or additional authority. The following section examines **Test Coordination and Communication** and how people work together to align testing activities, responsibilities, and dependencies throughout delivery.

## Test Coordination and Communication

**Test coordination** aligns testing activities, responsibilities, and dependencies so that people can carry out the planned testing effectively. It takes place throughout the testing effort, from preparing the test approach and schedule to investigating results and completing testing activities. **Communication** supports this coordination by helping the people involved exchange information, resolve questions, and understand decisions that affect their work.

**Test governance** establishes the responsibilities, decision authority, and agreed processes within which testing is managed. It identifies who can make decisions about matters such as changes to the testing scope, allocation of resources, and acceptance of residual risks. The arrangements depend on the organization and project. A larger project may use a steering group or another governance body for certain decisions, while a smaller team may assign those responsibilities directly to named roles or individuals.

During planning and execution, the team coordinates the **dependencies and shared resources** needed for testing. This may involve agreeing when a build will be available, preparing suitable test data, reserving a shared environment, or arranging support from developers and external service providers. The people involved make the required starting conditions and handovers clear so that one activity does not unexpectedly prevent another from proceeding. When a dependency changes, the team identifies the affected work and coordinates the necessary adjustments.

The team may record coordination arrangements in the test plan or another shared working document. These arrangements identify the people involved, the dependencies they need to manage, and the agreements required before related activities can proceed. For an online shop release, the team may establish the following arrangements for checkout testing.

| Coordination area     | Participants                                          | Agreement or handover                                                                                    |
|-----------------------|-------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Build availability    | Test lead and developers                              | Confirm which build will be available for the selected checkout tests and when it can be used            |
| Test data             | Testers and the people responsible for preparing data | Prepare suitable customer and cart data and confirm the required starting conditions                     |
| Payment environment   | Test lead and environment support team                | Agree access to the payment simulation environment and identify who will investigate availability issues |
| Failure investigation | Testers and developers                                | Share the observed result and supporting evidence and agree the next investigation action                |
| Confirmation testing  | Testers and developers                                | Identify the corrected build and coordinate when the affected tests can be rerun                         |
| Testing decisions     | Test lead and authorized stakeholders                 | Confirm who can approve changes to testing scope, resources, or the handling of residual risks           |

The team selects **communication methods** according to the purpose and urgency of the exchange. A short discussion may help testers and developers investigate an unexpected result, while a shared work item can preserve the evidence, agreed action, and responsible person. Meetings can help teams resolve dependencies or make decisions that require several participants. Dashboards and reports provide shared information where appropriate, but they do not replace direct coordination when an issue requires action. Important decisions and changes are recorded where the affected people can find them.

**Conflict resolution** is also part of coordination. Testers and developers may disagree about whether observed behavior is a defect, or stakeholders may have different views about the significance of an unresolved issue. The people involved examine the relevant requirements, test evidence, and risks to clarify the disagreement. If a decision remains outside their authority or cannot be reached within the required time, they use the agreed escalation route. The resulting decision, its rationale, and any follow-up responsibilities are communicated to the affected participants.

!!! example "Coordinating checkout testing across teams"

    An online shop is preparing a release that changes discount calculations and payment handling. The test lead and the participating teams have agreed the prerequisites and handovers for the selected checkout tests.

    The payment environment becomes unavailable while discount testing can still proceed. The team confirms which tests are affected, agrees who will investigate the environment issue, and adjusts the use of the available testers. It records the blocker and communicates the revised arrangements to the people responsible for the dependent work. If the delay threatens an agreed testing objective, the team uses the reporting and escalation arrangements established for the release.

    When the environment is restored, the team confirms that the required build and test data are still suitable before resuming the payment tests. The testers share any resulting failures with the developers for investigation, and the team coordinates the availability of a corrected build and the required confirmation testing. These exchanges keep the related activities aligned without treating an environment recovery or a developer's correction as evidence that the affected tests have passed.

Effective coordination depends on clear responsibilities, timely exchanges, and follow-through on agreed actions. The [Test Management Summary](../summary.md) brings together the main concepts covered in this chapter.
