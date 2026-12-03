# System Testing

## Table of Contents: System Testing

- [System Testing in Software Testing](#system-testing-in-software-testing)
- [Scope and Perspectives of System Testing](#scope-and-perspectives-of-system-testing)
- [Roles and Responsibilities](#roles-and-responsibilities)
- [Preparing and Performing System Testing](#preparing-and-performing-system-testing)
- [Evaluating System Testing Results](#evaluating-system-testing-results)
- [System Testing Across Development Approaches](#system-testing-across-development-approaches)

**System Testing** focuses on evaluating the overall behavior and quality characteristics of an integrated system. It begins by examining the purpose and characteristics of system testing before exploring its scope, evaluation perspectives, and the responsibilities of those involved. It then examines how system testing is prepared and performed, how its results are evaluated, and how these activities are organized across different software development approaches.

## System Testing in Software Testing

**System testing** is a testing level that focuses on evaluating the overall behavior and capabilities of an integrated system. Its primary objective is to determine whether the system satisfies its specified functional and non-functional requirements. System testing may include evaluating complete end-to-end workflows and relevant quality characteristics, depending on the nature of the system and its intended operating conditions **(ISTQB, 2024, Section 2.2.1)**.

While component testing evaluates individual components and component integration testing examines their interactions, system testing focuses on the collective behavior of these components as an integrated system. Individual components may behave correctly in isolation, and their interfaces may function as specified, while the overall system may still fail to satisfy its requirements due to problems involving business rules, data consistency, system states, or interactions across multiple capabilities.

![System testing scope and boundaries](./assets/images/system_testing_scope_boundaries.png)

The scope of system testing is established in relation to the boundaries of the **System Under Test (SUT)**. As illustrated in the diagram, the integrated application may include a user interface, application or service layer, and database, while interacting with external systems and services. Although system testing may involve these external dependencies when evaluating complete workflows, system integration testing specifically focuses on the interfaces and interactions between the system under test and external systems or services. Consequently, the same scenario may contribute to both testing levels, depending on the objectives of the evaluation.

The test basis for system testing may include functional and non-functional requirements, system specifications, business rules, user stories, acceptance criteria, system architecture descriptions, and other relevant work products. These sources provide a foundation for identifying test conditions and establishing the expected outcomes against which the behavior and quality characteristics of the integrated system are evaluated.

| Characteristic               | Description                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Test objectives              | Evaluate whether the integrated system satisfies its specified functional and non-functional requirements.                |
| Test objects                 | Integrated systems, applications, or sufficiently integrated product increments.                                          |
| Test basis                   | System requirements, specifications, business rules, user stories, acceptance criteria, and architecture descriptions.   |
| Typical defects and failures | Incorrect system behavior, violated business rules, inconsistent data, unsuccessful workflows, and quality deficiencies. |
| Testing approaches           | Functional and non-functional evaluation through relevant system interfaces, workflows, and operating conditions.        |
| Responsibilities             | Software testers, supported by developers, technical specialists, and other relevant stakeholders.                        |

System testing evaluates both functional behavior and relevant non-functional quality characteristics. For example, a system may correctly perform its required operations while failing to satisfy performance, security, accessibility, or reliability requirements. The extent of these evaluations depends on the specified requirements, intended operating conditions, and identified product risks. Requirements traceability and risk-based prioritization help establish appropriate coverage and direct testing effort toward areas where failures could have significant consequences.

!!! example "Evaluating the integrated behavior of an online shop"

    During component testing of the online shop, individual components responsible for shopping cart calculations, discount application, and order processing may be evaluated independently. Component integration testing may subsequently examine whether these components exchange and process information correctly.

    During system testing, the online shop is evaluated as an integrated application by performing scenarios that involve multiple capabilities and their combined behavior.

    | System testing scenario           | Evaluation focus                                                                                   |
    | --------------------------------- | -------------------------------------------------------------------------------------------------- |
    | Complete a purchasing workflow    | Verify that product selection, shopping cart management, checkout, and order processing work together. |
    | Apply a promotional discount      | Verify that the discount is calculated correctly and consistently reflected throughout the purchase. |
    | Handle unavailable stock          | Verify that stock restrictions are enforced and appropriate information is presented to the customer. |
    | Recover from an uncertain payment | Verify that the system handles the uncertain payment outcome without creating duplicate charges.    |
    | Process concurrent customer activity | Evaluate whether the system satisfies specified performance and reliability requirements.          |

    For example, the discount calculation component may correctly calculate a promotional discount when evaluated independently. However, during system testing, the team may discover that the calculated discount is not consistently reflected in the shopping cart, checkout summary, and final order total. Such a failure demonstrates why evaluating individual components and their interactions does not replace evaluating the overall behavior of the integrated system.

System testing therefore provides evidence concerning the behavior and quality of the integrated system against its specified requirements. While this evidence contributes to evaluating the system's readiness for subsequent activities, acceptance testing places particular emphasis on stakeholder needs, intended use, and the conditions governing acceptance.

The overall objectives of system testing can be addressed through different evaluation perspectives, including functional behavior, non-functional quality characteristics, interactions across architectural layers, and complete system workflows. The following section examines the **scope and perspectives of system testing** and how these perspectives contribute to evaluating the integrated system.

## Scope and Perspectives of System Testing

As established in the preceding section, system testing focuses on evaluating the overall behavior and quality characteristics of an integrated system within its defined boundaries. Within these boundaries, the system can be evaluated from different perspectives depending on the specified requirements, intended operating conditions, and identified product risks. These perspectives influence which aspects of the system are evaluated, how its functionality is exercised, and what evidence is required to assess its behavior.

**Functional system testing** evaluates whether the integrated system performs its required operations correctly, including business rules, calculations, data processing, state transitions, and interactions between system capabilities. The evaluation may address individual system-level operations or complete workflows involving multiple capabilities. In contrast, **non-functional system testing** evaluates relevant quality characteristics, such as performance, security, usability, accessibility, compatibility, and reliability, under specified operating conditions. These perspectives complement each other, as a system may perform its required operations correctly while failing to satisfy the associated quality requirements.

| Evaluation perspective       | Evaluation focus                                                                                         |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| Functional behavior          | Correctness of system operations, business rules, calculations, and data processing.                       |
| Non-functional characteristics | Satisfaction of specified quality requirements under relevant operating conditions.                     |
| End-to-end workflows         | Combined behavior of system capabilities supporting complete activities or business processes.            |
| Data and state consistency   | Consistency of information and system states across related operations and architectural layers.           |
| Exceptional behavior         | System responses to invalid inputs, unsuccessful operations, unavailable resources, and unexpected conditions. |
| Recovery behavior            | Ability to recover from disruptions while preserving required functionality, data, and system consistency. |

These perspectives are not mutually exclusive and do not represent separate testing levels. A single system test may address several perspectives simultaneously. For example, evaluating the recovery of an interrupted purchasing process may involve functional correctness, data consistency, exceptional behavior, and reliability.

The selected evaluation perspectives influence how the system is exercised and observed. System testing can evaluate the behavior of an integrated application through different interfaces and examine its results across multiple architectural layers. The testing level is determined by the test object and evaluation objectives rather than solely by whether a test is executed through a user interface, API, or another entry point.

![System testing across application layers](./assets/images/system_testing_across_layers.png)

The diagram illustrates an integrated application within the **System Under Test (SUT)** boundary, consisting of a user interface layer, an application or service layer, and a data storage layer. Users interact with the application through its **user interface (UI)**, while API clients may communicate directly with the **application or service layer**. Both entry points can exercise functionality involving multiple layers of the same integrated system, although they provide different possibilities for interacting with the system and observing its behavior.

| Interaction or observation mechanism | Application in system testing                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| User interface (UI)                  | Exercise system functionality through user interactions and evaluate visible behavior and complete user workflows. |
| APIs and service interfaces          | Exercise system-level operations directly and evaluate responses without necessarily using the graphical interface. |
| Database records                     | Examine stored information, data relationships, and persistent system states when relevant to the expected results. |
| Application logs and monitoring data | Examine recorded events, processing outcomes, errors, and other information supporting system behavior evaluation.  |

The user interface and APIs provide mechanisms for exercising system functionality, whereas database records, application logs, and monitoring data frequently provide supporting evidence about the resulting behavior. Direct access to internal system information is not required for every system test, particularly when the expected outcomes can be adequately evaluated through externally observable behavior.

**End-to-end testing** provides a broader evaluation perspective by exercising complete workflows that may span multiple system capabilities, architectural layers, and supporting services. However, system testing is not restricted to end-to-end scenarios. Individual system-level operations, exceptional conditions, and specific quality characteristics may also require focused evaluation to establish sufficient coverage of the relevant requirements and risks.

!!! example "Evaluating an online shop from different system testing perspectives"

    Continuing the online shop example, the team evaluates the integrated shopping cart, checkout, payment, and order processing capabilities from several complementary perspectives. The selected scenarios address different aspects of system behavior, while the interaction and observation mechanisms depend on the objectives of each evaluation.

    | System testing scenario               | Evaluation perspective              | Interaction and observation mechanisms                                                        |
    | ------------------------------------- | ----------------------------------- | --------------------------------------------------------------------------------------------- |
    | Complete a purchasing workflow        | Functional behavior and end-to-end workflows | UI interactions, order confirmation, and resulting order information.                  |
    | Apply a promotional discount          | Functional behavior and data consistency     | UI or API interactions and comparison of shopping cart, checkout, and order totals.    |
    | Attempt to exceed available stock     | Functional and exceptional behavior          | UI or API interactions, rejection responses, and resulting shopping cart contents.      |
    | Recover from an uncertain payment     | Recovery behavior and state consistency      | Checkout operations, payment responses, application logs, and order records.           |
    | Process concurrent customer activity  | Performance and reliability                  | Concurrent requests, response times, error rates, and system monitoring data.          |

    For example, when evaluating promotional discount functionality, the team may exercise the purchasing process through the user interface and verify that the expected discount is consistently reflected in the shopping cart, checkout summary, and final order total. An API-based system test may evaluate the same business rule through system-level operations without exercising the graphical interface.

    If an incorrect order total is observed, service responses, application logs, and database records may provide additional evidence concerning how the discount was calculated, transferred, and stored. Examining this information supports the investigation of the unexpected behavior without changing the original system-level objective of the test.

    Although the UI-based and API-based evaluations may address the same business rule, their coverage is not necessarily identical. The API-based evaluation may establish that the integrated system processes the discount correctly, while the UI-based evaluation may additionally reveal whether the calculated discount is correctly presented to the customer.

Selecting appropriate system testing perspectives, interaction mechanisms, and observation mechanisms helps establish coverage that reflects the specified requirements and identified product risks. Their combination enables the team to evaluate both externally observable system behavior and, where necessary, the underlying processing and system states that support it.

The diversity of these evaluations may require different knowledge and expertise, including an understanding of system functionality, architecture, quality characteristics, and intended operating conditions. The following section examines the **roles and responsibilities involved in system testing** and how different participants contribute to these evaluations.

## Roles and Responsibilities

The different perspectives of system testing require knowledge of system functionality, architecture, quality characteristics, and intended operating conditions. Consequently, system testing involves collaboration among participants who contribute different forms of expertise to planning, preparing, performing, and evaluating tests. The allocation of responsibilities depends on the organizational structure, development approach, testing strategy, system complexity, and available resources.

Although software testers commonly perform system testing, their activities depend on contributions from other team members. These contributions may include clarifying requirements, preparing environments, establishing test data, developing automated tests, investigating unexpected behavior, and evaluating specialized quality characteristics.

| Role                                  | Responsibilities in system testing                                                                                                      |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| Software testers                      | Analyze requirements, identify test conditions, design and execute system tests, evaluate results, and report identified defects.        |
| Test automation engineers             | Develop and maintain automated system tests, supporting frameworks, test execution mechanisms, and automated reporting arrangements.     |
| Test leads and test managers          | Plan and coordinate testing activities, allocate resources, monitor progress, evaluate coverage and risks, and communicate test results. |
| Developers                            | Provide technical support, investigate unexpected behavior, correct defects, and evaluate the impact of implemented changes.             |
| Requirements and business analysts    | Clarify requirements, business rules, expected system behavior, and ambiguities identified during testing.                               |
| Product owners                        | Clarify product expectations, contribute to risk-based prioritization, and prioritize changes arising from testing.                       |
| Environment specialists               | Support system deployment, environment configuration, infrastructure, service availability, and monitoring arrangements.                 |
| Specialized testing professionals     | Design and perform evaluations requiring specialized expertise, such as performance, security, accessibility, and reliability testing.  |

These roles represent areas of responsibility rather than mandatory organizational positions. For example, software testers may also develop automated tests, developers may contribute to system test design and execution, and environment specialists may support performance and reliability evaluations. In smaller teams, several responsibilities may be assigned to the same individual, whereas complex systems may require dedicated specialists and greater coordination between participants.

Applying the principles discussed in [Fundamentals of Testing: Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), collaboration between testers, developers, and other specialists helps establish a shared understanding of expected system behavior and the conditions required for reliable evaluation. Depending on the organizational context and product risks, system testing may also involve different degrees of test independence, as independent evaluation can help identify problems and assumptions that may have been overlooked during development.

!!! example "Assigning system testing responsibilities for an online shop"

    Continuing the online shop example, the team prepares to evaluate the integrated shopping cart, promotional discount, checkout, payment, and order processing capabilities. Responsibilities are distributed according to the evaluation objectives and the expertise required to perform the relevant activities.

    | Participant                    | Assigned responsibilities                                                                                             |
    | ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
    | Software testers               | Design and execute purchasing scenarios, verify business rules, evaluate exceptional behavior, and report defects.     |
    | Test automation engineer       | Automate selected UI-based and API-based system tests and maintain the system regression test suite.                    |
    | Test manager                   | Coordinate testing activities, monitor execution progress, evaluate coverage, and communicate outstanding risks.       |
    | Development team               | Investigate incorrect calculations, inconsistent system states, and other failures identified during system testing.    |
    | Business analyst               | Clarify promotional discount rules, stock restrictions, and expected checkout and order processing behavior.            |
    | Product owner                  | Clarify product expectations and contribute to prioritizing defects and required changes.                               |
    | Environment specialist         | Deploy the designated system build and configure the required infrastructure, services, and test environment.           |
    | Performance testing specialist | Evaluate system response times, resource utilization, and behavior under specified concurrent customer activity.        |

    For example, if a system test reveals that a promotional discount is calculated incorrectly, the software tester records the observed behavior and its deviation from the expected result. The business analyst may help clarify the applicable discount rules, while developers investigate the underlying cause and implement the required correction. Following the deployment of the corrected build, the tester performs confirmation testing, and the team selects relevant regression tests to evaluate whether the change has affected other purchasing operations.

    Similarly, when system testing depends on an unavailable external payment testing environment, the environment specialist investigates the availability and configuration of the required service, while the test manager evaluates the impact on testing progress and coverage. The team may continue with independent testing activities while the outstanding environmental dependency is being addressed.

    These situations illustrate how system testing responsibilities extend beyond test execution and involve coordinated contributions to requirements clarification, environment readiness, defect resolution, and the evaluation of testing limitations.

Clearly defined responsibilities help ensure that system testing activities are performed by participants with appropriate knowledge and expertise, that identified problems are investigated effectively, and that testing results and limitations are communicated to the relevant stakeholders. However, the allocation of responsibilities alone does not establish that the required evaluations can be performed reliably. The team also needs to determine the testing objectives, scope, testware, environments, data, and execution arrangements required for the integrated system.

The following section examines how these considerations are addressed when **preparing and performing system testing**.

## Preparing and Performing System Testing

Preparing system testing involves translating the specified system requirements and identified product risks into evaluations that provide relevant and reliable evidence about the behavior and quality characteristics of the integrated system. Although the general testing activities discussed in [Fundamentals of Testing: Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) also apply to system testing, their application places particular emphasis on the combined behavior of system capabilities, representative operating conditions, and dependencies between architectural layers and supporting services.

Applying the principles discussed in [Test Management: Test Planning](../../../test_managment/test_planning/test_planning.md), the team establishes the objectives, scope, approach, responsibilities, resources, and arrangements required for system testing. These considerations depend on the characteristics of the system under test, the specified requirements, and the identified product risks. For example, evaluating a complete purchasing workflow may require several integrated system capabilities and representative customer data, whereas evaluating performance may require controlled workloads, suitable infrastructure, and system monitoring arrangements.

System test analysis and design establish what needs to be evaluated and how the evaluation will be performed. The team analyzes the relevant test basis to identify test conditions addressing functional requirements, non-functional requirements, business rules, system states, and interactions between capabilities. Applying the principles discussed in [Test Case Design: Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), appropriate test design techniques are selected to derive test cases, establish expected outcomes, and achieve the intended coverage.

System test cases may address individual system-level operations or broader scenarios involving several related operations. For example, testing promotional discount functionality may involve evaluating individual eligibility conditions, boundary values, and calculation rules, as well as verifying that the resulting discount is consistently reflected throughout the purchasing process. Combining focused evaluations with broader workflows helps establish coverage that would be difficult to achieve through end-to-end scenarios alone.

Existing testware from other testing levels may provide a foundation for system testing when it addresses relevant system-level objectives. However, the suitability of this testware depends on the test object, execution conditions, and expected outcomes. A test that demonstrates correct calculation behavior within an isolated component may need to be adapted to evaluate whether the same calculation is correctly applied, transferred, stored, and presented within the integrated system.

!!! example "Preparing system testing for an online shop"

    Continuing the online shop example, the team prepares system testing for the integrated shopping cart, promotional discount, checkout, payment, and order processing capabilities. The evaluation addresses both the correctness of individual system-level operations and the combined behavior of these capabilities throughout the purchasing process.

    The planned testing arrangements are recorded in the existing Test Plan or, where appropriate, a dedicated System Test Plan.

    **System Test Plan - Extract**

    | Planning element     | Established arrangements                                                                                          |
    | -------------------- | ----------------------------------------------------------------------------------------------------------------- |
    | Test objectives      | Evaluate the correctness, consistency, and reliability of the integrated purchasing functionality.                   |
    | Testing scope        | Shopping cart management, promotional discounts, checkout, payment recovery, and order processing.                  |
    | Product risks        | Incorrect purchase totals, inconsistent order states, duplicate charges, and incorrect stock restriction handling. |
    | Testing approach     | Combine focused functional tests, end-to-end scenarios, exceptional conditions, and relevant recovery evaluations.  |
    | Execution approaches | Manual and automated execution through relevant user interfaces and APIs.                                           |
    | Test environment     | Identifiable system build with the required application components, database, and supporting services.               |
    | Test data            | Customer accounts, products, stock quantities, promotional configurations, orders, and test payment information.   |
    | Entry criteria       | Required build, environment, testware, data, and supporting services available for the intended evaluations.         |
    | Exit criteria        | Evaluate completion against the established execution, coverage, defect, risk, and reporting criteria.               |

    Based on the established scope and test basis, the team identifies representative system testing scenarios addressing the specified requirements and product risks.

    **System Test Case Specification - Extract**

    | Test case ID | Test scenario                         | Expected outcome                                                                                     |
    | ------------ | ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
    | `TC-DISC-01` | Apply an eligible promotional discount. | An eligible purchase with a merchandise subtotal of €100 receives a 10% discount, resulting in €90 before other charges. |
    | `TC-SYS-01`  | Complete a purchasing workflow.       | The purchase is completed, and the resulting order contains consistent product, price, and payment information. |
    | `TC-SYS-02`  | Verify discount consistency.          | The applicable discount is consistently reflected in the shopping cart, checkout summary, and final order total. |
    | `TC-SYS-03`  | Attempt to exceed available stock.    | The operation is rejected, the existing cart quantity remains unchanged, and an explanatory message is displayed. |
    | `TC-SYS-04`  | Recover from an uncertain payment.    | Recovery preserves a consistent payment and order state without creating duplicate charges.           |

    These extracts illustrate selected system testing scenarios rather than a complete set of executable test cases. The corresponding test case specifications also establish the required preconditions, test data, execution instructions, detailed expected results, and traceability references to the relevant requirements and test conditions.

Preparing system testing requires establishing environments and data that adequately support the intended evaluations. Applying the principles discussed in [Test Management: Test Environment and Resource Planning](../../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), the team determines which system components, configurations, supporting services, access permissions, and infrastructure resources are required. The suitability of these arrangements depends on the testing objectives, as an environment appropriate for functional testing may not necessarily support reliable performance, security, or recovery evaluations.

External dependencies may be available through actual test services or represented through controlled simulations, depending on the intended evaluation. Simulated services can support repeatable testing of particular system responses and exceptional conditions, whereas actual external test services may be necessary to evaluate behavior that depends on their specific interfaces, configurations, and processing characteristics. The limitations of the selected arrangements need to be documented because successful execution against a simulated dependency does not necessarily establish correct behavior when interacting with the actual external system.

| Preparation consideration | Application in system testing                                                                                         |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| System build              | Identify and deploy the version of the integrated system intended for evaluation.                                      |
| System configuration      | Establish application settings, feature configurations, access permissions, and supporting infrastructure.              |
| Supporting services       | Configure and verify required internal services, external test services, or controlled simulations.                     |
| Test data                 | Prepare representative data supporting normal, boundary, exceptional, and recovery scenarios.                           |
| Initial system state      | Establish the required accounts, records, transactions, and other preconditions before execution.                      |
| Test execution mechanisms | Prepare manual procedures, automated scripts, execution tools, and supporting test frameworks.                          |
| Observation mechanisms    | Establish access to relevant responses, application logs, database records, and monitoring information.                  |

Controlling the initial system state is particularly important when test execution modifies persistent information or shared resources. For example, completing a purchase may change stock quantities, create order records, and initiate payment operations. Subsequent tests may produce misleading results if these changes are not considered when preparing their preconditions. Depending on the evaluation objectives, the team may need to restore test data, reset system states, isolate test accounts, or establish independent execution arrangements.

Once the relevant prerequisites have been satisfied, system tests can be performed using different execution approaches. The selection of an appropriate approach depends on the testing objectives, complexity of the scenarios, frequency of execution, stability of the functionality, and available resources.

| Execution approach            | Application in system testing                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Manual scripted testing       | Execute predefined test procedures and evaluate observed outcomes against established expectations.                  |
| Automated testing             | Execute repeatable system tests through prepared scripts, frameworks, and supporting tools.                         |
| Exploratory testing           | Investigate system behavior while learning about the system, designing tests, and performing evaluations.            |
| Tool-supported testing        | Use specialized tools to generate workloads, observe system behavior, analyze responses, or evaluate quality characteristics. |

These approaches can be combined within the same evaluation. For example, automated API-based tests may repeatedly evaluate business rules and system responses, while manual UI-based tests and exploratory testing examine user-visible behavior and investigate unexpected conditions. Specialized tools may additionally support performance, security, reliability, and other non-functional evaluations. The selected execution approach does not determine the testing level; the test object and evaluation objectives remain the defining considerations.

During system test execution, the observed behavior is compared with the established expected outcomes, and the results are recorded together with the relevant execution context. Applying the principles discussed in the Test Execution chapter, unexpected results are investigated to determine whether they originate from defects in the system, incorrect testware, unsuitable test data, environmental conditions, or unavailable dependencies.

!!! example "Performing system testing for an online shop"

    During system testing of the online shop, the team executes the previously established promotional discount test case `TC-DISC-01`. The test evaluates whether an eligible purchase with a merchandise subtotal of €100 receives the specified 10% promotional discount.

    The initial execution against Build A produces an incorrect total of €95 instead of the expected €90. The tester investigates the unexpected result and repeats the test under the same established conditions to determine whether the observed behavior can be reproduced.

    **Test Execution Report - Extract**

    | Execution ID | Test case ID | System build | Expected result | Actual result | Execution status | Related defect |
    | ------------ | ------------ | ------------ | --------------- | ------------- | ---------------- | -------------- |
    | `RUN-001`    | `TC-DISC-01` | Build A      | €90             | €95           | Failed           | `DEF-001`      |
    | `RUN-002`    | `TC-DISC-01` | Build A      | €90             | €95           | Failed           | `DEF-001`      |
    | `RUN-003`    | `TC-DISC-01` | Build B      | €90             | €90           | Passed           | `DEF-001`      |

    The repeated failure against Build A provides additional evidence of the unexpected behavior, which is recorded in defect report `DEF-001`. Following the implementation and deployment of a correction, the tester performs confirmation testing against Build B, where the observed result corresponds to the expected outcome.

    Although the successful confirmation test demonstrates that the previously observed failure no longer occurs under the evaluated conditions, the team also needs to consider whether the correction may have affected other system behavior. Relevant regression tests may address discount eligibility, minimum purchase thresholds, shopping cart totals, checkout calculations, and order processing.

    The successful execution of `TC-DISC-01` does not independently establish that promotional discount functionality or the complete purchasing process satisfies all relevant requirements. Additional system tests are required to evaluate the remaining conditions and interactions identified during test analysis and design.

When corrections, configuration changes, or additional capabilities are introduced, system testware and execution arrangements may need to be updated to reflect the changed system. Confirmation testing evaluates whether previously identified failures have been addressed, while regression testing evaluates whether changes have introduced unintended effects elsewhere in the integrated system. Maintaining traceability between requirements, test conditions, test cases, execution results, and defects helps preserve the relationship between the intended coverage and the evidence obtained across different system versions.

The results obtained through system testing provide evidence concerning the evaluated system behavior, but individual successful executions do not establish that the overall testing objectives have been achieved. The available results need to be considered alongside the established coverage objectives, outstanding defects, unexecuted tests, remaining product risks, and limitations affecting the evaluation. The following section examines how these considerations are addressed when **evaluating system testing results**.

## Evaluating System Testing Results

The results obtained through system testing provide evidence about the behavior and quality characteristics of the integrated system. However, individual test execution results do not independently establish whether the overall system testing objectives have been achieved. The available evidence needs to be evaluated in relation to the specified requirements, intended coverage, identified product risks, and conditions under which the tests were performed.

Applying the principles discussed in [Test Management: Test Monitoring, Control, and Completion](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), the team evaluates testing progress and results throughout system testing rather than restricting this evaluation to the end of the planned activities. Intermediate evaluations may reveal coverage gaps, unexpected failures, environmental limitations, or changes in product risks that require adjustments to the remaining testing activities.

| Evaluation consideration | Assessment focus                                                                                                    |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| Testing objectives       | Determine the extent to which the established system testing objectives have been achieved.                          |
| Test execution results   | Evaluate passed, failed, blocked, and unexecuted tests in relation to their objectives and priorities.               |
| Test coverage            | Determine which requirements, system capabilities, workflows, and quality characteristics have been evaluated.      |
| Outstanding defects      | Assess the significance of unresolved defects and their potential effects on integrated system behavior.             |
| Change-related testing   | Evaluate the results and sufficiency of confirmation and regression testing following system changes.                 |
| Remaining product risks  | Assess the potential consequences of known deficiencies and insufficiently evaluated system behavior.                |
| Testing limitations      | Consider environmental differences, unavailable dependencies, restricted test data, and other evaluation constraints. |
| Exit criteria            | Determine whether the established conditions for completing system testing have been satisfied.                       |

The significance of individual execution results depends on the requirements and risks addressed by the corresponding tests. A failed test concerning payment recovery or data consistency may have greater implications for system quality than several failures involving less critical functionality. Similarly, a high proportion of passed tests does not necessarily establish sufficient coverage if important requirements, workflows, or operating conditions remain unevaluated.

Applying the principles discussed in [Test Management: Test Coverage](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage), the team examines the relationship between the test basis, test conditions, test cases, and execution results. This enables distinctions to be made between requirements for which tests have been designed, requirements that have been exercised, and requirements for which the available results provide evidence of satisfactory behavior. These distinctions are particularly important when system testing involves several related capabilities, as successful evaluation of individual operations does not necessarily establish correct behavior across complete workflows.

!!! example "Evaluating system testing results for an online shop"

    Continuing the online shop example, the team evaluates the execution history of the promotional discount test case `TC-DISC-01` and the associated defect report `DEF-001`. The available execution records contain two failed executions against Build A and a successful confirmation test against Build B.

    **System Test Results - Execution History Extract**

    | Execution ID | Test case ID | System build | Execution status | Evaluation significance                                   |
    | ------------ | ------------ | ------------ | ---------------- | --------------------------------------------------------- |
    | `RUN-001`    | `TC-DISC-01` | Build A      | Failed           | Incorrect promotional discount calculation was observed. |
    | `RUN-002`    | `TC-DISC-01` | Build A      | Failed           | The previously observed failure was reproduced.          |
    | `RUN-003`    | `TC-DISC-01` | Build B      | Passed           | The corrected behavior was successfully evaluated.       |

    Although the execution history contains three recorded executions, these executions concern the same test case rather than three independently evaluated test cases. The latest result provides evidence that the previously observed failure no longer occurs under the conditions established for `TC-DISC-01`, while the earlier results preserve the history of the identified failure and its subsequent evaluation.

    To determine the implications of this result for the integrated system, the team examines the available evidence for the related system testing scenarios established during test analysis and design.

    **System Test Results - Evaluation Extract**

    | Test case ID | Evaluation area                | Available evidence                                    | Assessment                         |
    | ------------ | ------------------------------ | ----------------------------------------------------- | ---------------------------------- |
    | `TC-DISC-01` | Promotional discount calculation | Successful confirmation test against Build B.        | Expected behavior demonstrated.    |
    | `TC-SYS-01`  | Complete purchasing workflow   | No execution result established in the current extract. | Insufficient evidence.            |
    | `TC-SYS-02`  | Discount consistency           | No execution result established in the current extract. | Insufficient evidence.            |
    | `TC-SYS-03`  | Stock restriction handling     | No execution result established in the current extract. | Insufficient evidence.            |
    | `TC-SYS-04`  | Payment recovery               | No execution result established in the current extract. | Insufficient evidence.            |

    The successful confirmation test provides evidence concerning the corrected promotional discount calculation but does not independently establish that the discount is consistently reflected throughout the purchasing process. Evaluating this broader behavior requires evidence concerning shopping cart totals, checkout calculations, and the resulting order information.

    The absence of execution results in this extract does not demonstrate that the corresponding functionality behaves incorrectly. Instead, it indicates that the available evidence is insufficient to establish whether the associated system testing objectives have been achieved.

Evaluating system testing results also requires consideration of the versions and configurations against which the evidence was obtained. Results from earlier system builds may remain relevant when the evaluated behavior has not been affected by subsequent changes. However, changes to shared business rules, data processing mechanisms, system interfaces, or supporting services may affect previously evaluated functionality. Impact analysis, confirmation testing, and regression testing therefore help determine whether earlier evidence remains applicable to the current system version.

The significance of outstanding defects and testing limitations is evaluated by applying the principles discussed in [Test Management: Risk Management](../../../test_managment/risk_management/risk_management.md). Known failures provide evidence of particular deficiencies, whereas incomplete evaluations introduce uncertainty about behavior that has not been sufficiently examined. Both may influence the assessment of remaining product risks, although their implications and required actions may differ.

For example, successful payment recovery testing against a simulated payment service may provide evidence that the integrated application handles particular response conditions correctly. However, if the actual external payment testing environment is unavailable, the resulting evidence may not establish that the same behavior is achieved when interacting with the actual external service. This limitation needs to be considered when evaluating system quality and the sufficiency of testing coverage.

!!! example "Evaluating outstanding system testing findings and limitations"

    In addition to reviewing the promotional discount execution results, the online shop team considers the outstanding evaluations and environmental limitations affecting the planned system testing activities. In particular, the unavailable external payment testing environment restricts the evaluation of payment recovery behavior under the intended integration conditions.

    **System Testing Evaluation - Outstanding Considerations Extract**

    | Reference                  | Evaluation consideration                         | Implications for system testing                                                            | Recommended action                                                 |
    | -------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
    | `DEF-001`                  | Corrected promotional discount behavior.         | The correction has been successfully evaluated under the conditions of `TC-DISC-01`.       | Evaluate relevant regression results and complete defect verification. |
    | `TC-SYS-01`, `TC-SYS-02`   | Purchasing workflow and discount consistency.    | The available extract does not establish correct behavior throughout the purchasing process. | Obtain and evaluate the relevant system test execution results.    |
    | `TC-SYS-03`                | Stock restriction handling.                      | Correct system-level rejection and presentation behavior have not been established by the available evidence. | Obtain and evaluate the relevant system test execution results. |
    | `R-04`                     | Unavailable external payment testing environment. | Required evaluations involving the actual external payment service cannot be completed under the intended conditions. | Restore the required environment and perform the dependent tests. |
    | `R-01`                     | Duplicate charges during payment recovery.       | Insufficient evidence remains concerning recovery behavior under actual external integration conditions. | Complete the outstanding evaluations and reassess the remaining product risk. |

    Based on these considerations, the team distinguishes between the behavior that has been successfully demonstrated, the behavior requiring additional evaluation, and the limitations preventing particular testing activities from being completed. Independent system testing activities may continue while the environmental impediment is being addressed.

    The successful confirmation test for `DEF-001` contributes to confidence in the corrected promotional discount behavior. Nevertheless, the available evidence does not justify concluding that all system testing objectives have been achieved or that all established exit criteria have been satisfied.

The consolidated evaluation of system testing may be documented in a **System Test Summary Report** or incorporated into the existing Test Completion Report. The report communicates the achieved testing results, coverage, outstanding defects, remaining risks, testing limitations, and the extent to which the established exit criteria have been satisfied. Where testing objectives or exit criteria remain unmet, the report may also identify recommended actions, such as additional test execution, defect correction, environment restoration, or further risk evaluation.

Completing the planned system testing activities does not necessarily establish that the integrated system satisfies all specified requirements. Similarly, satisfying the established exit criteria does not demonstrate the absence of defects or remaining product risks. Exit criteria provide a basis for determining whether testing can be concluded under the agreed conditions, while the resulting evidence and documented limitations support subsequent stakeholder decisions.

System testing results may contribute to acceptance testing, release readiness evaluations, and other decisions concerning the system. However, these decisions have broader objectives and may require additional evidence. In particular, successful system testing does not independently establish that the system satisfies stakeholder needs or the conditions governing its acceptance.

The timing and frequency of these evaluations depend on how development and delivery activities are organized. While some projects consolidate system testing results during a distinct testing stage, others evaluate the behavior and quality of the integrated system repeatedly as corrections, refinements, and additional capabilities become available. The following section examines how system testing activities and their results are organized **across different software development approaches**.

## System Testing Across Development Approaches

The objectives of system testing remain relevant regardless of the development approach, but the organization of testing activities depends on how system capabilities are developed, integrated, refined, and delivered. In some projects, system testing is organized as a distinct testing stage, whereas in others, system-level evaluations are performed repeatedly as sufficiently integrated functionality becomes available.

In sequential development, system testing is commonly performed after the system components have been implemented and integrated. Although system test execution may take place during a later development stage, test planning, analysis, design, and preparation can begin much earlier using the available system requirements, architecture descriptions, and other relevant work products. This enables the team to establish coverage objectives, identify dependencies, and prepare the required testware and environments before the integrated system becomes available.

In iterative development, system testing is performed repeatedly as the system or particular capabilities are refined. Each iteration may introduce corrections, changes to existing behavior, or improvements to quality characteristics, requiring the team to evaluate the modified functionality and its potential effects on previously evaluated system behavior. Confirmation and regression testing therefore contribute to maintaining confidence in the evolving system.

In incremental development, the scope of system testing progressively expands as additional capabilities become available and are integrated with existing functionality. Evaluations address both the newly introduced capabilities and their combined behavior with previously implemented functionality. As the system evolves, broader workflows and additional quality characteristics may become suitable for evaluation.

Agile development integrates system testing activities into ongoing development and delivery activities. Test analysis and design may begin during requirements refinement, while test preparation and execution proceed as suitable test objects become available. Automated system tests can support frequent evaluations of integrated functionality, while manual and exploratory testing complement these evaluations by examining complex workflows, unexpected behavior, and aspects of system quality that may be difficult to evaluate through automation alone.

| Development approach    | Organization of system testing                                                    | Evaluation focus                                                          |
| ----------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Sequential development  | System testing is commonly organized as a distinct testing stage.                 | Overall behavior and quality characteristics of the integrated system.    |
| Iterative development   | System testing is repeated as existing functionality is refined.                  | Modified behavior, corrected defects, improvements, and regression risks.  |
| Incremental development | System testing progressively expands as additional capabilities are integrated.    | Newly introduced functionality and its combined behavior with existing capabilities. |
| Agile development       | System testing is integrated into ongoing development and delivery activities.     | Continuous evaluation of evolving system behavior and quality characteristics. |

These arrangements are not mutually exclusive. For example, an Agile team may develop functionality incrementally, refine it through successive iterations, and conduct a broader system testing evaluation before a major release. The need for additional evaluations depends on the system requirements, product risks, available evidence, and intended delivery conditions rather than solely on the development approach.

!!! example "Organizing system testing throughout online shop development"

    Continuing the online shop example established in the discussion of iterative, incremental, and Agile development, the team introduces shopping cart and checkout functionality through successive builds. As the system evolves, the scope of possible system-level evaluations expands according to the availability of integrated capabilities.

    | Development stage                 | Testing focus                                                                                          | Implications for system testing                                                        |
    | --------------------------------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------- |
    | Build A - Shopping cart service   | Evaluate shopping cart operations, quantity calculations, and stock restriction rules through the available service interface. | System-level coverage is limited to sufficiently integrated functionality available for evaluation. |
    | Build B - Refined cart service    | Evaluate corrected stock restriction behavior and perform relevant regression testing.                  | Previously evaluated behavior needs to be reconsidered in relation to the implemented changes. |
    | Build C - Shopping cart interface | Evaluate user-visible cart behavior, displayed information, and interactions between the interface and supporting application layers. | System testing coverage expands to include user interface behavior and cross-layer consistency. |
    | Build D - Integrated checkout     | Evaluate interactions between shopping cart and checkout functionality, including the transfer and consistency of purchasing information. | Broader purchasing scenarios become available as the required capabilities are integrated. |
    | Release candidate                 | Evaluate complete purchasing workflows, payment recovery, order processing, and relevant quality characteristics. | Consolidate applicable earlier evidence and address outstanding system testing objectives. |

    During the earlier builds, evaluations focus on the functionality and architectural layers available at the time. For example, tests performed through the shopping cart service interface may provide evidence concerning quantity calculations and stock restriction rules, but they cannot establish whether the graphical interface correctly presents the resulting information before that interface becomes available.

    Once the shopping cart interface is introduced, the team extends its testware to evaluate user-visible behavior and consistency between the interface and the supporting application layers. The subsequent integration of checkout functionality introduces additional evaluation needs, including the correct transfer of cart contents and the consistency of purchasing information across related operations.

    Previously established tests remain relevant where their objectives and execution conditions continue to apply. However, the introduction of new capabilities and interactions may require existing tests to be adapted, additional tests to be designed, and appropriate regression tests to be selected.

    The availability of a new build therefore does not simply increase the number of executable tests. It may also change the scope of existing evaluations and introduce additional risks associated with the combined behavior of the evolving system.

As system testing activities accumulate throughout development, maintaining traceability between requirements, test conditions, test cases, execution results, and system versions becomes particularly important. Previously obtained evidence may remain applicable when the evaluated behavior and relevant execution conditions have not been affected by subsequent changes. However, modifications to shared business rules, architectural layers, system configurations, or supporting services may require additional evaluation.

Applying the principles discussed in [Dynamic Testing: Build and Change-Related Testing](../../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md), confirmation testing evaluates whether previously identified failures have been addressed, while regression testing evaluates whether changes have introduced unintended effects elsewhere in the integrated system. The selection of regression tests depends on the nature of the changes, affected functionality, dependencies, and associated product risks.

Automated system tests can support repeated evaluations across successive builds and may be incorporated into continuous integration and delivery arrangements. However, not every system test needs to be executed against every build. The frequency and scope of execution depend on the stability of the functionality, execution costs, environmental requirements, and the significance of the associated risks. For example, focused API-based regression tests may be executed frequently, whereas broader end-to-end workflows or resource-intensive performance evaluations may be performed when suitable system builds and environments become available.

Regardless of the development approach, the availability of sufficiently integrated functionality determines which system-level evaluations can be performed reliably. Evaluating individual components or partially integrated capabilities provides useful evidence but does not necessarily establish the behavior of the complete system. As additional functionality becomes available, system testing needs to address the resulting interactions, broader workflows, and relevant quality characteristics.

System testing therefore contributes to establishing and maintaining confidence in the behavior and quality of the integrated system throughout its development. Its effectiveness depends on aligning testing objectives, coverage, execution arrangements, and the evaluation of results with the evolving system requirements, product risks, and available test objects.