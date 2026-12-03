# System Testing

## Table of Contents: System Testing

- [System Testing in Software Testing](#system-testing-in-software-testing)
- [Scope and Perspectives of System Testing](#scope-and-perspectives-of-system-testing)
- [Roles and Responsibilities](#roles-and-responsibilities)
- [Preparing and Performing System Testing](#preparing-and-performing-system-testing)
- [Evaluating System Testing Results](#evaluating-system-testing-results)
- [System Testing Across Development Approaches](#system-testing-across-development-approaches)

**System Testing** examines the objectives, scope, evaluation perspectives, and responsibilities associated with testing an integrated system. It then considers the preparation, execution, and evaluation of system tests and concludes by examining how system testing is organized across development approaches.

## System Testing in Software Testing

**System testing** is a test level that evaluates the overall behavior and capabilities of an integrated system against its specified functional and non-functional requirements. Depending on the objectives, it may include complete end-to-end workflows and relevant quality characteristics **(ISTQB, 2024, Section 2.2.1)**. Unlike component testing, which evaluates individual components, and component integration testing, which examines their interactions, system testing evaluates their collective behavior within the defined system. Correct behavior of individual components and interfaces does not necessarily establish correct business rules, data consistency, or system states across the integrated application.

![System testing scope and boundaries](./assets/images/system_testing_scope_boundaries.png)

The scope of system testing is established in relation to the boundaries of the **System Under Test (SUT)**. As illustrated in the diagram, the integrated application may include a user interface, application or service layer, and database, while interacting with external systems and services. Although system testing may involve these external dependencies when evaluating complete workflows, system integration testing specifically focuses on the interfaces and interactions between the system under test and external systems or services. Consequently, the same scenario may contribute to both testing levels, depending on the objectives of the evaluation.

The following characteristics summarize the objectives, test basis, and typical arrangements of system testing.

| Characteristic               | Description                                                                                                              |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Test objectives              | Evaluate whether the integrated system satisfies its specified functional and non-functional requirements.               |
| Test objects                 | Integrated systems, applications, or sufficiently integrated product increments.                                         |
| Test basis                   | System requirements, specifications, business rules, user stories, acceptance criteria, and architecture descriptions.   |
| Typical defects and failures | Incorrect system behavior, violated business rules, inconsistent data, unsuccessful workflows, and quality deficiencies. |
| Testing approaches           | Functional and non-functional evaluation through relevant system interfaces, workflows, and operating conditions.        |
| Responsibilities             | Software testers, supported by developers, technical specialists, and other relevant stakeholders.                       |

The scope of functional and non-functional evaluations depends on specified requirements, operating conditions, and product risks. Requirements traceability and risk-based prioritization help direct effort toward behavior and quality characteristics where failures could have significant consequences.

!!! example "Evaluating the integrated behavior of an online shop"

    Component testing may evaluate shopping cart calculations, discount application, and order processing independently, while component integration testing examines their interactions. System testing extends the evaluation to the integrated online shop through scenarios such as the following.

    | System testing scenario              | Evaluation focus                                                                                       |
    | ------------------------------------ | ------------------------------------------------------------------------------------------------------ |
    | Complete a purchasing workflow       | Verify that product selection, shopping cart management, checkout, and order processing work together. |
    | Apply a promotional discount         | Verify that the discount is calculated correctly and consistently reflected throughout the purchase.   |
    | Handle unavailable stock             | Verify that stock restrictions are enforced and appropriate information is presented to the customer.  |
    | Recover from an uncertain payment    | Verify that the system handles the uncertain payment outcome without creating duplicate charges.       |
    | Process concurrent customer activity | Evaluate whether the system satisfies specified performance and reliability requirements.              |

    For example, the discount calculation component may correctly calculate a promotional discount when evaluated independently. However, during system testing, the team may discover that the calculated discount is not consistently reflected in the shopping cart, checkout summary, and final order total. Such a failure demonstrates why evaluating individual components and their interactions does not replace evaluating the overall behavior of the integrated system.

System testing provides evidence of conformity to specified requirements, whereas acceptance testing emphasizes stakeholder needs and suitability for intended use. To establish appropriate system testing coverage, the following section examines the complementary perspectives through which integrated behavior can be evaluated.

## Scope and Perspectives of System Testing

The defined system boundaries provide a foundation for selecting complementary evaluation perspectives. **Functional system testing** examines required operations, business rules, calculations, and state transitions, whereas **non-functional system testing** examines specified quality characteristics such as performance, security, accessibility, and reliability. The following perspectives help determine how these objectives are addressed.

| Evaluation perspective         | Evaluation focus                                                                                               |
| ------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| Functional behavior            | Correctness of system operations, business rules, calculations, and data processing.                           |
| Non-functional characteristics | Satisfaction of specified quality requirements under relevant operating conditions.                            |
| End-to-end workflows           | Combined behavior of system capabilities supporting complete activities or business processes.                 |
| Data and state consistency     | Consistency of information and system states across related operations and architectural layers.               |
| Exceptional behavior           | System responses to invalid inputs, unsuccessful operations, unavailable resources, and unexpected conditions. |
| Recovery behavior              | Ability to recover from disruptions while preserving required functionality, data, and system consistency.     |

These perspectives are not mutually exclusive and do not represent separate testing levels. A single system test may address several perspectives simultaneously. For example, evaluating the recovery of an interrupted purchasing process may involve functional correctness, data consistency, exceptional behavior, and reliability.

The selected evaluation perspectives influence how the system is exercised and observed. System testing can evaluate the behavior of an integrated application through different interfaces and examine its results across multiple architectural layers. The testing level is determined by the test object and evaluation objectives rather than solely by whether a test is executed through a user interface, API, or another entry point.

![System testing across application layers](./assets/images/system_testing_across_layers.png)

The diagram illustrates an integrated application within the **System Under Test (SUT)** boundary, consisting of a user interface layer, an application or service layer, and a data storage layer. Users interact with the application through its **user interface (UI)**, while API clients may communicate directly with the **application or service layer**. Both entry points can exercise functionality involving multiple layers of the same integrated system, although they provide different possibilities for interacting with the system and observing its behavior.

| Interaction or observation mechanism | Application in system testing                                                                                       |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| User interface (UI)                  | Exercise system functionality through user interactions and evaluate visible behavior and complete user workflows.  |
| APIs and service interfaces          | Exercise system-level operations directly and evaluate responses without necessarily using the graphical interface. |
| Database records                     | Examine stored information, data relationships, and persistent system states when relevant to the expected results. |
| Application logs and monitoring data | Examine recorded events, processing outcomes, errors, and other information supporting system behavior evaluation.  |

Database records, logs, and monitoring data commonly provide supporting evidence rather than the primary means of exercising the system. Such access is unnecessary when externally observable outcomes provide sufficient evidence. Similarly, although **end-to-end testing** exercises complete workflows across capabilities and supporting services, focused system operations and quality evaluations remain necessary to address conditions that broader workflows may not cover.

!!! example "Evaluating an online shop from different system testing perspectives"

    Continuing the online shop example, the team evaluates the integrated shopping cart, checkout, payment, and order processing capabilities from several complementary perspectives. The selected scenarios address different aspects of system behavior, while the interaction and observation mechanisms depend on the objectives of each evaluation.

    | System testing scenario              | Evaluation perspective                       | Interaction and observation mechanisms                                              |
    | ------------------------------------ | -------------------------------------------- | ----------------------------------------------------------------------------------- |
    | Complete a purchasing workflow       | Functional behavior and end-to-end workflows | UI interactions, order confirmation, and resulting order information.               |
    | Apply a promotional discount         | Functional behavior and data consistency     | UI or API interactions and comparison of shopping cart, checkout, and order totals. |
    | Attempt to exceed available stock    | Functional and exceptional behavior          | UI or API interactions, rejection responses, and resulting shopping cart contents.  |
    | Recover from an uncertain payment    | Recovery behavior and state consistency      | Checkout operations, payment responses, application logs, and order records.        |
    | Process concurrent customer activity | Performance and reliability                  | Concurrent requests, response times, error rates, and system monitoring data.       |

    When evaluating promotional discounts through the UI, the team can compare the displayed cart, checkout, and order totals. An API test may exercise the same business rule without evaluating its presentation to customers. If an incorrect total is observed, service responses, logs, and database records can help investigate how the discount was calculated, transferred, and stored without changing the original system testing objective.

Selecting suitable perspectives and observation mechanisms requires different forms of expertise. The following section examines the roles and responsibilities involved in system testing.

## Roles and Responsibilities

System testing requires collaboration among participants with knowledge of functionality, architecture, quality characteristics, and operating conditions. Responsibilities depend on the testing strategy, system complexity, available resources, and organizational arrangements. Although testers commonly perform system testing, other participants contribute the requirements knowledge, technical expertise, and supporting arrangements needed for reliable evaluation.

| Role                               | Responsibilities in system testing                                                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Software testers                   | Analyze requirements, identify test conditions, design and execute system tests, evaluate results, and report identified defects.        |
| Test automation engineers          | Develop and maintain automated system tests, supporting frameworks, test execution mechanisms, and automated reporting arrangements.     |
| Test leads and test managers       | Plan and coordinate testing activities, allocate resources, monitor progress, evaluate coverage and risks, and communicate test results. |
| Developers                         | Provide technical support, investigate unexpected behavior, correct defects, and evaluate the impact of implemented changes.             |
| Requirements and business analysts | Clarify requirements, business rules, expected system behavior, and ambiguities identified during testing.                               |
| Product owners                     | Clarify product expectations, contribute to risk-based prioritization, and prioritize changes arising from testing.                      |
| Environment specialists            | Support system deployment, environment configuration, infrastructure, service availability, and monitoring arrangements.                 |
| Specialized testing professionals  | Design and perform evaluations requiring specialized expertise, such as performance, security, accessibility, and reliability testing.   |

These roles represent responsibilities rather than mandatory positions. Applying [Fundamentals of Testing Level 1 on Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), participants combine their expertise, with several responsibilities potentially assigned to one individual. Depending on the organizational context and product risks, independent evaluation may also help identify assumptions overlooked during development.

!!! example "Assigning system testing responsibilities for an online shop"

    Continuing the online shop example, the team prepares to evaluate the integrated shopping cart, promotional discount, checkout, payment, and order processing capabilities. Responsibilities are distributed according to the evaluation objectives and the expertise required to perform the relevant activities.

    | Participant                    | Assigned responsibilities                                                                                            |
    | ------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
    | Software testers               | Design and execute purchasing scenarios, verify business rules, evaluate exceptional behavior, and report defects.   |
    | Test automation engineer       | Automate selected UI-based and API-based system tests and maintain the system regression test suite.                 |
    | Test manager                   | Coordinate testing activities, monitor execution progress, evaluate coverage, and communicate outstanding risks.     |
    | Development team               | Investigate incorrect calculations, inconsistent system states, and other failures identified during system testing. |
    | Business analyst               | Clarify promotional discount rules, stock restrictions, and expected checkout and order processing behavior.         |
    | Product owner                  | Clarify product expectations and contribute to prioritizing defects and required changes.                            |
    | Environment specialist         | Deploy the designated system build and configure the required infrastructure, services, and test environment.        |
    | Performance testing specialist | Evaluate system response times, resource utilization, and behavior under specified concurrent customer activity.     |

    If a discount calculation fails, the tester records the observation, the business analyst clarifies the applicable rule where necessary, and developers investigate and correct the cause. Following deployment, the tester evaluates the correction and relevant regression risks. If the external payment environment is unavailable, the environment specialist investigates the dependency while the test manager evaluates its impact and coordinates independent work.

These responsibilities provide the organizational foundation for system testing. The following section examines how the team prepares and performs the required evaluations.

## Preparing and Performing System Testing

The activities established in [Fundamentals of Testing Level 1 on Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) also apply to system testing. Applying [Test Planning](../../../test_managment/test_planning/test_planning.md), teams establish the scope, resources, dependencies, and criteria required to evaluate integrated functionality under representative conditions. Complete purchasing workflows may require integrated capabilities and representative customer data, whereas performance evaluations require controlled workloads and suitable infrastructure.

Applying [Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), teams derive test conditions and cases that address both focused system operations and interactions across capabilities. For example, discount eligibility and boundary values require focused evaluations, while consistency of the resulting discount throughout purchasing requires broader workflows. Existing component testware may be adapted where its objectives remain relevant, but isolated calculation results do not demonstrate correct transfer, storage, and presentation in the integrated system.

!!! example "Preparing system testing for an online shop"

    Continuing the online shop example, the team prepares evaluations of the integrated purchasing capabilities. The following extract from the existing Test Plan illustrates arrangements specific to system testing rather than introducing a separate plan.

    | Planning element     | Established arrangements                                                                                           |
    | -------------------- | ------------------------------------------------------------------------------------------------------------------ |
    | Test objectives      | Evaluate the correctness, consistency, and reliability of the integrated purchasing functionality.                 |
    | Testing scope        | Shopping cart management, promotional discounts, checkout, payment recovery, and order processing.                 |
    | Product risks        | Incorrect purchase totals, inconsistent order states, duplicate charges, and incorrect stock restriction handling. |
    | Testing approach     | Combine focused functional tests, end-to-end scenarios, exceptional conditions, and relevant recovery evaluations. |
    | Execution approaches | Manual and automated execution through relevant user interfaces and APIs.                                          |
    | Test environment     | Identifiable system build with the required application components, database, and supporting services.             |
    | Test data            | Customer accounts, products, stock quantities, promotional configurations, orders, and test payment information.   |
    | Entry criteria       | Required build, environment, testware, data, and supporting services available for the intended evaluations.       |
    | Exit criteria        | Evaluate completion against the established execution, coverage, defect, risk, and reporting criteria.             |

    The team derives selected system test cases from the test analysis records and maintains them in the existing Test Case Specification. The following extract includes test basis references and illustrative test condition identifiers for the four broader scenarios. These identifiers represent proposed additions to the teaching example rather than verified entries in the physical workbooks.

    | Test case ID | Test basis                  | Test condition reference    | Test scenario                           | Expected outcome                                                                                         |
    | ------------ | --------------------------- | --------------------------- | --------------------------------------- | -------------------------------------------------------------------------------------------------------- |
    | `TC-DISC-01` | `REQ-DISC-01`               | Existing discount condition | Apply an eligible promotional discount. | An eligible €100 merchandise subtotal receives a 10% discount, resulting in €90 before other charges.    |
    | `TC-SYS-01`  | `REQ-CHK-01`, `REQ-ORD-01`  | `COND-SYS-01`               | Complete a purchasing workflow.         | The resulting order contains consistent product, price, and payment information.                         |
    | `TC-SYS-02`  | `REQ-DISC-01`, `REQ-CHK-01` | `COND-SYS-02`               | Verify discount consistency.            | The applicable discount is consistently reflected in the cart, checkout summary, and final order total.  |
    | `TC-SYS-03`  | `REQ-CART-01`, `AC-CART-03` | `COND-SYS-03`               | Attempt to exceed available stock.      | The operation is rejected, the cart quantity remains unchanged, and an explanatory message is displayed. |
    | `TC-SYS-04`  | `REQ-PAY-02`, `REQ-ORD-01`  | `COND-SYS-04`               | Recover from an uncertain payment.      | Recovery preserves consistent payment and order states without duplicate charges.                        |

    These extracts illustrate selected system testing scenarios rather than a complete set of executable test cases. The corresponding test case specifications also establish the required preconditions, test data, execution instructions, detailed expected results, and traceability references to the relevant requirements and test conditions.

Applying [Test Planning on Test Environment and Resource Planning](../../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), test implementation establishes the configurations, data, services, and observation mechanisms needed for each evaluation. An environment suitable for functional testing may not support reliable performance or recovery evaluations. Controlled simulations support repeatable exceptional conditions, whereas actual external test services are required when the objective depends on their specific interfaces or processing characteristics. The preparation records should identify these differences and their implications for the evidence.

| Preparation consideration | Application in system testing                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------------- |
| System build              | Identify and deploy the version of the integrated system intended for evaluation.                          |
| System configuration      | Establish application settings, feature configurations, access permissions, and supporting infrastructure. |
| Supporting services       | Configure and verify required internal services, external test services, or controlled simulations.        |
| Test data                 | Prepare representative data supporting normal, boundary, exceptional, and recovery scenarios.              |
| Initial system state      | Establish the required accounts, records, transactions, and other preconditions before execution.          |
| Test execution mechanisms | Prepare manual procedures, automated scripts, execution tools, and supporting test frameworks.             |
| Observation mechanisms    | Establish access to relevant responses, application logs, database records, and monitoring information.    |

Controlling the initial system state is particularly important when test execution modifies persistent information or shared resources. For example, completing a purchase may change stock quantities, create order records, and initiate payment operations. Subsequent tests may produce misleading results if these changes are not considered when preparing their preconditions. Depending on the evaluation objectives, the team may need to restore test data, reset system states, isolate test accounts, or establish independent execution arrangements.

Once the relevant prerequisites have been satisfied, system tests can be performed using different execution approaches. The selection of an appropriate approach depends on the testing objectives, complexity of the scenarios, frequency of execution, stability of the functionality, and available resources.

| Execution approach      | Application in system testing                                                                                                 |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Manual scripted testing | Execute predefined test procedures and evaluate observed outcomes against established expectations.                           |
| Automated testing       | Execute repeatable system tests through prepared scripts, frameworks, and supporting tools.                                   |
| Exploratory testing     | Investigate system behavior while learning about the system, designing tests, and performing evaluations.                     |
| Tool-supported testing  | Use specialized tools to generate workloads, observe system behavior, analyze responses, or evaluate quality characteristics. |

These approaches can be combined. For example, automated API tests may repeatedly evaluate business rules, while manual and exploratory UI tests examine visible behavior and unexpected conditions. Applying the established Test Execution practices, participants record outcomes and execution context and investigate unexpected results before determining whether a defect, testware problem, or environmental limitation caused the observation.

!!! example "Performing system testing for an online shop"

    The team reuses the established discount execution example, TC-DISC-01, which evaluates a €100 eligible merchandise subtotal with a 10% discount. The initial result of €95 is reproduced against Build A, followed by confirmation against Build B after correction. The following extract from the existing Test Execution Records preserves all three attempts. For this example, the results contribute to system testing only if the evaluated build contains the integrated functionality required by the test objective. The build labels in this discount scenario are separate from the shopping cart development sequence discussed later.

    | Execution ID | Test case ID | System build | Expected result | Actual result | Execution status | Related defect |
    | ------------ | ------------ | ------------ | --------------- | ------------- | ---------------- | -------------- |
    | `RUN-001`    | `TC-DISC-01` | Build A      | €90             | €95           | Failed           | `DEF-001`      |
    | `RUN-002`    | `TC-DISC-01` | Build A      | €90             | €95           | Failed           | `DEF-001`      |
    | `RUN-003`    | `TC-DISC-01` | Build B      | €90             | €90           | Passed           | `DEF-001`      |

    The reproduced failure extends the supporting evidence for DEF-001 in the Defect Register, while RUN-003 is associated with its Defect Resolution and Verification records. The successful confirmation demonstrates corrected behavior under the evaluated conditions but does not independently establish formal defect closure or broader discount coverage. Relevant regression tests may address eligibility, minimum purchase thresholds, cart totals, checkout calculations, and order processing.

The confirmation and regression results are retained in the execution history and linked to the applicable defects and test basis. The following section examines how this evidence is evaluated against the broader system testing objectives.

## Evaluating System Testing Results

Applying [Test Monitoring, Control, and Completion](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), teams evaluate system testing evidence throughout execution against the specified requirements, coverage objectives, product risks, and applicable criteria. Intermediate evaluations may reveal failures, coverage gaps, or environmental limitations requiring changes to subsequent testing activities.

| Evaluation consideration | Assessment focus                                                                                                      |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Testing objectives       | Determine the extent to which the established system testing objectives have been achieved.                           |
| Test execution results   | Evaluate passed, failed, blocked, and unexecuted tests in relation to their objectives and priorities.                |
| Test coverage            | Determine which requirements, system capabilities, workflows, and quality characteristics have been evaluated.        |
| Outstanding defects      | Assess the significance of unresolved defects and their potential effects on integrated system behavior.              |
| Change-related testing   | Evaluate the results and sufficiency of confirmation and regression testing following system changes.                 |
| Remaining product risks  | Assess the potential consequences of known deficiencies and insufficiently evaluated system behavior.                 |
| Testing limitations      | Consider environmental differences, unavailable dependencies, restricted test data, and other evaluation constraints. |
| Exit criteria            | Determine whether the established conditions for completing system testing have been satisfied.                       |

The significance of individual execution results depends on the requirements and risks addressed by the corresponding tests. A failed test concerning payment recovery or data consistency may have greater implications for system quality than several failures involving less critical functionality. Similarly, a high proportion of passed tests does not necessarily establish sufficient coverage if important requirements, workflows, or operating conditions remain unevaluated.

Applying the principles discussed in [Test Monitoring, Control, and Completion on Test Coverage](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage), the team examines the relationship between the test basis, test conditions, test cases, and execution results. This enables distinctions to be made between requirements for which tests have been designed, requirements that have been exercised, and requirements for which the available results provide evidence of satisfactory behavior. These distinctions are particularly important when system testing involves several related capabilities, as successful evaluation of individual operations does not necessarily establish correct behavior across complete workflows.

!!! example "Evaluating system testing results for an online shop"

    Continuing the online shop example, the team evaluates the three previously recorded attempts of TC-DISC-01. The two failures against Build A preserve the history of DEF-001, while RUN-003 provides confirmation evidence against Build B. Applying the counting conventions established in Test Execution Metrics, the three attempts represent one distinct executed case. For this five case illustrative selection, the available records support the following measurements.

    | Metric                                               | Calculation                                  | Result |
    | ---------------------------------------------------- | -------------------------------------------- | ------ |
    | Selected test cases                                  | Count of selected cases                      | 5      |
    | Recorded attempts                                    | Count of execution records                   | 3      |
    | Distinct executed cases                              | Count of cases with Passed or Failed results | 1      |
    | Recorded execution progress                          | 1 / 5 × 100                                  | 20%    |
    | Latest recorded pass percentage among executed cases | 1 / 1 × 100                                  | 100%   |
    | Cases without a result in the extract                | 5 − 1                                        | 4      |

    These measurements summarize the available extract across builds, not the execution status of a single release candidate. The four cases without results cannot be classified as Not Run or Blocked without checking their execution and readiness records. The latest recorded pass percentage does not represent requirement coverage or release readiness.

    The team therefore evaluates the five selected cases using a consolidated view of the available execution evidence.

    | Test case ID | Evaluation area                  | Available evidence                                      | Assessment                      |
    | ------------ | -------------------------------- | ------------------------------------------------------- | ------------------------------- |
    | `TC-DISC-01` | Promotional discount calculation | Successful confirmation test against Build B.           | Expected behavior demonstrated. |
    | `TC-SYS-01`  | Complete purchasing workflow     | No execution result established in the current extract. | Insufficient evidence.          |
    | `TC-SYS-02`  | Discount consistency             | No execution result established in the current extract. | Insufficient evidence.          |
    | `TC-SYS-03`  | Stock restriction handling       | No execution result established in the current extract. | Insufficient evidence.          |
    | `TC-SYS-04`  | Payment recovery                 | No execution result established in the current extract. | Insufficient evidence.          |

    The absence of results for the other cases indicates insufficient evidence rather than incorrect functionality. The confirmation result alone does not demonstrate discount consistency throughout the purchasing process.

Evidence must also be evaluated against the versions and configurations used during execution. Earlier results may remain applicable following impact analysis, but changes to shared rules, interfaces, configurations, or dependencies may require further testing. Applying [Risk Management](../../../test_managment/risk_management/risk_management.md), the team distinguishes known deficiencies from uncertainty arising from incomplete evaluations. For example, successful recovery against a simulated payment service does not resolve uncertainty about the actual external integration.

!!! example "Evaluating outstanding system testing findings and limitations"

    In addition to reviewing the promotional discount execution results, the online shop team considers the outstanding evaluations and environmental limitations affecting the planned system testing activities. In particular, the unavailable external payment testing environment restricts the evaluation of payment recovery behavior under the intended integration conditions.

    The following consolidated view relates outstanding findings to their recommended actions. Detailed records remain in their respective work products.

    | Reference                | Evaluation consideration                          | Implications for system testing                                                                                       | Recommended action                                                            |
    | ------------------------ | ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
    | `DEF-001`                | Corrected promotional discount behavior.          | The correction has been successfully evaluated under the conditions of `TC-DISC-01`.                                  | Evaluate relevant regression results and complete defect verification.        |
    | `TC-SYS-01`, `TC-SYS-02` | Purchasing workflow and discount consistency.     | The available extract does not establish correct behavior throughout the purchasing process.                          | Obtain and evaluate the relevant system test execution results.               |
    | `TC-SYS-03`              | Stock restriction handling.                       | Correct system-level rejection and presentation behavior have not been established by the available evidence.         | Obtain and evaluate the relevant system test execution results.               |
    | `R-04`                   | Unavailable external payment testing environment. | Required evaluations involving the actual external payment service cannot be completed under the intended conditions. | Restore the required environment and perform the dependent tests.             |
    | `R-01`                   | Duplicate charges during payment recovery.        | Insufficient evidence remains concerning recovery behavior under actual external integration conditions.              | Complete the outstanding evaluations and reassess the remaining product risk. |

    Independent system testing may continue while the environmental impediment is addressed. The available evidence does not establish satisfaction of all system testing objectives or exit criteria, so the team retains the outstanding evaluations in the monitoring and control records.

The consolidated evaluation is communicated through the existing Test Progress Report during ongoing activities or the Test Completion Report when a defined testing scope is concluded. Applying the established reporting practices avoids independently maintaining the same execution, defect, coverage, and risk information in a separate system testing report. Completion against agreed exit criteria does not establish the absence of defects, and the evidence may support acceptance and release decisions without replacing those evaluations.

The timing and frequency of these evaluations depend on how development and delivery activities are organized. The following section examines system testing across different software development approaches.

## System Testing Across Development Approaches

The development approaches established in the software development lifecycle chapters influence when integrated test objects become available and how system testing is organized. Preparation can begin before executable software becomes available, regardless of the development approach. The following table distinguishes the implications for system testing.

| Development approach    | Organization of system testing                                                  | Evaluation focus                                                                     |
| ----------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Sequential development  | System testing is commonly organized as a distinct testing stage.               | Overall behavior and quality characteristics of the integrated system.               |
| Iterative development   | System testing is repeated as existing functionality is refined.                | Modified behavior, corrected defects, improvements, and regression risks.            |
| Incremental development | System testing progressively expands as additional capabilities are integrated. | Newly introduced functionality and its combined behavior with existing capabilities. |
| Agile development       | System testing is integrated into ongoing development and delivery activities.  | Continuous evaluation of evolving system behavior and quality characteristics.       |

These arrangements are not mutually exclusive. For example, an Agile team may develop functionality incrementally, refine it through successive iterations, and conduct a broader system testing evaluation before a major release. The need for additional evaluations depends on the system requirements, product risks, available evidence, and intended delivery conditions rather than solely on the development approach.

!!! example "Organizing system testing throughout online shop development"

    Continuing the online shop example established in the discussion of iterative, incremental, and Agile development, the team introduces shopping cart and checkout functionality through successive builds. As the system evolves, the scope of possible system-level evaluations expands according to the availability of integrated capabilities.

    | Development stage                 | Testing focus                                                                          | Implications for system testing                                                                    |
    | --------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
    | Build A (shopping cart service)   | Evaluate cart calculations and stock restrictions through the service API.             | Component or component integration evidence, depending on the test object.                         |
    | Build B (refined cart service)    | Confirm DEF-CART-01 and evaluate related service behavior.                             | Reuse relevant service tests without claiming complete system coverage.                            |
    | Build C (shopping cart interface) | Evaluate visible cart behavior and interactions with supporting layers.                | System testing of the integrated cart capability becomes possible if it is within the defined SUT. |
    | Build D (integrated checkout)     | Evaluate cart transfer and consistency of purchasing information.                      | Extend system coverage to the integrated checkout workflow.                                        |
    | Release candidate                 | Evaluate complete purchasing workflows, recovery and relevant quality characteristics. | Consolidate applicable evidence and address outstanding system objectives.                         |

    The service tests in Builds A and B provide evidence for subsequent system testing, but their classification depends on the test object and objectives. Build C makes customer facing behavior observable, while Build D introduces interactions that require additional test conditions and coverage. The team retains the earlier execution history and selects applicable tests for subsequent builds rather than treating every earlier result as evidence for the current integrated system.

Applying the practices established in [Build and Change-Related Testing](../../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md), teams select confirmation and regression tests according to the changes and associated risks. Automated system tests can support continuous integration and delivery, but execution frequency also depends on cost, environment readiness, and the stability of the functionality. For example, focused API regression tests may run frequently, while complete purchasing workflows and resource intensive performance evaluations require suitable integrated builds and environments. Traceability to the evaluated versions supports decisions about reusing earlier evidence.

System testing contributes to confidence in the integrated system, but evidence of conformity to specified requirements does not independently establish suitability for intended use. The next test level, acceptance testing, addresses the stakeholder needs and conditions governing acceptance.
