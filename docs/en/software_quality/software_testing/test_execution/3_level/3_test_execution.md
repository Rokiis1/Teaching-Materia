# Level 3

## Table of Contents: Test Execution

- [Performing Test Execution](#performing-test-execution)
- [Recording Test Execution Results](#recording-test-execution-results)
- [Investigating Unexpected Results](#investigating-unexpected-results)
- [Re-executing Tests and Preserving Execution History](#re-executing-tests-and-preserving-execution-history)
- [Test Execution Metrics](#test-execution-metrics)

**Test Execution Level 3** examines the practical activities involved in performing tests, recording their outcomes, investigating unexpected results, and preserving execution history when tests are performed again. A connected checkout example demonstrates how observations become evidence and inform subsequent testing activities, while the chapter concludes by exploring how accumulated execution records provide the basis for deriving and interpreting test execution metrics.

## Performing Test Execution

Test execution begins by identifying the test case or objective, confirming that the instructions and expected results apply to the selected software build and configuration, and establishing the required starting state, test data, environment, and dependencies. If a prerequisite is unavailable, the tester determines whether the intended evaluation can proceed under the available conditions or whether execution needs to be postponed. Once the necessary conditions have been established, the test actions are performed and the resulting observations are evaluated at the relevant **verification points**.

During manual execution, the tester controls the actions and evaluates the resulting observations, using supporting tools where appropriate. Automated execution requires the appropriate configuration, test data, and execution arrangements, followed by a review of the reported checks and errors. The successful completion of an automated execution process does not necessarily establish that the evaluated behavior satisfied its expectations, since the process may finish normally while reporting failed assertions.

If execution is interrupted or a check fails, the decision to continue depends on whether further actions can provide useful evidence. Independent checks may continue when the test objective and agreed execution rules permit, while dependent checks that cannot be performed are identified as unperformed rather than independently failed. Relevant interruptions, deviations from the planned execution conditions, and unavailable prerequisites should be documented when they affect the interpretation of the results

!!! example "Executing the checkout discount test"

    A tester executes **TC-DISC-01**, the checkout discount calculation test case, against **Build A**. The prepared basket contains €100.00 of eligible items, a valid 10% discount, and no other charges. At the calculation verification point, the expected total is €90.00, but the application returns €95.00.

    The tester saves the calculation response as supporting evidence and records the relevant execution conditions so that the observed discrepancy can be evaluated and investigated.

The observations obtained during execution provide the basis for determining the test outcome. Recording these observations together with their supporting evidence and execution conditions enables the results to be interpreted, investigated, and associated with subsequent testing activities.

## Recording Test Execution Results

The information obtained during test execution is maintained within the **Test Execution Report**, which provides a structured record of performed or attempted tests and their outcomes. Each recorded execution should be distinguishable from other executions of the same test case or objective. An **Execution ID** identifies the particular execution, while the **Test Case ID** identifies the documented test case to which it relates. When no documented test case is used, the execution record may instead identify the evaluated test condition or objective.

If the project maintains documented test scenarios, the related **Scenario ID** may also be included or obtained through the referenced test case. Other traceability information, such as associated requirements and test conditions, does not need to be duplicated within each execution record when the relevant relationships can be established through existing testware. These relationships are explored in [Test Management on Traceability in Software Testing](../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#traceability-in-software-testing).

The information maintained for a particular execution depends on the testing objectives, reporting requirements, and established execution arrangements. The following table summarizes information commonly associated with individual execution records.

| Execution information | Purpose                                                                                      |
| --------------------- | -------------------------------------------------------------------------------------------- |
| Execution ID          | Identifies the particular execution attempt.                                                 |
| Test Case ID          | Identifies the documented test case associated with the execution.                           |
| Test case version     | Establishes which version of the test instructions and expected results was applicable.      |
| Execution date        | Establishes when the execution was performed or attempted.                                   |
| Tester or executor    | Identifies the tester, automated job, or other mechanism responsible for execution.          |
| Software build        | Identifies the software version evaluated during execution.                                  |
| Test environment      | Identifies the relevant environment and configuration.                                       |
| Actual result         | Describes the behavior or outcome observed during execution.                                 |
| Execution status      | Communicates the recorded outcome or state of the execution.                                 |
| Supporting evidence   | Provides information supporting the recorded observations and results.                       |
| Comments and findings | Documents relevant circumstances, interruptions, discrepancies, or investigation findings.   |
| Related defect records| Associates the execution with defect reports where applicable.                               |

Not all information needs to be recorded directly within the Test Execution Report. The applicable expected results may remain within the referenced test case, while information concerning the build, environment, configuration, and supporting evidence may be maintained through linked records. Regardless of how this information is organized, the relationships should enable the relevant execution conditions and observations to be established without exposing credentials, sensitive customer data, or other restricted information.

The recorded execution status should reflect the outcome of the intended evaluation according to the established reporting conventions. A failed execution records an unsuccessful comparison between expected and actual results but does not independently establish the presence or underlying cause of a software defect. When a missing prerequisite prevents the intended evaluation, the execution may instead be recorded as Blocked, together with the reason and any observations obtained before the interruption.

!!! example "Recording the checkout discount execution"

    The execution of **TC-DISC-01** against **Build A** is recorded as **RUN-001**. The linked execution information identifies the applicable test case version, checkout test environment, and saved calculation response. The execution date and tester identifier shown in the following extract are placeholders.

    | Execution ID | Test Case ID | Execution Date | Tester            | Actual Result            | Execution Status | Comments / Defects                           |
    |--------------|--------------|----------------|-------------------|--------------------------|------------------|----------------------------------------------|
    | RUN-001      | TC-DISC-01   | YYYY-MM-DD     | Tester identifier | €95.00 instead of €90.00 | Failed           | Saved calculation response linked to RUN-001 |

    The recorded Failed status establishes that the observed calculation did not satisfy the expected result, while the supporting evidence and execution information provide the basis for investigating the discrepancy.

Maintaining sufficient execution information is particularly important when unexpected results require further examination, since the recorded observations and relevant execution conditions provide the basis for determining the circumstances associated with a discrepancy. The following section examines how to **investigate unexpected results** and determine whether they originate from the application, testware, or conditions under which the test was performed.

## Investigating Unexpected Results

Investigation begins by examining the execution record and confirming that the expected result was appropriate, using the referenced test case and relevant requirement, specification, or business rule where necessary. An incorrect or unclear expectation requires clarification or correction without changing the original observation. If the expectation remains valid, the investigation examines other circumstances that may explain the discrepancy.

| Investigation area    | Evaluation focus                                                                            |
| ----------------------| ------------------------------------------------------------------------------------------- |
| Expected results      | Whether the expectation correctly reflects the applicable requirements and business rules.  |
| Test instructions     | Whether the intended actions and verification points were performed correctly.              |
| Test data             | Whether the data satisfied the conditions required for the intended evaluation.             |
| Starting state        | Whether the application and associated data were in the required initial state.             |
| Test environment      | Whether the environment and configuration were appropriate for the evaluation.              |
| Dependencies          | Whether supporting services and other required dependencies behaved as expected.            |
| Test automation       | Whether automated actions, assertions, and supporting mechanisms operated correctly.        |
| Application behavior  | Whether application responses, stored information, or logs provide evidence of a defect.    |

The investigation may involve examining additional observations, reviewing supporting evidence, or performing a separate reproduction execution. Repeating the test under the same relevant conditions can establish whether the discrepancy recurs, while varying selected conditions may help narrow the circumstances in which it occurs. An unsuccessful reproduction attempt does not invalidate the original observation or establish that the problem has been resolved.

!!! example "Investigating the checkout discount discrepancy"

    A review of **RUN-001**, the failed execution of **TC-DISC-01** on Build A, confirms that the 10% discount rule applied, the items were eligible, and no other calculation rules affected the total. The saved calculation response also confirms that the application returned €95.00.

    Re-executing TC-DISC-01 on Build A under the same relevant conditions produces €95.00 again. This reproduction is recorded as **RUN-002** with the status Failed and associated with the earlier execution.

    The repeated result establishes that the discrepancy is reproducible under the evaluated conditions, although it does not establish its underlying cause. The available information supports reporting the suspected calculation defect as **DEF-001**, with references to both execution records and their supporting evidence.

Investigation does not always establish that an unexpected result originates from a software defect. The findings may instead identify incorrect test instructions, unsuitable test data, an unavailable dependency, or a problem within the test automation. When a missing prerequisite prevents the intended evaluation, the investigation focuses on the unavailable condition rather than assigning a failed result to a check that was not performed.

The resulting findings should be associated with the relevant execution records, together with any required subsequent actions. When the investigation identifies a suspected defect, the corresponding information supports the activities discussed in [Test Management on Defect Management](../../test_managment/defect_management/defect_management.md). Other findings may require clarification of requirements, correction of testware, restoration of execution conditions, or additional investigation. When these activities require the test to be performed again, the resulting observations must be recorded without losing the information obtained during earlier executions. The following section examines how to **re-execute tests and preserve execution history**.

## Re-executing Tests and Preserving Execution History

Test re-execution involves performing a previously executed or attempted test again to satisfy a defined testing objective. Depending on the circumstances, this may involve reproducing an unexpected result, evaluating a correction, performing regression testing, or completing an evaluation after the required execution conditions have been restored. Before performing the test again, the tester establishes what has changed, confirms the applicability of the test instructions and expected results, and prepares the conditions required for the intended evaluation.

Each new execution is recorded separately, identifying the applicable test case or objective, software build, execution conditions, and resulting observations. Where relevant, the new execution is associated with earlier results, investigation findings, and defect records. A later successful execution therefore does not overwrite an earlier failed or blocked result, since those records describe observations obtained under their respective execution conditions.

!!! example "Re-executing the checkout discount test after a correction"

    After a correction becomes available in **Build B**, **TC-DISC-01** is re-executed using the same relevant checkout conditions. The application returns the expected €90.00, and the new execution is recorded as **RUN-003** with the status Passed. The saved calculation response is associated with the execution record and the related defect report, DEF-001.

    The Test Execution Report retains the earlier execution records alongside the newly recorded result, as illustrated in the following consolidated extract.

    **Test Execution Report Extract**

    | Execution ID | Test Case ID | Build   | Expected Result | Actual Result | Execution Status | Comments / Defects              |
    | ------------ | ------------ | ------- | --------------- | ------------- | ---------------- | ------------------------------- |
    | RUN-001      | TC-DISC-01   | Build A | €90.00          | €95.00        | Failed           | Initial discrepancy, DEF-001    |
    | RUN-002      | TC-DISC-01   | Build A | €90.00          | €95.00        | Failed           | Reproduction, DEF-001           |
    | RUN-003      | TC-DISC-01   | Build B | €90.00          | €90.00        | Passed           | Confirmation testing, DEF-001   |

    The successful execution of TC-DISC-01 on Build B provides evidence that the reported calculation discrepancy has been corrected under the evaluated conditions. The earlier failed executions remain available to demonstrate the original behavior and its reproducibility.

    This re-execution satisfies the established objective of [Dynamic testing: Confirmation testing](../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md#confirmation-testing) for the reported discrepancy. However, the successful result does not independently establish that other discount calculation conditions or related checkout functionality remain unaffected by the correction.

Preserving execution history enables teams to evaluate changes in observed behavior, establish relationships between testing and corrective activities, and determine which results remain applicable to the current testing scope. When evaluating the current status of a test case, the team needs to consider the relevant build, environment, test case version, and execution conditions rather than automatically selecting the most recently recorded result regardless of its applicability.

As execution records accumulate, they provide a basis for deriving quantitative measurements that describe the extent of performed testing, the distribution of execution outcomes, and the evaluations that remain incomplete. These measurements require a distinction between individual execution attempts and distinct test cases within the defined testing scope, which forms the basis of **test execution metrics**.

## Test Execution Metrics

**Test execution metrics** are quantitative measurements that describe the extent of performed testing and the distribution of execution results within a defined testing scope. They complement the evaluation of individual test outcomes by enabling teams to determine how much planned testing has been performed, identify unsuccessful results, and recognize execution impediments requiring further attention. These measurements are derived from information maintained within the Test Execution Report, the associated execution history, and the planned test set. Depending on the evaluation objectives, they may describe individual execution attempts or the current execution status of distinct test cases within a selected test set, build, environment, or reporting period.

| Test execution metric        | Measurement focus                                                                            |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| Planned test case count      | Number of test cases included in the defined execution scope.                                |
| Executed test case count     | Number of distinct test cases satisfying the established execution counting criteria.        |
| Test execution attempt count | Number of recorded execution attempts, including repeated executions of the same test case.  |
| Passed test case count       | Number of test cases with a current Passed status.                                           |
| Failed test case count       | Number of test cases with a current Failed status.                                           |
| Blocked test case count      | Number of test cases with a current Blocked status.                                          |
| Unexecuted test case count   | Number of test cases with a current Not Run status.                                          |
| Execution progress           | Proportion of planned test cases satisfying the established execution counting criteria.     |
| Pass rate                    | Proportion of executed test cases with a Passed status.                                      |
| Failure rate                 | Proportion of executed test cases with a Failed status.                                      |
| Blocked test rate            | Proportion of planned test cases with a Blocked status.                                      |
| Unexecuted test percentage   | Proportion of planned test cases with a Not Run status.                                      |

Deriving meaningful execution metrics requires distinguishing between the number of executed test cases and the number of execution attempts. A single test case may be performed several times during initial testing, defect reproduction, confirmation testing, and regression testing. Counting every execution attempt as a separate completed test case may therefore overstate the extent of planned testing that has been performed.

!!! example "Distinguishing test cases from execution attempts"

    Continuing the checkout discount example, the execution history of `TC-DISC-01` contains three separate execution records associated with two software builds.

    **Test Execution Report Extract**

    | Execution ID | Test Case ID | Build   | Actual result | Execution status |
    | ------------ | ------------ | ------- | ------------- | ---------------- |
    | RUN-001      | TC-DISC-01   | Build A | €95.00        | Failed           |
    | RUN-002      | TC-DISC-01   | Build A | €95.00        | Failed           |
    | RUN-003      | TC-DISC-01   | Build B | €90.00        | Passed           |

    Although three execution attempts have been recorded, they represent repeated executions of a single test case. The distinction between these measurements is reflected in the following summary.

    | Measurement                                     | Result |
    | ----------------------------------------------- | ------ |
    | Recorded execution attempts across both builds  | 3      |
    | Failed execution attempts across both builds    | 2      |
    | Passed execution attempts across both builds    | 1      |
    | Distinct executed test cases across both builds | 1      |
    | Test cases with a Passed status on Build B      | 1      |

    When evaluating the current status of `TC-DISC-01` on Build B, the team uses the applicable result recorded in `RUN-003`. The earlier failed executions remain part of the execution history and contribute to the evaluation of defect reproduction and confirmation testing without increasing the number of distinct executed test cases.

In addition to establishing consistent counting criteria, execution metrics expressed as percentages require a clearly defined denominator. For example, a pass rate calculated using executed test cases describes the results of performed testing, whereas a pass percentage calculated using all planned test cases describes the proportion of the entire planned test set for which a successful outcome has been established. The selection of a denominator therefore depends on the information the measurement is intended to communicate.

For the following calculations, test cases with a current Passed or Failed status count as executed, while test cases with a Blocked, Not Run, or In Progress status are recorded separately. Other counting conventions may be used depending on the established workflow, provided that their definitions and interpretation remain consistent.

| Metric                     | Calculation                                    |
| -------------------------- | ---------------------------------------------- |
| Execution progress (%)     | Executed test cases / Planned test cases × 100 |
| Pass rate (%)              | Passed test cases / Executed test cases × 100  |
| Failure rate (%)           | Failed test cases / Executed test cases × 100  |
| Blocked test rate (%)      | Blocked test cases / Planned test cases × 100  |
| Unexecuted test percentage | Not Run test cases / Planned test cases × 100  |

Under these counting criteria, the pass and failure rates together account for all executed test cases, while execution progress, the blocked test rate, and the unexecuted test percentage describe the distribution of the planned test set when no tests are currently in progress. If a calculation has a denominator of zero, the corresponding percentage is not applicable rather than automatically equal to zero.

!!! example "Calculating test execution metrics"

    At a selected system testing milestone, an online shop team has 100 planned test cases. To evaluate the extent and results of test execution consistently, the current status of each planned test case is counted once within the selected execution scope, regardless of how many execution attempts have been performed.

    **Distribution of Test Case Statuses**

    | Test case status | Number of test cases |
    | ---------------- | -------------------- |
    | Passed           | 65                   |
    | Failed           | 5                    |
    | Blocked          | 10                   |
    | Not Run          | 20                   |
    | **Total**        | **100**              |

    Based on the established counting criteria, the 65 passed and 5 failed test cases represent 70 executed test cases. Comparing this number with the planned test case count establishes the current execution progress.

    $$
    \text{Execution Progress} =
    \frac{70}{100} \times 100\% = 70\%
    $$

    While execution progress describes the extent of performed testing, the pass and failure rates characterize its outcomes by establishing the proportions of executed test cases that have passed and failed.

    $$
    \text{Pass Rate} =
    \frac{65}{70} \times 100\% \approx 92.9\%
    $$

    $$
    \text{Failure Rate} =
    \frac{5}{70} \times 100\% \approx 7.1\%
    $$

    The remaining 30 test cases consist of 10 blocked test cases and 20 test cases that have not yet been run. Since neither group contributes to the executed test case count under the established counting criteria, their proportions are calculated relative to the entire planned test set.

    $$
    \text{Blocked Test Rate} =
    \frac{10}{100} \times 100\% = 10\%
    $$

    $$
    \text{Unexecuted Test Percentage} =
    \frac{20}{100} \times 100\% = 20\%
    $$

    Together, these measurements provide a consolidated perspective on the extent of performed testing, its outcomes, and the evaluations that remain incomplete.

    **Test Execution Metrics Summary**

    | Metric                     | Result |
    | -------------------------- | ------ |
    | Planned test cases         | 100    |
    | Executed test cases        | 70     |
    | Execution progress         | 70%    |
    | Pass rate                  | 92.9%  |
    | Failure rate               | 7.1%   |
    | Blocked test rate          | 10%    |
    | Unexecuted test percentage | 20%    |

    Although approximately 92.9% of the executed test cases have passed, only 65 of the 100 planned test cases currently have a Passed status, representing 65% of the planned test set. The high pass rate therefore needs to be considered alongside the execution progress and the 30 test cases for which the intended evaluations remain incomplete.

Test execution metrics need to be interpreted in relation to the defined execution scope, applicable software versions, testing objectives, and significance of the evaluated functionality. A high pass rate does not necessarily establish sufficient testing coverage or acceptable product quality, particularly when significant functionality remains untested or unsuccessful results concern critical product risks. Similarly, the number of failed test cases does not necessarily correspond to the number of distinct defects, since several tests may fail because of the same underlying problem.

Depending on the reporting objectives and established reporting requirements, selected execution metrics may be presented within the **Test Progress Report** and the **Test Completion Report** or made available through dedicated reports and dashboards generated from the underlying execution records. During testing, the Test Progress Report uses these measurements to communicate current execution progress, result distributions, and impediments, while the Test Completion Report provides a consolidated evaluation of execution results within the completed testing scope, including outstanding tests and limitations affecting the available evidence. In both cases, execution metrics complement coverage information, defect metrics, product risk assessments, and other information used to evaluate testing objectives and completion conditions.

The **[Test Execution Summary](../summary.md)** brings together the concepts and practices covered throughout the module, connecting the execution of individual tests with the recording, investigation, and quantitative evaluation of their results.
