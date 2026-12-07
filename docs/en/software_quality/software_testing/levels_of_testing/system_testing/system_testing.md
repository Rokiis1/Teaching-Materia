# System Testing

## Table of Contents: System Testing

- [System Testing Objectives and Test Basis](#system-testing-objectives-and-test-basis)
- [System Boundaries and Scope](#system-boundaries-and-scope)
- [System Testing Types and Behavioral Scope](#system-testing-types-and-behavioral-scope)
- [System Testing Environment and Conditions](#system-testing-environment-and-conditions)
- [Typical Failures Revealed by System Testing](#typical-failures-revealed-by-system-testing)
- [System Test Design, Execution, and Observation](#system-test-design-execution-and-observation)
- [System Testing Responsibilities](#system-testing-responsibilities)
- [System Testing Across Development Approaches](#system-testing-across-development-approaches)
- [Evaluating System Testing Evidence and Limitations](#evaluating-system-testing-evidence-and-limitations)

**System testing** provides a broader perspective on software quality by examining how the capabilities of an integrated product operate together under relevant conditions. Although individual components and their interactions may have been evaluated successfully, the resulting system may exhibit behavior that becomes apparent only when its functionality is exercised within a broader operational context. Understanding the purpose of these evaluations and the information on which they are based provides the foundation for designing and conducting system tests.

## System Testing Objectives and Test Basis

**System testing** is a test level that evaluates the overall behavior and capabilities of an integrated system or product against its specified functional and non-functional requirements **(ISTQB, 2024, Section 2.2.1)**. Unlike [Component Testing](../component_testing/component_testing.md), which evaluates individual components, and [Component Integration Testing](../component_integration_testing/component_integration_testing.md), which examines their interactions, system testing treats the integrated system within its defined boundary as the **test object**. This does not require every capability to participate in each test or all planned functionality to have been implemented, since an evaluation may address a particular capability or the functionality available in an integrated product increment.

In accordance with the principles established in [Test Objectives](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-objectives), system testing examines whether the product maintains its specified behavior across related operations and relevant operating conditions, revealing failures that may escape more isolated evaluations and providing evidence about product quality and remaining risks. To support these objectives, the **test basis** provides information about expected system behavior, operating conditions, constraints, and potential failures. Its relevance depends on the product and testing objectives rather than the availability of a particular documentation format. The following table illustrates common sources of information from which system test conditions and test cases may be derived, while the principles supporting their derivation are examined in greater detail in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md).

| Test basis                                                                        | Contribution to system testing                                                            |
| ----------------------------------------------------------------------------------| ------------------------------------------------------------------------------------------|
| System specifications, legal and regulatory requirements                          | Required functionality, quality characteristics, compliance obligations, and constraints. |
| User stories, acceptance criteria, use cases, and business process descriptions   | Expected system behavior, actor interactions, alternative paths, and business outcomes.   |
| Architecture descriptions and behavioral models                                   | Technical dependencies, system states, and structural constraints.                        |
| Product risk information                                                          | Potential failures and consequences that influence testing priorities.                    |
| Operational documentation                                                         | Intended system usage and operating conditions.                                           |

!!! example "Evaluating integrated purchasing functionality in an online shop"

    Consider an eligible merchandise subtotal of €100 that receives a 10% promotional discount. Component testing may establish that the discount calculation component returns €10, while component integration testing may establish that the shopping cart receives and processes this value correctly. System testing evaluates whether the integrated online shop applies the discount according to its specified purchasing behavior, including whether the discounted merchandise subtotal of €90 is reflected consistently in checkout and the resulting order. If checkout uses the original merchandise subtotal instead, the customer may receive an incorrect purchase total despite successful tests of the calculation and its transfer to the cart.

    Alternatively, a system test may evaluate whether applying the promotional discount produces the correct shopping cart subtotal without completing the purchase. Both evaluations constitute system testing because their objectives concern the specified behavior of the integrated online shop, even though they exercise different portions of its functionality.

Since the distinction between these test levels depends on the test object and objectives rather than the length of the workflow, the system boundary and testing scope need to be established.

## System Boundaries and Scope

Building on the concept of the [System Under Test (SUT)](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#system-under-test-sut), the **system boundary** identifies which elements belong to the integrated product and which remain external to it. The inclusion of services, interfaces, and data stores depends on the defined test object and architecture rather than their physical location or deployment arrangement. While the system boundary establishes what constitutes the system, the **testing scope** identifies which capabilities, workflows, quality characteristics, and operating conditions are selected for evaluation. As discussed in [Test Scope and Objectives](../../test_managment/test_planning/test_planning.md#test-scope-and-objectives), scope decisions reflect the objectives and circumstances of a particular testing effort, including changed functionality, product risks, supported configurations, and available testing evidence. Consequently, different testing activities may address different aspects of the same integrated product without changing its system boundary.

Although external systems and services remain outside the defined system boundary, their behavior may influence the operation of the integrated product. System testing may therefore evaluate how the system processes external responses, handles dependency unavailability, and maintains appropriate internal states when communication problems occur. Depending on the testing objectives and required operating conditions, these evaluations may involve actual external dependencies or controlled substitutes without requiring an evaluation of their internal operation.

!!! example "Defining the online shop boundary and testing scope"

    When the integrated online shop constitutes the test object, its boundary includes the customer interface, product catalogue, shopping cart, discount calculation, checkout, order processing, customer profile functionality, and application database, while the external payment provider remains outside this boundary. The following diagram illustrates how different testing scopes can be established within the same system boundary.

    ![System testing scope and boundaries](./assets/images/system_testing_scope_boundaries.png)

    Following changes to shopping cart management and promotional discounts, a system testing activity may concentrate on these capabilities and their effects on related system behavior (Testing Scope A). Another testing activity may focus on checkout and order processing, evaluating whether the shop handles payment outcomes correctly and maintains consistent order information (Testing Scope B). The highlighted capabilities represent the primary focus of each testing activity rather than the only system elements involved during execution.

    If the shopping cart service were instead evaluated as an independently developed product against its own system requirements, it could constitute a system in its own right. In this case, the system boundary would differ because the test object itself had changed rather than merely the testing scope.

Once the system boundary and testing scope have been established, the next consideration is which types of behavior to evaluate and how much of the system's functionality to exercise.

## System Testing Types and Behavioral Scope

System testing applies the concepts introduced in [Types of Testing](../../types_of_testing/overview.md) to the integrated product. **Functional testing** evaluates whether the system provides its specified functionality, while **non-functional testing** evaluates how well the system performs its functions and satisfies other specified quality characteristics. These testing types may address the same system capability from different perspectives, such as the correctness of an order and the response time of its creation. The individual quality characteristics and approaches to their evaluation are explored in greater detail in [Quality Attributes and Evaluation](../../../quality_attributes_and_evaluation/index.md). While testing types identify the aspects of behavior being evaluated, the **behavioral scope** describes the extent of related functionality exercised, from an individual capability to a complete business workflow. Functional and non-functional evaluations can address either scope.

**End-to-end testing** evaluates a sequence of related operations from a defined initial action or event through an expected final outcome, helping reveal problems that become apparent only when multiple capabilities participate in the same workflow. The beginning and end of the workflow depend on the business process and testing objectives rather than the number of components involved. Consequently, end-to-end testing does not require every system capability to participate, and not every system test needs to evaluate an end-to-end workflow. Such a workflow may also extend beyond the boundary of an individual system when its completion depends on operations performed by external systems. Its extent therefore does not itself determine the test level, which depends on the defined test object and objectives of the evaluation.

!!! example "Evaluating online shop behavior at different scopes"

    Consider the purchasing functionality of the online shop. Functional and non-functional evaluations may address individual capabilities or complete purchasing workflows, as illustrated below.

    | Behavioral scope             | Functional evaluation                                                                                                              | Non-functional evaluation                                                                                              |
    | ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
    | Individual system capability | Applying an eligible promotional discount produces the correct shopping cart subtotal.                                             | Recalculating the shopping cart subtotal satisfies the specified response time requirement.                            |
    | Complete purchasing workflow | Product selection, discount application, checkout, payment, and order creation collectively produce the expected purchase outcome. | Completing the purchasing workflow satisfies the specified response time requirements under a representative workload. |

    Successful evaluation of discount application does not establish that the discount remains correctly applied throughout checkout and order creation. Similarly, satisfactory response times for individual operations do not necessarily establish that the complete purchasing workflow satisfies its performance requirements.

The selected testing types and behavioral scope determine the environmental and execution conditions needed to obtain meaningful results, as examined in the following section.

## System Testing Environment and Conditions

The **system testing environment** should represent the intended production environment as closely as practical according to the testing objectives **(ISTQB, 2024, Section 2.2.1)**. The required degree of representativeness depends on the conclusions the evaluation is intended to support: smaller-scale infrastructure or a controlled dataset may suffice for a functional test but be unsuitable for evaluating production performance requirements. More specifically, the environment provides the infrastructure, software, configurations, and supporting services needed to operate the system, whereas execution conditions include the data states, workloads, concurrent operations, and dependency responses established for a particular test. Even in the same environment, these conditions may produce different outcomes, as illustrated in the following table.

| Environmental or execution condition  | Potential influence on system behavior                                                                                        |
| --------------------------------------| ------------------------------------------------------------------------------------------------------------------------------|
| Infrastructure and network conditions | Processing resources, storage, latency, and communication interruptions affect performance, capacity, and recovery.           |
| Software versions and configuration   | Software compatibility, permissions, regional settings, and feature settings influence available functionality and behavior.  |
| Test data and workload                | Data volumes, existing states, and concurrent operations influence processing, resource utilization, and data consistency.    |
| External dependencies                 | Service availability, responses, and processing restrictions affect dependent operations.                                     |

Suitable conditions depend on the testing objectives, requirements, and product risks. An order cancellation test may require an order in a suitable state and a customer with appropriate permissions, whereas a recovery test may deliberately introduce a network interruption. Controlled test data and dedicated environments can support such evaluations without unintended effects on operational systems. The general arrangements are addressed in [Test Environment and Resource Planning](../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning).

When actual external dependencies cannot reliably reproduce particular responses, delays, or exceptional states, **simulated dependencies**, including the test doubles introduced in [Fundamentals of Testing Level 1: System Under Test (SUT)](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#system-under-test-sut) and more extensive service virtualization solutions, can improve [testability](../../fundamentals_of_testing/2_level/2_fundamentals_of_testing.md#testability) by making these conditions controllable and repeatable. However, the suitability of a substitute depends on how accurately it represents the dependency behavior relevant to the testing objectives. A substitute that reproduces successful payment responses, for example, may omit processing delays or recovery behavior of the actual provider.

!!! example "Simulating an uncertain payment outcome"

    A simulated payment provider may record a successful payment but withhold its response to the online shop. From the perspective of the shop, the payment outcome is therefore uncertain. The team can examine whether the shop maintains an appropriate payment state, avoids treating the missing response as a confirmed payment failure, and follows the specified recovery procedure without initiating an unintended duplicate payment.

These environmental and execution conditions determine which failures can become observable, providing the context for the failure categories examined in the following section.

## Typical Failures Revealed by System Testing

Even when individual components operate correctly under their tested conditions, the integrated product may fail to satisfy system requirements. Problems in application logic, component interactions, shared data, configuration, or the coordination of operations may affect individual capabilities, complete business workflows, or specified non-functional characteristics. However, observing a **failure** during system testing does not necessarily identify the underlying defect. For example, an incorrect payable amount displayed during checkout may result from an incorrect discount calculation, the transfer of outdated shopping cart information, or the use of an incorrect amount during order processing. The following table illustrates how failures can manifest across different aspects of online shop behavior.

| Failure category                            | Example in the online shop                                                                                                                      |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------|
| Functional and business workflow failures   | A qualifying promotional discount is omitted, or successful payment does not result in order creation.                                          |
| Data and state inconsistencies              | A declined payment results in an order being marked as paid, or stored order information differs from the purchase confirmation.                |
| Compatibility and configuration failures    | Checkout fails under a supported browser, operating system, or regional configuration.                                                          |
| Reliability, recovery, and upgrade failures | Retrying an interrupted purchase creates a duplicate order, or a software upgrade causes previously stored information to become unavailable.   |
| Performance and scalability failures        | Order processing exceeds specified response times or fails to achieve the required capacity as infrastructure resources increase.               |
| Usability and accessibility failures        | Customers cannot identify how to correct invalid delivery information or complete checkout using keyboard navigation.                           |
| Security failures                           | A customer retrieves order information belonging to another customer without authorization.                                                     |

These categories are neither mutually exclusive nor exclusive to system testing. An incorrect system state may also prevent completion of a business workflow, and the defect responsible for either failure may be detectable at another test level. Moreover, as discussed in [Defect Management in Software Testing](../../test_managment/defect_management/defect_management.md#defect-management-in-software-testing), an unexpected test outcome does not necessarily indicate a product defect. Incorrect test data, an unavailable dependency, or an unsuitable test configuration may account for a discrepancy between expected and observed behavior, while an unreliable [test oracle](../../fundamentals_of_testing/2_level/2_fundamentals_of_testing.md#test-oracles) may lead to an incorrect expected result. Determining whether an observed outcome represents a system failure therefore requires considering the applicable requirements, the reliability of the expected result, and the conditions under which the test was executed. Further investigation and more focused testing may then be necessary to establish the cause of the observed behavior. The diversity of potential failures therefore influences the selection of test design techniques, execution methods, and observation points.

## System Test Design, Execution, and Observation

System test design involves deriving test conditions and test cases that address the specified behavior and characteristics of the integrated product. **Black-box testing techniques** are commonly applied using requirements, business processes, and behavioral models, with product risks guiding priorities, while **experience-based testing techniques** complement these evaluations by drawing on testers’ knowledge to examine situations not fully represented in the test basis. Although black-box techniques do not require implementation knowledge, architectural understanding can help identify dependencies, select observation points, and investigate failures. **White-box testing techniques** may also be applied when objectives concern structural characteristics of the integrated system.

The selection and combination of these techniques depend on the testing objectives and characteristics being evaluated rather than the test level alone, following the principles established in [Test Strategy and Approach](../../test_managment/test_strategy_and_approach/test_strategy_and_approach.md#selecting-and-combining-test-approaches). The individual techniques and their application to test derivation are examined in greater detail in [Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md), [Experience-Based Testing Techniques](../../test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md), and [White-Box Testing Techniques](../../test_case_design/white_box_testing_techniques/white_box_testing_techniques.md).

!!! example "Selecting complementary techniques for checkout"

    Consider the checkout functionality of the online shop. Different testing techniques may be combined to evaluate its business rules, purchasing workflows, and potentially problematic operating scenarios.

    | Testing technique                                    | Application in system testing                                                                                                                        |
    | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Equivalence partitioning and boundary value analysis | Evaluate promotional discounts using different purchase amounts, including values around the minimum qualifying amount.                              |
    | Decision table testing                               | Evaluate combinations of promotional conditions, customer eligibility, and product restrictions.                                                     |
    | State transition and use case testing                | Evaluate payment and order state transitions, successful purchasing workflows, and alternative paths.                                                |
    | Experience-based testing techniques                  | Investigate potentially problematic purchasing scenarios using tester experience, known failure patterns, checklists, and exploratory activities.    |

Once test conditions and test cases have been derived, the testing objectives influence how the system is exercised and where evidence of its behavior is obtained. **Interaction points** provide access to the functionality being evaluated, while **observation points** provide information about the resulting behavior and system states. These points need not coincide, since an operation initiated through one interface may produce outcomes that can be observed through another interface or within the system itself. Importantly, **the architectural layer does not determine the test level.** An application programming interface (API) test of an isolated service may constitute component testing, whereas an API test exercising the integrated product may constitute system testing. Similarly, exercising software through its user interface does not automatically make an evaluation a system test, since its classification depends on the defined test object and testing objectives. The different testing perspectives associated with architectural layers are explored in greater detail in [Test Layers](../../test_layers/overview.md).

Depending on the outcomes to be verified, externally accessible interfaces may provide sufficient evidence, while database queries, application logs, and other internal observations can complement these evaluations by revealing information that is not otherwise visible. Such observations may contribute directly to the evaluation of expected outcomes or support the investigation of unexpected behavior without necessarily forming part of the criteria used to determine whether a test has passed.

!!! example "Exercising and observing a purchasing workflow"

    Consider a customer completing a purchase in the online shop. The expected outcomes may include presenting an accurate purchase confirmation, making the resulting order available to the customer, and maintaining consistent order and payment information. The following diagram illustrates how the integrated application can be exercised and its resulting behavior observed through different interaction and observation points.

    ![System testing across application layers](./assets/images/system_testing_across_layers.png)

    A purchase initiated through the user interface may be evaluated using different observation points according to the expected outcomes:

    | Observation point | Evidence obtained                                                   |
    | ----------------- | --------------------------------------------------------------------|
    | User interface    | Displayed purchase details and confirmation messages.               |
    | Application API   | Returned purchase outcomes, order details, and status information.  |
    | Database          | Stored product quantities, payable amounts, and payment states.     |
    | Application logs  | Processing events and information supporting failure investigation. |

    These observations provide complementary evidence, since a correct purchase confirmation does not necessarily establish that the stored order is correct, just as correct stored information does not establish that the customer received an understandable confirmation. Nevertheless, using every available observation point is unnecessary when a smaller set provides sufficient evidence. For example, retrieving the resulting order through a supported API may establish its correctness without requiring direct database access.

System tests may be performed manually or through automation according to their objectives, execution frequency, and technical characteristics. Automated tests can support repeated evaluation of established business workflows and system behavior, while manual testing remains valuable for activities requiring investigation, human judgment, or evaluation of characteristics that are difficult to assess automatically. These approaches can therefore complement one another, as discussed in [Selecting and Combining Test Execution Approaches](../../test_execution/2_level/2_test_execution.md#selecting-and-combining-test-execution-approaches). The expertise required for these activities influences how system testing responsibilities are distributed among the participants involved.

## System Testing Responsibilities

System testing is often performed or coordinated by software testers, but evaluating an integrated product may require collaboration among participants with different expertise. As discussed in [Independence of Testing](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#independence-of-testing), an **independent testing perspective** can help challenge assumptions made during implementation and identify situations that may not have been considered by those developing the system. However, independence is not mandatory and does not exclude developers from designing and executing system tests. Applying the principles of the [Whole Team Approach](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), participants may contribute according to their knowledge and expertise, while the practical distribution of responsibilities can be established through the arrangements discussed in [Testing Roles and Responsibilities](../../test_managment/test_planning/test_planning.md#testing-roles-and-responsibilities). The following table illustrates how different participants may contribute to system testing.

| Participant                                 | Contribution to system testing                                                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Software testers                            | Analyze the test basis, design and execute system tests, evaluate integrated behavior, and investigate unexpected outcomes.                       |
| Developers                                  | Contribute to system test design and execution, investigate technical causes of failures, and support testability, observability, and automation. |
| Business representatives                    | Clarify business workflows, rules, requirements, and expected outcomes.                                                                           |
| Operations and infrastructure specialists   | Support representative environments, system configurations, operating conditions, and infrastructure-related evaluations.                         |
| Quality specialists and specialized testers | Contribute expertise in areas such as performance, security, reliability, usability, and accessibility.                                           |

These contributions may overlap, and a single participant may undertake several responsibilities depending on the team's organization and available expertise. The involvement of a particular participant does not determine the test level, since business representatives, for example, may contribute to system testing by clarifying specified business rules and expected system behavior without necessarily performing acceptance testing.

!!! example "Collaborating in the evaluation of payment recovery"

    Consider the evaluation of an interrupted payment operation in the online shop. Software testers may design scenarios involving missing payment responses and verify the resulting payment and order states, while business representatives clarify the expected recovery behavior. Developers may support the simulation of payment responses and investigate unexpected state transitions, and operations and infrastructure specialists may help establish the network conditions required to reproduce communication interruptions.

As integrated capabilities and testing needs emerge, the distribution of these responsibilities may change according to the timing and organization of development and testing activities.

## System Testing Across Development Approaches

In [Sequential Development Models](../../software_development_lifecycle_and_testing/sequential_development_models/overview.md), system test analysis and design may begin when suitable test basis information becomes available, while broader dynamic system testing typically takes place after substantial integration. In [Iterative, Incremental & Agile Approaches](../../software_development_lifecycle_and_testing/iterative_incremental_agile_approaches/overview.md), system testing may recur as integrated capabilities are introduced and refined, with successive evaluations addressing new functionality, changes, and interactions with existing capabilities.

Regardless of the development approach, the availability of integrated functionality does not necessarily mean that all relevant system tests can be performed, since particular evaluations may additionally require suitable test data, configurations, external dependencies, or operating conditions. For example, an integrated checkout capability may be available for functional evaluation before the infrastructure and workload required for representative performance testing have been established.

!!! example "System testing as the online shop evolves"

    The following diagram illustrates how testing opportunities evolve as successive capabilities become available within the integrated online shop.

    ![System testing across product increments](./assets/images/system_testing_across_product_increments.png)

    Initially, the isolated shopping cart service may be evaluated through component testing and component integration testing. Once it becomes part of an integrated online shop increment, system testing can address the available customer shopping cart operations. The subsequent introduction of checkout, payment handling, and order processing provides opportunities to evaluate increasingly extensive purchasing workflows, while an integrated release candidate may support broader evaluations of business processes and relevant quality characteristics. However, successful evaluation of shopping cart functionality does not establish that its behavior remains correct after checkout is introduced. Even when the shopping cart itself remains unchanged, its participation in newly available workflows may expose previously unexamined interactions or introduce unintended changes to existing system behavior.

As the integrated product evolves, previously established system tests can contribute to [regression testing](../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md#regression-testing), while additional tests address newly available capabilities, modified behavior, and expanded business workflows. Rather than repeating a fixed or progressively larger set of tests, successive evaluations can be tailored to the changes, their potential impact on existing behavior, and associated product risks. These activities may also overlap with component and integration testing when different portions of the product reach different stages of development and integration. Since testing evidence reflects the functionality and conditions evaluated at a particular stage of development, its relevance and limitations need to be considered when drawing conclusions about the integrated product.

## Evaluating System Testing Evidence and Limitations

A passed system test provides evidence that the expected outcome was observed under the tested conditions, so its significance depends on the evaluation objectives, system version, testing scope, and execution conditions rather than the pass status alone. The extent to which the objectives have been addressed can be examined using [Test Coverage](../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage). Depending on the objectives, system testing coverage may concern requirements, business workflows, system states, supported configurations, or other identified aspects of system behavior. However, coverage of a requirement does not necessarily mean that every condition associated with it has been examined. For example, successfully evaluating a purchasing requirement under normal payment conditions does not establish that the same requirement is satisfied when payment responses are delayed or communication is interrupted. Similarly, evidence from earlier versions or different operating conditions may require reassessment when changes affect previously evaluated behavior. Tests using simulated dependencies support conclusions about the represented behavior rather than compatibility with the actual external systems, as illustrated in the following example.

!!! example "Interpreting online shop system testing evidence"

    The following successful evaluations illustrate the conclusions supported by particular results and the uncertainty that remains.

    | Evaluation outcome                                                             | Supported conclusion                                                                            | Remaining uncertainty                                                                     |
    | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
    | Selected purchasing workflows complete as expected.                            | The examined purchasing paths satisfy their expected outcomes.                                  | Other workflow paths and exceptional conditions remain unevaluated.                       |
    | Cart and order information remain consistent during the tested operations.     | Information is consistent for the examined operations.                                          | Concurrent modifications and other data states remain unevaluated.                        |
    | Payment recovery succeeds with a simulated provider.                           | The shop handles the represented recovery condition according to the expected behavior.         | Recovery involving the actual provider remains unverified.                                |
    | Checkout response times meet requirements under a specified workload.          | The response time requirement is satisfied under the tested workload and configuration.         | Other workloads and configurations remain unevaluated.                                    |
    | Selected attempts to access another customer's order information are rejected. | The system enforces the applicable authorization requirements for the examined access attempts. | Other access paths, user permissions, and security-related conditions remain unevaluated. |

The sufficiency of system testing evidence depends on the testing objectives, applicable [Entry and Exit Criteria](../../test_managment/test_planning/test_planning.md#entry-and-exit-criteria), and associated product risks. Since exhaustive evaluation is generally impractical, remaining uncertainty does not necessarily indicate insufficient testing. Applying the principles established in [Risk Management](../../test_managment/risk_management/risk_management.md), unevaluated conditions should be considered in relation to their potential consequences: limited evidence concerning a minor display preference may be less significant than limited evidence concerning payment recovery or unauthorized access to customer information. A high pass rate may therefore conceal important gaps in high-risk areas, making it necessary to consider outstanding defects, unexecuted or blocked tests, environmental differences, and partially evaluated quality characteristics alongside successful results. These considerations inform the evaluation and communication of results discussed in [Test Completion and Completion Reporting](../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-completion-and-completion-reporting).

System testing contributes to assessments of product quality and release readiness without proving the absence of defects or independently establishing readiness, which also depends on evidence from other testing levels and considerations beyond system testing. A system that satisfies its specified requirements may still require acceptance evaluation to determine whether it meets stakeholder needs and is suitable for its intended use. Likewise, successful system testing does not necessarily establish that interactions with external systems satisfy applicable interface and communication requirements. The following chapter examines these interactions through [System Integration Testing](../system_integration_testing/system_integration_testing.md).
