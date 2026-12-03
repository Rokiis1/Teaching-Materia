# Test Monitoring, Control, and Completion

## Table of Contents: Test Monitoring, Control, and Completion

- [Test Monitoring and Control](#test-monitoring-and-control)
- [Traceability in Software Testing](#traceability-in-software-testing)
- [Test Coverage](#test-coverage)
- [Test Progress Reporting and Escalation](#test-progress-reporting-and-escalation)
- [Test Completion and Completion Reporting](#test-completion-and-completion-reporting)

This chapter examines how teams monitor testing activities against the test plan, derive and interpret test metrics, and determine appropriate control actions. It then considers traceability and coverage as foundations for evaluating testing evidence, followed by progress reporting, escalation, and the activities and deliverables associated with test completion.

## Test Monitoring and Control

Testing activities need to be continuously evaluated to determine whether they are progressing as expected and contributing to the established testing objectives. **Test monitoring** involves collecting and evaluating information about testing, including comparing actual progress and results against the test plan, while **test control** involves taking appropriate actions based on this information to support the achievement of the testing objectives **(ISTQB, 2024, Sections 1.4.1 and 5.3)**. Together, they form a continuous feedback loop in which teams assess the current testing position, identify significant deviations and risks, implement appropriate actions, and evaluate their effectiveness, as illustrated in the following diagram.

![Test monitoring and control process showing progress assessment, control actions, and a continuous feedback loop](./assets/images/test_monitoring_control.png)

Test monitoring applies throughout the testing process rather than only during test execution. During test preparation, monitoring may concentrate on the readiness of testware, environments, and resources, while during test execution it may concentrate on achieved results, coverage, unresolved defects, and remaining work. The information collected therefore depends on the activities being performed and the decisions that need to be supported. The following table illustrates how findings obtained from different monitoring areas may lead to corresponding control actions.

| Monitoring area            | Information evaluated                                                              | Example monitoring finding                                 | Possible test control action                                                                |
| -------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Test preparation           | Progress in designing, reviewing, and preparing testware.                          | Test preparation is progressing more slowly than planned.  | Reallocate available resources or adjust the preparation schedule.                          |
| Test environment readiness | Availability of required environments, configurations, tools, and services.        | A required test environment is unavailable.                | Coordinate restoration, escalate the impediment, or reschedule dependent testing activities.|
| Test execution             | Actual execution progress and results compared with planned activities.            | High-priority tests remain unexecuted.                     | Reassess the execution order and prioritize the outstanding tests.                          |
| Test coverage              | Achieved coverage compared with established coverage objectives and criteria.      | Achieved coverage is below the established objective.      | Identify uncovered items and prepare or execute additional tests where necessary.           |
| Defect management          | Outstanding defects, their significance, and correction and verification progress. | A significant defect prevents other tests from progressing.| Coordinate defect investigation and correction and adjust dependent testing activities.     |
| Resource utilization       | Actual effort, resource availability, and estimated remaining effort.              | Actual testing effort exceeds the estimate.                | Reassess remaining effort, resource requirements, and schedule feasibility.                 |
| Test scheduling            | Progress against planned activities, dependencies, deadlines, and milestones.      | An important testing milestone is unlikely to be achieved. | Reassess activity dependencies, sequencing, and the planned schedule.                       |
| Risk management            | Changes in product and project risks and the effectiveness of risk mitigation.     | A new product risk is identified.                          | Reassess testing priorities, scope, and the selected test approach where necessary.         |
| Entry and exit criteria    | Satisfaction of conditions for beginning or completing testing activities.         | Applicable entry or exit criteria have not been satisfied. | Address outstanding conditions or communicate the implications for proceeding or completion.|

To support the evaluation of these monitoring areas, teams may establish **test metrics**, which are quantitative measures used to evaluate testing activities and their outcomes in relation to established objectives and expectations **(ISTQB, 2024, Section 5.3.1)**. The selection and extent of measurements depend on the context in which testing is performed, including the nature and complexity of the application or system, associated product and project risks, development approach, organizational practices, stakeholder information needs, and applicable contractual or regulatory requirements. For example, testing a small, low risk application may require only a limited set of metrics concerning execution progress, outstanding defects, and important testing objectives. In contrast, testing a safety critical or regulated system may require more extensive measurements, detailed traceability, historical records, and supporting evidence to demonstrate compliance with established requirements or support audits. Consequently, teams should select metrics according to their practical purpose and applicable obligations rather than collect every available measurement simply because it can be obtained.

Once appropriate metrics have been selected, their definitions should establish what is being measured and how the resulting values are obtained. Metrics with similar names may produce different results when their scope, counting criteria, or calculation methods differ. Establishing consistent definitions is therefore particularly important when comparing measurements across different activities, application versions, or reporting periods. The following table illustrates common considerations when defining test metrics.

| Metric attribute      | Purpose                                                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------|
| Measurement objective | Establishes what information the metric is intended to provide.                                           |
| Measurement scope     | Identifies the applicable testing activities, application areas, test levels, builds, or work products.   |
| Counting criteria     | Establishes which items are included or excluded from the measurement.                                    |
| Calculation method    | Defines how the metric value is calculated from the available information.                                |
| Unit of measurement   | Establishes whether the result is expressed as a count, percentage, duration, cost, or another unit.      |
| Data source           | Identifies the records or tools from which the measurement information is obtained.                       |
| Measurement period    | Establishes the period or point in time represented by the measurement.                                   |
| Reference value       | Identifies an applicable target, planned value, or baseline against which the result is evaluated.        |

The **Test Plan** establishes the planned scope, effort, resources, schedule, milestones, and applicable criteria against which actual testing progress is evaluated. When monitoring information is maintained in a workbook, a **Test Monitoring and Control** workbook may serve as the principal repository for monitoring observations, evaluations, and control decisions. Its **Monitoring Baselines** worksheet identifies the applicable plan version, planned values, measurement targets, and source references. The **Preparation Records**, **Effort and Resource Records**, **Schedule and Criteria Records**, and, where applicable, **Cost Records** worksheets maintain actual observations and forecasts that are not already available from other work products. References to existing records should be used wherever possible instead of maintaining independent copies.

The **Test Metrics** worksheet maintains metric definitions, measurement scopes, reporting points, source references, and derived results. The following table establishes complementary measurements for evaluating the expectations established in [Test Planning](../test_planning/test_planning.md).

| Metric group         | Metric                                             | Calculation or measurement basis                                                          | Information source                                  |
| -------------------- | -------------------------------------------------- | ----------------------------------------------------------------------------------------- | --------------------------------------------------- |
| Test preparation     | Test design progress (%)                           | Designed test cases / Planned test cases × 100                                            | Test design records, Monitoring Baselines           |
| Test preparation     | Test case review progress (%)                      | Reviewed test cases / Test cases requiring review × 100                                   | Preparation Records, Monitoring Baselines           |
| Test preparation     | Test preparation progress (%)                      | Ready test cases / Planned test cases × 100                                               | Preparation Records, Monitoring Baselines           |
| Test preparation     | Preparation progress deviation (percentage points) | Actual preparation progress (%) − Planned preparation progress (%)                        | Test Metrics, Monitoring Baselines                  |
| Effort and resources | Actual effort                                      | Sum of recorded person hours in scope                                                     | Effort and Resource Records                         |
| Effort and resources | Effort variance                                    | Actual effort − Planned effort for the corresponding work or period                       | Effort and Resource Records, Monitoring Baselines   |
| Effort and resources | Effort variance (%)                                | Effort variance / Planned effort × 100                                                    | Test Metrics, Monitoring Baselines                  |
| Effort and resources | Resource utilization (%)                           | Actual testing effort / Actual available capacity × 100                                   | Effort and Resource Records                         |
| Effort and resources | Forecast total effort                              | Actual effort to date + Estimated remaining effort                                        | Effort and Resource Records                         |
| Effort and resources | Forecast capacity shortfall                        | Maximum of zero and estimated remaining effort − Remaining available capacity             | Effort and Resource Records                         |
| Schedule             | Schedule deviation                                 | Actual or forecast completion date − Planned completion date in defined time units        | Schedule and Criteria Records, Monitoring Baselines |
| Schedule             | Milestone achievement (%)                          | Milestones achieved by the measurement point among those due / Total milestones due × 100 | Schedule and Criteria Records, Monitoring Baselines |
| Schedule             | Overdue milestone count                            | Due milestones not achieved by the measurement point                                      | Schedule and Criteria Records                       |
| Cost                 | Actual testing cost                                | Sum of applicable recorded costs                                                          | Cost Records                                        |
| Cost                 | Cost variance                                      | Actual cost − Planned cost for the corresponding work or period                           | Cost Records, Monitoring Baselines                  |
| Cost                 | Cost variance (%)                                  | Cost variance / Planned cost × 100                                                        | Test Metrics, Monitoring Baselines                  |
| Cost                 | Forecast total cost                                | Actual cost to date + Estimated remaining cost                                            | Cost Records                                        |
| Planning             | Execution progress deviation (percentage points)   | Actual execution progress (%) − Planned execution progress (%)                            | Test Execution Records, Monitoring Baselines        |
| Planning             | Planned activity completion (%)                    | Completed planned activities / Applicable planned activities × 100                        | Schedule and Criteria Records, Monitoring Baselines |
| Planning             | Entry criteria satisfaction (%)                    | Satisfied applicable entry criteria / Applicable entry criteria × 100                     | Schedule and Criteria Records                       |
| Planning             | Exit criteria satisfaction (%)                     | Satisfied applicable exit criteria / Applicable exit criteria × 100                       | Schedule and Criteria Records                       |

Effort and capacity should use comparable units and resource scopes. Forecasts should account for dependencies and specialist availability rather than assume that all available person hours are interchangeable. Cost measurements may include personnel, tools, environments, and external services where these costs are attributable to testing and a consistent accounting basis is available. Actual expenditure and forecast expenditure should remain distinct. A positive effort or cost variance indicates expenditure above the corresponding planned value, but its significance depends on the work completed and remaining obligations. Similarly, criterion satisfaction percentages summarize the evaluation but do not override mandatory individual criteria.

The Test Metrics worksheet may also consolidate selected execution, risk, and defect metrics from the Test Execution Records, Risk Register, and Defect Register, respectively. Their established definitions and counting rules remain applicable, so these measurements need not be independently redefined. Coverage measurements will be examined in the section on [Test Coverage](#test-coverage).

The measured values and their corresponding reference values should represent comparable activities, scopes, and measurement periods. Changes in measurement scope or counting criteria may affect the resulting values without representing an actual change in testing progress. For example, adding test cases to the planned test set may reduce the preparation progress percentage even though no previously completed work has been lost. Furthermore, percentage based calculations require a denominator greater than zero. Where no applicable items exist or the required measurement information is unavailable, the result should be recorded as not applicable or unavailable, respectively, rather than reported as zero. The following example illustrates how complementary metrics may be used to evaluate test preparation progress and identify deviations from planned expectations.

!!! example "Evaluating test preparation progress"

    For a separate illustrative preparation measurement scenario, rather than the established release schedule, assume that the team plans to prepare 100 test cases, all of which require review before they can be considered ready for execution. At a selected monitoring point, 90 test cases have been designed, 80 have been reviewed, and 70 satisfy the established readiness criteria, which include completed test case reviews and preparation of the required test data and execution instructions.

    | Preparation metric        | Calculation  | Result |
    | ------------------------- | ------------ | -------|
    | Test design progress      | 90/100 × 100 |    90% |
    | Test case review progress | 80/100 × 100 |    80% |
    | Test preparation progress | 70/100 × 100 |    70% |

    Although 90% of the planned test cases have been designed, only 70% are ready for execution, demonstrating that completing test design does not necessarily establish readiness for subsequent testing activities. Assuming that 80% of the planned test cases should be ready at this monitoring point, the team calculates the deviation from the planned preparation progress as follows.

    $$
    \begin{aligned}
    \text{Preparation progress deviation}
    &= \text{Actual progress} - \text{Planned progress} \\
    &= 70\% - 80\% \\
    &= -10\text{ percentage points}
    \end{aligned}
    $$

    Test preparation is therefore 10 percentage points behind the planned target. To determine the significance of this deviation, the team examines which test cases remain unprepared, why their preparation is incomplete, and whether their current state threatens upcoming testing activities. If the outstanding preparation primarily concerns high priority payment recovery tests, the team may prioritize their review and test data preparation or reallocate available resources.

The significance of a measured deviation depends on the affected testing objectives, associated risks, dependencies, and potential consequences. Conversely, satisfying an individual progress target does not necessarily establish that testing is progressing satisfactorily. For example, the number of executed test cases may correspond to the planned execution target while important payment recovery tests remain blocked, leaving a significant gap in the evaluation of a high-risk application capability. Monitoring should also extend beyond the current testing position to assess anticipated progress by considering outstanding activities, remaining effort, resource availability, and dependencies. Test preparation may currently be progressing according to schedule, while an anticipated delay in the availability of an external test environment indicates that subsequent integration testing activities may not be completed as planned. Identifying such circumstances in advance allows teams to consider preventive actions before actual deviations occur.

When determining an appropriate control action, teams consider the cause and significance of the identified problem, its potential consequences, and the available options for addressing it. Some deviations may be managed within the existing test plan, while others may require changes to agreed schedules, resources, scope, or testing objectives. Changes that exceed the authority of the participants coordinating testing should be communicated to the appropriate stakeholders for evaluation and decision-making. Once an action has been agreed upon, responsibility for its implementation and the expected outcome should be established so that subsequent monitoring can determine whether the action has been effective or whether further adjustments are necessary. The following example illustrates how several monitoring findings arising from a single impediment may require coordinated control actions.

!!! example "Monitoring and controlling payment integration testing"

    During testing of the online shop release, the team monitors the readiness of the external payment provider's test environment, which, as established during test planning, is expected to be available by the end of Day 2 to support external payment integration testing during Days 3 and 4. However, at the end of Day 2, the environment remains unavailable. The previously identified project risk R-04 has materialized, the corresponding entry criterion EC-06 remains unsatisfied, and milestone MS-02 has not been achieved. The team evaluates the implications of this deviation and determines the following control actions.

    | Monitoring area       | Monitoring finding                                                            | Control action                                                                                        |
    | --------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
    | Environment readiness | The external payment provider's test environment remains unavailable.         | Coordinate with the responsible participants to restore environment availability.                     |
    | Entry criteria        | EC-06 has not been satisfied.                                                 | Postpone the dependent external payment integration tests until the required conditions are available.|
    | Test scheduling       | Milestone MS-02 has not been achieved.                                        | Reassess the schedule for external payment integration testing.                                       |
    | Test execution        | Other independent testing activities can proceed.                             | Continue available discount, checkout, and other independent tests according to their priorities.     |
    | Product risks         | Additional evidence concerning actual payment integration remains outstanding. | Reassess the associated product risks and communicate the current testing limitations.               |

    The team records the environment observation as MF-01 in Monitoring Findings, referencing R-04, EC-06, and MS-02. The agreed actions are associated with MF-01 in Control Actions, rather than independently maintained in the progress report. The following extract illustrates the corresponding action records.

    | Action ID | Finding ID | Action                                                   | Responsible participant                  | Status |
    | --------- | ---------- | -------------------------------------------------------- | ---------------------------------------- | ------ |
    | CA-01     | MF-01      | Coordinate environment restoration.                      | Test manager and provider representative | Open   |
    | CA-02     | MF-01      | Postpone dependent tests and reassess their schedule.    | Test manager                             | Agreed |
    | CA-03     | MF-01      | Continue independent testing according to priorities.    | Testing team                             | Agreed |
    | CA-04     | MF-01      | Review implications for product risks and exit criteria. | Test manager and risk owner              | Agreed |

    The Schedule and Criteria Records worksheet maintains the evaluation of MS-02 and EC-06 at the end of Day 2. MS-01 and the remaining entry criteria have not been evaluated in this extract, so overall milestone achievement and entry criteria satisfaction cannot yet be calculated reliably. The following measurements distinguish available planning information from actual observations and forecasts that remain unavailable.

    | Measurement                                 | Result          | Basis                                                |
    | ------------------------------------------- | --------------- | ---------------------------------------------------- |
    | Planned total effort                        | 84 person hours | Test Plan                                            |
    | Planned available capacity                  | 88 person hours | Test Plan                                            |
    | Planned capacity reserve                    | 4 person hours  | 88 − 84                                              |
    | Planned external integration effort         | 16 person hours | Days 3 and 4 in Test Plan                            |
    | Overdue milestone count                     | At least 1      | MS-02 not achieved when due                          |
    | Actual effort and effort variance           | Unavailable     | Actual effort records not supplied                   |
    | Resource utilization and forecast shortfall | Unavailable     | Actual capacity and remaining effort not supplied    |
    | Forecast schedule deviation                 | Unavailable     | No confirmed restoration or completion forecast      |
    | Actual cost and cost variance               | Unavailable     | No applicable cost baseline or actual costs supplied |

    The planned capacity reserve does not establish that the postponed integration activities can be absorbed into the remaining schedule. Their feasibility depends on environment restoration, specialist availability, and the remaining work.

    Following the implementation of these control actions, the team continues monitoring environment availability and progress on independent testing activities. If the environment becomes available, the team reassesses whether the postponed activities can be completed within the remaining schedule. Otherwise, further control actions or stakeholder decisions may be required concerning the outstanding testing activities, delivery arrangements, and associated product risks. Progress on independent testing activities does not compensate for the outstanding payment integration evidence, so this limitation should remain visible when evaluating the achievement of testing objectives and applicable exit criteria.

The **Monitoring Findings** worksheet maintains significant observations, their supporting evidence, affected objectives or plan references, and evaluated consequences. The **Control Actions** worksheet associates each agreed action with the corresponding finding, responsible participant, target date, implementation status, and subsequent effectiveness evaluation. These records provide a basis for following the feedback loop illustrated earlier without replacing the original observations or approved planning baselines. Changes to agreed plans should be authorized and versioned, with the original baseline retained for historical comparisons. The workbook is a possible documentation arrangement rather than a universally required work product, and existing tools may provide equivalent functionality.

Although monitoring information and test metrics provide visibility into testing progress and achieved results, evaluating their significance also requires an understanding of which requirements, product risks, and other parts of the test basis have been addressed. The following section examines **traceability in software testing** and how relationships between relevant work products, testing activities, and supporting evidence contribute to the evaluation of testing coverage and results.

## Traceability in Software Testing

**Traceability** in software testing refers to the ability to establish and follow relationships between the test basis, testware, test execution results, and reported defects. Maintaining these relationships supports the evaluation of test coverage, change impact analysis, defect investigation, and the assessment of testing outcomes. One common application is **requirements traceability**, which connects requirements with the testing work products and evidence associated with their evaluation. These relationships can be followed in two directions, as illustrated in the following diagram.

![Forward and backward requirements traceability diagram](./assets/images/requirements_traceability.png)

**Forward traceability** allows a team to start with a requirement and identify the associated test conditions, test cases, execution results, and reported defects where applicable. It supports the identification of requirements that have not yet been addressed by test design or execution. In contrast, **backward traceability** allows a team to start with a test case, execution result, or defect report and identify the requirement or other part of the test basis to which it relates, helping establish the purpose of testing activities and the significance of observed results.

Although requirements commonly provide a basis for deriving tests, traceability is not limited to requirements. As established during [Risk Management](../risk_management/risk_management.md) and [Test Planning](../test_planning/test_planning.md), testing activities may also address identified product risks, testing objectives, application designs, and other relevant parts of the test basis. Consequently, a test without a direct requirement reference may still serve a valid purpose that can be established through other relationships. The following table illustrates common traceability relationships maintained throughout the testing process.

| Traceability relationship                  | Purpose                                                                                      |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------|
| Requirement to test condition or test case | Identifies how specified behavior is addressed by testing.                                   |
| Product risk to test condition or test case| Identifies testing activities intended to evaluate an identified risk.                       |
| Testing objective to test activities       | Identifies activities contributing to the achievement of an established testing objective.   |
| Test condition to test case                | Identifies how an aspect selected for testing is evaluated through specific tests.           |
| Test case to execution record              | Identifies the results and evidence obtained through test execution.                         |
| Execution record to defect report          | Associates an observed problem with the execution evidence through which it was identified.  |
| Defect report to verification results      | Identifies the evidence obtained when evaluating an implemented correction.                  |

Teams may maintain these relationships through links within test management and defect management systems or through a structured work product commonly referred to as a **traceability matrix**. A **requirements traceability matrix (RTM)** specifically focuses on relationships between requirements and their associated testing work products. Its structure depends on the work products maintained by the team and does not require a fixed sequence of relationships or a one to one relationship between individual items. For example, test scenario identifiers may be included when separately identified scenarios form part of the test design, but they are not required when test cases are derived directly from requirements or test conditions. Similarly, one requirement may be addressed by several test cases, one test case may address several requirements or product risks, and a single test case may be associated with multiple execution records.

The extent and formality of traceability depend on the testing context, including complexity, criticality, risks, and applicable obligations. In the Test Monitoring and Control workbook, a **Traceability** worksheet may consolidate relationships retrieved from test design, execution, risk, and defect records. It provides a derived cross-work-product view rather than replacing the original relationships maintained in those sources. The following example illustrates how this view connects a requirement to its supporting evidence.

!!! example "Tracing a discount requirement to test evidence"

    As established in the preceding chapters, the online shop team maintains requirement REQ-DISC-01, which specifies the applicable discount calculation behavior. The associated product risk R-02 concerns incorrect discount calculations, while test case TC-DISC-01 evaluates the application of an eligible discount. As the test case is executed and the identified defect progresses through its life cycle, additional execution records become associated with these work products. The following extract from the Traceability worksheet illustrates the resulting relationships.

    | Requirement | Product risk | Test case  | Execution reference | Build   | Result | Associated defect |
    | ----------- | ------------ | ---------- | ------------------- | ------- | ------ | ----------------- |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-001             | Build A | Failed | DEF-001           |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-002             | Build A | Failed | DEF-001           |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-003             | Build B | Passed | DEF-001           |

    Using these relationships, the team can determine that the discount requirement and its associated product risk were addressed by TC-DISC-01, locate the evidence supporting DEF-001, and identify the subsequent confirmation testing result. Although RUN-003 provides successful confirmation testing evidence for Build B, the earlier failed execution results remain associated with Build A, preserving the distinction between historical and current testing evidence.

    When interpreting the matrix, the team must distinguish between individual work products and their associated execution records. The repeated execution of TC-DISC-01 does not represent three distinct test cases or three separately covered requirements. While traceability preserves the individual execution records, the applicable metric or coverage criterion determines how the associated items are counted.

Beyond locating testing evidence, traceability contributes to **change impact analysis** by helping teams identify work products and testing activities that may be affected by changes. When a requirement is modified, its associated test conditions and test cases can be identified for review or modification. Similarly, when a product risk is reassessed, the team can examine the associated testing activities and determine whether additional testing is necessary. However, existing relationships provide a starting point for impact analysis rather than a complete assessment, since changes may also affect shared components, related requirements, or behavior not represented in the existing records.

To remain reliable, traceability relationships need to be maintained as requirements, risks, testware, and application versions evolve. Missing relationships may prevent relevant evidence from being located, while outdated or incorrect relationships may lead to misleading conclusions about the extent or results of testing. Execution records should therefore identify the applicable application build or version, and associated relationships should be reviewed when relevant work products change.

Although traceability allows teams to locate testing activities and their supporting evidence, the existence of these relationships does not independently establish that the associated items have been adequately addressed. **Traceability provides access to the evidence, while coverage criteria determine whether particular items count as covered.** The following section examines **test coverage** and how the extent of testing is measured and evaluated.

## Test Coverage

**Test coverage** measures the extent to which selected **coverage items** have been addressed by testing according to defined coverage criteria. It supports the identification of outstanding testing gaps and the evaluation of achieved results against established coverage objectives. As established in the preceding section, traceability provides relationships between relevant work products and supporting evidence. Measuring coverage additionally requires identifying the items included in the measurement scope and establishing the conditions each item must satisfy to count as covered. The following table illustrates common coverage areas and their corresponding coverage items.

| Coverage area           | Possible coverage items                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements coverage   | Functional and non-functional requirements.                                                                                                        |
| Product risk coverage   | Identified product risks selected for evaluation through testing.                                                                                  |
| Functional coverage     | Functional test conditions, selected test scenarios, equivalence partitions, boundary value coverage items, decision rules, and state transitions. |
| Non-functional coverage | Selected quality characteristics, non-functional test conditions, workload profiles, configurations, and usage conditions.                         |
| Code coverage           | Executable statements, branches, and other selected structural elements.                                                                           |

These coverage areas are not mutually exclusive, since a single test may contribute to several coverage measures. For example, a test addressing a payment recovery requirement may also contribute to product risk coverage, functional coverage, and code coverage. The selection and required extent of coverage measurements depend on the testing objectives, application or system characteristics, test levels, associated risks, and applicable contractual or regulatory requirements. A small, low risk application may require only selected requirements and functional coverage measurements, while a safety critical or regulated system may require more extensive requirements, risk, and structural coverage measurements supported by detailed evidence. Each selected measure should therefore serve an established purpose rather than be calculated simply because the required information is available.

**Requirements coverage** may be evaluated at different stages of the testing process. During test preparation, a team may measure the proportion of requirements addressed by designed test cases, while during test execution it may measure the proportion for which relevant specified behavior has been exercised. These measures may be distinguished as requirements coverage by design and requirements coverage by execution, respectively. A requirement may therefore satisfy a design coverage criterion before execution begins or an execution coverage criterion even when an associated test fails.

**Product risk coverage** may similarly distinguish between risks addressed by test design and those evaluated through test execution. For example, a product risk associated with duplicate payment charges may be addressed through tests evaluating payment recovery, repeated payment requests, and payment and order status consistency. However, determining whether the risk has been sufficiently mitigated requires evaluating the resulting evidence and remaining uncertainties, as discussed in [Risk Management](../risk_management/risk_management.md).

**Functional coverage** may be evaluated using identified functional test conditions, selected test scenarios, or more specific coverage items derived through [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/), such as equivalence partitions, boundary value coverage items, feasible decision rules, state transitions, or use case scenarios. The following diagram illustrates how these different coverage items may provide complementary measurements of specified functional behavior.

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

The alternatives illustrated in the diagram represent possible coverage measurements rather than mandatory stages of test design. For example, equivalence partition coverage for discount eligibility may reveal that only the eligible condition has been exercised, even when the corresponding discount requirement already counts as covered under a broader requirements execution coverage criterion.

**Non-functional coverage** depends on the quality characteristics and testing conditions selected for evaluation. For example, performance testing coverage may be measured against identified workload profiles, while compatibility testing coverage may be measured against selected browser, device, and operating system configurations. Such measurements help identify whether the relevant operating and usage conditions have been addressed.

**Code coverage** provides information about the structural elements exercised during test execution. Common measures include statement coverage and branch coverage, which we will discuss in [White-Box Testing Techniques](../../test_case_design/white_box_testing_techniques/). Although these measures are commonly associated with white-box testing techniques, coverage tools may collect structural coverage information during the execution of tests designed using both black-box and white-box techniques.

Despite the differences between these coverage areas, calculating coverage percentages follows a common principle. Each applicable coverage item is counted once within the corresponding measure, regardless of how many tests address it. When the total number of applicable items is greater than zero, the following general formula can be used.

$$
\text{Coverage (\%)} =
\frac{\text{Number of items meeting the coverage criterion}}
{\text{Total number of applicable items in scope}}
\times 100
$$

The coverage formulas associated with individual test design techniques apply this principle to their respective coverage items. For example, equivalence partition coverage uses exercised equivalence partitions as the numerator and identified equivalence partitions as the denominator. Depending on the selected coverage items and counting criteria, coverage measurements may be derived from requirements specifications, risk registers, traceability matrices, test design records, test execution records, and automated coverage tools.

Detailed coverage information may be maintained within a **test coverage matrix**, which identifies individual coverage items, associated tests, and their coverage status. In the Test Monitoring and Control workbook, a **Coverage Evaluations** worksheet maintains the selected coverage items, applicable criteria, evaluation points, evidence references, and resulting coverage statuses. Where traceability or automated coverage tools already establish these details, the worksheet may retrieve them rather than duplicate the underlying records. The Test Metrics worksheet derives coverage counts and percentages from these evaluations, while a **test coverage report** or **test coverage summary** presents selected measurements, gaps, and limitations. Specialized reports, such as code coverage reports, may be referenced directly. The following example illustrates the calculation and interpretation of complementary coverage measures.

!!! example "Calculating and interpreting test coverage for an online shop"

    For a separate illustrative coverage measurement scenario, assume that the online shop team has 20 requirements and eight checkout scenarios within the defined testing scope. For a discount eligibility condition, the team has also identified two equivalence partitions representing eligible and ineligible conditions. Using the available test design and execution records, the team determines that 15 distinct requirements have had relevant specified behavior exercised by at least one associated test. Under the established counting criterion, requirements coverage by execution is calculated as follows.

    $$
    \text{Requirements coverage by execution} =
    \frac{15}{20} \times 100 = 75\%
    $$

    Applying the same calculation principle to the other selected coverage items produces the following test coverage summary derived in the Test Metrics worksheet.

    | Coverage measure                        | Counting criterion                                                   | Calculation   | Result       |
    | --------------------------------------- | -------------------------------------------------------------------- | ------------- | ------------ |
    | Requirements coverage by design         | At least one designed test case addresses the requirement.           | 20/20 × 100   | 100%         |
    | Requirements coverage by execution      | At least one associated test exercises relevant specified behavior.  | 15/20 × 100   | 75%          |
    | Checkout scenario coverage              | A test exercises the defined checkout scenario.                      | 6/8 × 100     | 75%          |
    | Discount equivalence partition coverage | A test exercises an identified equivalence partition.                | 1/2 × 100     | 50%          |
    | Statement coverage                      | An executable statement within the selected code scope is exercised. | Not available | Not measured |

    Although all requirements have been addressed by test design, five requirements and two checkout scenarios have not yet satisfied their respective execution coverage criteria. The discount equivalence partition coverage reveals a more specific gap because the eligible condition has been exercised while the ineligible condition remains unexercised. These differences help the team identify outstanding testing activities that may not be apparent from requirements coverage alone.

    Coverage results must also be distinguished from successful testing outcomes. During the initial execution of TC-DISC-01 against Build A, the relevant discount calculation behavior was exercised, but the test failed and resulted in defect report DEF-001. Under the established counting criterion, REQ-DISC-01 contributes to requirements coverage by execution even though the observed behavior did not satisfy the requirement.

    Since statement coverage has not been measured, its unavailable result should not be interpreted as zero coverage. Similarly, the reported percentages should not be averaged into a single overall coverage percentage because they represent different and potentially overlapping coverage items.

Coverage results should be evaluated against the objectives and criteria established during [Test Planning](../test_planning/test_planning.md). When achieved coverage is below an established objective, the team identifies the uncovered items and considers their significance, associated product risks, and remaining testing objectives to determine whether additional test design or execution activities are required. Conversely, achieving 100% coverage establishes only that every applicable item within the defined scope has satisfied the selected coverage criterion. It does not independently establish that the application behaves correctly, that all relevant testing conditions have been identified, or that associated product risks have been sufficiently mitigated. Coverage measurements should therefore be interpreted alongside test execution results, outstanding defects, and remaining testing limitations.

The information obtained through test monitoring, metrics, traceability, and coverage assessments provides a foundation for evaluating testing progress and determining which matters require further attention. To support coordinated actions and informed decisions, this information must be communicated to the relevant stakeholders. The following section examines **test progress reporting and escalation** and how testing information is communicated throughout the testing process.

## Test Progress Reporting and Escalation

**Test reporting** involves communicating information about testing activities, results, and remaining risks to the relevant stakeholders. While test monitoring and control support the evaluation of testing progress and the determination of appropriate actions, test reporting communicates significant findings, their implications, and matters requiring further attention. The content and level of detail depend on the intended audience and purpose. For example, testers and developers may require detailed execution results and defect references to investigate observed problems, while test managers, project managers, and product owners may require consolidated information about testing progress, outstanding risks, and decisions affecting the agreed scope or schedule.

The principal reporting deliverable while testing activities are in progress is the **test progress report**, which consolidates information across testing activities to support the coordination of ongoing work and stakeholder decision-making **(ISTQB, 2024, Section 5.3.2)**. Unlike individual execution records, which provide evidence about particular test runs, a test progress report communicates the current testing position in relation to established objectives, planned activities, and anticipated developments. The following table illustrates common information that may be included in such a report.

| Reporting area        | Information communicated                                                                            |
| --------------------- | --------------------------------------------------------------------------------------------------- |
| Reporting context     | Reporting period, applicable testing scope, application build or version, and relevant milestone.   |
| Testing progress      | Current position against planned activities, schedules, and milestones.                             |
| Test results          | Summary of achieved results and significant findings.                                               |
| Test metrics          | Relevant quantitative measures supporting the evaluation of testing activities.                     |
| Test coverage         | Achieved coverage and significant outstanding coverage gaps.                                        |
| Defect status         | Significant unresolved defects and relevant correction or verification activities.                  |
| Risks                 | Changes in identified risks, outstanding risk mitigation activities, and remaining uncertainties.   |
| Impediments           | Problems affecting the performance or completion of testing activities.                             |
| Control actions       | Actions implemented or planned in response to monitoring findings.                                  |
| Escalations           | Significant issues requiring intervention beyond existing working arrangements.                     |
| Required decisions    | Matters requiring stakeholder agreement, intervention, or authorization.                            |
| Subsequent activities | Planned activities and anticipated developments during the next reporting period.                   |

The Test Progress Report may be generated from the Test Monitoring and Control workbook and its referenced work products, including the Test Plan, Test Execution Records, Risk Register, and Defect Register. Rather than reproducing every measurement or individual result, it consolidates information relevant to its intended recipients, with references to supporting records where further detail is required.

As established during [Test Planning](../test_planning/test_planning.md), reporting arrangements may define the intended recipients, responsible participants, communication channels, and reporting frequency. Depending on these arrangements, teams may use **continuous reporting** through a test status dashboard, **periodic reporting** through daily updates or weekly progress reports, **milestone based reporting** at defined testing or project milestones, and **event driven reporting** when significant developments occur. These approaches may be combined. For example, a dashboard may provide continuously updated execution and defect information, while a weekly progress report communicates significant developments and anticipated activities. However, when an issue requires immediate attention or intervention beyond the authority of the participants currently addressing it, routine reporting may need to be supplemented by escalation.

**Escalation** involves communicating a significant issue to participants with the appropriate responsibility or authority when additional intervention, resources, coordination, or decision-making is required. Circumstances that may warrant escalation include the identification of a critical defect, insufficient evaluation of a significant product risk, unavailable external dependencies, inadequate testing resources, threatened milestones, proposed changes exceeding the agreed testing scope, or difficulties satisfying applicable exit criteria. However, not every failed test, unresolved defect, or deviation from the test plan requires escalation. The decision depends on the significance and urgency of the issue, its potential consequences, and whether it can be addressed through existing working arrangements. When escalation is necessary, the communicated information should identify the issue, supporting evidence, affected activities or objectives, potential consequences, actions already taken, and the intervention or decision required. The following diagram illustrates how issues are evaluated, escalated where necessary, and followed through subsequent monitoring.

```mermaid
flowchart LR
    A["Significant issue identified"] --> B["Evaluate impact and urgency"]
    B --> C{"Escalation required?"}
    C -->|No| D["Handle through existing arrangements"]
    C -->|Yes| E["Communicate to responsible stakeholder"]
    E --> F["Determine action or decision"]
    D --> G["Monitor outcome"]
    F --> G
    G --> H{"Further intervention required?"}
    H -->|Yes| B
    H -->|No| I["Continue routine monitoring"]
```

Escalation does not itself resolve the reported issue but provides a means of obtaining the required intervention or decision. The **Escalations** worksheet maintains the escalation identifier, associated finding and action references, recipients, requested intervention, status, and subsequent decisions. Agreed actions continue to be tracked in Control Actions, while the progress report presents significant escalations and their implications. Issues requiring immediate intervention should be communicated without waiting for the next scheduled report. The following example illustrates this arrangement for the online shop.

The following example demonstrates how monitoring findings, testing progress, outstanding risks, control actions, and escalation information may be consolidated within a test progress report for the online shop.

!!! example "Preparing a test progress report for an online shop"

    At the end of Day 2 of the planned system testing period, the online shop team evaluates the progress of testing activities against the test plan. Although independent testing activities can continue, the external payment provider's test environment remains unavailable, threatening the integration testing scheduled for Days 3 and 4. The test manager communicates the issue to the responsible stakeholders without waiting for the next scheduled report and records the escalation in the Escalations worksheet, and then generates the following test progress report from the workbook and referenced work products.

    | Escalation ID | Finding ID | Action reference | Recipient                                   | Requested intervention                                      | Status |
    | ------------- | ---------- | ---------------- | ------------------------------------------- | ----------------------------------------------------------- | ------ |
    | ESC-01        | MF-01      | CA-01            | Project manager and provider representative | Coordinate restoration and obtain an availability estimate. | Open   |

    ```text
    Test Progress Report
    Online Shop

    Test level: System testing
    Reporting period: Days 1–2
    Reporting point: End of Day 2
    Prepared by: Test manager

    1. Executive Summary

    System testing activities are progressing within the
    available testing scope. However, the external payment
    provider's test environment remains unavailable, threatening
    the completion of planned external payment integration
    testing.

    Independent testing activities are continuing, while the
    environment availability issue requires intervention from
    the responsible stakeholders.

    2. Testing Progress Against the Plan

    External payment integration testing is scheduled for
    Days 3 and 4, with the required environment expected to
    become available by the end of Day 2.

    At the current reporting point, the following planning
    conditions have not been satisfied:

    - Milestone MS-02: Not achieved.
    - Entry criterion EC-06: Not satisfied.

    The affected integration testing activities cannot begin
    until the required environment becomes available.

    Independent discount, checkout, and simulated payment
    recovery testing activities can continue according to
    their established priorities and prerequisites.

    3. Test Results and Metrics

    Execution results are maintained within the associated
    Test Execution Records.

    The current reporting assessment identifies the unavailable
    external payment environment as the principal impediment
    affecting planned testing progress.

    The Test Metrics worksheet records the missed milestone
    MS-02 and unsatisfied criterion EC-06. Actual effort,
    resource utilization, cost variance, and consolidated
    execution metrics are unavailable for this reporting point.
    The planned total effort is 84 person hours, with 88
    person hours of planned capacity.

    4. Test Coverage

    Testing activities that do not depend on the external
    payment environment can continue to contribute to the
    established coverage objectives.

    Coverage requiring actual external payment integration
    remains outstanding. Simulated payment recovery testing
    cannot independently satisfy coverage criteria requiring
    interaction with the actual external payment provider.

    Detailed coverage information is maintained within the
    applicable coverage and traceability records.

    5. Defect Status

    Identified defects and their current correction and
    verification status are maintained within the Defect
    Register.

    Significant unresolved defects should be evaluated
    alongside the outstanding integration activities when
    reassessing testing priorities and schedule feasibility.

    The complete defect status distribution for this
    reporting point remains to be consolidated.

    6. Risks and Impediments

    6.1. Project Risk R-04

    The previously identified risk concerning external
    payment environment availability has materialized.

    The resulting impediment threatens the planned integration
    testing schedule and may affect the achievement of
    applicable testing objectives and exit criteria.

    6.2. Product Risk R-01

    Additional evidence is required concerning duplicate
    payment prevention and payment and order status
    consistency under actual external integration conditions.

    The extent of remaining product risk must be reassessed
    as additional testing evidence becomes available.

    7. Test Control Actions

    The following actions have been determined in response
    to the current monitoring findings:

    - Coordinate restoration of the external payment
      provider's test environment.
    - Postpone dependent integration tests until the
      applicable entry conditions are satisfied.
    - Reassess the schedule for external payment integration
      testing.
    - Continue available independent testing activities
      according to their established priorities.
    - Monitor the implications for product risks, coverage
      objectives, and applicable exit criteria.

    8. Escalations and Required Decisions

    Escalation reference: ESC-01
    Status: Open
    Escalated by: Test manager
    Recipients: Project manager and external payment
                integration representative

    The external payment provider's test environment remains
    unavailable despite being required for integration
    testing scheduled during Days 3 and 4.

    Environment restoration has been requested, and independent
    testing activities are continuing where possible. However,
    the testing team cannot independently resolve the external
    environment availability issue.

    Intervention is required from the responsible stakeholders
    to coordinate environment restoration and obtain an updated
    availability estimate.

    If the environment remains unavailable, the testing
    schedule must be reassessed and any changes affecting
    agreed delivery arrangements must be evaluated by the
    appropriate stakeholders.

    Supporting references: R-04, EC-06, MS-02.

    9. Planned Subsequent Activities

    During the next reporting period, the testing team
    should continue independent testing activities and
    monitor external payment environment availability.

    If the required environment becomes available, the team
    should verify its readiness and determine whether the
    postponed integration tests can be completed within the
    remaining schedule.

    Otherwise, the outstanding activities, associated risks,
    and potential schedule changes should be evaluated and
    communicated through the established reporting and
    escalation arrangements.

    10. Supporting Work Products

    - Test Plan
    - Test Case Specification
    - Test Execution Records
    - Defect Register
    - Risk Register
    - Test Monitoring and Control workbook
    ```

    By consolidating this information within the test progress report, the team provides stakeholders with an overview of the current testing position, the consequences of the identified impediment, and the intervention required to support subsequent testing activities. The escalation reference allows further developments to be tracked without requiring the report to reproduce every communication or action associated with the issue.

When testing reaches a defined completion point, the information accumulated through monitoring, reporting, and associated control activities provides a basis for evaluating achieved outcomes, outstanding work, and remaining risks. While test progress reporting supports the coordination of ongoing testing, completion reporting communicates the outcomes of a defined testing scope and establishes the arrangements required to conclude those activities. The following section examines these activities and their associated deliverables.

## Test Completion and Completion Reporting

**Test completion** encompasses the activities performed to conclude testing at a defined completion point, such as the end of a test level, iteration, release, or project, or when testing activities are discontinued. These activities involve evaluating achieved outcomes, organizing testing evidence and outstanding work, preserving useful testware, managing the disposition of testing resources, and identifying opportunities for improvement. Their extent and organization depend on the testing context, applicable development life cycle, and needs of subsequent work rather than following a universally prescribed sequence.

An important part of test completion is evaluating achieved outcomes against the expectations established during planning. As discussed in [Test Planning](../test_planning/test_planning.md), **exit criteria** define the conditions used to evaluate whether particular testing activities can be concluded. Their evaluation involves examining available execution results, achieved coverage, defect status, and remaining risks. Reaching a planned completion point does not necessarily mean that all exit criteria have been satisfied, since testing may conclude with outstanding defects, unexecuted tests, or remaining product risks when the associated consequences have been evaluated and the decision has been made by participants with the appropriate responsibility and authority.

When testing concludes with outstanding work, an organized **handover** establishes the activities requiring further attention, the prerequisites for continuing them, and the participants responsible for their completion. Supporting subsequent work also requires preserving relevant testware and associated evidence while determining which testing environments, tools, accounts, and other resources should be retained, released, decommissioned, or transferred. These arrangements should ensure that the information and resources required for outstanding verification, regression testing, maintenance, and subsequent development remain accessible where appropriate. However, transferring an unresolved defect does not establish that it has been corrected, just as transferring responsibility for a remaining risk does not establish that the risk has been accepted.

Beyond concluding the current testing activities, test completion provides an opportunity to evaluate the effectiveness of the practices employed. Through retrospective activities or other forms of review, teams may identify successful practices, encountered difficulties, and opportunities for improvement. For example, delayed environment availability may indicate a need for earlier readiness checks, repeated requirement clarification may reveal opportunities to improve collaboration and review activities, and underestimated preparation effort may indicate a need to revise estimation assumptions. Similarly, repetitive regression testing may reveal opportunities for automation, while delayed communication of significant impediments may indicate a need to refine escalation arrangements. The resulting **lessons learned** should inform subsequent test strategies, risk assessments, test plans, and testing practices, with agreed improvements assigned to responsible participants and followed through to implementation.

As discussed in [Fundamentals of Testing on Testware and Deliverables](../../fundamentals_of_testing/level_1/level_1.md#testware-and-deliverables), testing work products may serve as deliverables when their provision or communication to stakeholders has been agreed. During test completion, the team consolidates the relevant work products, prepares the required reporting and handover documentation, and makes the agreed deliverables available to their intended recipients. The following table illustrates work products that may result from these activities and the information they contain.

| Test completion activity      | Associated work product         | Information maintained                                              |
| ----------------------------- | ------------------------------- | --------------------------------------------------------------------|
| Evaluating testing outcomes   | Exit criteria evaluation record | Criterion status, supporting evidence, and limitations.             |
| Handing over outstanding work | Test handover record            | Outstanding activities, prerequisites, and responsibilities.        |
| Preserving testware           | Testware archive                | Retained testware and associated supporting evidence.               |
| Organizing preserved testware | Testware inventory              | Preserved items, versions, storage locations, and access details.   |
| Managing testing resources    | Test resource handover record   | Resource disposition, ownership, and access arrangements.           |
| Evaluating testing practices  | Lessons learned report          | Successful practices, encountered difficulties, and recommendations.|
| Establishing improvements     | Test improvement action log     | Improvement actions, assigned responsibilities, and progress.       |
| Reporting testing outcomes    | Test completion report          | Consolidated testing outcomes, limitations, and decisions.          |

The agreed deliverables may be organized within a **test delivery package**, bringing together the applicable reports, preserved testware, supporting evidence, and references to information maintained within established systems. A testware archive may form part of this package, providing access to test conditions, test cases, automated test scripts, test data definitions, environment configurations, execution records, defect reports, and traceability records required for subsequent work. Where necessary, a testware inventory identifies the applicable versions, storage locations, and access arrangements. The delivery package does not necessarily represent a physical folder or require additional copies of existing work products, since its contents may be made available through version controlled repositories, test management systems, or other established information systems. The selection of delivered and preserved material should reflect stakeholder needs, anticipated subsequent use, and applicable security, confidentiality, contractual, regulatory, and data retention requirements.

The principal reporting deliverable at test completion is the **test completion report**, also commonly referred to as a **test summary report**. Unlike a test progress report, which communicates the current testing position while activities remain in progress, a test completion report provides stakeholders with a consolidated account of testing outcomes at a defined completion point, including the extent to which testing objectives and exit criteria have been satisfied, significant deviations from the test plan, achieved results and coverage, outstanding defects, remaining risks, and lessons learned **(ISTQB, 2024, Section 5.3.2)**. Where applicable, it also documents outstanding work, handover arrangements, testware preservation, resource disposition, and decisions concerning the conclusion of testing.

The Test Completion Report draws upon the Test Monitoring and Control workbook and its referenced work products. At completion, the existing Schedule and Criteria Records worksheet is extended with exit criteria evaluations, while a **Completion Records** worksheet maintains outstanding work, proposed handover responsibilities, resource disposition, testware inventory references, lessons learned, improvement actions, and completion decisions in separate related tables. Where ongoing improvement tracking is required, actions may be associated with the existing Control Actions worksheet. The report consolidates significant findings and references the underlying records rather than independently maintaining them. The agreed delivery package may include the report and access to preserved testware and supporting evidence. The following example demonstrates this arrangement for the online shop.

!!! example "Preparing a test completion report for an online shop"

    At the planned completion point for the online shop system testing activities, the external payment provider's test environment remains unavailable. The team evaluates the available testing evidence, identifies outstanding work, establishes proposed arrangements for subsequent testing, and reviews the effectiveness of the testing practices employed. The team extends the Schedule and Criteria Records worksheet with the following exit criteria evaluations.

    | Criterion ID               | Evaluation      | Basis                                                      |
    | -------------------------- | --------------- | ---------------------------------------------------------- |
    | XC-01                      | Not met         | Designated High priority tests remain unexecuted.          |
    | XC-03                      | Not met         | Required external integration testing remains incomplete.  |
    | XC-04                      | Not met         | Required critical requirement coverage remains incomplete. |
    | XC-02, XC-05, XC-06, XC-07 | Not established | Complete supporting evaluations are unavailable.           |

    The Completion Records worksheet maintains the proposed handover arrangements, resource disposition, improvement action IMP-01, and pending completion decision. The resulting information is consolidated within the following draft test completion report for stakeholder review.

    ```text
    Test Completion Report
    Online Shop

    Test level: System testing
    Testing period: 7–11 December 2026
    Completion point: End of the planned testing period
    Report status: Draft – pending stakeholder review

    1. Executive Summary

    The planned testing period has ended with outstanding external
    payment integration testing. Although independent testing
    activities have been performed, the available evidence does
    not establish that all applicable exit criteria have been
    satisfied. Authorization to conclude the current testing
    activities remains pending.

    2. Testing Scope and Objectives

    System testing was planned to evaluate discount calculations,
    checkout behavior, payment recovery, payment and order status
    consistency, and external payment integration, together with
    the applicable regression testing activities.

    The testing objectives and planned activities are defined
    within the Test Plan.

    3. Testing Activities and Results

    Independent discount, checkout, and simulated payment recovery
    testing activities have been performed.

    During discount testing against Build A, test case TC-DISC-01
    identified an incorrect discount calculation, resulting in
    defect report DEF-001. The problem was reproduced during
    execution RUN-002.

    Following implementation of the correction, confirmation
    testing against Build B produced the expected result, as
    recorded in execution RUN-003.

    Detailed execution results and applicable build information
    are maintained within the Test Execution Records. Consolidated
    execution metrics and the complete defect status distribution
    must be confirmed from the applicable reporting records before
    the report is finalized. Actual effort, resource utilization,
    schedule forecasts, and cost measurements also require
    supporting records before final evaluation.

    4. Deviations from the Test Plan

    The external payment provider's test environment was expected
    to become available by the end of Day 2 to support integration
    testing during Days 3 and 4.

    The environment remained unavailable throughout the planned
    testing period, preventing achievement of milestone MS-02
    and satisfaction of entry criterion EC-06.

    Independent testing activities continued where possible,
    while the environment availability issue was communicated
    to the responsible stakeholders through escalation ESC-01.

    5. Test Coverage

    Required execution coverage has not been achieved for all
    designated critical requirements because some planned
    external payment integration tests remain unexecuted.

    Although simulated payment recovery testing provides evidence
    concerning selected recovery behavior, it does not replace
    evidence obtained through actual external payment integration
    testing.

    Detailed coverage measurements and uncovered items are
    maintained within the applicable coverage and traceability
    records.

    6. Exit Criteria Evaluation

    The following exit criteria remain unmet:

    XC-01 – Not met

    Some designated High priority test cases remain unexecuted.

    XC-03 – Not met

    Required external payment integration testing has not been
    completed successfully.

    XC-04 – Not met

    Required execution coverage has not been achieved for all
    designated critical requirements.

    The evaluation of the remaining exit criteria must be
    confirmed against the available evidence before the
    completion decision is finalized.

    7. Remaining Risks and Limitations

    Product risk R-01, concerning duplicate payment charges
    and incorrect order status following payment recovery,
    requires further evaluation using actual external payment
    integration evidence.

    Project risk R-04 has materialized as an environment
    availability impediment and remains unresolved.

    The applicable risk assessments and supporting information
    are maintained within the Risk Register.

    8. Outstanding Work and Handover

    The following arrangements are proposed if the responsible
    stakeholders authorize the conclusion of the current
    testing activities.

    8.1. Environment Restoration

    The test manager and payment integration representative
    should coordinate restoration of the external payment
    provider's test environment and confirm its readiness.

    8.2. Outstanding Test Execution

    The assigned testing team should complete the outstanding
    integration tests once environment availability, access,
    configuration, and the applicable application build have
    been verified.

    The resulting execution and coverage records should be
    updated accordingly.

    8.3. Product Risk Reassessment

    The product risk owner should reassess R-01 using the
    additional integration testing evidence and communicate
    any remaining uncertainties to the relevant stakeholders.

    The proposed responsibilities and handover arrangements
    remain subject to confirmation by the receiving participants.

    9. Testware Preservation

    The following work products should remain accessible to
    support outstanding testing and subsequent maintenance:

    - Discount, checkout, and payment integration test cases.
    - Test execution records, including RUN-001 to RUN-003.
    - Simulated payment recovery testing results.
    - Relevant test data and environment configurations.
    - Defect records and associated verification evidence.
    - Requirements and risk traceability records.
    - Test planning, coverage, and reporting information.

    These work products should remain within their established
    test management systems and repositories, with applicable
    versions and access arrangements preserved.

    10. Resource Disposition

    The payment simulation environment and test management
    workspace should remain available to support outstanding
    integration and subsequent regression testing activities.

    Temporary testing accounts and other resources should be
    reviewed and released where no longer required, while
    authorized access necessary for outstanding work should
    be retained.

    The proposed resource arrangements must be confirmed
    before resources are released or transferred.

    11. Lessons Learned and Recommended Improvements

    11.1. Effective Practices

    Continuing independent testing activities when an external
    dependency was unavailable reduced disruption to testing
    activities that did not depend on that environment.

    This approach should be retained during subsequent testing.

    11.2. Identified Improvement

    External dependency readiness should be verified earlier
    during test preparation to identify potential availability
    problems before dependent activities are scheduled.

    11.3. Proposed Improvement Action

    Action reference: IMP-01
    Proposed owner: Test manager
    Implementation: Next test planning cycle

    Introduce earlier external environment readiness checks
    and coordinate availability with the responsible provider
    representatives.

    Implementation should be verified by reviewing the updated
    readiness checks and corresponding test schedule.

    12. Completion Decision

    Decision status: Pending authorization.

    The responsible stakeholders must determine whether testing
    should continue or whether the current testing activities
    may conclude with the documented limitations.

    If completion is authorized despite the unmet exit criteria,
    the decision, associated conditions, remaining risks, and
    agreed responsibilities for outstanding work must be recorded.

    Release authorization is outside the scope of this decision.

    13. Supporting Work Products

    - Test Plan
    - Test Case Specification
    - Test Execution Records
    - Defect Register
    - Risk Register
    - Test Monitoring and Control workbook
    - Test Progress Reports
    - Escalation Record ESC-01
    ```

Although a test completion report supports decisions concerning further testing, subsequent development activities, and the acceptance of remaining risks, preparing the report or concluding testing activities does not independently authorize the release of the application. Release decisions remain the responsibility of stakeholders with the appropriate authority and should consider testing evidence alongside other relevant information.

Effective test management connects the establishment of a test strategy, the assessment of risks, the planning of testing activities, the management of defects, and the continuous evaluation of testing outcomes. Having examined these activities and their associated work products individually, the following [Test Management Summary](../summary.md) consolidates the concepts and relationships that contribute to the management of software testing throughout the software development life cycle.
