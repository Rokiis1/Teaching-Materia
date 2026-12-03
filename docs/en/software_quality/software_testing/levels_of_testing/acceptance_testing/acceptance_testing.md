# Acceptance Testing

## Table of Contents: Acceptance Testing

- [Acceptance Testing in Software Testing](#acceptance-testing-in-software-testing)
- [Types of Acceptance Testing](#types-of-acceptance-testing)
- [Roles and Responsibilities](#roles-and-responsibilities)
- [Preparing and Performing Acceptance Testing](#preparing-and-performing-acceptance-testing)
- [Evaluating Acceptance Results and Making Acceptance Decisions](#evaluating-acceptance-results-and-making-acceptance-decisions)
- [Acceptance Testing Across Development Approaches](#acceptance-testing-across-development-approaches)

**Acceptance Testing** examines the purpose and forms of acceptance testing, the responsibilities of participating stakeholders, and the preparation and performance of acceptance evaluations. The chapter then considers how testing evidence supports acceptance decisions and how acceptance testing is organized across development approaches.

## Acceptance Testing in Software Testing

**Acceptance testing** is a test level that focuses on validation and demonstrating whether a system satisfies stakeholder needs and is suitable for its intended use. It ideally involves intended users or other stakeholders whose needs and obligations govern acceptance **(ISTQB, 2024, Section 2.2.1)**. While system testing evaluates the overall behavior and quality characteristics of the system, acceptance testing emphasizes the suitability of that behavior for intended business, user, and operational activities. The two levels may evaluate the same functionality, but successful system testing does not independently establish acceptance.

![Acceptance testing focus](./assets/images/acceptance_testing_focus.png)

The scope and test basis depend on the intended use of the system and the conditions governing acceptance, as summarized in the following table.

| Characteristic                   | Description                                                                                                |
| -------------------------------- | -----------------------------------------------------------------------------------------------------------|
| **Test objectives**              | Validate suitability for intended use and evaluate whether relevant acceptance requirements are satisfied. |
| **Test objects**                 | Systems, product increments, integrated capabilities, and supporting operational procedures.               |
| **Test basis**                   | Business and user requirements, acceptance criteria, business processes, contracts, and regulations.       |
| **Typical defects and failures** | Unsupported business processes, unmet user requirements, operational limitations, and noncompliance.       |
| **Testing approaches**           | Evaluation through representative business, usage, and operational scenarios.                              |
| **Responsibilities**             | Intended users and other relevant stakeholders, supported by testers, developers, and specialists.         |

Acceptance testing may reveal defects in the implemented functionality, but it may also identify limitations resulting from incomplete or inadequately defined requirements. Consequently, a system may behave according to its technical specifications while failing to adequately support the activities for which it is intended.

!!! example "Evaluating the suitability of an online shop for its intended use"

    During system testing of the online shop, testers evaluate individual capabilities and broader functional scenarios, including product selection, shopping cart management, checkout, payment processing, and order confirmation, against the specified requirements, whereas during acceptance testing, business representatives and representative customers evaluate whether these capabilities collectively support the intended purchasing process. For example, although customers may be able to successfully complete a purchase, their evaluation may reveal that the available delivery information is insufficient for making an informed purchasing decision. If the system behaves according to the existing specifications, this finding may indicate an unmet stakeholder need rather than an implementation defect against an established requirement.

Since acceptance may also depend on operational readiness, contractual obligations, regulatory requirements, and feedback obtained under realistic usage conditions, the following section examines the different **types of acceptance testing** used to address these objectives.

## Types of Acceptance Testing

Acceptance testing can take different forms according to the conditions governing acceptance. These include **User Acceptance Testing (UAT)**, **Operational Acceptance Testing (OAT)**, **contractual acceptance testing**, **regulatory acceptance testing**, **alpha testing**, and **beta testing** **(ISTQB, 2024, Section 2.2.1)**. Their principal objectives and evaluation perspectives are summarized below.

| Type of acceptance testing            | Primary objective                                                         | Evaluation focus                                                                                      |
| --------------------------------------| --------------------------------------------------------------------------| ------------------------------------------------------------------------------------------------------|
| User Acceptance Testing (UAT)         | Validate that the system satisfies user and business needs.               | Business processes, user activities, workflows, and agreed acceptance criteria.                       |
| Operational Acceptance Testing (OAT)  | Evaluate readiness for operation in the intended environment.             | Deployment, monitoring, backup and restoration, recovery, maintenance, and operational procedures.    |
| Contractual acceptance testing        | Evaluate fulfillment of contractual acceptance conditions.                | Contractually agreed functionality, quality characteristics, service levels, and obligations.         |
| Regulatory acceptance testing         | Evaluate compliance with applicable regulatory requirements.              | Applicable laws, regulations, mandatory standards, and required compliance evidence.                  |
| Alpha testing                         | Obtain feedback from representative users under controlled conditions.    | Product behavior, usability, suitability for intended use, and previously unidentified problems.      |
| Beta testing                          | Obtain feedback from users under realistic conditions of use.             | Product behavior across actual usage scenarios, environments, and user configurations.                |

UAT and OAT may both require representative data and production-like environments, but their environmental and participant requirements differ according to the evaluation objectives. Contractual and regulatory acceptance may additionally require prescribed procedures, independent evaluation, documented evidence, or formal approval. Alpha testing typically takes place in an environment controlled by the developing organization, with representative users or other independent participants, whereas beta testing involves external users evaluating the product in their own or otherwise representative environments. These arrangements allow different usage patterns and operating conditions to be explored.

!!! example "Applying different forms of acceptance testing to an online shop"

    Before introducing an updated version of the online shop containing shopping cart, checkout, and payment functionality, the team considers which forms of acceptance testing are relevant to the intended release.

    | Type of acceptance testing           | Example application                                                                                                                                              |
    | ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | User Acceptance Testing (UAT)        | Representative customers and business representatives evaluate whether the complete purchasing process supports intended customer activities and business needs. |
    | Operational Acceptance Testing (OAT) | Operational personnel evaluate whether the online shop can be deployed, monitored, restored, and recovered following operational disruptions.                    |
    | Contractual acceptance testing       | Relevant stakeholders evaluate whether the online shop satisfies functionality and service level conditions established in the applicable delivery contract.     |
    | Regulatory acceptance testing        | Relevant specialists evaluate compliance with applicable requirements concerning personal data protection, accessibility, and consumer protection.               |
    | Alpha testing                        | Selected representative users evaluate the updated shopping and checkout functionality in a controlled environment before broader external availability.         |
    | Beta testing                         | A selected group of external users evaluates the updated online shop using their own devices, browsers, and realistic purchasing scenarios.                      |

    The applicability of these forms depends on the acceptance requirements established for the online shop. For example, if the system is being developed internally without specific contractual acceptance conditions, a separate contractual acceptance testing activity may not be necessary. Similarly, alpha and beta testing may be selected when additional user feedback is valuable before broader product availability. When several forms are applicable, individual evaluations may contribute to more than one form of acceptance testing. For example, evaluating the accessibility of the checkout interface may provide evidence concerning user needs, contractual obligations, and applicable regulatory requirements. However, the extent of the evaluation and the evidence required may differ according to the particular acceptance conditions.

Rather than following a mandatory sequence, teams select and combine relevant forms of acceptance testing according to stakeholder needs, product risks, and applicable obligations. These considerations also determine the knowledge, expertise, and authority required of participants, as examined in the following section on **roles and responsibilities**.

## Roles and Responsibilities

Acceptance testing requires participants with knowledge of the intended business processes, user activities, operational conditions, or applicable contractual and regulatory obligations. Their responsibilities may include establishing acceptance requirements, preparing and performing evaluations, investigating findings, and making or supporting acceptance decisions.

| Role                                  | Responsibilities in acceptance testing                                                                                                            |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------|
| End users and customers               | Evaluate whether the system supports intended user activities, needs, and realistic usage scenarios.                                              |
| Business stakeholders                 | Establish or approve business requirements and acceptance criteria, evaluate support for business processes, and assess business implications.    |
| Product owners                        | Represent product objectives and stakeholder needs, clarify expected behavior, and prioritize changes arising from acceptance testing.            |
| Operational personnel                 | Evaluate deployment, monitoring, maintenance, recovery, and other conditions required for successful system operation.                            |
| Contractual representatives           | Evaluate whether contractual acceptance conditions and agreed obligations have been satisfied.                                                    |
| Regulatory and compliance specialists | Evaluate applicable compliance requirements and the adequacy of supporting evidence.                                                              |
| Software testers and test managers    | Support planning, test design, test preparation, execution coordination, results reporting, and evaluation of testing limitations.                |
| Developers                            | Provide technical support, investigate unexpected behavior, correct defects, and assist with preparing the system for subsequent evaluation.      |
| Authorized decision-makers            | Evaluate available acceptance evidence and remaining risks and make acceptance decisions within their assigned authority.                         |

These roles describe responsibilities rather than mandatory organizational positions. A product owner may also act as a business representative, while operational personnel may prepare and execute operational acceptance tests. Applying the whole team approach discussed in [Fundamentals of Testing Level 1 on Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), testers contribute test design, coverage evaluation, and reporting expertise while stakeholders contribute knowledge of intended use. Authority to approve business, operational, contractual, or regulatory acceptance may nevertheless belong to different designated participants.

!!! example "Assigning acceptance testing responsibilities for an online shop"

    Continuing the online shop example, the team prepares to evaluate the shopping cart, checkout, and payment functionality before its intended release. Responsibilities are distributed according to the knowledge, expertise, and authority required to evaluate the relevant acceptance conditions.

    | Participant               | Assigned responsibilities                                                                                            |
    | ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
    | Representative customers  | Perform realistic purchasing scenarios and evaluate the suitability of the shopping cart and checkout workflows.     |
    | Business representative   | Evaluate whether the purchasing process supports established sales and order processing requirements.                |
    | Product owner             | Clarify expected behavior and prioritize corrections or improvements identified during acceptance testing.           |
    | Operational personnel     | Evaluate deployment readiness, monitoring, backup and restoration, and operational recovery procedures.              |
    | Software testers          | Prepare acceptance test scenarios and data, support participating stakeholders, and consolidate execution results.   |
    | Development team          | Investigate reported problems, implement corrections, and provide technical support during subsequent evaluations.   |
    | Test manager              | Coordinate acceptance testing activities, monitor progress, and communicate results, risks, and testing limitations. |
    | Business acceptance owner | Evaluate the available evidence and determine whether the established business acceptance conditions are satisfied.  |

    For example, if representative customers identify difficulties completing the checkout process, software testers may help reproduce and document the observed behavior, while the business representative evaluates its significance to the intended purchasing process. The product owner considers the priority of the required changes, and the development team investigates and implements the appropriate corrections. The resulting evidence supports the business acceptance owner's evaluation without transferring responsibility for the acceptance decision to the testing or development team.

Once the relevant participants and their responsibilities have been established, the team can determine the acceptance conditions to evaluate and the arrangements required to obtain reliable evidence. The following section examines how these considerations are addressed during preparation and execution.

## Preparing and Performing Acceptance Testing

The test activities established in [Fundamentals of Testing Level 1 on Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) also apply to acceptance testing. Applying [Test Planning](../../../test_managment/test_planning/test_planning.md), teams establish the acceptance objectives, scope, responsibilities, resources, and applicable entry and exit criteria. The selected forms of acceptance testing determine the required participants, environments, and evidence. For example, UAT may require representative customers and realistic purchasing scenarios, whereas OAT may require operational personnel and controlled conditions for evaluating recovery.

During test analysis and design, acceptance requirements are translated into test conditions and test cases using the practices established in [Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md). Acceptance tests may address complete business processes, alternative workflows, unsuccessful operations, and recovery from disruptions. Existing testware and evidence from other test levels can be reused where they address the same acceptance objectives under suitable conditions. Additional evaluations are needed where stakeholder perspectives, operational conditions, or acceptance requirements are not adequately covered.

!!! example "Preparing acceptance testing for an online shop"

    CContinuing the online shop example, the team prepares user acceptance testing for the purchasing process and operational acceptance testing for the supporting system operation. To evaluate whether the implemented shopping cart, checkout, payment, and order processing capabilities adequately support these activities, the team establishes the arrangements specific to UAT and OAT within the existing **Test Plan**, as illustrated in the following extract.

    | Planning element            | Established arrangements                                                                                           |
    | --------------------------- | ------------------------------------------------------------------------------------------------------------------ |
    | Test objectives             | Evaluate the suitability of the purchasing process and the operational readiness of the online shop.               |
    | Testing scope               | Product selection, shopping cart management, checkout, payment, order processing, and operational recovery.        |
    | Forms of acceptance testing | User Acceptance Testing (UAT) and Operational Acceptance Testing (OAT).                                            |
    | Participants                | Representative customers, business representatives, operational personnel, and supporting test professionals.      |
    | Test environment            | Production-like environment with the required online shop components and supporting services.                      |
    | Test data                   | Representative customer accounts, products, stock quantities, prices, delivery information, and test payment data. |
    | Entry criteria              | Designated build, applicable environment, testware, and participants available for each selected test activity.    |
    | Exit criteria               | Required acceptance tests executed, findings documented, and remaining limitations evaluated.                      |
    | Reporting                   | Acceptance test execution results, identified defects, stakeholder feedback, and testing limitations.              |

    Based on the acceptance requirements, the team establishes the following test conditions within the existing test analysis records. The identifiers in this extract are introduced for the acceptance example and are not additional approved requirements.

    | Test condition ID | Test condition                                                | Test basis                                     |
    | ----------------- | ------------------------------------------------------------- | ---------------------------------------------- |
    | COND-AT-01        | Completion of a representative purchase.                      | Purchasing and order confirmation requirements |
    | COND-AT-02        | Modification of cart quantities and totals.                   | Shopping cart requirements                     |
    | COND-AT-03        | Customer information when stock restrictions apply.           | AC-CART-03                                     |
    | COND-AT-04        | Recovery from an uncertain payment without duplicate charges. | Payment recovery requirements                  |
    | COND-AT-05        | Restoration of required system data.                          | Agreed recovery requirements                   |
    | COND-AT-06        | Detection and communication of an operational disruption.     | Operational monitoring requirements            |

    Using these conditions, the team derives selected acceptance test cases and maintains them in the existing **Test Case Specification**, preserving their relationships with the test conditions through the established traceability records. The following extract summarizes the resulting cases.

    | Test case ID | Test condition ID | Acceptance testing type | Test scenario                          | Expected outcome                                                                                                                     |
    | ------------ | ----------------- | ----------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
    | `AT-UAT-01`  | `COND-AT-01`      | UAT                     | Complete a purchase.                   | The customer completes a purchase using the available test payment arrangement and receives accurate order confirmation information. |
    | `AT-UAT-02`  | `COND-AT-02`      | UAT                     | Modify the shopping cart.              | The customer can modify product quantities and review the resulting cart contents and totals.                                        |
    | `AT-UAT-03`  | `COND-AT-03`      | UAT                     | Attempt to purchase unavailable stock. | The customer is informed of the restriction and can adjust the purchase accordingly.                                                 |
    | `AT-UAT-04`  | `COND-AT-04`      | UAT                     | Recover from an uncertain payment.     | The customer receives appropriate information, and recovery does not result in duplicate charges.                                    |
    | `AT-OAT-01`  | `COND-AT-05`      | OAT                     | Restore the system from a backup.      | Required system data is restored in accordance with the agreed recovery requirements.                                                |
    | `AT-OAT-02`  | `COND-AT-06`      | OAT                     | Detect an operational disruption.      | The disruption is detected and communicated through the established operational monitoring arrangements.                             |

    Before execution, the team supplements these summarized test cases with preconditions, test data, execution instructions, detailed expected results, and traceability references. The recovery and monitoring requirements must be established before the corresponding operational tests can be fully specified.

Test implementation prepares the testware, access permissions, supporting services, and representative environments needed for execution. Differences between test and intended operational conditions should be documented where they affect the applicability of the evidence. During execution, participants perform the prepared scenarios and compare observed outcomes with expectations, supplemented where appropriate by exploratory evaluation and stakeholder feedback. Testers provide support without concealing difficulties that participants might encounter during actual use.

!!! example "Performing acceptance testing for an online shop"

    For this example, the team evaluates a designated checkout build before the correction of DEF-CART-02 assumed in the later iterative development example. A simulated payment arrangement supports the ordinary purchasing scenario, but the external payment test environment required for recovery testing remains unavailable. The applicable entry criteria are evaluated separately for each test activity, allowing independent tests to proceed while dependent tests remain blocked.

    The team maintains the performed and attempted tests in the existing **Test Execution Records**, associating each execution with its test case and evaluated build. The following extract presents the outcomes recorded at this evaluation point.

    | Execution ID | Test case ID | Actual result                                                                                                    | Execution status | Related finding |
    | ------------ | ------------ | ---------------------------------------------------------------------------------------------------------------- | ---------------- | --------------- |
    | `RUN-AT-01`  | `AT-UAT-01`  | The purchase is completed using simulated payment, and the order confirmation contains the expected information. | Passed           | Not applicable  |
    | `RUN-AT-02`  | `AT-UAT-02`  | Product quantities can be modified, and the cart contents and totals are updated correctly.                      | Passed           | `FB-AT-01`      |
    | `RUN-AT-03`  | `AT-UAT-03`  | The unavailable quantity is rejected, but the customer receives no explanatory message.                          | Failed           | `DEF-CART-02`   |
    | `RUN-AT-04`  | `AT-UAT-04`  | The required external payment testing environment is unavailable.                                                | Blocked          | `IMP-CHK-01`    |
    | `RUN-AT-06`  | `AT-OAT-02`  | The simulated operational disruption is detected, and the designated personnel receive an alert.                 | Passed           | Not applicable  |

    While `AT-OAT-01` remains in the planned test set with a Not Run status because no execution attempt has occurred, the blocked payment recovery attempt is associated with `IMP-CHK-01` in the existing monitoring and control records. Neither status establishes whether the corresponding acceptance condition is satisfied.

    During AT-UAT-02, customers express a preference for direct quantity entry. The test passes because the available controls satisfy the established expected outcome, while the improvement opportunity is recorded as FB-AT-01 and associated with the existing quantity management backlog item US-CART-03 for refinement. This example assumes that quantity adjustment controls are available but direct entry is not yet implemented. In contrast to this improvement opportunity, the failed result of AT-UAT-03 is associated with DEF-CART-02 through the Defect Traceability and Defect Reporting Details worksheets of the Defect Register. The original defect record is retained, and the additional observation and execution reference extend its supporting evidence rather than create a duplicate defect.

When corrections or intentional changes are introduced, the team selects relevant confirmation and regression tests and preserves the resulting execution history. The following section examines how the recorded outcomes and associated findings are evaluated against the conditions governing acceptance.

## Evaluating Acceptance Results and Making Acceptance Decisions

Applying the principles discussed in [Test Monitoring, Control, and Completion](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), teams consolidate acceptance evidence in relation to the agreed acceptance conditions. The evaluation emphasizes the significance of findings to intended users, business activities, operational readiness, and applicable obligations rather than relying solely on execution status distributions.

| Evaluation consideration   | Assessment focus                                                                                                     |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------|
| Acceptance requirements    | Determine which acceptance requirements have been satisfied and which remain unsatisfied or insufficiently evaluated.|
| Test execution results     | Evaluate passed, failed, blocked, and unexecuted acceptance tests in relation to the acceptance objectives.          |
| Acceptance test coverage   | Determine whether relevant business processes, usage scenarios, and other acceptance conditions have been evaluated. |
| Outstanding defects        | Assess the significance of unresolved defects to the intended use and operation of the system.                       |
| Stakeholder feedback       | Evaluate unmet needs, workflow limitations, and improvement opportunities identified during acceptance testing.      |
| Remaining risks            | Assess the potential consequences of accepting the system with known limitations or insufficient evidence.           |
| Testing limitations        | Consider environmental differences, unavailable dependencies, restricted test data, and other evaluation constraints.|
| Required approvals         | Determine whether the necessary business, operational, contractual, or regulatory approvals have been obtained.      |

The significance of these considerations depends on the conditions governing acceptance. For example, an unresolved defect affecting an essential business process may prevent acceptance even when most acceptance tests have passed, whereas a minor usability improvement may be deferred without preventing acceptance if the established requirements remain satisfied. Similarly, a blocked or unexecuted test does not demonstrate that the corresponding requirement has failed, but it may prevent stakeholders from establishing sufficient confidence that the requirement has been satisfied.

The consolidated evaluation may be presented within the existing **Test Completion Report**, with acceptance specific results, outstanding findings, remaining risks, and recommendations derived from the associated records. A separate acceptance report may be produced when required by the governing acceptance arrangements, without independently maintaining the underlying information.

!!! example "Evaluating acceptance testing results for an online shop"

    Continuing the online shop example, the team consolidates the results obtained through user acceptance testing and operational acceptance testing. The evaluation is based on the six acceptance test cases established in the preceding section and the associated execution results, stakeholder feedback, and testing limitations. The following **test execution status distribution** provides the foundation for calculating metrics for the selected acceptance test set.

    | Execution status | UAT | OAT | Total |
    | ---------------- | --- | --- | ----- |
    | Passed           | 2   | 1   | 3     |
    | Failed           | 1   | 0   | 1     |
    | Blocked          | 1   | 0   | 1     |
    | Not Run          | 0   | 1   | 1     |
    | Total            | 4   | 2   | 6     |

    Applying the counting convention established in Test Execution Metrics, four of the six planned cases count as executed because their current statuses are Passed or Failed. The blocked attempt remains separate from the executed case count, while the unattempted case remains Not Run. The measurements are derived from the planned test set and execution records rather than maintained as independent results.

    | Metric             | Calculation | Result |
    | ------------------ | ----------- | ------ |
    | Execution progress | 4 / 6 × 100 | 66.7%  |
    | Pass percentage    | 3 / 4 × 100 | 75%    |
    | Fail percentage    | 1 / 4 × 100 | 25%    |
    | Blocked percentage | 1 / 6 × 100 | 16.7%  |
    | Not Run percentage | 1 / 6 × 100 | 16.7%  |

    Since these measurements describe the selected test set rather than the proportion of acceptance requirements satisfied, the team evaluates the evidence against the particular acceptance conditions and presents the resulting assessments in the **Test Completion Report**, as illustrated below.

    | Acceptance area            | Supporting evidence      | Evaluation finding                                                                           | Assessment      |
    | -------------------------- | ------------------------ | -------------------------------------------------------------------------------------------- | --------------- |
    | Purchasing process         | `AT-UAT-01`, `RUN-AT-01` | The purchase succeeds with simulated payment and accurate order confirmation information.    | Satisfied       |
    | Shopping cart management   | `AT-UAT-02`, `RUN-AT-02` | Product quantities, cart contents, and totals are updated correctly.                         | Satisfied       |
    | Stock restriction handling | `AT-UAT-03`, `RUN-AT-03` | Unavailable quantities are rejected, but the required explanatory message is not displayed.  | Not satisfied   |
    | Payment recovery           | `AT-UAT-04`, `RUN-AT-04` | The external payment testing environment is unavailable, preventing the required evaluation. | Not established |
    | Backup and restoration     | `AT-OAT-01`              | The planned backup restoration test has not yet been executed.                               | Not established |
    | Operational monitoring     | `AT-OAT-02`, `RUN-AT-06` | The simulated disruption is detected, and the designated personnel receive an alert.         | Satisfied       |

    The assessments apply only to the selected acceptance conditions and evaluated arrangements. In particular, successful purchasing with simulated payment does not establish successful processing through the actual external service. Similarly, the successful operational monitoring test provides evidence about the evaluated disruption scenario but does not independently establish that all operational monitoring requirements have been satisfied.

    To determine what further work is required before an acceptance decision can be supported, the team supplements these assessments with the **outstanding findings and recommended actions** derived from the associated records.

    | Finding reference | Outstanding finding                                | Implications for acceptance                                                                      | Recommended action                                                  |
    | ----------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
    | `DEF-CART-02`     | Missing explanatory message for unavailable stock. | An established acceptance requirement concerning stock restriction handling is not satisfied.    | Correct the defect and perform confirmation and regression testing. |
    | `FB-AT-01`        | Preference for direct product quantity entry.      | An improvement opportunity has been identified, although the evaluated requirement is satisfied. | Evaluate and prioritize the improvement separately.                 |
    | `IMP-CHK-01`      | External payment testing environment unavailable.  | Insufficient evidence is available concerning payment recovery and duplicate charge prevention.  | Restore the environment and execute `AT-UAT-04`.                    |
    | `AT-OAT-01`       | Backup restoration test not executed.              | The required restoration capability has not yet been demonstrated.                               | Execute the planned operational acceptance test.                    |

    Based on the available evidence, the team recommends postponing overall acceptance until the required stock restriction behavior has been corrected and the outstanding payment recovery and backup restoration evaluations have been completed. The usability improvement recorded in `FB-AT-01` may be considered separately because it does not represent a failure to satisfy the currently established acceptance requirement.

The recommendation resulting from acceptance testing provides input to the acceptance decision, but it does not replace the authority of the stakeholders responsible for making that decision. Depending on the organizational context and the conditions governing acceptance, different outcomes may be possible.

| Acceptance decision    | Description                                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Acceptance             | The relevant acceptance conditions are satisfied, and any remaining limitations or risks are considered acceptable. |
| Conditional acceptance | The system is accepted subject to explicitly agreed conditions, restrictions, or outstanding actions.               |
| Deferred acceptance    | The decision is postponed until additional evidence, corrections, evaluations, or approvals become available.       |
| Rejection              | The system is not accepted because the available evidence demonstrates unacceptable deficiencies or risks.          |

These outcomes represent possible acceptance decisions rather than a mandatory set of statuses. Conditional acceptance is appropriate only when the governing arrangements permit it and the responsible stakeholders possess the necessary authority, since mandatory contractual or regulatory requirements cannot be disregarded through an internal decision. When considering unresolved defects or incomplete evaluations, applying the principles discussed in [Risk Management](../../../test_managment/risk_management/risk_management.md) helps stakeholders assess the potential consequences of accepting the system under the available conditions. Any agreed restrictions, outstanding actions, responsibilities, and conditions requiring further evaluation should be documented to ensure that the basis and implications of the decision remain understandable.

!!! example "Recording an acceptance decision for an online shop"

    Following the evaluation presented in the Test Completion Report, the business acceptance owner and the responsible operational representative review the available evidence and the recommendation provided by the testing team. For this example, the agreed acceptance conditions require successful evaluation of stock restriction handling, payment recovery, and backup restoration before overall acceptance can be granted. The resulting decision is documented in the **Acceptance Decision Record**, as illustrated in the following extract.

    | Decision element         | Recorded information                                                                                                         |
    | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------- |
    | Decision ID              | `ADR-01`                                                                                                                     |
    | System under evaluation  | Online Shop designated checkout build before correction of DEF-CART-02.                                                      |
    | Decision scope           | Business and operational acceptance of the planned online shop release.                                                      |
    | Decision makers          | Business acceptance owner and responsible operational representative.                                                        |
    | Supporting evidence      | Test Completion Report and associated execution results, defect records, and stakeholder feedback.                           |
    | Acceptance decision      | Deferred acceptance.                                                                                                         |
    | Decision basis           | An acceptance requirement remains unsatisfied, and required payment recovery and backup restoration evidence is unavailable. |
    | Required corrective work | Resolve `DEF-CART-02` and perform the relevant confirmation and regression testing.                                          |
    | Required evaluation      | Execute `AT-UAT-04` and `AT-OAT-01` under the required conditions.                                                           |
    | Improvement opportunity  | Evaluate and prioritize `FB-AT-01` separately from the outstanding acceptance requirements.                                  |
    | Subsequent review        | Reassess acceptance after the required actions have been completed and the resulting evidence has been evaluated.            |

    Rather than rejecting the online shop, the decision postpones overall acceptance until the outstanding conditions have been addressed. Retaining it as a distinct authorized record associated with the Test Completion Report allows subsequent evaluations to support a new decision without replacing the original decision or its basis.

Acceptance decisions should also be distinguished from broader release decisions. Although acceptance testing may establish that the system satisfies relevant stakeholder needs and acceptance requirements, releasing the system may depend on additional technical, organizational, operational, or delivery conditions. Completing the planned acceptance testing activities likewise does not establish that acceptance has been granted. The following section examines how the timing and scope of acceptance evaluations and decisions vary **across different software development approaches**.

## Acceptance Testing Across Development Approaches

The organization of acceptance testing depends on how requirements are established, functionality becomes available, and delivery is planned. The development approaches introduced in the software development lifecycle chapters influence the timing and scope of acceptance evaluations, as summarized below. Acceptance requirements and test preparation may be established before executable software becomes available, regardless of the development approach.

| Development approach    | Organization of acceptance testing                                                 | Evaluation focus                                                        |
| ----------------------- | ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Sequential development  | Acceptance testing is commonly organized as a distinct evaluation before delivery. | Suitability of the integrated system for its intended use.              |
| Iterative development   | Acceptance-related evaluations are repeated as the solution is refined.            | Suitability of refined functionality and effectiveness of improvements. |
| Incremental development | Acceptance testing progressively addresses newly introduced capabilities.          | Suitability of individual increments and their combined functionality.  |
| Agile development       | Acceptance-related evaluations are integrated into ongoing development activities. | Satisfaction of evolving stakeholder needs and acceptance requirements. |

These approaches do not represent mutually exclusive arrangements. For example, an Agile team may develop functionality incrementally, refine it through successive iterations, and conduct a formal acceptance evaluation before a major release. The need for such an evaluation depends on the applicable acceptance requirements, product risks, organizational arrangements, and contractual or regulatory obligations rather than solely on the development approach.

!!! example "Organizing acceptance testing throughout online shop development"

    Continuing the online shop example, the development team introduces shopping cart and checkout functionality through successive builds. As these capabilities become available, representative users and business stakeholders participate in evaluations that provide progressively broader evidence about the suitability of the evolving purchasing process.

    | Development stage                 | Acceptance-related evaluation                                                                                                        | Evaluation limitations                                                                               |
    | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
    | Build A (shopping cart service)   | Review established shopping cart requirements and expected business behavior.                                                        | Customer interaction cannot yet be evaluated because the user interface is unavailable.              |
    | Build B (refined cart service)    | Review the corrected stock restriction behavior against established business rules.                                                  | Evidence concerns service behavior rather than the complete customer experience.                     |
    | Build C (shopping cart interface) | Evaluate product selection, shopping cart interactions, displayed information, and workflow suitability.                             | The complete purchasing process cannot yet be evaluated because checkout is unavailable.             |
    | Build D (integrated checkout)     | Evaluate the purchasing process across shopping cart, checkout, payment, and order processing capabilities as they become available. | Evaluation remains dependent on the availability of the required components and supporting services. |
    | Release candidate                 | Consolidate relevant acceptance evidence and perform outstanding business and operational acceptance evaluations.                    | Overall acceptance depends on satisfying the applicable acceptance conditions.                       |

    Reviews of requirements and service behavior during Builds A and B support acceptance preparation but do not independently constitute completed user acceptance testing. Build C enables evaluation of customer interactions, while the availability of integrated checkout enables broader purchasing scenarios. The acceptance evaluation illustrated earlier takes place before the assumed correction of DEF-CART-02. Its deferred decision remains applicable to that evaluation point until further evidence is obtained and the authorized stakeholders reconsider acceptance.

Evidence obtained during earlier evaluations may remain relevant when the evaluated behavior and conditions have not changed. Traceability between acceptance requirements, testware, execution records, and evaluated builds helps determine where additional testing is required following changes or integration. To establish expectations before such changes are implemented, collaborative development approaches such as **Acceptance Test-Driven Development (ATDD)** and **Behavior-Driven Development (BDD)** can use tests or behavioral examples to guide development. These approaches are examined in the chapter on Testing as a Driver for Development. Although they contribute to establishing and evaluating expected behavior, their application does not eliminate the need for broader acceptance testing when additional business, operational, contractual, or regulatory conditions must be evaluated.

Organizing acceptance evaluations throughout development can provide earlier feedback and reduce the likelihood of discovering significant acceptance problems only before delivery, provided that their scope and timing reflect the availability of suitable test objects and the evidence required by the stakeholders responsible for acceptance decisions.
