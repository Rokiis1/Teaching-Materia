# Level 3

## Table of Contents: Test Management

- [Test Monitoring and Control](#test-monitoring-and-control)
- [Test Metrics and Progress Tracking](#test-metrics-and-progress-tracking)
- [Test Coverage](#test-coverage)
- [Requirements Traceability](#requirements-traceability)
- [Test Reporting](#test-reporting)
- [Test Closure](#test-closure)

**Test Management Level 3** examines how teams monitor testing progress, evaluate results, and use evidence to guide testing decisions. It explains how metrics, coverage information, and requirements traceability help teams assess progress against the test plan, identify gaps, and determine when corrective action is needed. It also examines how teams report testing status and results, communicate outstanding defects and risks, and evaluate and document the completion of testing activities.

## Test Monitoring and Control

**Test monitoring and control** help teams assess progress towards test objectives and decide when adjustments are needed. They apply throughout the testing process. Monitoring involves collecting and evaluating information about testing, including comparing actual progress against the test plan, while control uses that information to guide actions needed to meet the test objectives **(ISTQB, 2024, Sections 1.4.1 and 5.3)**. Together, they form a feedback loop in which teams can monitor the effects of their decisions and make further adjustments when necessary.

![Test monitoring and control process showing progress assessment, control actions, and a continuous feedback loop](./assets/images/test_monitoring_control.png)

**Test monitoring** involves collecting and evaluating information about testing against the test plan, objectives, and relevant criteria. During preparation, a team might monitor whether test cases, environments, and test data will be ready when needed. During execution, it might examine test results, coverage, unresolved defects, and blocked tests. This information helps the team assess both progress and the risks that remain. For example, checkout testing for an online shop might be progressing according to schedule while tests of a high-risk payment function remain blocked. The number of completed tests alone would not reveal the significance of that gap.

**Test control** involves taking action in response to monitoring information to help achieve the test objectives. If an environment problem blocks payment testing, the team might escalate the issue, revise the execution schedule, or prioritize other tests that can proceed. It can then monitor whether the environment becomes available and reassess the effect of the delay on the remaining work. If the proposed response changes the agreed testing scope or leaves a significant risk unaddressed, the team communicates the implications and seeks the appropriate decision or agreement from stakeholders. Control may also require updates to the test plan.

Dashboards, defect tracking systems, and status trackers can make monitoring information accessible, but their usefulness depends on accurate, timely data and its interpretation. The following section examines **Test Metrics and Progress Tracking** and explains how teams use defined measures to evaluate and communicate testing progress.

## Test Metrics and Progress Tracking

**Test metrics** are quantitative measures that support test monitoring and control by helping teams evaluate testing progress, results, and risks against their objectives. Teams select metrics according to the questions they need to answer, such as whether test preparation is on schedule, how much planned execution remains, or whether unresolved defects affect an important capability **(ISTQB, 2024, Section 5.3.1)**. **Progress tracking** involves examining relevant measures over time and comparing actual progress with the test plan.

Metrics can describe different aspects of testing. During preparation, a team might track how many test cases are ready for execution or whether required environments and test data are available. During execution, it might track the current status of planned test cases alongside defect severity, priority, and status. Consistent interpretation requires a defined scope, reporting period, and counting method. For example, a report should distinguish the number of test cases executed from the number of execution attempts, since one test case may be run several times. Teams should also account for changes to the planned test set when comparing results across reporting periods.

Teams can summarize metrics in a **test progress report** to communicate progress, deviations from the plan, and significant impediments **(ISTQB, 2024, Section 5.3.2)**. The following example illustrates how execution metrics can help a team assess progress at a planned milestone. Test reporting is examined later in this level.

!!! example "Calculating and interpreting test execution metrics"

    An online shop has **100 planned system test cases**, of which 80 were expected to be executed by the reporting milestone. The table shows the current status of each planned test case, with each case counted once.

    | Test status | Number of test cases |
    |-------------|----------------------|
    | Passed      | 65                   |
    | Failed      | 5                    |
    | Blocked     | 10                   |
    | Not yet run | 20                   |
    | **Total**   | **100**              |

    For this example, blocked tests count as not executed. The team has executed **70 of 100 test cases**, giving execution progress of **70 percent**. This is **10 test cases behind the plan**. The pass rate among executed tests is approximately **93 percent**, calculated from 65 passed cases out of 70 executed cases.

    The figures do not explain the significance of the remaining work. The 10 blocked cases depend on an unavailable payment environment, so the team needs to assess the associated risk alongside the five failed cases. Comparing these measures at the next milestone will help the team determine whether progress is recovering.

Metrics are most useful when they are timely and interpreted alongside information about risks, defects, and impediments. Execution progress and pass rate do not establish release readiness or show which requirements, risks, or parts of the software have been tested. The following section examines **Test Coverage** and how teams assess the extent of testing.

## Test Coverage

**Test coverage** measures the extent to which selected **coverage items**, such as requirements, test conditions, test scenarios, or code statements, have been addressed by testing. A team defines the items in scope and the criterion each must meet to count as covered. It can then assess coverage, identify gaps, and use the results to support test monitoring and control. Different coverage measures answer different questions about what testing has addressed.

**Requirements coverage** measures the proportion of requirements in scope that meet a defined coverage criterion. During test preparation, a team may assess how many requirements are addressed by designed test cases. During execution, it may assess how many requirements have had relevant specified behavior exercised by at least one associated test. Under these criteria, a requirement can count as covered by test design before execution begins and can count as exercised even if a test fails. Neither measure establishes that every test condition derived from the requirement has been exercised or that the requirement has been satisfied.

**Functional coverage** assesses the extent to which selected aspects of specified functional behavior have been addressed by testing. A team may measure coverage of identified functional test conditions or selected test scenarios. It may also use [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/) to identify more specific coverage items, such as equivalence partitions, boundary value coverage items, feasible decision rules, state transitions, or use case scenarios. The coverage results calculated using these techniques can be reported directly in Test Management. For example, equivalence partition coverage for discount eligibility can show whether tests have exercised both eligible and ineligible cart totals, even when the discount requirement already counts as exercised under a broader requirements criterion.

```mermaid
flowchart LR
    A["Specified functional behavior"] --> B["Select coverage items and criterion"]
    B --> C["Functional test conditions"]
    B --> D["Selected test scenarios"]
    B --> E["Technique-specific coverage items"]
    C --> F["Assess using test evidence"]
    D --> F
    E --> F
    F --> G["Report each selected measure"]
```

The diagram shows possible choices of functional coverage items rather than mandatory stages of test design. Each selected measure retains its own scope and counting criterion. A team can therefore report several complementary measures for the same functionality without treating them as one percentage.

**Code coverage** measures the proportion of specified code elements exercised during execution. Statement coverage counts executable statements, while branch coverage counts branches. These measures are examined in [White-Box Testing Techniques](../../test_case_design/white_box_testing_techniques/). A coverage tool can collect the measurements while tests run, including tests designed using black-box techniques. Code coverage provides evidence about executed code, but it does not establish that all requirements have been tested or that the executed code is correct.

```mermaid
flowchart LR
    A["Selected code scope"] --> C["Coverage tool"]
    B["Test execution"] --> C
    C --> D["Code coverage report"]
    D --> E["Statement coverage"]
    D --> F["Branch coverage"]
```

To calculate a **coverage percentage**, the team identifies the applicable coverage items in scope, defines the counting criterion, and examines the evidence to determine how many distinct items meet it. Each item is counted once for that measure, even if several tests cover it. When the total number of applicable items is greater than zero, the team uses the following general formula.

$$
\text{Coverage (\%)} =
\frac{\text{Number of items meeting the coverage criterion}}
{\text{Total number of applicable items in scope}}
\times 100
$$

The formulas associated with individual test design techniques apply this same calculation to their defined coverage items. For example, equivalence partition coverage uses exercised partitions as the numerator and identified partitions as the denominator. Test Management can collect these technique-specific results alongside requirements and code coverage in a **test coverage summary**. The summary identifies the scope, reporting point, measures, and counting criteria so that readers can interpret the results.

!!! example "Calculating and summarizing test coverage for an online shop"

    At a system testing milestone, an online shop team has **20 requirements** in scope and has separately identified **eight checkout scenarios**. For a discount eligibility condition, it has also identified two equivalence partitions representing eligible and ineligible cart totals. The team assesses coverage using the test design and execution records for the current build.

    To calculate **requirements coverage by execution**, the team first defines its coverage items as the 20 requirements in scope. It counts a requirement as exercised when at least one associated test has exercised relevant specified behavior. Reviewing the execution records shows that 15 distinct requirements meet this criterion. The team therefore substitutes 15 as the number of covered items and 20 as the total number of applicable items.

    $$
    \text{Requirements coverage by execution} =
    \frac{15}{20} \times 100 = 75\%
    $$

    The result means that 75 percent of the requirements meet the selected execution criterion. The team identifies the remaining gap by subtracting 15 from 20, leaving **five requirements** that have not yet met it.

    The team applies the same general calculation to its other selected measures. For equivalence partition coverage, it uses the coverage items and criterion defined by Equivalence Partitioning rather than counting requirements or test cases. The following summary brings the results together without changing their definitions.

    | Coverage area | Specific measure                        | Counting criterion                                                 | Calculation   | Result       |
    |---------------|-----------------------------------------|--------------------------------------------------------------------|---------------|--------------|
    | Requirements  | Requirements addressed by test design   | At least one designed test case addresses the requirement          | 20/20 × 100   | 100%         |
    | Requirements  | Requirements exercised                  | At least one associated test exercises relevant specified behavior | 15/20 × 100   | 75%          |
    | Functional    | Selected checkout scenarios exercised   | A test exercises the defined scenario                              | 6/8 × 100     | 75%          |
    | Functional    | Discount equivalence partition coverage | A test exercises an identified partition                           | 1/2 × 100     | 50%          |
    | Code          | Statement coverage                      | An executable statement in the selected code scope is executed     | Not available | Not measured |

    The summary shows that all requirements are addressed by test design, while five requirements and two selected checkout scenarios remain unexercised under their respective criteria. The discount partition result identifies a more specific gap. A test has exercised the eligible cart total partition, but the ineligible partition remains unexercised. The discount requirement can therefore count as exercised while its equivalence partition coverage is only 50 percent.

    A test associated with the payment requirement failed after exercising relevant behavior. The requirement contributes to execution coverage, but the failure remains visible in the test results and requires investigation. Statement coverage has not been measured, so the team cannot calculate a percentage and does not report zero coverage.

    The team uses the summary to decide which gaps require attention before the next milestone. It does not average the reported percentages because they count different, potentially overlapping items. The summary is a consolidated view of coverage results rather than a single overall coverage percentage.

Coverage figures should be supported by evidence showing which items met the defined criterion. Depending on the measure, this evidence may come from test design records, execution results, or a **code coverage report**. Teams use the underlying records to identify uncovered items, assess their significance, and compare achieved coverage with agreed objectives.

Even **100 percent coverage** means only that every item in scope met the selected criterion. It does not establish that the software is correct or that testing is complete. Teams evaluate coverage alongside test results, product risks, and completion criteria when deciding whether further testing is needed or remaining risks can be accepted. The following section examines how **Requirements Traceability** supports coverage assessment.

## Requirements Traceability

**Requirements traceability** is the ability to follow the relationships between requirements and the work products associated with them, including test conditions, test cases, execution results, and defect reports. These relationships help a team determine how a requirement is being tested and find the evidence produced by that testing. Traceability also supports the coverage assessment introduced in the previous section by making the relevant evidence available for evaluation.

![Forward and backward requirements traceability diagram](./assets/images/requirements_traceability.png)

Traceability works in both directions. **Forward traceability** allows a team to start with a requirement and find the test cases that address it, their execution results, and any associated defects. **Backward traceability** allows the team to start with a test case or result and identify the requirement it relates to. For example, when a checkout test fails, the team can use the links to find the affected requirement and assess the significance of the failure. A test without a requirement link is not necessarily unnecessary, since it may address another part of the test basis, such as an identified product risk.

Teams can maintain these relationships in a **requirements traceability matrix** or through links in a test management tool. A matrix commonly identifies each requirement and its associated test cases. It may also include references to test conditions, test scenarios, execution records, and defect reports where these are maintained and useful for traceability. **Test Scenario IDs** can be included when separately identified scenarios form part of the test design, but they are not required when test cases are derived directly from requirements, test conditions, or other relevant parts of the test basis. One requirement may need several tests, and one test may address several requirements. The records should therefore preserve the actual relationships rather than impose a fixed sequence from requirement to scenario to test case.

To assess requirements coverage, the team starts with a requirement, follows its links to the associated tests, and checks the relevant test design or execution evidence. It then applies the chosen coverage criterion and records whether the requirement meets it. **Traceability provides the links to the evidence, while the coverage criterion determines how the requirement is counted.** The team must still evaluate what the evidence demonstrates about the specified behavior.

!!! example "Tracing a payment requirement to test evidence"

    An online shop has a requirement identified as **REQ-12** stating that an order must be confirmed only after payment approval. The team designs tests for approved and declined payments and maintains links to their execution records for **Build A**.

    | Requirement | Test case                                        | Execution record | Result | Linked defect |
    |-------------|--------------------------------------------------|------------------|--------|---------------|
    | REQ-01      | TC-31 Confirm order after payment approval       | RUN-01           | Passed | None          |
    | REQ-02      | TC-32 Do not confirm order after payment decline | RUN-02           | Failed | DEF-8         |

    Starting from REQ-12, the team finds both associated test cases and their execution records. RUN-31 shows that the order was confirmed after payment approval. RUN-32 shows that the order was incorrectly confirmed after payment decline, and the team linked the failure to DEF-8. Starting from DEF-8, the team can follow the relationships back through RUN-32 and TC-32 to REQ-12.

    To assess requirements coverage by execution, the team checks whether at least one associated test exercised relevant specified behavior on Build A. REQ-12 meets that criterion and contributes one covered requirement to the calculation introduced in the previous section. The failed result does not remove it from that count, but it provides evidence that the specified behavior was not satisfied in the declined-payment test. The team therefore reports the coverage result and the defect separately.

Traceability is also useful when requirements change. Through **change impact analysis**, a team can follow the links from a changed requirement to test conditions and test cases that may need review, then identify relevant tests for execution. The links provide a starting point rather than a complete impact assessment, since a change may also affect shared components, related requirements, or behavior not represented in the existing records. Teams need to maintain traceability as requirements and tests evolve, and execution evidence should identify the relevant build or version so that an old result is not mistaken for current evidence.

The value of traceability depends on the accuracy and completeness of the relationships maintained. Teams use these relationships to locate evidence, investigate gaps, and support testing decisions, while evaluating whether the linked tests adequately address the relevant behavior. The following section examines **Test Reporting** and how teams communicate significant results, gaps, and risks to stakeholders.

## Test Reporting

**Test reporting** communicates testing progress, results, and remaining risks to stakeholders so that they can make informed decisions. It brings together evidence from test monitoring, metrics, coverage assessments, and defect records, then explains what that evidence means in relation to the test objectives and plan. A useful report does not simply present figures. It identifies significant deviations, explains their implications, and makes clear which issues or decisions need attention.

The content and level of detail depend on the audience and purpose of the report. Testers and developers may need individual execution results and defect references to investigate failures, while project managers and product owners may need a concise account of progress, outstanding product risks, and decisions affecting the schedule or scope. A management-level test report summarizes information across testing activities, while individual execution records provide detailed evidence for particular test runs. Teams can provide reports through written documents, dashboards, or test management tools, with links to supporting evidence where needed.

A **test progress report** communicates the state of testing while activities are in progress. It identifies the reporting period or milestone, the relevant build or version, and the testing scope. It summarizes progress against the plan, significant test results, coverage gaps, unresolved defects, and impediments. It also explains how these findings affect the remaining work and identifies planned actions or decisions needed from stakeholders. Reports may be produced at agreed intervals, at milestones, or when a significant issue requires attention.

!!! example "Reporting system testing progress for an online shop"

    At a system testing milestone for **Build A**, the test manager prepares a test progress report using the evidence collected in the preceding sections. The report summarizes the current position and highlights the payment testing issues that require attention.

    | Reporting area        | Summary                                                                                                |
    |-----------------------|--------------------------------------------------------------------------------------------------------|
    | Progress against plan | 70 of 100 planned test cases have been executed against a milestone target of 80                       |
    | Execution results     | 65 passed, 5 failed, 10 are blocked, and 20 have not yet been run                                      |
    | Requirements coverage | 15 of 20 requirements meet the defined execution coverage criterion                                    |
    | Significant defect    | DEF-8 concerns an order being incorrectly confirmed after payment decline                              |
    | Impediment            | 10 test cases are blocked, including payment tests affected by the unavailable payment test environment|
    | Next actions          | Restore the environment, investigate DEF-8, and reassess the remaining payment tests and schedule      |

    The report shows that execution is ten test cases behind the milestone target. The 70 executed cases comprise 65 passed and 5 failed cases. The 10 blocked cases and 20 cases not yet run are excluded from that execution count, and each planned case is counted once according to its current status. The requirements coverage figure shows that 15 requirements meet the selected execution criterion, while the traceability records identify which requirements they are. DEF-8 remains significant because exercising the payment requirement does not establish that its behavior is correct. The team uses these findings to prioritize the environment problem and defect investigation, then reassesses the remaining work and schedule.

A **test completion report** summarizes testing at a defined completion point, such as the end of a test level or project. It describes the scope tested, significant results, deviations from the test plan and their reasons, and the extent to which test objectives and exit criteria were met. It identifies planned testing that was not completed, unresolved defects, and **residual risks** that remain after testing. It may also record lessons learned and recommendations for subsequent work. The report gives stakeholders a basis for deciding whether further testing is needed or whether the remaining risks can be accepted. A completion report can document unmet exit criteria and does not itself authorize a release.

Both report types need accurate, current information and a clearly defined scope. Teams should distinguish execution progress, pass rates, coverage, and defect status because these measures answer different questions. They should also make limitations visible, such as unavailable coverage data or tests blocked by an environment problem, and provide references to supporting test results and defect reports. This gives stakeholders a clear account of the testing position and any outstanding issues. The following section examines **Test Closure** and how teams conclude testing activities, preserve testware, and hand over outstanding work.

## Test Closure

**Test closure** brings testing activities to a conclusion at a defined point, such as the end of a test level, iteration, release, or project, or when testing is stopped. The team accounts for outstanding work, preserves useful testware and evidence, hands over matters requiring further attention, and identifies improvements for future testing. Closure does not establish that the software is free of defects or that all test objectives have been achieved. The **test completion report** communicates the outcome and remaining risks, while closure activities ensure that the testing work is concluded in an organized way.

As part of closure, the team confirms and records the final position against the agreed **exit criteria**, including any criteria that have not been met. It identifies unfinished tests, unresolved defects, and remaining product risks, then arranges for the appropriate people to follow up on them. The handover should make the current status, supporting evidence, responsibility, and any agreed next actions clear. Handing over a defect does not resolve it, and recording a risk does not mean that an authorized stakeholder has accepted it.

The team also preserves useful **testware**, including test cases, automated tests, test data definitions, and relevant execution evidence. Records should identify the applicable software build or version and retain links needed to understand the results. This allows future teams to find and reuse the material for regression testing, maintenance, or further development. Test environments, accounts, tools, and other resources are released or handed over as appropriate. Resources needed for continuing work or future testing may remain available.

Closure provides an opportunity to review what helped or hindered testing and identify practical improvements. The team records agreed improvement actions, including responsibility and intended follow-up where appropriate, so that lessons from the completed work can inform subsequent test planning. It also finalizes the test completion report to reflect the recorded completion position and any outstanding work or risks.

!!! example "Concluding system testing for an online shop"

    At the agreed completion point for system testing on **Build A**, the team records that payment defect **DEF-8** remains unresolved and that some planned payment testing has not been completed. It confirms the defect's current status and responsible owner, preserves the linked payment test cases and execution evidence, and hands over the unfinished testing with its required follow-up actions. The team also records an improvement action to address payment test environment availability in future test planning.

    The test completion report reflects the final position against the exit criteria, the outstanding defect, and the testing limitations. **Closing the system testing activity does not close DEF-8 or authorize the release.** Any decision to proceed with the remaining risk belongs to the stakeholders authorized to make that decision.

Effective test management uses evidence about progress, coverage, results, and remaining risks to guide testing decisions throughout the work. [Test Management Level 4](../4_level/4_test_management.md) builds on these practices by examining how teams select and adapt their test approach, use risk to prioritize testing, estimate and allocate resources, and establish reporting, escalation, and coordination arrangements that support the testing objectives.
