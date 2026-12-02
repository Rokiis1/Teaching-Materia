# Test Monitoring, Control, and Completion

## Table of Contents: Test Monitoring, Control, and Completion

- [Test Monitoring and Control](#test-monitoring-and-control)
- [Traceability in Software Testing](#traceability-in-software-testing)
- [Test Coverage](#test-coverage)
- [Test Progress Reporting and Escalation](#test-progress-reporting-and-escalation)
- [Test Completion and Completion Reporting](#test-completion-and-completion-reporting)

Establishing a test strategy, assessing risks, and preparing a test plan provide a foundation for organizing testing activities. However, actual testing progress may differ from initial expectations as new information becomes available, defects are identified, and project circumstances change. **Test monitoring and control** enable teams to evaluate actual progress against the established testing objectives and plans, identify significant deviations, and determine whether adjustments are required. As testing activities approach an agreed completion point, the accumulated evidence provides a basis for evaluating achieved results, outstanding work, and remaining product risks. **Test completion** ensures that these outcomes are documented and communicated and that testing activities are concluded in an organized manner. We begin by examining the relationship between test monitoring and test control.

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

To support the evaluation of these monitoring areas, teams may establish **test metrics**, which are quantitative measures used to evaluate testing activities and their outcomes in relation to established objectives and expectations **(ISTQB, 2024, Section 5.3.1)**. The selection and extent of measurements depend on the context in which testing is performed, including the nature and complexity of the application or system, associated product and project risks, development approach, organizational practices, stakeholder information needs, and applicable contractual or regulatory requirements. For example, testing a small, low-risk application may require only a limited set of metrics concerning execution progress, outstanding defects, and important testing objectives. In contrast, testing a safety-critical or regulated system may require more extensive measurements, detailed traceability, historical records, and supporting evidence to demonstrate compliance with established requirements or support audits. Consequently, teams should select metrics according to their practical purpose and applicable obligations rather than collect every available measurement simply because it can be obtained.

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

When evaluating testing progress against the expectations established during [Test Managment: Test Planning](../test_planning/test_planning.md), teams may use metrics that describe the proportion of completed activities or quantify deviations from planned values. During test preparation, for example, separate measurements may be used to distinguish between designed, reviewed, and ready test cases. Similar measurement principles can be applied to execution progress, resource utilization, schedule performance, milestone achievement, and testing costs, as illustrated in the following table.

| Metric                                           | Calculation                                                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| Test design progress (%)                         | Designed test cases / Planned test cases × 100                                                         |
| Test case review progress (%)                    | Reviewed test cases / Test cases requiring review × 100                                                |
| Test preparation progress (%)                    | Ready test cases / Planned test cases × 100                                                            |
| Execution progress deviation (percentage points) | Actual execution progress (%) − Planned execution progress (%)                                         |
| Effort variance                                  | Actual effort − Planned effort for the corresponding work or period                                    |
| Effort variance (%)                              | (Actual effort − Planned effort) / Planned effort × 100                                                |
| Schedule deviation                               | Actual or forecast completion date − Planned completion date                                           |
| Milestone achievement (%)                        | Achieved milestones due by the measurement point / Total milestones due by the measurement point × 100 |
| Cost variance                                    | Actual cost − Planned cost for the corresponding work or period                                        |

The measured values and their corresponding reference values should represent comparable activities, scopes, and measurement periods. Changes in measurement scope or counting criteria may affect the resulting values without representing an actual change in testing progress. For example, adding test cases to the planned test set may reduce the preparation progress percentage even though no previously completed work has been lost. Furthermore, percentage-based calculations require a denominator greater than zero. Where no applicable items exist or the required measurement information is unavailable, the result should be recorded as not applicable or unavailable, respectively, rather than reported as zero. The following example illustrates how complementary metrics may be used to evaluate test preparation progress and identify deviations from planned expectations.

!!! example "Evaluating test preparation progress"

    During preparation for system testing of the online shop release, assume that the team plans to prepare 100 test cases, all of which require review before they can be considered ready for execution. At a selected monitoring point, 90 test cases have been designed, 80 have been reviewed, and 70 satisfy the established readiness criteria, which include completed test case reviews and preparation of the required test data and execution instructions.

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

    Test preparation is therefore 10 percentage points behind the planned target. To determine the significance of this deviation, the team examines which test cases remain unprepared, why their preparation is incomplete, and whether their current state threatens upcoming testing activities. If the outstanding preparation primarily concerns high-priority payment recovery tests, the team may prioritize their review and test data preparation or reallocate available resources.

depends on the affected testing objectives, associated risks, dependencies, and potential consequences. Conversely, satisfying an individual progress target does not necessarily establish that testing is progressing satisfactorily. For example, the number of executed test cases may correspond to the planned execution target while important payment recovery tests remain blocked, leaving a significant gap in the evaluation of a high-risk application capability. Monitoring should also extend beyond the current testing position to assess anticipated progress by considering outstanding activities, remaining effort, resource availability, and dependencies. Test preparation may currently be progressing according to schedule, while an anticipated delay in the availability of an external test environment indicates that subsequent integration testing activities may not be completed as planned. Identifying such circumstances in advance allows teams to consider preventive actions before actual deviations occur.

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

    Following the implementation of these control actions, the team continues monitoring environment availability and progress on independent testing activities. If the environment becomes available, the team reassesses whether the postponed activities can be completed within the remaining schedule. Otherwise, further control actions or stakeholder decisions may be required concerning the outstanding testing activities, delivery arrangements, and associated product risks. Progress on independent testing activities does not compensate for the outstanding payment integration evidence, so this limitation should remain visible when evaluating the achievement of testing objectives and applicable exit criteria.

The monitoring areas, metric definitions, findings, and control actions illustrated throughout this section describe information and activities supporting test management rather than prescribing specific documentation structures. Monitoring information and metrics may be obtained from existing test plans, testware, execution records, defect registers, risk registers, automated testing tools, coverage tools, and resource tracking systems. Some measurements may be collected automatically, while others require manual evaluation or consolidation of information from several sources. Metric definitions and results may be maintained within test plans, dashboards, or reporting arrangements, while significant findings, agreed control actions, assigned responsibilities, and subsequent outcomes may be maintained through action logs, updated test plans, or test progress reports. Where additional coordination, historical records, or audit evidence is required, teams may maintain dedicated measurement records or a **monitoring and control log**. The extent and formality of this documentation should reflect the testing context and applicable obligations without unnecessarily duplicating information already maintained in other work products.

Although monitoring information and test metrics provide visibility into testing progress and achieved results, evaluating their significance also requires an understanding of which requirements, product risks, and other parts of the test basis have been addressed. The following section examines **traceability in software testing** and how relationships between relevant work products, testing activities, and supporting evidence contribute to the evaluation of testing coverage and results.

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

**Traceability** in software testing refers to the ability to establish and follow relationships between the test basis, testware, test execution results, and reported defects. Maintaining these relationships supports the evaluation of test coverage, change impact analysis, defect investigation, and the assessment of testing outcomes. One common application is **requirements traceability**, which connects requirements with the testing work products and evidence associated with their evaluation. These relationships can be followed in two directions, as illustrated in the following diagram.

![Forward and backward requirements traceability diagram](./assets/images/requirements_traceability.png)

**Forward traceability** allows a team to start with a requirement and identify the associated test conditions, test cases, execution results, and reported defects where applicable. It supports the identification of requirements that have not yet been addressed by test design or execution. In contrast, **backward traceability** allows a team to start with a test case, execution result, or defect report and identify the requirement or other part of the test basis to which it relates, helping establish the purpose of testing activities and the significance of observed results.

Although requirements commonly provide a basis for deriving tests, traceability is not limited to requirements. As established during [Test Management: Risk Management](../risk_management/risk_management.md) and [Test Management: Test Planning](../test_planning/test_planning.md), testing activities may also address identified product risks, testing objectives, application designs, and other relevant parts of the test basis. Consequently, a test without a direct requirement reference may still serve a valid purpose that can be established through other relationships. The following table illustrates common traceability relationships maintained throughout the testing process.

| Traceability relationship                  | Purpose                                                                                      |
| ------------------------------------------ | ---------------------------------------------------------------------------------------------|
| Requirement to test condition or test case | Identifies how specified behavior is addressed by testing.                                   |
| Product risk to test condition or test case| Identifies testing activities intended to evaluate an identified risk.                       |
| Testing objective to test activities       | Identifies activities contributing to the achievement of an established testing objective.   |
| Test condition to test case                | Identifies how an aspect selected for testing is evaluated through specific tests.           |
| Test case to execution record              | Identifies the results and evidence obtained through test execution.                         |
| Execution record to defect report          | Associates an observed problem with the execution evidence through which it was identified.  |
| Defect report to verification results      | Identifies the evidence obtained when evaluating an implemented correction.                  |

Teams may maintain these relationships through links within test management and defect management systems or through a structured work product commonly referred to as a **traceability matrix**. A **requirements traceability matrix (RTM)** specifically focuses on relationships between requirements and their associated testing work products. Its structure depends on the work products maintained by the team and does not require a fixed sequence of relationships or a one-to-one relationship between individual items. For example, test scenario identifiers may be included when separately identified scenarios form part of the test design, but they are not required when test cases are derived directly from requirements or test conditions. Similarly, one requirement may be addressed by several test cases, one test case may address several requirements or product risks, and a single test case may be associated with multiple execution records.

The extent and formality of traceability depend on the testing context, including the complexity and criticality of the application or system, associated risks, organizational practices, and applicable contractual or regulatory requirements. For a small, low-risk application, maintaining direct links between requirements, test cases, and defect records may provide sufficient visibility. In contrast, a safety-critical or regulated system may require more comprehensive bidirectional traceability, version-controlled relationships, and historical testing evidence to demonstrate compliance or support audits. A separate traceability matrix is therefore not necessarily required when the relevant relationships can be maintained and retrieved through existing tools. The following example illustrates how traceability may be maintained across several testing work products.

!!! example "Tracing a discount requirement to test evidence"

    As established in the preceding chapters, the online shop team maintains requirement REQ-DISC-01, which specifies the applicable discount calculation behavior. The associated product risk R-02 concerns incorrect discount calculations, while test case TC-DISC-01 evaluates the application of an eligible discount. As the test case is executed and the identified defect progresses through its life cycle, additional execution records become associated with these work products. The following extract from the traceability matrix illustrates the resulting relationships.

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

These coverage areas are not mutually exclusive, since a single test may contribute to several coverage measures. For example, a test addressing a payment recovery requirement may also contribute to product risk coverage, functional coverage, and code coverage. The selection and required extent of coverage measurements depend on the testing objectives, application or system characteristics, test levels, associated risks, and applicable contractual or regulatory requirements. A small, low-risk application may require only selected requirements and functional coverage measurements, while a safety-critical or regulated system may require more extensive requirements, risk, and structural coverage measurements supported by detailed evidence. Each selected measure should therefore serve an established purpose rather than be calculated simply because the required information is available.

**Requirements coverage** may be evaluated at different stages of the testing process. During test preparation, a team may measure the proportion of requirements addressed by designed test cases, while during test execution it may measure the proportion for which relevant specified behavior has been exercised. These measures may be distinguished as requirements coverage by design and requirements coverage by execution, respectively. A requirement may therefore satisfy a design coverage criterion before execution begins or an execution coverage criterion even when an associated test fails.

**Product risk coverage** may similarly distinguish between risks addressed by test design and those evaluated through test execution. For example, a product risk associated with duplicate payment charges may be addressed through tests evaluating payment recovery, repeated payment requests, and payment and order status consistency. However, determining whether the risk has been sufficiently mitigated requires evaluating the resulting evidence and remaining uncertainties, as discussed in [Test Management: Risk Management](../risk_management/risk_management.md).

**Functional coverage** may be evaluated using identified functional test conditions, selected test scenarios, or more specific coverage items derived through [Test Case Design: Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/), such as equivalence partitions, boundary value coverage items, feasible decision rules, state transitions, or use case scenarios. The following diagram illustrates how these different coverage items may provide complementary measurements of specified functional behavior.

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

**Code coverage** provides information about the structural elements exercised during test execution. Common measures include statement coverage and branch coverage, which we will discuss in [Test Case Design: White-Box Testing Techniques](../../test_case_design/white_box_testing_techniques/). Although these measures are commonly associated with white-box testing techniques, coverage tools may collect structural coverage information during the execution of tests designed using both black-box and white-box techniques.

Despite the differences between these coverage areas, calculating coverage percentages follows a common principle. Each applicable coverage item is counted once within the corresponding measure, regardless of how many tests address it. When the total number of applicable items is greater than zero, the following general formula can be used.

$$
\text{Coverage (\%)} =
\frac{\text{Number of items meeting the coverage criterion}}
{\text{Total number of applicable items in scope}}
\times 100
$$

The coverage formulas associated with individual test design techniques apply this principle to their respective coverage items. For example, equivalence partition coverage uses exercised equivalence partitions as the numerator and identified equivalence partitions as the denominator. Depending on the selected coverage items and counting criteria, coverage measurements may be derived from requirements specifications, risk registers, traceability matrices, test design records, test execution records, and automated coverage tools.

Detailed coverage information may be maintained within a **test coverage matrix**, which identifies individual coverage items, associated tests, and their coverage status. The resulting measurements, identified coverage gaps, and associated limitations may be consolidated within a **test coverage report**, which may include a **test coverage summary** presenting the selected measures, applicable scope, counting criteria, and achieved results. Specialized measurements may also be presented through dedicated reports, such as a **code coverage report** generated by automated coverage tools.

These work products represent possible documentation arrangements rather than mandatory documents with universally prescribed names or structures. For example, a traceability matrix may already contain sufficient information to determine the coverage status of individual requirements, eliminating the need for a separate test coverage matrix. Similarly, coverage measurements and identified gaps may be incorporated into test management dashboards, test progress reports, or test completion reports rather than maintained within a separate test coverage report. The following example illustrates how several coverage measures may be calculated and consolidated into a test coverage summary.

!!! example "Calculating and interpreting test coverage for an online shop"

    At a selected system testing milestone, assume that the online shop team has 20 requirements and eight checkout scenarios within the defined testing scope. For a discount eligibility condition, the team has also identified two equivalence partitions representing eligible and ineligible conditions. Using the available test design and execution records, the team determines that 15 distinct requirements have had relevant specified behavior exercised by at least one associated test. Under the established counting criterion, requirements coverage by execution is calculated as follows.

    $$
    \text{Requirements coverage by execution} =
    \frac{15}{20} \times 100 = 75\%
    $$

    Applying the same calculation principle to the other selected coverage items produces the following test coverage summary.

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

Coverage results should be evaluated against the objectives and criteria established during [Test Management: Test Planning](../test_planning/test_planning.md). When achieved coverage is below an established objective, the team identifies the uncovered items and considers their significance, associated product risks, and remaining testing objectives to determine whether additional test design or execution activities are required. Conversely, achieving 100% coverage establishes only that every applicable item within the defined scope has satisfied the selected coverage criterion. It does not independently establish that the application behaves correctly, that all relevant testing conditions have been identified, or that associated product risks have been sufficiently mitigated. Coverage measurements should therefore be interpreted alongside test execution results, outstanding defects, and remaining testing limitations.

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

The information included in a test progress report may be derived from the test plan, test execution records, defect registers, risk registers, traceability matrices, coverage measurements, and monitoring and control records. Rather than reproducing every available measurement or individual test result, the report should consolidate information relevant to its intended recipients, with references to supporting records where additional detail or evidence is required. The extent and formality of reporting depend on the testing context, organizational practices, stakeholder information needs, and applicable contractual or regulatory requirements.

As established during [Test Management: Test Planning](../test_planning/test_planning.md), reporting arrangements may define the intended recipients, responsible participants, communication channels, and reporting frequency. Depending on these arrangements, teams may use **continuous reporting** through a test status dashboard, **periodic reporting** through daily updates or weekly progress reports, **milestone-based reporting** at defined testing or project milestones, and **event-driven reporting** when significant developments occur. These approaches may be combined. For example, a dashboard may provide continuously updated execution and defect information, while a weekly progress report communicates significant developments and anticipated activities. However, when an issue requires immediate attention or intervention beyond the authority of the participants currently addressing it, routine reporting may need to be supplemented by escalation.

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

Escalation does not itself resolve the reported issue but provides a means of obtaining the required intervention or decision. Agreed actions should therefore have assigned responsibilities and be followed through subsequent monitoring to determine their effectiveness. Significant escalations, unresolved impediments, required decisions, and associated control actions may be documented directly within the test progress report or maintained through supporting work products such as an **escalation log**, **issue log**, or **action log** when ongoing coordination and tracking are required. These records may be maintained within existing test management or project management systems without requiring separate documents. Regardless of the documentation approach, issues requiring immediate intervention should be communicated without waiting for the next scheduled report, while their subsequent status and outcomes should be incorporated into ongoing reporting. The following example illustrates how this approach may be applied to communicate the current testing position and required stakeholder intervention for the online shop.

!!! example "Preparing a test progress report for an online shop"

    At the end of Day 2 of the planned system testing period, the online shop team evaluates the progress of testing activities against the test plan. Although independent testing activities can continue, the external payment provider's test environment remains unavailable, threatening the integration testing scheduled for Days 3 and 4. The test manager communicates the issue to the responsible stakeholders without waiting for the next scheduled report and incorporates the escalation and associated control actions into the following test progress report.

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

    Consolidated execution counts, pass and failure rates,
    and other applicable measurements must be obtained from
    the execution records for the current reporting period.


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
    - Traceability Matrix
    - Test Coverage Records
    - Monitoring and Control Records
    ```

    By consolidating this information within the test progress report, the team provides stakeholders with an overview of the current testing position, the consequences of the identified impediment, and the intervention required to support subsequent testing activities. The escalation reference allows further developments to be tracked without requiring the report to reproduce every communication or action associated with the issue.

When testing reaches a defined completion point, the information accumulated through monitoring, reporting, and associated control activities provides a basis for evaluating achieved outcomes, outstanding work, and remaining risks. While test progress reporting supports the coordination of ongoing testing, completion reporting communicates the outcomes of a defined testing scope and establishes the arrangements required to conclude those activities. The following section examines these activities and their associated deliverables.

## Test Completion and Completion Reporting

**Test completion** encompasses the activities performed to conclude testing at a defined completion point, such as the end of a test level, iteration, release, or project, or when testing activities are discontinued. These activities involve evaluating achieved outcomes, organizing testing evidence and outstanding work, preserving useful testware, managing the disposition of testing resources, and identifying opportunities for improvement. Their extent and organization depend on the testing context, applicable development lifecycle, and needs of subsequent work rather than following a universally prescribed sequence.

An important part of test completion is evaluating achieved outcomes against the expectations established during planning. As discussed in [Test Management: Test Planning](../test_planning/test_planning.md), **exit criteria** define the conditions used to evaluate whether particular testing activities can be concluded. Their evaluation involves examining available execution results, achieved coverage, defect status, and remaining risks. Reaching a planned completion point does not necessarily mean that all exit criteria have been satisfied, since testing may conclude with outstanding defects, unexecuted tests, or remaining product risks when the associated consequences have been evaluated and the decision has been made by participants with the appropriate responsibility and authority.

When testing concludes with outstanding work, an organized **handover** establishes the activities requiring further attention, the prerequisites for continuing them, and the participants responsible for their completion. Supporting subsequent work also requires preserving relevant testware and associated evidence while determining which testing environments, tools, accounts, and other resources should be retained, released, decommissioned, or transferred. These arrangements should ensure that the information and resources required for outstanding verification, regression testing, maintenance, and subsequent development remain accessible where appropriate. However, transferring an unresolved defect does not establish that it has been corrected, just as transferring responsibility for a remaining risk does not establish that the risk has been accepted.

Beyond concluding the current testing activities, test completion provides an opportunity to evaluate the effectiveness of the practices employed. Through retrospective activities or other forms of review, teams may identify successful practices, encountered difficulties, and opportunities for improvement. For example, delayed environment availability may indicate a need for earlier readiness checks, repeated requirement clarification may reveal opportunities to improve collaboration and review activities, and underestimated preparation effort may indicate a need to revise estimation assumptions. Similarly, repetitive regression testing may reveal opportunities for automation, while delayed communication of significant impediments may indicate a need to refine escalation arrangements. The resulting **lessons learned** should inform subsequent test strategies, risk assessments, test plans, and testing practices, with agreed improvements assigned to responsible participants and followed through to implementation.

As discussed in [Fundamentals of Testing: Testware and Deliverables](../../fundamentals_of_testing/level_1/level_1.md#testware-and-deliverables), testing work products may serve as deliverables when their provision or communication to stakeholders has been agreed. During test completion, the team consolidates the relevant work products, prepares the required reporting and handover documentation, and makes the agreed deliverables available to their intended recipients. The following table illustrates work products that may result from these activities and the information they contain.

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

The agreed deliverables may be organized within a **test delivery package**, bringing together the applicable reports, preserved testware, supporting evidence, and references to information maintained within established systems. A testware archive may form part of this package, providing access to test conditions, test cases, automated test scripts, test data definitions, environment configurations, execution records, defect reports, and traceability records required for subsequent work. Where necessary, a testware inventory identifies the applicable versions, storage locations, and access arrangements. The delivery package does not necessarily represent a physical folder or require additional copies of existing work products, since its contents may be made available through version-controlled repositories, test management systems, or other established information systems. The selection of delivered and preserved material should reflect stakeholder needs, anticipated subsequent use, and applicable security, confidentiality, contractual, regulatory, and data retention requirements.

The principal reporting deliverable at test completion is the **test completion report**, also commonly referred to as a **test summary report**. Unlike a test progress report, which communicates the current testing position while activities remain in progress, a test completion report provides stakeholders with a consolidated account of testing outcomes at a defined completion point, including the extent to which testing objectives and exit criteria have been satisfied, significant deviations from the test plan, achieved results and coverage, outstanding defects, remaining risks, and lessons learned **(ISTQB, 2024, Section 5.3.2)**. Where applicable, it also documents outstanding work, handover arrangements, testware preservation, resource disposition, and decisions concerning the conclusion of testing.

The report draws upon information maintained throughout the testing process, including the test plan, test execution records, defect register, risk register, traceability matrix, coverage measurements, test progress reports, and monitoring and control records. Rather than reproducing the detailed contents of these work products, it consolidates their significant findings and provides references to the supporting evidence. Depending on the testing context, the outcomes of completion activities may be incorporated directly into the report or maintained through separate supporting work products when independent approval, ongoing coordination, detailed historical records, or evidence for contractual or regulatory purposes is required. In other contexts, a consolidated test completion report accompanied by relevant testware and supporting evidence may constitute a sufficient final testing delivery package. The following example demonstrates this approach by bringing together the testing outcomes, remaining limitations, and proposed arrangements for subsequent work within the online shop's test completion report.

!!! example "Preparing a test completion report for an online shop"

    At the planned completion point for the online shop system testing activities, the external payment provider's test environment remains unavailable. The team evaluates the available testing evidence, identifies outstanding work, establishes proposed arrangements for subsequent testing, and reviews the effectiveness of the testing practices employed. The resulting information is consolidated within the following draft test completion report for stakeholder review.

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
    the report is finalized.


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
    - Traceability Matrix
    - Test Coverage Records
    - Monitoring and Control Records
    - Test Progress Reports
    - Escalation Record ESC-01
    ```

    The report provides stakeholders with a consolidated account of the testing outcomes, remaining limitations, and proposed arrangements for subsequent work. Detailed testing evidence remains accessible through the referenced work products without requiring its reproduction within the report.

Although a test completion report supports decisions concerning further testing, subsequent development activities, and the acceptance of remaining risks, preparing the report or concluding testing activities does not independently authorize the release of the application. Release decisions remain the responsibility of stakeholders with the appropriate authority and should consider testing evidence alongside other relevant information.

Effective test management connects the establishment of a test strategy, the assessment of risks, the planning of testing activities, the management of defects, and the continuous evaluation of testing outcomes. Having examined these activities and their associated work products individually, the following [Test Management Summary](../summary.md) consolidates the concepts and relationships that contribute to the management of software testing throughout the software development lifecycle.