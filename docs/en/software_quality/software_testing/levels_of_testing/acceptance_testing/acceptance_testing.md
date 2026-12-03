# Acceptance Testing

## Table of Contents: Acceptance Testing

- [Acceptance Testing in Software Testing](#acceptance-testing-in-software-testing)
- [Types of Acceptance Testing](#types-of-acceptance-testing)
- [Roles and Responsibilities](#roles-and-responsibilities)
- [Preparing and Performing Acceptance Testing](#preparing-and-performing-acceptance-testing)
- [Evaluating Acceptance Results and Making Acceptance Decisions](#evaluating-acceptance-results-and-making-acceptance-decisions)
- [Acceptance Testing Across Development Approaches](#acceptance-testing-across-development-approaches)

**Acceptance Testing** focuses on evaluating whether a system satisfies stakeholder needs and the conditions required for its acceptance. It begins by examining the purpose and characteristics of acceptance testing before introducing its different types and the responsibilities of those involved. It then explores how acceptance testing is prepared and performed, how its results support acceptance decisions, and how these activities are organized across different software development approaches.

## Acceptance Testing in Software Testing

**Acceptance testing** is a testing level that focuses on validating whether a system satisfies stakeholder needs and is suitable for its intended use. Its primary objective is to demonstrate that the system fulfills relevant acceptance requirements and is ready for its intended deployment or use. Acceptance testing ideally involves the intended users or other stakeholders whose needs and expectations the system is designed to satisfy **(ISTQB, 2024, Section 2.2.1)**.

While system testing evaluates the overall behavior and quality characteristics of a system, acceptance testing examines these characteristics from the perspective of its intended use and the conditions required for acceptance. Although both testing levels may evaluate the same functionality, their objectives and perspectives differ. Successful system testing therefore does not necessarily establish that the system is acceptable to its intended stakeholders.

![Acceptance testing focus](./assets/images/acceptance_testing_focus.png)

The scope of acceptance testing depends on the nature of the system, its intended use, and the requirements governing its acceptance. The test basis may include business requirements, user requirements, user stories, acceptance criteria, business processes, operational procedures, contractual agreements, and regulatory requirements. These sources provide a foundation for identifying relevant test conditions and establishing the expected outcomes against which the system is evaluated.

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

    During system testing of the online shop, testers evaluate individual capabilities and broader functional scenarios, including product selection, shopping cart management, checkout, payment processing, and order confirmation, against the specified requirements.

    During acceptance testing, business representatives and representative customers evaluate whether these capabilities collectively support the intended purchasing process. For example, although customers may be able to successfully complete a purchase, their evaluation may reveal that the available delivery information is insufficient for making an informed purchasing decision.

    If the system behaves according to the existing specifications, this finding may indicate an unmet stakeholder need rather than an implementation defect against an established requirement. Acceptance testing therefore provides additional insight into the suitability of the implemented system for its intended use.

The evidence obtained through acceptance testing contributes to determining whether the system satisfies the conditions required for acceptance. However, these conditions are not limited to user needs and business processes, as acceptance may also depend on operational readiness, contractual obligations, regulatory requirements, and feedback obtained under realistic usage conditions. These different perspectives give rise to several **types of acceptance testing**, each addressing particular acceptance objectives.

## Types of Acceptance Testing

As established in the preceding section, the conditions required for acceptance depend on the intended use of the system and the needs and obligations of its stakeholders. Consequently, acceptance testing can take different forms, including **User Acceptance Testing (UAT)**, **Operational Acceptance Testing (OAT)**, **contractual acceptance testing**, **regulatory acceptance testing**, **alpha testing**, and **beta testing** **(ISTQB, 2024, Section 2.2.1)**. Although these forms share the broader objective of evaluating the system's suitability for acceptance, they differ in their specific objectives, test bases, participants, and conditions under which the evaluation is performed. The following table summarizes their principal objectives and areas of evaluation.

| Type of acceptance testing            | Primary objective                                                         | Evaluation focus                                                                                      |
| --------------------------------------| --------------------------------------------------------------------------| ------------------------------------------------------------------------------------------------------|
| User Acceptance Testing (UAT)         | Validate that the system satisfies user and business needs.               | Business processes, user activities, workflows, and agreed acceptance criteria.                       |
| Operational Acceptance Testing (OAT)  | Evaluate readiness for operation in the intended environment.             | Deployment, monitoring, backup and restoration, recovery, maintenance, and operational procedures.    |
| Contractual acceptance testing        | Evaluate fulfillment of contractual acceptance conditions.                | Contractually agreed functionality, quality characteristics, service levels, and obligations.         |
| Regulatory acceptance testing         | Evaluate compliance with applicable regulatory requirements.              | Applicable laws, regulations, mandatory standards, and required compliance evidence.                  |
| Alpha testing                         | Obtain feedback from representative users under controlled conditions.    | Product behavior, usability, suitability for intended use, and previously unidentified problems.      |
| Beta testing                          | Obtain feedback from users under realistic conditions of use.             | Product behavior across actual usage scenarios, environments, and user configurations.                |

User acceptance testing and operational acceptance testing emphasize different aspects of the system's readiness for intended use. While UAT evaluates whether the system adequately supports user activities and business processes, OAT examines whether the system can be deployed, operated, maintained, and recovered under the intended operational conditions. Both may require production-like environments and representative test data, although the specific environmental arrangements depend on the evaluation objectives.

Contractual and regulatory acceptance testing are distinguished primarily by the source of the conditions governing acceptance. Contractual acceptance testing evaluates obligations established through agreements between relevant parties, whereas regulatory acceptance testing addresses requirements imposed by applicable laws, regulations, or mandatory standards. Depending on the nature of these obligations, acceptance may require specific testing procedures, documented evidence, independent evaluation, or formal approval.

Alpha and beta testing are distinguished primarily by the conditions under which users evaluate the product. Alpha testing is typically conducted in an environment controlled by the developing organization, allowing problems and feedback to be investigated with closer support from the development team. Beta testing extends the evaluation to users operating the product in their own or otherwise representative environments, where differences in usage patterns, devices, configurations, and operating conditions may reveal problems that were not identified during controlled testing.

!!! example "Applying different forms of acceptance testing to an online shop"

    Before introducing an updated version of the online shop containing shopping cart, checkout, and payment functionality, the team considers which forms of acceptance testing are relevant to the intended release. Each applicable form addresses different acceptance needs and contributes evidence concerning particular aspects of the product.

    | Type of acceptance testing            | Example application                                                                                                                                               |
    | --------------------------------------| ------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | User Acceptance Testing (UAT)         | Representative customers and business representatives evaluate whether the complete purchasing process supports intended customer activities and business needs.  |
    | Operational Acceptance Testing (OAT)  | Operational personnel evaluate whether the online shop can be deployed, monitored, restored, and recovered following operational disruptions.                     |
    | Contractual acceptance testing        | Relevant stakeholders evaluate whether the online shop satisfies functionality and service-level conditions established in the applicable delivery contract.      |
    | Regulatory acceptance testing         | Relevant specialists evaluate compliance with applicable requirements concerning personal data protection, accessibility, and consumer protection.                |
    | Alpha testing                         | Selected representative users evaluate the updated shopping and checkout functionality in a controlled environment before broader external availability.          |
    | Beta testing                          | A selected group of external users evaluates the updated online shop using their own devices, browsers, and realistic purchasing scenarios.                       |

    The applicability of these forms depends on the acceptance requirements established for the online shop. For example, if the system is being developed internally without specific contractual acceptance conditions, a separate contractual acceptance testing activity may not be necessary. Similarly, alpha and beta testing may be selected when additional user feedback is valuable before broader product availability.

    Some evaluations may contribute to more than one form of acceptance testing. For example, evaluating the accessibility of the checkout interface may provide evidence concerning user needs, contractual obligations, and applicable regulatory requirements. However, the extent of the evaluation and the evidence required may differ according to the particular acceptance conditions.

The different forms of acceptance testing are therefore not mutually exclusive and do not represent a mandatory sequence of testing activities. Teams select and combine relevant forms according to stakeholder needs, product risks, applicable obligations, and the intended deployment and use of the system. Since these considerations also determine who possesses the necessary knowledge, expertise, and authority to participate in the evaluation, the following section examines the **roles and responsibilities involved in acceptance testing**.

## Roles and Responsibilities

The involvement of different stakeholders in acceptance testing depends on the type of acceptance testing being performed, the conditions governing acceptance, and the organizational context. Unlike testing activities that may be performed primarily by developers or software testers, acceptance testing often requires the involvement of individuals who possess knowledge of the intended business processes, user needs, operational activities, or applicable contractual and regulatory requirements.

Although these stakeholders contribute different perspectives to the evaluation, their responsibilities may extend beyond executing acceptance tests. They may also participate in establishing acceptance requirements, preparing representative scenarios, evaluating findings, resolving identified problems, and making or supporting acceptance decisions.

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

These roles do not necessarily represent separate individuals or organizational positions. For example, a product owner may also act as a business representative and possess authority to accept particular product increments, while operational personnel may participate in both preparing and executing operational acceptance tests. In smaller organizations, several responsibilities may be assigned to the same individual, whereas contractual or regulatory acceptance may require designated representatives, independent specialists, or formal approval authorities.

Applying the principles discussed in [Fundamentals of Testing: Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), collaboration between stakeholders, testers, and developers helps establish a shared understanding of acceptance requirements and the evidence needed to evaluate them. Software testers can contribute their expertise in test design, coverage evaluation, and results reporting, while stakeholders contribute knowledge of the conditions under which the system must operate and the needs it is intended to satisfy.

!!! example "Assigning acceptance testing responsibilities for an online shop"

    Continuing the online shop example, the team prepares to evaluate the shopping cart, checkout, and payment functionality before its intended release. Responsibilities are distributed according to the knowledge, expertise, and authority required to evaluate the relevant acceptance conditions.

    | Participant               | Assigned responsibilities                                                                                             |
    | ------------------------- | ----------------------------------------------------------------------------------------------------------------------|
    | Representative customers  | Perform realistic purchasing scenarios and evaluate the suitability of the shopping cart and checkout workflows.      |
    | Business representative   | Evaluate whether the purchasing process supports established sales and order processing requirements.                 |
    | Product owner             | Clarify expected behavior and prioritize corrections or improvements identified during acceptance testing.            |
    | Operational personnel     | Evaluate deployment readiness, monitoring, backup and restoration, and operational recovery procedures.               |
    | Software testers          | Prepare acceptance test scenarios and data, support participating stakeholders, and consolidate execution results.    |
    | Development team          | Investigate reported problems, implement corrections, and provide technical support during subsequent evaluations.    |
    | Test manager              | Coordinate acceptance testing activities, monitor progress, and communicate results, risks, and testing limitations.  |
    | Business acceptance owner | Evaluate the available evidence and determine whether the established business acceptance conditions are satisfied.   |

    For example, if representative customers identify difficulties completing the checkout process, software testers may help reproduce and document the observed behavior, while the business representative evaluates its significance to the intended purchasing process. The product owner considers the priority of the required changes, and the development team investigates and implements the appropriate corrections. The resulting evidence supports the business acceptance owner's evaluation without transferring responsibility for the acceptance decision to the testing or development team.

Clearly defined responsibilities are particularly important when different forms of acceptance testing contribute to the same acceptance process. An individual authorized to accept the system from a business perspective may not possess the authority to approve its operational readiness or regulatory compliance. Consequently, the overall acceptance process may depend on evaluations and approvals from several responsible stakeholders.

Once the relevant participants and their responsibilities have been established, the team needs to determine what will be evaluated, how the evaluation will be performed, and which arrangements are required to obtain reliable acceptance evidence. The following section examines how these considerations are addressed when **preparing and performing acceptance testing**.

## Preparing and Performing Acceptance Testing

Preparing acceptance testing involves translating the conditions governing acceptance into an evaluation that provides relevant and reliable evidence about the system's suitability for its intended use. Although the general testing activities discussed in [Fundamentals of Testing: Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) also apply to acceptance testing, their application places particular emphasis on stakeholder needs, representative usage conditions, and the evidence required to support acceptance decisions.

Applying the principles discussed in [Test Management: Test Planning](../../../test_managment/test_planning/test_planning.md), the team establishes the objectives, scope, approach, responsibilities, resources, and arrangements required for acceptance testing. These considerations depend on the applicable forms of acceptance testing and the conditions governing acceptance. For example, user acceptance testing may require representative customers and realistic business scenarios, whereas operational acceptance testing may require operational personnel, production-like infrastructure, and controlled conditions for evaluating system recovery.

Once the acceptance testing arrangements have been established, the team analyzes the relevant test basis to identify acceptance test conditions and derive appropriate test cases. Depending on the acceptance objectives, these tests may address complete business processes, individual user activities, operational procedures, contractual obligations, or regulatory requirements. Applying the principles discussed in [Test Case Design: Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), teams establish the expected outcomes and the conditions under which they will be evaluated.

Acceptance tests frequently represent broader usage scenarios involving several system capabilities rather than isolated functional operations. For example, an acceptance test evaluating an online purchasing process may involve selecting products, managing the shopping cart, providing delivery information, completing payment, and reviewing the resulting order. However, acceptance testing is not restricted to successful end-to-end scenarios, as the suitability of the system for its intended use may also depend on how it supports alternative workflows, exceptional situations, unsuccessful operations, and recovery from disruptions.

Existing testware established at other testing levels may provide a foundation for acceptance testing when it addresses relevant acceptance objectives. Rather than duplicating tests solely because they belong to different testing levels, teams evaluate whether existing test cases and execution evidence adequately address the intended acceptance conditions or whether additional stakeholder-oriented evaluations are required.

!!! example "Preparing acceptance testing for an online shop"

    Continuing the online shop example, the team prepares user acceptance testing for the purchasing process and operational acceptance testing for the supporting system operation. The evaluation is intended to establish whether the implemented shopping cart, checkout, payment, and order processing capabilities adequately support the intended business and operational activities.

    The team records the planned acceptance testing arrangements in the existing Test Plan or, where appropriate, a dedicated Acceptance Test Plan.

    **Acceptance Test Plan - Extract**

    | Planning element     | Established arrangements                                                                                          |
    | -------------------- | ----------------------------------------------------------------------------------------------------------------- |
    | Test objectives      | Evaluate the suitability of the purchasing process and the operational readiness of the online shop.              |
    | Testing scope        | Product selection, shopping cart management, checkout, payment, order processing, and operational recovery.       |
    | Testing types        | User Acceptance Testing (UAT) and Operational Acceptance Testing (OAT).                                           |
    | Participants         | Representative customers, business representatives, operational personnel, and supporting test professionals.     |
    | Test environment     | Production-like environment with the required online shop components and supporting services.                     |
    | Test data            | Representative customer accounts, products, stock quantities, prices, delivery information, and test payment data.|
    | Entry criteria       | Designated build available, required environments verified, testware prepared, and participants available.        |
    | Exit criteria        | Designated acceptance tests executed, findings documented, and remaining limitations evaluated.                   |
    | Reporting            | Acceptance test execution results, identified defects, stakeholder feedback, and testing limitations.             |

    Based on the established scope and acceptance requirements, the team identifies representative scenarios that address the intended customer activities and operational conditions.

    **Acceptance Test Case Specification - Extract**

    | Test case ID | Acceptance testing type | Test scenario                         | Expected outcome                                                                                         |
    | ------------ | ----------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------|
    | `AT-UAT-01`  | UAT                     | Complete a purchase.                  | The customer completes the purchasing process and receives accurate order confirmation information.      |
    | `AT-UAT-02`  | UAT                     | Modify the shopping cart.             | The customer can modify product quantities and review the resulting cart contents and totals.            |
    | `AT-UAT-03`  | UAT                     | Attempt to purchase unavailable stock.| The customer is informed of the restriction and can adjust the purchase accordingly.                     |
    | `AT-UAT-04`  | UAT                     | Recover from an uncertain payment.    | The customer receives appropriate information, and recovery does not result in duplicate charges.        |
    | `AT-OAT-01`  | OAT                     | Restore the system from a backup.     | Required system data is restored in accordance with the agreed recovery requirements.                    |
    | `AT-OAT-02`  | OAT                     | Detect an operational disruption.     | The disruption is detected and communicated through the established operational monitoring arrangements. |

    The specification illustrates selected acceptance scenarios rather than a complete set of executable test cases. Before execution, the team supplements these scenarios with the necessary preconditions, test data, execution instructions, detailed expected results, and traceability references to the relevant acceptance requirements.

Preparing acceptance testing also requires establishing suitable execution arrangements. Depending on the evaluation objectives, this may involve configuring a production-like environment, preparing representative test data, establishing access permissions, verifying supporting services, and providing participants with the necessary instructions. Applying the principles discussed in [Test Management: Test Environment and Resource Planning](../../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), teams evaluate whether the available arrangements adequately represent the conditions under which the system is intended to be used or operated. Any differences that may affect the reliability or applicability of the results need to be identified and documented.

During acceptance testing, participants evaluate the system by performing the established test scenarios and comparing the observed outcomes with the relevant expectations. Structured test execution may be supplemented by exploratory evaluation and stakeholder feedback, particularly when assessing usability, workflow suitability, or previously unconsidered usage conditions. Participants should receive sufficient support to perform the evaluation without unnecessary guidance that could conceal difficulties they might encounter during actual use.

The results obtained during acceptance testing may include satisfied or unsatisfied acceptance requirements, observed defects, unmet stakeholder needs, improvement opportunities, and limitations affecting the evaluation. These findings need to be distinguished because an unexpected observation does not necessarily represent an implementation defect. For example, a system may satisfy an established requirement while stakeholder feedback reveals that the requirement itself does not adequately address the intended business process.

!!! example "Performing acceptance testing for an online shop"

    Once the relevant entry criteria have been satisfied, representative customers and operational personnel begin executing the prepared acceptance tests. Software testers support the evaluation and record the observed outcomes, associated findings, and limitations in the Acceptance Test Execution Report.

    **Acceptance Test Execution Report - Extract**

    | Execution ID | Test case ID | Actual result                                                                                       | Execution status | Related finding |
    | ------------ | ------------ | --------------------------------------------------------------------------------------------------- | ---------------- | --------------- |
    | `RUN-AT-01`  | `AT-UAT-01`  | The purchase is completed, and the order confirmation contains the expected order information.      | Passed           | —               |
    | `RUN-AT-02`  | `AT-UAT-02`  | Product quantities can be modified, and the cart contents and totals are updated correctly.         | Passed           | `FB-AT-01`      |
    | `RUN-AT-03`  | `AT-UAT-03`  | The unavailable quantity is rejected, but the customer receives no explanatory message.             | Failed           | `DEF-CART-02`   |
    | `RUN-AT-04`  | `AT-UAT-04`  | The required external payment testing environment is unavailable.                                   | Blocked          | `IMP-CHK-01`    |
    | `RUN-AT-05`  | `AT-OAT-01`  | Execution has not yet started.                                                                      | Not Run          | —               |
    | `RUN-AT-06`  | `AT-OAT-02`  | The simulated operational disruption is detected, and the designated personnel receive an alert.    | Passed           | —               |

    During the execution of `AT-UAT-02`, representative customers also indicate that they would prefer to enter the desired product quantity directly rather than repeatedly use the quantity adjustment controls. Although the test satisfies its established expected outcome, the feedback identifies a potential usability improvement, which is recorded separately as `FB-AT-01`.

    In contrast, the result of `AT-UAT-03` represents a deviation from the established acceptance requirement and is associated with the existing defect report `DEF-CART-02`. The blocked execution of `AT-UAT-04` does not establish whether the expected payment recovery behavior is satisfied, as the required evaluation conditions are unavailable.

    These results demonstrate why acceptance testing needs to preserve not only execution statuses but also the associated observations, stakeholder feedback, and limitations affecting the available evidence.

When corrections or intentional changes are introduced following acceptance testing, relevant tests may need to be re-executed to evaluate the corrected or modified behavior, together with appropriate regression tests addressing potentially affected functionality. Maintaining traceability between acceptance requirements, test cases, execution results, and identified findings helps preserve the relationship between the conditions governing acceptance and the evidence obtained through their evaluation.

Completing acceptance testing activities does not necessarily establish that the system is acceptable. The available results need to be considered alongside outstanding defects, unexecuted tests, stakeholder feedback, remaining risks, and any limitations affecting the reliability of the evaluation. The following section examines how this information is used when **evaluating acceptance results and making acceptance decisions**.

## Evaluating Acceptance Results and Making Acceptance Decisions

The results obtained through acceptance testing provide evidence about the system's suitability for its intended use and the extent to which relevant acceptance requirements have been satisfied. However, individual test execution results do not independently establish whether the system is acceptable. The relevant stakeholders need to evaluate the available evidence in relation to the agreed acceptance conditions, intended business and operational activities, outstanding defects, and remaining risks.

Applying the principles discussed in [Test Management: Test Monitoring, Control, and Completion](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), the team consolidates the results obtained during acceptance testing and identifies any limitations affecting their completeness or reliability. This evaluation places particular emphasis on the significance of the findings to the stakeholders whose needs and obligations govern acceptance.

| Evaluation consideration   | Assessment focus                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Acceptance requirements    | Determine which acceptance requirements have been satisfied and which remain unsatisfied or insufficiently evaluated. |
| Test execution results     | Evaluate passed, failed, blocked, and unexecuted acceptance tests in relation to the acceptance objectives.         |
| Acceptance test coverage   | Determine whether relevant business processes, usage scenarios, and other acceptance conditions have been evaluated. |
| Outstanding defects        | Assess the significance of unresolved defects to the intended use and operation of the system.                    |
| Stakeholder feedback       | Evaluate unmet needs, workflow limitations, and improvement opportunities identified during acceptance testing.    |
| Remaining risks            | Assess the potential consequences of accepting the system with known limitations or insufficient evidence.         |
| Testing limitations        | Consider environmental differences, unavailable dependencies, restricted test data, and other evaluation constraints. |
| Required approvals         | Determine whether the necessary business, operational, contractual, or regulatory approvals have been obtained.    |

The significance of these considerations depends on the conditions governing acceptance. For example, an unresolved defect affecting an essential business process may prevent acceptance even when most acceptance tests have passed, whereas a minor usability improvement may be deferred without preventing acceptance if the established requirements remain satisfied. Similarly, a blocked or unexecuted test does not demonstrate that the corresponding requirement has failed, but it may prevent stakeholders from establishing sufficient confidence that the requirement has been satisfied.

The consolidated evaluation may be documented in an **Acceptance Test Summary Report**, which presents the achieved results, outstanding findings, remaining risks, and recommendations for acceptance. This information may also be incorporated into an existing Test Completion Report when a separate acceptance testing report is unnecessary.

!!! example "Evaluating acceptance testing results for an online shop"

    Continuing the online shop example, the team consolidates the results obtained through user acceptance testing and operational acceptance testing. The evaluation is based on the six acceptance test cases established in the preceding section and the associated execution results, stakeholder feedback, and testing limitations.

    **Acceptance Test Summary Report - Execution Results Extract**

    | Execution status | UAT | OAT | Total |
    | ---------------- | --- | --- | ----- |
    | Passed           | 2   | 1   | 3     |
    | Failed           | 1   | 0   | 1     |
    | Blocked          | 1   | 0   | 1     |
    | Not Run          | 0   | 1   | 1     |
    | Total            | 4   | 2   | 6     |

    Although three acceptance tests have passed, the distribution of execution statuses alone does not establish whether the online shop satisfies the conditions required for acceptance. The team therefore evaluates the individual results and associated findings in relation to the intended purchasing process and operational readiness.

    **Acceptance Test Summary Report - Acceptance Evaluation Extract**

    | Acceptance area             | Supporting evidence          | Evaluation finding                                                                                     | Assessment                |
    | --------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------ | ------------------------- |
    | Purchasing process          | `AT-UAT-01`, `RUN-AT-01`      | The purchase is completed successfully, and accurate order confirmation information is provided.       | Satisfied                 |
    | Shopping cart management    | `AT-UAT-02`, `RUN-AT-02`      | Product quantities, cart contents, and totals are updated correctly.                                    | Satisfied                 |
    | Stock restriction handling  | `AT-UAT-03`, `RUN-AT-03`      | Unavailable quantities are rejected, but the required explanatory message is not displayed.            | Not satisfied             |
    | Payment recovery            | `AT-UAT-04`, `RUN-AT-04`      | The external payment testing environment is unavailable, preventing the required evaluation.           | Not established           |
    | Backup and restoration      | `AT-OAT-01`                  | The planned backup restoration test has not yet been executed.                                         | Not established           |
    | Operational monitoring      | `AT-OAT-02`, `RUN-AT-06`      | The simulated disruption is detected, and the designated personnel receive an alert.                   | Satisfied                 |

    The assessments apply to the particular acceptance conditions addressed by the selected tests rather than establishing complete acceptance of the corresponding system capabilities. For example, the successful operational monitoring test provides evidence about the evaluated disruption scenario but does not independently establish that all operational monitoring requirements have been satisfied.

    In addition to evaluating the acceptance conditions, the team considers the significance of the outstanding findings and determines what further work is required before an acceptance decision can be supported.

    **Acceptance Test Summary Report - Outstanding Findings Extract**

    | Finding reference | Outstanding finding                              | Implications for acceptance                                                                    | Recommended action                                                 |
    | ----------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
    | `DEF-CART-02`     | Missing explanatory message for unavailable stock. | An established acceptance requirement concerning stock restriction handling is not satisfied.  | Correct the defect and perform confirmation and regression testing. |
    | `FB-AT-01`        | Preference for direct product quantity entry.     | An improvement opportunity has been identified, although the evaluated requirement is satisfied. | Evaluate and prioritize the improvement separately.                 |
    | `IMP-CHK-01`      | External payment testing environment unavailable. | Insufficient evidence is available concerning payment recovery and duplicate charge prevention. | Restore the environment and execute `AT-UAT-04`.                   |
    | `AT-OAT-01`       | Backup restoration test not executed.             | The required restoration capability has not yet been demonstrated.                             | Execute the planned operational acceptance test.                    |

    Based on the available evidence, the team recommends postponing overall acceptance until the required stock restriction behavior has been corrected and the outstanding payment recovery and backup restoration evaluations have been completed. The usability improvement recorded in `FB-AT-01` may be considered separately because it does not represent a failure to satisfy the currently established acceptance requirement.

The recommendation resulting from acceptance testing provides input to the acceptance decision, but it does not replace the authority of the stakeholders responsible for making that decision. Depending on the organizational context and the conditions governing acceptance, different outcomes may be possible.

![Evaluating Acceptance Results and Making Acceptance Decisions](./assets/images/evaluating_acceptance_results_and_making_acceptance_decisions.png)

| Acceptance decision    | Description                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Acceptance             | The relevant acceptance conditions are satisfied, and any remaining limitations or risks are considered acceptable. |
| Conditional acceptance | The system is accepted subject to explicitly agreed conditions, restrictions, or outstanding actions.              |
| Deferred acceptance    | The decision is postponed until additional evidence, corrections, evaluations, or approvals become available.     |
| Rejection              | The system is not accepted because the available evidence demonstrates unacceptable deficiencies or risks.        |

These outcomes represent possible acceptance decisions rather than a mandatory set of statuses applicable to every organization. In particular, conditional acceptance is only appropriate when the governing acceptance arrangements permit it and the responsible stakeholders possess the authority to accept the associated limitations and risks. Mandatory contractual or regulatory requirements cannot simply be disregarded through an internal acceptance decision.

When acceptance decisions involve unresolved defects or incomplete evaluations, applying the principles discussed in [Test Management: Risk Management](../../../test_managment/risk_management/risk_management.md) helps stakeholders assess the potential consequences of accepting the system under the available conditions. Any agreed restrictions, outstanding actions, responsibilities, and conditions requiring further evaluation should be documented to ensure that the basis and implications of the decision remain understandable.

!!! example "Recording an acceptance decision for an online shop"

    Following the evaluation of the Acceptance Test Summary Report, the business acceptance owner and the responsible operational representative review the available evidence and the recommendation provided by the testing team. For this example, the agreed acceptance conditions require successful evaluation of stock restriction handling, payment recovery, and backup restoration before overall acceptance can be granted.

    **Acceptance Decision Record - Extract**

    | Decision element         | Recorded information                                                                                              |
    | ------------------------ | ----------------------------------------------------------------------------------------------------------------- |
    | Decision ID              | `ADR-01`                                                                                                          |
    | System under evaluation  | Online Shop - designated release candidate.                                                                       |
    | Decision scope           | Business and operational acceptance of the planned online shop release.                                           |
    | Decision-makers          | Business acceptance owner and responsible operational representative.                                              |
    | Supporting evidence      | Acceptance Test Summary Report and associated execution results, defect records, and stakeholder feedback.          |
    | Acceptance decision      | Deferred acceptance.                                                                                              |
    | Decision basis           | An acceptance requirement remains unsatisfied, and required payment recovery and backup restoration evidence is unavailable. |
    | Required corrective work | Resolve `DEF-CART-02` and perform the relevant confirmation and regression testing.                               |
    | Required evaluation      | Execute `AT-UAT-04` and `AT-OAT-01` under the required conditions.                                                 |
    | Improvement opportunity  | Evaluate and prioritize `FB-AT-01` separately from the outstanding acceptance requirements.                        |
    | Subsequent review        | Reassess acceptance after the required actions have been completed and the resulting evidence has been evaluated. |

    The recorded decision does not reject the online shop or disregard the acceptance conditions that have already been satisfied. Instead, it identifies the outstanding conditions that prevent overall acceptance from being established at the current evaluation point.

    Once the required corrections and evaluations have been completed, the team updates the existing acceptance testing records and presents the additional evidence to the responsible stakeholders for reconsideration of the acceptance decision.

Acceptance decisions should also be distinguished from broader release decisions. Although acceptance testing may establish that the system satisfies relevant stakeholder needs and acceptance requirements, releasing the system may depend on additional technical, organizational, operational, or delivery conditions. Conversely, completing the planned acceptance testing activities does not establish that acceptance has been granted. The relationship between testing evidence and release decisions is discussed in the chapter on software development lifecycles and testing.

The timing, scope, and frequency of acceptance evaluations and decisions depend on how development and delivery activities are organized. While some projects establish a formal acceptance stage before delivery, others evaluate individual capabilities or product increments throughout development and consolidate the resulting evidence when broader acceptance is required. The following section examines how these activities are organized **across different software development approaches**.

## Acceptance Testing Across Development Approaches

The objectives of acceptance testing remain relevant regardless of the development approach, but the way acceptance testing is organized depends on how requirements are established, functionality is developed, and software is delivered. In some projects, acceptance testing is organized as a distinct evaluation preceding system delivery, whereas in others, acceptance-related evaluations are performed throughout development as individual capabilities or product increments become available.

In sequential development, acceptance testing is commonly performed after system testing has established sufficient confidence in the implemented system. Although execution may take place during a later development stage, the acceptance requirements, evaluation objectives, and supporting arrangements can be established much earlier. This enables stakeholders to clarify the conditions governing acceptance and prepare appropriate tests before the complete system becomes available.

In iterative development, acceptance-related evaluations may be performed repeatedly as the system or particular capabilities are refined. Stakeholder participation provides feedback about whether the evolving solution adequately supports its intended use, allowing unmet needs and unsuitable workflows to be identified before development is completed. In incremental development, the introduction of additional capabilities enables acceptance testing to address newly available functionality while progressively extending the evaluation to interactions between increments and broader business processes.

Agile development emphasizes continuous collaboration between stakeholders and the development team, enabling acceptance requirements and expected behavior to be clarified throughout development. As discussed in the chapter on Iterative, Incremental, and Agile Approaches, acceptance criteria provide a shared foundation for implementing and evaluating individual work items. However, satisfying the acceptance criteria of an individual user story does not necessarily establish that the resulting product increment or complete system satisfies all relevant acceptance requirements.

The following table summarizes how different development approaches may influence the organization of acceptance testing.

| Development approach    | Organization of acceptance testing                                              | Evaluation focus                                                        |
| ----------------------- | ------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Sequential development  | Acceptance testing is commonly organized as a distinct evaluation before delivery. | Suitability of the integrated system for its intended use.               |
| Iterative development   | Acceptance-related evaluations are repeated as the solution is refined.          | Suitability of refined functionality and effectiveness of improvements. |
| Incremental development | Acceptance testing progressively addresses newly introduced capabilities.        | Suitability of individual increments and their combined functionality.  |
| Agile development       | Acceptance-related evaluations are integrated into ongoing development activities. | Satisfaction of evolving stakeholder needs and acceptance requirements. |

These approaches do not represent mutually exclusive arrangements. For example, an Agile team may develop functionality incrementally, refine it through successive iterations, and conduct a formal acceptance evaluation before a major release. The need for such an evaluation depends on the applicable acceptance requirements, product risks, organizational arrangements, and contractual or regulatory obligations rather than solely on the development approach.

!!! example "Organizing acceptance testing throughout online shop development"

    Continuing the online shop example, the development team introduces shopping cart and checkout functionality through successive builds. As these capabilities become available, representative users and business stakeholders participate in evaluations that provide progressively broader evidence about the suitability of the evolving purchasing process.

    | Development stage                | Acceptance-related evaluation                                                                                       | Evaluation limitations                                                                 |
    | -------------------------------- | ------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
    | Build A - Shopping cart service  | Review established shopping cart requirements and expected business behavior.                                      | Customer interaction cannot yet be evaluated because the user interface is unavailable. |
    | Build B - Refined cart service   | Review the corrected stock restriction behavior against established business rules.                                 | Evidence concerns service behavior rather than the complete customer experience.       |
    | Build C - Shopping cart interface | Evaluate product selection, shopping cart interactions, displayed information, and workflow suitability.           | The complete purchasing process cannot yet be evaluated because checkout is unavailable. |
    | Build D - Integrated checkout   | Evaluate the purchasing process across shopping cart, checkout, payment, and order processing capabilities as they become available. | Evaluation remains dependent on the availability of the required components and supporting services. |
    | Release candidate                | Consolidate relevant acceptance evidence and perform outstanding business and operational acceptance evaluations. | Overall acceptance depends on satisfying the applicable acceptance conditions.          |

    The evaluations performed during earlier builds provide information that can influence subsequent development and testing activities. For example, feedback obtained during the evaluation of the shopping cart interface in Build C may lead to changes in the quantity management workflow before the complete purchasing process becomes available.

    However, evidence obtained from individual capabilities does not necessarily demonstrate that the integrated purchasing process is suitable for its intended use. Once the relevant capabilities and supporting services become available, the team needs to evaluate their combined behavior and address acceptance conditions that could not be adequately evaluated during earlier development stages.

    The acceptance testing results established in the preceding sections illustrate this distinction. Although several purchasing and operational scenarios have been evaluated successfully, overall acceptance remains deferred because the stock restriction requirement is not satisfied and the required payment recovery and backup restoration evidence is unavailable. Earlier evaluations therefore contribute to the acceptance decision without replacing the outstanding evaluations required for the planned release.

As acceptance-related evaluations accumulate throughout development, teams need to maintain traceability between acceptance requirements, associated testware, execution results, and the versions of the system against which the evidence was obtained. Previously obtained evidence may remain relevant when the evaluated behavior has not been affected by subsequent changes, whereas modified functionality, newly introduced interactions, or changed acceptance requirements may require additional evaluation.

Collaborative development approaches such as **Acceptance Test-Driven Development (ATDD)** and **Behavior-Driven Development (BDD)** can further support this process by establishing shared expectations before implementation and using tests or behavioral examples to guide development. These approaches are examined in the chapter on Testing as a Driver for Development. Although they contribute to establishing and evaluating expected behavior, their application does not eliminate the need for broader acceptance testing when additional business, operational, contractual, or regulatory conditions must be evaluated.

Regardless of the development approach, acceptance testing contributes evidence about whether the system satisfies the conditions governing its acceptance. Organizing these evaluations throughout development can provide earlier feedback and reduce the likelihood of discovering significant acceptance problems only before delivery. Nevertheless, the scope and timing of acceptance testing must remain aligned with the availability of suitable test objects, the applicable acceptance requirements, and the evidence needed by the stakeholders responsible for making acceptance decisions.