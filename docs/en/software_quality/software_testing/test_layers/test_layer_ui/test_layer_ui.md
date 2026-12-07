# Test Layer UI

## Table of Contents: Test Layer UI

- [UI Testing Objectives and Scope](#ui-testing-objectives-and-scope)
- [UI Testing Environment and Preparation](#ui-testing-environment-and-preparation)
- [Functional Testing Through the UI](#functional-testing-through-the-ui)
- [Visual Testing Through the UI](#visual-testing-through-the-ui)
- [Testing User Flows](#testing-user-flows)
- [Browser Developer Tools in UI Testing](#browser-developer-tools-in-ui-testing)
- [Investigating and Recording UI Test Results](#investigating-and-recording-ui-test-results)

The **user interface (UI)** provides access to application functionality through controls and information available to users. Testing through this interface enables testers to examine responses to user actions, including outcomes that depend on underlying application functionality. The objectives and scope of UI testing determine which of these interactions and observations are relevant to an evaluation.

## UI Testing Objectives and Scope

The primary objective of **UI testing** is to determine whether the application supports intended interactions, produces required outcomes, and presents information according to applicable functional and non-functional requirements. Depending on the evaluation objectives, the **test object** may be the interface itself, an application capability accessible through it, or a sequence of interactions involving integrated functionality.

Testing through the UI involves two closely related aspects: **interaction points**, through which testers initiate actions or provide input, and **observation points**, through which they obtain information about the resulting behavior. An interface element may serve both purposes. For example, a quantity control allows a customer to modify the requested product quantity while also displaying the currently selected value. The following table illustrates common interaction and observation points within the user interface.

| Interaction point       | Interaction performed                  | Observable behavior                                  |
| ----------------------- | -------------------------------------- | ---------------------------------------------------- |
| Button                  | Initiate an operation                  | Resulting action, state change, or feedback          |
| Link or navigation menu | Navigate to another page or view       | Displayed content and navigation state               |
| Input field             | Enter or modify information            | Displayed value and validation response              |
| Selection control       | Select or change an available option   | Selected value and associated behavior               |
| Form                    | Provide and submit related information | Submission result, confirmation, or error message    |
| Interactive content     | Expand, filter, or modify content      | Updated content and presentation                     |

Not all observations require an interaction with a particular interface element. Displayed information, loading indicators, notifications, and changes in the presentation of content may also provide evidence about application behavior. As illustrated in the following diagram, testers interact with the application through available interface elements and evaluate its observable responses against established expectations.

![UI testing interaction and observation points](./assets/images/ui_testing_interaction_and_observation_points.png)

Applying the principles established in [Test Scope and Objectives](../../test_managment/test_planning/test_planning.md#test-scope-and-objectives), the **scope of UI testing** is determined by the selected capabilities, intended user activities, applicable requirements, and product risks. The following areas illustrate what may be included.

| Evaluation area          | Focus of UI testing                                                               |
| ------------------------ | --------------------------------------------------------------------------------- |
| Functional behavior      | Whether application functionality produces the expected results through the UI.   |
| User interactions        | Whether available controls support the intended actions and responses.            |
| Information presentation | Whether information and interface elements are displayed as required.             |
| Application states       | Whether the interface reflects the relevant conditions and changes in state.      |
| User flows               | Whether connected interactions support the intended user activities and outcomes. |
| Non-functional behavior  | Whether applicable quality requirements can be evaluated through the interface.   |

Functional and non-functional requirements, acceptance criteria, approved interface designs, interaction specifications, and use cases may establish the expectations for these evaluations. UI testing identifies the perspective through which an evaluation is performed rather than a separate test level or test type. As established in [Levels of Testing](../../levels_of_testing/overview.md) and [Types of Testing](../../types_of_testing/overview.md), system testing may examine integrated functionality through the UI, while acceptance testing may examine whether the available interactions support intended user activities.

!!! example "Establishing the objectives and scope of UI testing for an online shop"

    Consider an online shop where the selected UI testing scope covers shopping cart operations and progression to checkout. The following table relates the evaluation objectives to the interactions and observable outcomes.

    | Evaluation objective         | UI interaction                 | Expected observable behavior                            |
    | ---------------------------- | ------------------------------ | ------------------------------------------------------- |
    | Verify product addition      | Add an available product       | The selected product appears in the shopping cart.      |
    | Verify quantity modification | Change the product quantity    | The accepted quantity and subtotal are updated.         |
    | Verify quantity validation   | Attempt an invalid quantity    | The invalid quantity is not applied.                    |
    | Verify message presentation  | Trigger a specified validation | The required message is displayed as specified.         |
    | Verify product removal       | Remove a product from the cart | The product is no longer displayed in the cart.         |
    | Verify checkout navigation   | Proceed to checkout            | The checkout view opens with the required cart details. |

    These objectives guide the subsequent design of detailed test cases. The scope ends at the transition to checkout rather than covering the complete purchasing process.

UI checks may be performed manually or through automated execution, as examined in [Test Execution](../../test_execution/overview.md). Regardless of the execution approach, the selected scope must be translated into practical conditions for testing. Preparing the environment therefore involves identifying the supported configurations, data, and starting states needed to exercise the selected functionality.

## UI Testing Environment and Preparation

Preparation establishes the conditions under which UI checks can be performed and reproduced. Applying the principles established in [Test Environment and Resource Planning](../../test_managment/test_planning/test_planning.md#test-environment-and-resource-planning), testers identify the environmental characteristics and resources that influence the selected interactions. The following table summarizes the relevant considerations.

| Preparation consideration | Focus in UI testing                                                                                       |
| ------------------------- | --------------------------------------------------------------------------------------------------------- |
| Test basis                | Applicable requirements, acceptance criteria, approved interface designs, and interaction specifications. |
| Application version       | Build or version containing the functionality and interface elements selected for evaluation.             |
| Test environment          | Availability and configuration of the application and its supporting services.                            |
| Browser                   | Browser type, version, configuration, and relevant settings.                                              |
| Operating system          | Operating system and version where they influence application behavior or presentation.                   |
| Device and viewport       | Device characteristics, viewport dimensions, orientation, and supported interaction methods.              |
| User account              | Authentication state, assigned permissions, and relevant account characteristics.                         |
| Browser session           | Cookies, local storage, session storage, and other relevant browser state.                                |
| Application state         | Current page or view, existing selections, cart contents, and other established application conditions.   |
| Test data                 | Products, prices, quantities, accounts, and other information required for the selected evaluations.      |
| Dependencies              | Availability of services and resources required to perform the intended interactions.                     |

Where requirements, acceptance criteria, or approved designs provide incomplete or conflicting expectations, clarification may be needed before the corresponding check can be performed.

The **UI testing environment** encompasses both the deployed application and the conditions under which its interface is accessed. For web applications, the selected browser, operating system, display scaling, viewport, and input methods should reflect supported usage conditions and the evaluation objectives rather than arbitrary combinations of configurations.

An appropriate **starting state** encompasses the application state and browser session. Clearing browser data or starting a new session is not always appropriate, since some evaluations specifically concern returning users, retained preferences, or existing application conditions. Preparation also includes suitable **test data**, such as products with known prices and stock availability, and a means of restoring the required state after interactions modify it. Approved test accounts and suitable data should be used to avoid unnecessary exposure of personal information.

!!! example "Preparing the UI testing environment for checkout with an empty cart"

    Consider a requirement prohibiting checkout with an empty shopping cart. The following preparation isolates that restriction from unrelated account or environmental limitations.

    | Preparation consideration | Established condition                                                         |
    | ------------------------- | ----------------------------------------------------------------------------- |
    | Application version       | Build A of the online shop.                                                   |
    | Test environment          | Designated test environment with the required application services available. |
    | Browser                   | Supported desktop browser, with its version recorded.                         |
    | Viewport                  | Supported desktop viewport, with its dimensions recorded.                     |
    | User account              | Approved test account otherwise eligible to proceed to checkout.              |
    | Browser session           | Active authenticated session associated with the selected test account.       |
    | Application state         | Shopping cart page displayed with no products in the cart.                    |
    | Test basis                | Requirement prohibiting checkout with an empty shopping cart.                 |
    | Expected behavior         | The customer cannot proceed to checkout while the shopping cart is empty.     |

    The tester also examines the relevant acceptance criteria or approved interface design to determine whether additional expectations have been established concerning the availability of the checkout control, the presentation of an empty-cart message, or the feedback provided when checkout is attempted. The requirement prohibiting checkout does not independently establish whether the checkout control must be hidden, disabled, or otherwise prevented from initiating the operation.

    If the shopping cart unexpectedly contains a product during preparation, the required starting condition has not been established. The tester must therefore prepare the intended empty-cart state before evaluating the checkout restriction. If the unexpected cart contents represent a separate discrepancy against an established expectation, that observation may be recorded and investigated independently.

If a required dependency or starting condition cannot be established, the tester records the limitation before proceeding. Once preparation is complete, the selected interactions can be performed to evaluate whether controls and application operations produce the required functional outcomes.

## Functional Testing Through the UI

**Functional testing through the UI** examines whether user interactions produce the required application outcomes. A responsive control alone is insufficient: the initiated operation must also apply relevant business rules, update or preserve application state as required, and provide appropriate feedback. The following table illustrates common functional evaluation areas.

| Evaluation area       | Focus of evaluation                                                      | Online shop example                                               |
| --------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------- |
| Interactive controls  | Whether controls initiate the intended actions.                          | Adding or removing a product using the available controls.        |
| Navigation            | Whether navigation opens the expected page or view.                      | Navigating from the shopping cart to checkout.                    |
| Input handling        | Whether entered or selected values are processed as required.            | Entering or selecting a product quantity.                         |
| Input validation      | Whether valid and invalid input is handled according to specified rules. | Rejecting quantities outside the permitted range.                 |
| Business rules        | Whether application operations satisfy applicable business requirements. | Preventing checkout with an empty shopping cart.                  |
| Calculations          | Whether calculated values correspond to established expectations.        | Calculating the subtotal for the accepted quantity.               |
| State changes         | Whether interactions produce the required changes in application state.  | Updating the displayed cart contents after product removal.       |
| State persistence     | Whether relevant application state is retained when required.            | Retaining cart contents after navigation or page refresh.         |
| Feedback and messages | Whether interactions produce the required informational responses.       | Displaying a validation or confirmation message.                  |
| Conditional behavior  | Whether available interactions reflect the current application state.    | Disabling checkout when the shopping cart is empty, if specified. |

A single interaction may involve several evaluation areas. Modifying a product quantity, for example, may require checks of input validation, subtotal calculation, state changes, and feedback. Applying the principles established in [Test Design Fundamentals](../../test_case_design/test_design_fundamentals/test_design_fundamentals.md), testers derive the necessary conditions, inputs, and expected outcomes from the test basis rather than the application's existing behavior.

[Black-Box Testing Techniques](../../test_case_design/black_box_testing_techniques/black_box_testing_techniques.md) are particularly relevant to functional testing through the UI because they support the selection of test conditions and input values based on specified behavior without requiring knowledge of the underlying implementation. Depending on the functionality being evaluated, testers may apply equivalence partitioning, boundary value analysis, decision table testing, or state transition testing to examine different input conditions, combinations of business rules, and changes in application state.

The selected checks may be documented as test cases containing the required starting conditions, interactions, test data, and expected results, while [Checklist-Based Testing](../../test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md#checklist-based-testing) may support the evaluation of recurring functional characteristics where a less detailed execution guide is appropriate. The choice of documentation depends on the complexity of the behavior, the required reproducibility, and the information needed to evaluate and record the results.

!!! example "Applying black-box testing techniques to shopping cart quantity checks"

    Consider an online shop in which an available product has a unit price of **€20** and the permitted shopping cart quantity is a whole number from **1 to 5**. The product subtotal must equal the unit price multiplied by the accepted quantity. When an invalid quantity is attempted, the previously accepted quantity and corresponding subtotal must remain unchanged.

    The tester prepares **Build A** of the online shop with the selected product already present in the shopping cart at quantity 1 and a subtotal of €20. Sufficient stock is available to support all permitted quantities, ensuring that the selected checks evaluate the quantity restriction rather than an unrelated stock availability restriction.

    Applying **equivalence partitioning**, the tester identifies three partitions for whole-number quantities: values below 1, values from 1 to 5, and values above 5. Quantity 3 is selected as a representative value from the valid partition. Applying **two-value boundary value analysis**, the tester selects quantities 0 and 1 around the lower boundary and quantities 5 and 6 around the upper boundary. Together, these values support the following functional checks.

    | Initial quantity | Attempted quantity | Expected quantity | Expected subtotal | Expected behavior |
    | ---------------- | ------------------ | ----------------- | ----------------- | ----------------- |
    | 1                | 0                  | 1                 | €20               | Quantity rejected |
    | 1                | 1                  | 1                 | €20               | Quantity accepted |
    | 1                | 3                  | 3                 | €60               | Quantity accepted |
    | 1                | 5                  | 5                 | €100              | Quantity accepted |
    | 1                | 6                  | 1                 | €20               | Quantity rejected |

    Before each check, the tester restores the initial cart state and attempts the selected quantity using the available controls. Expected subtotals are calculated independently from the unit price and accepted quantity. For rejected values, the tester checks that the accepted quantity and subtotal remain unchanged and that any required feedback is provided. Depending on the interaction specification, rejection may occur during entry, selection, submission, or processing; a particular validation mechanism should not be assumed.

    These checks address the specified whole-number quantity range but do not establish that all input conditions are handled correctly. Where relevant to the available interaction controls and applicable requirements, additional checks may examine empty input, decimal values, non-numeric characters, or other unsupported input formats.

During execution, functional checks must account for the difference between an immediate interface response and the completed operation. Loading indicators, temporarily unavailable controls, and pending messages may represent expected **intermediate application states**. The tester evaluates the completed state, or records a discrepancy when an applicable completion requirement is not satisfied. Where persistence is required, subsequent navigation or a page refresh may also be used to check whether accepted values remain available.

!!! example "Evaluating the functional outcome of product removal"

    In **Build A**, the tester removes the only product in a shopping cart, priced at €20. The requirements specify an empty cart, a subtotal of €0, and a checkout restriction after removal. Once the operation completes, the tester examines the following outcomes.

    | Evaluation area       | Expected observable behavior                              |
    | --------------------- | --------------------------------------------------------- |
    | Product removal       | The selected product is no longer listed in the cart.     |
    | Shopping cart state   | The shopping cart is empty.                               |
    | Subtotal calculation  | The shopping cart subtotal is €0.                         |
    | Checkout restriction  | The customer cannot proceed to checkout.                  |
    | Feedback and messages | Any specified removal or empty-cart feedback is provided. |

    If the product disappears but the subtotal remains €20, the visible removal outcome is satisfied while the displayed subtotal is incorrect. The tester records the discrepancy without attributing it to a particular implementation component.

Functional outcomes alone do not establish that the interface presents information appropriately. A correct subtotal, for example, may be obscured by surrounding content. Visual testing addresses the presentation characteristics that affect how users perceive the resulting interface.

## Visual Testing Through the UI

**Visual testing through the UI** examines the appearance, arrangement, readability, and consistency of interface elements under selected application states and display conditions. Approved designs, design systems, acceptance criteria, and style guides provide criteria for distinguishing discrepancies from acceptable variations rather than relying on personal preferences. The following table illustrates common visual evaluation areas.

| Evaluation area         | Focus of evaluation                                                                | Online shop example                                                 |
| ----------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Layout                  | Arrangement and positioning of interface elements and displayed content.           | Product details and quantity controls are arranged as specified.    |
| Alignment and spacing   | Alignment of related elements and consistency of specified spacing.                | Product prices and subtotals are aligned appropriately.             |
| Typography              | Font family, size, weight, style, and formatting of displayed text.                | Product names and prices follow the approved text styles.           |
| Readability             | Visibility and legibility of displayed information.                                | Product descriptions and validation messages are fully readable.    |
| Visual consistency      | Consistent presentation of equivalent interface elements.                          | Product removal controls follow the established visual design.      |
| Content presentation    | Complete and appropriate presentation of text, images, icons, and other content.   | Long product names are displayed or truncated as specified.         |
| Visual control states   | Appearance of controls in their applicable interaction states.                     | Disabled checkout controls are visually distinguishable.            |
| Responsive presentation | Adaptation of interface presentation to supported viewport sizes and orientations. | Cart content is arranged appropriately on smaller screens.          |
| Dynamic presentation    | Presentation of information and interface elements following application changes.  | Updated quantities and subtotals remain correctly positioned.       |
| Application states      | Presentation of loading, empty, confirmation, and error states.                    | The empty-cart message and associated controls appear as specified. |

The following diagram illustrates how visual comparison can reveal discrepancies in alignment, spacing, readability, and content visibility.

![Examples of visual discrepancies in a user interface](./assets/images/ui_visual_discrepancies.png)

Visual checks should account for variations in displayed content, control states, and available display space. A layout that accommodates a short product name may clip or overlap a longer one, while default, focused, selected, and disabled controls may require different visual representations. When examining **responsive presentation**, testers compare the layout with the requirements for the selected viewport and orientation, since intentional rearrangement across display sizes is not a discrepancy.

!!! example "Evaluating shopping cart presentation under different application states"

    In **Build A**, the approved shopping cart design establishes presentation expectations for the following conditions.

    | Application state          | Visual evaluation focus                                                          |
    | -------------------------- | -------------------------------------------------------------------------------- |
    | Cart containing a product  | Arrangement of product details, quantity controls, prices, and removal controls. |
    | Long product name          | Text wrapping or truncation according to the approved design.                    |
    | Updated product quantity   | Presentation of the updated quantity and corresponding subtotal.                 |
    | Invalid quantity attempt   | Visibility, positioning, and readability of the required validation message.     |
    | Empty shopping cart        | Presentation of empty-cart information and remaining interface elements.         |
    | Smaller supported viewport | Adaptation of the cart layout without unintended clipping or overlap.            |

    When a quantity changes from 1 to 5, the subtotal of a €20 product increases to €100. Verifying the value is a functional check; verifying that the updated value remains fully visible and correctly positioned is a visual check.

These conditions can be translated into individual test cases or recurring visual checks. [Checklist-Based Testing](../../test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md#checklist-based-testing) is useful when the same presentation characteristics need to be examined across multiple states. A checklist should identify specific observable properties and their applicable expectations rather than simply asking whether the interface looks correct.

!!! example "Using a checklist to visually verify an online shop cart"

    Using the approved design and relevant acceptance criteria, the tester evaluates **Build A** under the selected browser and viewport conditions.

    | Description                                                                                                                        | Status  | Notes |
    | ---------------------------------------------------------------------------------------------------------------------------------- | ------- | ----- |
    | Verify that product details, quantity controls, subtotals, and removal controls are arranged according to the approved design.     | Not Run | -     |
    | Verify that related interface elements follow the specified alignment and spacing.                                                 | Not Run | -     |
    | Check that product names and prices are presented according to the specified typography and content presentation requirements.     | Not Run | -     |
    | Verify that longer product names are displayed or truncated as specified without obscuring adjacent content.                       | Not Run | -     |
    | Verify that the updated subtotal remains fully visible and correctly positioned following a quantity modification.                 | Not Run | -     |
    | Check that the validation message is readable, appears in the specified location, and does not overlap surrounding content.        | Not Run | -     |
    | Verify that the visual states of the checkout control correspond to the applicable shopping cart conditions.                       | Not Run | -     |
    | Verify that empty-cart information and remaining interface elements are presented according to the approved design.                | Not Run | -     |
    | Check that the shopping cart layout adapts to the selected supported viewport without unintended clipping or overlapping elements. | Not Run | -     |

    The tester records each outcome in **Status** and relevant observations or evidence references in **Notes**. For an overlapping validation message, the record includes the affected cart state, browser, viewport, and screenshot reference.

In addition to manual visual checks, evaluations of interface presentation may be supported by automated **visual regression testing**, in which captured representations of the interface are compared with previously approved visual baselines. Differences identified through these comparisons require evaluation to determine whether they represent unintended visual changes, approved design modifications, or acceptable variations caused by factors such as dynamic content and rendering conditions. The reliability of such comparisons depends on maintaining appropriate baselines and establishing sufficiently consistent capture conditions.

Although visual testing may reveal observations relevant to accessibility, usability, and compatibility, it does not independently establish that the corresponding quality requirements have been satisfied. For example, observing that text appears readable does not establish compliance with accessibility requirements, while verifying a layout at one viewport size does not establish compatibility across all supported browsers and devices. Evaluations of these characteristics require appropriate test conditions, criteria, and methods associated with their respective testing objectives.

Functional and visual checks can establish the correctness of individual interface states, but users often move between those states to achieve a goal. Testing user flows examines whether the outcomes of earlier interactions remain consistent as the user progresses through related operations.

## Testing User Flows

A **user flow** is a sequence of related interactions through which a user attempts to achieve a goal. Its scope may be limited to one application capability or span several pages and integrated capabilities; it does not necessarily cover an entire end-to-end business process. Designing flow checks involves selecting the goal, starting conditions, interaction sequence, and intermediate and final expectations. Requirements and product risks guide the selection of routes such as those illustrated below.

| Flow variation            | Focus of evaluation                                                               | Online shop example                                                  |
| ------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Happy path                | Progression toward the intended goal when the required conditions are satisfied.  | Adding a product, updating its quantity, and proceeding to checkout. |
| Alternative path          | Supported variations in the sequence of user interactions.                        | Returning from checkout to the shopping cart to modify a quantity.   |
| Validation path           | Application behavior when invalid input or an unsupported action is attempted.    | Attempting to select a quantity outside the permitted range.         |
| Interruption and recovery | Retention or restoration of relevant application state following an interruption. | Refreshing the shopping cart and continuing the intended activity.   |
| Exception path            | Application behavior when an unexpected condition prevents normal progression.    | A selected product becoming unavailable before checkout.             |

These variations are illustrative rather than a fixed classification. The **happy path** concerns supported interactions with valid input under the required conditions, whereas other routes may be intended to prevent progression, provide feedback, or enable recovery. Reaching the final view is insufficient if information established earlier in the flow is not retained as required.

Testers establish **checkpoints** at important points in the sequence to compare observed behavior with expected outcomes, such as after an operation, a state change, or navigation. The following characteristics may be examined at these points.

| Checkpoint characteristic | Focus of evaluation                                                              |
| ------------------------- | -------------------------------------------------------------------------------- |
| Functional outcome        | Whether the preceding interaction has produced the required result.              |
| Application state         | Whether the application reflects the expected state following the interaction.   |
| Information consistency   | Whether relevant information remains consistent with previously accepted values. |
| Interface presentation    | Whether information and interface elements are presented as specified.           |
| Available interactions    | Whether the actions required for subsequent progression are available.           |
| Goal achievement          | Whether the intended outcome of the selected user flow has been achieved.        |

Establishing checkpoints throughout a user flow enables testers to identify where observed behavior first differs from the expected progression rather than evaluating only the final outcome. As illustrated in the following diagram, the tester performs related interactions, evaluates the resulting behavior at selected checkpoints, and determines whether the observed state supports meaningful continuation of the flow.

![Evaluating checkpoints within a user flow](./assets/images/ui_testing_user_flow.png)

Because interactions may be **dependent**, a failed checkpoint can prevent meaningful evaluation of subsequent steps. If product addition fails, proceeding with an empty cart does not test the intended checkout flow. Conversely, a price alignment discrepancy may not prevent a quantity update. The tester records the discrepancy and determines whether the remaining checks still have valid conditions. Establishing a missing state separately can enable individual checks, but cannot demonstrate that the original flow succeeded.

!!! example "Following the happy path from cart to checkout"

    In **Build A**, the tester starts with an empty cart, an available product priced at **€20**, sufficient stock, and an approved account eligible for checkout. The objective is to reach checkout review with the selected product, accepted quantity, and product subtotal retained.

    | Checkpoint | Interaction                        | Expected observable behavior                                         |
    | ---------- | ---------------------------------- | -------------------------------------------------------------------- |
    | 1          | Add the product and open the cart. | The selected product is displayed with quantity 1 and subtotal €20.  |
    | 2          | Modify the product quantity to 3.  | The accepted quantity is 3 and the product subtotal is €60.          |
    | 3          | Proceed to the checkout review.    | The same product, quantity 3, and product subtotal €60 are retained. |

    If checkpoint 2 displays quantity 3 and subtotal €60 but checkpoint 3 displays quantity 1, navigation has succeeded while the flow's information consistency expectation has failed. The tester records the discrepancy at checkpoint 3. The selected flow ends at checkout review, excluding payment and order placement.

The happy path covers only the selected route. Additional flows can examine how changed decisions, invalid input, interruptions, and changing application conditions affect progression.

!!! example "Evaluating variations of the cart-to-checkout user flow"

    The following checks extend the cart-to-checkout example to other supported interaction conditions.

    | Flow variation            | Sequence of interactions or conditions                                    | Evaluation focus                                                                    |
    | ------------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
    | Alternative path          | Proceed to checkout, return to the cart, and modify the quantity.         | Whether the revised quantity and subtotal are retained upon returning to checkout.  |
    | Validation path           | Attempt an invalid quantity, select a valid quantity, and proceed.        | Whether the invalid quantity is rejected and the accepted quantity is retained.     |
    | Interruption and recovery | Update the quantity, refresh the cart, and continue to checkout.          | Whether the required cart state is retained or restored following the refresh.      |
    | Exception path            | Add a product that subsequently becomes unavailable and attempt checkout. | Whether product unavailability is handled according to the applicable requirements. |

    Each variation requires defined expectations and controlled conditions. For example, refresh recovery depends on a persistence requirement, while product unavailability requires a controlled change in stock and an established response.

Established flows may be suitable for repeated automated execution, while exploratory execution can examine unexpected variations. When a checkpoint reveals a discrepancy, the visible result identifies where the expected progression was not satisfied, but may not explain the underlying behavior. For web applications, browser developer tools offer additional observations that can support this investigation.

## Browser Developer Tools in UI Testing

**Browser developer tools** provide access to information about interface rendering, browser activity, and communication with supporting services that is not normally visible to users. Testers can use these capabilities during planned checks or to investigate unexpected results without necessarily modifying the application state. The available panels and their names vary between browsers.

| Developer tool capability  | Information or functionality provided                                      | Application in UI testing                                                 |
| -------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Elements or Inspector      | Document Object Model (DOM) structure and individual interface elements.   | Examining the structure and properties of affected elements.              |
| Styles and computed styles | Applied CSS rules, calculated styles, dimensions, and positioning.         | Investigating alignment, spacing, clipping, and overlapping content.      |
| Console                    | Browser messages, warnings, JavaScript errors, and diagnostic information. | Identifying errors associated with observed application behavior.         |
| Network                    | Requests, responses, status codes, transferred information, and timings.   | Examining network activity associated with user interactions.             |
| Application or Storage     | Cookies, local storage, session storage, and other browser-managed data.   | Examining browser state associated with application behavior.             |
| Device emulation           | Simulated viewport dimensions, device characteristics, and input methods.  | Evaluating responsive presentation under selected display conditions.     |
| Performance                | Browser activity, rendering operations, and execution timings.             | Investigating delays, rendering interruptions, and responsiveness issues. |

For **interface structure and presentation**, the Elements or Inspector panel exposes the Document Object Model (DOM), the document structure used by the browser. Inspecting elements and their applied styles can reveal layout conditions associated with clipping, overlap, or unexpected dimensions.

!!! example "Investigating an overlapping validation message"

    In **Build A**, the required invalid-quantity message overlaps the quantity control. The tester inspects both elements using the Elements or Inspector panel.

    | Inspection area    | Focus of investigation                                            |
    | ------------------ | ----------------------------------------------------------------- |
    | Document structure | Relationship between the validation message and quantity control. |
    | Element dimensions | Width and height of the affected interface elements.              |
    | Applied styling    | CSS rules influencing spacing, positioning, and content overflow. |
    | Computed styles    | Resulting style values applied by the browser.                    |
    | Surrounding layout | Arrangement and available space within the containing elements.   |

    The inspection findings supplement the original visual observation. Temporarily modifying a CSS property may help examine a suspected layout condition, but a change made in the browser does not establish that the application implementation has been corrected.

Unexpected functional behavior may require examining the **Console** and **Network** panels. The Console exposes browser and script messages, including JavaScript errors and warnings; neither the presence nor absence of an error independently establishes the cause or correctness of an operation. The Network panel supports the examination of communication associated with user interactions, as illustrated below.

| Network observation  | Potential relevance to UI testing                                          |
| -------------------- | -------------------------------------------------------------------------- |
| Request initiation   | Whether network activity occurred in association with a user interaction.  |
| Request information  | Whether transmitted information reflects the performed interaction.        |
| Response status      | Whether the response indicates successful or unsuccessful HTTP processing. |
| Response information | Whether returned information corresponds to the expected operation result. |
| Request timing       | Whether network activity is associated with an observed delay.             |
| Repeated requests    | Whether multiple requests are associated with a single user interaction.   |
| Failed requests      | Whether communication failures occurred during the evaluated interaction.  |

Not every user interaction requires communication with a supporting service, since some operations may be performed entirely within the browser or use previously retrieved information. Similarly, a successful HTTP response does not independently establish that the requested application operation satisfied its functional requirements. Network observations must therefore be interpreted in relation to the application architecture, expected behavior, and corresponding UI observations.

!!! example "Investigating an unsuccessful shopping cart quantity update"

    In **Build A**, a €20 product remains at quantity 1 and subtotal €20 after an attempted update to quantity 3 has completed. The tester examines the following possible diagnostic observations.

    | Possible observation                               | Relevance to the investigation                                            |
    | -------------------------------------------------- | ------------------------------------------------------------------------- |
    | No associated network request is observed.         | Further investigation may examine how the interaction is processed.       |
    | The request contains quantity 3.                   | The transmitted quantity corresponds to the attempted modification.       |
    | The response indicates an unsuccessful operation.  | Further investigation may examine the returned failure information.       |
    | The response contains quantity 3 and subtotal €60. | The returned information differs from the values displayed in the cart.   |
    | A JavaScript error occurs during the interaction.  | The error may provide additional information relevant to the discrepancy. |

    These are alternative possible observations, not findings from a single execution. A response containing quantity 3 and subtotal €60, for instance, would reveal an inconsistency with the displayed values, but would not independently establish its cause. The UI result remains failed against the original expectation.

The Application or Storage panel exposes **browser-managed state**, including cookies, local storage, and session storage. This information may support investigations involving authentication, preferences, or state persistence, although the presence of a stored value does not establish how the application uses it. Clearing or modifying storage changes the evaluation conditions and should be deliberate and documented.

**Device emulation** enables preliminary checks under simulated viewport dimensions, orientations, and device characteristics. It does not fully reproduce physical hardware, operating system behavior, browser implementations, or input methods; requirements concerning particular physical devices may therefore require additional checks on those devices.

Diagnostic observations obtained through these tools complement visible UI results rather than establish confirmed causes. To make both forms of evidence useful to other team members, testers need to preserve the original observation, its execution context, and relevant diagnostic findings in the test result record.

## Investigating and Recording UI Test Results

Applying the principles established in [Test Execution](../../test_execution/overview.md) and [Defect Management](../../test_managment/defect_management/defect_management.md), testers evaluate observed UI behavior against the corresponding expectations and record the context required to interpret or reproduce the result. When an unexpected result occurs, a proportionate **initial investigation** may help clarify the circumstances associated with the discrepancy, establish whether the intended evaluation conditions were satisfied, and identify information relevant to further examination or corrective action. Depending on the nature of the discrepancy, this investigation may involve the following activities.

| Investigation activity             | Purpose of investigation                                                                         |
| ---------------------------------- | ------------------------------------------------------------------------------------------------ |
| Reviewing the test basis           | Confirming the expected functional behavior or interface presentation.                           |
| Confirming the environment         | Establishing whether the intended application version and environment were used.                 |
| Examining the starting state       | Determining whether the required application, account, and browser states existed.               |
| Reviewing test data                | Confirming that the selected data satisfies the required test conditions.                        |
| Repeating the interaction          | Examining whether the unexpected behavior occurs under equivalent conditions.                    |
| Examining related states           | Identifying where behavior or presentation first differs from expectations.                      |
| Inspecting diagnostic data         | Obtaining relevant information from browser developer tools.                                     |
| Examining environmental variations | Determining whether the discrepancy is associated with particular display or browser conditions. |

The selection of investigation activities depends on the characteristics of the observed discrepancy. Visual discrepancies may require examination of viewport dimensions and element styling, while discrepancies involving application state or navigation may require examination of preceding interactions and associated network activity. Where the check is repeated, the tester retains the original result and records the subsequent outcome separately, even if the repeated execution succeeds. Changes to the browser, test data, or starting state establish different evaluation conditions and should therefore be distinguished from repetitions performed under equivalent conditions.

An initial investigation may also reveal that incomplete preparation or environmental limitations prevented the intended evaluation, or that the expected behavior was insufficiently defined. In such situations, the tester records the applicable limitations or seeks clarification of the test basis rather than establishing an unsupported test verdict. The resulting record should connect the observed behavior with its test reference, corresponding expectations, and relevant execution context, as illustrated in the following table.

| Recorded information   | Relevance to UI test results                                                            |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Test reference         | Identifies the test case, checklist item, user flow, or checkpoint evaluated.           |
| Test basis reference   | Identifies the requirement, acceptance criterion, or design establishing expectations.  |
| Application version    | Identifies the build or version in which the behavior was observed.                     |
| Test environment       | Identifies the environment and relevant configuration used during evaluation.           |
| Browser                | Identifies the browser type, version, and relevant configuration.                       |
| Operating system       | Identifies the operating system where it influences the observed behavior.              |
| Device and viewport    | Identifies the device, viewport dimensions, orientation, or emulated conditions.        |
| User account state     | Identifies relevant authentication, permission, and account conditions.                 |
| Application state      | Identifies the relevant state of the application before the interaction.                |
| Test data              | Identifies the information used to establish and perform the evaluation.                |
| Performed interactions | Identifies the actions leading to the observed result.                                  |
| Expected result        | Describes the behavior or presentation required by the test basis.                      |
| Actual result          | Describes the behavior or presentation observed during evaluation.                      |
| Supporting evidence    | References screenshots, recordings, diagnostic information, or other relevant evidence. |
| Investigation findings | Describes additional observations obtained during the initial investigation.            |

The required level of detail depends on the conditions relevant to interpreting or reproducing the observed behavior. For example, viewport dimensions may be essential when investigating overlapping interface elements, whereas the previously accepted product quantity and subtotal may be more relevant when investigating inconsistent information displayed during checkout. To supplement the written description of the expected and actual results, testers may collect **supporting evidence** that captures the observed behavior, its associated conditions, or relevant diagnostic information.

| Evidence type               | Application in UI testing                                                                         |
| --------------------------- | ------------------------------------------------------------------------------------------------- |
| Screenshot                  | Captures a particular interface state, displayed value, or visual discrepancy.                    |
| Screen recording            | Captures a sequence of interactions, state changes, or intermittent behavior.                     |
| Interface inspection        | Provides information about affected elements, applied styling, and layout properties.             |
| Console output              | Provides relevant browser messages, warnings, and application errors.                             |
| Network information         | Provides information about requests, responses, and communication associated with an interaction. |
| Browser storage information | Provides relevant observations concerning browser-managed application or session state.           |
| Environment information     | Establishes browser, device, viewport, and other relevant evaluation conditions.                  |

Evidence should be captured before changing the affected application state where practical, with its form selected according to the characteristics of the observation. While a screenshot may adequately demonstrate a static visual discrepancy, a screen recording may provide more useful evidence of transient behavior or discrepancies occurring during a sequence of interactions. Diagnostic evidence obtained through browser developer tools may supplement these observations but should be limited to relevant information, with passwords, authentication tokens, session identifiers, personal information, and payment details excluded or appropriately protected.

!!! example "Investigating and recording a quantity discrepancy at checkout"

    Returning to the cart-to-checkout user flow evaluated in **Build A**, the shopping cart displays quantity 3 and a product subtotal of €60 for the selected product priced at €20. However, after proceeding to the checkout review, the same product is displayed with quantity 1. Since the observed quantity does not correspond to the value accepted during the preceding interaction, the checkout checkpoint is recorded as failed, as illustrated in the following extract from the UI test result record.

    | Recorded information        | Recorded result                                                       |
    | --------------------------- | --------------------------------------------------------------------- |
    | Evaluated user flow         | Adding a product, modifying its quantity, and proceeding to checkout. |
    | Checkpoint                  | Checkout review.                                                      |
    | Application version         | Build A.                                                              |
    | Test environment            | Designated test environment.                                          |
    | Browser                     | Supported desktop browser, with its version recorded.                 |
    | User account state          | Authenticated test account eligible to proceed to checkout.           |
    | Test data                   | Available test product with a unit price of €20.                      |
    | Preceding application state | Shopping cart displays quantity 3 and product subtotal €60.           |
    | Performed interaction       | Proceed from the shopping cart to the checkout review.                |
    | Expected result             | The checkout review displays the same product with quantity 3.        |
    | Actual result               | The checkout review displays the same product with quantity 1.        |
    | Execution status            | Failed.                                                               |
    | Supporting evidence         | Screenshots of the shopping cart and checkout review.                 |

    During the initial investigation, the tester confirms the application version, account state, test data, and preceding shopping cart conditions, while relevant console messages or network activity may provide additional information associated with the transition to checkout. Although screenshots document the inconsistency between the displayed product quantities, they do not establish whether the underlying cause concerns interface presentation, application processing, or stored data. Any subsequent execution is therefore recorded separately, together with additional investigation findings and any limitations affecting the evaluation of dependent interactions.

Where an observed discrepancy warrants further investigation or corrective action, the tester records or updates a defect report and links it to the corresponding test result and supporting evidence. Maintaining this relationship preserves traceability between the evaluated expectation, the recorded discrepancy, and subsequent investigation activities while distinguishing **observed behavior**, **diagnostic observations**, and **confirmed causes**.

The resulting UI test evidence contributes to the evaluation of application behavior and presentation from the perspective of user interactions. Its relationship to evidence obtained through other testing perspectives, their respective contributions and limitations, and the considerations involved in selecting and combining them are examined in the [Test Layers Summary](../summary.md).
