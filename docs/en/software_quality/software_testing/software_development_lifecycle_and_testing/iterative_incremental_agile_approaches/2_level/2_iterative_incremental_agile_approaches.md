# Level 2

## Table of Contents: Iterative, Incremental, and Agile Approaches

- [Planning Testing Across Iterations and Increments](#planning-testing-across-iterations-and-increments)
- [Collaborating on Requirements and Acceptance Criteria](#collaborating-on-requirements-and-acceptance-criteria)
- [Designing, Preparing, and Executing Tests](#designing-preparing-and-executing-tests)
- [Evolving Test Coverage Across Iterations and Increments](#evolving-test-coverage-across-iterations-and-increments)
- [Using Test Results and Feedback to Adapt Subsequent Work](#using-test-results-and-feedback-to-adapt-subsequent-work)
- [Evaluating Test Completion and Release Readiness](#evaluating-test-completion-and-release-readiness)

**Iterative, Incremental, and Agile Approaches Level 2** examines how testing activities are organized as software is progressively developed and refined. The chapter begins with test planning and collaborative requirements refinement before examining how teams prepare and execute tests, maintain and extend test coverage, and use testing outcomes and stakeholder feedback to adapt subsequent work. It concludes by examining test completion and release readiness within the context of an evolving product.

## Planning Testing Across Iterations and Increments

In iterative, incremental, and Agile development, the planning considerations established in [Test Planning](../../../test_managment/test_planning/test_planning.md) remain applicable, but planning decisions need to reflect the progressive evolution of the product. Broader testing objectives, dependencies, and resource requirements can be established for anticipated product functionality, while more detailed arrangements are determined as individual portions of work are selected and sufficiently understood.

In Agile approaches that organize development through iterations, test planning contributes to two complementary planning activities known as **release planning** and **iteration planning** **(ISTQB, 2024, Section 5.1.2)**. Release planning considers the testing objectives, risks, dependencies, and resources associated with the anticipated release, while iteration planning establishes the testing activities required to address more immediate development objectives. Teams that organize development through a continuous flow of work rather than fixed iterations may apply similar considerations to selected work items and upcoming delivery objectives.

![Release and Iteration Test Planning](./assets/images/release_and_iteration_test_planning.png)

When determining the testing scope for upcoming work, teams consider both the proposed functionality and its potential effects on previously developed capabilities. Applying the principles discussed in [Risk Management on Risk-Based Testing](../../../test_managment/risk_management/risk_management.md#risk-based-testing) helps determine where testing effort should be concentrated, while the resulting scope influences effort estimates, resource allocation, and the amount of work that can realistically be undertaken. Dependencies requiring substantial preparation or external coordination may need to be addressed during release planning, even when the associated functionality is not scheduled for immediate development.

!!! example "Planning testing for an evolving online shop"

    An online shop team has developed a product catalogue that enables customers to browse and search for products. The anticipated development work involves introducing a shopping cart, refining its behavior, and subsequently adding checkout functionality.

    During release planning, the team applies the principles established in the Test Strategy and considers the information maintained in the Risk Register to establish broader testing arrangements within the Test Plan.

    | Planning consideration | Identified testing needs                                                                                         |
    | ---------------------- | -----------------------------------------------------------------------------------------------------------------|
    | Testing objectives     | Evaluate shopping cart and checkout functionality and their integration with existing functionality.             |
    | Product risks          | Address risks associated with product availability, pricing accuracy, cart calculations, and order completion.   |
    | Testing dependencies   | Account for interactions between the product catalogue, shopping cart, checkout, and payment services.           |
    | Environment needs      | Arrange access to an external payment testing environment before payment integration testing is required.        |
    | Resource needs         | Anticipate testing effort for newly introduced functionality, integration testing, and regression testing.       |

    As individual portions of work are selected, the team refines these arrangements to reflect the corresponding development objectives.

    | Development objective                 | Planned testing focus                                               | Preparation and dependencies                                              |
    |---------------------------------------|---------------------------------------------------------------------|---------------------------------------------------------------------------|
    | Introduce shopping cart functionality | Product additions, quantity handling, and catalogue integration.    | Prepare product data, stock conditions, and initial cart states.          |
    | Refine shopping cart behavior         | Revised quantity handling, cart calculations, and existing behavior.| Review affected testware and identify relevant regression tests.          |
    | Introduce checkout functionality      | Transfer of cart contents, order calculations, and payment behavior.| Prepare checkout data and verify the readiness of payment environments.   |

    Although external payment integration testing is associated with later development work, arranging access to the required environment begins earlier because its availability depends on external coordination.

    The results obtained during shopping cart development subsequently influence the planning of checkout testing. For example, unresolved defects affecting cart calculations may require correction and further testing before the transfer of pricing information to checkout can be adequately evaluated.

The example demonstrates how release planning provides a broader foundation for testing while detailed planning evolves alongside the selected development work. Through the activities discussed in [Test Monitoring, Control, and Completion on Test Monitoring and Control](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-monitoring-and-control), teams evaluate whether earlier planning assumptions remain valid and adjust the scope, priorities, and arrangements of subsequent testing activities where necessary.

Establishing detailed testing arrangements requires a shared understanding of the functionality selected for development and the conditions it must satisfy. The following section examines how this understanding is developed through collaborative requirements refinement.

## Collaborating on Requirements and Acceptance Criteria

In iterative, incremental, and Agile development, requirements may be progressively elaborated as individual portions of work are selected and new information becomes available. Applying the **whole team approach** discussed in [Fundamentals of Testing Level 1 on Whole Team Approach](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach), testers collaborate with developers, business representatives, and other relevant stakeholders to clarify expected functionality before and during implementation. Their contribution includes identifying ambiguities, inconsistencies, omissions, and testability concerns while exploring alternative situations that may not have been considered when the requirements were initially established.

In Agile development, broader product capabilities may be represented as **epics**, which describe substantial areas of functionality that can be decomposed into smaller work items. These may be expressed through **user stories**, which describe desired capabilities from the perspective of a user or another stakeholder and communicate their intended value. Rather than serving as a complete specification, a user story provides a foundation for collaborative refinement through the **Three Cs** of user stories, known as Card, Conversation, and Confirmation **(ISTQB, 2024, Section 4.5.1)**.

![Collaborating on Requirements and Acceptance Criteria](./assets/images/collaborating_on_requirements_and_acceptance_criteria.png)

The **Card** provides a concise written description of the user story, focusing on stakeholder needs rather than prescribing implementation details. A commonly used structure consists of three elements that establish who requires the capability, what they want to achieve, and why it is valuable.

| Element                               | Purpose                                                         | Common expressions                          |
| --------------------------------------| --------------------------------------------------------------- | --------------------------------------------|
| **User or stakeholder (Who)**         | Identifies the role or stakeholder requiring the capability.    | `As a`, `As an`                             |
| **Capability or objective (What)**    | Describes what the stakeholder wants or needs to achieve.       | `I want`, `I need`, `I want to be able to`  |
| **Expected benefit or value (Why)**   | Explains why the capability is needed and the value it provides.| `so that`, `in order to`, `because`         |

These expressions represent writing conventions rather than mandatory keywords. Regardless of the chosen structure, the Card provides a starting point for **Conversation**, during which participants clarify the scope, applicable business rules, constraints, and expected behavior under different circumstances. Exploring alternative situations during these discussions helps establish a shared understanding of the functionality before implementation and testing.

The resulting understanding provides a foundation for **Confirmation**, which establishes how participants will determine whether the implemented functionality satisfies the agreed expectations. This commonly involves defining **acceptance criteria**, which specify the conditions that the implementation of a user story must satisfy to be accepted and provide a basis for deriving tests **(ISTQB, 2024, Section 4.5.2)**. Acceptance criteria should be understandable, unambiguous, relevant, and testable, with subjective expressions clarified through observable conditions or measurable expectations wherever appropriate. Depending on the nature of the expected behavior, these criteria may be expressed using different formats.

| Format                       | Description                                                                                              |
| ---------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Rule-oriented format**     | Describes the business rules or conditions that the functionality must satisfy.                          |
| **Scenario-oriented format** | Describes expected behavior under particular circumstances, commonly using `Given`, `When`, and `Then`.  |

In a scenario-oriented representation, `Given` establishes the initial context, `When` describes an action or event, and `Then` specifies the expected outcome. Both formats may be combined to communicate general rules and their application under particular circumstances.

!!! example "Collaborating on shopping cart requirements"

    Continuing the online shop example, the team represents shopping cart management as an epic within the Product Backlog and decomposes it into user stories addressing individual aspects of the required functionality.

    ```mermaid
    flowchart TD
        EP["Epic EP-CART-01<br/>Shopping Cart Management"]

        EP --> US1["US-CART-01<br/>Add products to the shopping cart"]
        EP --> US2["US-CART-02<br/>Remove products from the shopping cart"]
        EP --> US3["US-CART-03<br/>Update product quantities"]
        EP --> US4["US-CART-04<br/>Review cart contents and totals"]
    ```

    When the first user story is selected for development, the team applies the Three Cs to establish its expected behavior.

    **Card**

    **US-CART-01**

    *As a customer, I want to add available products to my shopping cart so that I can prepare my order before proceeding to checkout.*

    **Conversation**

    Although the user story communicates the customer's objective, it leaves several aspects of the expected behavior unspecified. During collaborative refinement, the participants explore relevant situations and establish the applicable business rules.

    | Question raised during collaboration                           | Clarification decision                                      |
    |----------------------------------------------------------------|-------------------------------------------------------------|
    | What quantity is assigned when a product is first added?       | One unit.                                                   |
    | How are repeated additions of the same product handled?        | Increase the quantity of the existing cart item.            |
    | What limits the quantity that can be added?                    | Available product stock.                                    |
    | How is an unsuccessful addition handled?                       | Preserve cart contents and inform the customer.             |
    | How is the cart subtotal calculated?                           | Use product quantities and their corresponding unit prices. |

    **Confirmation**

    The clarification decisions provide a foundation for establishing the acceptance criteria associated with US-CART-01.

    | ID         | Acceptance criterion                                                                                                                                        |
    |------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | AC-CART-01 | Adding an available product that is not already in the cart creates a cart item with a quantity of one.                                                      |
    | AC-CART-02 | Adding a product already present in the cart increases its quantity by one when sufficient stock is available.                                              |
    | AC-CART-03 | An addition that would cause the cart quantity to exceed available stock is rejected, the cart contents remain unchanged, and an explanatory message is displayed. |
    | AC-CART-04 | Following a successful addition, the cart subtotal equals the sum of each cart item's quantity multiplied by its unit price.                                 |

    While these criteria establish general expectations, their application under specific circumstances can be illustrated through scenarios. For example, AC-CART-02 can be expressed using the following scenario-oriented representation.

    ```gherkin
    Given the shopping cart contains one unit of a product
    And the available stock for that product is three units
    When the customer adds the same product to the cart
    Then the cart contains two units of that product
    ```

    The resulting user story and acceptance criteria are maintained within the existing product requirements and backlog records, while relevant clarification decisions may be retained through associated records where necessary.

As discussed in [Test Design Fundamentals on Requirements as Test Basis](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md#requirements-as-test-basis), acceptance criteria form part of the test basis but do not necessarily establish the entire testing scope. For example, although AC-CART-03 establishes the stock restriction, additional test design is required to identify representative quantities below, equal to, and above the available stock, together with relevant interactions and exceptional conditions.

The contribution of acceptance criteria is not limited to evaluating completed functionality, as they can also guide implementation before development begins. We will examine how testing can guide development through **Test-Driven Development (TDD)**, **Acceptance Test-Driven Development (ATDD)**, and **Behavior-Driven Development (BDD)** in [Testing as a Driver for Development](../../testing_as_a_driver_for_development/testing_as_a_driver_for_development.md).

As requirements become sufficiently understood, the established expectations provide a foundation for preparing and performing the corresponding tests. The following section examines how these activities are coordinated with the progressive availability of the software.

## Designing, Preparing, and Executing Tests

The testing activities introduced in [Fundamentals of Testing Level 1 on Test Process and Activities](../../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities) recur as individual product capabilities are developed. Test analysis and design may begin during requirements refinement, while test implementation progresses alongside software implementation and test execution begins when the relevant test objects and supporting prerequisites become available. These activities may overlap, since test design can reveal additional clarification needs and test preparation can identify dependencies that influence the feasibility of the selected development work.

The progressive availability of software components also influences which testing objectives can be addressed at a particular point in development. For example, business rules implemented within a service may be evaluated through its API before the corresponding user interface becomes available. However, testing the presentation of information to customers or interactions between newly integrated components requires the relevant parts of the product to be available.

!!! example "Designing, preparing, and executing shopping cart tests"

    Continuing the online shop example, the team applies the test analysis and design practices established in [Test Design Fundamentals](../../../test_case_design/test_design_fundamentals/test_design_fundamentals.md) to the acceptance criteria associated with US-CART-01.

    **Test analysis**

    The following extract from the Test Conditions worksheet establishes the testable aspects associated with the selected user story.

    | Test condition ID | Acceptance criterion | Test condition                                   |
    |-------------------|----------------------|--------------------------------------------------|
    | COND-CART-01      | AC-CART-01           | Addition of a product not already in the cart.   |
    | COND-CART-02      | AC-CART-02           | Addition of a product already present in the cart.|
    | COND-CART-03      | AC-CART-03           | Enforcement of available stock restrictions.     |
    | COND-CART-04      | AC-CART-04           | Calculation of the shopping cart subtotal.       |

    **Test design**

    Since the shopping cart service is expected to become available before its user interface, the team initially designs tests addressing the underlying business rules through the API. Applying [Black-Box Testing Techniques on Boundary Value Analysis](../../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md#boundary-value-analysis), the team identifies representative quantities around the stock restriction. Assuming three units are available, resulting quantities of three and four represent adjacent boundary values of the permitted and prohibited quantity partitions.

    The following extract illustrates selected test cases and their associated test conditions.

    | Test case ID | Test condition ID          | Test data                                         | Expected result                                                                        |
    |--------------|----------------------------|---------------------------------------------------|----------------------------------------------------------------------------------------|
    | TC-CART-01   | COND-CART-01               | Initial quantity 0, stock 3, add 1.               | A cart item is created with a quantity of 1.                                           |
    | TC-CART-02   | COND-CART-02               | Initial quantity 1, stock 3, add 1.               | The cart item quantity becomes 2.                                                      |
    | TC-CART-03   | COND-CART-02, COND-CART-03  | Initial quantity 2, stock 3, add 1.               | The cart item quantity becomes 3.                                                      |
    | TC-CART-04   | COND-CART-03               | Initial quantity 3, stock 3, add 1.               | The addition is rejected, the quantity remains 3, and explanatory error information is returned. |
    | TC-CART-05   | COND-CART-04               | Product A 2 × €10.00, add Product B 1 × €15.00.   | The cart subtotal becomes €35.00.                                                      |

    These test cases are maintained within the existing Test Case Specification, with their associated test basis and test condition relationships established through the relevant traceability records.

    **Test implementation**

    While the shopping cart service is being implemented, the team prepares the testware and supporting arrangements required for the planned API tests.

    | Preparation area | Prepared testware or supporting arrangements                                              |
    |------------------|-------------------------------------------------------------------------------------------|
    | Test data        | Products with controlled stock quantities and unit prices.                                |
    | Preconditions    | Shopping carts containing the required initial products and quantities.                   |
    | Test procedures  | API requests for establishing cart states and adding products.                            |
    | Test scripts     | Automated requests and assertions for evaluating API responses and resulting cart states. |
    | Test environment | Shopping cart service, supporting data storage, and API access.                           |

    Preparing these elements alongside software implementation allows execution to begin once the service and applicable prerequisites become available.

    **Test execution**

    When the initial shopping cart service becomes available in Build A, the team executes the prepared API tests. Applying the recording practices established in [Test Execution Level 3 on Recording Test Execution Results](../../../test_execution/3_level/3_level_test_execution.md#recording-test-execution-results), the team adds the following execution records.

    | Execution ID | Test case ID | Build   | Actual result                                              | Execution status |
    |--------------|--------------|---------|------------------------------------------------------------|------------------|
    | RUN-CART-01  | TC-CART-01   | Build A | A cart item is created with a quantity of 1.               | Passed           |
    | RUN-CART-02  | TC-CART-02   | Build A | The cart item quantity becomes 2.                          | Passed           |
    | RUN-CART-03  | TC-CART-03   | Build A | The cart item quantity becomes 3.                          | Passed           |
    | RUN-CART-04  | TC-CART-04   | Build A | The addition is accepted, and the cart quantity becomes 4. | Failed           |
    | RUN-CART-05  | TC-CART-05   | Build A | The cart subtotal becomes €35.00.                          | Passed           |

    Investigation of RUN-CART-04 confirms a defect in the stock validation behavior of the shopping cart service. Following the practices established in [Defect Management](../../../test_managment/defect_management/defect_management.md), the team records the problem under DEF-CART-01 in the Defect Register and establishes its relationships with the affected acceptance criterion, test condition, test case, and execution record.

    Since the user interface has not yet been implemented, the API tests cannot establish whether the explanatory message required by AC-CART-03 is displayed to the customer. This aspect of the acceptance criterion remains to be evaluated when the corresponding interface becomes available.

The example illustrates how testing can provide useful feedback about an individual component of an evolving product without waiting for all associated functionality to be implemented. However, the available evidence remains limited to the behavior and conditions evaluated against the particular build. As corrections and additional capabilities become available, the established testware provides a foundation for maintaining and extending test coverage, as examined in the following section.

## Evolving Test Coverage Across Iterations and Increments

As software evolves through successive changes, teams need to determine which existing tests remain applicable, which require modification, and where additional tests are needed. Applying the principles discussed in [Test Monitoring, Control, and Completion on Test Coverage](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage), these decisions take into account changes to the test basis, product risks, previously established coverage, and newly introduced interactions between components.

| Development change or testing finding   | Implications for testware and test coverage                                        |
|-----------------------------------------|------------------------------------------------------------------------------------|
| Defect correction                       | Reuse relevant tests for confirmation testing and select regression tests.         |
| Intentional change to expected behavior | Review and update affected testware.                                               |
| Introduction of new functionality       | Derive additional tests addressing newly introduced behavior and associated risks. |
| Integration of components               | Extend coverage to interactions, interfaces, and dependencies.                     |
| Removal of functionality                | Review and retire tests that are no longer applicable.                             |
| Identification of coverage gaps         | Supplement existing tests to address previously uncovered behavior or conditions.  |

The traceability relationships maintained between the test basis and testware support these adjustments by identifying the tests affected by individual changes. Extending test coverage therefore involves more than increasing the number of test cases, as additional tests should address behavior, conditions, or interactions that are not adequately covered by the existing testware.

!!! example "Evolving test coverage alongside shopping cart development"

    Continuing the online shop example, the correction of DEF-CART-01 becomes available in Build B, while subsequent builds introduce the shopping cart user interface and checkout functionality.

    ![Evolving Test Coverage Across Iterations and Increments](./assets/images/evolving_test_coverage_across_iterations_and_increments.png)

    In Build B, the team executes TC-CART-04 for confirmation testing and selects the remaining shopping cart API tests for regression testing. The resulting records are added to the existing test execution records without replacing the results obtained from Build A.

    | Execution ID | Test case ID | Build   | Actual result                                                                         | Execution status |
    |--------------|--------------|---------|---------------------------------------------------------------------------------------|------------------|
    | RUN-CART-06  | TC-CART-04   | Build B | Addition rejected, quantity remains 3, and explanatory error information is returned. | Passed           |
    | RUN-CART-07  | TC-CART-01   | Build B | A cart item is created with a quantity of 1.                                          | Passed           |
    | RUN-CART-08  | TC-CART-02   | Build B | The cart item quantity becomes 2.                                                     | Passed           |
    | RUN-CART-09  | TC-CART-03   | Build B | The cart item quantity becomes 3.                                                     | Passed           |
    | RUN-CART-10  | TC-CART-05   | Build B | The cart subtotal becomes €35.00.                                                     | Passed           |

    The confirmation result is associated with DEF-CART-01 through the Defect Resolution and Verification worksheet of the Defect Register, while the regression results provide evidence about the existing behavior evaluated following the correction. Since the expected behavior has not changed, the established API test cases remain applicable.

    The introduction of the shopping cart user interface in Build C requires additional tests addressing the presentation of cart information and customer interactions. In contrast, the planned introduction of checkout functionality in Build D extends the test basis to include the transfer of cart contents and pricing information between the shopping cart and checkout.

    The team maintains the newly established test conditions and test cases within the existing test analysis and design records and extends their traceability relationships. The following matrix provides a consolidated view of these relationships across the successive builds.

    | Test basis reference | Test condition ID | API tests established for Build A | UI tests established for Build C | Integration tests prepared for Build D |
    |----------------------|-------------------|-----------------------------------|----------------------------------|----------------------------------------|
    | AC-CART-01           | COND-CART-01      | TC-CART-01                        | TC-CART-06                       | Not applicable                         |
    | AC-CART-02           | COND-CART-02      | TC-CART-02, TC-CART-03            | TC-CART-07                       | Not applicable                         |
    | AC-CART-03           | COND-CART-03      | TC-CART-03, TC-CART-04            | TC-CART-08                       | Not applicable                         |
    | AC-CART-04           | COND-CART-04      | TC-CART-05                        | TC-CART-09                       | Not applicable                         |
    | REQ-CHK-01           | COND-CART-05      | Not applicable                    | Not applicable                   | TC-CART-10                             |
    | REQ-CHK-01           | COND-CART-06      | Not applicable                    | Not applicable                   | TC-CART-11                             |

    The additional test conditions associated with checkout functionality address the following aspects of the evolving product.

    | Test condition ID | Test condition                                                    |
    |-------------------|-------------------------------------------------------------------|
    | COND-CART-05      | Transfer of cart contents to checkout.                            |
    | COND-CART-06      | Consistency of pricing information between the cart and checkout. |

    The matrix demonstrates two ways in which planned test coverage can evolve. Build C introduces additional tests addressing existing test conditions from the user interface perspective, while Build D requires additional test conditions and corresponding tests addressing newly introduced interactions.

    These relationships represent designed test coverage. Determining which conditions have actually been exercised requires the corresponding execution records, while evaluating whether the observed behavior satisfies expectations requires consideration of their recorded results.

As testware accumulates throughout development, relevant tests can be organized into reusable **regression test suites** that are maintained by incorporating new tests, updating affected testware, and retiring tests that are no longer applicable. However, an expanding regression test suite does not require every available test to be executed following each change. Applying the principles discussed in [Build and Change-Related Testing](../../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md), teams select relevant tests according to change impact, product risks, and the evidence required.

The frequency of software changes makes test automation particularly valuable for repeatedly executing selected tests. Automated tests can support **continuous integration (CI)** by providing feedback as individual changes are integrated. For example, the established shopping cart API tests may be executed automatically whenever relevant service changes are integrated, while broader integration tests may depend on the availability of additional components and supporting environments.

Maintaining and extending test coverage enables teams to evaluate the product as its functionality evolves. The resulting evidence, together with stakeholder feedback and information about remaining limitations, provides a foundation for determining how subsequent development and testing activities should be adapted.

## Using Test Results and Feedback to Adapt Subsequent Work

In iterative, incremental, and Agile development, the evaluation of successive software builds provides recurring opportunities to reconsider planned work. Test results reveal discrepancies, coverage gaps, and limitations affecting the evaluation of the product, while stakeholder feedback helps determine whether the established expectations adequately reflect customer needs and intended use. Together, these findings may influence which functionality is developed next, how existing functionality is refined, and which testing activities receive additional attention.

![Using Test Results and Feedback to Adapt Subsequent Work](./assets/images/using_test_results_and_feedback_to_adapt_subsequent_work.png)

Applying the principles discussed in [Test Monitoring, Control, and Completion on Test Monitoring and Control](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-monitoring-and-control), teams evaluate findings in relation to development objectives, product risks, dependencies, and the feasibility of planned activities. Since different findings require different responses, their handling may involve several related work products.

| Source or type of finding | Possible adaptation of subsequent work                                                | Associated work product                  |
|---------------------------|---------------------------------------------------------------------------------------|------------------------------------------|
| Identified defect         | Prioritize correction and plan confirmation and regression testing.                   | Defect Register                          |
| Stakeholder feedback      | Refine existing requirements or introduce additional product capabilities.            | Product Backlog                          |
| Unclear requirements      | Clarify expected behavior and update affected testware.                               | Requirements and clarification records   |
| Test coverage gap         | Extend the testing scope to address previously uncovered behavior or risks.           | Test analysis and design records         |
| Newly identified risk     | Reassess risks and establish appropriate control actions.                             | Risk Register                            |
| Testing impediment        | Adjust planned activities, schedules, or supporting arrangements.                     | Test Monitoring and Control              |

In Agile development, findings requiring changes to product functionality may result in new backlog items, refinement of existing items, or changes to their priorities. Where a backlog item originates from a defect, risk, or other recorded finding, it can reference the corresponding record rather than independently maintain the same information.

!!! example "Adapting subsequent shopping cart and checkout development"

    Continuing the online shop example, the team has corrected and verified the stock validation defect DEF-CART-01 in Build B and extended the established testware to address the shopping cart user interface introduced in Build C.

    The following execution records provide evidence about the newly available user interface behavior.

    | Execution ID | Test case ID | Build   | Actual result                                                                       | Execution status |
    |--------------|--------------|---------|-------------------------------------------------------------------------------------|------------------|
    | RUN-CART-11  | TC-CART-06   | Build C | The product is displayed with a quantity of 1.                                      | Passed           |
    | RUN-CART-12  | TC-CART-07   | Build C | The displayed product quantity increases as expected.                               | Passed           |
    | RUN-CART-13  | TC-CART-08   | Build C | The displayed quantity remains unchanged, but no explanatory message is presented.  | Failed           |
    | RUN-CART-14  | TC-CART-09   | Build C | The displayed subtotal corresponds to the cart contents and product prices.         | Passed           |

    Investigation of RUN-CART-13 establishes that the shopping cart service correctly rejects additions exceeding available stock, but the user interface does not communicate the rejection to the customer as required by AC-CART-03. The team records this problem under DEF-CART-02 in the Defect Register.

    The defect is evaluated alongside findings obtained through stakeholder evaluations, coverage reviews, and assessments of environment readiness.

    | Finding reference | Finding                                                                                                  | Agreed action                                                        |
    |-------------------|----------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------|
    | DEF-CART-02       | The explanatory message required by AC-CART-03 is not displayed.                                         | Correct the user interface behavior before release.                  |
    | FB-CART-01        | Customers find repeated product additions inconvenient when purchasing multiple units.                   | Reconsider the priority of US-CART-03.                               |
    | GAP-CART-01       | Existing tests do not address changes in stock availability while products remain in the cart.           | Clarify expected behavior and extend the associated testware.        |
    | IMP-CHK-01        | The external payment test environment is not available.                                                  | Continue independent work and coordinate environment preparation.    |

    Although these findings influence subsequent planning, their handling does not necessarily need to be completed within the same increment. Based on their significance and dependencies, the team updates the Product Backlog to reflect the agreed changes affecting product functionality.

    | Backlog item ID | Description                                                             | Change to planned work             | Priority          | Related finding |
    |-----------------|-------------------------------------------------------------------------|------------------------------------|-------------------|-----------------|
    | DEF-CART-02     | Correct the missing explanatory message.                                | New defect correction item.        | High              | DEF-CART-02     |
    | US-CART-03      | Update product quantities directly within the shopping cart.            | Existing item reprioritized.       | High              | FB-CART-01      |
    | US-CART-05      | Handle changes in stock availability while products remain in the cart. | New item requiring refinement.     | To be determined  | GAP-CART-01     |

    The backlog references the relevant findings, while detailed defect information remains maintained within the Defect Register. Similarly, the external payment environment impediment remains associated with the monitoring and control records rather than being represented as a defect in the shopping cart functionality.

    The agreed actions also require adjustments to the testing arrangements for Build D.

    | Planned testing activity             | Adjustment                                                    | Dependency or condition                                        |
    |--------------------------------------|-------------------------------------------------------------- |----------------------------------------------------------------|
    | Shopping cart confirmation testing   | Include TC-CART-08 to verify the correction of DEF-CART-02.   | Corrected user interface available.                            |
    | Shopping cart regression testing     | Select relevant existing API and user interface tests.        | Updated shopping cart functionality available.                 |
    | Testing changing stock availability  | Prepare additional tests following requirements refinement.   | Expected behavior clarified.                                   |
    | Cart to checkout integration testing | Retain the planned execution of TC-CART-10 and TC-CART-11.    | Integrated shopping cart and checkout functionality available. |
    | External payment integration testing | Reconsider execution arrangements and environment preparation.| External payment test environment available and verified.      |

    These adjustments are reflected in the applicable testing plans, testware, and control records. Establishing an agreed action does not demonstrate that it has been implemented, so its completion and effectiveness need to be evaluated through subsequent development and testing activities.

Feedback may also contribute to improving the development and testing process itself. In Agile development, teams may use **retrospectives** to reflect on their working practices and establish improvements for subsequent work. For example, repeated delays caused by unavailable test environments may indicate a need for earlier dependency coordination, while recurring defects associated with unclear business rules may indicate a need for greater collaboration during requirements refinement. Evaluating the effectiveness of these improvements during subsequent iterations supports the Agile principle of regular reflection and adaptation.

While adapting subsequent work helps teams address identified defects, emerging needs, and testing limitations, the completion of individual development activities does not necessarily establish that the evolving product is ready for delivery. The following section examines how testing outcomes contribute to completion evaluations and release decisions.

## Evaluating Test Completion and Release Readiness

In iterative, incremental, and Agile development, test completion may be evaluated at several points throughout the evolution of the product, including the completion of individual development objectives, iterations, increments, and releases. Applying the principles discussed in [Test Monitoring, Control, and Completion on Test Completion and Completion Reporting](../../../test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-completion-and-completion-reporting), these evaluations consider achieved testing objectives, applicable exit criteria, execution results, coverage, outstanding defects, and remaining risks within the scope of the work under consideration.

In Agile development, testing outcomes may also contribute to determining whether the resulting work satisfies a **Definition of Done (DoD)**, which establishes shared completion and quality expectations for the product increment. These expectations may include relevant testing activities, code reviews, integration with existing functionality, and necessary documentation. Although acceptance criteria, exit criteria, and the Definition of Done all contribute to evaluating completed work, they serve different purposes.

| Concept                     | Purpose                                                                      | Example                                                                                          |
|-----------------------------|------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Acceptance criteria**     | Establish the conditions that particular functionality must satisfy.         | The shopping cart rejects quantities exceeding available stock and informs the customer.         |
| **Exit criteria**           | Establish the conditions for completing a defined testing activity or scope. | Planned tests addressing significant product risks have been executed.                           |
| **Definition of Done (DoD)**| Establish shared completion and quality expectations for the increment.      | Required tests have passed, code reviews are complete, and the functionality has been integrated.|

Functionality may satisfy its acceptance criteria without meeting the Definition of Done if other required quality activities remain incomplete. Similarly, completing an iteration or executing all planned tests does not independently establish that the applicable exit criteria have been satisfied. Outstanding work and unmet quality expectations may therefore require further consideration during subsequent planning.

![Evaluating Test Completion and Release Readiness](./assets/images/evaluating_test_completion_and_release_readiness.png)

Assessing **release readiness** extends the evaluation beyond individual work items to consider the capabilities included in the intended release and their combined behavior. Since a release may contain functionality developed across several iterations and increments, its evaluation needs to account for interactions, dependencies, relevant quality characteristics, and suitability for intended use. Applying the principles discussed in [Risk Management](../../../test_managment/risk_management/risk_management.md), teams consider remaining uncertainties in relation to the intended release scope and the potential consequences of delivering the software.

!!! example "Evaluating shopping cart and checkout release readiness"

    Continuing the online shop example, the team introduces checkout functionality in Build D while addressing findings obtained during the development and evaluation of the shopping cart.

    To illustrate the subsequent completion evaluation, assume that the correction of DEF-CART-02 becomes available in Build D, the associated confirmation and selected regression tests pass, and the planned cart to checkout integration tests are successfully executed. These assumptions represent additional testing outcomes beyond the execution records established for Builds A, B, and C.

    The following table consolidates the resulting evaluation using information from the applicable product backlog, test execution, defect management, and monitoring records.

    | Evaluation area                        | Current situation                                                                        | Implications for release readiness                                              |
    |----------------------------------------|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------|
    | Shopping cart stock restrictions       | Relevant corrections and subsequent tests are assumed successful.                        | Supports the evaluation of stock restriction behavior under tested conditions.  |
    | Shopping cart quantity management      | US-CART-03 remains planned for subsequent development.                                   | May be deferred if it is outside the intended release scope.                    |
    | Changing stock availability            | Expected behavior has been clarified, but additional tests remain unexecuted.            | Leaves uncertainty about changing stock conditions during shopping and checkout.|
    | Shopping cart and checkout integration | Selected integration tests are assumed to have passed.                                   | Supports the evaluation of the tested interactions.                             |
    | External payment processing            | Required integration testing remains incomplete because the environment is unavailable.  | Leaves uncertainty about payment behavior and successful order completion.      |

    The findings have different implications for the intended release. Direct quantity management may be deferred if it is not required by the agreed release scope or applicable quality expectations. However, the incomplete evaluation of external payment processing concerns functionality required for the planned release, while the unexecuted tests addressing changing stock availability leave additional uncertainty about checkout behavior.

    The team therefore recommends postponing the planned release until sufficient evidence can be obtained concerning the outstanding release requirements and associated product risks. This recommendation is communicated through the applicable Test Completion Report, together with the achieved testing outcomes, remaining limitations, and proposed arrangements for outstanding work.

The information obtained through these evaluations supports **release decisions**, which may involve proceeding with delivery, postponing the release, or reconsidering its intended scope. Testing provides evidence about the evaluated behavior and remaining uncertainties, while responsibility for authorizing delivery depends on the organization's established decision arrangements. If delivery proceeds despite outstanding risks, the applicable risk acceptance decisions and limitations need to be documented.

Regardless of the resulting release decision, completing testing for a defined portion of work does not necessarily conclude testing for the product. Relevant testware, execution history, outstanding defect records, and risk information remain available to support subsequent development, regression testing, and planning. The key concepts and relationships examined throughout both levels are consolidated in the [Iterative, Incremental, and Agile Approaches Summary](../summary.md).
