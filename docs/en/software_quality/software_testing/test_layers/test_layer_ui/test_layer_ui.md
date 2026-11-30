# Test Layer UI

## Table of Contents: Test Layer UI

- [Preparing for UI Testing](#preparing-for-ui-testing)
- [Functional Checks Through the UI](#functional-checks-through-the-ui)
- [Visual Verification](#visual-verification)
- [Testing User Flows](#testing-user-flows)
- [Investigating and Recording UI Test Results](#investigating-and-recording-ui-test-results)

This chapter develops practical skills for testing application behavior through the **user interface (UI)**. It focuses on preparing suitable starting conditions, performing functional and visual checks, and following user flows while comparing observed behavior with expected results. The examples use manual interaction with an online shop to demonstrate what to check, what evidence to collect, and how to recognize when a result requires further investigation. The same testing objectives may also be supported by automated UI checks.

## Preparing for UI Testing

Before performing a UI check, a tester establishes the conditions needed to perform the check and interpret its result. The same action can produce different behavior depending on the application version, browser, user account, available data, or state left by an earlier interaction. Preparing a known starting point helps the tester compare observed behavior with the expected result and repeat the check when necessary.

The tester first identifies what is being tested and the **expected behavior**. This may be defined in a requirement, acceptance criterion, approved design, or another relevant part of the test basis. For example, an online shop requirement might state that a customer cannot proceed to checkout with an empty cart. The tester uses that requirement to determine the starting conditions and expected result rather than assuming that the application's current behavior is correct. If the expected behavior is unclear or conflicting, the tester seeks clarification before drawing a conclusion.

The tester then confirms that the application is available in the intended **test environment** and that the correct build or version is being tested. UI testing also requires attention to the supported browser, operating system, and device or viewport size where these are relevant to the check. A desktop layout check, for example, needs an appropriate viewport, while a check of behavior in a particular supported browser needs that browser and version. Where the check depends on another service or prepared application state, the tester also confirms that the dependency is available or records any limitation that prevents the intended behavior from being evaluated. The tester records the environment details needed to interpret or reproduce the result.

The **starting state** includes both the application's state and the browser session. For an online shop, this may involve opening the correct page, signing in with a suitable test account, and confirming whether the cart should be empty or contain products. Cookies, local storage, and an existing session can affect what the UI displays or which actions are available. The tester therefore establishes the session state required by the check. This does not mean clearing browser data before every test, since some checks specifically require a returning user or an existing session.

Suitable **test data** must also be available. The tester may need a product with a known price and stock status, an account with particular permissions, or an order in a specified state. The data should support the intended check without introducing unrelated uncertainty. Where a test changes shared data, the tester considers how to restore or prepare it for subsequent checks. Approved test accounts and data should be used instead of real customer information.

!!! example "Preparing to test checkout with an empty cart"

    A tester is preparing to check a requirement stating that a customer cannot proceed to checkout with an empty cart. The tester opens **Build A** of the online shop in the designated test environment using a supported desktop browser. The tester uses an approved test account that is otherwise eligible to proceed to checkout, opens the cart page, and establishes the required empty-cart state.

    The expected result is that the customer cannot proceed to checkout while the cart is empty. The tester checks the relevant acceptance criteria or approved design for any additional expectations about the checkout control or message, rather than assuming how the restriction must be presented. The tester records the build, browser, account state, and cart state needed to repeat the check.

    If the cart unexpectedly contains a product during preparation, the tester does not treat that observation as a failure of the empty-cart checkout requirement. The tester establishes the required starting state and, if the unexpected cart contents indicate a separate problem, records the observation for investigation.

Once the expected behavior, environment, starting state, and test data are established, the tester can perform the intended interaction and compare the observed result with the expectation. The following section examines **Functional Checks Through the UI** and how testers verify application behavior using visible controls and responses.

## Functional Checks Through the UI

**Functional checks through the UI** verify whether the application behaves as specified when a user interacts with its controls, pages, and forms. After establishing the required starting conditions, the tester performs an action and compares the observed result with the expected behavior. The focus is on what the application does, such as adding the selected product to a cart, rather than how the interface looks.

To prepare functional checks, the tester identifies the behavior to examine, selects suitable test conditions and data, and determines the expected results from the test basis. Testers commonly use [black-box test techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md) to design these checks and may use scenarios from use cases to examine how users achieve their goals. The selected checks can be documented as **test cases** with defined starting conditions, interactions, and expected results. Where a less detailed guide is appropriate, testers may use [checklist-based testing](../../test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md#checklist-based-testing) to identify recurring checks. Checks may be performed independently or combined into a broader scenario. An **end-to-end test** follows a application process across the relevant integrated parts of the application, while an individual UI check may examine only one behavior.

When performing the checks, the tester verifies that **controls and navigation** produce their intended results in the relevant application states. Buttons, links, checkboxes, and quantity selectors should perform the specified actions, and navigation should open the expected page or view while preserving any required state. The tester examines the resulting **visible state changes**, such as updated cart contents, quantities, subtotals, or available actions, rather than treating a response from the control as proof of success. For example, a removal confirmation does not establish that a product was removed if it is still listed in the cart. Where the specification requires a change to persist after navigation or a page refresh, the tester checks that behavior as well.

**Forms and validation** require checks of both accepted and rejected input. The tester enters or submits selected values and observes whether the application applies the specified rules. The expected response comes from the test basis rather than an assumption about how the interface should reject a value. This may include checking that a required validation message appears with the specified content.

!!! example "Applying black-box test techniques to cart quantity checks"

    The online shop specifies that an available product costs **€20**, its initial cart quantity is **1**, and permitted quantities are whole numbers from **1 to 5**. The product subtotal must equal the unit price multiplied by the accepted quantity. The tester prepares **Build A** with the product in the cart and selects functional checks for the quantity rule.

    Using **equivalence partitioning**, the tester identifies three partitions for whole-number quantities. Values below 1 are invalid, values from 1 to 5 are valid, and values above 5 are invalid. The tester selects quantity 3 from the valid partition, applies the update through the UI, and checks that the cart displays quantity 3 and a subtotal of €60.

    Using **boundary value analysis**, the tester selects 0 and 1 around the lower boundary and 5 and 6 around the upper boundary. The cart should accept quantity 1 with a subtotal of €20 and quantity 5 with a subtotal of €100. It should not apply quantities 0 or 6. The tester checks any required validation response against the relevant acceptance criteria.

    The tester establishes a suitable cart state for each check, compares the observed behavior with the expected result, and records the outcome. The expected subtotals are calculated from the specified unit price and accepted quantity, not copied from the UI. These checks address the whole-number quantity range but do not cover every invalid input type. Additional checks may be needed for decimal or non-numeric values, as well as other cart behavior such as product removal and the restriction on proceeding to checkout with an empty cart.

Functional checks provide evidence about application behavior under the tested conditions. The following section examines **Visual Verification**, which focuses on how the interface presents information and controls. For example, a validation message may contain the correct text but still overlap the quantity control.

## Visual Verification

**Visual verification** checks whether the user interface presents information and controls as expected. The tester compares the displayed interface with the relevant acceptance criteria, approved design, or other agreed presentation requirements. This includes checking layout, readability, and the appearance of the interface in different application states. An interface can behave correctly while presenting information poorly, just as an interface can look correct while its controls do not perform their intended actions.

The tester checks the **layout** of the page or view, including the arrangement of headings, content, controls, and messages. Relevant observations include elements that overlap, text that is cut off, unexpected spacing, or controls that are obscured by other content. The tester uses the viewport, application state, and content required by the check, since the available space and displayed information can affect the layout. Relevant content variations, such as a long product name or a larger subtotal, may reveal clipping or overlap that is not visible with shorter values. The tester assesses differences against the applicable requirements rather than personal preferences.

**Readability** concerns whether users can read and distinguish the information presented. During a basic visual check, the tester looks for illegible or clipped text, text presentation that differs from specified sizes or styles, insufficient visual distinction between text and its background, or labels whose association with controls is unclear. These observations can identify issues for investigation, but they do not establish that the interface meets accessibility requirements. Detailed accessibility testing uses defined criteria and appropriate evaluation methods. Similarly, observing the layout in one supported browser and viewport does not establish compatibility across other browsers, devices, or screen sizes.

Visual verification also covers **dynamic updates** that occur after an interaction. A cart may change its layout when a product is added, a quantity is updated, or a validation message appears. Once an update has completed, the tester examines the intended resulting state and checks whether the updated content remains readable and surrounding elements are displayed as specified. Loading and error states are also examined when they are part of the selected scope. Checking that a subtotal has the correct value is a functional check, while checking that the updated subtotal is fully visible and does not overlap another element is a visual check. Both checks may be performed during the same interaction.

!!! example "Using a checklist to visually verify an online shop cart"

    A tester prepares **Build A** in the designated desktop browser and viewport. The tester uses the approved cart design and relevant acceptance criteria to determine the expected presentation, then applies the following checklist to the selected cart states.

    | Description                                                                                                                          | Status     | Notes |
    |------------------------------------------------------------------------------------------------------------------------------------- |------------|-------|
    | Verify that the product details, quantity control, subtotal, and removal control are arranged according to the approved design.      | Not Tested |       |
    | Check that the selected product name and price are fully visible and do not obscure adjacent content.                                | Not Tested |       |
    | Verify that the updated subtotal remains fully visible and the surrounding layout is presented as specified after a quantity update. | Not Tested |       |
    | Check that the validation message is readable, appears in the specified location, and does not overlap other content.                | Not Tested |       |
    | Verify that the empty-cart content and remaining controls are presented according to the approved design.                            | Not Tested |       |

    The tester uses the checklist to guide visual verification against the approved design and relevant acceptance criteria, recording each outcome in the **Status** column and relevant observations or evidence references in **Notes**. For example, if the validation message overlaps the quantity control, the tester records the discrepancy and includes the affected cart state, browser, viewport, and a screenshot reference. This finding concerns the message's presentation and does not, by itself, establish that the quantity validation rule has failed.

Visual verification provides evidence about the presentation of the interface in the states and environments examined. It does not replace functional, accessibility, or compatibility testing. The following section examines **Testing User Flows** and how testers follow related interactions to evaluate behavior across a user journey.

## Testing User Flows

A **user flow** is a sequence of related interactions through which a user attempts to achieve a goal. Testing a user flow extends functional checking across connected steps to evaluate whether the application supports that goal and carries the required state from one step to the next. The **happy path** is the expected route when the required conditions are satisfied and the user provides valid input. To test it, the tester identifies the starting conditions, the interactions, and a specific expected outcome. For example, a customer may add a product to the cart, change its quantity, and proceed to checkout. The goal is not simply to open the checkout review, but to reach it with the selected product and accepted quantity retained.

The tester uses **checkpoints** at important points in the flow to compare the observed state with the expected state and identify where behavior first differs from the expectation. Because the steps are **dependent**, a discrepancy at one checkpoint may prevent later checkpoints from being evaluated meaningfully. If adding a product fails, continuing with an empty cart does not test the intended checkout flow. The tester records the discrepancy and determines which later checks remain meaningful. Preparing the required state separately may allow an individual functional check to continue, but it does not demonstrate that the original flow succeeded.

!!! example "Following the happy path from cart to checkout"

    A tester prepares **Build A** of the online shop with an empty cart, an available product priced at **€20**, and an approved account that is eligible to proceed to checkout. The goal is to reach the checkout review with the selected product, accepted quantity, and product subtotal retained. The diagram shows the expected states at three checkpoints and the possible outcomes at the final checkpoint.

    ```mermaid
    flowchart LR
        A["Starting state<br/>Empty cart, eligible account"]
        B["Add €20 product and open cart"]
        C["Checkpoint 1<br/>Product, quantity 1, subtotal €20"]
        D["Change quantity to 3"]
        E["Checkpoint 2<br/>Quantity 3, subtotal €60"]
        F["Proceed to checkout review"]
        G{"Checkpoint 3<br/>Same product, quantity 3<br/>and subtotal €60 retained?"}
        H["Selected flow goal met"]
        I["Record discrepancy at<br/>checkout checkpoint"]

        A --> B --> C --> D --> E --> F --> G
        G -->|Yes| H
        G -->|No| I
    ```

    The tester follows the flow, comparing the visible state with the expected result at each checkpoint. If the cart accepts quantity 3 but the checkout review displays quantity 1, the tester records the discrepancy at the checkout checkpoint. Opening the review page alone does not satisfy the goal because the accepted quantity was not retained. The flow ends at checkout review and does not include placing or paying for an order.

A successful happy path provides evidence for the particular route, data, and conditions tested, but it does not cover every relevant behavior. Testers select additional flows and checks according to the requirements and risks, including situations involving invalid input, a customer changing an earlier choice, an unavailable product, or a service failure. The following section examines **Investigating and Recording UI Test Results** and how testers investigate unexpected observations and record supporting evidence.

## Investigating and Recording UI Test Results

When a UI check produces an unexpected result, the tester first establishes **what was observed** and how it differs from the expected behavior. A useful record describes the action performed, the relevant starting state, and the application's visible response. The tester also identifies the requirement, acceptance criterion, or other test basis that supports the expected result.

The tester performs a proportionate **initial investigation** to clarify the observation. This may involve confirming the intended build, checking the account and test data, or repeating the interaction from the required starting state. If the check is repeated, the tester retains the original result and records the outcome of the new attempt separately, even if it succeeds. If the expected behavior is unclear, the tester seeks clarification. If an unavailable environment or unmet starting condition prevents the intended check, the tester records that limitation rather than drawing a conclusion about behavior that could not be evaluated.

The result record includes the **context needed to interpret or reproduce the check**. Relevant details may include the application build, test environment, browser and version, operating system, viewport, account state, and test data. The tester records the steps or references the test case or flow that was followed, then distinguishes the expected result from the actual result. Details should be selected for their relevance. A viewport size may be essential for reproducing an overlap, while the accepted cart quantity may be more important when investigating a checkout discrepancy.

**Evidence** supports the written observation rather than replacing it. A screenshot can show a clipped label or an incorrect value, while a short recording may be more useful for a problem that occurs during a sequence of interactions. Where appropriate, browser developer tools can provide additional diagnostic evidence, such as a console error or a network request associated with the interaction, but the tester distinguishes these observations from a confirmed explanation of the failure. The tester captures evidence before changing the affected state where practical and includes enough context to make it understandable. Evidence should not expose passwords, payment details, or other sensitive information. When the observation warrants a defect report, the tester links the test result and supporting evidence to that report.

!!! example "Recording a quantity discrepancy at checkout"

    A tester follows the cart-to-checkout flow in **Build A** using the designated desktop browser. The cart accepts quantity 3 for the €20 test product and displays a product subtotal of €60. When the tester proceeds to the checkout review, the same product is displayed with quantity 1.

    The tester records the expected result that checkout retains the accepted quantity 3 and the actual result that checkout displays quantity 1. The record identifies Build A, the test environment, the browser and version used, the approved account state, the test product, and the steps leading to the discrepancy. The tester captures the cart and checkout states as evidence. If the flow is repeated from the required starting state, the tester records the new execution outcome separately and links it to the original observation where appropriate.

    The checkout checkpoint has failed because its observed result differs from the specified expectation. The tester reports the discrepancy without claiming that the checkout page, a service, or stored cart data caused it. If the incorrect quantity prevents a later check from being evaluated meaningfully, the tester records that limitation separately.

A **UI failure** shows that the behavior observed through the interface differs from the expected result, but it does not establish the underlying cause. Recording the observation and its supporting evidence gives the team a reliable starting point for further investigation.

The next topic, [Test Layer API](../test_layer_api/test_layer_api.md), explores how testers can examine application behavior through requests and responses without using the UI. Where the online shop exposes the relevant operations through an API, a tester could examine whether the quantity update is accepted and what quantity is returned for checkout. This provides another point of observation, while the UI check remains necessary to establish what the customer sees.
