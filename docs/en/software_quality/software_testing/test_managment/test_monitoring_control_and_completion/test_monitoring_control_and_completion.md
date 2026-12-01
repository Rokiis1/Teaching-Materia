# Test Monitoring, Control, and Completion

## Table of Contents: Test Monitoring, Control, and Completion

- [Test Monitoring and Control](#test-monitoring-and-control)
- [Test Metrics](#test-metrics)
- [Traceability in Software Testing](#traceability-in-software-testing)
- [Test Coverage](#test-coverage)
- [Test Progress Reporting and Escalation](#test-progress-reporting-and-escalation)
- [Test Completion and Completion Reporting](#test-completion-and-completion-reporting)

Establishing a test strategy, assessing risks, and preparing a test plan provide a foundation for organizing testing activities. However, actual testing progress may differ from initial expectations as new information becomes available, defects are identified, and project circumstances change. **Test monitoring and control** enable teams to evaluate actual progress against the established testing objectives and plans, identify significant deviations, and determine whether adjustments are required. As testing activities approach an agreed completion point, the accumulated evidence provides a basis for evaluating achieved results, outstanding work, and remaining product risks. **Test completion** ensures that these outcomes are documented and communicated and that testing activities are concluded in an organized manner. We begin by examining the relationship between test monitoring and test control.

## Test Monitoring and Control

Testing activities need to be continuously evaluated to determine whether they are progressing as expected and contributing to the established testing objectives. **Test monitoring** involves collecting and evaluating information about testing, including comparing actual progress and results against the test plan, while **test control** involves taking appropriate actions based on this information to support the achievement of the testing objectives **(ISTQB, 2024, Sections 1.4.1 and 5.3)**. Together, they form a continuous feedback loop in which teams assess the current testing position, identify significant deviations and risks, implement appropriate actions, and evaluate their effectiveness, as illustrated in the following diagram.

![Test monitoring and control process showing progress assessment, control actions, and a continuous feedback loop](./assets/images/test_monitoring_control.png)

Test monitoring applies throughout the testing process rather than only during test execution. The information collected depends on the activities being performed, the established testing objectives, and the decisions that need to be supported. During test preparation, monitoring may concentrate on the readiness of testware, environments, and resources, while during test execution it may concentrate on achieved results, coverage, unresolved defects, and remaining work. As testing progresses, the information required may change to reflect the current activities and circumstances. The following table illustrates common areas of test monitoring and the information that may be evaluated.

| Monitoring area            | Information evaluated                                                                                       |
|----------------------------|-------------------------------------------------------------------------------------------------------------|
| Test preparation           | Progress in designing, reviewing, and preparing test cases, test data, and other testware.                  |
| Test environment readiness | Availability and readiness of required environments, configurations, tools, and external services.          |
| Test execution             | Actual execution progress and results compared with planned testing activities.                             |
| Test coverage              | Achieved coverage compared with established coverage objectives and criteria.                               |
| Defect management          | Outstanding defects, their significance, and progress in correction and verification.                       |
| Resource utilization       | Actual effort, resource availability, and estimated effort required for remaining activities.               |
| Test scheduling            | Progress against planned activities, dependencies, deadlines, and milestones.                               |
| Risk management            | Changes in product and project risks and the effectiveness of planned risk mitigation activities.           |
| Entry and exit criteria    | Whether the conditions for beginning or completing relevant testing activities have been satisfied.         |

Monitoring information should be evaluated in relation to the corresponding expectations established during [Test Planning](../test_planning/test_planning.md), including testing objectives, planned activities, resource estimates, coverage objectives, schedules, and applicable entry and exit criteria. However, identifying a deviation from the plan does not independently determine whether corrective action is required, since its significance depends on the affected testing objectives, associated risks, dependencies, and potential consequences for subsequent activities. Similarly, satisfying an individual progress target does not necessarily establish that testing is progressing satisfactorily. For example, the number of executed test cases may correspond to the planned execution target while important payment recovery tests remain blocked. Although the overall execution progress appears satisfactory, the outstanding tests may represent a significant gap in the evaluation of a high-risk application capability.

In addition to evaluating the current testing position, monitoring should support an assessment of anticipated progress and the feasibility of achieving remaining testing objectives within the established arrangements. This involves considering outstanding activities, remaining effort, resource availability, dependencies, and circumstances that may affect future progress. For example, test preparation may currently be progressing according to schedule, while an anticipated delay in the availability of an external test environment indicates that subsequent integration testing activities may not be completed as planned. Identifying such circumstances before they result in actual deviations allows teams to consider preventive actions rather than respond only after planned activities have been affected.

When monitoring identifies an actual or anticipated deviation, an emerging risk, or another circumstance requiring attention, test control provides a means of responding to it. Control actions may involve adjusting the organization, priorities, resources, or timing of testing activities to address the identified circumstances and support the established testing objectives. The following table illustrates possible control actions in response to different monitoring findings.

| Monitoring finding                                         | Possible test control action                                                                                |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Test preparation is progressing more slowly than planned.  | Reallocate available resources or adjust the preparation schedule.                                          |
| A required test environment is unavailable.                | Coordinate its restoration, escalate the impediment, or reschedule dependent testing activities.            |
| High-priority tests remain unexecuted.                     | Reassess the execution order and prioritize the outstanding tests.                                          |
| Achieved coverage is below the established objective.      | Identify uncovered items and prepare or execute additional tests where necessary.                           |
| A significant defect prevents other tests from progressing.| Coordinate defect investigation and correction and adjust dependent testing activities.                     |
| Actual testing effort exceeds the estimate.                | Reassess the remaining effort, resource requirements, and feasibility of the planned schedule.              |
| A new product risk is identified.                          | Reassess testing priorities, scope, and the selected test approach where necessary.                         |
| Applicable exit criteria have not been satisfied.          | Determine the additional activities required or communicate the implications for completion decisions.      |

The appropriate control action depends on the cause and significance of the identified problem, its potential consequences, and the available options for addressing it. Some deviations may be managed within the existing test plan, while others may require changes to agreed schedules, resources, scope, or testing objectives. Changes that exceed the authority of the participants coordinating testing should be communicated to the appropriate stakeholders for evaluation and decision-making. Once an action has been agreed upon, responsibility for its implementation and the expected outcome should be established so that its progress and effectiveness can be evaluated through subsequent monitoring. The following example illustrates how monitoring findings may be translated into coordinated control actions when a planned testing dependency becomes unavailable.

!!! example "Monitoring and controlling payment integration testing"

    During testing of the online shop release, the team monitors the readiness of the external payment provider's test environment, which, as established during test planning, is expected to be available by the end of Day 2 to support external payment integration testing during Days 3 and 4. However, at the end of Day 2, the environment remains unavailable. The previously identified project risk R-04 has materialized, the corresponding entry criterion EC-06 remains unsatisfied, and milestone MS-02 has not been achieved. The team evaluates the implications of this deviation for the planned testing activities, associated product risks, and remaining schedule, establishing the control actions illustrated in the following table.

    | Area                  | Monitoring finding                                                            | Control action                                                                                        |
    |-----------------------|-------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
    | Environment readiness | The external payment provider's test environment remains unavailable.         | Coordinate with the responsible participants to restore environment availability.                     |
    | Entry criteria        | EC-06 has not been satisfied.                                                 | Postpone the dependent external payment integration tests until the required conditions are available.|
    | Schedule              | Milestone MS-02 has not been achieved.                                        | Reassess the schedule for external payment integration testing.                                       |
    | Test execution        | Other independent testing activities can proceed.                             | Continue available discount, checkout, and other independent tests according to their priorities.     |
    | Product risks         | Additional evidence concerning actual payment integration remains outstanding.| Reassess the associated product risks and communicate the current testing limitations.                |

    Following the implementation of these control actions, the team continues monitoring environment availability, progress on independent testing activities, and the feasibility of completing the outstanding payment tests within the remaining schedule. If the environment becomes available, the team reassesses the remaining effort and determines whether the postponed activities can proceed within the revised schedule. However, if the impediment remains unresolved, further control actions or stakeholder decisions may be required concerning the remaining testing activities, delivery arrangements, and associated product risks. Progress on independent testing activities does not compensate for the outstanding payment integration evidence, so this limitation should remain visible when evaluating the achievement of testing objectives and applicable exit criteria.

As illustrated in the preceding example, test control should not be treated as a one-time response to an identified deviation. The effectiveness of implemented actions needs to be evaluated through subsequent monitoring to determine whether the original problem has been addressed, whether progress is recovering, and whether additional adjustments are necessary. Where control actions introduce agreed changes to the test plan, subsequent monitoring should use the updated expectations while retaining visibility into significant deviations from the original plan. Maintaining information about identified deviations, agreed control actions, assigned responsibilities, and resulting outcomes provides continuity between monitoring findings and the decisions made in response to them.

Effective monitoring and control depend on accurate, timely, and relevant information that allows teams to evaluate testing activities consistently. To support this evaluation, teams establish quantitative measures that provide information about achieved results, remaining work, resource utilization, and other relevant aspects of testing. The following section examines **test metrics** and how these measures are defined, calculated, and interpreted.

## Test Metrics

**Test metrics** are quantitative measures used to evaluate different aspects of testing, including preparation, execution, coverage, defects, resource utilization, and risks. They provide a measurable basis for assessing testing activities and their outcomes in relation to established objectives and expectations **(ISTQB, 2024, Section 5.3.1)**. The selection of appropriate metrics depends on the information required to support testing decisions rather than solely on the measurements available within the tools used by the team. While execution metrics describe the extent and results of performed tests, defect metrics provide information about identified problems and their resolution. Other metrics may describe the readiness of testing activities, utilization of resources, achievement of coverage objectives, or changes in identified risks. The following table illustrates common categories of test metrics and the information they are intended to provide.

| Metric category             | Purpose                                                                                            | Example metrics                                                                                              |
| --------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Test preparation metrics    | Evaluate the preparation and readiness of planned testing activities.                              | Number of designed, reviewed, and ready test cases, test preparation percentage.                             |
| Test execution metrics      | Evaluate the extent and results of test execution.                                                 | Number of executed, passed, failed, blocked, and not yet executed test cases, execution progress, pass rate. |
| Defect metrics              | Evaluate identified defects and their current resolution status.                                   | Open defect count, closed defect count, defect age, reopened defect count, distribution by severity.         |
| Coverage metrics            | Evaluate the extent to which selected coverage items have been addressed by testing.               | Requirements coverage, functional coverage, statement coverage, branch coverage.                             |
| Effort and resource metrics | Evaluate the utilization of testing resources and effort.                                          | Planned effort, actual effort, estimated remaining effort, effort variance.                                  |
| Schedule metrics            | Evaluate the timing of testing activities and achievement of planned milestones.                   | Milestone achievement, schedule deviations, duration of delayed activities.                                  |
| Risk metrics                | Provide quantitative information about identified risks and their current assessment or treatment. | Number of outstanding High risks, distribution of current risk levels, completed risk mitigation actions.    |
| Cost metrics                | Evaluate expenditure associated with testing activities where applicable.                          | Planned testing costs, actual testing costs, cost variance.                                                  |

Not every metric is relevant to every testing activity or project. For example, code coverage metrics may be relevant when evaluating component testing, while environment readiness and execution metrics may be more significant during system integration testing. The selected metrics should therefore reflect the established testing objectives, test levels, test approaches, and information needs. Once appropriate metrics have been selected, their definitions should establish what is being measured and how the resulting values are obtained to ensure consistent interpretation. Metrics with similar names may produce different results when their scope, counting methods, or calculation rules differ. The following table illustrates common considerations when defining a test metric.

| Metric attribute      | Purpose                                                                                                |
| --------------------- | ------------------------------------------------------------------------------------------------------ |
| Measurement objective | Establishes what information the metric is intended to provide.                                        |
| Measurement scope     | Identifies the applicable test activities, application areas, test levels, builds, or work products.   |
| Counting criteria     | Establishes which items are included or excluded from the measurement.                                 |
| Calculation method    | Defines how the metric value is calculated from the available information.                             |
| Unit of measurement   | Establishes whether the result is expressed as a count, percentage, duration, cost, or another unit.   |
| Data source           | Identifies the records or tools from which the measurement information is obtained.                    |
| Measurement period    | Establishes the period or point in time represented by the measurement.                                |
| Reference value       | Identifies an applicable target, planned value, or baseline against which the result may be evaluated. |

The importance of establishing consistent metric definitions can be illustrated through the distinction between the number of executed test cases and the number of test execution attempts. A single test case may be executed several times during initial testing, defect reproduction, confirmation testing, and regression testing. Counting every execution attempt as a separate completed test case may therefore produce misleading information about the extent of planned testing that has been performed. Similarly, percentage-based metrics require a clearly defined denominator, since a pass rate calculated using executed test cases provides different information from a pass percentage calculated using all planned test cases. Neither calculation is inherently incorrect, provided that its definition and interpretation are clearly established. The following example illustrates how different execution metrics may be calculated from the same set of test execution data.

!!! example "Calculating test execution metrics"

    At a selected system testing milestone, an online shop team has 100 planned test cases. To evaluate the extent and results of test execution consistently, the current status of each planned test case is recorded once, regardless of how many execution attempts have been performed. The resulting distribution of test case statuses is illustrated in the following table.

    | Test case status | Number of test cases |
    | ---------------- | -------------------: |
    | Passed           |                   65 |
    | Failed           |                    5 |
    | Blocked          |                   10 |
    | Not yet run      |                   20 |
    | **Total**        |              **100** |

    For this example, only test cases with a current Passed or Failed status count as executed. Blocked test cases are recorded separately and excluded from the executed test case count. Based on these counting criteria, the team calculates several metrics to evaluate different aspects of test execution.

    **Execution progress** measures the proportion of planned test cases that have been executed.

    $$
    \text{Execution progress (\%)} =
    \frac{\text{Executed test cases}}{\text{Planned test cases}}
    \times 100
    $$

    $$
    \frac{70}{100} \times 100 = 70\%
    $$

    **Pass rate** measures the proportion of executed test cases that have passed.

    $$
    \text{Pass rate (\%)} =
    \frac{\text{Passed test cases}}{\text{Executed test cases}}
    \times 100
    $$

    $$
    \frac{65}{70} \times 100 \approx 92.9\%
    $$

    **Failure rate** measures the proportion of executed test cases that have failed.

    $$
    \text{Failure rate (\%)} =
    \frac{\text{Failed test cases}}{\text{Executed test cases}}
    \times 100
    $$

    $$
    \frac{5}{70} \times 100 \approx 7.1\%
    $$

    **Blocked test rate** measures the proportion of planned test cases that are currently blocked.

    $$
    \text{Blocked test rate (\%)} =
    \frac{\text{Blocked test cases}}{\text{Planned test cases}}
    \times 100
    $$

    $$
    \frac{10}{100} \times 100 = 10\%
    $$

    Although these metrics are derived from the same test execution data, they describe complementary aspects of the current testing position. Execution progress describes the extent of completed execution, pass and failure rates describe the results of executed tests, and the blocked test rate identifies a proportion of the planned test set that cannot currently be executed. The following table summarizes the resulting metrics, together with the proportion of planned test cases that have not yet been run.

    | Metric                                       | Result |
    | -------------------------------------------- | -----: |
    | Execution progress                           |    70% |
    | Pass rate                                    |  92.9% |
    | Failure rate                                 |   7.1% |
    | Blocked test rate                            |    10% |
    | Not yet run as a proportion of planned tests |    20% |

    Although the pass rate is approximately 92.9%, only 65% of all planned test cases currently have a Passed status. The difference arises because the pass rate considers only executed test cases, while the latter percentage considers the complete planned test set. Interpreting these metrics together provides a more complete understanding of the current execution position than evaluating any individual percentage in isolation.

Beyond evaluating test execution, similar measurement principles can be applied to other testing activities and their associated planning expectations. Some metrics express the proportion of completed activities or achieved objectives, while others quantify deviations by comparing measured values with established reference values. These calculations may support the evaluation of preparation progress, resource utilization, schedule performance, milestone achievement, and testing costs. The following table illustrates additional calculations that may be used when evaluating testing activities.

| Metric                                           | Calculation                                                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Test preparation progress (%)                    | Ready test cases / Planned test cases × 100                                                            |
| Execution progress deviation (percentage points) | Actual execution progress (%) − Planned execution progress (%)                                         |
| Effort variance                                  | Actual effort − Planned effort for the corresponding work or period                                    |
| Effort variance (%)                              | (Actual effort − Planned effort) / Planned effort × 100                                                |
| Schedule deviation                               | Actual or forecast completion date − Planned completion date                                           |
| Milestone achievement (%)                        | Achieved milestones due by the measurement point / Total milestones due by the measurement point × 100 |
| Cost variance                                    | Actual cost − Planned cost for the corresponding work or period                                        |

When applying these calculations, the measured values and their corresponding reference values should represent comparable activities, scopes, or measurement periods. Percentage-based calculations also require a denominator greater than zero. Where no applicable items or reference values exist, the corresponding percentage should be recorded as not applicable or unavailable rather than reported as zero, since a zero value would imply a measurement result that has not actually been established.

While preparation, execution, effort, and schedule metrics primarily describe the progress and organization of testing activities, **defect metrics** provide quantitative information about the defects maintained through the process described in [Defect Management](../defect_management/defect_management.md). They may describe the current defect population, changes in defect status, the distribution of defects according to their significance, or the time required to address reported problems. The following table illustrates commonly used defect metrics and their corresponding measurement definitions.

| Defect metric                | Measurement definition                                                                          |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| Reported defect count        | Number of distinct defect records created within the defined scope and measurement period.      |
| Open defect count            | Number of defects that have not reached an agreed closed state at the measurement point.        |
| Closed defect count          | Number of defects in a closed state at the measurement point.                                   |
| Fixed defect count           | Number of defects with a recorded Fixed resolution, according to the defined counting criteria. |
| Reopened defect count        | Number of distinct defects reopened during the measurement period.                              |
| Defect severity distribution | Number or proportion of defects within each defined severity category.                          |
| Defect priority distribution | Number or proportion of defects within each defined priority category.                          |
| Defect age                   | Elapsed time between the reporting date and the measurement date for an outstanding defect.     |
| Average open defect age      | Sum of the ages of outstanding defects divided by the number of outstanding defects.            |
| Defect closure time          | Elapsed time between reporting and closure, according to the established measurement rules.     |

The distinction between defect status and resolution outcome is particularly important when interpreting these metrics. A defect with a Fixed resolution may still require verification, while a closed defect record may represent a duplicate report or another outcome that did not involve correction. Consequently, the number of closed defects should not automatically be interpreted as the number of successfully corrected defects. Evaluating the current defect population may therefore require several complementary metrics that describe not only the number of outstanding defects but also their significance and the time for which they have remained unresolved. The following example illustrates how such information may be obtained from existing defect records.

!!! example "Calculating defect metrics"

    At a selected reporting point, the online shop team reviews 12 distinct defect records maintained within the scope of system testing. To evaluate the current defect population and the progress of defect handling activities, the team examines the distribution of these records according to their current statuses.

    | Current defect status  | Number of defects |
    | ---------------------- | ----------------: |
    | New                    |                 2 |
    | Assigned               |                 1 |
    | In Progress            |                 2 |
    | Ready for Verification |                 2 |
    | Closed                 |                 5 |
    | **Total**              |            **12** |

    According to the established counting criteria, all defects that have not reached the Closed status are counted as open. The team therefore has seven open defects and five closed defects, providing the information required to calculate the proportion of defect records that have reached closure.

    The **defect closure percentage** describes the proportion of defect records that are currently closed.

    $$
    \text{Defect closure percentage} =
    \frac{\text{Closed defect records}}{\text{Total defect records}}
    \times 100
    $$

    $$
    \frac{5}{12} \times 100 \approx 41.7\%
    $$

    In addition to evaluating the proportion of closed defect records, the team examines how long the outstanding defects have remained open. The ages of the seven open defects are 1, 1, 2, 2, 3, 4, and 5 days. Using these values, the team calculates the **average open defect age**.

    $$
    \text{Average open defect age} =
    \frac{\text{Sum of open defect ages}}{\text{Number of open defects}}
    $$

    $$
    \frac{1+1+2+2+3+4+5}{7}
    \approx 2.6\text{ days}
    $$

    While the average open defect age provides information about how long outstanding defects have remained unresolved, it does not describe their potential consequences. To complement this information, the team examines the distribution of open defects according to their severity, as illustrated in the following table.

    | Severity  | Number of open defects |
    | --------- | ---------------------: |
    | Critical  |                      1 |
    | High      |                      2 |
    | Medium    |                      3 |
    | Low       |                      1 |
    | **Total** |                  **7** |

    Although approximately 41.7% of the defect records are closed and the average age of the outstanding defects is approximately 2.6 days, the severity distribution identifies the presence of a Critical defect and two High severity defects. These outstanding defects may require particular attention regardless of the overall closure percentage or average defect age, demonstrating why defect metrics should be evaluated in relation to one another and the circumstances of the affected functionality.

Test metrics may be obtained from test management tools, defect management systems, automated testing tools, coverage tools, resource tracking systems, and other sources of testing information. Some measurements can be collected automatically, while others require manual evaluation or consolidation of information from several sources. Regardless of the collection method, the resulting measurements should reflect consistent definitions and reliable underlying records, particularly when metrics are compared across different measurement periods. Changes in measurement scope or counting criteria may affect the resulting values without necessarily representing a corresponding change in testing progress or application quality. For example, adding newly designed test cases to the planned test set may reduce the execution progress percentage even though no previously completed testing has been lost. Similarly, an increase in reported defects may result from expanded testing activities rather than independently indicate a deterioration in application quality.

Test metrics should therefore be interpreted according to what they actually measure and the circumstances under which the measurements were obtained. A high pass rate does not establish that important functionality has been adequately tested, while a low number of reported defects does not necessarily indicate high application quality. To evaluate the significance of measured testing activities and their results, teams also need to understand which requirements, product risks, and other parts of the test basis have been addressed. Establishing this understanding requires maintaining relationships between the relevant work products, testing activities, and supporting evidence. The following section examines **requirements traceability** and how these relationships are established and maintained to support the evaluation of testing coverage and results.

## Traceability in Software Testing

**Traceability** in software testing refers to the ability to establish and follow relationships between the test basis, testware, test execution results, and reported defects. These relationships allow teams to determine why particular testing activities are performed, what aspects of the application they address, and what evidence has been obtained through their execution. Maintaining traceability supports the evaluation of test coverage, change impact analysis, defect investigation, and the assessment of testing outcomes. One common application of traceability is **requirements traceability**, which establishes relationships between requirements and the testing work products associated with their evaluation, allowing teams to determine how specified behavior is addressed by testing and locate the corresponding test evidence. These relationships can be followed in two directions, as illustrated in the following diagram.

![Forward and backward requirements traceability diagram](./assets/images/requirements_traceability.png)

**Forward traceability** allows a team to start with a requirement and identify the associated test conditions, test cases, execution results, and reported defects where applicable. It supports the identification of requirements that have not yet been addressed by test design or execution. In contrast, **backward traceability** allows a team to start with a test case, execution result, or defect report and identify the requirement or other part of the test basis to which it relates. It supports understanding the purpose of testing activities and the significance of observed results. Together, these directions allow teams to examine the relationships between specified behavior, the testing activities performed to evaluate it, and the resulting evidence.

Although requirements commonly provide a basis for deriving tests, traceability is not limited to requirements. As established during [Risk Management](../risk_management/risk_management.md) and [Test Planning](../test_planning/test_planning.md), testing activities may also address identified product risks, testing objectives, application designs, and other relevant parts of the test basis. A test without a direct requirement reference is therefore not necessarily unnecessary, provided that its purpose can be established through other relevant information. The relationships maintained throughout the testing process may consequently involve different parts of the test basis and various testing work products, as illustrated in the following table.

| Traceability relationship                  | Purpose                                                                                      |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------|
| Requirement to test condition or test case | Identifies how specified behavior is addressed by testing.                                   |
| Product risk to test condition or test case| Identifies testing activities intended to evaluate an identified risk.                       |
| Testing objective to test activities       | Identifies activities contributing to the achievement of an established testing objective.   |
| Test condition to test case                | Identifies how an aspect selected for testing is evaluated through specific tests.           |
| Test case to execution record              | Identifies the results and evidence obtained through test execution.                         |
| Execution record to defect report          | Associates an observed problem with the execution evidence through which it was identified.  |
| Defect report to verification results      | Identifies the evidence obtained when evaluating an implemented correction.                  |

Teams may maintain these relationships through links within test management and defect management systems or through a structured work product commonly referred to as a **traceability matrix**. A **requirements traceability matrix (RTM)** specifically focuses on the relationships between requirements and their associated testing work products. Depending on the information maintained by the team, it may also include references to test conditions, test scenarios, execution records, and reported defects. The structure of the matrix should reflect how testing activities are organized and which work products are maintained. For example, test scenario identifiers may be included when separately identified scenarios form part of the test design, but they are not required when test cases are derived directly from requirements, test conditions, or other relevant parts of the test basis.

Traceability does not require a fixed sequence of relationships between all testing work products or a one-to-one relationship between individual items. One requirement may be addressed by several test cases, while one test case may address several requirements or product risks. Similarly, a test case may be associated with multiple execution records obtained under different testing circumstances or against different application versions. The maintained relationships should therefore reflect the actual structure of the testing work rather than impose unnecessary intermediate work products. The following example illustrates how such relationships may be maintained throughout the testing and defect management activities associated with a particular requirement.

!!! example "Tracing a discount requirement to test evidence"

    As established in the preceding chapters, the online shop team maintains requirement REQ-DISC-01, which specifies the applicable discount calculation behavior. The associated product risk R-02 concerns incorrect discount calculations, while test case TC-DISC-01 evaluates the application of an eligible discount. As the test case is executed and the identified defect progresses through its life cycle, additional execution records and application build references become associated with these work products. The following extract from the traceability matrix illustrates how the team maintains relationships between the requirement, associated product risk, test case, execution records, application builds, and reported defect.

    | Requirement | Product risk | Test case  | Execution reference | Build   | Result | Associated defect |
    | ----------- | ------------ | ---------- | ------------------- | ------- | ------ | ----------------- |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-001             | Build A | Failed | DEF-001           |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-002             | Build A | Failed | DEF-001           |
    | REQ-DISC-01 | R-02         | TC-DISC-01 | RUN-003             | Build B | Passed | DEF-001           |

    Through forward traceability, the team can identify the testing activities associated with REQ-DISC-01 and R-02 and examine the corresponding execution results. Conversely, through backward traceability, the team can start with DEF-001 and identify the execution records, test case, requirement, and product risk associated with the reported problem. These relationships also allow the team to distinguish between evidence obtained against different application versions. Although RUN-003 provides successful confirmation testing evidence for Build B, the earlier failed execution results remain associated with Build A, preserving the distinction between historical and current testing evidence.

    When interpreting the information maintained in the traceability matrix, it is important to distinguish between the associated work products and their individual execution records. The repeated execution of TC-DISC-01 does not represent three distinct test cases or three separately covered requirements. While the traceability matrix preserves the individual execution records and their relationships, the applicable metric or coverage criterion determines how the associated items are counted. This distinction allows teams to retain relevant testing evidence without introducing misleading measurements of testing progress or coverage.

Beyond locating testing evidence and supporting its interpretation, traceability also contributes to **change impact analysis**. When a requirement is modified, the maintained relationships help identify associated test conditions, test cases, and other testing work products that may require review or modification. Similarly, when a product risk is reassessed, the team can identify testing activities associated with its evaluation and determine whether additional testing is necessary. However, existing traceability relationships provide a starting point for impact analysis rather than a complete assessment, since changes may also affect shared components, related requirements, or behavior not represented in the existing records. To remain useful for these activities, traceability relationships need to be maintained as requirements, risks, testware, and application versions evolve. Missing relationships may prevent relevant evidence from being located, while outdated or incorrect relationships may lead to misleading conclusions about the extent or results of testing. Execution records should therefore identify the applicable application build or version, and relationships should be reviewed when associated work products change.

Although maintaining traceability allows teams to identify testing activities associated with particular requirements, product risks, and other parts of the test basis, the existence of these relationships does not independently establish that the associated items have been adequately addressed. Determining the extent to which they have been covered requires established criteria that define what constitutes coverage and how it is measured. **Traceability provides access to the evidence, while coverage criteria determine whether particular items count as covered.** The following section examines **test coverage** and how these criteria are used to measure and evaluate the extent of testing.

## Test Coverage

**Test coverage** measures the extent to which selected **coverage items** have been addressed by testing according to defined coverage criteria. Coverage items may represent requirements, product risks, test conditions, test scenarios, code elements, or other aspects selected for evaluation. Measuring coverage allows teams to assess the extent of testing, identify outstanding gaps, and evaluate achieved results against established coverage objectives. As established in the preceding section, traceability provides relationships between the relevant work products and supporting evidence. To measure coverage, the team must additionally establish which items are included in the measurement scope and what conditions each item must satisfy to count as covered. The same coverage items may therefore be evaluated using different criteria depending on the information required. The following table illustrates common coverage areas and their corresponding coverage items.

| Coverage area           | Possible coverage items                                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements coverage   | Functional and non-functional requirements.                                                                                                        |
| Product risk coverage   | Identified product risks selected for evaluation through testing.                                                                                  |
| Functional coverage     | Functional test conditions, selected test scenarios, equivalence partitions, boundary value coverage items, decision rules, and state transitions. |
| Non-functional coverage | Selected quality characteristics, non-functional test conditions, workload profiles, configurations, and usage conditions.                         |
| Code coverage           | Executable statements, branches, and other selected structural elements.                                                                           |

These coverage areas are not necessarily mutually exclusive, since a single test may contribute to several coverage measures. For example, a test addressing a payment recovery requirement may also contribute to product risk coverage, functional coverage, and code coverage. Each measure nevertheless retains its own coverage items, scope, and counting criteria, which determine how the associated testing evidence contributes to the resulting coverage measurement.

**Requirements coverage** measures the proportion of requirements in scope that satisfy a defined coverage criterion. During test preparation, a team may assess how many requirements are addressed by designed test cases, while during test execution it may assess how many requirements have had relevant specified behavior exercised by at least one associated test. Under these criteria, a requirement may count as covered by test design before execution begins and may count as exercised even if an associated test fails. Neither measure independently establishes that every relevant test condition has been exercised or that the requirement has been satisfied.

**Product risk coverage** measures the extent to which identified product risks have been addressed by selected testing activities. Depending on the established criterion, a team may assess whether relevant tests have been designed for each product risk or whether those tests have been executed. For example, a product risk associated with duplicate payment charges may be addressed through tests evaluating payment recovery, repeated payment requests, and payment and order status consistency. However, the existence or execution of associated tests does not independently establish that the risk has been sufficiently mitigated. Risk coverage should therefore be evaluated alongside the significance of the risks, achieved testing results, and remaining uncertainties, as discussed in [Risk Management](../risk_management/risk_management.md).

**Functional coverage** assesses the extent to which selected aspects of specified functional behavior have been addressed by testing. A team may measure coverage of identified functional test conditions or selected test scenarios, or it may use [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/) to identify more specific coverage items, such as equivalence partitions, boundary value coverage items, feasible decision rules, state transitions, or use case scenarios. The selection of coverage items depends on the functional behavior being evaluated and the information the team intends to obtain through the measurement. The following diagram illustrates how different functional coverage measures may be established and evaluated using the available testing evidence.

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

The diagram illustrates possible choices of functional coverage items rather than mandatory stages of test design. These choices allow teams to evaluate functional behavior at different levels of detail. For example, equivalence partition coverage for discount eligibility may identify whether both eligible and ineligible conditions have been exercised, even when the corresponding discount requirement already counts as exercised under a broader requirements coverage criterion.

**Non-functional coverage** assesses the extent to which selected non-functional requirements, test conditions, or other relevant items have been addressed by testing. For example, performance testing coverage may be evaluated against identified workload profiles, while compatibility testing coverage may be evaluated against selected browser, device, and operating system configurations. The coverage items and criteria should reflect the particular quality characteristics and testing objectives being evaluated. Exercising every selected workload profile, for instance, establishes coverage of those profiles but does not independently establish that the applicable performance requirements have been satisfied.

**Code coverage** measures the proportion of selected code elements exercised during test execution. Statement coverage measures the extent to which executable statements have been exercised, while branch coverage measures the extent to which branches have been exercised. These measures are examined in [White-Box Testing Techniques](../../test_case_design/white_box_testing_techniques/). Although these measures are commonly associated with white-box testing techniques, coverage tools can collect structural coverage information during the execution of tests designed using both black-box and white-box techniques. Code coverage provides evidence about exercised code but does not independently establish that all requirements have been tested or that the executed code behaves correctly.

Despite the differences between these coverage areas, the calculation of coverage percentages follows a common principle. The team identifies the applicable coverage items, establishes the counting criterion, and examines the available evidence to determine how many distinct items satisfy that criterion. Each applicable item is counted once within the corresponding measure, even if several tests address it. When the total number of applicable items is greater than zero, the following general formula can be used.

$$
\text{Coverage (\%)} =
\frac{\text{Number of items meeting the coverage criterion}}
{\text{Total number of applicable items in scope}}
\times 100
$$

The formulas associated with individual test design techniques apply this same principle to their respective coverage items. Equivalence partition coverage, for example, uses exercised equivalence partitions as the numerator and identified equivalence partitions as the denominator. Where several coverage measures are used, the resulting measurements may be consolidated within a **test coverage summary**, which identifies the selected measures, applicable scope, counting criteria, and achieved coverage results. The following example illustrates how such a summary may be established and interpreted using different coverage measures associated with the same application.

!!! example "Calculating and interpreting test coverage for an online shop"

    At a selected system testing milestone, an online shop team has 20 requirements and eight checkout scenarios within the defined testing scope. For a discount eligibility condition, the team has also identified two equivalence partitions representing eligible and ineligible conditions. Using the available test design and execution records, the team assesses the extent to which these items satisfy their respective coverage criteria. To calculate requirements coverage by execution, it counts each requirement for which at least one associated test has exercised relevant specified behavior. The available evidence shows that 15 distinct requirements satisfy this criterion, resulting in the following coverage measurement.

    $$
    \text{Requirements coverage by execution} =
    \frac{15}{20} \times 100 = 75\%
    $$

    The same general calculation is applied to the other selected coverage measures using their respective coverage items and counting criteria. The resulting measurements are consolidated in the following test coverage summary, allowing the team to evaluate the extent of testing from several complementary perspectives.

    | Coverage measure                        | Counting criterion                                                   | Calculation   | Result       |
    | --------------------------------------- | -------------------------------------------------------------------- | ------------- | ------------ |
    | Requirements coverage by design         | At least one designed test case addresses the requirement.           | 20/20 × 100   | 100%         |
    | Requirements coverage by execution      | At least one associated test exercises relevant specified behavior.  | 15/20 × 100   | 75%          |
    | Checkout scenario coverage              | A test exercises the defined checkout scenario.                      | 6/8 × 100     | 75%          |
    | Discount equivalence partition coverage | A test exercises an identified equivalence partition.                | 1/2 × 100     | 50%          |
    | Statement coverage                      | An executable statement within the selected code scope is exercised. | Not available | Not measured |

    The results indicate that all requirements have been addressed by test design, while five requirements and two checkout scenarios have not yet satisfied their respective execution coverage criteria. The discount equivalence partition coverage identifies a more specific gap because the eligible condition has been exercised while the ineligible condition remains unexercised. However, satisfying a coverage criterion should be distinguished from obtaining a successful testing result. During the initial execution of TC-DISC-01 against Build A, the relevant discount calculation behavior was exercised, but the test failed and resulted in defect report DEF-001. Under the established requirements coverage criterion, REQ-DISC-01 contributes to execution coverage even though the observed behavior did not satisfy the requirement.

    When interpreting the coverage summary, the team must also distinguish between measured coverage results and unavailable measurements. Since statement coverage has not been measured, the absence of a coverage result should not be interpreted as zero coverage. Similarly, the reported percentages should not be averaged into a single overall coverage percentage because they represent different and potentially overlapping coverage items. Each result should instead be evaluated according to its corresponding scope, counting criterion, and coverage objective.

Coverage results should be evaluated against the coverage objectives and criteria established during [Test Planning](../test_planning/test_planning.md). When achieved coverage is below an established objective, the team identifies the uncovered items and evaluates their significance to determine whether additional test design or execution activities are required. These decisions should consider the associated product risks and testing objectives rather than rely solely on the difference between achieved and expected coverage percentages. Conversely, even 100 percent coverage establishes only that every applicable item within the defined scope has satisfied the selected coverage criterion. It does not independently establish that the application is correct, that all relevant testing conditions have been identified, or that the associated product risks have been sufficiently addressed. Coverage results should therefore be interpreted alongside test execution results, outstanding defects, and remaining testing limitations.

Together, the information obtained through test monitoring, metrics, traceability, and coverage assessments provides a foundation for evaluating the current testing position, identifying outstanding work, and determining which matters require further attention. To support coordinated actions and informed decisions, this information must be communicated to the relevant participants and stakeholders in a form appropriate to their responsibilities and information needs. The following section examines **test progress reporting and escalation** and how testing information is communicated throughout the testing process.

## Test Progress Reporting and Escalation

**Test reporting** involves communicating information about testing activities, results, and remaining risks to the relevant stakeholders. While test monitoring and control support the evaluation of testing progress and the determination of appropriate actions, test reporting ensures that the resulting information reaches the people responsible for coordinating activities, addressing problems, and making decisions. Effective reporting therefore involves more than presenting collected measurements, as it also communicates significant findings, their implications, and matters requiring further attention. The content and level of detail of reported information depend on its intended audience and purpose. For example, testers and developers may require detailed execution results and defect references to investigate observed problems, while test managers, project managers, and product owners may require consolidated information about testing progress, outstanding risks, and decisions affecting the agreed scope or schedule.

A **test progress report** communicates the current testing position while testing activities are in progress. Unlike individual execution records, which provide detailed evidence about particular test runs, a test progress report consolidates information across testing activities to provide stakeholders with an overview of achieved results, deviations from planned expectations, significant impediments, and anticipated subsequent activities. Its contents should reflect the established reporting requirements and the information needed to support decisions **(ISTQB, 2024, Section 5.3.2)**. The following table illustrates common reporting areas and the corresponding information that may be included in a test progress report.

| Reporting area        | Information communicated                                                                          |
| --------------------- | ------------------------------------------------------------------------------------------------- |
| Reporting context     | Reporting period, applicable testing scope, application build or version, and relevant milestone. |
| Testing progress      | Current position against planned activities, schedules, and milestones.                           |
| Test results          | Summary of achieved results and significant findings.                                             |
| Test metrics          | Relevant quantitative measures supporting the evaluation of testing activities.                   |
| Test coverage         | Achieved coverage and significant outstanding coverage gaps.                                      |
| Defect status         | Significant unresolved defects and relevant correction or verification activities.                |
| Risks                 | Changes in identified risks, outstanding risk mitigation activities, and remaining uncertainties. |
| Impediments           | Problems affecting the performance or completion of testing activities.                           |
| Control actions       | Actions already implemented or planned in response to monitoring findings.                        |
| Required decisions    | Matters requiring stakeholder agreement, intervention, or authorization.                          |
| Subsequent activities | Planned activities and anticipated developments during the next reporting period.                 |

A test progress report does not necessarily need to include every available measurement or individual test result. Information should be selected according to its relevance to the intended audience, established testing objectives, and decisions requiring attention, while detailed supporting records can remain accessible through references to test management systems, execution records, defect reports, and other relevant work products. In addition to determining what information should be communicated, teams need to establish how and when it should reach the intended recipients. As established during [Test Planning](../test_planning/test_planning.md), reporting arrangements may define the intended recipients, responsible participants, communication channels, and reporting frequency. During testing, these arrangements are applied according to the current circumstances and information needs, using different reporting approaches as illustrated in the following table.

| Reporting approach        | Application                                                                  | Possible communication channel                                    |
| ------------------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Continuous reporting      | Provides ongoing visibility into current testing information.                | Test management dashboard or shared status tracker.               |
| Periodic reporting        | Communicates testing progress at agreed intervals.                           | Daily status update or weekly progress report.                    |
| Milestone-based reporting | Communicates the testing position at a defined project or testing milestone. | Milestone report or review meeting.                               |
| Event-driven reporting    | Communicates significant developments when they occur.                       | Direct notification, issue tracking system, or dedicated meeting. |

These reporting approaches are not mutually exclusive and may be combined to address different information needs. For example, a test management dashboard may provide continuously updated execution and defect information, while a daily progress report communicates significant developments and planned activities. However, when an issue requires immediate attention or intervention beyond the authority of the participants currently addressing it, routine reporting arrangements may not be sufficient. In such circumstances, the issue may need to be escalated rather than communicated only through the next scheduled report.

**Escalation** involves communicating a significant issue to participants with the appropriate responsibility or authority when it requires intervention, additional resources, coordination, or a decision beyond the ability or authority of those currently addressing it. Escalation may be necessary when an issue cannot be resolved through established working arrangements or when delaying its communication could have significant consequences for testing objectives or product risks. However, not every failed test, unresolved defect, or deviation from the test plan requires escalation. The need for escalation depends on the significance of the issue, its urgency, its potential consequences, and the authority available to address it. The following table illustrates circumstances that may require escalation and the reasons why additional intervention or decision-making may be necessary.

| Circumstance                                                                | Reason for escalation                                                                            |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| A significant product risk remains insufficiently evaluated.                | Additional testing activities or decisions concerning remaining risk may be required.            |
| A Critical defect is identified.                                            | Timely coordination and decisions concerning its consequences may be necessary.                  |
| A required external dependency remains unavailable.                         | Resolution may require intervention from participants outside the testing team.                  |
| Testing progress threatens an important milestone.                          | Changes to the schedule, resources, or planned activities may require authorization.             |
| Required testing resources are insufficient.                                | Additional resources or changes to existing allocations may be necessary.                        |
| A proposed change exceeds the agreed testing scope.                         | The appropriate stakeholders may need to evaluate and approve the change.                        |
| Applicable exit criteria cannot be satisfied within the remaining schedule. | Decisions concerning further testing or completion with outstanding limitations may be required. |

When escalation is considered necessary, the communicated information should allow the recipient to understand the issue, evaluate its significance, and determine an appropriate response. Rather than simply communicating that a problem exists, an escalation should identify the current situation, supporting evidence, affected activities or objectives, potential consequences, actions already taken, and the intervention or decision required. The following diagram illustrates how significant issues are evaluated, how the need for escalation is determined, and how the resulting actions and decisions are followed through subsequent monitoring.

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

As illustrated in the diagram, escalation does not itself resolve the reported issue but establishes a means of obtaining the intervention or decision required to address it. The resulting actions and decisions need to be communicated to the relevant participants, recorded where appropriate, and followed through subsequent monitoring to determine whether the issue has been sufficiently addressed or whether further intervention is necessary. The following example illustrates how this process may be applied when an unresolved external dependency threatens the achievement of planned testing objectives.

!!! example "Escalating an unavailable payment test environment"

    As established during test monitoring and control, the external payment provider's test environment remains unavailable at the end of Day 2. Although the testing team can continue independent testing activities, it cannot independently restore the external environment. Since the impediment affects planned external payment integration testing and may prevent the achievement of established testing objectives, the test manager determines that intervention from the responsible stakeholders is required and communicates the issue without waiting for the next scheduled progress report. The following table illustrates the information communicated as part of this escalation.

    | Escalation information        | Communicated details                                                                               |
    | ----------------------------- | -------------------------------------------------------------------------------------------------- |
    | Issue                         | The external payment provider's test environment remains unavailable.                              |
    | Supporting references         | Project risk R-04, entry criterion EC-06, and milestone MS-02.                                     |
    | Affected activities           | External payment integration testing planned for Days 3 and 4.                                     |
    | Potential consequences        | Delayed execution and insufficient evidence concerning actual payment integration behavior.        |
    | Actions already taken         | Independent testing activities have continued, and environment restoration has been requested.     |
    | Escalation recipients         | Responsible project manager and external payment integration representative.                       |
    | Required intervention         | Coordinate environment restoration and obtain an updated availability estimate.                    |
    | Potential subsequent decision | Reassess the testing schedule or determine further actions if the environment remains unavailable. |

    By communicating the affected testing activities, potential consequences, and required intervention, the escalation provides the responsible stakeholders with the information needed to coordinate an appropriate response rather than simply notifying them that payment testing is blocked. The testing team continues monitoring environment availability and communicates subsequent developments through the established reporting arrangements, including any resulting changes to the testing schedule or limitations affecting the achievement of testing objectives.

Throughout the testing process, test progress reporting and escalation allow stakeholders to remain informed about achieved results, significant developments, outstanding problems, and matters requiring intervention or decision-making. When testing reaches a defined completion point, the information accumulated through monitoring, reporting, and associated control activities needs to be consolidated to establish the final testing position for the applicable scope and communicate achieved outcomes, outstanding work, and remaining risks. The following section examines **test completion and completion reporting** and how testing activities are concluded in an organized manner.

## Test Completion and Completion Reporting

**Test completion** encompasses the activities performed to conclude testing at a defined completion point. These activities may take place at the end of a test level, iteration, release, or project, or when testing activities are discontinued. Test completion involves consolidating achieved results, evaluating outstanding work, preserving useful testing work products, transferring responsibilities where necessary, and identifying opportunities for improvement. It also provides stakeholders with a documented account of the testing outcomes and remaining limitations. However, reaching a completion point does not necessarily mean that all planned testing activities have been performed or that all established testing objectives have been achieved. Testing may conclude with outstanding defects, unexecuted tests, unmet exit criteria, or remaining product risks, requiring these circumstances to be evaluated and documented and the corresponding completion decisions to be made by participants with the appropriate responsibility and authority. The following table illustrates common activities performed during test completion.

| Test completion activity           | Purpose                                                                                                          |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Evaluation of testing outcomes     | Establish the extent to which testing objectives, planned activities, and exit criteria have been achieved.      |
| Consolidation of testing evidence  | Bring together relevant test results, coverage measurements, defect information, and supporting records.         |
| Identification of outstanding work | Identify unfinished testing activities, unresolved defects, unmet criteria, and remaining risks.                 |
| Handover of outstanding matters    | Transfer relevant information and responsibilities to participants responsible for subsequent activities.        |
| Preservation of testware           | Retain useful testing work products and evidence for maintenance, regression testing, and future development.    |
| Release or transfer of resources   | Release or hand over testing environments, tools, accounts, and other resources according to subsequent needs.   |
| Evaluation of testing practices    | Identify effective practices, encountered difficulties, and opportunities for improvement.                       |
| Completion reporting               | Communicate the final testing position, achieved outcomes, limitations, and outstanding matters to stakeholders. |

These activities may overlap and do not necessarily follow a fixed sequence, as their extent depends on the nature of the completed testing activities, the applicable development lifecycle, and the needs of subsequent work. An important part of test completion is evaluating the achieved outcomes against the expectations established during planning. As discussed in [Test Planning](../test_planning/test_planning.md), **exit criteria** define the conditions used to evaluate whether particular testing activities can be concluded. During test completion, the team consolidates the available evidence and records the final position against these criteria. Where criteria remain unmet, the associated limitations, reasons, and potential consequences should be documented together with any agreed decisions concerning further testing or the conclusion of existing activities.

Since outstanding work may require continued attention after the current testing activities have concluded, the corresponding information and responsibilities should be transferred to the appropriate participants through an organized handover. This allows subsequent activities to proceed with an understanding of what remains outstanding, why it could not be completed, and what conditions or actions are required to address it. The following table illustrates common matters requiring handover and the information needed to support their subsequent handling.

| Outstanding matter             | Information required for handover                                                                                         |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Unexecuted test cases          | Test case references, reasons for non-execution, associated requirements or risks, and conditions required for execution. |
| Unresolved defects             | Defect references, current status, severity, priority, supporting evidence, and responsible participants.                 |
| Pending confirmation testing   | Associated defect and test case references, expected correction, and applicable verification conditions.                  |
| Outstanding regression testing | Affected application areas, selected regression tests, and reasons for remaining execution.                               |
| Remaining product risks        | Risk references, current assessment, supporting evidence, outstanding mitigation activities, and responsible risk owners. |
| Unresolved impediments         | Description of the impediment, affected activities, actions already taken, and required follow-up.                        |
| Unmet exit criteria            | Applicable criterion, reason for non-achievement, associated consequences, and recorded decisions.                        |

The handover should make the current situation, supporting evidence, subsequent responsibilities, and agreed next actions clear. Its purpose is to maintain continuity between completed testing activities and the work that remains to be performed, rather than establish that the transferred matters have been resolved. Transferring an unresolved defect does not establish that it has been corrected, while transferring responsibility for a remaining risk does not establish that the risk has been accepted.

Beyond transferring outstanding matters, test completion also involves preserving useful **testware** and other testing work products that may support subsequent testing, development, and maintenance activities. Test cases, automated tests, test data definitions, environment configurations, execution records, coverage results, defect reports, and traceability relationships may provide valuable information beyond the completion point at which they were originally produced or used. The following table illustrates how preserved testing work products may contribute to future activities.

| Preserved work product          | Possible subsequent use                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| Test conditions and test cases  | Regression testing, test design maintenance, and evaluation of changed requirements. |
| Automated test scripts          | Repeated execution during subsequent development and maintenance activities.         |
| Test data definitions           | Preparation of consistent and representative testing data.                           |
| Test environment configurations | Recreation or maintenance of required testing environments.                          |
| Test execution records          | Investigation of historical results and comparison between application versions.     |
| Defect reports                  | Investigation of recurring problems and verification of outstanding corrections.     |
| Traceability records            | Change impact analysis and identification of relevant testing evidence.              |
| Test plans and reports          | Evaluation of previous estimates, testing decisions, and achieved outcomes.          |

Preserved work products should remain identifiable, accessible to authorized participants, and associated with the relevant application versions where applicable. Their retention should also consider applicable security, confidentiality, and data retention requirements. Not every temporary testing artifact needs to be retained, and the selection of preserved material should reflect its anticipated value and applicable requirements. Similar considerations apply to the testing environments, tools, accounts, and other resources used during testing, which may be released, decommissioned, or transferred when they are no longer required for the completed activities. Resources needed for outstanding verification, regression testing, maintenance, or subsequent development may remain available under appropriate ownership and access arrangements.

In addition to preserving work products and arranging subsequent responsibilities, test completion provides an opportunity to evaluate the effectiveness of the testing activities that have been performed. Through retrospective activities or other forms of review, teams can identify practices that contributed to successful testing outcomes, difficulties that affected testing, and improvements that may benefit subsequent work. Such evaluations allow experience gained during the completed testing activities to inform future decisions rather than remain limited to the circumstances in which it was obtained. The following table illustrates how difficulties encountered during testing may be translated into opportunities for improvement.

| Observed difficulty                                             | Possible improvement                                                                    |
| --------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| Test environment availability delayed execution.                | Introduce earlier environment readiness checks and dependency coordination.             |
| Requirements required repeated clarification.                   | Increase collaboration and review activities before test design begins.                 |
| Test preparation required more effort than estimated.           | Review estimation assumptions and use actual effort information in subsequent planning. |
| Repetitive regression testing consumed significant effort.      | Evaluate suitable opportunities for test automation.                                    |
| Missing traceability relationships complicated impact analysis. | Improve the establishment and maintenance of traceability records.                      |
| Important impediments were communicated too late.               | Refine reporting arrangements and escalation criteria.                                  |

To ensure that the findings from these reviews contribute to subsequent testing activities, improvement actions should be sufficiently specific to support their implementation. Where appropriate, the team records the intended improvement, responsible participants, and expected follow-up. The resulting information can inform subsequent test strategies, risk assessments, test plans, and testing practices, allowing experience from completed testing activities to contribute to the continuous improvement of test management.

The information consolidated throughout test completion provides a foundation for preparing a **test completion report**, which summarizes the testing outcomes at a defined completion point. Unlike a test progress report, which communicates the current testing position while activities remain in progress, a test completion report consolidates the final position for the applicable testing scope. It provides stakeholders with information about achieved results, outstanding limitations, and the extent to which established testing objectives and exit criteria have been satisfied **(ISTQB, 2024, Section 5.3.2)**. The following table illustrates common reporting areas and the corresponding information that may be included in a test completion report.

| Reporting area                | Information communicated                                                                                 |
| ----------------------------- | -------------------------------------------------------------------------------------------------------- |
| Completion context            | Applicable testing scope, application build or version, testing period, and completion point.            |
| Testing objectives            | Established testing objectives and the extent to which they have been achieved.                          |
| Testing activities            | Summary of performed testing activities and applicable test levels, types, or approaches.                |
| Deviations from the test plan | Significant differences between planned and actual activities, including their reasons and consequences. |
| Test results and metrics      | Consolidated testing results and relevant quantitative measurements.                                     |
| Test coverage                 | Achieved coverage and significant outstanding coverage gaps.                                             |
| Defect status                 | Significant resolved and unresolved defects, including relevant verification limitations.                |
| Exit criteria evaluation      | Final assessment of applicable exit criteria, including criteria that remain unmet.                      |
| Remaining risks               | Residual product risks, outstanding mitigation activities, and uncertainties.                            |
| Outstanding work              | Unfinished testing activities and agreed handover arrangements.                                          |
| Lessons learned               | Significant observations and recommended improvements for subsequent testing activities.                 |
| Completion decisions          | Recorded decisions concerning the conclusion of testing and any associated conditions or limitations.    |
| Supporting references         | References to relevant testware, execution evidence, defect reports, and other supporting work products. |

The content and level of detail of a test completion report depend on its purpose, intended audience, and applicable reporting requirements. The report should provide sufficient information to understand the achieved testing outcomes, the significance of remaining limitations, and the reasoning behind completion decisions without unnecessarily reproducing the detailed records maintained throughout testing. References to supporting work products allow stakeholders to examine more detailed evidence where necessary. The following example illustrates how test completion activities and their resulting information may be organized when some planned testing activities remain incomplete.

!!! example "Concluding system testing for an online shop"

    At the planned completion point for the online shop testing activities, the external payment provider's test environment remains unavailable. Although independent discount, checkout, and simulated payment recovery testing activities have been performed, some planned external payment integration testing remains incomplete. To establish the final testing position for the current testing scope, the team evaluates the available evidence against the established exit criteria and records the outstanding limitations. The following table presents an extract of this evaluation, focusing on the exit criteria affected by the unresolved environment availability issue.

    | Exit criterion | Completion status | Explanation                                                                                 |
    | -------------- | ----------------- | ------------------------------------------------------------------------------------------- |
    | XC-01          | Not met           | Some designated High priority test cases remain unexecuted.                                 |
    | XC-03          | Not met           | Required external payment integration testing has not been completed successfully.          |
    | XC-04          | Not met           | Required execution coverage has not been achieved for all designated critical requirements. |

    Although this extract does not represent the complete completion assessment, it identifies significant limitations that need to be considered when determining whether the current testing activities can be concluded. If the authorized stakeholders decide to conclude these activities despite the unmet exit criteria, the team records the decision and establishes appropriate arrangements for addressing the outstanding work, preserving relevant testing evidence, and communicating the remaining limitations. The resulting completion activities are illustrated in the following table.

    | Completion activity     | Resulting action                                                                                                                   |
    | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
    | Outstanding testing     | Identify the unexecuted external payment integration tests and their execution prerequisites.                                      |
    | Product risk evaluation | Reassess R-01 using the available payment recovery and integration evidence.                                                       |
    | Project impediment      | Record the unresolved environment availability issue associated with R-04.                                                         |
    | Handover                | Assign responsibility for coordinating environment restoration and completing outstanding integration testing.                     |
    | Testware preservation   | Retain payment test cases, simulated recovery results, environment configuration information, and traceability records.            |
    | Process improvement     | Introduce earlier verification of external environment availability during subsequent test planning.                               |
    | Completion reporting    | Document unmet exit criteria, remaining testing limitations, outstanding responsibilities, and the authorized completion decision. |

    Through these completion activities, the team establishes a documented account of the achieved testing outcomes and arrangements for addressing matters that remain outstanding. Concluding the current testing activities does not establish that the outstanding payment integration tests are no longer required or that the associated product risks have been sufficiently addressed. These matters remain visible through the completion report and supporting records until the appropriate subsequent actions or decisions have been taken.

As illustrated in the preceding example, a test completion report provides evidence to support decisions concerning further testing, subsequent development activities, and the acceptance of remaining risks. However, preparing the report or concluding testing activities does not independently authorize the release of the application. Such decisions remain the responsibility of stakeholders with the appropriate authority and should consider testing evidence alongside other relevant information. The completion report therefore supports informed decision-making by establishing what has been achieved, what remains outstanding, and which limitations need to be considered when determining subsequent actions.

Effective test management connects the establishment of a test strategy, the assessment of risks, the planning of testing activities, the management of defects, and the continuous evaluation of testing outcomes. Together, these activities provide a structured foundation for organizing testing, adapting to changing circumstances, and supporting informed decisions throughout the software development lifecycle. Having examined these activities and their associated work products individually, the following [Test Management Summary](../summary.md) brings these concepts together through consolidated examples of how they contribute to the management of software testing.
