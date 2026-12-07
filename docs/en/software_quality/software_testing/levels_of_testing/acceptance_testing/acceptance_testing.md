# Acceptance Testing

## Table of Contents: Acceptance Testing

- [Acceptance Testing Objectives and Test Basis](#acceptance-testing-objectives-and-test-basis)
- [Acceptance Testing Scope and Acceptance Conditions](#acceptance-testing-scope-and-acceptance-conditions)
- [Forms of Acceptance Testing](#forms-of-acceptance-testing)
- [Acceptance Testing Environment and Conditions](#acceptance-testing-environment-and-conditions)
- [Typical Findings Revealed by Acceptance Testing](#typical-findings-revealed-by-acceptance-testing)
- [Acceptance Test Design and Execution](#acceptance-test-design-and-execution)
- [Acceptance Testing Responsibilities](#acceptance-testing-responsibilities)
- [Acceptance Testing Across Development Approaches](#acceptance-testing-across-development-approaches)
- [Evaluating Acceptance Testing Evidence and Limitations](#evaluating-acceptance-testing-evidence-and-limitations)
- [Acceptance and Release Decisions](#acceptance-and-release-decisions)

**Acceptance testing** provides a stakeholder-oriented perspective on software quality by examining whether an integrated product adequately supports the activities and conditions for which it is intended. Although a system may satisfy its specified functional and non-functional requirements, this does not necessarily establish that it meets stakeholder needs, supports intended business processes, or fulfills the obligations governing its acceptance. Understanding the objectives of acceptance testing and the information on which these evaluations are based provides the foundation for determining whether the product is suitable for its intended use.

## Acceptance Testing Objectives and Test Basis

**Acceptance testing** is a test level that focuses on validation and demonstrating whether a system satisfies stakeholder needs and is suitable for its intended use. It ideally involves intended users or other stakeholders whose needs and obligations govern acceptance **(ISTQB, 2024, Section 2.2.1)**. While [System Testing](../system_testing/system_testing.md) evaluates the overall behavior and capabilities of the integrated product against its specified requirements, acceptance testing emphasizes whether that behavior adequately supports intended user activities, business processes, and operational needs. Consequently, although both levels may evaluate the same functionality, they differ in their objectives and the perspectives from which the resulting evidence is interpreted.

The **test object** in acceptance testing may be an integrated system, a product increment, or a particular capability, provided that its functionality and evaluation conditions support the relevant [Test Objectives](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-objectives). Evaluating this object may reveal discrepancies between implemented and expected behavior as well as limitations in requirements that inadequately represent stakeholder needs. Establishing the expectations against which these findings are assessed requires a suitable **test basis** describing intended usage, business and operational needs, expected outcomes, and applicable obligations. The relevance of this information depends on the acceptance objectives rather than a particular documentation format. Applying the principles examined in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), acceptance test conditions and test cases may be derived from the following sources.

| Test basis                                                        | Contribution to acceptance testing                                                |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------|
| Business and user requirements, user stories, acceptance criteria | Stakeholder needs, expected capabilities, and conditions for acceptable behavior. |
| Use cases, business process descriptions, and usage scenarios     | Intended user activities, business workflows, and expected outcomes.              |
| Operational requirements and documentation                        | Intended operating conditions, procedures, and operational expectations.          |
| Contractual, legal, and regulatory requirements                   | Applicable acceptance obligations, compliance requirements, and constraints.      |
| Product risk information                                          | Potential consequences of unmet needs or unsuitable product behavior.             |

The following diagram illustrates how the test basis and test object inform acceptance evaluations and how the resulting evidence supports stakeholder acceptance decisions.

![Acceptance testing focus](./assets/images/acceptance_testing_focus.png)

!!! example "Evaluating the suitability of an online shop for its intended use"

    During system testing of the online shop, testers may establish that the integrated purchasing functionality behaves according to its specified requirements, including the correct calculation of purchase totals, processing of payments, and creation of corresponding orders. Acceptance testing extends the evaluation from a stakeholder perspective by involving representative customers and business stakeholders in determining whether this functionality adequately supports the intended purchasing process. Although customers may successfully complete a purchase, their evaluation may reveal that delivery information is presented too late to support an informed purchasing decision. If the system behaves according to its established specifications, this finding may indicate an unmet stakeholder need rather than an implementation defect against an existing requirement, illustrating how acceptance testing complements the evidence obtained through system testing.

Since the suitability of a product depends on its intended use and the applicable acceptance requirements, the established acceptance objectives and test basis provide the foundation for determining which aspects of the product require evaluation and which conditions must be satisfied for acceptance.

## Acceptance Testing Scope and Acceptance Conditions

Applying the principles established in [Test Managment: Test Planning](../../test_managment/test_planning/test_planning.md#test-scope-and-objectives), the **scope of acceptance testing** identifies the capabilities, activities, processes, and obligations selected for evaluation according to intended use, stakeholder needs, available functionality, and product risks. While scope identifies what is evaluated, **acceptance conditions** establish what must be satisfied for a product to be accepted within a defined context. **Acceptance criteria** express conditions that a product, capability, or work item must satisfy to be accepted. In this chapter, broader acceptance conditions may also encompass mandatory evaluations, resolution of significant deficiencies, operational requirements, and required approvals. Satisfaction of individual user story acceptance criteria therefore does not necessarily establish acceptability of the integrated product.

| Aspect                     | Purpose in acceptance testing                                                                        |
| -------------------------- | -----------------------------------------------------------------------------------------------------|
| Acceptance testing scope   | Identifies the capabilities, activities, processes, and obligations selected for evaluation.         |
| Acceptance criteria        | Establish specific conditions against which the acceptability of the evaluated behavior is assessed. |
| Acceptance conditions      | Establish the applicable requirements and obligations governing acceptance within a defined context. |

Acceptance conditions should also be distinguished from the [Entry and Exit Criteria](../../test_managment/test_planning/test_planning.md#entry-and-exit-criteria) governing testing activities. Entry and exit criteria determine whether an acceptance testing activity can begin or be considered complete, whereas acceptance conditions concern whether the evaluated product can be accepted. Completing the planned acceptance tests therefore does not necessarily establish that the product satisfies the conditions governing its acceptance.

!!! example "Establishing acceptance scope and conditions for an online shop"

    For the integrated online shop, stakeholders establish different scopes and conditions according to their intended activities and responsibilities.

    | Acceptance perspective | Acceptance testing scope                                         | Acceptance conditions                                                                                     |
    | ---------------------- | -----------------------------------------------------------------| ----------------------------------------------------------------------------------------------------------|
    | Customer               | Product selection, shopping cart management, and checkout.       | Customers can complete purchases and obtain the information needed to make informed purchasing decisions. |
    | Business               | Discount application, payment processing, and order creation.    | Purchasing operations satisfy established business rules and produce the expected business outcomes.      |
    | Operational            | Deployment, monitoring, backup, restoration, and recovery.       | The online shop can be operated and recovered according to established operational requirements.          |
    | Regulatory             | Personal data handling, accessibility, and consumer information. | Applicable regulatory requirements are satisfied and the required supporting evidence is available.       |

    Successful evaluation of the customer purchasing process does not establish that operational or regulatory conditions have been satisfied.

Since acceptance conditions may reflect different stakeholder needs, intended activities, and applicable obligations, the evaluations required to demonstrate their satisfaction may differ in purpose and focus. These differences provide the basis for distinguishing between the various forms of acceptance testing.

## Forms of Acceptance Testing

Acceptance testing can take different forms according to the objectives and conditions governing acceptance. These include **User Acceptance Testing (UAT)**, **Operational Acceptance Testing (OAT)**, **contractual acceptance testing**, **regulatory acceptance testing**, **alpha testing**, and **beta testing** **(ISTQB, 2024, Section 2.2.1)**. Their objectives and evaluation focus differ as follows.

| Form of acceptance testing          | Primary objective                                               | Evaluation focus                                                                                    |
| ----------------------------------- | ----------------------------------------------------------------| ----------------------------------------------------------------------------------------------------|
| User Acceptance Testing (UAT)       | Validate suitability for intended user and business activities. | User needs, business processes, purchasing workflows, and agreed acceptance criteria.               |
| Operational Acceptance Testing (OAT)| Evaluate suitability for operation and support.                 | Deployment, monitoring, maintenance, backup, restoration, recovery, and operational procedures.     |
| Contractual acceptance testing      | Evaluate fulfillment of contractual acceptance conditions.      | Contractually agreed functionality, quality characteristics, service levels, and obligations.       |
| Regulatory acceptance testing       | Evaluate compliance with applicable regulatory requirements.    | Applicable laws, regulations, mandatory standards, and required compliance evidence.                |
| Alpha testing                       | Obtain feedback through evaluation in a controlled environment. | Product behavior, usability, suitability for intended use, and previously unidentified problems.    |
| Beta testing                        | Obtain feedback under realistic conditions of use.              | Actual usage scenarios, user environments, device configurations, and unexpected product behavior.  |

Contractual and regulatory evaluations may require prescribed procedures, documented evidence, independent assessment, or formal approval. Alpha and beta testing differ primarily in their arrangements: alpha testing typically involves representative users or other independent participants in an environment controlled by the developing organization, whereas beta testing involves external users evaluating the product in their own or otherwise representative environments.

The forms of acceptance testing are neither mutually exclusive nor mandatory activities that must be performed in a predetermined sequence. Their applicability depends on the intended use of the product, stakeholder needs, product risks, and applicable obligations. Consequently, an individual evaluation may contribute evidence to several forms of acceptance testing when its objectives and conditions address their respective requirements, although additional evaluations may be necessary where the required evidence differs.

!!! example "Selecting relevant forms of acceptance testing for an online shop"

    For the online shop, representative customers and business stakeholders may perform UAT of purchasing workflows, while operational personnel perform OAT of deployment, monitoring, maintenance, and recovery. Contractual evaluations may address agreed service levels, and regulatory evaluations may address personal data protection, accessibility, and consumer protection. Alpha and beta testing may complement these activities through feedback from selected users.

    An accessibility evaluation of the checkout interface may contribute evidence to UAT, contractual acceptance testing, and regulatory acceptance testing when it addresses the corresponding requirements. However, feedback from representative customers about the accessibility of the interface does not necessarily establish compliance with applicable accessibility regulations, since regulatory acceptance may require additional evaluations and documented evidence. Similarly, if the online shop is developed internally without specific contractual acceptance conditions, a separate contractual acceptance testing activity may not be necessary.

The selected forms of acceptance testing influence the environments, data, usage scenarios, and operating conditions required to obtain evidence relevant to the intended acceptance objectives.

## Acceptance Testing Environment and Conditions

The **acceptance testing environment** should support conditions representative of intended use and operation. In addition to the environmental requirements discussed in [System Testing](../system_testing/system_testing.md#system-testing-environment-and-conditions), acceptance testing must account for the actual activities and procedures of participating stakeholders, since a technically representative environment may be insufficient if it does not support realistic working arrangements. Applying the principles established in [Test Environment and Resource Planning](../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), the required degree of representativeness depends on the selected form of acceptance testing and the evidence needed. UAT emphasizes realistic business data and user arrangements, OAT emphasizes production-like infrastructure and operational procedures, and contractual or regulatory evaluations may require prescribed configurations. Alpha and beta testing differ in the degree of environmental control and variation.

| Environmental or execution condition          | Contribution to acceptance testing                                                                 |
| ----------------------------------------------| -------------------------------------------------------------------------------------------------- |
| User environments and configurations          | Support representative user activities across intended devices, interfaces, and working conditions.|
| Business data and usage scenarios             | Enable realistic evaluation of business processes, user activities, and expected outcomes.         |
| Infrastructure and operational arrangements   | Support evaluation of deployment, monitoring, maintenance, restoration, and recovery procedures.   |
| External systems and services                 | Enable evaluation of business and operational activities that depend on external capabilities.     |
| Prescribed evaluation conditions              | Support evaluations conducted according to applicable contractual or regulatory requirements.      |

Representative conditions also concern how participants use the product, including the information, permissions, instructions, and assistance ordinarily available to them. Excessive guidance may conceal user difficulties, just as simplified operational procedures may conceal limitations affecting operation and support. Although dedicated environments, controlled data, and simulated dependencies can avoid unintended effects on operational systems, their use should therefore be accompanied by documentation of differences from intended conditions whenever these affect the applicability of the evidence.

!!! example "Establishing representative acceptance testing conditions for an online shop"

    To evaluate the suitability of the online shop for its intended use, the team establishes different environmental and execution conditions for user and operational acceptance testing.

    | Acceptance testing form              | Established evaluation conditions                                                                                        |
    | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------|
    | User Acceptance Testing (UAT)        | Representative customer accounts, realistic product and stock information, delivery options, and supported user devices. |
    | Operational Acceptance Testing (OAT) | Production-like infrastructure, monitoring facilities, backup data, recovery procedures, and operational access rights.  |

    Customers use the information and assistance normally available to them, while operational personnel follow established procedures for detecting disruptions and restoring data. To support purchasing evaluations without initiating actual financial transactions, the team may use a simulated payment provider during UAT, allowing customers to evaluate the purchasing workflow, payment information, and order confirmation. However, if the acceptance conditions require demonstrating payment recovery involving the actual provider, the simulated arrangement may not provide sufficient evidence. Additional evaluation using the required external payment testing environment may therefore be necessary.

By evaluating the product under conditions representative of its intended use and operation, acceptance testing can reveal limitations that may remain undetected during evaluations focused primarily on specified product behavior. The nature of these findings depends on the activities performed, the perspectives of the participating stakeholders, and the acceptance requirements against which the observed behavior is evaluated.

## Typical Findings Revealed by Acceptance Testing

Acceptance testing may reveal implementation defects, deficiencies in requirements, unsuitable product behavior, and opportunities for improvement. Some findings concern discrepancies against specifications, whereas others reveal that specified behavior does not adequately support stakeholder needs. The following categories illustrate these differences in the online shop context.

| Category of finding                 | Description                                                                                              | Example from an online shop                                                                  |
|-------------------------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Unfulfilled functional requirements | Implemented behavior does not satisfy established functional acceptance requirements.                    | An unavailable product quantity is rejected without the required explanatory message.        |
| Unmet stakeholder needs             | Implemented capabilities satisfy specified requirements but do not adequately address stakeholder needs. | Delivery information is presented too late to support an informed purchasing decision.       |
| Unsuitable business workflows       | Product behavior does not adequately support intended business activities or processes.                  | Order cancellations require unnecessary manual intervention by business personnel.           |
| Usability limitations               | Users encounter difficulties when performing intended activities under representative conditions.        | Customers have difficulty identifying how to modify product quantities in the shopping cart. |
| Operational limitations             | The product or its supporting arrangements do not adequately support intended operational activities.    | Required system data cannot be restored within the agreed recovery time.                     |
| Unfulfilled contractual obligations | Product capabilities or quality characteristics do not satisfy agreed contractual conditions.            | Order processing does not meet a contractually agreed service level.                         |
| Regulatory non-compliance           | Product behavior or supporting arrangements do not satisfy applicable regulatory requirements.           | Required consumer information is not presented before purchase confirmation.                 |
| Opportunities for improvement       | Stakeholders identify desirable enhancements that are not necessarily required for acceptance.           | Customers prefer entering product quantities directly instead of using adjustment controls.  |

These categories are not mutually exclusive, since an individual finding may affect several aspects of product suitability. A usability limitation, for instance, may also represent an unmet stakeholder need or an unfulfilled regulatory requirement when accessibility obligations apply. The classification and significance of a finding therefore depend on the applicable acceptance requirements, the circumstances in which it was observed, and its consequences for intended use. Where this assessment identifies a defect, the finding should be handled according to the principles established in [Defect Management](../../test_managment/defect_management/defect_management.md). However, stakeholder feedback should not automatically be classified as a defect, since it may concern an unmet need, a newly identified requirement, or a desirable enhancement rather than a discrepancy against an established expectation. Distinguishing between these findings supports appropriate follow-up actions, which may involve correcting implemented behavior, refining requirements, reconsidering acceptance conditions where permitted, or introducing improvements into the product backlog.

!!! example "Distinguishing acceptance testing findings in an online shop"

    During UAT, customers observe that an unavailable quantity is correctly rejected without the required explanatory message. This discrepancy against an established acceptance criterion is associated with the existing defect `DEF-CART-02`. During the same evaluation, customers successfully modify quantities but express a preference for direct entry. Since the current controls satisfy the acceptance criteria, this preference is recorded as stakeholder feedback `FB-AT-01` and associated with the existing backlog item `US-CART-03` rather than classified as an implementation defect.

Identifying the different types of findings associated with acceptance testing requires evaluations that extend beyond checking whether implemented behavior satisfies specified requirements. Acceptance tests must also reflect intended stakeholder activities, representative usage conditions, and applicable acceptance requirements. These considerations guide the design and execution of acceptance tests to obtain evidence relevant to both the expected behavior of the product and its suitability for intended use.

## Acceptance Test Design and Execution

Applying the principles established in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), acceptance test conditions are derived from the relevant test basis and elaborated into test cases or scenarios specifying activities, evaluation circumstances, and expected outcomes. Collaboration between testers and stakeholders helps identify representative workflows as well as alternative and exceptional situations requiring users or operational personnel to respond to unexpected behavior.

| Aspect of acceptance test design       | Focus of evaluation                                                                                      |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------|
| Representative usage scenarios         | Successful completion of intended user activities and business processes.                                |
| Alternative and exceptional scenarios  | Suitability of product behavior when deviations from normal activities occur.                            |
| Business rules and acceptance criteria | Satisfaction of specified conditions governing acceptable product behavior.                              |
| Quality characteristics                | Suitability of usability, accessibility, performance, reliability, and other relevant characteristics.   |
| Operational scenarios                  | Successful performance of intended operational and support activities.                                   |
| Contractual and regulatory conditions  | Fulfillment of applicable obligations through the required evaluations.                                  |

The extent and detail of acceptance test specification depend on the acceptance objectives, product risks, and applicable obligations. Where reproducibility, traceability, or formal evidence is required, evaluations may involve detailed test cases with predefined steps and expected results, whereas broader scenarios may allow participants greater flexibility in performing representative activities and providing feedback on the suitability of the product. Existing testware may also be reused or adapted from earlier testing activities, provided that it adequately supports the acceptance objectives and required evaluation conditions.

!!! example "Designing acceptance tests for an online shop"

    The following extract from the Acceptance Test Specification illustrates how acceptance test conditions for purchasing and operational capabilities are elaborated into test cases.

    | Test condition ID | Test case ID | Acceptance test scenario                     | Expected outcome                                                                                 |
    | ----------------- | ------------ | -------------------------------------------- | ------------------------------------------------------------------------------------------------ |
    | `COND-AT-01`      | `AT-UAT-01`  | Complete a purchase.                         | The customer can complete a purchase and receive accurate order confirmation.                    |
    | `COND-AT-02`      | `AT-UAT-02`  | Modify product quantities in the cart.       | The customer can modify quantities and review the updated cart contents and purchase totals.     |
    | `COND-AT-03`      | `AT-UAT-03`  | Attempt to purchase unavailable stock.       | The unavailable quantity is rejected, and the customer receives the required explanatory message.|
    | `COND-AT-04`      | `AT-UAT-04`  | Recover from an uncertain payment outcome.   | The customer receives appropriate information and can recover without being charged twice.       |
    | `COND-AT-05`      | `AT-OAT-01`  | Restore required system data from a backup.  | The required system data is restored in accordance with the agreed recovery requirements.        |
    | `COND-AT-06`      | `AT-OAT-02`  | Detect and communicate a service disruption. | The disruption is detected and communicated according to established operational requirements.   |

Preparation involves establishing the necessary testware, resources, participants, and evaluation arrangements, including a shared understanding of applicable acceptance criteria and recording procedures. Once these arrangements are established, participants perform the specified activities, observe product behavior, and evaluate actual outcomes against expected results under the established conditions. Applying the principles examined in [Test Execution](../../test_execution/overview.md), they record execution statuses, supporting evidence, observations, and evaluation limitations. Predefined scenarios may also be complemented by exploratory activities that reveal difficulties or unmet needs not anticipated during design. Because these observations may concern matters outside the expected results of a test case, they should be recorded separately from its formal execution status.

!!! example "Executing acceptance tests for an online shop"

    Representative customers, business stakeholders, and operational personnel evaluate Build D (integrated checkout). The simulated payment provider supports the ordinary purchasing workflow, but the external payment testing environment required for recovery testing is unavailable. The following extract from the Acceptance Test Execution Report records the resulting outcomes.

    | Execution ID | Test case ID | Actual result                                                                                                   | Execution status |
    | ------------ | ------------ | ----------------------------------------------------------------------------------------------------------------| ---------------- |
    | `RUN-AT-01`  | `AT-UAT-01`  | The purchase is completed using the simulated payment provider, and accurate confirmation is received.          | Passed           |
    | `RUN-AT-02`  | `AT-UAT-02`  | Cart contents and totals are updated correctly, but customers express a preference for direct quantity entry.   | Passed           |
    | `RUN-AT-03`  | `AT-UAT-03`  | The unavailable quantity is rejected without the required explanatory message.                                  | Failed           |
    | `RUN-AT-04`  | `AT-UAT-04`  | Payment recovery cannot be evaluated because the required external payment testing environment is unavailable.  | Blocked          |
    | -            | `AT-OAT-01`  | The planned backup restoration evaluation has not yet been performed.                                           | Not Run          |
    | `RUN-AT-06`  | `AT-OAT-02`  | The simulated service disruption is detected, and the expected notification is generated.                       | Passed           |

    The failed `AT-UAT-03` provides further evidence for `DEF-CART-02`, while feedback from the passed `AT-UAT-02` is linked to `FB-AT-01` and `US-CART-03`. The blocked `AT-UAT-04` is associated with `IMP-CHK-01`; unlike that attempted evaluation, `AT-OAT-01` has not yet been attempted. These associations preserve traceability without treating feedback or incomplete evaluations as product failures.

When changes are introduced in response to acceptance testing findings, relevant evaluations may need to be repeated to establish whether the identified problems have been resolved and whether the changes have adversely affected previously evaluated behavior. Applying the principles of [Confirmation and Regression Testing](../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md), these subsequent evaluations should preserve traceability between the evaluated product versions, original findings, and corresponding execution results.

Since the design, preparation, execution, and interpretation of acceptance tests require different forms of expertise and stakeholder involvement, effective acceptance testing depends on clearly established responsibilities. Their allocation should reflect not only the knowledge required to perform the evaluations but also the authority required to assess their outcomes and make acceptance decisions.

## Acceptance Testing Responsibilities

Applying the principles established in [Testing Roles and Responsibilities](../../test_managment/test_planning/test_planning.md#testing-roles-and-responsibilities) and the [Whole Team Approach](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), acceptance testing responsibilities are allocated according to the expertise and authority required to establish expectations, perform evaluations, investigate findings, and assess evidence.

| Role                                  | Responsibilities in acceptance testing                                                                                                            |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------|
| End users and customers               | Evaluate whether the product supports intended user activities, practical needs, and representative usage scenarios.                              |
| Business stakeholders                 | Establish or approve business acceptance requirements, evaluate support for business processes, and assess the business implications of findings. |
| Product owners                        | Represent product objectives and stakeholder needs, clarify expected behavior, and prioritize corrections and improvements.                       |
| Operational personnel                 | Evaluate whether the product supports intended deployment, monitoring, maintenance, restoration, and recovery procedures.                         |
| Contractual representatives           | Evaluate whether applicable contractual acceptance conditions and agreed obligations have been satisfied.                                         |
| Regulatory and compliance specialists | Evaluate compliance with applicable requirements and the adequacy of supporting evidence.                                                         |
| Software testers                      | Design acceptance tests, prepare testware, support participating stakeholders, investigate findings, and document execution results.              |
| Test managers                         | Coordinate acceptance testing activities, monitor progress, and communicate results, risks, and limitations affecting the evaluation.             |
| Developers                            | Provide technical support, investigate unexpected behavior, correct defects, and prepare the product for subsequent evaluations.                  |
| Authorized decision-makers            | Assess available acceptance evidence and remaining risks and make acceptance decisions within their assigned authority.                           |

These roles represent areas of responsibility rather than mandatory organizational positions, and their allocation depends on the selected forms of acceptance testing, organizational arrangements, and applicable obligations. For example, a product owner may also act as a business representative, while operational personnel may design and execute operational acceptance tests. Such overlapping responsibilities do not necessarily confer authority to approve acceptance. Responsibility for evaluating business, operational, contractual, or regulatory acceptance conditions may belong to different designated stakeholders, particularly when formal approval or independent assessment is required.

!!! example "Assigning acceptance testing responsibilities for an online shop"

    In the online shop example, testers associate the missing explanatory message with `DEF-CART-02`, while the business representative assesses its impact on purchasing. The product owner prioritizes the required correction separately from the improvement `FB-AT-01` associated with `US-CART-03`, while developers are responsible for investigating the defect and implementing the required correction before subsequent evaluation. To coordinate follow-up activities, the test manager communicates outstanding findings and incomplete evaluations, including `IMP-CHK-01` and the unexecuted backup restoration test. The business acceptance owner and designated operational representative assess the evidence within their respective areas of authority.

Although acceptance testing responsibilities are established according to the expertise and authority of the participating stakeholders, the timing and extent of their involvement depend on how development and delivery activities are organized. Different development approaches therefore influence when acceptance-related activities take place, how stakeholders contribute to these activities, and how the scope of acceptance testing evolves as product capabilities become available.

## Acceptance Testing Across Development Approaches

The organization of acceptance testing depends on how requirements are established, functionality becomes available, and delivery is planned. The development approaches examined in [Sequential Development Models](../../software_development_lifecycle_and_testing/sequential_development_models/overview.md) and [Iterative, Incremental, and Agile Approaches](../../software_development_lifecycle_and_testing/iterative_incremental_agile_approaches/overview.md) influence when acceptance evaluations occur and how their scope evolves. Regardless of the approach, stakeholders may establish acceptance requirements and begin test preparation before executable software becomes available, allowing their expectations to guide subsequent development and evaluation.

| Development approach    | Organization of acceptance testing                                                  | Evaluation focus                                                        |
| ----------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Sequential development  | Acceptance testing is commonly organized as a distinct evaluation before delivery.  | Suitability of the integrated product for its intended use.             |
| Iterative development   | Acceptance-related evaluations are repeated as the product is refined.              | Suitability of refined functionality and effectiveness of improvements. |
| Incremental development | Acceptance testing progressively addresses newly introduced capabilities.           | Suitability of individual increments and their combined functionality.  |
| Agile development       | Acceptance-related evaluations are integrated into ongoing development activities.  | Satisfaction of evolving stakeholder needs and acceptance requirements. |

These approaches do not represent mutually exclusive arrangements, since acceptance testing may combine progressive evaluation, iterative refinement, and dedicated acceptance activities. An Agile team, for example, may develop functionality incrementally, refine it through successive iterations in response to stakeholder feedback, and conduct a formal acceptance evaluation before a major release. The need for such an evaluation depends on the applicable acceptance conditions, product risks, organizational arrangements, and contractual or regulatory obligations rather than solely on the development approach.

!!! example "Organizing acceptance testing throughout online shop development"

    Successive online shop builds enable progressively broader acceptance-related evaluations as relevant capabilities become available.

    | Development stage                 | Acceptance-related evaluation                                                                                              | Evaluation limitations                                                                                   |
    | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
    | Build A (shopping cart service)   | Review established shopping cart requirements and expected business behavior.                                              | Customer interactions cannot yet be evaluated because the user interface is unavailable.                 |
    | Build B (refined cart service)    | Review the corrected stock restriction behavior against established business rules.                                        | Evidence concerns service behavior rather than the complete customer experience.                         |
    | Build C (shopping cart interface) | Evaluate product selection, shopping cart interactions, displayed information, and workflow suitability.                   | The complete purchasing process cannot yet be evaluated because checkout is unavailable.                 |
    | Build D (integrated checkout)     | Evaluate purchasing activities involving shopping cart, checkout, payment, and order processing capabilities.              | Some evaluations depend on the availability of required external services and supporting arrangements.   |
    | Release candidate                 | Consolidate relevant acceptance evidence and perform outstanding business and operational acceptance evaluations.          | Overall acceptance depends on the satisfaction of applicable acceptance conditions.                      |

    Reviews during Builds A and B support acceptance preparation but do not constitute completed UAT. Although the corrected cart service in Build B may enforce stock restrictions correctly, the integrated product evaluated in Build D still lacks the required explanatory message (`DEF-CART-02`). This illustrates why evidence about service behavior does not necessarily establish suitability of the complete customer workflow.

As development progresses, evidence obtained during earlier evaluations may remain relevant to subsequent product versions, provided that the evaluated behavior, applicable requirements, and evaluation conditions remain sufficiently representative. Maintaining traceability between acceptance requirements, testware, execution records, findings, and evaluated builds therefore helps determine whether existing evidence remains applicable or whether additional evaluations are required following changes or integration.

Stakeholder expectations may also guide development before the corresponding functionality is implemented through collaborative approaches such as **Acceptance Test-Driven Development (ATDD)** and **Behavior-Driven Development (BDD)**, examined in [Testing as a Driver for Development](../../software_development_lifecycle_and_testing/testing_as_a_driver_for_development/testing_as_a_driver_for_development.md). Although these approaches use acceptance tests or behavioral examples to establish shared expectations and guide implementation, their application does not eliminate the need for broader acceptance testing when additional user, business, operational, contractual, or regulatory conditions must be evaluated.

Although acceptance-related activities throughout development enable earlier stakeholder feedback and the progressive accumulation of evidence about product suitability, the availability of such evidence does not necessarily establish that all acceptance requirements have been satisfied. Determining the extent to which the evidence supports acceptance requires consideration of its relevance, completeness, and the limitations associated with the conditions under which the evaluations were performed.

## Evaluating Acceptance Testing Evidence and Limitations

Applying the principles established in [Test Monitoring, Control, and Completion](../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), acceptance testing evidence is evaluated against the established acceptance requirements rather than solely through execution status distributions. The following considerations help determine what the available evidence demonstrates about intended use and applicable obligations.

| Evaluation consideration | Assessment focus                                                                                                      |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Acceptance requirements  | Determine which acceptance requirements have been satisfied and which remain unsatisfied or insufficiently evaluated. |
| Test execution results   | Evaluate passed, failed, blocked, and unexecuted acceptance tests in relation to the acceptance objectives.           |
| Acceptance test coverage | Determine the extent to which relevant acceptance requirements, activities, and conditions have been evaluated.       |
| Outstanding defects      | Assess the significance of unresolved defects to the intended use and operation of the product.                       |
| Stakeholder feedback     | Evaluate identified unmet needs, workflow limitations, and improvement opportunities.                                 |
| Remaining risks          | Assess the potential consequences of known deficiencies, limitations, and insufficient evidence.                      |
| Testing limitations      | Consider environmental differences, unavailable dependencies, restricted test data, and other evaluation constraints. |
| Evidence applicability   | Determine whether the available evidence remains relevant to the product version and conditions under consideration.  |

A failed test concerning an essential business process may be more significant than several passed tests addressing less critical activities. Passed tests may reveal additional stakeholder concerns, while blocked and unexecuted tests indicate gaps in evidence rather than demonstrated failures of the corresponding requirements.

!!! example "Evaluating acceptance testing evidence for an online shop"

    The six previously established UAT and OAT cases have the following execution status distribution.

    | Execution status | UAT | OAT | Total |
    | ---------------- | --- | --- | ----- |
    | Passed           | 2   | 1   | 3     |
    | Failed           | 1   | 0   | 1     |
    | Blocked          | 1   | 0   | 1     |
    | Not Run          | 0   | 1   | 1     |
    | Total            | 4   | 2   | 6     |

    Applying the execution metrics and counting conventions examined in [Test Execution](../../test_execution/overview.md), four of the six planned acceptance test cases count as executed, resulting in an execution progress of 66.7% and a pass percentage of 75% among the executed cases. Although these measurements describe the execution progress and outcomes of the selected acceptance test set, they do not establish the proportion of acceptance requirements satisfied or the overall suitability of the product. The team therefore evaluates the available evidence against the corresponding acceptance requirements, as illustrated in the following extract from the Test Completion Report.

    | Acceptance area            | Supporting evidence      | Evaluation finding                                                                           | Assessment      |
    | -------------------------- | ------------------------ | -------------------------------------------------------------------------------------------- | --------------- |
    | Purchasing process         | `AT-UAT-01`, `RUN-AT-01` | The purchase succeeds with simulated payment and accurate order confirmation information.    | Satisfied       |
    | Shopping cart management   | `AT-UAT-02`, `RUN-AT-02` | Product quantities, cart contents, and totals are updated correctly.                         | Satisfied       |
    | Stock restriction handling | `AT-UAT-03`, `RUN-AT-03` | Unavailable quantities are rejected, but the required explanatory message is not displayed.  | Not satisfied   |
    | Payment recovery           | `AT-UAT-04`, `RUN-AT-04` | The external payment testing environment is unavailable, preventing the required evaluation. | Not established |
    | Backup and restoration     | `AT-OAT-01`              | The planned backup restoration test has not yet been executed.                               | Not established |
    | Operational monitoring     | `AT-OAT-02`, `RUN-AT-06` | The simulated disruption is detected, and the expected notification is generated.            | Satisfied       |

The conclusions supported by acceptance testing are limited by the scope of the evaluations, the representativeness of their conditions, and the adequacy of the available evidence, since evaluations involving selected users, scenarios, configurations, and operational procedures cannot necessarily establish suitability across all intended conditions. As discussed in [Acceptance Testing Environment and Conditions](#acceptance-testing-environment-and-conditions), simulated services and simplified arrangements may restrict the conclusions that can be drawn. Although evidence from other test levels may complement these evaluations when it addresses the relevant acceptance objectives, successful evaluations against specified requirements do not independently establish satisfaction of stakeholder needs.

!!! example "Evaluating acceptance testing limitations and outstanding findings for an online shop"

    The successful purchasing scenario evaluated by `AT-UAT-01` demonstrates that customers can complete a purchase and receive accurate order confirmation when the simulated payment provider is used. However, this result does not independently establish successful payment processing or recovery through the actual external service. Similarly, the successful operational monitoring evaluation performed through `AT-OAT-02` demonstrates the expected behavior for the selected disruption scenario without establishing that all operational monitoring requirements have been satisfied.

    Considering these limitations alongside outstanding findings, the team documents the implications and recommended actions in the following extract from the Test Completion Report.

    | Finding reference | Outstanding finding                                | Implications for acceptance                                                                      | Recommended action                                                  |
    | ----------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------| --------------------------------------------------------------------|
    | `DEF-CART-02`     | Missing explanatory message for unavailable stock. | An established acceptance requirement concerning stock restriction handling is not satisfied.    | Correct the defect and perform confirmation and regression testing. |
    | `FB-AT-01`        | Preference for direct product quantity entry.      | An improvement opportunity has been identified, although the evaluated requirement is met.       | Evaluate and prioritize the improvement separately.                 |
    | `IMP-CHK-01`      | External payment testing environment unavailable.  | Insufficient evidence is available concerning payment recovery and duplicate charge prevention.  | Restore the environment and execute `AT-UAT-04`.                    |
    | `AT-OAT-01`       | Backup restoration test not executed.              | The required restoration capability has not yet been demonstrated.                               | Execute the planned operational acceptance test.                    |

The consolidated evaluation of acceptance testing evidence may be presented within the existing **Test Completion Report**, with acceptance-specific assessments, outstanding findings, remaining risks, testing limitations, and recommended actions derived from the associated records. Where organizational, contractual, or regulatory arrangements require a separate acceptance testing report, the relevant information may be presented in that report while maintaining traceability to the underlying testware and findings rather than independently maintaining duplicate records.

Although the evaluation of acceptance testing evidence establishes which acceptance requirements have been satisfied, which remain unsatisfied, and where additional evidence is required, it does not independently determine whether the product should be accepted or released. The resulting assessments, outstanding findings, identified limitations, and recommendations provide the basis on which authorized stakeholders consider the applicable acceptance conditions and remaining risks when making acceptance and release decisions.

## Acceptance and Release Decisions

Authorized stakeholders make acceptance decisions within the applicable organizational, contractual, or regulatory arrangements, using the evidence and recommendations established through testing. Depending on the governing conditions, the following outcomes may be possible.

| Acceptance decision    | Description                                                                                                              |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Acceptance             | The applicable acceptance conditions are satisfied, and any remaining limitations or risks are considered acceptable.    |
| Conditional acceptance | The product is accepted subject to explicitly agreed conditions, restrictions, or outstanding actions.                   |
| Deferred acceptance    | The acceptance decision is postponed until additional evidence, corrections, evaluations, or approvals become available. |
| Rejection              | The product is not accepted because the available evidence demonstrates unacceptable deficiencies or risks.              |

These outcomes are illustrative rather than mandatory statuses. Conditional acceptance may permit deferral of certain corrections or improvements only when the governing arrangements allow it and the responsible stakeholders have the necessary authority. Mandatory contractual or regulatory requirements cannot be disregarded through an internal decision. Within these constraints, stakeholders apply the principles established in [Risk Management](../../test_managment/risk_management/risk_management.md) to distinguish tolerable limitations from conditions that must be satisfied before acceptance. Where separate business, operational, contractual, or regulatory approvals are required, the decision should reflect their individual scope and status.

Acceptance decisions should be documented with sufficient information to establish the evaluated product version, decision scope, responsible stakeholders, supporting evidence, and basis of the decision. Where acceptance is conditional or deferred, the documentation should also identify the applicable restrictions, outstanding actions, assigned responsibilities, and conditions requiring subsequent evaluation. Depending on the governing arrangements, this information may be recorded within an existing approval mechanism or maintained as a separate Acceptance Decision Record associated with the relevant testing evidence.

!!! example "Recording an acceptance decision for an online shop"

    The business acceptance owner and designated operational representative review the Test Completion Report. In this example, overall acceptance requires successful evaluation of stock restriction handling, payment recovery, and backup restoration. The resulting decision is documented in the following extract from the Acceptance Decision Record.

    | Decision element         | Recorded information                                                                                                          |
    | ------------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
    | Decision ID              | `ADR-01`                                                                                                                      |
    | Product under evaluation | Online Shop, Build D (integrated checkout).                                                                                   |
    | Decision scope           | Business and operational acceptance of the planned online shop release.                                                       |
    | Decision-makers          | Business acceptance owner and designated operational representative.                                                          |
    | Supporting evidence      | Test Completion Report and associated execution results, defect records, stakeholder feedback, and testing limitations.       |
    | Acceptance decision      | Deferred acceptance.                                                                                                          |
    | Decision basis           | An acceptance requirement remains unsatisfied, and required payment recovery and backup restoration evidence is unavailable.  |
    | Required corrective work | Resolve `DEF-CART-02` and perform the relevant confirmation and regression testing.                                           |
    | Required evaluations     | Restore the external payment testing environment associated with `IMP-CHK-01` and execute `AT-UAT-04` and `AT-OAT-01`.        |
    | Improvement opportunity  | Evaluate and prioritize `FB-AT-01` in connection with `US-CART-03`, separately from the outstanding acceptance requirements.  |
    | Subsequent review        | Reassess acceptance after the required actions have been completed and the resulting evidence has been evaluated.             |

    Retaining this authorized record preserves the original decision and its basis, allowing subsequent evaluations of a corrected product version to support a new decision without replacing the previous record.

Acceptance decisions should be distinguished from testing completion and release decisions, which address different questions.

| Outcome                       | Focus                                                                                                    |
| ----------------------------- | -------------------------------------------------------------------------------------------------------- |
| Acceptance testing completion | Whether the applicable completion conditions for the acceptance testing activities have been satisfied.  |
| Acceptance decision           | Whether the product is accepted within the scope of the established acceptance conditions.               |
| Release decision              | Whether the product may be made available to its intended users or operational environment.              |

Although these outcomes may be closely related, they do not necessarily occur simultaneously or involve the same decision-makers. Acceptance testing may be completed without acceptance being granted, while an accepted product may remain unreleased because additional release conditions have not yet been satisfied. Conversely, when the governing arrangements permit conditional acceptance, a release decision must account for the associated restrictions, outstanding actions, and remaining risks rather than interpret conditional acceptance as unrestricted approval for release.

!!! example "Relating acceptance and release decisions for an online shop"

    Under the agreed online shop release arrangements, overall business and operational acceptance is mandatory. The deferred decision `ADR-01` therefore prevents approval of the planned release until the required corrections and evaluations support a new acceptance decision. Even if acceptance is subsequently granted, however, release may depend on production environment availability, deployment preparations, release coordination, and additional organizational approvals.

Having examined acceptance testing as the final test level presented in this chapter, readers can refer to the [Levels of Testing: Summary](../summary.md), which consolidates the distinguishing characteristics of the test levels and their complementary contributions to evaluating software quality throughout development.
