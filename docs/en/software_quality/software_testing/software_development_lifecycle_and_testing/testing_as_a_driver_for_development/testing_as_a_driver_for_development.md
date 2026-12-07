# Testing as a Driver for Development

## Table of Contents: Testing as a Driver for Development

- [Using Testing to Guide Software Development](#using-testing-to-guide-software-development)
- [Test-Driven Development (TDD)](#test-driven-development-tdd)
- [Acceptance Test-Driven Development (ATDD)](#acceptance-test-driven-development-atdd)
- [Behavior-Driven Development (BDD)](#behavior-driven-development-bdd)
- [Comparing TDD, ATDD, and BDD](#comparing-tdd-atdd-and-bdd)
- [Applying Test-Driven Approaches Across Development Lifecycles](#applying-test-driven-approaches-across-development-lifecycles)

**Testing as a Driver for Development** concerns the contribution of testing to the specification, design, and implementation of software. Establishing expected behavior before implementation enables participants to clarify requirements and obtain feedback as functionality evolves. Understanding how these expectations influence development provides a foundation for examining the practices through which testing guides the creation of software.

## Using Testing to Guide Software Development

Testing contributes to software development not only by evaluating existing work products but also by guiding their creation. When developers, testers, and business representatives establish expected behavior through concrete examples before implementation, the resulting tests can influence design decisions and provide feedback about the developing functionality. This relationship forms the foundation of **test-driven approaches**, including **Test-Driven Development (TDD)**, **Acceptance Test-Driven Development (ATDD)**, and **Behavior-Driven Development (BDD)** **(ISTQB, 2024, Section 2.1.3)**. Although these approaches share the principle of establishing expectations before implementation, their contributions differ according to the behavior being specified, the participants involved, and the development decisions they support, as summarized in the following table.

| Contribution              | Influence on software development                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------- |
| Requirement clarification | Concrete examples help identify ambiguous, incomplete, or conflicting expectations.            |
| Shared understanding      | Participants establish a common interpretation of the behavior to be implemented.              |
| Software design           | Expected behavior influences the structure, responsibilities, and interfaces of software.      |
| Implementation            | Established tests and examples provide concrete objectives for implementing functionality.     |
| Development feedback      | Test results help determine whether implementation satisfies established expectations.         |
| Software evolution        | Previously established tests help preserve expected behavior during subsequent modifications.  |

Preparing tests before implementation does not necessarily constitute a test-driven approach. The distinction lies in whether the established expectations and feedback from evaluating them actively influence implementation decisions rather than merely providing a basis for subsequent evaluation.

!!! example "Using expected behavior to guide shopping cart development"

    Consider the development of shopping cart functionality for the online shop. An initial requirement states that customers can add products to their shopping carts. Before implementing this functionality, developers, testers, and business representatives examine representative situations to clarify the expected behavior and establish examples that can guide implementation.

    | Situation                                      | Expected behavior                                                                 |
    | ---------------------------------------------- | ----------------------------------------------------------------------------------|
    | A product is added for the first time.         | The product appears in the shopping cart with a quantity of one.                  |
    | An existing product is added again.            | The quantity of the existing product increases by one.                            |
    | The requested quantity exceeds available stock.| The request is rejected, the quantity remains unchanged, and a message is shown.  |
    | A product is added successfully.               | The shopping cart subtotal reflects the updated quantities and prices.            |

    These examples reveal that implementing the ability to add products requires more than inserting items into the shopping cart. The implementation must account for existing quantities, available stock, subtotal calculations, and communication with the customer. Establishing these expectations beforehand allows the team to address the corresponding business rules and technical responsibilities during development rather than discovering them only after the functionality has been implemented. Tests derived from these examples can subsequently provide feedback as the implementation evolves.

Although test-driven approaches help establish and preserve expected behavior, passing the established tests does not demonstrate that every relevant requirement, operating condition, or quality characteristic has been addressed. Their effectiveness depends on the adequacy of the selected examples, and additional testing remains necessary to investigate previously unidentified problems and broader quality characteristics. Within this broader testing effort, expectations can guide development at different levels of abstraction, ranging from individual components to product capabilities expressed in terms of stakeholder needs. At the technical implementation level, this relationship is particularly evident in Test-Driven Development (TDD), which connects automated tests, implementation, and design refinement through short development cycles.

## Test-Driven Development (TDD)

**Test-Driven Development (TDD)** is a software development approach in which automated tests are created before the corresponding production code and guide its incremental implementation and refinement **(ISTQB, 2024, Section 2.1.3)**. Although commonly applied at the [component level](../../levels_of_testing/component_testing/component_testing.md) to obtain rapid feedback about individual units of functionality, TDD is not restricted to a particular test level, programming language, or architectural layer. Its development process follows a repeating cycle known as **Red, Green, Refactor**, in which each stage serves a distinct purpose, as summarized in the following table.

| Stage        | Development activity                                                                                       | Expected outcome                                                                          |
| ------------ | -----------------------------------------------------------------------------------------------------------| ----------------------------------------------------------------------------------------- |
| **Red**      | Create and execute a test expressing behavior that has not yet been implemented.                           | The test fails for the expected reason, revealing the absence of the required behavior.   |
| **Green**    | Implement the minimum production code necessary to satisfy the new test.                                   | The new test passes, and previously established tests continue to pass.                   |
| **Refactor** | Improve the internal structure of the production code and, where appropriate, the associated test code.    | The code becomes easier to understand and maintain without changing its expected behavior.|

The following diagram illustrates how the three stages form a repeating development cycle in which each newly established expectation guides implementation and subsequent refinement.

![Red, Green, Refactor cycle](./assets/images/tdd_cycle.png)

Before proceeding from Red to Green, developers should investigate failures caused by incorrect configuration, test preparation, or test implementation rather than the absence of the required behavior. Once the tests pass, refactoring may involve removing duplication, improving naming, or clarifying component responsibilities. The discount calculation example illustrates how these decisions arise across successive development cycles.

!!! example "Developing promotional discount functionality using TDD"

    Consider the development of the discount calculation component for the online shop, where an established business rule specifies that an eligible merchandise subtotal receives a promotional discount of 10%. Rather than implementing the complete discount calculation functionality immediately, the developer begins the **Red stage** by creating an automated test specifying that an eligible merchandise subtotal of €100 should produce a discount of €10. The following example uses JavaScript with Jest to express this expectation.

    ```javascript
    test("calculates a 10% discount for an eligible subtotal", () => {
        expect(calculateDiscount(100, true)).toBe(10);
    });
    ```

    Assuming that the initial implementation of `calculateDiscount()` returns zero, executing the test produces the expected failure because the required discount calculation behavior has not yet been implemented. Having established that the test detects this missing behavior, the developer proceeds to the **Green stage** by introducing the minimum implementation necessary to satisfy the established expectation.

    ```javascript
    function calculateDiscount(subtotal, isEligible) {
        return subtotal * 0.10;
    }
    ```

    The test now passes because the function returns the expected discount of €10. The developer reviews the implementation for potential structural improvements during the **Refactor stage**, but no changes are considered necessary at this point. Since the existing test does not establish how the function should behave when the customer is ineligible for the promotion, the developer begins another development cycle by creating an additional test specifying that an ineligible merchandise subtotal should not receive a promotional discount.

    ```javascript
    test("does not apply a discount to an ineligible subtotal", () => {
        expect(calculateDiscount(100, false)).toBe(0);
    });
    ```

    Executing the new test produces the expected failure because the current implementation applies the discount regardless of eligibility. The developer therefore extends the implementation to account for the additional business rule while preserving the previously established discount calculation behavior.

    ```javascript
    function calculateDiscount(subtotal, isEligible) {
        if (!isEligible) {
            return 0;
        }

        return subtotal * 0.10;
    }
    ```

    With both tests now passing, the developer proceeds to refactor the implementation by replacing the unexplained numeric value with a named constant that communicates its purpose. This modification improves readability and makes the promotional discount rate easier to identify and maintain without changing the calculation behavior.

    ```javascript
    const PROMOTIONAL_DISCOUNT_RATE = 0.10;

    function calculateDiscount(subtotal, isEligible) {
        if (!isEligible) {
            return 0;
        }

        return subtotal * PROMOTIONAL_DISCOUNT_RATE;
    }
    ```

    Executing both tests again provides evidence that the structural improvement has preserved the previously evaluated behavior. Subsequent development cycles may introduce additional expectations concerning minimum qualifying amounts, discount restrictions, and monetary rounding as the corresponding business rules are clarified, allowing the functionality and its supporting tests to evolve together.

Writing tests before production code encourages developers to consider how functionality will be accessed, which inputs it requires, what outcomes it produces, and how its dependencies can be controlled. These considerations can improve [testability](../../fundamentals_of_testing/2_level/2_fundamentals_of_testing.md#testability), clarify interfaces, and promote focused component responsibilities, provided that developers make appropriate design decisions throughout the TDD cycle. As development progresses, the tests accumulated through successive cycles also form a reusable suite that supports [regression testing](../../types_of_testing/dynamic_testing/functional_testing/build_and_change_related_testing.md#regression-testing), allowing developers to evaluate whether subsequent modifications preserve previously established behavior.

The effectiveness of these tests, however, depends on the adequacy of the selected test conditions, the correctness of expected results, and the maintainability of the tests. Excessive coupling to implementation details may make refactoring difficult, while insufficiently varied test conditions may leave incorrect behavior undetected. In the discount calculation example, the two established tests evaluate discount calculation and eligibility but do not establish correctness for every qualifying amount, rounding condition, or promotional restriction.

Although TDD provides frequent feedback about implementation and supports the refinement of software design, the suitability of the resulting functionality also depends on whether the established expectations adequately represent stakeholder needs. Establishing these expectations requires collaboration between participants who contribute business, technical, and testing perspectives, forming the foundation of Acceptance Test-Driven Development (ATDD).

## Acceptance Test-Driven Development (ATDD)

**Acceptance Test-Driven Development (ATDD)** is a collaborative software development approach in which acceptance tests are established before implementing the corresponding functionality and used to guide its development. Derived from [acceptance criteria](../../levels_of_testing/acceptance_testing/acceptance_testing.md#acceptance-testing-scope-and-acceptance-conditions), these tests express expected product behavior from a business and stakeholder perspective **(ISTQB, 2024, Section 2.1.3)**. Whereas TDD commonly guides technical implementation, ATDD emphasizes establishing a shared understanding of what the functionality must accomplish to satisfy stakeholder expectations.

To establish this understanding, ATDD brings together business representatives, developers, and testers, whose complementary perspectives help transform requirements into concrete and testable expectations. Business representatives clarify intended outcomes and applicable business rules, developers consider technical feasibility and implementation implications, and testers identify alternative scenarios, boundary conditions, and potentially overlooked expectations. The resulting acceptance tests serve as a shared reference for development and evaluation, supported by the following activities, which may be repeated as requirements and product capabilities evolve.

| Activity                     | Purpose                                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| Discuss requirements         | Establish a shared understanding of stakeholder needs, business rules, and intended outcomes.   |
| Establish acceptance criteria| Clarify the conditions that the functionality must satisfy to be considered acceptable.         |
| Derive acceptance tests      | Express acceptance criteria through concrete scenarios, input conditions, and expected outcomes.|
| Implement functionality      | Develop the corresponding functionality using the established acceptance tests as guidance.     |
| Evaluate implemented behavior| Determine whether the implementation satisfies the expectations expressed by the tests.         |
| Refine expectations          | Address newly identified needs, ambiguities, and inconsistencies through further collaboration. |

The following diagram illustrates how the complementary perspectives of business representatives, developers, and testers contribute to acceptance tests that guide implementation and provide feedback for further refinement.

![Collaborative acceptance test-driven development](./assets/images/atdd_process.png)

Acceptance tests should describe expected behavior in terms that are understandable to the participating stakeholders without unnecessarily prescribing implementation details. Depending on the functionality and applicable business rules, these tests may be expressed through structured scenarios, tables of input conditions and expected outcomes, or other suitable specification formats. Although automation can provide frequent feedback during development and support subsequent regression testing, ATDD does not require every acceptance test to be automated. Its defining characteristic is the collaborative establishment and use of acceptance tests to guide development.

!!! example "Developing shopping cart functionality using ATDD"

    Consider the online shop requirement that customers must be able to add products to their shopping carts. Before implementing the corresponding functionality, the business representative, developer, and tester discuss how the shopping cart should behave when products are added under different conditions. The business representative clarifies that adding an existing product should increase its quantity rather than create a separate entry, while the tester raises questions concerning available stock and subtotal calculations. The developer considers how these expectations can be supported by the shopping cart service and customer interface. Through this discussion, the participants establish the following acceptance criteria.

    | Acceptance criterion ID | Acceptance criterion                                                                                            |
    | ----------------------- | ----------------------------------------------------------------------------------------------------------------|
    | `AC-CART-01`            | Adding a product for the first time creates a shopping cart entry with a quantity of one.                       |
    | `AC-CART-02`            | Adding an existing product increases its quantity by one when sufficient stock exists.                          |
    | `AC-CART-03`            | Exceeding available stock is rejected without changing the quantity, and an explanatory message is provided.    |
    | `AC-CART-04`            | The shopping cart subtotal reflects the quantities and prices of the included products.                         |

    To make these acceptance criteria sufficiently concrete to guide implementation, the participants derive acceptance tests using representative product quantities, stock levels, and prices. Assuming that Product A costs €10 and has three units available, while Product B costs €15 and has one unit available, the following scenarios express the expected behavior before the corresponding functionality is implemented.

    | Acceptance test ID | Acceptance criterion | Initial condition                    | Customer action        | Expected outcome                                                   |
    | ------------------ | -------------------- | ------------------------------------ | ---------------------- | ------------------------------------------------------------------ |
    | `AT-CART-01`       | `AC-CART-01`         | Product A is not in the cart.        | Add Product A.         | Product A appears with a quantity of one.                          |
    | `AT-CART-02`       | `AC-CART-02`         | The cart contains one unit of A.     | Add Product A again.   | The quantity of Product A increases to two.                        |
    | `AT-CART-03`       | `AC-CART-02`         | The cart contains two units of A.    | Add Product A again.   | The quantity of Product A increases to three.                      |
    | `AT-CART-04`       | `AC-CART-03`         | The cart contains three units of A.  | Add Product A again.   | The quantity remains three, and an explanatory message is provided.|
    | `AT-CART-05`       | `AC-CART-04`         | The cart contains two units of A.    | Add one unit of B.     | The shopping cart subtotal becomes €35.                            |

    These acceptance tests provide concrete development objectives without prescribing how shopping cart entries are stored, stock availability is determined, or subtotals are calculated. Developers can use TDD to implement the underlying functionality and evaluate the integrated behavior against the acceptance tests as the service and customer interface become available. For example, rejecting an unavailable quantity at the service level does not fully satisfy `AT-CART-04` if the customer interface fails to provide the required explanatory message. The acceptance test thus guides development toward the complete outcome expected by the customer rather than only the underlying stock restriction logic.

The value of acceptance tests depends on the quality of collaboration and the adequacy of the established scenarios, since incomplete or incorrect expectations may guide implementation toward behavior that does not satisfy stakeholder needs. This limitation also helps distinguish ATDD from [Acceptance Testing](../../levels_of_testing/acceptance_testing/acceptance_testing.md) as a test level. While ATDD establishes expectations before implementation and uses them throughout development, acceptance testing evaluates whether the available product satisfies stakeholder needs and applicable acceptance conditions. Previously established acceptance tests may contribute to this evaluation, but their successful execution does not necessarily establish overall product acceptability when broader business, operational, contractual, or regulatory requirements must be considered.

The collaborative specification of expected behavior through concrete examples also forms the foundation of Behavior-Driven Development (BDD). While acceptance tests may be expressed in various formats, BDD places particular emphasis on a shared domain language through which stakeholders can communicate behavioral expectations and connect them to implementation and automated evaluation.

## Behavior-Driven Development (BDD)

**Behavior-Driven Development (BDD)** is a collaborative software development approach that guides implementation through concrete examples of expected behavior expressed in a **shared language** reflecting the terminology of the business domain. Building on the principles of TDD and ATDD, BDD emphasizes what the software should accomplish rather than how it should be implemented. The agreed behavioral examples can subsequently be transformed into automated tests that provide feedback throughout development **(ISTQB, 2024, Section 2.1.3)**.

To establish these behavioral expectations, business representatives, developers, and testers collaboratively explore concrete situations rather than relying exclusively on abstract requirements. Rather than treating the resulting examples solely as test specifications, participants use them to explore differences in interpretation and refine the language through which business rules are communicated. This process is supported by three complementary activities through which expected behavior is discovered, expressed, and evaluated.

| Activity          | Purpose                                                                                              |
| ----------------- | ---------------------------------------------------------------------------------------------------- |
| **Discovery**     | Explore stakeholder needs, business rules, and representative examples through collaboration.        |
| **Formulation**   | Express agreed examples as clear and structured behavioral scenarios using shared domain terminology.|
| **Automation**    | Connect behavioral scenarios to executable tests that provide feedback about implemented behavior.   |

The following diagram illustrates the relationship between discovery, formulation, and automation, including how evaluation feedback can prompt further collaboration and refinement.

![BDD discovery, formulation, and automation](./assets/images/bdd_activities.png)

These activities are closely related rather than representing separate development phases, since feedback from automated evaluation may reveal questions requiring further discovery and refinement. To connect discovery with automation, teams can express agreed examples using **Gherkin**, a structured language understandable to both technical and non-technical participants. Gherkin organizes related scenarios around product capabilities and uses keywords to distinguish initial circumstances, initiating events, and expected outcomes.

| Keyword            | Purpose                                                                                       |
| ------------------ | --------------------------------------------------------------------------------------------- |
| `Feature`          | Identifies a product capability or related area of functionality.                             |
| `Rule`             | Groups scenarios that illustrate a particular business rule.                                  |
| `Scenario`         | Describes a concrete example of expected behavior.                                            |
| `Given`            | Establishes the initial context or conditions under which the behavior occurs.                |
| `When`             | Describes the action or event that initiates the behavior.                                    |
| `Then`             | Specifies the expected observable outcome.                                                    |
| `And` and `But`    | Extend preceding steps with additional conditions, actions, or expected outcomes.             |
| `Background`       | Establishes common contextual steps for related scenarios.                                    |
| `Scenario Outline` | Defines a reusable scenario containing parameters that are replaced with concrete values.     |
| `Examples`         | Provides the values used to execute the different instances of a scenario outline.            |

The **Given, When, Then** structure encourages participants to distinguish the circumstances under which behavior occurs from the event that initiates it and the resulting outcome. Although this structure resembles the preconditions, actions, and expected results examined in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), its application in BDD emphasizes communicating business behavior through concrete examples that remain understandable to the participating stakeholders. Scenarios should therefore concentrate on meaningful domain concepts and observable outcomes rather than unnecessarily describing interface controls, database operations, or internal implementation details.

!!! example "Expressing shopping cart behavior using BDD"

    Building on the acceptance criteria established for the online shop in the preceding section, the participants formulate behavioral scenarios describing how customers add products to their shopping carts. Rather than introducing new business rules, these scenarios express the previously agreed expectations through a shared language that can guide implementation and subsequent evaluation.

    ```gherkin
    Feature: Adding products to the shopping cart

      Rule: Adding products must respect available stock

        Scenario: Adding a product for the first time
          Given Product A has 3 units available
          And Product A is not in the shopping cart
          When the customer adds Product A
          Then the shopping cart contains 1 unit of Product A

        Scenario: Adding an existing product
          Given Product A has 3 units available
          And the shopping cart contains 1 unit of Product A
          When the customer adds Product A
          Then the shopping cart contains 2 units of Product A

        Scenario: Attempting to exceed available stock
          Given Product A has 3 units available
          And the shopping cart contains 3 units of Product A
          When the customer adds Product A
          Then the shopping cart still contains 3 units of Product A
          And the customer receives an explanatory message

      Rule: The subtotal must reflect product quantities and prices

        Scenario: Updating the subtotal after adding a product
          Given Product A costs €10
          And Product B costs €15
          And the shopping cart contains 2 units of Product A
          And Product B has 1 unit available
          When the customer adds Product B
          Then the shopping cart subtotal is €35
    ```

    These scenarios express the expectations associated with `AC-CART-01` through `AC-CART-04` without specifying how shopping cart entries are stored, how stock availability is determined, or how the subtotal is calculated internally. Business representatives can review whether the scenarios accurately reflect the agreed business rules, while developers and testers can use the same descriptions to guide implementation and evaluation.

When several examples describe the same behavior under different input conditions, a **Scenario Outline** can express their common structure without repeating the complete scenario. Each row in the associated `Examples` table supplies concrete values for a separate scenario instance, allowing related conditions to be examined while maintaining a concise behavioral specification.

!!! example "Expressing related shopping cart scenarios using a Scenario Outline"

    The successful addition of an existing product can occur under different initial quantity conditions. Rather than maintaining separate scenarios with identical actions and expected behavior, the participants can express these examples through a single scenario outline.

    ```gherkin
    Scenario Outline: Increasing the quantity of an existing product
      Given Product A has 3 units available
      And the shopping cart contains <initial_quantity> units of Product A
      When the customer adds Product A
      Then the shopping cart contains <expected_quantity> units of Product A

      Examples:
        | initial_quantity | expected_quantity |
        | 1                | 2                 |
        | 2                | 3                 |
    ```

    The first example describes increasing the quantity from one to two, while the second examines the condition in which the resulting quantity reaches the available stock limit. Both examples illustrate the same business rule associated with `AC-CART-02`. The scenario involving an attempt to exceed available stock remains separate because it describes different expected behavior involving rejection of the requested operation.

Once the agreed behavior has been expressed through individual scenarios or scenario outlines, it can guide implementation through automated evaluation, applying the principles examined in [Test Execution](../../test_execution/overview.md). Gherkin scenarios are not independently executable, so BDD frameworks such as Cucumber associate their steps with executable code through **step definitions**. The following elements connect the behavioral specification to the software being evaluated.

| Element                | Responsibility                                                                                     |
| ---------------------- | -------------------------------------------------------------------------------------------------- |
| Behavioral scenario    | Describes the expected behavior using shared business and domain terminology.                      |
| Step definition        | Associates a scenario step with executable code that performs the corresponding test activity.     |
| Supporting test code   | Establishes test data, interacts with the software, and retrieves information about its behavior.  |
| Test execution result  | Indicates whether the observed behavior satisfies the expectations expressed by the scenario.      |

The following diagram illustrates how behavioral scenarios are connected through step definitions and supporting test code to the software being evaluated, with execution results providing feedback about the specified behavior.

![BDD automation structure](./assets/images/bdd_automation_structure.png)

Separating behavioral specifications from their technical implementation allows scenarios to remain understandable to stakeholders while supporting changes to the underlying automation. A scenario describing the addition of a product to a shopping cart, for example, may be evaluated through a service interface, an application programming interface, or a customer interface according to its expected outcomes and the capabilities being evaluated. The selected interaction point must nevertheless support the complete behavior expressed by the scenario, since evaluating an isolated service response cannot independently establish that the corresponding information is presented correctly to the customer.

!!! example "Connecting shopping cart behavior to executable tests"

    Consider the previously established scenario describing the addition of an existing product. Using Cucumber.js, the developer and tester associate its Gherkin steps with JavaScript step definitions that interact with the shopping cart functionality and evaluate the resulting product quantity.

    ```javascript
    const { Given, When, Then } = require("@cucumber/cucumber");
    const assert = require("node:assert/strict");

    Given("Product A has {int} units available", function (stock) {
        this.shop.setAvailableStock("A", stock);
    });

    Given(
        "the shopping cart contains {int} unit(s) of Product A",
        function (quantity) {
            this.shop.setCartQuantity("A", quantity);
        }
    );

    When("the customer adds Product A", function () {
        this.shop.addProduct("A");
    });

    Then(
        "the shopping cart contains {int} unit(s) of Product A",
        function (expectedQuantity) {
            const actualQuantity = this.shop.getCartQuantity("A");

            assert.equal(actualQuantity, expectedQuantity);
        }
    );
    ```

    In this illustrative implementation, `this.shop` represents a supporting test interface initialized before scenario execution. The step definitions establish available stock and initial cart quantities, perform the requested operation, and compare the resulting quantity with the expected value. Because quantities are supplied as parameters, the same definitions support both instances of the scenario outline. If the implementation does not yet support increasing existing product quantities, the corresponding scenario can reveal the missing behavior, guiding developers as they make changes and repeat the evaluation. Additional scenarios can subsequently guide stock restriction handling, subtotal calculation, and customer communication.

Connecting behavioral specifications to executable tests extends their usefulness beyond initial implementation. When scenarios remain aligned with current requirements and are regularly evaluated against the evolving software, they can serve as **living documentation** by revealing discrepancies between documented expectations and implemented behavior. Maintaining this relationship requires both effective collaboration and carefully formulated scenarios, since outdated expectations may produce misleading results, excessive implementation detail may increase maintenance effort, and overly abstract descriptions may provide insufficient guidance. Consequently, adopting Gherkin or a BDD automation framework does not independently constitute BDD when scenarios are created after implementation solely for automated testing without contributing to collaborative discovery and specification.

The scope of the resulting behavioral specifications depends on the examples discovered and formulated by the participants. Consequently, living documentation may accurately describe the evaluated scenarios while leaving other business rules, operating conditions, and quality characteristics insufficiently represented.

The emphasis on shared behavioral specifications distinguishes BDD from approaches primarily concerned with technical implementation or the establishment of acceptance tests, although these practices can overlap considerably. Comparing their objectives, specification formats, and feedback mechanisms helps explain how they can address complementary development needs without requiring separate or mutually exclusive processes.

## Comparing and Applying TDD, ATDD, and BDD

Although TDD, ATDD, and BDD share the principle of establishing expectations before implementing the corresponding functionality, they differ in their primary objectives, perspectives, and methods of expressing expected behavior. Understanding these differences helps determine how each approach contributes to software development and how their complementary practices can be incorporated into the same development process, as summarized in the following table.

| Characteristic       | TDD                                              | ATDD                                                               | BDD                                                    |
| -------------------- | ------------------------------------------------ | ------------------------------------------------------------------ | -------------------------------------------------------|
| Primary focus        | Technical implementation and design              | Business and acceptance expectations                               | Collaboratively specified behavior                     |
| Guiding question     | What behavior should the implementation satisfy? | What outcomes must be achieved to satisfy acceptance expectations? | How should the software behave in specific situations? |
| Main participants    | Primarily developers                             | Business representatives, developers, and testers                  | Business representatives, developers, and testers      |
| Specification form   | Automated tests                                  | Acceptance criteria and acceptance tests                           | Behavioral scenarios using shared language             |
| Development practice | Red, Green, Refactor                             | Collaborative definition of acceptance tests                       | Discovery, formulation, and automation                 |
| Typical scope        | Individual components and technical behavior     | Product capabilities and business outcomes                         | Behavior across different levels of abstraction        |
| Test automation      | Fundamental to the development cycle             | Applied where appropriate                                          | Commonly used for executable scenarios                 |
| Primary contribution | Implementation feedback and design refinement    | Alignment with stakeholder expectations                            | Shared understanding and living documentation          |

These approaches are complementary rather than mutually exclusive, since each addresses different but related aspects of software development. Within the online shop project, ATDD can establish acceptance expectations for shopping cart functionality, BDD can express and refine these expectations through concrete behavioral scenarios using shared domain terminology, and TDD can guide the implementation and refinement of the underlying components. Their combined application connects stakeholder expectations, observable product behavior, and technical implementation without requiring a predetermined sequence or the adoption of all three approaches. Instead, the appropriate combination depends on the nature of the functionality, the need for stakeholder collaboration, the complexity of the implementation, and the opportunities for obtaining timely feedback, all of which are influenced by how specification, implementation, and evaluation activities are organized throughout the software development lifecycle.

In [Sequential Development Models](../sequential_development_models/overview.md), requirements and design specifications are typically established before substantial implementation begins, providing a foundation for acceptance tests and behavioral scenarios while allowing individual components to be developed through short implementation cycles within the broader sequential organization. By contrast, in [Iterative, Incremental & Agile Approaches](../iterative_incremental_agile_approaches/overview.md), expectations are established and refined progressively through activities such as backlog refinement and iteration planning. These differences influence the timing and scope of specification, collaboration, and implementation feedback, as reflected in the application of each approach across the following lifecycle arrangements.

| Approach | Sequential development                                                                                | Iterative, incremental, and Agile development                                                 |
| -------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------|
| **TDD**  | Guides implementation through short development cycles within the implementation phase.               | Guides implementation and refinement continuously as functionality evolves.                   |
| **ATDD** | Establishes acceptance tests from requirements and agreed acceptance criteria before implementation.  | Establishes and refines acceptance tests for upcoming product capabilities and increments.    |
| **BDD**  | Supports collaborative requirements clarification and behavioral specification before implementation. | Supports continuous discovery, formulation, and evaluation of evolving product behavior.      |

Regardless of the development lifecycle or combination of approaches, the resulting tests and behavioral specifications must remain aligned with the current test basis. Maintaining this alignment in sequential development may require particular attention to coordinating changes to previously established specifications, whereas iterative and incremental development requires regular refinement of expectations as requirements and product capabilities evolve. Despite these differences, the effectiveness of test-driven approaches depends on appropriate stakeholder involvement, maintainable tests and specifications, and timely feedback that actively informs development decisions.

By establishing expectations before implementation and providing feedback as functionality evolves, test-driven approaches extend the contribution of testing beyond the evaluation of completed functionality to encompass requirements clarification, software design, and implementation. Together with the development models, testing activities, and collaborative practices examined throughout this chapter, these approaches illustrate how testing contributes to software quality across the development lifecycle. The [Software Development Life Cycle and Testing: Summary](../summary.md) consolidates these complementary perspectives and the principal relationships between them.
