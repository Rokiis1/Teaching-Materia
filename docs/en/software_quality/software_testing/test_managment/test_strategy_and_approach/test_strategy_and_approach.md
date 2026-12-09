# Test Strategy and Approach

## Table of Contents: Test Strategy and Approach

- [Test Strategy](#test-strategy)
- [Scope and Levels of Test Strategy](#scope-and-levels-of-test-strategy)
- [Test Approach](#test-approach)
- [Types of Test Approaches](#types-of-test-approaches)
- [Selecting and Combining Test Approaches](#selecting-and-combining-test-approaches)

Establishing a clear direction for testing helps teams align their testing activities with quality objectives, product characteristics, risks, and development practices. A **test strategy** provides this direction, while a **test approach** describes how testing will be carried out within a particular context to achieve the testing objectives. This chapter examines the purpose and scope of test strategies, the different types of test approaches, and the factors that influence their selection and combination. It also explains how strategic testing decisions can be documented at organizational, product, and project levels and how they provide a foundation for test planning. We begin by examining the purpose of a test strategy and its role in guiding testing decisions.

## Test Strategy

A **test strategy** establishes the overall direction, principles, and decisions that guide testing within a defined context. Its purpose is to align testing with quality objectives, product risks, stakeholder expectations, and delivery constraints. By establishing a consistent foundation for testing, it helps teams determine which aspects of software quality require particular attention, where testing effort should be concentrated, and how testing activities should be organized to provide relevant evidence about software quality.

The development of a test strategy builds on the concepts introduced in [Fundamentals of Software Quality](../../../quality_fundamentals/fundamentals_of_software_quality/fundamentals_of_software_quality.md) and [Fundamentals of Testing](../../fundamentals_of_testing/overview.md). Understanding software quality characteristics helps teams establish quality priorities, while testing objectives and testing principles guide decisions about the purpose and extent of testing. For example, an online shop may place particular importance on functional correctness, reliability, security, and usability because these characteristics influence the customer's ability to complete purchases successfully and securely. The following table illustrates how these priorities and other testing considerations may be reflected in strategic decisions.

| Strategic principle                                                                          | Practical meaning                                                                                                                                                                                                 |
|----------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Testing effort should reflect product risks and the importance of application functionality. | Checkout and payment processing receive more testing attention than minor visual inconsistencies because failures in these areas may prevent customers from completing purchases or result in incorrect payments. |
| Repeatable checks should be considered for automation where appropriate.                     | Checks of discount calculations and order totals may be automated so that they can be repeated efficiently when the application changes.                                                                          |
| Testing should consider the impact of software changes.                                      | When discount calculation rules change, testing also considers whether the changes affect cart totals, checkout, and payment amounts.                                                                             |
| Testing results and remaining risks should be communicated to relevant stakeholders.         | If payment processing cannot be fully tested, stakeholders are informed about the missing testing evidence before making a release decision.                                                                      |

Strategic testing decisions are also influenced by how software is developed, integrated, and delivered. As introduced in [Software Development Lifecycle & Testing](../../software_development_lifecycle_and_testing/overview.md), testing activities need to be aligned with the selected development approach. Within sequential development models, a test strategy may establish expectations for reviewing development work products and performing testing at defined stages, whereas within iterative, incremental, and Agile approaches, it may emphasize continuous feedback, frequent evaluation of changes, and repeatable regression testing as the software evolves.

A test strategy provides a foundation for [test planning](../test_planning/test_planning.md), through which strategic decisions are applied to a particular testing effort. For example, a strategy may establish that testing priorities should reflect product risks, while a **test plan** identifies the relevant risks, planned testing activities, and required resources. The extent to which strategic decisions are established in advance depends on the context in which the strategy applies, which may encompass an entire organization or a particular product or project. The following section examines these different scopes and their influence on the purpose and content of a test strategy.

## Scope and Levels of Test Strategy

The scope of a test strategy determines where its decisions apply and which testing activities they are intended to guide. Strategic testing direction may be established at organizational, product, or project levels, depending on organizational expectations, product characteristics, development practices, risks, and the complexity of the testing effort.

An **organizational test strategy** provides a common foundation for testing across products, projects, and development teams. It may establish expectations for risk-based testing, early testing, automation, shared testing infrastructure, responsibilities, and communication of testing results. Individual teams apply these expectations according to their circumstances rather than independently establishing the same principles for every product or project.

A **product test strategy** establishes testing direction according to the characteristics and long-term needs of a particular software product. It is particularly useful when a product is developed and maintained across multiple releases because it allows strategic decisions to remain applicable beyond individual testing cycles. These decisions may address critical business functionality, product architecture, quality priorities, external integrations, supported configurations, and reusable testware.

A **project test strategy** addresses the objectives, dependencies, and constraints of a particular project, including contractual obligations, coordination between development teams and external suppliers, and testing across interconnected systems or delivery phases. Unlike a product test strategy, which may remain applicable throughout the product lifecycle, a project test strategy is generally associated with the objectives and duration of a particular project.

!!! example "Test strategy at different scopes"

    Consider an organization that develops and maintains an online shop, a warehouse management system, and a customer mobile application.

    | Test strategy scope | Example of strategic testing decisions                                                                                                                                                  |
    | ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Organizational      | Establish risk-based prioritization, early testing, maintainable test automation, and consistent reporting practices across all software products.                                      |
    | Product             | Prioritize financial correctness, purchasing continuity, payment integration reliability, and customer data protection within the online shop.                                          |
    | Project             | Establish testing direction for replacing the external payment service, including interoperability evaluation, migration verification, and coordination with the new service provider.  |

These strategy scopes do not constitute a mandatory hierarchy. When an organizational test strategy provides sufficient direction, teams may establish the remaining testing decisions directly through [test planning](../test_planning/test_planning.md). A product or project strategy becomes useful when additional decisions need to remain applicable across multiple testing efforts or when the characteristics of the product or project require more specific direction. Product and project strategies may also coexist or be established independently when no applicable organizational strategy exists. The following diagram illustrates the possible relationships between these strategy scopes and a test plan.

```mermaid
flowchart TD
    O["Organizational Test Strategy"]
    P["Product Test Strategy"]
    J["Project Test Strategy"]
    T["Test Plan"]

    O -.-> P
    O -.-> J
    O -.-> T
    P -.-> J
    P -.-> T
    J -.-> T
```

The dashed arrows represent possible sources of strategic direction rather than required dependencies. When multiple strategies apply, each should establish decisions appropriate to its scope, extending or adapting existing direction without duplicating information already established elsewhere. Any necessary deviations from applicable strategies should be justified and addressed according to organizational governance arrangements.

!!! note "Strategic decisions and documentation"

    Strategic testing direction does not necessarily require a separate Test Strategy document. Strategic decisions may be incorporated directly into a Test Plan when this provides sufficient direction and satisfies applicable organizational, contractual, and regulatory requirements.

While the scope of a test strategy determines where strategic decisions apply, the **test approach** describes how testing is carried out within that context. The following section examines the elements of a test approach and their influence on the selection and organization of testing activities.

## Test Approach

A **test approach** describes how testing is intended to be carried out within a particular context to achieve the testing objectives. While a test strategy establishes the overall direction and principles that guide testing, a test approach translates this direction into decisions about what will be examined, how testing activities will be selected and organized, and what evidence will be obtained to evaluate software quality. A test approach may be established as part of a test strategy or defined in greater detail through test planning, depending on the scope and purpose of the decisions being made.

Defining a test approach involves determining an appropriate combination of testing activities, methods, and techniques. These decisions build on the concepts introduced in the preceding chapters and may address the following elements.

| Element                                                       | Considerations when defining a test approach                                                                                                                  |
| ------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Test levels](../../levels_of_testing/overview.md)            | Determine at which levels software and its interactions should be evaluated.                                                                                  |
| [Test types](../../types_of_testing/overview.md)              | Determine which types of static and dynamic testing should be performed according to the testing objectives, quality characteristics, and software changes.   |
| [Test layers](../../test_layers/overview.md)                  | Determine through which application interfaces or technical layers testing should be performed.                                                               |
| [Test design techniques](../../test_case_design/overview.md)  | Select suitable techniques for identifying test conditions, deriving test cases, and achieving the required coverage.                                         |
| [Test execution](../../test_execution/overview.md)            | Determine a suitable combination of manual and automated test execution.                                                                                      |

These elements address different aspects of testing and should be considered together rather than selected in isolation. For example, an online shop may use automated component tests to evaluate discount calculation rules, API tests to verify their application within purchasing workflows, and UI tests to examine whether the resulting amounts are presented correctly to customers. Each activity provides evidence from a different perspective, allowing the selected combination to address the testing objectives without unnecessarily duplicating testing effort. Not every testing activity requires a decision from every category, and the suitability of a particular combination depends on the evidence required.

A test approach may also address how testing is integrated into software development. This may include adopting practices such as **test-driven development (TDD)**, **acceptance test-driven development (ATDD)**, and **behavior-driven development (BDD)**, introduced in [Testing as a Driver for Development](../../software_development_lifecycle_and_testing/testing_as_a_driver_for_development/testing_as_a_driver_for_development.md). These practices influence when testing activities are performed, how expected software behavior is established, and how testing guides development.

The level of detail within a test approach depends on the scope at which testing decisions are established. At the organizational level, a test approach may define common expectations concerning test levels, early testing, risk-based prioritization, and automation. At the product or project level, these expectations may be adapted to specific quality priorities, architectural characteristics, technical dependencies, and development practices. During [test planning](../test_planning/test_planning.md), the applicable approach is further refined according to the objectives, scope, risks, resources, and constraints of a particular testing effort.

!!! example "Defining a test approach at different scopes"

    Consider an organization that develops and maintains an online shop. Its testing decisions may become progressively more specific as common organizational direction is adapted to the product and applied to a particular testing effort.

    | Context                      | Example of a test approach decision                                                                                                                                                                        |
    | ---------------------------- | -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Organizational Test Strategy | Prioritize risk-based testing, early evaluation of development work products, and maintainable automation at suitable test levels.                                                                         |
    | Product Test Strategy        | Evaluate business calculation rules primarily at the component level, purchasing workflows through the API and UI, and critical external integrations at the system integration level.                     |
    | Project Test Strategy        | When replacing the external payment service, emphasize interoperability testing, transaction integrity, error handling, and recovery behavior.                                                             |
    | Test Plan                    | For a release that modifies discount rules, apply decision table testing to discount eligibility conditions, automate component checks, and evaluate affected purchasing workflows through the API and UI. |

    The increasing level of detail reflects the purpose of the decisions rather than a requirement to establish a separate test approach at every level.

A test approach should provide sufficient direction for selecting and organizing testing activities without requiring every individual test case or execution arrangement to be specified in advance. In addition to determining which testing activities are appropriate, teams need to establish what information, principles, and practices will guide their selection and prioritization. These foundations distinguish different **types of test approaches**, which are examined in the following section.

## Types of Test Approaches

Test approaches can differ according to the information, principles, and methods used to guide testing activities. These differences influence how tests are designed, how testing activities are selected, and where testing effort is concentrated. The ISTQB CTFL v3.1 syllabus identifies seven common types of test approaches **(ISTQB, 2018, Section 5.2.2)**. Although these categories do not represent an exhaustive classification, they provide a useful foundation for understanding different ways of guiding testing decisions. The following table describes these approaches and illustrates how each may be applied when testing an online shop.

| Type of test approach          | Description                                                                                                                              | Online shop example                                                                                                                                                   |
| ------------------------------ | -----------------------------------------------------------------------------------------------------------------------------------------| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Analytical**                 | Testing is guided by the analysis of information such as requirements or product risks.                                                  | Testing discount calculations according to specified requirements and concentrating additional testing effort on payment processing because of its associated risks.  |
| **Model-based**                | Testing is guided by models that represent application behavior, structure, or processes.                                                | Using a state transition model of the order life cycle to derive tests for permitted and prohibited changes between order statuses.                                   |
| **Methodical**                 | Testing follows a predefined collection of checks, quality characteristics, defect categories, or other established testing conditions.  | Using a standardized checkout checklist to examine input validation, navigation, displayed information, and error messages.                                           |
| **Process-compliant**          | Testing follows an established process, standard, or set of organizational testing requirements.                                         | Following an organizational testing process that requires specified security checks and documented testing evidence before releasing payment-related changes.         |
| **Directed (or consultative)** | Testing is guided by the advice, instructions, or knowledge of relevant stakeholders or specialists.                                     | Selecting additional payment scenarios based on recommendations from a payment integration specialist.                                                                |
| **Regression-averse**          | Testing emphasizes detecting unintended effects of software changes through reusable tests and regression testing practices.             | Maintaining automated checks of existing discount calculations, cart totals, and checkout functionality that can be repeated after application changes.               |
| **Reactive**                   | Testing is adapted according to the behavior observed and information discovered during testing.                                         | Exploring the checkout interface and designing additional tests after discovering unexpected behavior when changing product quantities.                               |

These categories distinguish what guides testing decisions rather than prescribing particular test levels, test types, test layers, test design techniques, or execution methods. For example, analytical and model-based approaches may both involve functional testing through the UI or API and include manual or automated test execution, despite relying on different foundations for selecting and designing tests. Even within the same category, testing decisions may be guided by different sources of information. Within the analytical category, **requirements-based testing** uses specified requirements to guide testing, while **risk-based testing** uses identified and assessed product risks to influence the scope, depth, and priority of testing. The use of product risks to guide testing decisions is examined in greater detail in [Risk Management](../risk_management/risk_management.md).

Since different types of test approaches address complementary aspects of testing, these categories are not mutually exclusive. Teams may combine approaches to address different testing objectives within the same testing effort, as examined in the following section.

## Selecting and Combining Test Approaches

The selection of a test approach depends on the testing objectives, characteristics of the application, identified risks, development approach, and available resources. Rather than selecting an approach simply because it is familiar or commonly used, teams should consider how effectively it supports the evaluation of relevant aspects of software quality and provides the evidence needed to achieve the testing objectives. The following table illustrates how different application and project circumstances may influence this selection.

| Application or project circumstances                           | Suitable test approach  | Reason for selection                                                                  |
|----------------------------------------------------------------|-------------------------|-------------------------------------------------------------------------------------- |
| Detailed and clearly defined requirements                      | Analytical              | Requirements provide a basis for identifying test conditions and expected behavior.   |
| Functionality associated with significant product risks        | Analytical (risk-based) | Risk assessments help determine where additional testing effort is needed.            |
| Complex application states, transitions, or workflows          | Model-based             | Models help identify relevant behavior, interactions, and scenarios systematically.   |
| Repeated evaluation against established quality criteria       | Methodical              | Predefined checks support consistent evaluation across different features or releases.|
| Mandatory organizational or regulatory testing requirements    | Process-compliant       | Testing must satisfy applicable processes, standards, and documentation requirements. |
| Functionality requiring specialized knowledge                  | Directed                | Specialists can help identify important conditions that might otherwise be overlooked.|
| Frequent changes to existing functionality                     | Regression-averse       | Reusable tests help detect unintended effects of changes.                             |
| Incomplete requirements or insufficiently understood behavior  | Reactive                | Testing can adapt as additional information about the application becomes available.  |

Although particular circumstances may favor certain test approaches, combining approaches allows teams to address complementary testing needs that may not be adequately covered by a single approach. For example, specified requirements provide a basis for evaluating expected behavior but may not identify every significant product risk or unexpected interaction between application features. Supplementing requirements-based testing with risk-based, model-based, or reactive approaches can help address these limitations by directing testing effort toward additional conditions, interactions, and behaviors that require evaluation.

!!! example "Combining test approaches for an online shop release"

    An upcoming online shop release introduces changes to discount eligibility and checkout calculations. The team combines several test approaches to evaluate the new functionality and its potential impact on existing application behavior.

    | Selected test approach          | Application within the release                                                                                                              |
    |---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------- |
    | Analytical (requirements-based) | Examine the specified discount eligibility conditions and calculation rules to determine which conditions need to be tested.                |
    | Analytical (risk-based)         | Concentrate additional testing effort on incorrect order totals and payment amounts because of their potential consequences.                |
    | Model-based                     | Use a checkout workflow model to identify scenarios involving cart updates, discount application, order confirmation, and payment.          |
    | Regression-averse               | Maintain reusable checks of existing discount calculations and checkout functionality to detect unintended effects of the changes.          |
    | Reactive                        | Explore combinations of cart updates and discount application to investigate unexpected behavior and identify additional testing conditions.|

    Combining test approaches does not necessarily require separate sets of tests, as an individual test may serve multiple purposes. For example, an automated test derived from the discount requirements may also address an identified product risk and become part of the regression test suite. Recognizing these relationships helps the team achieve complementary testing objectives without unnecessarily duplicating testing effort.

When selecting and combining test approaches, teams should also consider whether the resulting testing activities address the different perspectives from which software quality needs to be evaluated. The **Testing Quadrants** provide a supporting model for examining the purpose and balance of these activities by distinguishing business-facing from technology-facing testing and activities that support development from those that critique the product. Considering these perspectives together can help teams identify areas that may require additional testing attention.

![Testing Quadrants showing business-facing and technology-facing testing activities that support development or critique the product](./assets/images/test_quadrants.png)

Returning to the online shop example, the team may have extensive automated component tests that verify discount calculation rules but insufficient testing of how customers interact with discounts during checkout. The Testing Quadrants can help the team recognize this imbalance and consider additional activities that evaluate the application from the customer's perspective. However, the quadrants serve as a framework for examining testing activities rather than prescribing a testing sequence or requiring equal testing effort in each area. Consequently, addressing all four quadrants does not, by itself, establish that the selected testing activities are sufficient to achieve the testing objectives.

The suitability of a test approach depends not only on its ability to address the testing objectives but also on whether the selected testing activities can be performed effectively within the available environments, test data, tools, technical interfaces, and team capabilities. Where limitations exist, teams may adapt their approach by selecting alternative testing activities that provide some of the required evidence while identifying and communicating any remaining gaps. For example, if the external payment test service is unavailable, simulated payment responses may allow the team to evaluate how the checkout functionality handles successful and declined transactions. Although such testing provides evidence about the application's handling of payment responses, it does not establish that communication with the actual payment service works correctly. The remaining integration testing needs should therefore be considered when adapting the approach and evaluating the evidence obtained.

Once suitable test approaches have been selected and their practical limitations understood, the resulting decisions should be documented so that the people involved can understand and apply them consistently. Among the factors that guide these decisions, risks are particularly important because they influence which aspects of software quality require greater testing attention and how testing effort should be distributed. Understanding how risks are identified, assessed, monitored, and addressed is therefore essential to selecting and adapting test approaches effectively. These considerations are examined in the following chapter, [Risk Management](../risk_management/risk_management.md).
