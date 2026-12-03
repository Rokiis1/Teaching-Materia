# Level 2

## Table of Contents: Iterative, Incremental, and Agile Approaches

- [Planning Testing Across Iterations and Increments](#planning-testing-across-iterations-and-increments)
- [Collaborating on Requirements and Acceptance Criteria](#collaborating-on-requirements-and-acceptance-criteria)
- [Designing, Preparing, and Executing Tests](#designing-preparing-and-executing-tests)
- [Evolving Test Coverage Across Iterations and Increments](#evolving-test-coverage-across-iterations-and-increments)
- [Using Test Results and Feedback to Adapt Subsequent Work](#using-test-results-and-feedback-to-adapt-subsequent-work)
- [Evaluating Test Completion and Release Readiness](#evaluating-test-completion-and-release-readiness)

**Iterative, Incremental, and Agile Approaches Level 2** examines how teams organize and carry out testing as software is progressively refined and extended. It follows testing from planning across iterations and increments and collaborating on requirements and acceptance criteria through test preparation and execution as the product evolves. It also examines how teams evaluate changes and newly integrated functionality, use test results and stakeholder feedback to adapt subsequent work, and assess test completion and release readiness.

## Planning Testing Across Iterations and Increments

In iterative, incremental, and Agile development, **test planning** needs to account for the progressive evolution of the product. The planning considerations introduced in [Test Management: Test Planning](../../../test_managment/test_planning/test_planning.md) remain relevant, but the level of detail depends on the available information and the development objectives under consideration. Broader testing objectives can be established for anticipated product functionality, while detailed planning takes place as individual portions of work are selected and sufficiently understood.

In iterative development, test planning commonly contributes to two complementary planning activities known as **release planning** and **iteration planning** **(ISTQB, 2024, Section 5.1.2)**. Release planning establishes the broader direction for testing, while iteration planning determines the testing activities required to address more immediate development objectives. Teams that organize development through a continuous flow of work rather than fixed iterations can apply similar planning considerations to selected work items, upcoming increments, or delivery objectives. The following diagram illustrates the relationship between release and iteration planning and how information obtained during development influences subsequent planning decisions.

![Release and Iteration Test Planning](./assets/images/release_and_iteration_test_planning.png)

When determining the testing scope for a particular portion of work, teams need to consider both the proposed changes and their potential effects on existing functionality. Applying **risk-based testing**, as discussed in [Test Management: Risk Management](../../../test_managment/risk_management/risk_management.md), helps establish testing priorities across these affected areas. The resulting scope influences testing effort estimates, resource allocation, and the amount of development work that can realistically be undertaken. Its feasibility also depends on the availability of the required environments, test data, resources, and tools. As discussed in [Test Management: Test Environment and Resource Planning](../../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), dependencies requiring substantial preparation or coordination should be identified early and may need to be addressed during release planning rather than postponed until the associated functionality is selected for development. The following example illustrates how these considerations can be applied across successive iterations and increments.

!!! example "Planning testing for an evolving online shop"

    An online shop team has developed a product catalogue that enables customers to browse and search for products. The anticipated development work involves introducing a shopping cart, refining its behavior, and subsequently adding checkout functionality.

    During **release planning**, the team establishes broader testing considerations for the anticipated development work.

    | Planning consideration | Identified testing needs                                                                                         |
    | ---------------------- | -----------------------------------------------------------------------------------------------------------------|
    | Testing objectives     | Evaluate shopping cart and checkout functionality and their integration with existing functionality.             |
    | Product risks          | Address risks associated with product availability, pricing accuracy, cart calculations, and order completion.   |
    | Testing dependencies   | Account for interactions between the product catalogue, shopping cart, checkout, and payment services.           |
    | Environment needs      | Arrange access to an external payment testing environment before payment integration testing is required.        |
    | Resource needs         | Anticipate testing effort for newly introduced functionality, integration testing, and regression testing.       |

    As individual portions of work are selected during **iteration planning**, these broader considerations are translated into more specific testing objectives and preparation activities.

    | Development objective                 | Planned testing focus                                                                                                     | Testing preparation and dependencies                                                                                                                      |
    | ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------| ----------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Introduce shopping cart functionality | Evaluate adding and removing products, quantity selection, and catalogue integration.                                     | Prepare product data, availability conditions, and expected cart contents.                                                                                |
    | Refine shopping cart behavior         | Evaluate revised quantity handling, cart calculations, and existing cart behavior.                                        | Update relevant test cases and identify regression tests.                                                                                                 |
    | Introduce checkout functionality      | Evaluate cart-to-checkout integration, order calculations, and interactions with payment and order processing services.   | Prepare checkout data, verify payment environment readiness, and identify integration and regression tests.                                               |

    Planning for subsequent work is adjusted based on the results of preceding development activities. For example, unresolved defects affecting cart calculations may require additional investigation, correction, and testing before checkout calculations can be adequately evaluated. Similarly, if the external payment testing environment is unavailable, the team may need to reschedule dependent testing activities and reconsider the expected release scope or schedule.

As illustrated in the preceding example, test planning is not limited to establishing objectives and activities before development begins but continues as new information becomes available. Through [Test Management: Test Monitoring and Control](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-monitoring-and-control), teams evaluate whether their planning assumptions remain valid and adjust testing objectives, priorities, effort, and schedules accordingly. The effectiveness of these planning decisions depends on a shared understanding of the expected functionality and the conditions under which it can be considered acceptable. The following section examines how this understanding is established by **collaborating on requirements and acceptance criteria**.

## Collaborating on Requirements and Acceptance Criteria

In iterative, incremental, and Agile development, requirements are often progressively elaborated as individual portions of work are selected and new information becomes available. Applying the [Fundamentals of Testing: Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), testers collaborate with developers, business representatives, and other relevant stakeholders to clarify expected functionality before and during implementation. Their contribution involves applying the principles discussed in [Static Testing: Reviews](../../../types_of_testing/static_testing/reviews.md) to identify ambiguities, inconsistencies, omissions, and other potential defects, while exploring alternative situations and evaluating the testability of requirements.

In Agile development, broader product capabilities may initially be represented as **epics**, which describe substantial areas of functionality that can be decomposed into smaller, more manageable requirements. These requirements may be expressed through **user stories**, which describe desired capabilities from the perspective of a user or another stakeholder and communicate their intended value. Rather than serving as a complete specification, a user story provides a foundation for collaborative refinement, as reflected in the **Three Cs** of user stories: Card, Conversation, and Confirmation **(ISTQB, 2024, Section 4.5.1)**.

![Collaborating on Requirements and Acceptance Criteria](./assets/images/collaborating_on_requirements_and_acceptance_criteria.png)

The **Card** provides a concise written description of the user story, focusing on stakeholder needs rather than prescribing implementation details. A commonly used structure consists of three elements that establish who requires the capability, what they want to achieve, and why it is valuable.

| Element                               | Purpose                                                         | Common expressions                          |
| --------------------------------------| --------------------------------------------------------------- | --------------------------------------------|
| **User or stakeholder (Who)**         | Identifies the role or stakeholder requiring the capability.    | `As a`, `As an`                             |
| **Capability or objective (What)**    | Describes what the stakeholder wants or needs to achieve.       | `I want`, `I need`, `I want to be able to`  |
| **Expected benefit or value (Why)**   | Explains why the capability is needed and the value it provides.| `so that`, `in order to`, `because`         |

These expressions are commonly used writing conventions rather than mandatory keywords, and teams may adopt alternative structures that communicate the same information. Regardless of the chosen structure, the Card provides a starting point for **Conversation**, during which participants clarify the scope, applicable business rules, constraints, and expected behavior under different circumstances. Exploring alternative situations through these discussions helps resolve uncertainties before they lead to inconsistent interpretations during implementation and testing.

The understanding developed through Conversation provides a foundation for **Confirmation**, which establishes how participants will determine whether the implemented functionality satisfies the agreed expectations. This commonly involves defining **acceptance criteria**, which specify the conditions that the implementation of a user story must satisfy to be accepted and provide a basis for deriving tests **(ISTQB, 2024, Section 4.5.2)**. To support these purposes, acceptance criteria should be understandable, unambiguous, relevant, and testable, with subjective expressions such as "fast," "easy to use," or "works correctly" clarified through observable conditions or measurable expectations wherever appropriate. Depending on the nature of the expected behavior, these criteria can be expressed using different formats.

| Format                       | Description                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Rule-oriented format**     | Describes the business rules or conditions that the functionality must satisfy.                          |
| **Scenario-oriented format** | Describes expected behavior under particular circumstances, commonly using `Given`, `When`, and `Then`.  |

In a scenario-oriented representation, `Given` establishes the initial context, `When` describes an action or event, and `Then` specifies the expected outcome. Rule-oriented and scenario-oriented formats are not mutually exclusive and can be combined to communicate both general rules and their application under specific circumstances, as demonstrated in the following example.

!!! example "Collaborating on shopping cart requirements"

    Continuing the online shop example, the team represents shopping cart management as an epic and decomposes it into user stories addressing individual aspects of the required functionality.

    ```mermaid
    flowchart TD
        EP["Epic: EP-CART-01<br/>Shopping Cart Management<br/><br/>Enable customers to select products,<br/>manage quantities, and review cart<br/>contents before checkout."]

        EP --> US1["User Story: US-CART-01<br/>Add products to the shopping cart"]
        EP --> US2["User Story: US-CART-02<br/>Remove products from the shopping cart"]
        EP --> US3["User Story: US-CART-03<br/>Update product quantities"]
        EP --> US4["User Story: US-CART-04<br/>Review cart contents and totals"]
    ```

    When the first user story is selected for development, the team applies the Three Cs to establish and refine its expected behavior.

    **Card**

    **User Story `US-CART-01`: Add products to the shopping cart**

    *As a customer, I want to add available products to my shopping cart so that I can prepare my order before proceeding to checkout.*

    **Conversation**

    Although the user story communicates the customer's objective, it leaves several aspects of the expected behavior unspecified. Testers, developers, and business representatives therefore explore relevant situations and clarify the applicable business rules before implementation and testing.

    | Question raised during collaboration                              | Clarification decision                                        |
    | ------------------------------------------------------------------| --------------------------------------------------------------|
    | What quantity should be assigned when a product is first added?   | One unit.                                                     |
    | How should repeated additions of the same product be handled?     | Increase the quantity of the existing cart item.              |
    | What limits the quantity that can be added?                       | Available product stock.                                      |
    | How should an unsuccessful addition be handled?                   | Preserve cart contents and inform the customer.               |
    | How should the cart subtotal be calculated?                       | Use product quantities and their corresponding unit prices.   |

    **Confirmation**

    Based on the clarification decisions established during Conversation, the team expresses the agreed behavior through rule-oriented acceptance criteria that provide a basis for evaluating the implemented functionality.

    | ID           | Acceptance criterion                                                                                                                                               |
    | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | `AC-CART-01` | Adding an available product that is not already in the cart creates a cart item with a quantity of one.                                                            |
    | `AC-CART-02` | Adding a product already present in the cart increases its quantity by one when sufficient stock is available.                                                     |
    | `AC-CART-03` | An addition that would cause the cart quantity to exceed available stock is rejected, the cart contents remain unchanged, and an explanatory message is displayed. |
    | `AC-CART-04` | Following a successful addition, the cart subtotal equals the sum of each cart item's quantity multiplied by its unit price.                                       |

    While these rule-oriented criteria establish general expectations, their application under specific circumstances can be illustrated through scenarios. For example, the behavior established in `AC-CART-02` can be expressed using the following scenario-oriented format.

    ```gherkin
    Given the shopping cart contains one unit of a product
    And the available stock for that product is three units
    When the customer adds the same product to the cart
    Then the cart contains two units of that product
    ```

Acceptance criteria form part of the **test basis** from which test conditions and test cases can be derived, applying the principles discussed in [Test Case Design: Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md). However, establishing acceptance criteria does not necessarily determine the entire testing scope, as additional test design may be required to evaluate boundary values, interactions with other functionality, and relevant quality characteristics. For example, although `AC-CART-03` establishes the stock restriction, subsequent test design needs to identify appropriate test data for situations in which the resulting cart quantity is below, equal to, or above the available stock.

Although acceptance criteria are particularly relevant to [Levels of Testing: Acceptance Testing](../../../levels_of_testing/acceptance_testing/acceptance_testing.md), their evaluation is not restricted to a particular test level and may involve manual or automated tests. Satisfying the acceptance criteria of an individual user story does not necessarily establish the acceptability of the entire product. Furthermore, the contribution of acceptance criteria is not limited to evaluating completed functionality, as they can also guide implementation before development begins. We will examine how testing can guide development through **Test-Driven Development (TDD)**, **Acceptance Test-Driven Development (ATDD)**, and **Behavior-Driven Development (BDD)** in [Software Development Lifecycle & Testing: Testing as a Driver for Development](../../testing_as_a_driver_for_development/testing_as_a_driver_for_development.md).

As requirements and acceptance criteria evolve, associated testware needs to be reviewed and updated to reflect the current expectations. Applying the principles discussed in [Test Management: Traceability in Software Testing](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#traceability-in-software-testing) helps identify affected tests and maintain consistency between requirements and their evaluation. Translating these expectations into testing activities requires deriving appropriate test conditions and test cases, preparing the necessary testware, and executing tests as the relevant functionality becomes available. The following section examines how these activities are organized throughout iterative and incremental development.

## Designing, Preparing, and Executing Tests

The requirements and acceptance criteria established through collaborative refinement provide a test basis from which testers can identify test conditions and derive test cases. The testing activities introduced in [Fundamentals of Testing Level 1: Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) remain applicable in iterative, incremental, and Agile development, but their scope and timing are coordinated with the development of individual product capabilities. Test analysis and design can begin while requirements are being refined, test implementation can progress alongside software implementation, and test execution can begin when the relevant test objects and supporting prerequisites become available.

Applying the principles discussed in [Test Case Design: Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), teams determine which aspects of the selected functionality need to be evaluated and establish appropriate test cases, expected results, and test data requirements. Depending on the complexity of the functionality and the information available from the test basis, test cases may be derived directly from acceptance criteria or through separately identified test conditions and test scenarios. Relevant test design techniques help identify coverage items and select representative test data, while test implementation establishes the test procedures, automated scripts, data, and supporting arrangements required for execution.

| Testing activity          | Application within iterative and incremental development                                                                              |
| --------------------------| --------------------------------------------------------------------------------------------------------------------------------------|
| **Test analysis**         | Identify test conditions from the requirements, acceptance criteria, and associated risks of selected work.                           |
| **Test design**           | Derive test cases, expected results, and test data requirements for the identified test conditions.                                   |
| **Test implementation**   | Prepare test data, test procedures, automated scripts, and supporting testing arrangements.                                           |
| **Test execution**        | Execute prepared tests as the relevant functionality becomes available, compare actual and expected results, and record the outcomes. |

These activities may overlap and recur rather than follow a strictly sequential order. Test design may reveal requirements that need further clarification, while test implementation may identify missing prerequisites that affect the feasibility of planned testing. The extent of preparation also depends on the selected testing approach, as activities such as exploratory testing may combine test design and execution without requiring all test cases to be specified in advance.

The availability of individual components influences both the design and execution of tests. Business rules implemented within a service may be evaluated through its API before the corresponding user interface becomes available, whereas tests involving interactions between multiple components may require further implementation and integration. Teams therefore need to distinguish between tests that can be executed against the currently available software and those that depend on additional functionality or supporting environments.

!!! example "Designing, preparing, and executing tests for shopping cart functionality"

    Continuing the online shop example, the team selects user story `US-CART-01` for development and identifies test conditions based on its acceptance criteria.

    **Test Analysis - Test Conditions**

    | Test condition ID | Acceptance criterion | Test condition                                     |
    | ----------------- | -------------------- | ---------------------------------------------------|
    | `COND-CART-01`    | `AC-CART-01`         | Addition of a product not already in the cart.     |
    | `COND-CART-02`    | `AC-CART-02`         | Addition of a product already present in the cart. |
    | `COND-CART-03`    | `AC-CART-03`         | Enforcement of available stock restrictions.       |
    | `COND-CART-04`    | `AC-CART-04`         | Calculation of the shopping cart subtotal.         |

    **Test Design - Test Cases**

    The identified test conditions provide a foundation for deriving test cases. Applying [Black-Box Testing Techniques: Boundary Value Analysis](../../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md#boundary-value-analysis), the team examines the transition between permitted and prohibited cart quantities. Assuming three units of a product are available in stock, the resulting quantities of three and four represent adjacent boundary values of the permitted and prohibited quantity partitions.

    | Test case ID | Test condition ID              | Test data                                         | Expected result                                                                           |
    | ------------ | ------------------------------ | --------------------------------------------------| ------------------------------------------------------------------------------------------|
    | `TC-CART-01` | `COND-CART-01`                 | Initial quantity: 0; stock: 3; add: 1.            | A cart item is created with a quantity of 1.                                              |
    | `TC-CART-02` | `COND-CART-02`                 | Initial quantity: 1; stock: 3; add: 1.            | The cart item quantity becomes 2.                                                         |
    | `TC-CART-03` | `COND-CART-02`, `COND-CART-03` | Initial quantity: 2; stock: 3; add: 1.            | The cart item quantity becomes 3.                                                         |
    | `TC-CART-04` | `COND-CART-03`                 | Initial quantity: 3; stock: 3; add: 1.            | The addition is rejected, the quantity remains 3, and an explanatory message is provided. |
    | `TC-CART-05` | `COND-CART-04`                 | Product A: 2 × €10.00; add Product B: 1 × €15.00. | The cart subtotal becomes €35.00.                                                         |

    The illustrated test cases represent selected tests rather than a complete test case specification. Their relationships with the identified test conditions and acceptance criteria establish which aspects of the expected functionality they are intended to evaluate.

    **Test Implementation - Preparing Testware**

    Before the shopping cart service becomes available, the team prepares the testware and supporting arrangements required to execute the designed tests through its API.

    | Preparation area | Prepared testware or supporting arrangements                                               |
    | ---------------- | -------------------------------------------------------------------------------------------|
    | Test data        | Products with controlled stock quantities and unit prices.                                 |
    | Preconditions    | Shopping carts containing the required initial products and quantities.                    |
    | Test procedures  | Sequences of API requests for establishing cart states and adding products.                |
    | Test scripts     | Automated requests and assertions for evaluating API responses and resulting cart states.  |
    | Test environment | Shopping cart service, supporting data storage, and API access.                            |

    Test data, procedures, and scripts can be prepared before the service is available, while environment readiness and the suitability of the prepared testware need to be verified before execution.

    **Test Execution - Recording Results**

    When the initial shopping cart service becomes available in Build A, the team executes the prepared API tests and records their outcomes.

    | Execution ID  | Test case ID | Build   | Actual result                                                | Execution status  |
    | ------------- | ------------ | ------- | -------------------------------------------------------------| ------------------|
    | `RUN-CART-01` | `TC-CART-01` | Build A | A cart item is created with a quantity of 1.                 | Passed            |
    | `RUN-CART-02` | `TC-CART-02` | Build A | The cart item quantity becomes 2.                            | Passed            |
    | `RUN-CART-03` | `TC-CART-03` | Build A | The cart item quantity becomes 3.                            | Passed            |
    | `RUN-CART-04` | `TC-CART-04` | Build A | The addition is accepted, and the cart quantity becomes 4.   | Failed            |
    | `RUN-CART-05` | `TC-CART-05` | Build A | The cart subtotal becomes €35.00.                            | Passed            |

    Investigation of `RUN-CART-04` confirms a defect in the stock validation behavior of the shopping cart service. The team records the finding in defect report `DEF-CART-01`, linking it to the affected test case and acceptance criterion.

    Although the prepared API tests enable the team to evaluate the underlying shopping cart application rules, the user interface has not yet been implemented. Consequently, whether an explanatory message is displayed to the customer, as required by `AC-CART-03`, remains to be evaluated when the corresponding interface becomes available.

The relationships between acceptance criteria, test conditions, test cases, execution records, and defect reports support the evaluation of testing outcomes and provide a foundation for subsequent testing activities. However, the evidence obtained from a particular build is limited to the functionality and conditions available during its evaluation. As corrections are introduced and additional components become available, teams need to reuse, maintain, and supplement the established tests to address the evolving product. The following section examines how these activities contribute to **evolving test coverage across iterations and increments**.

## Evolving Test Coverage Across Iterations and Increments

The testware and execution results established during the evaluation of earlier software builds provide a foundation for subsequent testing activities. As defects are corrected, existing functionality is refined, and additional capabilities are introduced, teams revisit relevant aspects of test analysis, design, and implementation to determine which existing tests can be retained, which require modification, and where additional tests are needed. Applying the principles discussed in [Test Management: Test Coverage](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage), these decisions take into account evolving requirements, product risks, existing coverage, and interactions between components.

| Development change or testing finding   | Implications for testware and test coverage                                        |
|-----------------------------------------|------------------------------------------------------------------------------------|
| Defect correction                       | Reuse relevant tests for confirmation testing and select regression tests.         |
| Intentional change to expected behavior | Review and update affected testware.                                               |
| Introduction of new functionality       | Derive additional tests addressing newly introduced behavior and associated risks. |
| Integration of components               | Extend coverage to interactions, interfaces, and dependencies.                     |
| Removal of functionality                | Review and retire tests that are no longer applicable.                             |
| Identification of coverage gaps         | Supplement existing tests to address previously uncovered behavior or conditions.  |

The traceability relationships established between the test basis and testware support these adjustments by helping teams identify affected tests and aspects of the product requiring additional evaluation. Maintaining and extending test coverage therefore involves more than increasing the number of test cases, as additional tests should address relevant behavior, conditions, or interactions not adequately covered by the established testware rather than merely repeat existing evaluations.

!!! example "Evolving test coverage alongside shopping cart development"

    Continuing the online shop example, the defect identified during the execution of `TC-CART-04` against Build A is documented in defect report `DEF-CART-01`. The correction becomes available in Build B, while subsequent builds introduce the shopping cart user interface and checkout functionality. The following diagram illustrates how the testing scope evolves alongside these changes.

    ![Evolving Test Coverage Across Iterations and Increments](./assets/images/evolving_test_coverage_across_iterations_and_increments.png)

    In Build B, the team re-executes `TC-CART-04` for confirmation testing and executes the remaining shopping cart API tests for regression testing. The resulting execution records are added to the existing Test Execution Report, preserving the results obtained from Build A.

    **Test Execution Report - Build B Extract**

    | Execution ID  | Test case ID | Build   | Actual result                                                                  | Execution status |
    |---------------|--------------|---------|--------------------------------------------------------------------------------|------------------|
    | `RUN-CART-06` | `TC-CART-04` | Build B | Addition rejected; quantity remains 3; explanatory error information returned. | Passed           |
    | `RUN-CART-07` | `TC-CART-01` | Build B | A cart item is created with a quantity of 1.                                   | Passed           |
    | `RUN-CART-08` | `TC-CART-02` | Build B | The cart item quantity becomes 2.                                              | Passed           |
    | `RUN-CART-09` | `TC-CART-03` | Build B | The cart item quantity becomes 3.                                              | Passed           |
    | `RUN-CART-10` | `TC-CART-05` | Build B | The cart subtotal becomes €35.00.                                              | Passed           |

    The confirmation test result is recorded in defect report `DEF-CART-01`, while the regression test results provide evidence that the evaluated existing behavior has not been adversely affected by the correction. In this case, the established test cases remain applicable without requiring additional test design.

    In contrast, the introduction of the shopping cart user interface in Build C requires additional tests addressing the presentation of cart information and its interaction with the shopping cart service. The planned introduction of checkout functionality in Build D further extends the testing scope to include the transfer of cart contents and pricing information between the shopping cart and checkout. As the corresponding test conditions and test cases are established, the team updates the existing Requirements Traceability Matrix to maintain the relationships between the evolving test basis and testware.

    **Requirements Traceability Matrix - Updated Extract**

    | Test basis reference | Test condition ID | Test condition                                                    | API tests established in Build A | UI tests introduced for Build C | Integration tests prepared for Build D |
    |----------------------|-------------------|-------------------------------------------------------------------|----------------------------------|---------------------------------|----------------------------------------|
    | To be specified      | `COND-CART-01`    | Addition of a new product.                                        | `TC-CART-01`                     | `TC-CART-06`                    | —                                      |
    | To be specified      | `COND-CART-02`    | Addition of an existing product.                                  | `TC-CART-02`, `TC-CART-03`       | `TC-CART-07`                    | —                                      |
    | `AC-CART-03`         | `COND-CART-03`    | Enforcement of stock restrictions.                                | `TC-CART-03`, `TC-CART-04`       | `TC-CART-08`                    | —                                      |
    | To be specified      | `COND-CART-04`    | Calculation of the cart subtotal.                                 | `TC-CART-05`                     | `TC-CART-09`                    | —                                      |
    | To be specified      | `COND-CART-05`    | Transfer of cart contents to checkout.                            | —                                | —                               | `TC-CART-10`                           |
    | To be specified      | `COND-CART-06`    | Consistency of pricing information between the cart and checkout. | —                                | —                               | `TC-CART-11`                           |

    The matrix demonstrates two ways in which test coverage can be extended: by establishing additional test cases for existing test conditions, as in Build C, and by introducing new test conditions and corresponding test cases, as prepared for Build D. In both cases, the existing API tests remain relevant because they evaluate the underlying business rules independently of the user interface and checkout functionality.

    Although the matrix establishes traceability between the test basis, test conditions, and test cases, these relationships represent planned test coverage rather than evidence of successful test execution. Evaluating achieved coverage therefore requires consideration of the corresponding execution records and test results.

As testware accumulates throughout development, relevant tests can be organized into a reusable **regression test suite**, maintained by incorporating newly established tests, updating affected testware, and retiring tests that are no longer relevant. However, maintaining an expanding regression test suite does not require executing every available test following each software change. Applying the principles discussed in [Dynamic Testing: Build and Change-Related Testing](../../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md), teams use impact analysis and product risks to select relevant regression tests, balancing the required extent of testing with the need for timely feedback.

The frequency of software changes makes test automation particularly valuable for repeatedly executing selected tests. Automated tests can support **continuous integration (CI)** by providing feedback as individual changes are integrated rather than waiting until the end of an iteration. For example, the established shopping cart API tests may be executed automatically whenever relevant service changes are integrated, while broader integration tests may depend on the availability of additional components and supporting environments. Sustaining this capability requires maintaining the automated testware as requirements, interfaces, and implementation details evolve.

While maintaining and extending testware provides a foundation for evaluating the evolving product, the evidence obtained through test execution helps teams determine whether the implemented behavior satisfies expectations, which defects and coverage gaps remain, and whether subsequent testing and development activities need to be adapted.

## Using Test Results and Feedback to Adapt Subsequent Work

The results obtained through the evaluation of successive software builds provide information about implemented functionality, identified defects, remaining coverage gaps, and limitations affecting further testing. In iterative, incremental, and Agile development, this information is considered alongside stakeholder feedback, which may reveal whether the established expectations adequately reflect customer needs and intended use. Together, these sources of information help teams determine whether subsequent development and testing activities can proceed as planned or whether adjustments are required, as illustrated in the following diagram.

![Using Test Results and Feedback to Adapt Subsequent Work](./assets/images/using_test_results_and_feedback_to_adapt_subsequent_work.png)

Applying the principles discussed in [Test Management: Test Monitoring and Control](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-monitoring-and-control), teams evaluate findings in relation to development objectives, product risks, dependencies, and the feasibility of planned activities. Since not every finding represents a defect or requires an immediate correction, the appropriate response depends on its nature and significance to the evolving product.

| Source or type of finding | Possible adaptation of subsequent work                                                |
| ------------------------- | ------------------------------------------------------------------------------------- |
| Identified defect         | Prioritize correction and plan confirmation and regression testing.                   |
| Stakeholder feedback      | Refine existing requirements or introduce additional product capabilities.            |
| Unclear requirements      | Clarify expected behavior and update affected development work products and testware. |
| Test coverage gap         | Extend the planned testing scope to address previously uncovered behavior or risks.   |
| Newly identified risk     | Reassess product or project risks and establish appropriate mitigation activities.    |
| Testing impediment        | Adjust planned activities, schedules, resources, or supporting arrangements.          |

In Agile development, decisions affecting product functionality can be reflected in the **product backlog** by introducing new work items, refining existing ones, or reconsidering their priorities, whereas other decisions may require adjustments to test plans, risk registers, defect records, or supporting development and testing arrangements. The following example demonstrates how information obtained during the evaluation of shopping cart functionality influences both the planned product changes and the organization of testing activities for a subsequent increment.

!!! example "Adapting subsequent shopping cart and checkout development"

    Continuing the online shop example, the team has corrected and verified the stock validation defect `DEF-CART-01` in Build B and extended the established testware to address the shopping cart user interface introduced in Build C. Before proceeding with the planned checkout functionality, the team executes the newly established test cases `TC-CART-06` to `TC-CART-09` and adds the results to the existing Test Execution Report.

    **Test Execution Report - Build C Extract**

    | Execution ID  | Test case ID | Build   | Actual result                                                                      | Execution status |
    | ------------- | ------------ | ------- | ---------------------------------------------------------------------------------- | ---------------- |
    | `RUN-CART-11` | `TC-CART-06` | Build C | The product is displayed with a quantity of 1.                                     | Passed           |
    | `RUN-CART-12` | `TC-CART-07` | Build C | The displayed product quantity increases as expected.                              | Passed           |
    | `RUN-CART-13` | `TC-CART-08` | Build C | The displayed quantity remains unchanged, but no explanatory message is presented. | Failed           |
    | `RUN-CART-14` | `TC-CART-09` | Build C | The displayed subtotal corresponds to the cart contents and product prices.        | Passed           |

    Investigation of the failed execution `RUN-CART-13` reveals that, although the shopping cart service correctly rejects additions exceeding available stock, the user interface does not communicate the rejection to the customer as required by `AC-CART-03`. The team documents this finding in defect report `DEF-CART-02` and evaluates it alongside information obtained through stakeholder evaluations, coverage reviews, and assessments of environment readiness to determine the appropriate adjustments to subsequent work.

    **Findings and Agreed Actions**

    | Finding reference | Finding or feedback                                                                                                                           | Agreed action                                                                                             |
    | ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------|
    | `DEF-CART-02`     | The explanatory message required by `AC-CART-03` is not displayed.                                                                            | Correct the user interface behavior before releasing the shopping cart functionality.                     |
    | `FB-CART-01`      | Customers find repeatedly selecting the add product action inconvenient when purchasing multiple units.                                       | Increase the priority of `US-CART-03`, which introduces the ability to update product quantities.         |
    | `GAP-CART-01`     | Existing tests address fixed stock quantities but do not evaluate changes in stock availability while products remain in the cart.            | Clarify the expected behavior and extend the associated testware.                                         |
    | `IMP-CHK-01`      | The external payment testing environment is not yet available.                                                                                | Continue independent checkout activities while coordinating the preparation of the required environment.  |

    Although these findings influence subsequent planning, they do not necessarily need to be addressed within the same increment. Their significance, dependencies, and required resolution determine which changes are incorporated into upcoming development activities and which require further refinement or preparation. Based on the agreed actions, the team updates the product backlog to reflect the changes affecting product functionality.

    **Product Backlog - Updated Extract**

    | Backlog item ID | Description                                                                     | Change to planned work                                                    | Priority         |
    | --------------- | --------------------------------------------------------------------------------| --------------------------------------------------------------------------| ---------------- |
    | `DEF-CART-02`   | Correct the missing explanatory message following a rejected product addition.  | New defect correction item.                                               | High             |
    | `US-CART-03`    | Update product quantities directly within the shopping cart.                    | Existing item reprioritized for earlier consideration.                    | High             |
    | `US-CART-05`    | Handle changes in stock availability while products remain in the shopping cart.| New item requiring refinement and establishment of acceptance criteria.   | To be determined |

    While the updated product backlog reflects changes to planned product functionality, the agreed actions also influence the scope, sequence, and prerequisites of subsequent testing activities. The team therefore revises the existing testing arrangements for Build D, incorporating the required change-related testing and reconsidering activities affected by unresolved requirements or unavailable environments.

    **Test Planning - Updated Extract**

    | Planned testing activity             | Adjustment                                                                 | Dependency or condition                                       |
    | ------------------------------------ | ---------------------------------------------------------------------------| --------------------------------------------------------------|
    | Shopping cart confirmation testing   | Include confirmation testing of `DEF-CART-02` using `TC-CART-08`.          | Corrected user interface available.                           |
    | Shopping cart regression testing     | Select relevant existing API and user interface tests.                     | Updated shopping cart functionality available.                |
    | Testing changing stock availability  | Prepare additional tests following requirements refinement.                | Expected behavior clarified.                                  |
    | Cart-to-checkout integration testing | Retain the planned execution of `TC-CART-10` and `TC-CART-11`.             | Integrated shopping cart and checkout functionality available.|
    | External payment integration testing | Reconsider the execution schedule and continue environment preparation.    | External payment testing environment available and verified.  |

    The updated product backlog and testing arrangements establish how the identified findings will be addressed without unnecessarily postponing activities that can proceed independently. However, incorporating an agreed action into subsequent plans does not establish that it has been completed or that the associated issue has been resolved.

As agreed changes are incorporated into development and testing activities, applying the principles discussed in [Test Management: Traceability in Software Testing](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#traceability-in-software-testing) helps teams maintain consistency between updated requirements, acceptance criteria, associated testware, and subsequent execution results. Monitoring the implementation and effectiveness of the agreed actions enables teams to evaluate whether the identified issues have been adequately addressed or whether further adjustments are required.

In addition to influencing the evolution of the product, feedback can contribute to improving the development and testing process itself. In Agile development, teams may use **retrospectives** to reflect on their working practices, identify opportunities for improvement, and establish actions to be incorporated into subsequent work. For example, repeated delays caused by unavailable test environments may indicate a need to coordinate environment preparation earlier, while recurring defects associated with unclear business rules may indicate a need for greater collaboration during requirements refinement. Evaluating the effectiveness of these improvements during subsequent iterations supports the principle of regular reflection and adaptation established in the Agile Manifesto.

Although the adaptation of subsequent work enables teams to address identified defects, emerging needs, and limitations, determining whether the product is ready for its intended release requires an evaluation of achieved testing objectives, outstanding defects, remaining risks, and the adequacy of the available evidence. The following section examines these considerations in the context of **test completion and release readiness**.

## Evaluating Test Completion and Release Readiness

In iterative, incremental, and Agile development, **test completion** can be evaluated at different points throughout the evolution of the product, including the completion of individual development objectives, iterations, increments, or releases. Although these evaluations provide information about the quality and completion of a defined portion of work, they do not necessarily establish whether the product is ready for delivery. Determining release readiness requires a broader evaluation of the capabilities included in the intended release, their combined behavior, and the remaining product risks. The following diagram illustrates the relationship between evaluating completed work, assessing release readiness, and making release decisions.

![Evaluating Test Completion and Release Readiness](./assets/images/evaluating_test_completion_and_release_readiness.png)

When evaluating test completion, the principles discussed in [Test Management: Test Completion and Completion Reporting](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-completion-and-completion-reporting) remain applicable, but the scope of the evaluation depends on the objectives and expected outcomes of the work under consideration. Teams examine test execution results, coverage of requirements and acceptance criteria, outstanding defects, and remaining product risks to determine whether the established testing objectives and applicable **exit criteria** have been sufficiently achieved. In Agile development, this evaluation may also contribute to determining whether the work satisfies a **Definition of Done (DoD)**, which establishes shared completion and quality expectations for the resulting product increment. These expectations may include successful completion of relevant testing activities, code reviews, integration with existing functionality, and updates to necessary documentation. Although acceptance criteria, exit criteria, and the Definition of Done contribute to evaluating completed work, they address different aspects of its completion and quality, as summarized in the following table.

| Concept                      | Purpose                                                                       | Example                                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Acceptance criteria**      | Establish the conditions that particular functionality must satisfy.          | The shopping cart rejects quantities exceeding available stock and presents an explanatory message.               |
| **Exit criteria**            | Establish the conditions for completing a defined testing activity or scope.  | Planned tests addressing high product risks have been executed, and outstanding defects have been evaluated.      |
| **Definition of Done (DoD)** | Establish shared completion and quality expectations for a product increment. | Applicable acceptance criteria have been satisfied, code reviews completed, and required regression tests passed. |

These concepts complement one another without being interchangeable. Functionality may satisfy its acceptance criteria without meeting the Definition of Done if other required quality activities remain incomplete. Similarly, reaching the end of an iteration does not automatically establish that all planned work has been completed, and completing the planned execution of tests does not necessarily mean that the applicable exit criteria have been satisfied. Outstanding work and unmet quality expectations may therefore need to be reconsidered when planning subsequent development and testing activities.

Assessing **release readiness** extends the evaluation beyond individual development objectives or increments to consider the capabilities included in the intended release. As a release may contain functionality developed across several iterations and increments, teams need to evaluate its combined behavior, interactions, dependencies, relevant quality characteristics, and suitability for the intended operational environment. This evaluation must account not only for the behavior demonstrated through successful testing but also for the limitations of the available evidence. Outstanding defects, unexecuted tests, insufficient coverage, and unavailable testing environments may introduce uncertainty about the behavior of the product under intended conditions. Applying the principles discussed in [Test Management: Risk Management](../../../test_managment/risk_management/risk_management.md), teams evaluate these **residual risks** in relation to the intended release scope and the potential consequences of delivering the software. Consequently, incomplete work outside the intended release scope may have different implications from insufficient testing of functionality required for that release, as illustrated in the following example.

!!! example "Evaluating shopping cart and checkout release readiness"

    Continuing the online shop example, the team introduces checkout functionality in Build D while addressing findings obtained during the development and evaluation of the shopping cart. For this example, assume that the team has corrected the missing explanatory message in the shopping cart interface and successfully performed the corresponding confirmation and regression tests. To assess release readiness, the team considers the available testing evidence alongside the status of the capabilities included in the intended release.

    | Evaluation Area                        | Current Status                                                                                              | Implications for Release Readiness                                                                            |
    | -------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
    | Shopping cart stock restrictions       | The identified defects have been corrected, and the relevant confirmation and regression tests have passed. | Provides evidence that the evaluated stock restriction behavior satisfies the established expectations.       |
    | Shopping cart quantity management      | `US-CART-03` remains planned for subsequent development.                                                    | May be deferred if direct quantity management is not required for the intended release.                       |
    | Changing stock availability            | Expected behavior has been clarified, but additional tests remain unexecuted.                               | Introduces uncertainty about how changes in stock availability affect cart contents and checkout.             |
    | Shopping cart and checkout integration | Selected tests evaluating the transfer of cart contents, quantities, prices, and totals have passed.        | Provides evidence that the evaluated interactions between the shopping cart and checkout operate as expected. |
    | External payment processing            | Testing remains incomplete because the external payment testing environment is unavailable.                 | Prevents sufficient evaluation of payment processing and its contribution to successful order completion.     |

    The findings have different implications for the intended release. While the planned improvement to quantity management may be deferred to a subsequent increment, provided that its absence does not compromise the intended release scope or quality expectations, the incomplete evaluation of payment processing directly affects a capability required for the planned release. Furthermore, the unexecuted tests addressing changing stock availability introduce additional uncertainty about checkout behavior. Despite the successful evaluation of several product capabilities, the team therefore determines that the available testing information is insufficient to support the planned release and recommends postponing delivery until the outstanding testing needs have been addressed. This demonstrates why release readiness depends on the relationship between the intended release scope, established quality expectations, available testing evidence, and remaining product risks rather than simply on the number of completed development tasks or passed tests.

The information obtained through these evaluations contributes to **release decisions**, which may involve proceeding with delivery, postponing the release, or reconsidering its intended scope. Testing supports these decisions by communicating the observed quality of the software, the extent of the evaluation, and the associated limitations and risks, while responsibility for authorizing a release depends on the roles and decision-making arrangements established within the organization. Where a release proceeds despite outstanding risks, the associated limitations and risk acceptance decisions need to be communicated and documented.

Regardless of the resulting release decision, completing testing for a particular iteration, increment, or release does not necessarily conclude testing for the product. Relevant testware, execution records, outstanding defects, and information about remaining risks continue to support subsequent development, contributing to future regression testing, planning, and refinement of subsequent work. Test completion therefore represents an evaluation of a defined portion of work within the continuing development and testing of an evolving product. The key concepts and relationships examined throughout this chapter are consolidated in the [Iterative, Incremental, and Agile Approaches Summary](../summary.md).
