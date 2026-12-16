# Level 2

## Table of Contents: Accessibility Testing

- [Accessibility Testing Tools and Automation](#accessibility-testing-tools-and-automation)
- [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation)
- [Text Alternatives and Non-Text Content](#text-alternatives-and-non-text-content)
- [Color Contrast and Visual Presentation](#color-contrast-and-visual-presentation)
- [Text Resizing, Zoom, and Reflow](#text-resizing-zoom-and-reflow)
- [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components)
- [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management)
- [Pointer and Touch Accessibility](#pointer-and-touch-accessibility)
- [Accessible Forms and Error Handling](#accessible-forms-and-error-handling)
- [Dynamic Content and Status Messages](#dynamic-content-and-status-messages)
- [Motion, Animation, and Time Limits](#motion-animation-and-time-limits)
- [Audio and Video Accessibility](#audio-and-video-accessibility)
- [Screen Reader Accessibility](#screen-reader-accessibility)
- [Accessibility Testing with Other Assistive Technologies](#accessibility-testing-with-other-assistive-technologies)
- [Accessibility Testing of Complete User Processes](#accessibility-testing-of-complete-user-processes)
- [Accessibility Failure Investigation and Evaluation](#accessibility-failure-investigation-and-evaluation)

**Accessibility Testing Level 2** focuses on the practical application of accessibility testing techniques and tools to evaluate web applications against established accessibility requirements. We examine how to design and prepare accessibility tests, evaluate content presentation and semantic structure, verify interaction mechanisms, and assess accessibility through assistive technologies. We also explore how to combine individual testing techniques within complete user processes, investigate and document accessibility failures, and evaluate testing results against applicable requirements and conformance criteria. To establish a foundation for these activities, we begin with accessibility testing tools and their automation capabilities.

## Accessibility Testing Tools and Automation

**Accessibility testing tools** support the identification of accessibility barriers, inspection of implementation properties, evaluation of interaction behavior, and collection of testing evidence. Their selection depends on the applicable accessibility requirements, evaluation objectives, application technologies, and supported interaction conditions. Tool categories are not mutually exclusive because individual tools may provide several evaluation capabilities, as demonstrated by browser developer tools that incorporate accessibility inspection, contrast analysis, and automated auditing.

| Tool category                     | Evaluation purpose                                                                               | Example tools                      |
| --------------------------------- | ------------------------------------------------------------------------------------------------ | ---------------------------------- |
| Automated accessibility analyzers | Identification of detectable accessibility violations and potential concerns within web content. | WAVE, axe DevTools, Lighthouse     |
| Browser developer tools           | Inspection of HTML, CSS, accessibility information, and computed element properties.             | Chrome, Firefox, and Edge DevTools |
| Color contrast analyzers          | Measurement of contrast ratios between foreground and background colors.                         | WebAIM Contrast Checker, CCA       |
| Assistive technologies            | Evaluation of actual interaction through alternative input and output mechanisms.                | NVDA, VoiceOver, TalkBack          |

**Automated accessibility analyzers** differ in their rule coverage, evaluation mechanisms, and presentation of findings. WAVE, developed by WebAIM, is available as an [online evaluation tool](https://wave.webaim.org/) and a [browser extension](https://wave.webaim.org/extension/), presenting detected errors, contrast errors, alerts, structural elements, and accessibility properties directly alongside the evaluated page. While WAVE emphasizes the visual presentation of findings within their context, [axe DevTools](https://www.deque.com/axe/devtools/) supports automated accessibility analysis through browser extensions and other testing integrations. Its underlying [axe-core](https://github.com/dequelabs/axe-core) testing engine evaluates implemented accessibility rules and identifies violations, affected elements, and findings requiring further review. Accessibility analysis is also available through [Lighthouse](https://developer.chrome.com/docs/lighthouse/), which incorporates automated accessibility audits into a broader evaluation of web application properties. However, its accessibility score reflects the results of the included automated audits rather than the percentage of applicable WCAG success criteria satisfied by the application.

!!! example "Interpreting Automated Accessibility Findings"

    An automated accessibility analyzer identifies an input field without a detectable accessible name on an account registration page. The tester examines the field's implementation and computed accessibility information to determine whether the reported violation is valid. Other fields may have detectable accessible names and therefore pass the automated check, even though their names do not adequately communicate their intended purpose. Manual evaluation is required to identify such barriers.

**Browser developer tools** support the investigation of accessibility properties by providing access to the underlying implementation and computed accessibility information. In Chrome, Firefox, and Edge, developer tools can generally be opened using `F12`, `Ctrl + Shift + I` on Windows and Linux, or the **Inspect** option available through an element's context menu. Although inspection capabilities vary between browsers, examining the accessibility tree alongside HTML and CSS helps determine whether the information exposed to assistive technologies corresponds to the intended purpose, structure, and behavior of interface elements.

| Inspection capability             | Accessibility evaluation purpose                                                             |
| --------------------------------- | -------------------------------------------------------------------------------------------- |
| HTML inspection                   | Examination of semantic elements, attributes, document structure, and element relationships. |
| CSS inspection                    | Examination of presentation properties, visibility, positioning, and interaction indicators. |
| Accessibility tree inspection     | Examination of the structure and information exposed through accessibility mechanisms.       |
| Computed accessibility properties | Verification of accessible names, roles, states, values, and descriptions.                   |
| Device and viewport emulation     | Evaluation of content adaptation under selected display and viewport conditions.             |

**Color contrast analyzers**, such as the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) and the [Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/), complement browser developer tools by supporting focused evaluation of contrast ratios between foreground and background colors. When interpreting these measurements, testers must ensure that the selected colors accurately represent the evaluated content and that the appropriate accessibility thresholds are applied. However, contrast measurements alone cannot establish whether information is communicated exclusively through color.

**Assistive technologies** complement implementation inspection and measurement by enabling practical evaluation of application interaction through alternative input and output mechanisms. Their selection depends on the intended interaction scenarios, supported operating systems and devices, and availability within the testing environment, including applicable licensing conditions. Their practical application is examined in later sections in relation to specific accessibility requirements and interaction mechanisms.

| Assistive technology                                              | Supported environment | Primary evaluation purpose                                 |
| ----------------------------------------------------------------- | --------------------- | ---------------------------------------------------------- |
| [NVDA](https://www.nvaccess.org/)                                 | Windows               | Interaction through screen reader navigation and output.   |
| [JAWS](https://www.freedomscientific.com/products/software/jaws/) | Windows               | Interaction through screen reader navigation and output.   |
| VoiceOver                                                         | macOS and iOS         | Interaction through integrated screen reader capabilities. |
| TalkBack                                                          | Android               | Interaction through mobile screen reader capabilities.     |
| Windows Magnifier                                                 | Windows               | Interaction with magnified content and interface elements. |
| Voice Access                                                      | Windows               | Navigation and operation through speech input.             |
| Voice Control                                                     | macOS and iOS         | Navigation and operation through speech input.             |

**Accessibility test automation** incorporates accessibility evaluations into repeatable testing workflows using general-purpose browser automation tools and specialized accessibility testing engines. Tools such as [Playwright](https://playwright.dev/), [Selenium](https://www.selenium.dev/), and [Cypress](https://www.cypress.io/) can execute interaction sequences, prepare application states, and verify explicitly defined accessibility properties and behavior. When integrated with an accessibility testing engine such as axe-core, they can also initiate automated rule-based analysis of rendered content. These complementary capabilities support three distinct automation mechanisms.

| Automation mechanism               | Evaluation purpose                                                                       |
| ---------------------------------- | ---------------------------------------------------------------------------------------- |
| Automated accessibility analysis   | Evaluation of rendered content against implemented accessibility rules.                  |
| Automated interaction sequences    | Preparation of application states and execution of interactions required for evaluation. |
| Automated accessibility assertions | Verification of explicitly defined accessibility properties and expected behavior.       |

These mechanisms can be applied to individual components, pages, application states, and selected stages of complete user processes. Particular attention should be given to content that is not available immediately after a page loads, such as dialogs, validation messages, expanded navigation elements, and dynamically loaded content. By incorporating these evaluations into repeatable test suites, teams can perform accessibility regression testing across selected browser configurations and integrate accessibility checks into continuous integration workflows.

!!! example "Automated Accessibility Evaluation of Application States"

    An online shopping application displays a delivery address form within a dialog that becomes available after a customer selects a delivery option. Because an automated accessibility check performed immediately after the checkout page loads may not evaluate the dialog if its content has not yet been rendered, a browser automation tool such as Playwright can perform the interaction required to open it and verify whether keyboard focus moves to the expected element. An integrated accessibility testing engine such as axe-core can then evaluate the rendered dialog against its implemented accessibility rules, with additional checks performed after invalid information is submitted to examine the resulting validation messages and updated interface properties.

Although automation increases the repeatability and efficiency of accessibility testing, its coverage is limited to properties and behavior that can be evaluated through implemented rules and assertions. Testers must determine whether reported violations correspond to applicable accessibility requirements, while alerts and findings requiring manual review should be treated as potential concerns rather than confirmed accessibility failures. Complementary manual evaluation is necessary when determining accessibility depends on contextual meaning, interaction quality, or the interpretation of user needs.

| Automated evaluation capabilities             | Complementary manual evaluation                                          |
| --------------------------------------------- | ------------------------------------------------------------------------ |
| Detection of missing accessible names         | Determining whether accessible names communicate the intended purpose.   |
| Detection of missing text alternatives        | Determining whether alternatives convey the intended information.        |
| Detection of measurable contrast violations   | Evaluating whether visual presentation communicates information clearly. |
| Detection of certain semantic errors          | Determining whether document structure is meaningful and logical.        |
| Verification of specified keyboard behavior   | Evaluating whether keyboard interaction is understandable and usable.    |
| Verification of selected accessibility states | Evaluating whether state changes are communicated appropriately.         |

Selecting an appropriate combination of automated and manual evaluation methods requires systematic test design and preparation, through which accessibility requirements are translated into test conditions, interaction scenarios, configurations, and expected results.

## Accessibility Test Design and Preparation

**Accessibility test design** involves translating applicable accessibility requirements into test conditions, accessibility checks, and interaction scenarios that provide a basis for evaluating software. Building on the principles discussed in [Test Design Fundamentals](../../../../software_testing/test_case_design/test_design_fundamentals/test_design_fundamentals.md), testers examine accessibility standards, product requirements, interface designs, implementation information, intended user processes, and associated product risks to establish what must be evaluated and how the evaluation should be performed. When evaluating web applications against WCAG, applicable success criteria provide a basis for identifying accessibility properties and interaction behavior requiring evaluation. The [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/) documentation supports the interpretation of these criteria, while [Techniques for WCAG](https://www.w3.org/WAI/WCAG22/Techniques/) provides examples of implementation techniques, associated evaluation procedures, and documented failures. Together, these resources support the derivation of accessibility checks without restricting evaluation to particular implementation techniques.

!!! example "Deriving Accessibility Checks from WCAG Success Criteria"

    An online shopping application is required to satisfy WCAG 2.2 Level AA. During test analysis, applicable success criteria are examined to identify accessibility properties requiring evaluation within the checkout process.

    | Success criterion          | Accessibility property | Evaluation target                   |
    | -------------------------- | ---------------------- | ----------------------------------- |
    | 1.1.1 Non-text Content     | Text alternatives      | Informative images and icons        |
    | 1.4.3 Contrast (Minimum)   | Text contrast          | Form labels and instructions        |
    | 2.1.1 Keyboard             | Keyboard operation     | Interactive checkout controls       |
    | 2.4.7 Focus Visible        | Focus visibility       | Keyboard-focusable elements         |
    | 3.3.1 Error Identification | Error identification   | Checkout form validation messages   |
    | 4.1.2 Name, Role, Value    | Accessible properties  | Form controls and custom components |

    These relationships provide a basis for establishing test conditions and accessibility checks, with each success criterion potentially requiring several checks depending on the characteristics and behavior of the evaluated content or functionality.

Applicable accessibility requirements guide the selection of **evaluation targets**, while product risks help determine their prioritization. As discussed in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md), testing effort should reflect the potential consequences of accessibility barriers, the importance of affected functionality, component complexity, frequency of use, and previously identified failures. Shared components and page templates can support efficient evaluation of recurring implementation properties, although individual occurrences may require additional checks when their content, purpose, presentation, or interaction behavior differs. Representative selection therefore improves evaluation efficiency without reducing the scope of applicable accessibility requirements.

| Evaluation target    | Selection considerations                                                      |
| -------------------- | ----------------------------------------------------------------------------- |
| Content              | Representative text, images, icons, multimedia, and downloadable documents.   |
| Interface components | Frequently used controls, reusable components, and complex widgets.           |
| Pages and views      | Representative page templates, layouts, and functional areas.                 |
| Application states   | Initial, expanded, selected, loading, validation, and error states.           |
| User processes       | Essential tasks, alternative interaction paths, and error recovery scenarios. |

Among the established [Experience-Based Testing Techniques](../../../../software_testing/test_case_design/experience_based_testing_techniques/experience_based_testing_techniques.md), checklist-based testing, exploratory testing, and error guessing are particularly relevant to accessibility evaluation because they support systematic verification of accessibility properties, investigation of actual interaction behavior, and identification of anticipated failure conditions.

**Checklist-based testing** is particularly useful when accessibility requirements can be translated directly into individual checks that can be applied across relevant evaluation targets. Accessibility checklists may be derived from applicable success criteria, documented evaluation procedures, product requirements, known failure patterns, and previous testing experience. Each check should identify a specific accessibility property or behavior that can be evaluated against observable criteria rather than express a general expectation that the interface must be accessible. Identified test conditions can be maintained in the **Test Conditions** worksheet of the **Test Analysis, Design and Implementation** workbook, while the corresponding checks can be documented in the **Test Checklist** worksheet and associated with appropriate evaluation methods and interaction conditions.

!!! example "Preparing an Accessibility Checklist"

    Continuing with the checkout process, the identified accessibility requirements can be translated into individual checks and associated with the methods and conditions required for their evaluation.

    | Check ID | Success criterion | Accessibility check                                                                             | Evaluation method         | Evaluation condition                 |
    | -------- | ----------------- | ----------------------------------------------------------------------------------------------- | ------------------------- | ------------------------------------ |
    | CHK-01   | 1.3.1             | Verify that relationships between form labels and controls are programmatically determinable.   | Implementation inspection | Supported desktop browser            |
    | CHK-02   | 1.4.3             | Verify that form text satisfies applicable contrast thresholds.                                 | Contrast measurement      | Default visual presentation          |
    | CHK-03   | 2.1.1             | Verify that checkout functionality can be operated using a keyboard.                            | Manual interaction        | Keyboard-only interaction            |
    | CHK-04   | 2.4.3             | Verify that focus order preserves meaning and operability.                                      | Manual interaction        | Keyboard-only interaction            |
    | CHK-05   | 2.4.7             | Verify that keyboard focus is visible.                                                          | Manual interaction        | Keyboard-only interaction            |
    | CHK-06   | 3.3.1             | Verify that detected input errors are identified and described in text.                         | Manual interaction        | Checkout form with validation errors |
    | CHK-07   | 3.3.2             | Verify that necessary labels or instructions are provided.                                      | Manual inspection         | Checkout form before data entry      |
    | CHK-08   | 4.1.2             | Verify that applicable control names, roles, states, and values are programmatically available. | Implementation inspection | Browser accessibility inspection     |

    The checklist can be reused when evaluating other forms, provided that each check is interpreted according to the purpose, implementation, and applicable requirements of the evaluated content. The assigned evaluation methods and conditions represent an initial selection that may be supplemented with additional checks or interaction scenarios. For instance, screen reader testing can examine whether form labels, control properties, and validation information are communicated appropriately during actual interaction.

While checklist-based testing provides a systematic evaluation structure, predefined checks may not reveal every barrier encountered during actual interaction. **Exploratory testing** addresses this limitation by supporting the investigation of complex interaction sequences, dynamic content, keyboard navigation, and assistive technology behavior, allowing observations made during testing to influence the direction of further investigation. Exploratory test charters establish the evaluation target, interaction conditions, and objectives without prescribing every individual action.

!!! example "Preparing an Accessibility Exploratory Test Charter"

    An exploratory testing session is planned to investigate accessibility barriers within the checkout process, with its objectives, interaction conditions, and required resources documented in the **Exploratory Test Charters** worksheet.

    | Charter property     | Description                                                     |
    | -------------------- | --------------------------------------------------------------- |
    | Evaluation target    | Checkout process                                                |
    | Objective            | Identify barriers affecting independent completion of checkout. |
    | Interaction scenario | Keyboard and screen reader interaction                          |
    | Areas of interest    | Navigation, form completion, validation, dialogs, and payment.  |
    | Resources            | Supported browser, NVDA, test account, and checkout test data.  |

    During the session, the tester may investigate unexpected focus changes, inaccessible payment controls, unclear validation messages, or difficulties returning to previously completed checkout steps, using these observations to guide further investigation and derive additional accessibility checks.

**Error guessing** complements checklist-based and exploratory testing by focusing on particular accessibility failures anticipated through knowledge of common implementation problems, previously reported defects, and experience with similar components. These anticipated failure conditions provide a basis for targeted tests that examine whether known or suspected accessibility problems occur within the evaluated implementation.

!!! example "Applying Error Guessing to Accessibility Testing"

    Previous testing of custom dialogs revealed that keyboard focus sometimes remained behind the dialog after it was opened. When a new delivery address dialog is introduced, the tester anticipates that a similar failure may occur and prepares targeted checks of focus placement, keyboard navigation within the dialog, and focus restoration after it is closed. The anticipated failure conditions and corresponding tests can be documented in the **Error Guessing** worksheet.

Although accessibility checks can frequently be derived directly from applicable requirements, established [Black-Box Testing Techniques](../../../../software_testing/test_case_design/black_box_testing_techniques/black_box_testing_techniques.md) may support more detailed test design when accessibility behavior depends on particular inputs, boundaries, conditions, application states, or interaction sequences. These techniques should be applied when they provide meaningful additional coverage rather than introduced solely to classify individual accessibility checks. For example, measuring a contrast ratio against a specified threshold, inspecting an accessible name, or verifying the presence of a visible focus indicator does not inherently require a traditional black-box test design technique.

| Test design technique    | Example application in accessibility testing                                       |
| ------------------------ | ---------------------------------------------------------------------------------- |
| Equivalence Partitioning | Selecting representative invalid input classes that trigger different error types. |
| Boundary Value Analysis  | Evaluating behavior around an ordered boundary affecting accessible interaction.   |
| Decision Table Testing   | Evaluating behavior dependent on combinations of accessibility settings.           |
| State Transition Testing | Evaluating focus and accessible state changes during dialog interaction.           |
| Use Case Testing         | Evaluating complete purchasing processes and alternative interaction paths.        |

Once accessibility checks and other testing activities have been established, appropriate **evaluation methods** must be selected according to the evidence required to determine whether the applicable requirements are satisfied. Individual requirements may require a combination of methods because implementation properties, measurable characteristics, and actual interaction behavior cannot always be evaluated through the same approach.

| Evaluation method             | Example application                                               |
| ----------------------------- | ----------------------------------------------------------------- |
| Automated accessibility check | Detecting missing accessible names and certain semantic errors.   |
| Implementation inspection     | Examining HTML semantics and computed accessibility properties.   |
| Measurement                   | Determining contrast ratios and effective viewport dimensions.    |
| Manual inspection             | Examining visible instructions and other presentation properties. |
| Manual interaction            | Evaluating keyboard navigation and operation of controls.         |
| Assistive technology testing  | Evaluating screen reader navigation and communication of changes. |
| User evaluation               | Investigating barriers encountered by people with disabilities.   |

While evaluation methods determine how evidence is obtained, **accessibility interaction scenarios** establish the input mechanisms, assistive technologies, presentation settings, and other conditions under which users access and operate functionality. The technological conditions required to establish these scenarios can be documented using the **Configuration Factors** and **Test Configurations** worksheets proposed in compatibility testing. Configuration selection should reflect the required interaction scenarios and evaluation methods rather than attempt to cover every possible combination of technological factors.

| Interaction scenario         | Required evaluation conditions                                      |
| ---------------------------- | ------------------------------------------------------------------- |
| Keyboard interaction         | Operation through a keyboard interface without pointer input.       |
| Screen reader interaction    | Supported screen reader, browser, and operating system combination. |
| Touch interaction            | Touch-enabled device or appropriate testing environment.            |
| Enlarged content interaction | Specified text enlargement, browser zoom, or viewport dimensions.   |
| Adjusted visual presentation | Applicable contrast, color, or display settings.                    |
| Reduced motion interaction   | Enabled reduced motion preference.                                  |
| Speech input interaction     | Supported speech input technology and appropriate configuration.    |

During test implementation, **accessibility test preparation** establishes the resources and conditions necessary to perform the designed evaluations and obtain meaningful, reproducible evidence. The readiness of these resources and conditions can be tracked through the **Test Preparation** worksheet.

| Preparation area       | Preparation considerations                                               |
| ---------------------- | ------------------------------------------------------------------------ |
| Evaluation environment | Required browsers, operating systems, devices, and application access.   |
| Testing tools          | Availability and configuration of analyzers and inspection tools.        |
| Assistive technologies | Availability and configuration of required assistive technologies.       |
| Interaction settings   | Required input mechanisms, zoom levels, and accessibility preferences.   |
| Test data              | Representative content, valid input, invalid input, and media.           |
| Application states     | Required accounts, permissions, dialogs, errors, and dynamic content.    |
| Evaluation criteria    | Applicable success criteria, accessibility checks, and expected results. |
| Evidence collection    | Mechanisms for recording observations, measurements, and tool findings.  |

Associations between applicable accessibility requirements and corresponding testing activities can be maintained through the **Requirements Traceability Matrix**, while the **Test Coverage Matrix** supports the assessment of planned and achieved coverage across success criteria, evaluation targets, and interaction scenarios. Execution results and identified failures can be documented through the **Test Execution Report** and **Defect Register** workbooks, with their interpretation examined in [Accessibility Failure Investigation and Evaluation](#accessibility-failure-investigation-and-evaluation). Having established the necessary evaluation conditions, we can proceed with the practical evaluation of individual accessibility properties, beginning with text alternatives and non-text content.

## Text Alternatives and Non-Text Content

**Text alternatives** provide textual representations of the information or functionality conveyed through non-text content, enabling it to be presented through alternative output mechanisms, including synthesized speech and braille. WCAG 2.2 Success Criterion [1.1.1 Non-text Content (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/non-text-content.html) establishes requirements for text alternatives according to the purpose and characteristics of non-text content. For HTML images, the `alt` attribute provides a common implementation mechanism, although determining an appropriate text alternative requires understanding the purpose of the image within its surrounding context.

![Image categories and their corresponding text alternative approaches](./assets/images/image_types_text_alternatives.png)

These categories represent common purposes and uses of images rather than an exhaustive classification of non-text content. Since the same image may serve different purposes in different contexts, the [W3C Images Tutorial](https://www.w3.org/WAI/tutorials/images/) and its associated [Alt Decision Tree](https://www.w3.org/WAI/tutorials/images/decision-tree/) provide guidance for determining appropriate text alternatives and evaluating their suitability.

**Informative images** require text alternatives that communicate relevant information without unnecessarily repeating information already available through surrounding content, whereas **decorative images** do not contribute meaningful information or functionality and should generally be ignored by assistive technologies. For decorative HTML images, an empty `alt` attribute indicates that no textual representation is required, while omitting the attribute may result in unintended accessibility behavior, such as a screen reader announcing the image filename.

!!! example "Evaluating Informative and Decorative Images"

    An online shopping application presents a delivery area map and a decorative divider within its delivery information page. The map provides information about delivery availability, while the divider serves only a visual presentation purpose.

    ```html
    <img src="delivery-map.png"
         alt="Delivery available in the city center">

    <img src="decorative-divider.svg" alt="">
    ```

    The tester examines whether the map's text alternative communicates the information customers need to determine delivery availability and whether the divider is genuinely decorative. If the map contains additional information about delivery boundaries or supported locations, a more detailed accessible explanation may be necessary. Browser developer tools can be used to inspect the image attributes and computed accessibility information, while screen reader testing can verify whether the map's alternative is communicated and the decorative divider is appropriately ignored.

**Functional images and icon-only controls** require accessible names that communicate their intended actions or destinations rather than merely describe their visual appearance. Depending on the implementation, an accessible name may be derived from an image's text alternative, visible text, an `aria-label` attribute, or an `aria-labelledby` reference. When an icon does not convey additional information beyond the accessible name of its containing control, it can generally be excluded from the accessibility tree to prevent redundant announcements.

!!! example "Evaluating an Icon-Only Button"

    A delivery address dialog contains a close button represented visually by an icon. The button receives an accessible name through the `aria-label` attribute, while the decorative SVG icon is excluded from the accessibility tree using `aria-hidden="true"`.

    ```html
    <button type="button" aria-label="Close dialog">
      <svg aria-hidden="true"
           viewBox="0 0 24 24"
           width="24"
           height="24">
        <path d="M5 5L19 19M19 5L5 19"
              stroke="currentColor"
              stroke-width="2"
              fill="none" />
      </svg>
    </button>
    ```

    Using browser developer tools, the tester verifies that the computed accessible name is `Close dialog`, the element exposes the appropriate button role, and the icon does not introduce redundant accessibility information. Screen reader testing complements this inspection by verifying how the control is identified during actual interaction. The evaluation therefore addresses both text alternative requirements and the programmatically available name and role required by WCAG Success Criterion [4.1.2 Name, Role, Value (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html).

**Complex images**, such as charts, diagrams, maps, and infographics, may require more detailed accessible representations when a brief text alternative cannot communicate their essential information. Depending on the purpose of the image, an accessible description, structured explanation, or data table may be provided alongside a concise text alternative.

!!! example "Evaluating a Complex Image"

    An online shopping application presents a chart showing monthly order volumes. Although a text alternative containing only `Monthly order volume chart` identifies the subject of the image, it does not communicate the underlying values, trends, or relationships. If an accompanying accessible data table provides the monthly order volumes, the tester examines whether the chart is appropriately identified and whether the corresponding data and other essential information conveyed visually are available through the alternative representation.

Other image categories require evaluation according to their particular characteristics. **Images of text** should provide equivalent textual information, although the use of images instead of actual text may also be subject to WCAG Success Criterion [1.4.5 Images of Text (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html). **Groups of images** should communicate their collective meaning without unnecessary repetition, while **image maps** require alternatives that identify the overall purpose of the image and the purpose of its individual interactive regions.

The evaluation of text alternatives combines automated accessibility checks, implementation inspection, contextual assessment, and assistive technology testing according to the characteristics of the evaluated content. Although automated tools such as WAVE and axe DevTools can detect certain missing text alternatives and accessible names, their informational or functional suitability must be assessed within the surrounding context. Browser developer tools expose computed accessibility information, while assistive technology testing enables the verification of how that information is communicated during actual interaction. These evaluation methods can be applied to accessibility checks maintained in the **Test Checklist** worksheet. When non-text content changes dynamically, verify that its alternative continues to represent the current information or function.

The applicability of accessibility requirements depends on the purpose and characteristics of the evaluated content, with specific WCAG requirements or exceptions applying to sensory experiences, tests, CAPTCHA mechanisms, and time-based media. Requirements concerning captions, transcripts, audio descriptions, and accessible media controls are examined separately in [Audio and Video Accessibility](#audio-and-video-accessibility). While text alternatives provide access to information and functionality conveyed through non-text content, the accessibility of visually presented information also depends on its perceptibility and distinguishability, which are examined through the evaluation of color contrast and visual presentation.

## Color Contrast and Visual Presentation

**Color contrast and visual presentation** influence whether users can perceive textual information, distinguish interface components, recognize their states, and understand visually communicated information. Accessibility evaluation examines both the contrast between relevant colors and whether information remains distinguishable without relying exclusively on color perception. WCAG 2.2 Success Criterion [1.4.3 Contrast (Minimum) (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) establishes minimum contrast ratios for text and images of text according to their size and weight.

| Text category | Minimum contrast ratio | Applicable text characteristics           |
| ------------- | ---------------------- | ----------------------------------------- |
| Normal text   | 4.5:1                  | Text that does not qualify as large text. |
| Large text    | 3:1                    | Text at least 18 pt or 14 pt when bold.   |

For web content, 18 points correspond to 24 CSS pixels, while 14 points correspond to approximately 18.7 CSS pixels. The classification of large text should account for the actual font size and weight rather than its apparent visual size. Exceptions apply to incidental text, including text within inactive interface components, purely decorative text, and text that forms part of logos or brand names.

A **contrast ratio** expresses the relationship between the relative luminances of two colors and ranges from **1:1**, when both colors have identical relative luminance, to **21:1**, when comparing black and white. The ratio is calculated using the following formula.

$$
C = \frac{L_1 + 0.05}{L_2 + 0.05}
$$

In this expression, $C$ represents the contrast ratio, while $L_1$ and $L_2$ represent the relative luminances of the lighter and darker colors respectively. Relative luminance is determined from the color components rather than their perceived brightness alone. In practical accessibility testing, tools such as the [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/) and [Colour Contrast Analyser (CCA)](https://www.tpgi.com/color-contrast-checker/) calculate contrast ratios without requiring manual calculation.

!!! example "Evaluating Text Contrast Within a Checkout Form"

    An online shopping application displays form instructions using normal-sized text with a foreground color of `#999999` against a white background of `#FFFFFF`. The tester identifies the relevant colors using browser developer tools and enters their values into a contrast measurement tool to evaluate the original and proposed foreground colors.

    | Foreground color | Background color | Measured ratio | Required ratio | Evaluation result |
    | ---------------- | ---------------- | -------------- | -------------- | ----------------- |
    | `#999999`        | `#FFFFFF`        | 2.85:1         | 4.5:1          | Fail              |
    | `#767676`        | `#FFFFFF`        | 4.54:1         | 4.5:1          | Pass              |

    Changing the foreground color to `#767676` increases the contrast sufficiently to satisfy the applicable threshold under the evaluated presentation conditions. When interpreting measurement results, a contrast ratio below the required threshold must not be rounded upward to establish a passing result.

Text contrast should be evaluated across relevant application states and presentation conditions because validation messages, placeholders, tooltips, navigation menus, dialogs, and interactive components may use different foreground and background colors. Particular attention should be given to text displayed over gradients, background images, transparent elements, or dynamically changing backgrounds, where contrast may vary across the displayed content.

While text contrast addresses the readability of textual information, **non-text contrast** concerns the visual information necessary to identify interface components, their states, and graphical objects. WCAG 2.2 Success Criterion [1.4.11 Non-text Contrast (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) requires a contrast ratio of at least **3:1** between relevant visual information and adjacent colors. This requirement applies to visual information necessary to identify or understand the evaluated content rather than every graphical detail, with exceptions for inactive interface components, components whose appearance is determined by the user agent and has not been modified by the author, and graphical presentations whose particular appearance is essential to the information being conveyed.

| Evaluation target    | Visual information requiring evaluation                              |
| -------------------- | -------------------------------------------------------------------- |
| Interface components | Boundaries, shapes, or indicators necessary to identify controls.    |
| Component states     | Visual indicators necessary to recognize selected or checked states. |
| Focus indicators     | Visual information identifying the currently focused component.      |
| Functional icons     | Graphical information necessary to identify actions or destinations. |
| Graphical objects    | Visual details necessary to understand charts, diagrams, or maps.    |

!!! example "Evaluating Non-Text Contrast Within a Checkout Form"

    A checkout form contains input fields whose boundaries are communicated through a light gray border against a white background. Because no other visual information sufficiently identifies the input areas, the tester evaluates the contrast between the border and its adjacent background.

    | Component property | Evaluated color | Adjacent color | Measured ratio | Required ratio | Evaluation result |
    | ------------------ | --------------- | -------------- | -------------- | -------------- | ----------------- |
    | Input field border | `#CCCCCC`       | `#FFFFFF`      | 1.61:1         | 3:1            | Fail              |
    | Input field border | `#949494`       | `#FFFFFF`      | 3.03:1         | 3:1            | Pass              |

    Replacing the original border with the darker color satisfies the applicable contrast threshold. However, the evaluation should also include relevant component states, such as keyboard focus, selection, and validation, because changes in their visual presentation may introduce additional contrast failures.

Sufficient contrast does not necessarily establish that visually communicated information is accessible. WCAG 2.2 Success Criterion [1.4.1 Use of Color (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html) requires that color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element. Alternative visual indicators should therefore communicate essential information without requiring users to distinguish particular colors. When identifying a specific color is not necessary to understand the information, differences in relative luminance that produce a contrast ratio of at least 3:1 between the distinguishing colors may also provide a sufficient visual distinction.

| Evaluation target | Color-dependent presentation              | Alternative visual information        |
| ----------------- | ----------------------------------------- | ------------------------------------- |
| Form validation   | Invalid fields indicated by red borders.  | Error messages or meaningful symbols. |
| Status indicators | Status communicated through colored dots. | Textual status labels.                |
| Required fields   | Required fields identified by color.      | Text or symbols with an explanation.  |
| Charts and graphs | Data series distinguished by color.       | Labels, patterns, or distinct shapes. |
| Navigation        | Current page indicated only by color.     | Underlining or another visual cue.    |

!!! example "Evaluating Color-Dependent Validation Information"

    An online shopping application identifies invalid checkout fields by changing their borders from gray to red without providing error messages or additional visual indicators. Although the red border may satisfy the applicable non-text contrast requirement against its adjacent background, the validation presentation may still fail the Use of Color requirement if the invalid state cannot be distinguished from the valid state without relying on color. The tester must therefore evaluate whether customers can identify invalid fields independently of color perception. Providing a textual error message alongside the border change communicates the error through an additional visual mechanism, while the accuracy and accessibility of the message can be evaluated against the requirements examined in [Accessible Forms and Error Handling](#accessible-forms-and-error-handling).

Automated tools such as WAVE and axe DevTools can detect certain text contrast failures, but complex backgrounds, non-text contrast, color-dependent information, and interactive states require complementary measurements and manual evaluation. Browser developer tools may also provide color vision deficiency simulation capabilities that support exploratory testing by helping identify potentially problematic color-dependent presentations, although these simulations neither reproduce the individual visual experiences of people with color vision deficiencies nor independently establish accessibility conformance. Evaluation may additionally involve browser and operating system accessibility settings, including forced colors and adjusted contrast preferences, to determine whether essential information, component boundaries, focus indicators, and status information remain distinguishable under relevant presentation conditions. These evaluation activities can be organized using accessibility checks maintained in the **Test Checklist** worksheet. Include relevant background variations and interactive states when measuring contrast.

When documenting evaluation results, testers should record the affected content or component, relevant colors, measured contrast ratio, required threshold, and application state where appropriate. Failures associated with the use of color should additionally identify the information that cannot be distinguished without color perception. Although sufficient contrast and appropriate visual indicators support the perception of information, accessibility also depends on whether users can adjust its presentation without losing information or functionality, leading to the evaluation of text resizing, zoom, and reflow.

## Text Resizing, Zoom, and Reflow

**Text resizing, browser zoom, reflow, and text spacing** support the adaptation of visually presented content according to individual accessibility needs and interaction conditions. Although these mechanisms affect content presentation differently, accessibility evaluation examines whether the application accommodates each adjustment without loss of information or functionality. Particular attention should be given to components with fixed dimensions, restricted overflow, or positioning properties that may prevent content from adapting to changed presentation conditions, as successful adaptation through one mechanism does not necessarily establish accessibility under another.

| Adaptation mechanism | Description                                                             |
| -------------------- | ----------------------------------------------------------------------- |
| Text resizing        | Increases text size without necessarily enlarging surrounding elements. |
| Browser zoom         | Changes the scale of page content and interface elements.               |
| Reflow               | Rearranges content according to the available viewport dimensions.      |
| Text spacing         | Adjusts spacing between lines, paragraphs, letters, and words.          |

WCAG 2.2 Success Criterion [1.4.4 Resize Text (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/resize-text.html) requires text, except for captions and images of text, to be resizable up to **200%** without assistive technology and without loss of content or functionality. Depending on the supported technologies, this requirement can be evaluated using browser zoom, text resizing capabilities, or other available text enlargement mechanisms. The evaluation examines whether headings, labels, instructions, validation messages, navigation elements, and interactive controls remain readable and functional throughout the required resizing range.

!!! example "Evaluating Text Resizing Within a Checkout Form"

    An online shopping application contains a checkout form with field labels, delivery instructions, validation messages, and submission controls. The tester progressively increases the text size up to 200% to determine whether the form remains readable and functional. If an enlarged validation message becomes partially hidden, the tester examines whether the customer can still obtain the complete error information and correct the invalid input, using browser developer tools to investigate container dimensions, text wrapping, and overflow properties that may prevent the component from accommodating enlarged text.

While text resizing addresses the enlargement of textual information, **reflow** concerns the adaptation of content to reduced available space. WCAG 2.2 Success Criterion [1.4.10 Reflow (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/reflow.html) requires content to remain available without loss of information or functionality and without requiring scrolling in two dimensions under specified viewport conditions. Exceptions apply to parts of content that require a two-dimensional layout for their usage or meaning, such as certain data tables, maps, and diagrams, rather than automatically extending to the entire page.

| Content scrolling direction | Required evaluation dimension   |
| --------------------------- | ------------------------------- |
| Vertical scrolling          | Width equivalent to 320 CSS px  |
| Horizontal scrolling        | Height equivalent to 256 CSS px |

The required viewport dimensions can be established directly through browser developer tools or by adjusting browser zoom. Increasing the zoom level reduces the effective viewport dimensions available for displaying content and may activate responsive layout changes. Since viewport resizing and browser zoom may produce different application behavior, testers should verify the actual viewport dimensions and record the selected evaluation mechanism. The approximate relationship between the initial viewport width and the effective viewport width can be expressed using the following formula.

$$
W_{\text{effective}} = \frac{W_{\text{initial}}}{Z}
$$

In this expression, $W_{\text{effective}}$ represents the effective viewport width in CSS pixels, $W_{\text{initial}}$ represents the initial viewport width at 100% zoom, and $Z$ represents the zoom factor expressed as a decimal value. For an initial viewport width of 1280 CSS pixels, the following values illustrate how increasing browser zoom affects the available viewport width.

| Browser zoom | Approximate effective viewport width |
| ------------ | ------------------------------------ |
| 100%         | 1280 CSS px                          |
| 125%         | 1024 CSS px                          |
| 150%         | 853 CSS px                           |
| 200%         | 640 CSS px                           |
| 300%         | 427 CSS px                           |
| 400%         | 320 CSS px                           |

!!! example "Evaluating Reflow Within a Checkout Process"

    The checkout page of an online shopping application initially displays delivery information and an order summary in adjacent columns. Starting with a viewport width of 1280 CSS pixels at 100% zoom, the tester increases browser zoom to 400% and verifies that the effective viewport width is approximately 320 CSS pixels. Under these conditions, the evaluation examines whether the delivery form and order summary rearrange into a usable layout and whether the customer can complete checkout without losing information or requiring horizontal scrolling to access content that should reflow. Particular attention is given to navigation menus, dialogs, fixed headers, and submission controls because these components may obscure content or extend beyond the available viewport when the layout changes.

In addition to resizing and reflow, users may adjust **text spacing** to improve readability. WCAG 2.2 Success Criterion [1.4.12 Text Spacing (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html) requires content implemented using markup languages that support the relevant text style properties to remain available and functional when specified spacing values are applied simultaneously without changing other style properties. These values establish evaluation conditions rather than mandatory default presentation settings, with only the applicable text style properties requiring evaluation for languages and scripts that do not use all four properties.

| Text spacing property | Required evaluation value         | Example CSS property |
| --------------------- | --------------------------------- | -------------------- |
| Line height           | At least 1.5 times the font size  | `line-height`        |
| Paragraph spacing     | At least 2 times the font size    | `margin-bottom`      |
| Letter spacing        | At least 0.12 times the font size | `letter-spacing`     |
| Word spacing          | At least 0.16 times the font size | `word-spacing`       |

The specified spacing values can be applied using browser developer tools, a text spacing bookmarklet, or a suitable browser extension. When applying these values through CSS, selectors may require adaptation according to the structure and implementation of the evaluated application, particularly when paragraphs are represented by elements other than `p`. The following CSS demonstrates a simplified mechanism for establishing these evaluation conditions.

```css
* {
    line-height: 1.5 !important;
    letter-spacing: 0.12em !important;
    word-spacing: 0.16em !important;
}

p {
    margin-bottom: 2em !important;
}
```

!!! example "Evaluating Text Spacing Within Product Cards"

    An online shopping application displays product cards containing product names, descriptions, prices, and purchasing controls. After applying and verifying the specified text spacing values, the tester examines whether the cards accommodate the resulting changes in content dimensions. If a product description becomes partially hidden because its container has a fixed height, the tester determines whether information previously available at the default spacing remains accessible and whether the purchasing controls remain visible and operable.

The evaluation of content adaptation primarily relies on manual inspection and interaction testing because successful adaptation depends on the relationship between content, layout, and functionality. Browser developer tools support the establishment of evaluation conditions and investigation of implementation properties, while browser automation and visual comparison tools can support repeatable checks for detectable layout failures and regressions. These evaluation activities can be organized using accessibility checks maintained in the **Test Checklist** worksheet. Include dialogs, validation errors, and dynamically displayed content when evaluating adaptation.

When documenting evaluation results, testers should record the browser, operating system, and relevant evaluation conditions, including viewport dimensions, zoom level, text resizing mechanism, or applied spacing values. These details support failure reproduction and investigation by identifying the presentation conditions under which information or functionality becomes unavailable. While content adaptation supports the visual perception and operation of software under different presentation conditions, accessibility also depends on whether the structure, meaning, and relationships of interface elements are programmatically available, leading to the evaluation of semantic structure and accessible components.

## Semantic Structure and Accessible Components

**Semantic structure** communicates the organization, meaning, and relationships of content through programmatically available information rather than visual presentation alone. In web applications, semantic HTML and accessible component properties enable assistive technologies to interpret content, identify interactive elements, and provide appropriate navigation mechanisms. WCAG 2.2 Success Criterion [1.3.1 Info and Relationships (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html) requires information, structure, and relationships conveyed through presentation to be programmatically determinable or available in text. Accessibility evaluation therefore examines whether the underlying implementation accurately represents the intended meaning and organization of the presented content.

| Semantic structure | HTML elements or mechanisms                   | Purpose                                                   |
| ------------------ | --------------------------------------------- | --------------------------------------------------------- |
| Headings           | `<h1>` through `<h6>`                         | Establish the hierarchy and organization of content.      |
| Page regions       | `<header>`, `<nav>`, `<main>`, `<footer>`     | Identify major regions and support structured navigation. |
| Lists              | `<ul>`, `<ol>`, `<li>`                        | Communicate relationships between grouped items.          |
| Data tables        | `<table>`, `<th>`, `<td>`, `scope`, `headers` | Establish relationships between tabular data and headers. |
| Form relationships | `<label>`, `<fieldset>`, `<legend>`           | Associate controls with labels and related groups.        |
| Text semantics     | `<strong>`, `<em>`, `<blockquote>`            | Communicate the meaning or purpose of textual content.    |

The evaluation of headings should consider both their semantic hierarchy and descriptive quality. Heading levels should reflect relationships between content sections rather than their default visual appearance, while WCAG 2.2 Success Criterion [2.4.6 Headings and Labels (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/headings-and-labels.html) requires headings and labels to describe their topic or purpose.

!!! example "Evaluating Heading Structure"

    An online shopping application organizes product information into sections containing the product description, technical specifications, and customer reviews.

    ```html
    <h1>Wireless Headphones</h1>

    <h2>Product Description</h2>

    <h2>Technical Specifications</h2>
    <h3>Battery Life</h3>
    <h3>Connectivity</h3>

    <h2>Customer Reviews</h2>
    ```

    Using browser developer tools and screen reader heading navigation, the tester examines whether the programmatically available heading hierarchy reflects the logical organization of the product information and whether the headings accurately describe their associated sections. Particular attention should be given to visually presented section titles implemented using elements such as `<div>`, which may appear to organize content correctly without exposing the corresponding heading semantics to assistive technologies.

In addition to headings, **landmarks** identify significant page regions and allow assistive technology users to navigate between them. Native HTML elements expose landmark roles when used in appropriate contexts, while accessible names help distinguish multiple landmarks of the same type when they serve different purposes. Since landmark roles depend on the implementation and surrounding context, testers should inspect the resulting accessibility tree rather than assume that a particular HTML element establishes the intended semantics. For example, a `<header>` or `<footer>` nested within certain sectioning elements does not necessarily expose a page level landmark role, while a `<section>` generally requires an accessible name to expose the `region` role.

| HTML element | Typical landmark role | Purpose                              |
| ------------ | --------------------- | ------------------------------------ |
| `<header>`   | `banner`              | Identifies the primary page header.  |
| `<nav>`      | `navigation`          | Identifies a navigation region.      |
| `<main>`     | `main`                | Identifies the primary page content. |
| `<aside>`    | `complementary`       | Identifies supporting content.       |
| `<footer>`   | `contentinfo`         | Identifies the primary page footer.  |
| `<section>`  | `region`              | Identifies a named content region.   |

Structured navigation also supports the bypassing of repeated content. WCAG 2.2 Success Criterion [2.4.1 Bypass Blocks (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/bypass-blocks.html) requires a mechanism for bypassing blocks of content repeated across multiple web pages. A skip link provides one such mechanism by allowing users to move directly to the primary content without traversing repeated navigation elements.

!!! example "Evaluating Landmarks and a Skip Link"

    An online shopping application provides a primary navigation region followed by the main product catalog, with a skip link allowing users to bypass the repeated navigation content.

    ```html
    <a href="#main-content">Skip to main content</a>

    <nav aria-label="Primary navigation">
      <a href="/products">Products</a>
      <a href="/support">Support</a>
    </nav>

    <main id="main-content" tabindex="-1">
      <h1>Products</h1>
    </main>
    ```

    The skip link references the `id` of the `<main>` element, whose `tabindex="-1"` attribute allows it to receive focus without adding it to the regular sequential keyboard navigation order, while the `aria-label` attribute provides a descriptive name for the navigation landmark. The tester verifies that the skip link can be reached through keyboard navigation, is visible when focused, and moves the navigation starting point to the main content when activated. Inspection of the accessibility tree and screen reader landmark navigation additionally enables verification of the exposed landmark roles and accessible names.

Semantic relationships are particularly important when the meaning of individual elements depends on associated content. In data tables, header cells should be programmatically associated with the data cells they describe, while form controls require appropriate associations with labels, instructions, and related groups. The evaluation of form relationships is examined in greater detail in [Accessible Forms and Error Handling](#accessible-forms-and-error-handling).

!!! example "Evaluating Data Table Relationships"

    An online shopping application presents an order summary containing product names, quantities, and prices, with row and column headers identifying the relationships between these values.

    ```html
    <table>
      <caption>Order summary</caption>
      <thead>
        <tr>
          <th scope="col">Product</th>
          <th scope="col">Quantity</th>
          <th scope="col">Price</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Wireless Headphones</th>
          <td>1</td>
          <td>€49.99</td>
        </tr>
        <tr>
          <th scope="row">USB Cable</th>
          <td>2</td>
          <td>€9.98</td>
        </tr>
      </tbody>
    </table>
    ```

    The `<caption>` element identifies the subject of the table, while the `<th>` elements and their `scope` attributes establish relationships between headers and corresponding data cells. Through implementation inspection and screen reader table navigation, the tester determines whether individual values can be interpreted within their appropriate row and column contexts. When navigating to the value `€49.99`, for instance, the associated headers should enable the user to identify it as the price of the wireless headphones.

While semantic structure communicates the organization and relationships of content, **accessible component semantics** enable assistive technologies to identify interactive elements and interpret their current properties. WCAG 2.2 Success Criterion [4.1.2 Name, Role, Value (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html) requires the names and roles of user interface components to be programmatically determinable, applicable states, properties, and values that users can set to be programmatically settable, and notifications of changes to these items to be available to user agents, including assistive technologies.

| Accessibility property | Description                                                | Example                            |
| ---------------------- | ---------------------------------------------------------- | ---------------------------------- |
| Accessible name        | Identifies the component's purpose.                        | `Delivery details`                 |
| Role                   | Identifies the component's semantic type.                  | `button`                           |
| State                  | Communicates a condition that may change during use.       | Expanded, checked, or selected.    |
| Property               | Communicates additional characteristics or relationships.  | Associated content or description. |
| Value                  | Communicates the component's current value where relevant. | Entered text or selected value.    |

Native HTML controls such as `<button>`, `<a>` with an `href` attribute, `<input>`, and `<select>` provide built-in semantics and interaction behavior. Where native HTML does not provide all the required accessibility information, **Accessible Rich Internet Applications (ARIA)** roles and attributes can supplement the implementation by exposing additional semantics, states, properties, and relationships. However, ARIA does not independently implement keyboard interaction, focus management, or other functional behavior, so native HTML elements should be preferred when they provide the required semantics and functionality. ARIA attributes should be selected according to the component's role and intended behavior, ensuring that the exposed accessibility information remains consistent with its actual condition and functionality. For example, `aria-disabled="true"` communicates a disabled state but does not independently prevent interaction.

| ARIA attribute     | Purpose                                                      |
| ------------------ | ------------------------------------------------------------ |
| `aria-label`       | Provides an accessible name directly.                        |
| `aria-labelledby`  | References content that provides an accessible name.         |
| `aria-describedby` | References content that provides an accessible description.  |
| `aria-expanded`    | Communicates whether associated content is expanded.         |
| `aria-controls`    | Identifies content controlled by the component.              |
| `aria-checked`     | Communicates the checked state of an applicable component.   |
| `aria-selected`    | Communicates the selected state of an applicable component.  |
| `aria-disabled`    | Communicates that a component is intended to be unavailable. |

!!! example "Evaluating an Expandable Delivery Information Panel"

    An online shopping application provides an expandable panel containing delivery information, allowing customers to reveal or hide additional details through a button.

    ```html
    <button type="button"
            id="details-toggle"
            aria-expanded="false"
            aria-controls="details-panel">
      Delivery details
    </button>

    <div id="details-panel" hidden>
      Delivery takes two to four working days.
    </div>

    <script>
      const toggle = document.getElementById("details-toggle");
      const panel = document.getElementById("details-panel");

      toggle.addEventListener("click", () => {
        const expanded =
          toggle.getAttribute("aria-expanded") === "true";

        toggle.setAttribute("aria-expanded", String(!expanded));
        panel.hidden = expanded;
      });
    </script>
    ```

    The native button provides button semantics and built-in keyboard activation, while `aria-controls` identifies the associated panel and JavaScript maintains consistency between its visibility and the value of `aria-expanded`. The tester uses browser developer tools to inspect the computed accessibility properties and screen reader testing to verify how the component and its changing state are communicated during interaction. The following expected conditions provide a basis for evaluating the component before and after activation.

    | Evaluation property | Collapsed condition | Expanded condition |
    | ------------------- | ------------------- | ------------------ |
    | Accessible name     | Delivery details    | Delivery details   |
    | Role                | Button              | Button             |
    | `aria-expanded`     | `false`             | `true`             |
    | Panel visibility    | Hidden              | Visible            |
    | Panel accessibility | Not exposed         | Exposed            |

    If the panel changes its visibility without updating `aria-expanded`, the programmatically available state contradicts the actual component condition, resulting in an accessibility failure.

In addition to individual semantic properties, accessibility depends on the sequence in which content is presented to users. WCAG 2.2 Success Criterion [1.3.2 Meaningful Sequence (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/meaningful-sequence.html) requires a correct reading sequence to be programmatically determinable when the order in which content is presented affects its meaning. This requirement is particularly relevant when CSS layout mechanisms visually rearrange content without changing its underlying document order. Differences between visual and programmatically available sequences do not necessarily constitute accessibility failures, provided that the resulting reading sequence preserves the meaning of the content. The reading sequence should be distinguished from sequential keyboard focus order, which concerns navigation between focusable elements and is examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management).

!!! example "Evaluating Reading Sequence Within a Checkout Form"

    An online shopping application visually presents delivery instructions before the associated checkout form, although the underlying HTML places the form before the instructions and CSS positioning changes their visual order. The tester examines the document structure and uses screen reader reading navigation to determine whether the instructions are encountered at an appropriate point. If they contain essential information required before completing the form, presenting them only after the relevant controls may prevent users from understanding how to complete the form correctly and result in a meaningful sequence failure.

The evaluation of semantic structure and accessible components combines automated accessibility checks, implementation inspection, accessibility tree inspection, and assistive technology testing. Automated tools such as WAVE and axe DevTools can identify certain structural problems, missing accessible names, invalid ARIA attributes, and unsupported role relationships, while browser developer tools enable testers to compare the underlying HTML and ARIA implementation with the resulting accessibility tree. Manual evaluation remains necessary to determine whether the exposed semantics accurately represent the intended content, relationships, and component behavior and whether the relevant information is communicated during interaction with assistive technologies. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect     | Accessibility check                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| Heading structure     | Verify that headings establish a logical hierarchy and describe their topics.                           |
| Landmarks             | Verify that significant page regions are identifiable and distinguishable.                              |
| Bypass mechanisms     | Verify that users can bypass repeated blocks of content.                                                |
| Content relationships | Verify that meaningful structures and relationships are programmatically available or provided in text. |
| Accessible names      | Verify that components have names that communicate their intended purpose.                              |
| Component roles       | Verify that components expose roles corresponding to their intended behavior.                           |
| States and values     | Verify that applicable states, properties, and values are accurately exposed and updated.               |
| ARIA implementation   | Verify that ARIA attributes are valid and appropriate for the component.                                |
| Reading sequence      | Verify that the programmatically available reading sequence preserves meaning.                          |

When documenting accessibility failures, testers should identify the applicable success criterion, affected content or component, relevant HTML or ARIA implementation, and the expected and actual accessibility properties. Evidence from the accessibility tree or assistive technology testing can help demonstrate discrepancies between the intended meaning or behavior and its programmatically available representation. While correct semantics enable assistive technologies to interpret content and component properties, users must also be able to navigate and operate interactive elements, leading to the evaluation of keyboard accessibility and focus management.

## Keyboard Accessibility and Focus Management

**Keyboard accessibility** enables users to navigate and operate an application through a keyboard interface without depending on a pointing device. This interaction mechanism is also relevant to assistive technologies and alternative input devices that emulate keyboard input. **Keyboard focus** identifies the element currently receiving keyboard input, while **focus management** concerns how focus is established, maintained, and transferred during navigation and changes in application state. WCAG 2.2 Success Criterion [2.1.1 Keyboard (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html) requires all functionality to be operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function depends on the path of movement rather than its endpoints. Accessibility evaluation therefore examines whether users can reach and operate interactive components and complete user processes without relying on pointer interaction.

Keyboard interaction depends on the purpose, semantic role, and established interaction pattern of the evaluated component. While some keyboard commands apply broadly across web applications, others are specific to particular controls and widgets. The [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/patterns/) provides reference patterns for evaluating keyboard interaction and focus management within commonly used interface components. The following commands represent common interaction conventions rather than universal requirements for every component.

| Keyboard command | Typical interaction behavior                                     |
| ---------------- | ---------------------------------------------------------------- |
| `Tab`            | Moves focus to the next sequentially focusable element.          |
| `Shift + Tab`    | Moves focus to the previous sequentially focusable element.      |
| `Enter`          | Activates links, buttons, and other applicable controls.         |
| `Space`          | Activates buttons or changes the state of applicable controls.   |
| Arrow keys       | Navigates within applicable composite components.                |
| `Escape`         | Dismisses applicable dialogs, menus, or other temporary content. |
| `Home` and `End` | Moves to the beginning or end of an applicable component.        |

!!! example "Evaluating Keyboard Operation of a Product Filter"

    An online shopping application provides a product category filter that customers can use to restrict the displayed product catalog. The tester navigates to the filter using the keyboard and attempts to open the available options, move between them, select a category, and continue navigating through the application. If the filter can be opened through a mouse click but does not respond to the keyboard commands appropriate to its interaction pattern, the corresponding functionality may be inaccessible through the keyboard interface. The evaluation should also determine whether the selected category is applied correctly and whether users can modify or remove the selection without relying on a pointing device.

In addition to reaching and operating components, users must be able to move focus away from them. WCAG 2.2 Success Criterion [2.1.2 No Keyboard Trap (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/no-keyboard-trap.html) requires that focus can be moved away from a component using a keyboard interface whenever it can be moved to that component using the keyboard. If leaving the component requires a method other than standard navigation or exit commands, users must be informed of that method. However, a keyboard trap should be distinguished from intentional focus containment within a modal dialog, where restricting navigation to the active dialog is appropriate provided that users can complete or dismiss it through an accessible keyboard mechanism and continue navigating the application.

The HTML `tabindex` attribute influences whether an element can receive focus and participate in sequential keyboard navigation. Its behavior should be evaluated together with the element's native semantics and implemented interaction mechanisms because neither `tabindex` nor an ARIA role independently implements keyboard activation behavior. Positive `tabindex` values should generally be avoided because they can override the natural navigation sequence and create unexpected focus transitions.

| Focus configuration | Effect on keyboard focus                                              |
| ------------------- | --------------------------------------------------------------------- |
| No `tabindex`       | Preserves the element's default focus behavior.                       |
| `tabindex="0"`      | Includes the element in the normal sequential keyboard focus order.   |
| `tabindex="-1"`     | Allows programmatic focus without including the element in Tab order. |
| Positive `tabindex` | Establishes an explicit priority within sequential focus navigation.  |

!!! example "Evaluating a Custom Button"

    An online shopping application implements an add to cart control using a generic HTML element with an assigned button role and a `tabindex` attribute.

    ```html
    <div role="button" tabindex="0" onclick="addToCart()">
      Add to cart
    </div>
    ```

    Although the element can receive keyboard focus and exposes a button role, the implementation does not provide the keyboard activation behavior expected from a button. The tester attempts to activate the control using `Enter` and `Space` to determine whether the corresponding purchasing functionality is available. An alternative implementation uses a native HTML button that provides the appropriate semantics, sequential focus behavior, and keyboard activation mechanisms without requiring separate implementations for standard keyboard commands.

    ```html
    <button type="button" onclick="addToCart()">
      Add to cart
    </button>
    ```

The ability to reach individual components does not necessarily establish that the overall navigation sequence is accessible. WCAG 2.2 Success Criterion [2.4.3 Focus Order (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/focus-order.html) requires sequential focus navigation to preserve meaning and operability when the navigation sequence affects either of these properties. Focus order should therefore be evaluated according to the logical organization of content and the relationships between interactive components. Although visual order and keyboard focus order do not need to correspond exactly, differences must not prevent users from understanding or operating the interface, particularly when CSS rearranges elements visually or JavaScript dynamically inserts, removes, or relocates interactive components.

!!! example "Evaluating Focus Order Within a Checkout Form"

    An online shopping application presents a checkout form containing contact information, delivery details, payment options, and an order submission control. The tester navigates through the form using `Tab` and `Shift + Tab` and compares the observed focus sequence with the expected sequence derived from the organization and interaction requirements of the evaluated form.

    | Navigation step | Expected focused element |
    | --------------- | ------------------------ |
    | 1               | Email address field      |
    | 2               | Full name field          |
    | 3               | Delivery address field   |
    | 4               | Postal code field        |
    | 5               | Payment method control   |
    | 6               | Submit order button      |

    This sequence represents the expected behavior of the evaluated form rather than a universal focus order for checkout processes. If focus unexpectedly moves from the delivery address field to the submission button before reaching the remaining required fields, the tester determines whether the resulting sequence disrupts the meaning or operability of the form.

Predictable focus navigation must also be accompanied by sufficient visual information indicating which component currently has focus. WCAG 2.2 establishes several related requirements concerning focus visibility, obstruction, and appearance, with their applicability determined by the established accessibility conformance target.

| WCAG success criterion                                                                                               | Level | Evaluation requirement                                                  |
| -------------------------------------------------------------------------------------------------------------------- | ----- | ----------------------------------------------------------------------- |
| [2.4.7 Focus Visible](https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html)                                | AA    | A visible keyboard focus indicator is available.                        |
| [2.4.11 Focus Not Obscured (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html)   | AA    | The focused component is not entirely hidden by author-created content. |
| [2.4.12 Focus Not Obscured (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-enhanced.html) | AAA   | No part of the focused component is hidden by author-created content.   |
| [2.4.13 Focus Appearance](https://www.w3.org/WAI/WCAG22/Understanding/focus-appearance.html)                         | AAA   | The focus indicator satisfies specified size and contrast requirements. |

The evaluation of author-defined focus indicators should also consider applicable non-text contrast requirements, as examined in [Color Contrast and Visual Presentation](#color-contrast-and-visual-presentation). Browser developer tools support the investigation of focus indicators by exposing CSS properties and pseudo-classes such as `:focus` and `:focus-visible`. However, forcing a focus-related pseudo-class does not establish that the indicator appears during actual keyboard navigation, so implementation inspection should be combined with manual interaction testing.

!!! example "Evaluating Focus Visibility and Obstruction"

    An online shopping application contains a fixed navigation header and a checkout form. As the tester navigates through the form using the keyboard, the browser automatically scrolls to bring focused components into view. If a focused input field becomes entirely hidden behind the fixed header, the presentation may fail the minimum focus obstruction requirement even though the field has received focus correctly. If the field remains visible but its focus indicator has been removed through CSS without an alternative visible indication, the presentation may instead fail the Focus Visible requirement. The evaluation should be repeated under relevant viewport dimensions and zoom levels because changes in available display space may introduce focus obstruction that does not occur under default presentation conditions.

Keyboard focus may also trigger the presentation of additional content, including tooltips and informational popovers. WCAG 2.2 Success Criterion [1.4.13 Content on Hover or Focus (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html) establishes requirements for additional content that becomes visible and is subsequently hidden in response to pointer hover or keyboard focus. These requirements address whether users can dismiss, access, and continue perceiving the additional content, excluding content whose visual presentation is controlled by the user agent and has not been modified by the author.

| Content characteristic | Evaluation requirement                                                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Dismissible            | Additional content can be dismissed without moving pointer hover or focus, unless an applicable exception applies.              |
| Hoverable              | Content triggered by pointer hover remains visible when the pointer moves over the additional content.                          |
| Persistent             | Content remains visible until the hover or focus trigger is removed, the user dismisses it, or its information becomes invalid. |

The dismissibility requirement has exceptions when the additional content communicates an input error or does not obscure or replace other content.

!!! example "Evaluating a Delivery Information Tooltip"

    An online shopping application displays additional delivery information when a customer focuses on or hovers over an information icon. The tester reaches the icon using the keyboard and verifies that the additional content becomes available without requiring pointer interaction. If the tooltip obscures other information, the tester examines whether it can be dismissed without moving focus, for example by pressing `Escape`. The evaluation also determines whether the tooltip remains available while its trigger retains focus and whether users can move the pointer over the additional content without causing it to disappear.

**Focus management** becomes particularly important when application state changes affect the availability or organization of interactive content. Unlike ordinary sequential navigation, these changes may require focus to be transferred programmatically to preserve a meaningful and operable interaction sequence. The appropriate focus destination depends on the interaction context rather than a universal rule requiring focus to move whenever content changes. Unnecessary focus movement may interrupt the user's current activity, while failing to transfer focus when necessary may leave users unable to locate or operate newly available content.

| Application state change | Focus management consideration                                               |
| ------------------------ | ---------------------------------------------------------------------------- |
| Dialog opening           | Establish focus at an appropriate location within the dialog.                |
| Dialog closing           | Restore focus to the initiating control or another logical destination.      |
| Component removal        | Prevent focus from being lost when the focused element is removed.           |
| Content expansion        | Maintain or transfer focus according to the component's interaction pattern. |
| Form validation          | Provide appropriate access to validation information and affected fields.    |
| View navigation          | Establish a meaningful focus location when the displayed view changes.       |

!!! example "Evaluating Focus Management Within a Modal Dialog"

    An online shopping application provides an order review dialog that allows customers to examine their information before completing a purchase. The native `<dialog>` element supports modal behavior through `showModal()`, while JavaScript establishes an appropriate initial focus location and restores focus after the dialog closes.

    ```html
    <button type="button" id="open-dialog">
      Review order
    </button>

    <dialog id="order-dialog" aria-labelledby="dialog-title">
      <h2 id="dialog-title" tabindex="-1">
        Review your order
      </h2>

      <p>Confirm your details before submitting.</p>

      <button type="button" id="close-dialog">
        Close
      </button>
    </dialog>

    <script>
      const openButton = document.getElementById("open-dialog");
      const closeButton = document.getElementById("close-dialog");
      const dialog = document.getElementById("order-dialog");
      const title = document.getElementById("dialog-title");

      openButton.addEventListener("click", () => {
        dialog.showModal();
        title.focus();
      });

      closeButton.addEventListener("click", () => {
        dialog.close();
      });

      dialog.addEventListener("close", () => {
        openButton.focus();
      });
    </script>
    ```

    The `aria-labelledby` attribute provides the dialog's accessible name, while `tabindex="-1"` allows the heading to receive initial focus without introducing an additional sequential keyboard stop. Since the modal behavior makes background document content unavailable for interaction while the dialog remains open, the tester evaluates whether focus is established, contained, and restored appropriately throughout the interaction.

    | Interaction                  | Expected behavior                                    |
    | ---------------------------- | ---------------------------------------------------- |
    | Activate Review order        | The dialog opens and focus moves to its heading.     |
    | Press `Tab`                  | Focus moves to the available interactive control.    |
    | Continue keyboard navigation | Background document controls remain unavailable.     |
    | Activate Close               | The dialog closes and focus returns to Review order. |
    | Press `Escape`               | The dialog closes and focus returns to Review order. |

    Browser developer tools support the investigation of focus transitions by identifying the currently focused element through `document.activeElement`, while screen reader testing can verify whether the dialog's accessible name, content, and interaction context are communicated appropriately when focus enters or leaves the dialog.

The evaluation of keyboard accessibility and focus management primarily relies on manual interaction testing because the suitability of keyboard commands, focus transitions, and navigation sequences depends on the intended interaction behavior. Browser developer tools support implementation inspection and focus investigation, while browser automation tools such as Playwright and Selenium can support repeatable verification of keyboard activation, focus destinations, component states, and navigation sequences through explicitly defined assertions. Although automated accessibility analyzers can identify certain implementation problems associated with keyboard accessibility, they cannot independently establish whether all application functionality is operable through the keyboard or whether focus management preserves meaning and operability throughout a complete user process. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect     | Accessibility check                                                                |
| --------------------- | ---------------------------------------------------------------------------------- |
| Keyboard reachability | Verify that interactive functionality can be reached through keyboard navigation.  |
| Keyboard operation    | Verify that components respond to applicable keyboard commands.                    |
| Keyboard traps        | Verify that users can leave components through an accessible keyboard mechanism.   |
| Focus order           | Verify that sequential focus navigation preserves meaning and operability.         |
| Focus visibility      | Verify that the currently focused component has a visible focus indicator.         |
| Focus obstruction     | Verify that focused components satisfy the applicable visibility requirements.     |
| Additional content    | Verify that content triggered by hover or focus satisfies applicable requirements. |
| Focus management      | Verify that focus transitions remain appropriate during application state changes. |
| Modal interaction     | Verify that modal dialogs provide appropriate focus containment and restoration.   |
| User processes        | Verify that complete user processes can be performed through keyboard interaction. |

When documenting accessibility failures, testers should identify the applicable success criterion, affected component, initial application state, keyboard command or interaction sequence, and expected and actual behavior. For failures involving focus management, the evidence should identify the initial focus location, triggering interaction, and resulting focus destination, together with relevant viewport or presentation settings where appropriate. While these evaluations address interaction through a keyboard interface, users who interact through a mouse, touchscreen, stylus, or other pointing device encounter different accessibility considerations, leading to the evaluation of pointer gestures, activation behavior, target dimensions, and alternative interaction methods.

## Pointer and Touch Accessibility

**Pointer and touch accessibility** concerns the ability of users to navigate and operate an application through pointing devices and touch interfaces. These mechanisms include mouse input, touchscreen interaction, stylus input, and alternative pointing devices, each supporting different interaction capabilities. Accessibility evaluation examines whether users can perform the required actions without depending on precise movements or complex gestures that may be difficult for people with motor impairments.

| Interaction mechanism | Description                                                     |
| --------------------- | --------------------------------------------------------------- |
| Pointing              | Positions a pointer over a particular interface element.        |
| Clicking or tapping   | Activates an element through a discrete pointer action.         |
| Hovering              | Positions a pointer over an element without activating it.      |
| Dragging              | Moves an element or selection while maintaining pointer input.  |
| Path-based gestures   | Performs an action through movement along a particular path.    |
| Multipoint gestures   | Uses multiple simultaneous contact points to perform an action. |

Accessibility evaluation should account for the interaction mechanisms supported by the application and the evaluated devices, as functionality that depends exclusively on pointer hover may be unavailable on touch interfaces that do not provide equivalent hover behavior. WCAG 2.2 Success Criterion [2.5.1 Pointer Gestures (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/pointer-gestures.html) further requires functionality that uses multipoint or path-based gestures to be operable through a single pointer without a path-based gesture, except where the original gesture is essential. Providing alternative interaction mechanisms supports users who cannot perform complex gestures accurately or operate multiple contact points simultaneously while preserving gesture-based interaction for users who prefer it.

| Gesture             | Example functionality        | Alternative interaction mechanism |
| ------------------- | ---------------------------- | --------------------------------- |
| Pinch gesture       | Enlarging a product image.   | Zoom in and zoom out buttons.     |
| Swipe gesture       | Navigating an image gallery. | Previous and next buttons.        |
| Circular gesture    | Rotating a product preview.  | Rotation controls.                |
| Multipoint rotation | Changing the orientation.    | Directional rotation buttons.     |

!!! example "Evaluating Gesture Alternatives Within a Product Gallery"

    An online shopping application provides a product image gallery that allows customers to navigate between images using swipe gestures and enlarge individual images using pinch gestures. The tester examines whether the same functionality can be accessed through single pointer actions, such as selecting previous and next buttons or dedicated zoom controls. If customers can navigate between images only by swiping across the gallery, the interaction may fail the Pointer Gestures requirement because the functionality depends on a path-based gesture without an accessible alternative. The evaluation should establish whether the alternative controls provide equivalent functionality rather than merely determine whether they are present.

While Pointer Gestures addresses complex gesture requirements, **pointer cancellation** concerns how actions are triggered and whether unintended activation can be prevented or reversed. WCAG 2.2 Success Criterion [2.5.2 Pointer Cancellation (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/pointer-cancellation.html) requires functionality operated through a single pointer to satisfy at least one of the specified cancellation conditions.

| Cancellation condition | Description                                                          |
| ---------------------- | -------------------------------------------------------------------- |
| No down event          | The pointer down event is not used to execute the functionality.     |
| Abort or undo          | The action completes on release and can be aborted or reversed.      |
| Up reversal            | Releasing the pointer reverses the outcome of the down event.        |
| Essential activation   | Completing the action on the down event is essential to its purpose. |

In web applications, standard activation through the `click` event generally supports cancellation by allowing users to move the pointer away from a control before releasing it. Implementations that execute functionality immediately through events such as `pointerdown`, `mousedown`, or `touchstart` require particular attention because they may trigger actions before users have an opportunity to cancel unintended input.

!!! example "Evaluating Pointer Cancellation Within a Shopping Cart"

    An online shopping application provides a control for removing a product from the shopping cart. The tester presses the control, moves the pointer outside its activation area while maintaining the pressed state, and then releases it. If the product is removed immediately when the pointer is pressed and no applicable cancellation condition is satisfied, the implementation may fail the Pointer Cancellation requirement. The following implementation illustrates potentially problematic activation behavior.

    ```html
    <button type="button" onpointerdown="removeProduct()">
      Remove product
    </button>
    ```

    An alternative implementation uses the standard activation mechanism of a native button.

    ```html
    <button type="button" onclick="removeProduct()">
      Remove product
    </button>
    ```

    The tester verifies that releasing the pointer outside the control cancels the intended activation and that the product is removed only when the control is successfully activated. The native button also supports keyboard activation, allowing the same functionality to be evaluated through different input mechanisms.

Another consideration is the accessibility of functionality that requires **dragging movements**. WCAG 2.2 Success Criterion [2.5.7 Dragging Movements (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html) requires functionality that uses dragging movements to be achievable through a single pointer without dragging, except where dragging is essential or the functionality is determined by the user agent and has not been modified by the author. Dragging Movements and Pointer Gestures address related but distinct interaction requirements. A dragging movement may depend only on its starting and ending positions rather than a particular movement path, meaning that it may not fall within the scope of Pointer Gestures but still require an alternative under Dragging Movements. Keyboard accessibility alone does not establish satisfaction of this requirement because the alternative must also be operable through a single pointer without dragging.

| Dragging interaction        | Alternative interaction mechanism                     |
| --------------------------- | ----------------------------------------------------- |
| Reordering items            | Move up and move down buttons.                        |
| Moving items between lists  | Select an item and activate a destination control.    |
| Adjusting a slider          | Select a position directly or use adjustment buttons. |
| Moving a map                | Directional navigation controls.                      |
| Rearranging dashboard items | Select a new position through available controls.     |

!!! example "Evaluating Dragging Alternatives Within a Product List"

    An online shopping application allows customers to rearrange products within a saved product list by dragging individual items to different positions. To provide an alternative interaction mechanism, the application also includes controls for moving each product upward or downward. The tester rearranges products using both interaction mechanisms and verifies that the resulting product order is equivalent. If the alternative controls allow products to move only within a restricted portion of the list, the evaluation should determine whether the complete rearrangement functionality remains available without dragging.

The accessibility of pointer interaction also depends on the dimensions and arrangement of interactive targets. Small targets or insufficient spacing between adjacent controls may make accurate activation difficult, particularly for users with limited motor control or those interacting through touch interfaces. WCAG 2.2 establishes two success criteria concerning pointer target dimensions, with the applicable threshold determined by the conformance target and relevant exceptions.

| WCAG success criterion                                                                                | Level | Minimum target dimensions |
| ----------------------------------------------------------------------------------------------------- | ----- | ------------------------- |
| [2.5.8 Target Size (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)   | AA    | 24 by 24 CSS pixels       |
| [2.5.5 Target Size (Enhanced)](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html) | AAA   | 44 by 44 CSS pixels       |

For the minimum target size requirement, an interactive target smaller than 24 by 24 CSS pixels may still satisfy the criterion when sufficient spacing exists between it and adjacent targets. The spacing exception is evaluated by considering imaginary circles with a diameter of 24 CSS pixels centered on the bounding boxes of undersized targets. These circles must not intersect other targets or the corresponding circles of other undersized targets. Other exceptions to the minimum target size requirement concern equivalent controls, targets within sentences or constrained by surrounding text, targets whose dimensions are determined by the user agent without author modification, and presentations where a particular target size is essential or legally required.

The dimensions of the interactive activation area should be distinguished from the dimensions of its visible representation. An icon may occupy only a small portion of a larger button whose complete area responds to pointer interaction. Browser developer tools can support the measurement of target dimensions, padding, and spacing, while manual interaction testing establishes whether the expected activation area is functional.

!!! example "Evaluating Pointer Target Dimensions"

    An online shopping application displays controls for increasing and decreasing product quantities within the shopping cart. Each control contains an icon with dimensions of 16 by 16 CSS pixels. The tester inspects the actual interactive dimensions of the controls rather than measuring only their visible icons.

    | Evaluated configuration | Target dimensions | Evaluation consideration            |
    | ----------------------- | ----------------- | ----------------------------------- |
    | Icon without padding    | 16 by 16 CSS px   | Evaluate the applicable exceptions. |
    | Icon with 4 px padding  | 24 by 24 CSS px   | Meets the minimum size threshold.   |
    | Icon with 14 px padding | 44 by 44 CSS px   | Meets the enhanced size threshold.  |

    These dimensions assume that the specified padding is applied on every side of the icon and forms part of the interactive activation area. When the targets do not satisfy the minimum dimensions, the tester examines whether their arrangement satisfies the spacing exception or another applicable exception. Manual interaction testing can additionally reveal unintended activation of neighboring controls, although the absence of accidental activation does not independently establish satisfaction of the target size requirement.

Pointer interaction may also be affected by the orientation of the device. WCAG 2.2 Success Criterion [1.3.4 Orientation (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/orientation.html) requires content to remain available and operable without restricting its presentation to a single display orientation, such as portrait or landscape, unless a specific orientation is essential. This requirement is particularly relevant to users who operate devices mounted in fixed positions and cannot easily change their orientation. Testers should examine whether the application preserves access to content and functionality when the device orientation changes, rather than evaluating only whether the visual layout rearranges correctly.

!!! example "Evaluating Checkout in Different Device Orientations"

    An online shopping application supports checkout through mobile browsers. The tester evaluates the checkout process in portrait and landscape orientations, examining the availability of form fields, delivery options, payment controls, and submission functionality. If the application prevents customers from completing checkout in landscape orientation and displays a message requiring them to rotate their devices, the restriction may fail the Orientation requirement unless the specified orientation is essential to the functionality.

Some applications additionally support interaction through movement of the device or the user. WCAG 2.2 Success Criterion [2.5.4 Motion Actuation (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/motion-actuation.html) requires functionality operated through device motion or user motion to be operable through user interface components. Users must also be able to disable motion-based activation to prevent unintended actions, except where the motion is essential or is used through an accessibility-supported interface. Motion actuation should be distinguished from animations and other visually moving content because it concerns motion as an input mechanism rather than motion as a presentation characteristic. The accessibility of moving content is examined separately in [Motion, Animation, and Time Limits](#motion-animation-and-time-limits).

| Motion-based interaction  | Alternative interaction mechanism   |
| ------------------------- | ----------------------------------- |
| Shaking a device          | Dedicated refresh or reset control. |
| Tilting a device          | Directional navigation controls.    |
| Moving the device         | Explicit movement controls.         |
| Performing a hand gesture | An equivalent interface control.    |

!!! example "Evaluating Motion-Based Activation"

    An online shopping application provides a product preview that customers can rotate by tilting their mobile devices. The tester examines whether equivalent rotation functionality is available through interface controls and whether motion-based activation can be disabled. After disabling motion-based activation, the tester verifies that tilting the device no longer changes the product preview and that the alternative controls continue to provide the corresponding functionality.

Applications should also accommodate the concurrent use of different input mechanisms. WCAG 2.2 Success Criterion [2.5.6 Concurrent Input Mechanisms (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/concurrent-input-mechanisms.html) requires web content not to restrict the use of input modalities available on a platform, except where a restriction is essential, required for security, or necessary to respect user settings. This requirement is particularly relevant to devices that support combinations of touchscreen, mouse, keyboard, stylus, and alternative input mechanisms. When Level AAA requirements are included in the evaluation scope, testers should examine whether users can switch between supported input mechanisms without the application unnecessarily disabling another available method.

The evaluation of pointer and touch accessibility should also consider requirements that apply across multiple interaction modalities. Content revealed through pointer hover or keyboard focus must satisfy the applicable requirements examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management), while the relationship between visible control labels and accessible names is established in [Accessible Forms and Error Handling](#accessible-forms-and-error-handling) and applied to speech interaction in [Accessibility Testing with Other Assistive Technologies](#accessibility-testing-with-other-assistive-technologies).

Pointer and touch accessibility evaluation primarily relies on manual interaction testing because the suitability of gestures, activation behavior, and alternative controls depends on the functionality and supported input mechanisms. Browser developer tools support the inspection of event handlers, target dimensions, responsive layouts, and emulated touch conditions, while browser automation tools can support repeatable verification of selected pointer interactions and resulting application states. Device emulation provides useful conditions for preliminary evaluation but does not reproduce every characteristic of physical touch interaction, device motion, or alternative pointing devices. Where these characteristics are relevant to the established evaluation scope, testing should include representative physical devices and supported input mechanisms. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect    | Accessibility check                                                                            |
| -------------------- | ---------------------------------------------------------------------------------------------- |
| Pointer gestures     | Verify that complex gestures have applicable single pointer alternatives.                      |
| Pointer cancellation | Verify that pointer activation satisfies an applicable cancellation condition.                 |
| Dragging movements   | Verify that dragging functionality can be performed without dragging.                          |
| Target dimensions    | Verify that interactive targets satisfy applicable size or spacing requirements.               |
| Device orientation   | Verify that content and functionality remain available in applicable orientations.             |
| Motion actuation     | Verify that motion-based functionality has alternatives and can be disabled.                   |
| Input mechanisms     | Verify that available input modalities are not unnecessarily restricted where applicable.      |
| Alternative controls | Verify that alternative interaction mechanisms provide equivalent functionality.               |
| Touch interaction    | Verify that functionality remains available without depending on unsupported pointer behavior. |

When documenting accessibility failures, testers should identify the applicable success criterion, affected component, input mechanism, device and browser configuration, triggering interaction, and expected and actual behavior. Depending on the failure, additional evidence may include measured target dimensions, spacing between controls, gesture requirements, device orientation, or the absence of an equivalent interaction mechanism. Beyond the operation of interactive components, accessibility also depends on how applications communicate input requirements, validation results, and available correction mechanisms, leading to the evaluation of forms and error handling.

## Accessible Forms and Error Handling

**Accessible forms and error handling** enable users to understand input requirements, provide information, identify and correct errors, and complete submission processes through supported interaction mechanisms. Accessibility evaluation examines both the individual form components and the behavior of the complete form throughout data entry, validation, correction, and submission. These evaluation activities address several related properties that communicate the purpose, requirements, and current condition of its input controls.

| Form accessibility property | Purpose                                                      |
| --------------------------- | ------------------------------------------------------------ |
| Visible label               | Identifies the information expected from the user.           |
| Accessible name             | Programmatically identifies the purpose of an input control. |
| Accessible description      | Provides supplementary information about the input control.  |
| Input instructions          | Explain input requirements, formats, or restrictions.        |
| Required state              | Communicates whether information must be provided.           |
| Group relationship          | Associates controls that represent a related set of choices. |
| Input purpose               | Identifies the expected category of personal information.    |
| Validation state            | Communicates whether the entered information is invalid.     |
| Error information           | Identifies input errors and supports their correction.       |

WCAG 2.2 Success Criterion [3.3.2 Labels or Instructions (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html) requires labels or instructions to be provided when content requires user input. These labels and instructions should communicate the expected information and applicable restrictions without requiring users to infer requirements from visual presentation or previous experience with the application. The relationships between form controls and their associated information are additionally subject to WCAG 2.2 Success Criterion [1.3.1 Info and Relationships (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/info-and-relationships.html), while the accessible names, roles, and applicable component properties are addressed by [4.1.2 Name, Role, Value (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html). The underlying principles of these requirements are examined in [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components).

| HTML or ARIA mechanism | Purpose                                                       |
| ---------------------- | ------------------------------------------------------------- |
| `<label>`              | Provides a label associated with an input control.            |
| `<fieldset>`           | Establishes a group of related form controls.                 |
| `<legend>`             | Provides a descriptive label for a fieldset.                  |
| `aria-describedby`     | Associates supplementary instructions or error descriptions.  |
| `required`             | Establishes required status and native constraint validation. |
| `aria-required`        | Communicates required status to assistive technologies.       |
| `placeholder`          | Provides a temporary input hint within a control.             |

Placeholder text should not be used as a replacement for a persistent label because it may disappear during data entry and make the purpose of the field difficult to identify. Similarly, required fields should be distinguishable without relying exclusively on color or unexplained symbols. The native `required` attribute communicates required status and participates in native constraint validation, whereas `aria-required="true"` communicates the corresponding accessibility property without implementing validation behavior.

!!! example "Evaluating Labels, Instructions, and Form Groups"

    An online shopping application provides a checkout form containing a postal code field and a group of delivery method options.

    ```html
    <label for="postal-code">
      Postal code (required)
    </label>

    <p id="postal-hint">
      Enter a five-digit postal code.
    </p>

    <input type="text"
           id="postal-code"
           name="postal-code"
           autocomplete="postal-code"
           aria-describedby="postal-hint"
           required>

    <fieldset>
      <legend>Delivery method (required)</legend>

      <input type="radio"
             id="standard"
             name="delivery"
             value="standard"
             required>
      <label for="standard">Standard delivery</label>

      <input type="radio"
             id="express"
             name="delivery"
             value="express"
             required>
      <label for="express">Express delivery</label>
    </fieldset>
    ```

    The postal code field has a persistent label and an associated instruction, while the fieldset and legend establish a programmatically available relationship between the delivery options. The tester examines the visible presentation, underlying HTML, and accessibility tree to verify that each control has an appropriate accessible name and that its instructions, required status, and group relationships are available to assistive technologies. The tester also determines whether users can understand the input requirements before entering information rather than discovering them only after a validation failure. The five-digit postal code restriction represents an illustrative regional requirement and should be adapted to the countries supported by the application.

In addition to communicating the purpose of individual controls, accessible forms should support the programmatic identification of commonly requested personal information. WCAG 2.2 Success Criterion [1.3.5 Identify Input Purpose (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html) requires the purpose of input fields collecting information about the user to be programmatically determinable when the input purpose is defined by WCAG and the implemented technology supports its identification. In HTML, the `autocomplete` attribute provides a mechanism for identifying these input purposes, enabling browsers and assistive technologies to support features such as automatic completion and personalized presentation.

| Input purpose    | Example `autocomplete` value |
| ---------------- | ---------------------------- |
| Full name        | `name`                       |
| Given name       | `given-name`                 |
| Family name      | `family-name`                |
| Email address    | `email`                      |
| Telephone number | `tel`                        |
| Street address   | `street-address`             |
| Postal code      | `postal-code`                |
| Country name     | `country-name`               |
| Username         | `username`                   |
| Current password | `current-password`           |
| New password     | `new-password`               |

The applicable input purpose should correspond to the information requested by the field rather than merely its visual label or HTML input type. For example, `type="text"` identifies a general text input mechanism, while `autocomplete="given-name"` identifies the particular purpose of the requested information. Testers should inspect the configured input purposes and, where supported, evaluate the resulting automatic completion behavior.

The relationship between visible labels and accessible names is particularly important for users who operate controls through speech input. WCAG 2.2 Success Criterion [2.5.3 Label in Name (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html) requires the accessible name of a user interface component to contain the text presented in its visible label when that label includes text or images of text.

| Visible label | Accessible name      | Evaluation result |
| ------------- | -------------------- | ----------------- |
| Save changes  | Save changes         | Pass              |
| Save changes  | Save changes to cart | Pass              |
| Save changes  | Submit form          | Fail              |

Although the accessible name may contain additional descriptive information, retaining the visible label at the beginning of the accessible name is generally preferable because it supports predictable interaction through speech input. Testers should compare the visible label with the computed accessible name rather than inspect only the presence of an `aria-label` attribute. Practical evaluation through speech recognition and voice control technologies is examined in [Accessibility Testing with Other Assistive Technologies](#accessibility-testing-with-other-assistive-technologies).

Accessible forms must also provide appropriate feedback when entered information does not satisfy the applicable input requirements. WCAG 2.2 Success Criterion [3.3.1 Error Identification (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html) requires automatically detected input errors to be identified and described to users in text. WCAG 2.2 Success Criterion [3.3.3 Error Suggestion (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/error-suggestion.html) additionally requires suggestions for correcting detected input errors when such suggestions are known, unless providing them would compromise security or the purpose of the content. Identifying an error does not necessarily provide sufficient information for correcting it.

| Input error           | Error identification                 | Error suggestion                                    |
| --------------------- | ------------------------------------ | --------------------------------------------------- |
| Missing email address | Email address is required.           | Enter your email address.                           |
| Invalid email format  | Email address has an invalid format. | Enter an address such as `name@example.com`.        |
| Invalid postal code   | Postal code has an invalid format.   | Enter a five-digit postal code.                     |
| Insufficient password | Password is too short.               | Enter a password containing at least 12 characters. |
| Invalid date          | Delivery date is outside the range.  | Select a date within the available delivery period. |

The appropriate error information depends on the applicable validation rules and the information available to the application. A single message may satisfy both error identification and error suggestion requirements when it identifies the affected input and explains how to correct it. Visual indicators such as colored borders and icons can supplement textual error information but should not replace it. To ensure that this information is also accessible through assistive technologies, the application should maintain accurate programmatically available validation states and relationships between affected controls and their error information. The following mechanisms support the implementation of these requirements.

| Validation mechanism | Purpose                                                                 |
| -------------------- | ----------------------------------------------------------------------- |
| `aria-invalid`       | Communicates that an input control contains an invalid value.           |
| `aria-describedby`   | Associates an input control with relevant error information.            |
| `aria-errormessage`  | Identifies an error message associated with an invalid control.         |
| `aria-live`          | Supports announcements of dynamically updated information.              |
| `role="alert"`       | Identifies important information requiring prompt attention.            |
| `role="status"`      | Identifies advisory information that does not require urgent attention. |

These mechanisms should be selected according to the validation behavior and supported accessibility technologies. For example, associating an error message with a field through `aria-describedby` allows users to obtain the error information when returning to the field, while a live region can communicate newly displayed feedback without requiring focus to move to the message. Detailed evaluation of live regions and status announcements is examined in [Dynamic Content and Status Messages](#dynamic-content-and-status-messages).

!!! example "Evaluating Form Validation and Error Recovery"

    An online shopping application provides an account registration form that requires a valid email address. The form presents a persistent instruction and dynamically displays validation feedback when the submitted information does not satisfy the input requirements.

    ```html
    <form id="signup-form" novalidate>
      <label for="signup-email">
        Email address (required)
      </label>

      <p id="email-hint">
        Use an address you can access.
      </p>

      <input type="email"
             id="signup-email"
             name="email"
             autocomplete="email"
             aria-describedby="email-hint"
             required>

      <p id="email-error" aria-live="polite"></p>

      <button type="submit">
        Create account
      </button>

      <p id="signup-status" role="status"></p>
    </form>

    <script>
      const form = document.getElementById("signup-form");
      const email = document.getElementById("signup-email");
      const error = document.getElementById("email-error");
      const status = document.getElementById("signup-status");

      function validateEmail() {
        if (!email.validity.valid) {
          error.textContent = email.validity.valueMissing
            ? "Enter your email address."
            : "Enter an address such as name@example.com.";

          email.setAttribute("aria-invalid", "true");
          email.setAttribute(
            "aria-describedby",
            "email-hint email-error"
          );

          return false;
        }

        error.textContent = "";
        email.removeAttribute("aria-invalid");
        email.setAttribute(
          "aria-describedby",
          "email-hint"
        );

        return true;
      }

      form.addEventListener("submit", (event) => {
        event.preventDefault();
        status.textContent = "";

        if (!validateEmail()) {
          email.focus();
          return;
        }

        status.textContent =
          "Email validated. This demonstration does not create an account.";
      });

      email.addEventListener("input", () => {
        status.textContent = "";

        if (email.getAttribute("aria-invalid") === "true") {
          validateEmail();
        }
      });
    </script>
    ```

    The `novalidate` attribute suppresses automatic interactive browser validation during form submission, allowing the application to provide custom validation feedback while retaining access to native constraint validation properties. When an invalid value is detected, the application displays an error message, sets `aria-invalid`, associates the error information with the input control, and returns focus to the affected field. After a validation failure, subsequent input is evaluated until the value satisfies the applicable requirements. Once the value becomes valid, the error message and invalid state are removed while the original instruction remains associated with the control.

    The tester evaluates the form against the following expected conditions.

    | Evaluation condition         | Expected behavior                                       |
    | ---------------------------- | ------------------------------------------------------- |
    | Initial form presentation    | The label and input instruction are available.          |
    | Submission of an empty field | The missing value is identified and described.          |
    | Submission of invalid data   | The format error and correction guidance are available. |
    | Editing an invalid value     | The validation state remains consistent with the value. |
    | Correction of the error      | The error message and invalid state are removed.        |
    | Submission of a valid value  | The validation confirmation becomes available.          |

    Browser developer tools support inspection of the computed accessible name, description, required state, and invalid state, while screen reader testing verifies whether the relevant instructions, error messages, and confirmation are communicated appropriately. Particular attention should be given to repeated or unnecessary announcements when error information is both associated with a focused control and presented through a live region. This example demonstrates client-side validation and accessible feedback only. It does not create an account, verify ownership of the email address, or transmit information to a server.

The accessibility of validation feedback should be evaluated throughout the relevant application states rather than only after an unsuccessful submission. Forms may validate information during data entry, when focus leaves a field, after submission, or after receiving a response from an external service. Each applicable validation mechanism should provide understandable feedback without unnecessarily interrupting the user's current activity.

| Validation condition    | Accessibility consideration                                       |
| ----------------------- | ----------------------------------------------------------------- |
| Validation during input | Feedback does not unnecessarily interrupt ongoing data entry.     |
| Validation on blur      | Error information remains available when focus leaves the field.  |
| Submission validation   | Detected errors are identifiable and accessible for correction.   |
| Server-side validation  | Returned errors are communicated and associated appropriately.    |
| Multiple input errors   | Users can locate and correct all detected errors.                 |
| Error correction        | Resolved errors no longer expose outdated validation information. |

For forms containing multiple errors, an accessible error summary may help users identify affected fields and navigate directly to them. However, an error summary is one possible implementation mechanism rather than a universal WCAG requirement. Its suitability depends on the complexity of the form, the number of detected errors, and the available navigation mechanisms. Focus management during validation should preserve a meaningful and operable interaction sequence. Depending on the implementation, focus may move to an error summary, the first invalid field, or another appropriate location. The relevant focus management principles are examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management).

Some submission processes require additional safeguards because errors may have significant consequences for users. WCAG 2.2 Success Criterion [3.3.4 Error Prevention (Legal, Financial, Data) (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-legal-financial-data.html) applies to web pages that cause legal commitments or financial transactions, modify or delete user-controllable data in data storage systems, or submit user test responses. For applicable submissions, at least one of the specified safeguards must be available.

| Error prevention safeguard | Description                                                                 |
| -------------------------- | --------------------------------------------------------------------------- |
| Reversible submission      | The completed submission or action can be reversed.                         |
| Input verification         | Entered information is checked and errors can be corrected.                 |
| Review and confirmation    | Users can review, confirm, and correct information before final submission. |

These safeguards address different opportunities for preventing or recovering from consequential errors. The application is not necessarily required to implement all three mechanisms, provided that at least one applicable safeguard satisfies the requirement.

WCAG 2.2 Success Criterion [3.3.6 Error Prevention (All) (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/error-prevention-all.html) extends these error prevention requirements to web pages that require users to submit information. This broader requirement applies when Level AAA requirements are included in the evaluation scope.

!!! example "Evaluating Error Prevention Within a Checkout Process"

    An online shopping application provides an order review page before customers confirm a financial transaction. The review page presents the selected products, quantities, delivery address, payment information, and final payable amount. The tester introduces an incorrect delivery address and an unintended product quantity during checkout. After reaching the review page, the tester verifies that both errors can be identified and corrected before the final order is submitted. The tester also determines whether corrected information is reflected in the order review and whether the customer can return to the confirmation step without losing previously entered valid information. Merely providing a review page does not establish an effective safeguard if users cannot correct the information before completing the transaction.

Accessible submission processes should also avoid requiring users to repeatedly provide information that is already available within the same process. WCAG 2.2 Success Criterion [3.3.7 Redundant Entry (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html) requires information previously entered by or provided to the user that must be entered again within the same process to be automatically populated or available for selection. Exceptions apply when entering the information again is essential, when repetition is required to ensure the security of the content, or when the previously entered information is no longer valid.

!!! example "Evaluating Address Reuse Within Checkout"

    An online shopping application requires customers to provide both shipping and billing addresses. After entering the shipping address, customers can select an option indicating that the billing address is the same. The tester verifies that selecting this option makes the previously entered address available without requiring manual re-entry. The evaluation also examines whether the reused information remains correct when customers navigate between checkout steps, modify the shipping address, or choose to provide a different billing address. If customers are required to enter the same address again despite its availability within the current checkout process, the implementation may fail the Redundant Entry requirement unless an applicable exception exists.

Redundant Entry should be distinguished from Identify Input Purpose because the former concerns the reuse of information within a process, while the latter concerns the programmatic identification of the information requested by an input field. Although both requirements may support automatic completion, satisfying one does not necessarily establish satisfaction of the other.

Authentication introduces additional accessibility considerations because users may be required to remember information, transcribe values, solve challenges, or perform other cognitive tasks before gaining access to application functionality. WCAG 2.2 Success Criterion [3.3.8 Accessible Authentication (Minimum) (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html) requires that a cognitive function test is not required for any step in an authentication process unless an applicable alternative, assistance mechanism, or permitted exception is available.

| Authentication condition | Description                                                                  |
| ------------------------ | ---------------------------------------------------------------------------- |
| Alternative method       | Provides an authentication method without a cognitive function test.         |
| Assistance mechanism     | Assists users in completing the required cognitive function test.            |
| Object recognition       | Requires recognition of objects.                                             |
| Personal content         | Requires identification of non-text content previously provided by the user. |

The assistance mechanism may include support for password managers, automatic completion, or copying and pasting authentication information. Object recognition and personal content recognition represent permitted exceptions under the minimum requirement rather than universally accessible authentication mechanisms. WCAG 2.2 Success Criterion [3.3.9 Accessible Authentication (Enhanced) (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-enhanced.html) establishes a more restrictive requirement by retaining the alternative method and assistance mechanism conditions without the object recognition and personal content exceptions.

!!! example "Evaluating an Account Authentication Process"

    An online shopping application requires customers to authenticate using an email address, password, and verification code. The tester examines whether the authentication fields support appropriate automatic completion mechanisms, whether passwords can be entered through a password manager, and whether verification codes can be copied and pasted into the relevant controls. If the application prevents pasting a verification code and provides no alternative or assistance mechanism, users may be required to manually transcribe the code. The tester evaluates whether this introduces a cognitive function test that fails the applicable Accessible Authentication requirement. Where CAPTCHA mechanisms are included in the authentication process, the evaluation should consider both the applicable authentication requirements and the non-text content requirements examined in [Text Alternatives and Non-Text Content](#text-alternatives-and-non-text-content).

Automated checks can detect certain missing labels, accessible names, and invalid ARIA attributes. However, evaluating whether instructions are understandable, validation feedback supports recovery, and submission safeguards operate effectively requires direct interaction, including assistive technology testing where appropriate. The test design techniques examined in [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation) can support the selection of representative input conditions, validation rules, application states, and complete form interaction sequences.

| Test design technique    | Application to accessible form evaluation                                   |
| ------------------------ | --------------------------------------------------------------------------- |
| Equivalence partitioning | Select representative valid, invalid, and missing input values.             |
| Boundary value analysis  | Evaluate feedback around applicable input length or value limits.           |
| Decision table testing   | Evaluate feedback for combinations of input conditions and rules.           |
| State transition testing | Evaluate changes between initial, invalid, corrected, and submitted states. |
| Use case testing         | Evaluate complete data entry, correction, and submission processes.         |
| Checklist-based testing  | Evaluate applicable form accessibility requirements systematically.         |

These techniques support the selection of evaluation conditions but do not independently establish accessibility. For example, boundary value analysis may identify representative values around a password length restriction, while accessibility evaluation determines whether the resulting validation feedback is understandable, programmatically available, and sufficient for correcting the error. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect       | Accessibility check                                                                                   |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| Labels and instructions | Verify that input purposes and requirements are understandable.                                       |
| Form relationships      | Verify that labels, instructions, and groups are appropriately associated.                            |
| Required fields         | Verify that required status is visually and programmatically communicated.                            |
| Input purpose           | Verify that applicable personal information purposes are identifiable.                                |
| Label in Name           | Verify that accessible names contain the corresponding visible text labels.                           |
| Error identification    | Verify that detected input errors are identified and described in text.                               |
| Error suggestions       | Verify that applicable correction guidance is available.                                              |
| Validation states       | Verify that error messages and accessibility properties remain accurate.                              |
| Error recovery          | Verify that users can locate and correct detected input errors.                                       |
| Error prevention        | Verify that applicable submission safeguards operate effectively.                                     |
| Redundant entry         | Verify that previously supplied information can be reused where required.                             |
| Authentication          | Verify that applicable cognitive function tests have permitted alternatives or assistance mechanisms. |
| Form completion         | Verify that the complete form can be operated through supported interaction mechanisms.               |

When documenting accessibility failures, testers should identify the applicable success criterion, affected form or input control, entered values or relevant validation conditions, triggering interaction, and expected and actual behavior. Evidence may include visible instructions, validation messages, computed accessibility properties, focus transitions, or assistive technology output. Sensitive information such as actual passwords, payment details, and authentication codes should not be included in test evidence. Accessible forms depend not only on the availability of labels, instructions, and error information but also on how changes in application state are communicated to users. Validation messages, submission confirmations, loading indicators, and other dynamically updated information may appear without a page reload or focus movement. Accessibility evaluation therefore extends to the programmatic communication of dynamic content and status messages.

## Dynamic Content and Status Messages

**Dynamic content** refers to information and interface elements that change in response to user interaction, application events, or external processes without necessarily reloading the entire page. Accessibility evaluation examines whether users can perceive relevant changes, understand their significance, and continue interacting with the application without losing their current interaction context. The appropriate accessibility treatment depends on the purpose and significance of the change, as not every dynamic update requires an immediate announcement through assistive technologies.

| Dynamic content category | Example                                    | Accessibility consideration                                |
| ------------------------ | ------------------------------------------ | ---------------------------------------------------------- |
| Status feedback          | Product added to the shopping cart.        | Communicate the outcome of an action.                      |
| Progress information     | Order information is being processed.      | Communicate the progress or waiting state of an activity.  |
| Validation feedback      | An entered email address is invalid.       | Communicate detected errors and relevant guidance.         |
| Content updates          | Product search results have changed.       | Make relevant updated information available.               |
| Component state changes  | A delivery information panel has expanded. | Expose the current state of the component.                 |
| Context changes          | An order review dialog has opened.         | Establish an understandable interaction context.           |
| Notifications            | A product is no longer available.          | Communicate relevant information with appropriate urgency. |

These categories describe different purposes of dynamic updates rather than mutually exclusive content types, since a single application event may change displayed information, component states, and status messages. WCAG 2.2 Success Criterion [4.1.3 Status Messages (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html) specifically addresses **status messages**, which communicate the success or results of an action, the waiting state or progress of a process, or the existence of errors without introducing a change of context. When implemented using markup languages, such messages must be programmatically determinable through roles or properties so that assistive technologies can present them without receiving focus. A shopping cart confirmation can therefore be communicated without moving focus, whereas opening a modal dialog establishes a new interaction context that may require the mechanisms examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management). Changes to component names, roles, states, and values must also remain programmatically available in accordance with [4.1.2 Name, Role, Value (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html), as examined in [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components).

In web applications, **ARIA live regions** provide a mechanism for communicating dynamically updated information to assistive technologies without requiring users to navigate directly to the updated content. Their properties influence whether changes are announced, their relative urgency, and which portions of the updated content are communicated.

| ARIA live region property | Value       | Purpose                                                       |
| ------------------------- | ----------- | ------------------------------------------------------------- |
| `aria-live`               | `off`       | Does not request announcements unless focus is in the region. |
| `aria-live`               | `polite`    | Requests announcements at an appropriate opportunity.         |
| `aria-live`               | `assertive` | Requests announcements with higher priority.                  |
| `aria-atomic`             | `true`      | Requests presentation of the entire live region.              |
| `aria-atomic`             | `false`     | Allows presentation of the relevant changed content.          |
| `aria-relevant`           | `additions` | Identifies added content as relevant for announcement.        |
| `aria-relevant`           | `removals`  | Identifies removed content as relevant for announcement.      |
| `aria-relevant`           | `text`      | Identifies text changes as relevant for announcement.         |
| `aria-relevant`           | `all`       | Identifies additions, removals, and text changes.             |
| `aria-busy`               | `true`      | Indicates that updates to the region are in progress.         |
| `aria-busy`               | `false`     | Indicates that the region is no longer being updated.         |

The actual presentation of live region updates depends on the browser, assistive technology, user settings, and timing of application changes. Because assertive announcements may interrupt ongoing speech while polite announcements generally wait for an appropriate opportunity, higher priority announcements should be reserved for information requiring prompt attention. In addition to explicitly defined live region properties, ARIA provides semantic roles that convey the purpose of dynamic information and, where applicable, establish implicit announcement behavior.

| ARIA role     | Typical application                              | Implicit live region behavior |
| ------------- | ------------------------------------------------ | ----------------------------- |
| `status`      | Advisory messages and action confirmations.      | `polite`                      |
| `alert`       | Important messages requiring prompt attention.   | `assertive`                   |
| `log`         | Sequentially added messages or activity records. | `polite`                      |
| `timer`       | Elapsed or remaining time information.           | `off`                         |
| `progressbar` | Progress of an ongoing operation.                | No implicit live region.      |

Semantic roles should be selected according to the purpose of the information rather than merely the desired announcement behavior. Once an appropriate role or live region property has been selected, its effectiveness also depends on when the region becomes available. Establishing the region before inserting the content intended for announcement generally supports more consistent behavior than creating the region and its populated content simultaneously. Testers should therefore examine both the accessibility properties and the sequence in which the application creates, updates, hides, or removes the relevant content.

!!! example "Evaluating a Shopping Cart Status Message"

    An online shopping application allows customers to add products to their shopping cart without leaving the product catalog, updating the cart quantity and displaying a confirmation after each addition. The following implementation isolates this client-side feedback mechanism without implementing persistent storage or server communication.

    ```html
    <button type="button" id="add-product">
      Add to cart
    </button>

    <p>
      Cart quantity:
      <span id="cart-quantity">0</span>
    </p>

    <p id="cart-status" role="status"></p>

    <script>
      const button = document.getElementById("add-product");
      const quantity = document.getElementById("cart-quantity");
      const status = document.getElementById("cart-status");

      let itemCount = 0;

      button.addEventListener("click", () => {
        itemCount++;

        quantity.textContent = itemCount;

        status.textContent =
          `Product added to cart. Cart quantity: ${itemCount}.`;
      });
    </script>
    ```

    By activating the button through supported interaction mechanisms, the tester verifies that the visible cart quantity and confirmation message are updated consistently and that the existing `status` region communicates the outcome without moving keyboard focus unnecessarily. Without an accessible mechanism for communicating the visible feedback, users may be unaware that the action has succeeded, whereas exposing both the quantity indicator and the confirmation as separate live regions may produce redundant announcements.

The completeness of announced information is another important consideration because a dynamically updated value may be technically available to assistive technologies but difficult to interpret without its surrounding context. The `aria-atomic` property can support the presentation of a complete message when announcing only the changed portion would be insufficient.

!!! example "Evaluating Dynamic Search Result Information"

    An online shopping application presents its product result count through a live region that is updated whenever customers enter search terms or modify filtering options.

    ```html
    <p id="search-status"
       aria-live="polite"
       aria-atomic="true">
      <span id="result-count">24</span> products found.
    </p>
    ```

    When filtering reduces the number of matching products from 24 to 8, the application updates `result-count`, while `aria-atomic="true"` requests presentation of the complete message rather than the numerical value alone. The following conditions provide representative values for evaluating this behavior.

    | Application condition | Expected status information |
    | --------------------- | --------------------------- |
    | Initial result count  | 24 products found.          |
    | Filter applied        | 8 products found.           |
    | No matching products  | 0 products found.           |
    | Filter removed        | 24 products found.          |

    The tester verifies that the initial result count is accessible and that subsequent updates are communicated with sufficient context while users remain able to interact with the search and filtering controls. The initial content does not necessarily require an automatic announcement, and the exact wording and timing of subsequent announcements may vary across assistive technologies. Evaluation should therefore focus on whether the relevant information is communicated rather than require an identical spoken announcement.

Dynamic updates may also occur while the application retrieves information, processes a request, or performs an operation that requires additional time. When waiting states, progress, and operation outcomes are presented visually, their relevant information should also be available through accessible mechanisms. Progress information may be represented through native HTML elements such as `<progress>` or through custom components exposing the `progressbar` role and applicable accessibility properties.

| Progress property   | Purpose                                            |
| ------------------- | -------------------------------------------------- |
| Accessible name     | Identifies the operation being performed.          |
| Minimum value       | Identifies the beginning of the progress range.    |
| Maximum value       | Identifies the end of the progress range.          |
| Current value       | Communicates the current progress when measurable. |
| Indeterminate state | Indicates that the current progress is unknown.    |

For custom progress indicators, `aria-valuemin`, `aria-valuemax`, and `aria-valuenow` can communicate measurable progress, while `aria-valuetext` can provide a more meaningful textual representation where necessary. An indeterminate progress indicator should omit `aria-valuenow` when the actual progress cannot be determined. As the progress indicator itself does not necessarily announce changes in its value, an appropriate live region or another suitable mechanism may be needed when progress updates constitute status messages. The frequency of announcements should reflect the duration and significance of the operation without unnecessarily interrupting other information.

!!! example "Evaluating File Upload Progress"

    An online shopping application allows customers to upload an image when submitting a product return request. The application displays a progress indicator and communicates significant changes in the upload process through a status region.

    ```html
    <label for="upload-progress">
      Image upload progress
    </label>

    <progress id="upload-progress"
              value="0"
              max="100">
      0%
    </progress>

    <p id="upload-status" role="status"></p>
    ```

    The tester evaluates the native progress element and the status region together to determine whether the measurable progress and significant upload events are communicated under the following conditions.

    | Application condition | Expected accessibility information                         |
    | --------------------- | ---------------------------------------------------------- |
    | Upload started        | The user can identify that the upload is in progress.      |
    | Upload progressing    | The current progress is programmatically available.        |
    | Upload completed      | Successful completion is communicated.                     |
    | Upload failed         | The failure and applicable recovery options are available. |

    For each condition, the communicated information should correspond to the actual operation, with completion or failure conveyed without requiring users to locate the progress indicator manually. Where cancellation or retry controls are provided, the evaluation should also cover their availability and operation in the relevant states.

Dynamic content evaluation should also consider how multiple updates interact, particularly in applications that retrieve information asynchronously. Although individual updates may expose appropriate accessibility properties, their combined behavior can produce incomplete, repeated, outdated, or unnecessarily disruptive announcements.

| Dynamic update condition | Accessibility consideration                                        |
| ------------------------ | ------------------------------------------------------------------ |
| Repeated actions         | Relevant feedback remains available for subsequent actions.        |
| Rapid updates            | Announcements do not unnecessarily interrupt user activity.        |
| Simultaneous updates     | Related information is communicated without excessive repetition.  |
| Delayed responses        | Feedback corresponds to the relevant action and current state.     |
| Content replacement      | Updated information does not leave outdated accessibility data.    |
| Content removal          | Significant changes remain understandable to the user.             |
| Operation failure        | Failure information and applicable recovery options are available. |

The `aria-busy` property can indicate that a region is undergoing multiple updates and that its content is not yet complete, allowing assistive technologies to defer announcements until the update has finished. However, this property does not manage application requests, prevent outdated responses, or independently provide a loading announcement. The application must maintain consistent content and accessibility information throughout the operation.

!!! example "Evaluating Overlapping Search Requests"

    When customers rapidly modify product filters, the application may initiate multiple requests whose responses arrive at different times. The tester applies several filters in succession and verifies that the displayed products, result count, and announced status information correspond to the most recently selected filtering conditions rather than an outdated response. If the application uses `aria-busy` while updating the results region, the tester also verifies that the property reflects the actual update state and does not prevent relevant information from being communicated after processing has completed.

Representative application states and interaction sequences can be selected using the techniques examined in [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation). State transition testing supports evaluation of waiting, processing, completion, failure, and recovery states, while exploratory testing helps reveal unexpected behavior during rapid interactions and overlapping updates. Browser developer tools and browser automation can then be used to inspect accessibility properties and verify expected changes, with automated analyzers supporting the detection of certain invalid ARIA implementations. However, actual assistive technology interaction remains necessary to assess the timing and contextual adequacy of announcements. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect      | Accessibility check                                                           |
| ---------------------- | ----------------------------------------------------------------------------- |
| Status availability    | Verify that applicable status messages are programmatically available.        |
| Announcement behavior  | Verify that relevant updates are communicated without requiring focus.        |
| Announcement priority  | Verify that announcement urgency corresponds to the information.              |
| Message completeness   | Verify that communicated information contains sufficient context.             |
| Progress information   | Verify that progress and waiting states are accurately represented.           |
| Update consistency     | Verify that accessibility information reflects the current application state. |
| Repeated updates       | Verify that relevant subsequent changes are communicated appropriately.       |
| Announcement frequency | Verify that updates do not introduce unnecessary repetition or interruption.  |
| Interaction continuity | Verify that dynamic updates preserve an appropriate interaction context.      |

Accessibility failure documentation should identify the applicable success criterion, triggering interaction, initial and resulting application states, expected status information, and actual accessibility behavior. Since announcement behavior may differ across supported environments, evidence such as document changes, computed accessibility properties, screen reader output, and application event sequences should be recorded together with the browser, assistive technology, and relevant configuration. Having examined how dynamic changes are communicated while preserving interaction context, we can extend the evaluation to automatically changing content and time-dependent interactions, where accessibility also depends on the user’s ability to control presentation and timing.

## Motion, Animation, and Time Limits

**Motion, animation, and time limits** influence whether users can perceive information, maintain attention, and complete interactions at an appropriate pace. Moving or flashing content may cause distraction, trigger vestibular symptoms, or introduce risks for people with photosensitive epilepsy, while restrictions on available time may prevent users from completing tasks. Accessibility evaluation therefore examines the characteristics of dynamic presentation and the available control mechanisms according to how movement or time restrictions are introduced and how they affect interaction.

| Evaluation area       | Description                                                               |
| --------------------- | ------------------------------------------------------------------------- |
| Automatic movement    | Content that moves, blinks, or scrolls without user interaction.          |
| Automatic updates     | Information that changes automatically while users interact with content. |
| Interaction animation | Motion animation triggered by an action performed by the user.            |
| Flashing content      | Rapid changes in luminance or color that may introduce health risks.      |
| Time limits           | Restrictions on the time available to perceive information or act.        |
| Inactivity timeouts   | Restrictions triggered by a period without user activity.                 |

These evaluation areas address distinct concerns even when they occur within the same component, such as an automatically rotating product carousel that combines movement, automatic updates, and limited viewing time. For automatic presentation, WCAG 2.2 Success Criterion [2.2.2 Pause, Stop, Hide (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html) establishes requirements for automatically moving, blinking, scrolling, and updating information presented alongside other content. The requirements apply when the relevant content is presented in parallel with other content, unless the movement or updating behavior is essential to the activity.

| Content characteristic | Applicability condition                                           | Required control mechanism                          |
| ---------------------- | ----------------------------------------------------------------- | --------------------------------------------------- |
| Moving content         | Starts automatically and continues for more than five seconds.    | Pause, stop, or hide the movement.                  |
| Blinking content       | Starts automatically and continues for more than five seconds.    | Pause, stop, or hide the blinking.                  |
| Scrolling content      | Starts automatically and continues for more than five seconds.    | Pause, stop, or hide the scrolling.                 |
| Updating information   | Starts updating automatically, regardless of the update duration. | Pause, stop, hide, or control the update frequency. |

Evaluation must account for the different applicability conditions in the table, particularly the absence of a minimum duration for automatic updates. Rather than merely confirming that a control exists, testers should determine whether users can locate and operate it through supported input mechanisms and whether it produces the intended effect.

!!! example "Evaluating an Automatically Rotating Product Carousel"

    An online shopping application displays promotional products within a carousel that automatically changes the displayed item every four seconds. The carousel continues rotating while customers browse other content on the page and provides a control for pausing and resuming its automatic rotation.

    | Interaction condition  | Expected behavior                                     |
    | ---------------------- | ----------------------------------------------------- |
    | Initial presentation   | The carousel rotates automatically.                   |
    | Activate Pause         | Automatic rotation stops.                             |
    | Wait for eight seconds | The displayed item remains unchanged.                 |
    | Activate Next          | The next item is displayed without resuming rotation. |
    | Activate Resume        | Automatic rotation resumes.                           |

    The tester evaluates whether the pause control is accessible through keyboard and pointer interaction, whether its accessible name communicates the available action, and whether automatic rotation remains paused until the user chooses to resume it. Although each promotional item is displayed for only four seconds, the continuous automatic rotation lasts longer than five seconds and may therefore fall within the scope of the Pause, Stop, Hide requirement.

Automatically updating information requires similar evaluation, although the appropriate control mechanism may involve controlling the frequency of updates rather than stopping them entirely. For example, an application displaying live product availability may allow users to disable automatic updates and retrieve current information manually. The communication of these updates through assistive technologies is examined separately in [Dynamic Content and Status Messages](#dynamic-content-and-status-messages).

While automatic movement concerns content that changes without user interaction, **interaction animation** refers to motion animation triggered by actions such as selecting a control, opening a panel, navigating between views, or scrolling through content. Such effects may cause discomfort for users with vestibular disorders, particularly when they involve large movements, changes in scale, or simulated depth. To address this concern, WCAG 2.2 Success Criterion [2.3.3 Animation from Interactions (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html) requires motion animation triggered by interaction to be disableable unless the animation is essential to the functionality or information being conveyed.

| Animation mechanism | Example                                                   |
| ------------------- | --------------------------------------------------------- |
| Translation         | A panel slides into or out of the visible area.           |
| Scaling             | An interface component enlarges during activation.        |
| Rotation            | A component rotates when its state changes.               |
| Parallax scrolling  | Content layers move at different speeds during scrolling. |
| Animated navigation | Content moves across the viewport when switching views.   |

One mechanism for accommodating users who prefer reduced motion is the CSS `prefers-reduced-motion` media query, which enables applications to adapt their presentation according to the user's configured motion preference. Applications may also provide their own controls for disabling nonessential motion animation.

!!! example "Evaluating Reduced Motion Within a Delivery Information Panel"

    An online shopping application displays a delivery information panel using a sliding transition. The implementation uses the `prefers-reduced-motion` media query to disable the transition when the user requests reduced motion.

    ```css
    .panel {
      transform: translateX(100%);
      transition: transform 300ms ease;
    }

    .panel.is-open {
      transform: translateX(0);
    }

    @media (prefers-reduced-motion: reduce) {
      .panel {
        transition: none;
      }
    }
    ```

    The tester evaluates opening and closing the panel under both motion preference conditions, using browser developer tools for preliminary emulation and operating system accessibility settings to verify behavior in the supported environment.

    | Motion preference | Expected presentation                            |
    | ----------------- | ------------------------------------------------ |
    | `no-preference`   | The panel opens and closes with a transition.    |
    | `reduce`          | The panel changes position without a transition. |

    In both conditions, the panel must remain functional and preserve appropriate focus management. The CSS demonstrates motion adaptation only, so the tester must separately verify that closed panel content is unavailable to keyboard users and assistive technologies where appropriate.

The presence of a `prefers-reduced-motion` media query does not independently establish satisfaction of the Animation from Interactions requirement, as motion effects implemented through JavaScript, CSS animations, or external interface libraries may remain active. Although this criterion applies at Level AAA, accommodating reduced motion preferences may also be an explicit product accessibility requirement for applications targeting Level AA. Beyond the accessibility barriers associated with ordinary movement and animation, **flashing content** introduces additional health risks because particular patterns of rapid luminance or color changes may trigger seizures in people with photosensitive epilepsy. WCAG 2.2 addresses these risks through two success criteria.

| WCAG success criterion                                                                                                      | Level | Evaluation requirement                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------ |
| [2.3.1 Three Flashes or Below Threshold](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html) | A     | No more than three flashes in any one-second period unless below the general flash and red flash thresholds. |
| [2.3.2 Three Flashes](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes.html)                                       | AAA   | No more than three flashes in any one-second period.                                                         |

Flashing should be distinguished from blinking and ordinary animation because its evaluation depends on characteristics such as the frequency, luminance changes, color changes, and affected visual area. Content may therefore satisfy the Pause, Stop, Hide requirement while still failing an applicable flashing requirement. Potentially problematic flashing may occur within animated advertisements, promotional effects, video content, animated images, or rapidly changing visual indicators. Testers should use implementation inspection and appropriate flash analysis tools rather than deliberately expose themselves or other participants to potentially hazardous content. The [Photosensitive Epilepsy Analysis Tool (PEAT)](https://trace.umd.edu/peat/) provides one example of a tool designed to support the analysis of flashing content.

!!! example "Evaluating a Flashing Promotional Effect"

    An online shopping application displays an animated promotional banner containing rapid changes between bright and dark visual states. The tester identifies the animation as requiring further investigation and obtains the relevant implementation or recorded content for analysis using an appropriate flash analysis tool. Analysis of the recorded content determines whether the flashing characteristics satisfy the applicable WCAG requirements. Providing a control for stopping the animation does not independently establish accessibility because users may already be exposed to the flashing content before they can activate the control.

In addition to controlling movement and animation, accessible applications should accommodate users who require more time to perceive information, enter data, make decisions, or operate interactive components. To accommodate these needs, WCAG 2.2 Success Criterion [2.2.1 Timing Adjustable (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html) establishes requirements for time limits imposed by content. For each applicable time limit, at least one of the specified adjustment mechanisms or exceptions must be satisfied.

| Timing condition    | Requirement or exception                                                                                                                               |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Turn off            | Users can disable the time limit before encountering it.                                                                                               |
| Adjust              | Users can adjust the limit beforehand over a wide range of at least ten times its default value.                                                       |
| Extend              | Users receive a warning before expiration, have at least 20 seconds to extend the limit through a simple action, and can extend it at least ten times. |
| Real-time exception | The time limit is required by a real-time event and no alternative is possible.                                                                        |
| Essential exception | Extending the time limit would invalidate the activity.                                                                                                |
| 20-hour exception   | The time limit is longer than 20 hours.                                                                                                                |

Time restrictions may be introduced through client-side scripts, server-side session management, authentication mechanisms, or external services. The evaluation should therefore establish whether the adjustment mechanism affects the actual time restriction rather than merely changing a displayed countdown.

!!! example "Evaluating Session Extension Within a Checkout Process"

    An online shopping application expires an inactive checkout session after 15 minutes. To accommodate users who require additional time, the application displays a session expiration warning 60 seconds before the session ends and provides an Extend session control. These durations are illustrative application requirements rather than durations prescribed by WCAG, and the example assumes that extending the session preserves previously entered checkout information.

    | Evaluation condition      | Expected behavior                                              |
    | ------------------------- | -------------------------------------------------------------- |
    | Warning presentation      | The warning becomes available before session expiration.       |
    | Warning duration          | At least 20 seconds are available to request an extension.     |
    | Session extension         | Activating the control extends the actual session.             |
    | Continued interaction     | Previously entered checkout information remains available.     |
    | Repeated extensions       | The time limit can be extended at least ten times.             |
    | Expiration without action | The session expires according to the established requirements. |

    The tester examines whether the warning is visually and programmatically available, whether the extension control can be operated through supported interaction mechanisms, and whether activating it prevents the actual session from expiring at its original deadline. Where the warning introduces a dialog or status message, the corresponding focus management and dynamic content requirements should also be evaluated.

Time restrictions can also affect accessibility when they result in unexpected loss of information or interrupt an activity that users intend to continue. WCAG 2.2 establishes additional Level AAA requirements addressing timing, interruptions, reauthentication, and inactivity timeouts.

| WCAG success criterion                                                                        | Evaluation requirement                                                                                                                   |
| --------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| [2.2.3 No Timing](https://www.w3.org/WAI/WCAG22/Understanding/no-timing.html)                 | Timing is not an essential part of the activity except for noninteractive synchronized media and real-time events.                       |
| [2.2.4 Interruptions](https://www.w3.org/WAI/WCAG22/Understanding/interruptions.html)         | Users can postpone or suppress interruptions except in emergencies.                                                                      |
| [2.2.5 Re-authenticating](https://www.w3.org/WAI/WCAG22/Understanding/re-authenticating.html) | After reauthentication, users can continue the activity without losing data.                                                             |
| [2.2.6 Timeouts](https://www.w3.org/WAI/WCAG22/Understanding/timeouts.html)                   | Users are warned about the inactivity duration that could cause data loss unless data is preserved for more than 20 hours of inactivity. |

These requirements address distinct aspects of time-dependent interaction. Providing a session extension mechanism may satisfy the applicable Timing Adjustable requirement without necessarily establishing that users can recover their work after session expiration or that they have received sufficient information about inactivity restrictions.

!!! example "Evaluating Inactivity Timeouts and Reauthentication"

    An online shopping application allows authenticated customers to prepare a product return request containing a description of the problem, selected return options, and supporting information. The application informs customers that their session expires after 20 minutes of inactivity. Before allowing the session to expire under controlled test conditions, the tester verifies whether the inactivity duration was communicated sufficiently in advance to prevent unexpected data loss, as a warning immediately before expiration may allow an extension without satisfying this separate requirement. After entering representative information, allowing the session to expire, and completing reauthentication, the tester verifies whether the previously entered information remains available and the return request can be continued without unnecessary repetition.

The evaluation of time-dependent accessibility requirements should account for the relationship between displayed timing information and actual application behavior. Browser automation tools can support repeatable testing of countdowns, warning presentation, and extension controls, while configurable test environments may allow inactivity periods to be shortened to reduce execution time. However, shortened or simulated timing conditions must preserve the relevant application behavior and should not be treated as evidence of actual production timing without appropriate verification. The techniques examined in [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation) can support the selection of representative motion conditions, timing boundaries, and application state transitions.

| Test design technique    | Application to motion and timing evaluation                                                |
| ------------------------ | ------------------------------------------------------------------------------------------ |
| Equivalence partitioning | Select representative automatic, interaction-triggered, and static content.                |
| Boundary value analysis  | Evaluate boundaries such as the minimum 20-second extension opportunity.                   |
| Decision table testing   | Evaluate combinations of motion preferences and application settings.                      |
| State transition testing | Evaluate transitions between active, paused, resumed, expired, and reauthenticated states. |
| Use case testing         | Evaluate complete processes involving time restrictions and session recovery.              |
| Checklist-based testing  | Evaluate applicable motion, flashing, and timing requirements systematically.              |

The evaluation of motion, animation, and time limits combines manual interaction testing, implementation inspection, controlled timing measurements, browser automation, and specialized analysis where necessary. Browser developer tools can support the inspection of CSS transitions, animation properties, reduced motion preferences, and client-side timing mechanisms, while assistive technology testing can establish whether relevant warnings and controls are communicated appropriately. When evaluating time extension mechanisms, testers should verify that extending the time limit changes the actual time restriction rather than merely dismissing its warning. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect      | Accessibility check                                                                   |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Automatic movement     | Verify that applicable moving, blinking, or scrolling content is controllable.        |
| Automatic updates      | Verify that applicable updates can be controlled through available mechanisms.        |
| Interaction animation  | Verify that nonessential motion animation can be disabled where required.             |
| Reduced motion         | Verify that supported motion preferences are respected without loss of functionality. |
| Flashing content       | Verify that flashing satisfies the applicable frequency and threshold requirements.   |
| Time adjustment        | Verify that applicable time limits can be disabled, adjusted, or extended.            |
| Expiration warnings    | Verify that warnings and extension controls are accessible and timely.                |
| Session extension      | Verify that extension mechanisms affect the actual time restriction.                  |
| Interruptions          | Verify that interruptions can be postponed or suppressed where required.              |
| Reauthentication       | Verify that activities can continue without data loss where required.                 |
| Inactivity information | Verify that applicable inactivity durations and potential data loss are communicated. |

When documenting accessibility failures, testers should identify the applicable success criterion, affected content or functionality, triggering conditions, and expected and actual behavior. Depending on the failure, additional evidence may include measured durations, animation properties, motion preference settings, flash analysis results, session expiration conditions, or application state transitions. Timing measurements should distinguish between the configured duration, displayed countdown, and actual application behavior. When changing presentation involves multimedia, evaluation must also consider access to auditory and visual information through captions, transcripts, audio descriptions, and accessible playback controls.

## Audio and Video Accessibility

**Audio and video accessibility** concerns the ability of users to perceive, understand, and operate multimedia content regardless of their sensory abilities or interaction mechanisms. Audio may convey information unavailable to users who cannot hear it, while video may communicate essential visual information unavailable to users with visual impairments. Accessibility evaluation therefore considers both equivalent representations of media information and the accessibility of playback controls, with applicable requirements determined by the auditory and visual characteristics of the media and whether it is prerecorded or live.

| Media category                 | Description                                                      | Example                        |
| ------------------------------ | ---------------------------------------------------------------- | ------------------------------ |
| Prerecorded audio              | Previously recorded auditory content without synchronized video. | Audio product explanation.     |
| Prerecorded video              | Previously recorded visual content without synchronized audio.   | Silent product demonstration.  |
| Prerecorded synchronized media | Previously recorded content combining audio and video.           | Product installation tutorial. |
| Live audio                     | Auditory content transmitted as an event occurs.                 | Live audio presentation.       |
| Live synchronized media        | Audio and video transmitted together as an event occurs.         | Live product demonstration.    |

The sensory characteristics of each media category determine which accessibility mechanisms are appropriate. These mechanisms serve complementary purposes and are not necessarily interchangeable, since access to a textual alternative outside playback differs from synchronized access to information during playback.

| Accessibility mechanism | Purpose                                                                 |
| ----------------------- | ----------------------------------------------------------------------- |
| Transcript              | Provides a textual representation of relevant media information.        |
| Captions                | Present synchronized textual representations of auditory information.   |
| Audio description       | Communicates relevant visual information through additional narration.  |
| Media alternative       | Provides an equivalent representation of the information in the media.  |
| Sign language           | Provides auditory information through sign language interpretation.     |
| Accessible media player | Enables users to operate playback and available accessibility features. |

WCAG 2.2 Success Criterion [1.2.1 Audio-only and Video-only (Prerecorded) (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-and-video-only-prerecorded.html) establishes requirements for prerecorded media containing only auditory or visual information, except when the media is an alternative for text and is clearly identified as such.

| Media category         | Required accessibility mechanism                              |
| ---------------------- | ------------------------------------------------------------- |
| Prerecorded audio-only | An alternative presenting equivalent information.             |
| Prerecorded video-only | An equivalent media alternative or an equivalent audio track. |

For prerecorded audio, a transcript should communicate the relevant spoken information and meaningful non-speech sounds. For prerecorded video without audio, the alternative should describe relevant visual information, actions, events, and their sequence when necessary to understand the content.

!!! example "Evaluating a Prerecorded Product Demonstration"

    An online shopping application provides a silent video demonstrating the components, assembly sequence, and final configuration of a product. To make these instructions available without viewing the video, the application provides a textual alternative describing the orientation of individual components and the order in which they should be connected. The tester compares both representations to determine whether all information necessary to complete the assembly is available. A description stating only that the video demonstrates product assembly would be insufficient because it does not communicate the actual instructions.

For synchronized media containing auditory and visual information, **captions** provide a textual representation of relevant audio content synchronized with the corresponding presentation. Unlike subtitles intended primarily to translate spoken dialogue, accessibility captions should also communicate meaningful non-speech sounds and identify speakers when necessary to understand the content. WCAG 2.2 Success Criterion [1.2.2 Captions (Prerecorded) (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html) requires captions for prerecorded audio content in synchronized media, except when the media is an alternative for text and is clearly identified as such. WCAG 2.2 Success Criterion [1.2.4 Captions (Live) (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/captions-live.html) extends caption requirements to live audio content in synchronized media. Caption evaluation should consider the quality and usability of the provided information rather than merely establish whether a caption track exists.

| Caption characteristic | Accessibility consideration                                             |
| ---------------------- | ----------------------------------------------------------------------- |
| Accuracy               | Captions correctly represent the communicated auditory information.     |
| Completeness           | Relevant speech and meaningful non-speech sounds are included.          |
| Synchronization        | Captions correspond to the appropriate moments during playback.         |
| Speaker identification | Speakers are distinguishable when their identity is relevant.           |
| Readability            | Captions can be read under the supported presentation conditions.       |
| Placement              | Captions do not unnecessarily obscure essential visual information.     |
| Availability           | Captions remain available throughout the applicable media presentation. |

Captions may be permanently embedded within the video as open captions or provided through a separate track that users can enable and disable as closed captions. Both approaches can satisfy applicable caption requirements when the presented information is equivalent and accessible. For closed captions, the HTML `<track>` element associates timed text resources with media elements, commonly using the Web Video Text Tracks Format (WebVTT) to represent captions, subtitles, descriptions, and other timed textual information.

| HTML track attribute | Purpose                                                        |
| -------------------- | -------------------------------------------------------------- |
| `kind`               | Identifies the purpose of the associated timed text track.     |
| `src`                | Identifies the resource containing the timed text information. |
| `srclang`            | Identifies the language of the track.                          |
| `label`              | Provides a descriptive name for the track.                     |
| `default`            | Identifies the track intended for default selection.           |

For accessibility captions, `kind="captions"` identifies the track as containing textual representations of relevant auditory information. The presence of this attribute does not establish that the associated content is accurate, complete, or correctly synchronized.

!!! example "Evaluating Captions Within a Product Installation Video"

    An online shopping application provides a video explaining how to install a wireless security camera. Because the spoken instructions and audible confirmation signal convey information necessary to complete the installation, the application associates an English caption track with the video.

    ```html
    <video controls width="640">
      <source src="camera-installation.mp4"
              type="video/mp4">

      <track kind="captions"
             src="camera-installation-en.vtt"
             srclang="en"
             label="English captions"
             default>

      Your browser does not support video playback.
    </video>
    ```

    The associated WebVTT file contains synchronized caption information.

    ```text
    WEBVTT

    00:00:02.000 --> 00:00:05.000
    Connect the camera to the power supply.

    00:00:06.000 --> 00:00:09.000
    Open the application and select Add device.

    00:00:10.000 --> 00:00:12.000
    [Confirmation tone]

    00:00:13.000 --> 00:00:16.000
    The camera is now connected.
    ```

    The tester enables captions through the supported media player controls and compares their content with the corresponding audio throughout playback, paying particular attention to technical instructions and the confirmation tone that communicates successful installation. To assess synchronization under different playback conditions, the tester also pauses, resumes, and seeks to another playback position, verifying that the captions continue to correspond to the relevant audio.

Automatically generated captions require evaluation because speech recognition may introduce errors involving technical terminology, product names, numbers, speaker identification, and meaningful environmental sounds. This is particularly important for live captions, where the information is generated during the event and delays may affect the user's ability to follow the presentation. Evaluation should therefore establish whether the captions provide sufficiently accurate, complete, and synchronized information rather than assume that automatic generation satisfies the applicable requirements.

While captions provide access to auditory information, **audio descriptions** communicate essential visual information that is not available through the existing audio track. This may include actions, demonstrations, changes in application state, visual instructions, and other information necessary to understand the video. WCAG 2.2 Success Criterion [1.2.3 Audio Description or Media Alternative (Prerecorded) (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-or-media-alternative-prerecorded.html) requires an audio description or an alternative for time-based media for prerecorded video content in synchronized media, except when the media is an alternative for text and is clearly identified as such. WCAG 2.2 Success Criterion [1.2.5 Audio Description (Prerecorded) (Level AA)](https://www.w3.org/WAI/WCAG22/Understanding/audio-description-prerecorded.html) specifically requires audio description for prerecorded video content in synchronized media. When all relevant visual information is already communicated through the existing audio track, additional audio description is not necessary. Consequently, a complete media alternative may satisfy Success Criterion 1.2.3 but cannot replace the audio description required by Success Criterion 1.2.5 when relevant visual information is missing from the audio and Level AA conformance is required.

| Visual information     | Example from multimedia content                               |
| ---------------------- | ------------------------------------------------------------- |
| Physical actions       | A presenter connects a cable to a particular device port.     |
| Interface interaction  | A demonstration shows which application control to select.    |
| Visual instructions    | Installation requirements appear as text on the screen.       |
| State changes          | A device indicator changes to communicate successful setup.   |
| Spatial relationships  | A diagram shows how individual components should be arranged. |
| Relevant visual events | A demonstration reveals the result of an assembly operation.  |

Audio descriptions should communicate information necessary to understand the content without unnecessarily repeating information already available through dialogue or other meaningful audio. They are commonly provided through additional narration inserted into available pauses or through an alternative audio track or described version of the video.

!!! example "Evaluating Audio Description Within a Product Tutorial"

    An online shopping application provides a video demonstrating how to configure a wireless router. Although the presenter explains that the device must be connected correctly, the narration does not identify which port should receive the network cable. An audio description therefore supplements the narration by identifying the port and describing the required connection. The tester compares the visual demonstration with the audio presentation to determine whether the connection can be understood without viewing the video and whether the additional narration corresponds to the relevant action without obscuring the original dialogue. If the original narration already communicates the necessary connection details, an additional description would be unnecessary.

WCAG 2.2 also establishes additional Level AAA requirements concerning prerecorded and live media. These include extended audio description, which may require temporarily pausing playback when the available pauses in the original audio are insufficient to communicate essential visual information.

| WCAG success criterion                                                                                                                    | Evaluation requirement                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [1.2.6 Sign Language (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/sign-language-prerecorded.html)                           | Sign language interpretation is provided for prerecorded audio in synchronized media.         |
| [1.2.7 Extended Audio Description (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/extended-audio-description-prerecorded.html) | Extended audio description is provided when available pauses are insufficient.                |
| [1.2.8 Media Alternative (Prerecorded)](https://www.w3.org/WAI/WCAG22/Understanding/media-alternative-prerecorded.html)                   | A media alternative is provided for applicable prerecorded synchronized and video-only media. |
| [1.2.9 Audio-only (Live)](https://www.w3.org/WAI/WCAG22/Understanding/audio-only-live.html)                                               | An equivalent alternative is provided for live audio-only content.                            |

The availability of accessible media alternatives does not independently establish that users can operate the media itself. **Media player accessibility** concerns the interaction mechanisms through which users start, pause, navigate, configure, and otherwise control playback.

| Media player control    | Accessibility consideration                                     |
| ----------------------- | --------------------------------------------------------------- |
| Play and pause          | Users can start and suspend playback.                           |
| Playback position       | Users can identify and adjust the current playback position.    |
| Volume and mute         | Users can control the auditory presentation.                    |
| Caption selection       | Users can identify and select available caption tracks.         |
| Audio track selection   | Users can select available audio description tracks.            |
| Playback speed          | Users can adjust playback speed when this functionality exists. |
| Fullscreen presentation | Users can enter and leave fullscreen mode where supported.      |

Media player controls are subject to applicable accessibility requirements governing keyboard interaction, focus management, pointer interaction, accessible names, roles, states, and values. These requirements should be evaluated using the techniques examined in [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components), [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management), and [Pointer and Touch Accessibility](#pointer-and-touch-accessibility). The use of native HTML media controls may provide established interaction mechanisms, but their accessibility should still be evaluated across the supported browser and assistive technology configurations. Custom media players require particular attention because their controls, playback states, and interaction behavior may depend on application-specific implementations.

!!! example "Evaluating Accessible Video Playback Controls"

    An online shopping application provides a product installation video through a custom media player containing playback controls, a progress slider, volume adjustment, caption selection, and fullscreen presentation. The tester evaluates the operation of these controls through supported interaction mechanisms and examines whether their accessibility properties reflect changes in playback state.

    | Interaction condition    | Expected accessibility behavior                                           |
    | ------------------------ | ------------------------------------------------------------------------- |
    | Navigate to Play         | The control is focusable and has an appropriate name.                     |
    | Activate Play            | Playback starts and the available action or toggle state is communicated. |
    | Adjust playback position | The slider exposes and updates its current value.                         |
    | Enable captions          | Captions appear and their enabled state is available.                     |
    | Enter fullscreen         | Playback controls remain accessible.                                      |
    | Leave fullscreen         | Users can return to the original presentation.                            |

    Throughout these interactions, the tester verifies that accessible names, roles, states, and values remain consistent with actual playback behavior. A control that changes from playing to pausing the video should communicate the available action or expose an appropriate toggle state. Media player menus and fullscreen transitions should also be examined for keyboard traps and unexpected focus loss.

Automatically playing audio introduces a separate accessibility concern because it may interfere with screen reader output, concentration, or the user's ability to perceive other auditory information. WCAG 2.2 Success Criterion [1.4.2 Audio Control (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/audio-control.html) requires a mechanism to pause or stop audio that plays automatically for more than three seconds, or a mechanism to control its volume independently of the overall system volume.

!!! example "Evaluating Automatically Playing Promotional Audio"

    An online shopping application automatically starts a promotional video containing audio when customers open a product page. If the audio continues for more than three seconds, the tester verifies that users can locate and operate a mechanism for pausing or stopping playback or independently controlling its volume while the audio is playing, including when using a screen reader. A control that changes only the overall system volume does not provide independent audio control.

Automatically playing video without audio does not fall within the scope of Audio Control, although it may still introduce accessibility concerns associated with automatic movement, flashing, and time-dependent interaction. These properties should be evaluated according to the applicable requirements examined in [Motion, Animation, and Time Limits](#motion-animation-and-time-limits), alongside the accessibility of media information and playback mechanisms. Addressing these complementary aspects requires a combination of content comparison, manual playback testing, implementation inspection, assistive technology testing, and selected automated checks.

| Evaluation method            | Application to audio and video accessibility                            |
| ---------------------------- | ----------------------------------------------------------------------- |
| Content comparison           | Compares media information with captions, transcripts, or descriptions. |
| Playback testing             | Evaluates synchronization, availability, and playback behavior.         |
| Implementation inspection    | Examines media elements, track resources, and accessibility properties. |
| Keyboard testing             | Evaluates navigation and operation of media player controls.            |
| Assistive technology testing | Evaluates the information and interaction context exposed to users.     |
| Automated checks             | Identifies selected implementation problems and missing mechanisms.     |

Browser developer tools can support inspection of media elements, associated track resources, and accessibility properties. Caption editing tools such as [Subtitle Edit](https://www.nikse.dk/subtitleedit) can support the examination of caption timing and textual content, while media players provide the playback conditions necessary for evaluating synchronization and presentation. Automated tools may identify missing caption tracks or certain accessibility problems within media player controls, but they cannot independently establish whether captions accurately represent auditory information, whether audio descriptions communicate essential visual information, or whether alternative representations provide equivalent meaning. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect      | Accessibility check                                                         |
| ---------------------- | --------------------------------------------------------------------------- |
| Media alternatives     | Verify that applicable media alternatives are available and equivalent.     |
| Caption availability   | Verify that applicable prerecorded and live media provide captions.         |
| Caption quality        | Verify caption accuracy, completeness, synchronization, and readability.    |
| Audio description      | Verify that essential visual information is available through audio.        |
| Enhanced alternatives  | Verify applicable sign language and extended media alternatives.            |
| Playback controls      | Verify that media controls are identifiable and operable.                   |
| Playback states        | Verify that accessibility properties reflect the current playback state.    |
| Accessibility features | Verify that available caption and audio description tracks can be selected. |
| Automatic audio        | Verify that applicable automatically playing audio can be controlled.       |
| Media presentation     | Verify applicable movement, flashing, and presentation requirements.        |

When documenting audio and video accessibility failures, testers should identify the applicable success criterion, affected media resource, playback position, selected media track, and expected and actual accessibility behavior. Evidence may include relevant caption excerpts, missing visual descriptions, synchronization differences, inaccessible playback controls, or discrepancies between the media content and its alternative representation. The browser, media player, assistive technology, and relevant playback configuration should also be recorded where they influence the observed behavior. While this evidence concerns multimedia content and playback, the evaluation of assistive technology interaction extends throughout the application. We therefore proceed to screen reader accessibility, examining how semantic information, application states, and interaction mechanisms are communicated to users.

## Screen Reader Accessibility

**Screen reader accessibility** concerns the ability of users to perceive information, navigate content, and operate application functionality through screen reading technologies. Screen readers interpret programmatically available information and present it through synthesized speech or refreshable braille displays. In web applications, this information is primarily derived from the semantic structure and accessibility properties exposed by browsers through operating system accessibility APIs. While implementation inspection can establish whether these properties are available, actual screen reader interaction determines whether they enable users to understand content, identify functionality, navigate between relevant elements, and complete intended activities without relying on visual presentation.

Screen reader behavior depends on the interaction between the operating system, browser, application implementation, and configured accessibility settings. Since successful interaction in one configuration does not establish equivalent behavior in others, representative evaluation configurations should be selected according to the supported application environments, accessibility requirements, risks, and evaluation objectives. The following table presents commonly used combinations rather than an exhaustive compatibility matrix.

| Screen reader                                                                                      | Operating system | Representative browser combinations |
| -------------------------------------------------------------------------------------------------- | ---------------- | ----------------------------------- |
| [NVDA](https://www.nvaccess.org/)                                                                  | Windows          | Firefox, Chrome, Edge               |
| [JAWS](https://www.freedomscientific.com/products/software/jaws/)                                  | Windows          | Chrome, Edge, Firefox               |
| [VoiceOver](https://support.apple.com/guide/voiceover/welcome/mac)                                 | macOS            | Safari                              |
| [VoiceOver](https://support.apple.com/guide/iphone/turn-on-and-practice-voiceover-iph3e2e415f/ios) | iOS              | Safari                              |
| [TalkBack](https://support.google.com/accessibility/android/answer/6283677)                        | Android          | Chrome                              |

Unlike conventional keyboard navigation, which primarily moves between focusable elements, screen readers provide mechanisms for reading content, identifying semantic structures, and interacting directly with controls. Desktop screen readers such as NVDA and JAWS commonly distinguish document navigation from direct control interaction through different modes. NVDA refers to these as **Browse Mode** and **Focus Mode**, while JAWS provides comparable mechanisms through its Virtual PC Cursor and Forms Mode.

| Interaction mechanism      | Purpose                                                                    |
| -------------------------- | -------------------------------------------------------------------------- |
| Reading navigation         | Reads content sequentially, including elements that cannot receive focus.  |
| Structural navigation      | Moves between headings, landmarks, lists, tables, and other structures.    |
| Interactive navigation     | Moves between links, buttons, form controls, and other focusable elements. |
| Direct control interaction | Sends keyboard commands to the currently operated application control.     |
| Continuous reading         | Reads content continuously from the current reading position.              |
| Element selection          | Presents available elements through lists or other navigation mechanisms.  |

The distinction between the screen reader's reading position and keyboard focus is particularly important during accessibility evaluation, as a screen reader may navigate to headings, paragraphs, and other noninteractive elements without transferring keyboard focus. Consequently, successful navigation using `Tab` does not independently establish that content can be read or understood through screen reader navigation. Since commands and interaction modes differ between screen readers, testers should consult the documentation of the selected product. [NVDA](https://www.nvaccess.org/) provides a practical starting point for desktop evaluation because it is freely available and supports commonly used Windows browsers. Based on its [User Guide](https://download.nvaccess.org/documentation/userGuide.html), the following table presents commonly used commands for web application evaluation, with single-letter navigation commands applying in Browse Mode unless otherwise specified.

| Keyboard command | Navigation or interaction behavior                       |
| ---------------- | -------------------------------------------------------- |
| `Down Arrow`     | Moves to the next line of content in Browse Mode.        |
| `Up Arrow`       | Moves to the previous line of content in Browse Mode.    |
| `H`              | Moves to the next heading.                               |
| `1` through `6`  | Moves to the next heading of the corresponding level.    |
| `D`              | Moves to the next landmark.                              |
| `K`              | Moves to the next link.                                  |
| `B`              | Moves to the next button.                                |
| `F`              | Moves to the next form field.                            |
| `E`              | Moves to the next editable field.                        |
| `T`              | Moves to the next table.                                 |
| `L`              | Moves to the next list.                                  |
| `G`              | Moves to the next graphic.                               |
| `Tab`            | Moves keyboard focus to the next focusable element.      |
| `Shift + Tab`    | Moves keyboard focus to the previous focusable element.  |
| `NVDA + F7`      | Opens the Elements List.                                 |
| `NVDA + Space`   | Switches between Browse Mode and Focus Mode.             |
| `NVDA + Tab`     | Reports information about the currently focused element. |
| `Control`        | Stops the current speech output.                         |

For supported single-letter navigation commands, adding `Shift` generally moves to the previous element of the corresponding type. The `NVDA` modifier key is typically configured as `Insert`, although other configurations may use `Caps Lock` or an alternative supported modifier. Familiarity with these commands forms part of the evaluation preparation, alongside establishing the evaluation environment, application states, and evidence collection mechanisms necessary to support reproducible results.

| Preparation activity    | Purpose                                                                    |
| ----------------------- | -------------------------------------------------------------------------- |
| Environment selection   | Establish the screen reader, operating system, and browser combination.    |
| Version identification  | Record the versions of the evaluated software and assistive technology.    |
| Configuration review    | Identify relevant speech, verbosity, navigation, and interaction settings. |
| Command familiarization | Establish familiarity with the required navigation commands.               |
| Application preparation | Prepare the required accounts, test data, and application states.          |
| Evidence preparation    | Configure appropriate mechanisms for recording observed behavior.          |

Screen reader verbosity settings may influence the announcement of heading levels, punctuation, formatting, and component properties. NVDA's Speech Viewer, available under Tools in the NVDA menu, supports evidence collection by displaying speech output as text. Although this output helps testers investigate announcements without relying exclusively on auditory interpretation, actual interaction remains necessary to assess announcement timing, interruptions, and overall comprehensibility.

Building on the requirements examined in [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components), screen reader evaluation should assess the organization and discoverability of content through individual navigation targets and their surrounding context. A heading may be correctly exposed through the accessibility API but provide insufficient information about its associated content, while a link may have an accessible name that does not adequately communicate its purpose.

| Navigation target | Accessibility consideration                                             |
| ----------------- | ----------------------------------------------------------------------- |
| Headings          | The organization and hierarchy of content are understandable.           |
| Landmarks         | Significant page regions can be identified and distinguished.           |
| Links             | Navigation destinations or link purposes can be understood.             |
| Lists             | Grouped information and item relationships are communicated.            |
| Tables            | Data can be interpreted within the appropriate header relationships.    |
| Graphics          | Relevant non-text information has an understandable representation.     |
| Form controls     | Input purposes, requirements, and associated information are available. |

!!! example "Evaluating Screen Reader Navigation Within a Product Page"

    An online shopping application presents a product page containing primary navigation, product information, technical specifications, customer reviews, and purchasing controls. To evaluate the discoverability of these areas independently of their visual arrangement, the tester uses the following NVDA navigation commands.

    | Navigation command | Expected evaluation result                                    |
    | ------------------ | ------------------------------------------------------------- |
    | `D`                | Significant page regions can be identified.                   |
    | `H`                | Product information sections can be located through headings. |
    | `G`                | Informative product images have meaningful text alternatives. |
    | `K`                | Available navigation links communicate their purposes.        |
    | `B`                | Purchasing controls can be identified as buttons.             |
    | `T`                | Technical specification tables can be located where present.  |

    The tester determines whether the product information can be located and understood without referring to its visual arrangement. For example, technical specifications presented under visually styled text rather than semantic headings may not be discoverable through heading navigation. The evaluation also includes sequential reading to determine whether the overall reading sequence preserves meaning, since successful structural navigation alone does not establish this.

The purpose of navigation links is particularly important when users encounter them through structural navigation or screen reader element lists. WCAG 2.2 Success Criterion [2.4.4 Link Purpose (In Context) (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-in-context.html) requires the purpose of each link to be determinable from its link text alone or from its link text together with programmatically determined link context, except where the purpose would be ambiguous to users generally.

| Link text             | Evaluation consideration                                        |
| --------------------- | --------------------------------------------------------------- |
| View delivery options | Communicates the destination through the link text.             |
| Download invoice      | Communicates the intended action through the link text.         |
| Read more             | May require programmatically determined contextual information. |
| Click here            | May be insufficient without an appropriate associated context.  |

A generic link label does not automatically constitute a failure of Success Criterion 2.4.4 if its purpose can be determined through an appropriate programmatically available context. Testers should therefore examine both the link text and its associated information rather than evaluate every link exclusively through an isolated list of accessible names. In contrast, Success Criterion [2.4.9 Link Purpose (Link Only) (Level AAA)](https://www.w3.org/WAI/WCAG22/Understanding/link-purpose-link-only.html) requires a mechanism that allows link purposes to be identified from link text alone, subject to the applicable ambiguity exception.

!!! example "Evaluating Repeated Links Within a Product Catalog"

    An online shopping application displays several product cards, each containing a product name, description, price, and a link labeled View details. The tester examines these links through sequential reading and NVDA's Elements List using `NVDA + F7`. If the links appear with identical names, the tester investigates whether their individual purposes can be determined through programmatically associated contextual information. Where more descriptive link names are needed, the implementation can include supplementary text as shown below.

    ```html
    <a href="/products/headphones">
      View details
      <span class="visually-hidden">
        for Wireless Headphones
      </span>
    </a>
    ```

    Assuming the `visually-hidden` class conceals the supplementary text visually without removing it from the accessibility tree, the resulting accessible name identifies the product destination while preserving the visible label. The tester verifies that this additional information communicates the intended destination without introducing unnecessary repetition or contradicting the visible presentation.

In addition to content navigation, screen reader testing examines whether interactive components communicate their purpose, semantic type, current condition, and available interaction behavior. The expected accessibility information depends on the component's role and applicable properties. The evaluation should focus on whether the communicated information enables users to understand and operate the component rather than require a particular sequence of spoken words. Screen readers may communicate equivalent accessibility information using different terminology, announcement sequences, or verbosity conventions.

| Component type | Relevant accessibility information                                    |
| -------------- | --------------------------------------------------------------------- |
| Button         | Accessible name, role, and applicable state.                          |
| Link           | Accessible name and link role.                                        |
| Text input     | Accessible name, value, instructions, and applicable states.          |
| Checkbox       | Accessible name, role, and checked state.                             |
| Radio button   | Accessible name, role, checked state, and relevant group information. |
| Dropdown       | Accessible name, current selection, and applicable expanded state.    |
| Slider         | Accessible name, current value, and applicable value range.           |
| Dialog         | Accessible name, dialog role, and relevant interaction context.       |

!!! example "Evaluating an Expandable Delivery Information Panel"

    An online shopping application provides a button that expands or collapses a panel containing delivery information. The implementation exposes an accessible name, button role, and expanded state, as examined in [Semantic Structure and Accessible Components](#semantic-structure-and-accessible-components). The tester navigates to the button using NVDA and evaluates the information communicated before and after activation.

    | Interaction condition  | Expected communicated information               |
    | ---------------------- | ----------------------------------------------- |
    | Before activation      | Delivery details, button, collapsed.            |
    | After expansion        | The button's expanded state is communicated.    |
    | Reading panel content  | Delivery information is available for reading.  |
    | After collapse         | The button's collapsed state is communicated.   |
    | Reading hidden content | Collapsed panel content is no longer available. |

    The expected information represents semantic meaning rather than an exact speech transcript, since a screen reader may announce the role before the name or communicate only the changed expanded state after activation. However, if the panel becomes visible while the screen reader continues to communicate a collapsed state, the tester investigates whether the underlying accessibility properties are inconsistent with the actual component behavior.

Screen reader interaction with forms requires particular attention because users move between reading instructions, navigating controls, entering information, and correcting validation errors. Building on the implementation requirements examined in [Accessible Forms and Error Handling](#accessible-forms-and-error-handling), testers evaluate whether input purposes, requirements, instructions, and errors are communicated at appropriate points in the interaction and whether transitions between document navigation and direct control interaction allow users to enter and correct information.

!!! example "Evaluating a Registration Form with NVDA"

    An online shopping application provides a registration form containing an email address field, a password field, and a submission button. The tester navigates through the form, enters representative information, submits invalid values, and subsequently corrects the detected errors.

    | Interaction condition | Expected accessibility information                           |
    | --------------------- | ------------------------------------------------------------ |
    | Navigate to email     | The field's purpose and required status are understandable.  |
    | Navigate to password  | Relevant password requirements are available.                |
    | Enter information     | Input controls can be operated through the screen reader.    |
    | Submit invalid values | Detected errors and correction guidance are communicated.    |
    | Return to a field     | Associated instructions and applicable errors are available. |
    | Correct invalid input | Outdated error information is removed appropriately.         |
    | Submit valid values   | The resulting confirmation or interaction context is clear.  |

    The tester also examines whether transitions between Browse Mode and Focus Mode allow the input controls to be operated effectively, since unexpected mode changes, inaccessible custom controls, or missing relationships between fields and error messages may prevent form completion. When recording the resulting speech output or other evidence, representative test values should be used instead of actual account credentials or personal information.

Dynamic application behavior introduces additional considerations because information may change without a page reload or explicit movement of keyboard focus. Screen reader testing examines whether these changes are communicated with sufficient context and appropriate timing through the mechanisms examined in [Dynamic Content and Status Messages](#dynamic-content-and-status-messages), while changes in interaction context are evaluated using the focus management principles established in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management).

| Application change   | Screen reader evaluation objective                               |
| -------------------- | ---------------------------------------------------------------- |
| Shopping cart update | The outcome of the purchasing action is understandable.          |
| Search result update | Relevant changes to the result information are communicated.     |
| Validation failure   | Users can identify detected errors and available corrections.    |
| Loading operation    | Relevant waiting and progress information is available.          |
| Dialog opening       | The new interaction context and available controls are clear.    |
| View navigation      | Users can identify the newly presented content or functionality. |
| Operation completion | The outcome of the completed activity is communicated.           |

Repeated interactions and overlapping updates should also be evaluated to determine whether announcements are omitted, repeated unnecessarily, communicated out of sequence, or presented after the information is no longer relevant. Evaluation should also account for differences between desktop and mobile screen reader interaction, as VoiceOver on iOS and TalkBack on Android commonly rely on touch exploration and gestures rather than conventional desktop keyboard commands. The following table presents the principal mobile interaction mechanisms.

| Mobile interaction mechanism | Purpose                                                            |
| ---------------------------- | ------------------------------------------------------------------ |
| Touch exploration            | Identifies accessible elements through movement across the screen. |
| Sequential swipe navigation  | Moves between accessible elements in their navigation sequence.    |
| Double-tap activation        | Activates the currently selected accessible element.               |
| Structural navigation        | Navigates through selected categories of accessible elements.      |
| Scrolling gestures           | Moves through content beyond the currently visible area.           |
| Text entry                   | Supports interaction with input controls and on-screen keyboards.  |

The exact gestures depend on the screen reader, operating system, and configured interaction settings. For example, VoiceOver provides a rotor mechanism for selecting navigation categories, while TalkBack provides reading controls and configurable gestures. Testers should consult the relevant product documentation and become familiar with these interactions before evaluating application functionality on representative physical devices, since browser device emulation does not reproduce the complete behavior of a mobile operating system's screen reader.

!!! example "Evaluating Mobile Screen Reader Interaction"

    An online shopping application supports purchasing through mobile browsers. The tester enables VoiceOver or TalkBack on a supported device and uses sequential navigation gestures and touch exploration to locate a product, open its details, identify purchasing options, add the product to the shopping cart, and examine the resulting confirmation. Throughout this process, the tester evaluates whether elements can be discovered in a meaningful sequence, whether controls communicate their purposes and states, and whether functionality can be operated through the available gestures. If a visually available purchasing control cannot be located, the tester investigates its semantic implementation and exposure through the platform's accessibility mechanisms.

Differences in screen reader behavior should be investigated systematically because an observed accessibility problem may originate from the application implementation, browser accessibility mapping, operating system accessibility services, screen reader behavior, or relevant configuration settings.

| Investigation area         | Evaluation consideration                                               |
| -------------------------- | ---------------------------------------------------------------------- |
| Application implementation | Determine whether the HTML and ARIA properties are appropriate.        |
| Accessibility tree         | Determine whether the browser exposes the expected information.        |
| Interaction sequence       | Determine whether the correct commands and interaction modes are used. |
| Screen reader settings     | Determine whether configuration influences the observed behavior.      |
| Browser combination        | Compare behavior across relevant supported browsers.                   |
| Screen reader combination  | Compare behavior across relevant assistive technologies.               |
| Product documentation      | Determine whether the behavior reflects a documented limitation.       |

Differences in spoken terminology do not necessarily represent accessibility failures when the relevant information remains available and understandable. However, a problem should not be dismissed solely because it occurs in one screen reader or browser combination. Its significance depends on the affected functionality, supported environments, applicable accessibility requirements, and availability of an accessibility-supported implementation. Automated checks and browser automation can support this investigation by identifying implementation problems and verifying selected semantic properties, focus transitions, and application states, but actual interaction results must be compared with the underlying implementation and accessibility tree to determine whether these properties produce meaningful screen reader output. The following checks illustrate how these requirements can be evaluated.

| Evaluation aspect        | Accessibility check                                                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------- |
| Reading navigation       | Verify that content can be read in a meaningful sequence.                                      |
| Structural navigation    | Verify that relevant content structures support meaningful navigation.                         |
| Link purpose             | Verify that navigation purposes are understandable in applicable contexts.                     |
| Component identification | Verify that interactive elements communicate their purposes and roles.                         |
| Component properties     | Verify that relevant states, values, and relationships are communicated.                       |
| Form interaction         | Verify that input requirements, validation feedback, and correction mechanisms are accessible. |
| Dynamic information      | Verify that relevant application changes are communicated appropriately.                       |
| Interaction context      | Verify that users can understand and continue interaction after context changes.               |
| Mobile interaction       | Verify that applicable functionality is accessible through mobile screen reader gestures.      |
| User processes           | Verify that representative activities can be completed through screen reader interaction.      |

When documenting screen reader accessibility failures, testers should identify the applicable success criterion, affected content or component, screen reader and browser versions, operating system, relevant configuration settings, and interaction sequence. The expected accessibility information should be distinguished from the observed speech output or interaction behavior, with additional evidence from the underlying implementation or accessibility tree where necessary. Although this evidence supports evaluation of interaction through synthesized speech or braille, it does not represent every accessibility need. The evaluation therefore extends to other assistive technologies, including magnification, speech recognition, and alternative input mechanisms, according to the supported environments and established accessibility requirements.

## Accessibility Testing with Other Assistive Technologies

**Accessibility testing with other assistive technologies** examines whether application content and functionality remain accessible to users who rely on alternative mechanisms for perceiving information or interacting with digital interfaces. In addition to screen readers, assistive technologies support visual magnification, speech-based interaction, alternative physical input, and tactile information presentation. The selection of technologies and their combinations should reflect the accessibility needs, supported environments, and interaction scenarios established during [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation).

| Assistive technology         | Interaction mechanism                                 | Representative tools or devices             |
| ---------------------------- | ----------------------------------------------------- | ------------------------------------------- |
| Screen magnification         | Enlarges displayed content and interface elements.    | Windows Magnifier, ZoomText, macOS Zoom     |
| Speech recognition           | Converts spoken information into textual input.       | Windows Voice Access, Apple Voice Control   |
| Voice control                | Enables navigation and operation through speech.      | Windows Voice Access, Apple Voice Control   |
| Alternative keyboards        | Provides alternative mechanisms for keyboard input.   | On-screen and adaptive keyboards            |
| Switch access                | Enables interaction through individual switches.      | Apple Switch Control, Android Switch Access |
| Gaze-based input             | Enables interface interaction through eye movements.  | Eye-gaze control devices and software       |
| Head-based input             | Enables interface interaction through head movements. | Head tracking devices and software          |
| Refreshable braille displays | Presents textual information through tactile output.  | Electronic braille displays                 |

These technologies may be used independently or together, so evaluation should focus on the interaction capabilities they provide rather than associate each technology with an isolated accessibility need. One such capability is **screen magnification**, which enables users with limited vision to enlarge displayed content and interface elements. Unlike browser zoom, which may change the layout and effective viewport dimensions of a web page, screen magnification generally enlarges the displayed interface without changing its underlying layout, requiring users to move the magnified viewing area to locate information and operate controls outside their current field of view. Common magnification technologies include [Windows Magnifier](https://support.microsoft.com/windows/use-magnifier-to-make-things-on-the-screen-easier-to-see-414948ba-8b1c-d3bd-8615-0e5e32204198), [ZoomText](https://www.freedomscientific.com/products/software/zoomtext/), and the Zoom accessibility features available on Apple devices. Depending on the selected technology and configuration, users may enlarge the entire display, use a movable lens, or view a magnified portion of the interface within a separate region. These presentation modes and their associated tracking mechanisms determine the relevant accessibility evaluation considerations.

| Magnification evaluation aspect | Accessibility consideration                                           |
| ------------------------------- | --------------------------------------------------------------------- |
| Content perception              | Relevant information remains visually distinguishable when magnified. |
| Content and control access      | Relevant content and controls can be located within the interface.    |
| Focus tracking                  | Focused components can be located during keyboard interaction.        |
| Pointer tracking                | The pointer and associated interaction area remain identifiable.      |
| Contextual relationships        | Associated labels, instructions, and controls remain accessible.      |
| Dynamic information             | Important updates can be located when they occur outside the view.    |
| Interaction continuity          | Users can continue interacting following application state changes.   |

!!! example "Evaluating Checkout Through Screen Magnification"

    An online shopping application presents a checkout form containing delivery information, payment options, and an order summary. Using representative Windows Magnifier settings, the tester navigates the form with the keyboard and examines whether the viewing area follows the focused control and whether associated labels and instructions can be located. After submitting incomplete information, the tester checks whether validation feedback remains accessible and whether the affected fields can be identified and corrected. If an error displayed outside the viewing area cannot be located through the available interaction mechanisms, the investigation should distinguish application accessibility barriers from limitations associated with the configured tracking behavior of the magnifier.

Screen magnification testing complements the evaluation of browser zoom, text resizing, and reflow examined in [Text Resizing, Zoom, and Reflow](#text-resizing-zoom-and-reflow). Successful interaction through screen magnification does not independently establish satisfaction of the corresponding WCAG requirements because magnification and browser-based resizing affect content presentation differently.

While screen magnification supports visual perception, **speech recognition and voice control** provide alternative interaction mechanisms for users who experience difficulties operating conventional keyboards, pointing devices, or touch interfaces. These technologies support information entry, content navigation, and control activation through spoken commands, with available capabilities depending on the selected technology and its configuration.

| Interaction capability | Description                                                       | Example                            |
| ---------------------- | ----------------------------------------------------------------- | ---------------------------------- |
| Dictation              | Converts spoken information into textual input.                   | Entering a delivery address.       |
| Command-based control  | Executes actions through recognized spoken commands.              | Activating a submission button.    |
| Label-based selection  | Identifies interactive elements through recognized control names. | Selecting Add to cart.             |
| Number-based selection | Identifies interface elements through generated numerical labels. | Selecting a numbered control.      |
| Grid-based selection   | Identifies screen locations through an interactive spatial grid.  | Selecting a location within a map. |

Representative technologies include [Windows Voice Access](https://support.microsoft.com/windows/use-voice-access-to-control-your-pc-author-text-with-your-voice-4dcd23ee-71e2-4cfd-940d-3b4e25b3c2a8), [Apple Voice Control](https://support.apple.com/guide/mac-help/control-your-mac-and-apps-using-voice-control-mh40719/mac), and [Android Voice Access](https://support.google.com/accessibility/android/answer/6151848). An important accessibility requirement for speech-based interaction concerns the relationship between visible control labels and their accessible names. WCAG 2.2 Success Criterion [2.5.3 Label in Name (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html), introduced in [Accessible Forms and Error Handling](#accessible-forms-and-error-handling), supports users who identify interactive components by speaking their visible labels. Practical evaluation therefore examines whether users can identify and activate controls by speaking their visible labels using the supported command syntax.

!!! example "Evaluating Product Selection Through Voice Control"

    An online shopping application provides controls for selecting product options, adding products to the shopping cart, and proceeding to checkout. The tester enables voice control and attempts the following interactions, adapting the illustrative commands to the syntax supported by the selected technology.

    | Visible control label | Example spoken command     | Expected application behavior |
    | --------------------- | -------------------------- | ----------------------------- |
    | Add to cart           | Click Add to cart          | Adds the selected product.    |
    | View cart             | Click View cart            | Opens the shopping cart.      |
    | Continue to checkout  | Click Continue to checkout | Opens the checkout process.   |

    If the Add to cart control exposes an accessible name such as Purchase item, the technology may not recognize the visible label as a valid target. The tester investigates the computed accessible name against the Label in Name requirement, since successful activation through a numerical overlay or spatial grid does not establish satisfaction of the requirement concerning the relationship between the visible label and accessible name.

Speech-based interaction should also be evaluated within forms because dictation and voice commands may be used together during data entry and correction. Testers should examine whether input fields can be identified, populated, edited, and submitted without requiring conventional keyboard or pointer interaction. When investigating failures, recognition problems associated with language settings, microphone quality, environmental noise, or technology capabilities should be distinguished from application accessibility barriers such as inappropriate accessible names or unavailable interaction mechanisms.

Beyond speech-based interaction, **alternative input technologies** provide additional mechanisms for users who experience difficulties operating conventional keyboards, mice, or touchscreens. These technologies may provide adapted physical controls, translate specialized input into standard keyboard or pointer actions, or use platform accessibility services to identify and activate interface components.

| Alternative input mechanism | Interaction characteristics                                  |
| --------------------------- | ------------------------------------------------------------ |
| On-screen keyboard          | Provides keyboard input through a displayed interface.       |
| Adaptive keyboard           | Provides physically or functionally adapted keyboard input.  |
| Switch input                | Uses one or more switches to navigate and activate elements. |
| Alternative pointing device | Provides pointer control through adapted physical movements. |
| Gaze-based input            | Uses gaze position to identify or select interface elements. |
| Head-based input            | Uses head movements to control a pointer or select elements. |

The applicable accessibility considerations depend on how the selected technology interacts with the application. Technologies that generate standard keyboard or pointer events rely on the corresponding application interaction mechanisms, while technologies that use platform accessibility services may also depend on the semantic information exposed by interface components. The requirements examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management) and [Pointer and Touch Accessibility](#pointer-and-touch-accessibility) therefore provide a foundation for evaluating alternative input technologies.

One such technology is **switch access**, which enables users to navigate and operate interfaces through supported switches or other configured input mechanisms. Technologies such as [Apple Switch Control](https://support.apple.com/guide/iphone/use-switch-control-iph400b2f114/ios) and [Android Switch Access](https://support.google.com/accessibility/android/answer/6122836) may scan available elements automatically or under user control, allowing users to activate a switch when the intended element or group becomes available for selection. Accessibility evaluation examines whether the application exposes the necessary components and supports interaction through the selected scanning and activation mechanisms.

| Switch access evaluation aspect | Accessibility consideration                                      |
| ------------------------------- | ---------------------------------------------------------------- |
| Element availability            | Relevant controls are available through the scanning mechanism.  |
| Navigation sequence             | The scanning sequence allows users to reach relevant components. |
| Control activation              | Selected controls perform their intended actions.                |
| Interaction continuity          | Users can continue navigation after application state changes.   |
| Error correction                | Error information and corrective mechanisms remain accessible.   |
| Timing requirements             | Applicable time limits accommodate supported interaction needs.  |

!!! example "Evaluating Product Quantity Adjustment Through Switch Access"

    An online shopping application allows customers to increase or decrease product quantities within the shopping cart. The tester configures switch access, locates the quantity adjustment controls through scanning, and increases the quantity to determine whether the updated value remains accessible and navigation can continue following the application state change. The tester then decreases the quantity and proceeds to checkout using the same interaction mechanism. If a quantity adjustment control cannot be selected because it is not exposed appropriately to the platform's accessibility services, the tester investigates its semantic implementation and the applicable accessibility requirements.

**Gaze-based input**, head-based input, and other alternative pointing technologies introduce accessibility considerations concerning target dimensions, control activation, and the availability of alternatives to complex pointer movements. Some technologies support dwell-based activation, where maintaining the pointer over a target for a configured duration initiates an action. The applicable WCAG requirements for target dimensions, pointer cancellation, gesture alternatives, and dragging movements should be evaluated using the techniques examined in [Pointer and Touch Accessibility](#pointer-and-touch-accessibility). Practical testing with alternative pointing technologies complements these techniques by examining whether application functionality remains operable through the selected input mechanism.

!!! example "Evaluating Purchasing Controls Through Alternative Pointer Input"

    An online shopping application provides adjacent controls for increasing a product quantity, decreasing it, and removing the product from the shopping cart. Using an alternative pointing device, the tester examines whether each control can be selected and activated independently and whether unintended activation can be prevented or reversed where applicable. When dwell-based activation is supported, the evaluation also examines whether application behavior prevents operation through the configured activation mechanism. If adjacent controls cannot be activated independently, the tester investigates their activation areas, spacing, and applicable target size requirements.

**Refreshable braille displays** provide tactile access to textual and semantic information through electronically controlled braille cells. They are commonly used together with screen readers, which obtain information from the application and translate the relevant content into braille output. Depending on the device, users may also navigate content, route the cursor, or enter information through dedicated braille controls. Unlike synthesized speech, which presents information sequentially through auditory output, a braille display provides a limited tactile representation that users can read and navigate at their own pace. These differences influence the information presentation and interaction mechanisms that should be evaluated.

| Braille evaluation aspect | Accessibility consideration                                    |
| ------------------------- | -------------------------------------------------------------- |
| Textual information       | Relevant content is available through braille output.          |
| Component identification  | Interactive elements communicate their purposes and roles.     |
| Component properties      | Applicable states and values remain distinguishable.           |
| Text navigation           | Users can navigate through the available textual information.  |
| Input interaction         | Supported braille input mechanisms operate appropriately.      |
| Dynamic information       | Relevant application changes remain available through braille. |

Braille presentation depends on the screen reader, connected display, translation table, configured language, and selected braille settings. Testers should therefore establish the expected information and interaction behavior without assuming that every device presents identical braille abbreviations or formatting conventions. When a physical display is unavailable, the Braille Viewer provided by NVDA can support preliminary inspection of the braille output generated by the screen reader. However, this mechanism does not reproduce tactile reading, physical navigation controls, cursor routing, or the complete interaction experience of a refreshable braille display.

!!! example "Evaluating Form Information Through Braille Output"

    An online shopping application provides a delivery address form containing required input fields, supplementary instructions, and validation feedback. The tester examines whether field names, required states, entered values, and error information are available through the configured braille output and whether correcting an invalid value updates the represented validation state appropriately. When a physical display is available, the evaluation may additionally examine navigation controls and cursor routing. Results obtained using only a braille viewer should explicitly identify that limitation.

Assistive technology behavior may vary according to the operating system, browser, device, language, and accessibility settings. Rather than attempting to test every possible combination, testers can select representative configurations within the established scope using the principles examined in [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation).

| Configuration factor  | Representative evaluation values                    |
| --------------------- | --------------------------------------------------- |
| Assistive technology  | Magnifier, voice control, switch access, braille.   |
| Operating system      | Windows, macOS, iOS, Android.                       |
| Browser               | Chrome, Firefox, Edge, Safari.                      |
| Interaction mechanism | Keyboard, pointer, speech, switch, gaze.            |
| Technology settings   | Magnification level, scanning mode, dwell duration. |
| Language              | Supported recognition and braille languages.        |
| Device configuration  | Built-in accessibility feature or external device.  |

Where specialized equipment is unavailable, implementation inspection and equivalent standard input mechanisms may provide partial evidence but cannot substitute for actual assistive technology interaction. Even practical testing with the selected technology does not reproduce the experience, proficiency, preferences, or individual accessibility needs of users who regularly depend on it, so evaluation involving representative users with disabilities can provide complementary evidence about accessibility barriers. The following practical checks can be adapted to the selected assistive technologies, representative configurations, and applicable requirements and recorded in the **Test Checklist** worksheet.

| Evaluation aspect      | Accessibility check                                                          |
| ---------------------- | ---------------------------------------------------------------------------- |
| Magnified presentation | Verify that relevant content and controls remain accessible.                 |
| Magnification tracking | Verify that focused components and relevant interaction areas are locatable. |
| Voice-based navigation | Verify that relevant controls can be identified and operated through speech. |
| Speech-based input     | Verify that information can be entered and corrected through speech.         |
| Switch interaction     | Verify that relevant elements can be located and activated through scanning. |
| Alternative pointing   | Verify that applicable controls can be operated through alternative input.   |
| Braille output         | Verify that relevant information and component properties are available.     |
| Interaction continuity | Verify that application changes do not prevent continued interaction.        |
| Combined technologies  | Verify applicable interactions when assistive technologies are combined.     |

When interpreting and documenting findings, testers should distinguish accessibility barriers and failures against established accessibility requirements from limitations of the selected assistive technology and general interaction efficiency concerns. Findings primarily concerning the effort, time, or ease of interaction may require further evaluation using the approaches examined in [Usability Testing Level 1](../../usability_testing/1_level/1_usability_testing.md), unless they also introduce accessibility barriers or violate applicable accessibility requirements. Accessibility failure reports should identify the affected functionality, assistive technology, relevant device and software configuration, interaction mechanism, triggering action, expected and actual behavior, and applicable WCAG success criteria where relevant. Where users combine assistive technologies, evaluate representative combinations rather than assuming that successful individual interactions establish combined accessibility.

Although these evaluation activities provide evidence about the accessibility of individual components and interaction mechanisms, their combined behavior must also be examined throughout complete user processes to determine whether accessibility barriers prevent users from accomplishing their intended activities.

## Accessibility Testing of Complete User Processes

**Accessibility testing of complete user processes** examines whether users can achieve intended objectives through all the content, components, and application states involved in an activity. A process may involve navigation between views, data entry, validation, external services, and state transitions. While component and page evaluation help identify individual accessibility failures, process evaluation examines how these elements operate together and reveals barriers arising from their transitions and dependencies, including difficulties maintaining a meaningful interaction context.

In accordance with the complete processes requirement examined in [Web Content Accessibility Guidelines (WCAG)](../1_level/1_accessibility_testing.md#web-content-accessibility-guidelines-wcag), process evaluation should cover all participating pages and relevant interaction states. Process selection and prioritization should reflect business requirements, user objectives, and accessibility risks, with particular attention to essential functionality, financial transactions, authentication, personal information, and consequential decisions.

| User process         | Representative process boundaries                                    |
| -------------------- | -------------------------------------------------------------------- |
| Account registration | From opening the registration form to receiving confirmation.        |
| Authentication       | From initiating authentication to accessing protected functionality. |
| Product discovery    | From searching or browsing products to locating a suitable product.  |
| Product purchasing   | From selecting a product to receiving an order confirmation.         |
| Order management     | From locating an existing order to accessing or modifying it.        |
| Product return       | From selecting an eligible order to submitting a return request.     |
| Account management   | From opening account settings to confirming updated information.     |

Process boundaries should reflect the intended user objective rather than the technical organization of the application. A purchasing process may therefore include an externally hosted payment service when it is required to complete the purchase. If access restrictions or unavailable test environments prevent evaluation of a required external service, the limitation should be recorded rather than assuming accessibility. Within these boundaries, testers identify relevant steps, alternative paths, states, and dependencies using the principles of use case testing and state transition testing examined in [Accessibility Test Design and Preparation](#accessibility-test-design-and-preparation).

| Process condition    | Accessibility evaluation consideration                                   |
| -------------------- | ------------------------------------------------------------------------ |
| Main success path    | Users can complete the intended activity under expected conditions.      |
| Alternative path     | Users can select and complete supported alternative process options.     |
| Validation failure   | Users can identify and correct invalid or missing information.           |
| Operation failure    | Users can understand unsuccessful operations and available alternatives. |
| Recovery path        | Users can recover from interruptions or unsuccessful actions.            |
| Backward navigation  | Users can return to previous steps and modify information.               |
| Process interruption | Users can manage applicable time restrictions and interruptions.         |
| Process completion   | Users can identify the outcome and understand any required next actions. |

Accessibility barriers may appear only after an unsuccessful action or unexpected state change, such as a declined payment or correction of delivery information. To evaluate these conditions, testers select representative interaction mechanisms, assistive technologies, and presentation settings according to the established accessibility requirements rather than relying exclusively on conventional visual and pointer interaction.

| Interaction scenario      | Process evaluation objective                                            |
| ------------------------- | ----------------------------------------------------------------------- |
| Keyboard interaction      | Complete the activity without requiring pointer input.                  |
| Screen reader interaction | Complete the activity without depending on visual information.          |
| Touch interaction         | Complete the activity through supported touch mechanisms.               |
| Enlarged presentation     | Complete the activity using applicable zoom and text resizing settings. |
| Screen magnification      | Complete the activity within a restricted magnified viewing area.       |
| Voice control             | Complete the activity through supported spoken commands.                |
| Alternative input         | Complete the activity through representative alternative mechanisms.    |
| Reduced motion            | Complete the activity with nonessential motion disabled.                |

The applicability of these scenarios depends on the supported environments, process characteristics, and established accessibility scope. The same process may be evaluated through several interaction scenarios, while particular requirements may require separate measurements or implementation checks that cannot be established through process execution alone.

!!! example "Preparing Accessibility Evaluation of a Purchasing Process"

    An online shopping application allows customers to locate products, configure purchasing options, manage their shopping cart, provide delivery information, complete payment, and receive an order confirmation. Because purchasing represents essential functionality involving multiple application states and external dependencies, the tester selects it for accessibility evaluation and defines representative steps independently of any particular interaction mechanism.

    | Step | Process activity       | Expected process outcome                              |
    | ---- | ---------------------- | ----------------------------------------------------- |
    | 1    | Locate a product       | A suitable product is identified.                     |
    | 2    | Review product details | Relevant product information is available.            |
    | 3    | Select product options | Required purchasing options are selected.             |
    | 4    | Add product to cart    | The selected product is added to the shopping cart.   |
    | 5    | Review shopping cart   | Products, quantities, and prices can be reviewed.     |
    | 6    | Provide delivery data  | Required delivery information is accepted.            |
    | 7    | Select payment method  | An available payment method is selected.              |
    | 8    | Review order           | Order information can be reviewed and corrected.      |
    | 9    | Confirm purchase       | The financial transaction is completed.               |
    | 10   | Review confirmation    | The purchase outcome and order details are available. |

    Defining the steps and expected functional outcomes independently of the interaction mechanism allows them to be reused across evaluation scenarios. The tester then identifies applicable accessibility requirements, alternative paths, validation conditions, and supported configurations, and prepares test accounts, product information, delivery addresses, and payment test data before execution.

Accessibility requirements should be associated with the relevant process steps to establish what must be evaluated throughout the activity. This association supports traceability between the requirements, selected test conditions, and recorded evaluation results without requiring the same implementation checks to be repeated unnecessarily at every step.

!!! example "Associating Accessibility Requirements with Process Steps"

    For the purchasing process, the tester identifies representative accessibility requirements associated with particular activities.

    | Process activity         | Applicable WCAG success criteria                               |
    | ------------------------ | -------------------------------------------------------------- |
    | Locate a product         | 1.3.1 Info and Relationships, 2.4.4 Link Purpose (In Context). |
    | Review product details   | 1.1.1 Non-text Content, 1.3.1 Info and Relationships.          |
    | Select product options   | 2.1.1 Keyboard, 4.1.2 Name, Role, Value.                       |
    | Add product to cart      | 2.5.3 Label in Name, 4.1.3 Status Messages.                    |
    | Review shopping cart     | 2.4.3 Focus Order, 2.5.7 Dragging Movements where applicable.  |
    | Provide delivery data    | 1.3.5 Identify Input Purpose, 3.3.2 Labels or Instructions.    |
    | Correct input errors     | 3.3.1 Error Identification, 3.3.3 Error Suggestion.            |
    | Reuse delivery data      | 3.3.7 Redundant Entry.                                         |
    | Complete authentication  | 3.3.8 Accessible Authentication (Minimum) where applicable.    |
    | Review and confirm order | 3.3.4 Error Prevention (Legal, Financial, Data).               |
    | Review confirmation      | 4.1.3 Status Messages where applicable.                        |

    These associations represent selected evaluation requirements rather than an exhaustive list. Requirements concerning keyboard accessibility, visual presentation, and semantic structure may apply throughout the process, while others depend on the implemented functionality. For example, Dragging Movements becomes relevant when shopping cart functionality uses dragging, whereas Status Messages applies when confirmation is presented as a status message without a change of context.

The identified accessibility requirements can be maintained through the **Requirements Traceability Matrix**, while the **Test Coverage Matrix** supports the association of process scenarios, evaluation configurations, and executed checks. Once the scenarios and configurations have been established, testers should attempt to complete each selected process using the specified interaction mechanism. Switching to another interaction mechanism to overcome an accessibility barrier may support failure investigation and further evaluation of the remaining process steps, but it should not be treated as successful completion of the original evaluation scenario.

!!! example "Executing a Purchasing Process Through Keyboard Interaction"

    The tester evaluates the purchasing process using keyboard interaction without relying on a mouse or touchscreen, verifying whether required controls can be reached and operated, focus remains visible and meaningful, and navigation between steps preserves an understandable interaction sequence.

    | Process activity      | Accessibility evaluation objective                             |
    | --------------------- | -------------------------------------------------------------- |
    | Product selection     | Product options and purchasing controls can be operated.       |
    | Shopping cart review  | Quantities can be adjusted and products can be removed.        |
    | Delivery information  | Input fields can be reached, completed, and corrected.         |
    | Payment selection     | Available payment options can be selected.                     |
    | Order review          | Order information can be reviewed and modified.                |
    | Purchase confirmation | The transaction can be confirmed through keyboard interaction. |

    During payment selection, the tester discovers that a custom payment method component responds to pointer interaction but cannot be activated through the keyboard. The tester records the affected component, interaction sequence, and failure. Temporarily selecting the payment method with a mouse may allow investigation of the remaining steps, but the original keyboard scenario remains unsuccessful and any subsequent results must be distinguished from uninterrupted keyboard interaction.

Process evaluation should also examine whether users can understand and continue their activities when moving between application views or encountering changes in application state. These transitions may introduce accessibility barriers even when the individual views satisfy their respective implementation requirements. The applicable evaluation techniques for these transitions are examined in [Keyboard Accessibility and Focus Management](#keyboard-accessibility-and-focus-management), [Accessible Forms and Error Handling](#accessible-forms-and-error-handling), and [Dynamic Content and Status Messages](#dynamic-content-and-status-messages). Complete process evaluation combines these techniques to determine whether accessibility is maintained across successive activities.

| Process transition       | Accessibility consideration                                         |
| ------------------------ | ------------------------------------------------------------------- |
| Navigation to a new view | Users can identify the newly presented content and context.         |
| Dialog opening           | The dialog and its available interaction mechanisms are accessible. |
| Dialog closing           | Users can return to an appropriate interaction location.            |
| Form submission          | The submission outcome and any required next actions are clear.     |
| Validation failure       | Users can locate affected fields and continue correction.           |
| External service return  | Users can understand the resulting process state.                   |
| Backward navigation      | Relevant information and interaction context remain available.      |

!!! example "Evaluating a Payment Failure and Recovery Through a Screen Reader"

    An online shopping application redirects customers to a payment service and returns them to the application, where a declined payment produces an explanation and an opportunity to select another payment method. The tester evaluates this recovery path using a screen reader and representative payment test data that produces a declined transaction.

    | Process condition     | Expected accessibility behavior                                   |
    | --------------------- | ----------------------------------------------------------------- |
    | Payment initiated     | The transition to the payment service is understandable.          |
    | Payment declined      | The unsuccessful transaction outcome is communicated.             |
    | Return to application | The current process state and available actions are identifiable. |
    | Select another method | An alternative payment method can be located and operated.        |
    | Retry payment         | The transaction can be attempted again.                           |
    | Payment completed     | The successful outcome and order information are accessible.      |

    If a payment failure is displayed visually without appropriate accessibility communication, the tester investigates whether users can identify the available recovery path. The evaluation also examines whether previously entered information remains available and whether users can continue without unnecessarily repeating completed activities, since communicating an error alone does not establish that the recovery process is understandable and operable.

Functional and accessibility outcomes must be evaluated separately because a successful business operation may still fail to communicate its result or depend on an interaction mechanism unavailable to the user.

| Functional outcome | Accessibility outcome | Interpretation                                                      |
| ------------------ | --------------------- | ------------------------------------------------------------------- |
| Successful         | Satisfactory          | The activity succeeds under the evaluated accessibility conditions. |
| Successful         | Unsatisfactory        | The activity succeeds but an accessibility requirement is not met.  |
| Unsuccessful       | Satisfactory          | The unsuccessful outcome and applicable recovery are accessible.    |
| Unsuccessful       | Unsatisfactory        | The unsuccessful outcome also introduces an accessibility barrier.  |

A declined payment may be the expected functional outcome of a negative test scenario, with satisfactory accessibility if the failure and recovery mechanisms are accessible. Conversely, a successful payment may still involve inaccessible controls or an unavailable confirmation. Even independent process completion does not establish satisfaction of all applicable requirements, since insufficient contrast, inappropriate accessible names, or disruptive announcements may remain present. The following categories describe how such barriers can affect process interaction.

| Process impact          | Description                                                                     |
| ----------------------- | ------------------------------------------------------------------------------- |
| Completion prevented    | The user cannot complete the intended activity through the evaluated mechanism. |
| Functionality limited   | Particular options or alternative paths remain unavailable.                     |
| Recovery prevented      | The user cannot recover from an error or interruption.                          |
| Information unavailable | Relevant information cannot be perceived or understood.                         |
| Interaction disrupted   | The activity can continue but accessibility failures interrupt interaction.     |
| Additional effort       | The activity requires unnecessary navigation, repetition, or interaction.       |

These categories describe observed process impacts rather than a universal defect severity classification. Severity depends on applicable requirements, affected users, functionality importance, accessible alternatives, and established defect management criteria. Additional effort without a violated accessibility requirement may instead represent an accessibility-related usability concern. To preserve these distinctions, evaluation records should capture both the process outcome and constituent accessibility checks, since either alone may conceal important findings.

!!! example "Recording Accessibility Evaluation Across Process Scenarios"

    The purchasing process is evaluated through several representative interaction scenarios. The tester records both the process completion outcome and the results of the applicable accessibility checks.

    | Scenario ID | Interaction scenario | Process outcome | Accessibility evaluation result |
    | ----------- | -------------------- | --------------- | ------------------------------- |
    | APS-01      | Keyboard interaction | Not completed   | Failed                          |
    | APS-02      | Screen reader        | Completed       | Failed                          |
    | APS-03      | Touch interaction    | Completed       | Passed                          |
    | APS-04      | Browser zoom         | Completed       | Passed                          |
    | APS-05      | Voice control        | Not evaluated   | Not evaluated                   |

    In APS-01, an inaccessible payment method control prevents keyboard completion, whereas APS-02 is completed despite a status message failing to communicate a relevant update. Both scenarios therefore contain accessibility failures. APS-03 and APS-04 satisfy the checks within their respective scopes, while APS-05 remains unevaluated because the voice control environment is unavailable. These illustrative results cover selected scenarios and checks rather than establish WCAG conformance for the entire purchasing process.

Browser automation supports repeatable navigation, data entry, state verification, and accessibility checks at relevant process steps, while direct interaction remains necessary to determine whether users can understand the presented information, maintain their context, and complete the activity using the selected assistive technology. Complete process scenarios can be maintained through the **Use Case Testing**, **Test Conditions**, and **Test Preparation** worksheets of the **Test Analysis, Design and Implementation** workbook, with individual accessibility checks recorded in the **Test Checklist** worksheet and associated with relevant process activities. Execution results can be recorded in the **Test Execution Report**, while the **Requirements Traceability Matrix** and **Test Coverage Matrix** support the identification of evaluated and unevaluated requirements, process conditions, and interaction scenarios.

Accessibility failures identified during process evaluation should be documented in the **Defect Register**, including the affected process, scenario, step, applicable success criterion, evaluation configuration, and interaction sequence. The documentation should also describe the effect on process completion, available recovery mechanisms, and any alternative interaction used to continue testing. These records provide the basis for investigating accessibility failures, assessing evaluation coverage, and interpreting overall accessibility results, which we examine in the following section.

## Accessibility Failure Investigation and Evaluation

**Accessibility failure investigation and evaluation** establishes whether observed barriers violate applicable requirements, identifies their causes and user impact, and interprets the resulting evidence within the defined evaluation scope. Observations from automated analysis, manual interaction, implementation inspection, assistive technologies, and users with disabilities require investigation appropriate to the evidence available.

| Observation source        | Representative observation                               | Additional investigation                            |
| ------------------------- | -------------------------------------------------------- | --------------------------------------------------- |
| Automated analysis        | An interactive element has no accessible name.           | Confirm the element's purpose and computed name.    |
| Visual inspection         | Text appears to have insufficient contrast.              | Measure contrast under the applicable conditions.   |
| Manual interaction        | A control cannot be operated through the keyboard.       | Examine focusability and keyboard event handling.   |
| Implementation inspection | An ARIA property appears inconsistent with the UI state. | Verify the actual state and accessibility exposure. |
| Assistive technology      | A confirmation message is not announced.                 | Examine the live region and interaction sequence.   |
| User evaluation           | A user cannot locate an available recovery mechanism.    | Investigate the barriers affecting the interaction. |

A finding should be reproduced under the relevant application state and evaluation configuration, then assessed against the applicable normative requirement. The complementary methods examined in [Accessibility Testing Tools and Automation](#accessibility-testing-tools-and-automation) help distinguish implementation failures from environmental limitations. As explained in [Web Content Accessibility Guidelines (WCAG)](../1_level/1_accessibility_testing.md#web-content-accessibility-guidelines-wcag), informative [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) and [Techniques for WCAG 2.2](https://www.w3.org/WAI/WCAG22/Techniques/) resources support interpretation, but alternative implementations may satisfy the same normative criterion.

!!! example "Investigating an Inaccessible Shopping Cart Control"

    An automated accessibility analyzer identifies a shopping cart control without an accessible name. The control visually displays a trash icon and removes a product when activated.

    ```html
    <button type="button" onclick="removeProduct()">
      <svg aria-hidden="true">
        <!-- Trash icon -->
      </svg>
    </button>
    ```

    The tester examines the component through browser developer tools and confirms that it is exposed as a button without an accessible name, while screen reader testing confirms that the control can be reached but its purpose is not communicated. Together, these findings establish a failure of WCAG 2.2 Success Criterion [4.1.2 Name, Role, Value (Level A)](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value.html) because the component lacks a programmatically determinable name. One possible correction is to provide an accessible name that identifies the action and, where necessary, the affected product.

    ```html
    <button type="button"
            aria-label="Remove Wireless Headphones from cart"
            onclick="removeProduct()">
      <svg aria-hidden="true">
        <!-- Trash icon -->
      </svg>
    </button>
    ```

    Confirmation testing should establish whether the corrected accessible name is exposed correctly and remains consistent with the affected product when shopping cart content changes, using the same complementary inspection and interaction techniques.

Accessibility failures may originate from different parts of the application or its supporting environment. Identifying the likely cause supports communication with the responsible development team and helps determine whether similar problems may occur elsewhere.

| Investigation area        | Representative cause                                                      |
| ------------------------- | ------------------------------------------------------------------------- |
| Content                   | Missing text alternatives, inaccurate captions, or unclear instructions.  |
| Semantic implementation   | Incorrect element roles, accessible names, states, or relationships.      |
| Visual presentation       | Insufficient contrast, clipped text, or obscured focus indicators.        |
| Interaction behavior      | Missing keyboard support, inaccessible gestures, or incorrect activation. |
| State management          | Accessibility properties that do not reflect the current state.           |
| Dynamic communication     | Missing, outdated, or unnecessarily repeated status announcements.        |
| Application configuration | Accessibility behavior that changes under particular settings.            |
| External dependencies     | Accessibility problems introduced by third-party components or services.  |
| Platform compatibility    | Inconsistent behavior across browsers or assistive technologies.          |

These investigation areas describe possible sources of accessibility problems rather than mutually exclusive defect categories. A single failure may involve several areas because semantic implementation, visual presentation, and interaction behavior frequently depend on one another. Investigation should therefore distinguish the observable failure from its suspected or confirmed underlying cause. For example, a screen reader may announce an incorrect component state because the application does not update an ARIA property, but similar behavior may also result from browser accessibility mapping or assistive technology limitations. The cause should not be treated as confirmed until sufficient supporting evidence is available.

!!! example "Investigating an Inconsistent Component State"

    An online shopping application provides an expandable delivery information panel. The tester observes that a screen reader continues to communicate the panel as collapsed after the panel becomes visible. To determine whether the problem originates from the application or the screen reader, the tester examines the component at several points during interaction.

    | Investigation condition | Expected behavior            | Observed behavior            |
    | ----------------------- | ---------------------------- | ---------------------------- |
    | Initial visual state    | Panel is collapsed.          | Panel is collapsed.          |
    | Initial ARIA state      | `aria-expanded="false"`      | `aria-expanded="false"`      |
    | Activate control        | Panel becomes visible.       | Panel becomes visible.       |
    | Updated ARIA state      | `aria-expanded="true"`       | `aria-expanded="false"`      |
    | Screen reader output    | Expanded state is available. | Collapsed state is reported. |

    The investigation establishes that the visual state changes correctly while the programmatically exposed state remains unchanged, resulting in a failure of Success Criterion 4.1.2 Name, Role, Value. The screen reader behavior is therefore a consequence of the inconsistent application state rather than evidence of a separate screen reader defect. The tester should also examine whether the same expandable component is reused elsewhere because the underlying implementation problem may affect multiple locations.

Accessibility evaluation frequently reveals recurring failures within shared components, templates, stylesheets, or application libraries. Recording each affected location as an unrelated defect may obscure the common implementation problem and introduce unnecessary duplication. Where sufficient evidence establishes a shared cause, related occurrences can be associated with a common defect while retaining information about their affected locations, application states, and accessibility requirements. Conversely, visually similar failures should not automatically be grouped when their underlying causes or required corrections differ. When establishing these relationships, testers should also consider that a single implementation defect may cause several success criteria to fail, while the same success criterion may be violated by several unrelated implementation defects. Defect reporting and requirements evaluation should therefore preserve these relationships without treating the number of failed requirements as equivalent to the number of implementation defects. Based on the available evidence, accessibility observations can then be classified according to the established evaluation criteria.

| Finding classification          | Description                                                                  |
| ------------------------------- | ---------------------------------------------------------------------------- |
| Confirmed accessibility failure | Evidence establishes that an applicable accessibility requirement is unmet.  |
| Potential accessibility failure | An observation indicates a possible failure requiring further investigation. |
| Accessibility-related usability | An interaction barrier exists without an established requirement violation.  |
| Compatibility limitation        | Accessibility behavior is restricted under particular configurations.        |
| Evaluation limitation           | Available evidence or evaluation conditions are insufficient.                |

These classifications support the interpretation of findings but do not replace the defect management process. A compatibility limitation may also constitute a confirmed accessibility failure when it prevents access through an environment included in the application's accessibility requirements, while accessibility-related usability concerns may require correction when additional requirements beyond WCAG have been established. Consequently, the absence of a corresponding WCAG failure does not necessarily establish that the application's accessibility objectives have been achieved. Beyond determining the classification of an identified problem, testers should assess its impact on users' ability to perceive information, understand content, operate functionality, or complete intended activities. Use the process impact categories established in [Accessibility Testing of Complete User Processes](#accessibility-testing-of-complete-user-processes) together with the following severity considerations.

| Impact factor           | Assessment consideration                                                  |
| ----------------------- | ------------------------------------------------------------------------- |
| Affected users          | Accessibility needs and interaction mechanisms affected by the failure.   |
| Affected functionality  | Importance of the information or functionality that becomes inaccessible. |
| Process impact          | Effect on completing an activity or recovering from an error.             |
| Accessible alternatives | Availability and practicality of alternative interaction mechanisms.      |
| Occurrence frequency    | Conditions and frequency with which users encounter the failure.          |
| Application extent      | Number of affected components, pages, views, or processes.                |
| Potential consequences  | Possible data loss, financial consequences, or health risks.              |

These factors support the determination of defect severity and correction priority according to the established defect management criteria. WCAG conformance levels should not be used as severity classifications because a Level AA failure may prevent completion of an essential process.

!!! example "Comparing Accessibility Failure Impacts"

    Accessibility evaluation of an online shopping application identifies three failures affecting different parts of the purchasing process.

    | Observed failure                         | WCAG level | Potential user impact                                  |
    | ---------------------------------------- | ---------- | ------------------------------------------------------ |
    | Payment option cannot be selected        | A          | Prevents purchase through keyboard interaction.        |
    | Essential checkout text lacks contrast   | AA         | Prevents some users from reading required information. |
    | Promotional image lacks alternative text | A          | Prevents access to relevant promotional information.   |

    The first failure prevents completion of an essential process through a supported interaction mechanism. The second may also prevent successful completion if users cannot perceive the required checkout information. The third restricts access to promotional information but may have a different effect on the purchasing process. These differences illustrate why relative severity should be determined from actual consequences and established project criteria rather than WCAG conformance levels alone.

Accessibility findings should be recorded in the **Defect Register** using the established reporting process. In addition to the usual reproduction information, identify the applicable success criterion, affected interaction mechanism, evaluation configuration, user impact, and any suspected or confirmed accessibility-specific cause. Select evidence that demonstrates the particular barrier rather than relying on a screenshot for behavior that is not visually observable.

| Evidence type               | Representative application                                              |
| --------------------------- | ----------------------------------------------------------------------- |
| Screenshot                  | Demonstrates visual presentation or layout problems.                    |
| Screen recording            | Demonstrates interaction sequences and dynamic application behavior.    |
| HTML or ARIA inspection     | Demonstrates relevant semantic properties and relationships.            |
| Accessibility tree          | Demonstrates information exposed through the browser.                   |
| Assistive technology output | Demonstrates information communicated during interaction.               |
| Measurement result          | Demonstrates contrast ratios, target dimensions, or timing conditions.  |
| Automated analysis          | Provides detected violations and associated implementation information. |

Evidence should be sufficiently specific to support the reported finding without unnecessarily exposing personal information, authentication credentials, payment information, or other sensitive test data.

!!! example "Reporting an Accessibility Failure"

    The tester identifies a payment method control that cannot be operated through keyboard interaction during the purchasing process.

    | Reporting field     | Recorded information                                                 |
    | ------------------- | -------------------------------------------------------------------- |
    | Defect ID           | DEF-ACC-01                                                           |
    | Summary             | Payment method cannot be selected through keyboard interaction.      |
    | Requirement         | WCAG 2.2 SC 2.1.1 Keyboard (Level A).                                |
    | Affected process    | Product purchasing.                                                  |
    | Affected location   | Checkout payment method selection.                                   |
    | Configuration       | Windows, Firefox, keyboard interaction.                              |
    | Preconditions       | A product is in the cart and checkout has reached payment selection. |
    | Expected result     | The payment method can be reached and selected using the keyboard.   |
    | Actual result       | The payment method responds only to pointer interaction.             |
    | User impact         | Users relying on keyboard input cannot complete the purchase.        |
    | Supporting evidence | Interaction recording and component implementation inspection.       |

    The reproduction steps describe navigation to the payment selection view, attempts to reach and activate the available payment method through the keyboard, and comparison with pointer interaction. During actual execution, the tester records the exact application and browser versions and assigns severity and priority according to the established project criteria, considering the effect on completion of the purchasing activity.

After correction, testers should repeat the original accessibility checks under the relevant configuration and examine affected dependencies. For the payment control example, regression coverage should include pointer interaction, focus order, accessible states, and other locations using the same component. The resulting evidence contributes to the evaluation of requirement satisfaction within the defined scope but does not independently establish conformance. Requirement evaluation outcomes can be classified using the following statuses.

| Evaluation status | Interpretation                                                          |
| ----------------- | ----------------------------------------------------------------------- |
| Satisfied         | Sufficient evidence establishes satisfaction within the defined scope.  |
| Not satisfied     | Evidence establishes at least one failure within the defined scope.     |
| Not applicable    | The criterion does not apply to the evaluated content or functionality. |
| Not evaluated     | Evaluation of the criterion has not been performed.                     |
| Inconclusive      | Available evidence is insufficient to establish a definitive result.    |

These statuses describe accessibility requirement evaluation rather than individual test execution outcomes. A passed check may leave the corresponding criterion inconclusive when other applicable content or configurations remain unevaluated, whereas a confirmed failure establishes that the criterion is not satisfied within the defined scope. The **Not applicable** status requires an applicability assessment rather than merely the absence of findings. For example, a requirement concerning prerecorded video captions may be inapplicable to an application containing no applicable prerecorded synchronized media.

!!! example "Evaluating Selected Accessibility Requirements"

    An online shopping application is evaluated against selected WCAG 2.2 Level A and Level AA success criteria within an established scope.

    | Success criterion               | Evaluation status | Evaluation basis                                        |
    | ------------------------------- | ----------------- | ------------------------------------------------------- |
    | 1.1.1 Non-text Content          | Satisfied         | Applicable non-text content has been evaluated.         |
    | 1.4.3 Contrast (Minimum)        | Not satisfied     | Insufficient checkout text contrast was identified.     |
    | 1.2.2 Captions (Prerecorded)    | Not applicable    | No applicable prerecorded synchronized media exists.    |
    | 2.1.1 Keyboard                  | Not satisfied     | Payment selection cannot be operated by keyboard.       |
    | 3.3.2 Labels or Instructions    | Satisfied         | Applicable form labels and instructions were evaluated. |
    | 4.1.3 Status Messages           | Inconclusive      | Some dynamic application states remain unevaluated.     |
    | 3.3.8 Accessible Authentication | Not evaluated     | Authentication evaluation has not been performed.       |

    The identified failures prevent a positive Level AA conformance conclusion for the affected content and processes, while the unevaluated and inconclusive requirements demonstrate that the evaluation remains incomplete.

The relationships between accessibility requirements, test conditions, executed checks, and identified failures can be maintained through the **Requirements Traceability Matrix** and **Test Coverage Matrix**, supporting the identification of evaluated requirements, remaining coverage gaps, and available evaluation evidence. The corresponding requirement evaluation results can be consolidated in the **Quality Evaluation** worksheet of the **Software Quality Analysis and Evaluation** workbook using the principles examined in [Quality Evaluation Criteria and Methods](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-evaluation-criteria-and-methods). To complement the interpretation of these results, accessibility measurements and metrics may provide additional information about evaluation progress, identified failures, and changes in accessibility quality, provided that the measurement entities, evaluation boundaries, and calculation rules are clearly defined.

| Accessibility metric             | Measurement objective                                                                  |
| -------------------------------- | -------------------------------------------------------------------------------------- |
| Requirements evaluation coverage | Measures the proportion of applicable requirements with definitive evaluation results. |
| Accessibility check pass rate    | Measures the proportion of completed checks that have passed.                          |
| Confirmed accessibility failures | Measures the number of distinct confirmed accessibility defects.                       |
| Affected content coverage        | Measures the extent of evaluated pages, views, or components.                          |
| Process scenario coverage        | Measures the proportion of planned accessibility scenarios evaluated.                  |
| Failure resolution rate          | Measures the proportion of identified failures confirmed as corrected.                 |

These metrics describe different characteristics of accessibility evaluation and should not be combined into an overall accessibility percentage without an explicitly defined and justified evaluation model. One such metric, accessibility requirements evaluation coverage, measures the proportion of identified applicable requirements for which a definitive evaluation result has been established.

$$
C_{\text{requirements}} =
\frac{N_{\text{satisfied}} + N_{\text{not satisfied}}}
{N_{\text{applicable}}}
\times 100\%
$$

In this expression, $N_{\text{satisfied}}$ represents the number of applicable requirements evaluated as satisfied, $N_{\text{not satisfied}}$ represents the number evaluated as not satisfied, and $N_{\text{applicable}}$ represents the total number of identified applicable requirements within the established evaluation scope. Requirements classified as not evaluated or inconclusive remain part of the applicable requirement population but do not contribute to the numerator, while requirements established as not applicable are excluded. The metric is undefined when no applicable requirements have been identified.

!!! example "Calculating Accessibility Requirements Evaluation Coverage"

    An accessibility evaluation identifies 50 candidate requirements within the established scope. Five requirements are determined to be not applicable, leaving 45 applicable requirements.

    | Evaluation status | Number of requirements |
    | ----------------- | ---------------------- |
    | Satisfied         | 30                     |
    | Not satisfied     | 6                      |
    | Inconclusive      | 4                      |
    | Not evaluated     | 5                      |
    | Not applicable    | 5                      |
    | Total             | 50                     |

    The requirements evaluation coverage is calculated as follows.

    $$
    C_{\text{requirements}} =
    \frac{30 + 6}{45}
    \times 100\% = 80\%
    $$

    The result indicates that definitive evaluation outcomes have been established for 80% of the identified applicable requirements, including the six requirements evaluated as not satisfied. It does not indicate that the application is 80% accessible or that it satisfies 80% of WCAG. The six failed requirements must be considered when interpreting the overall results, while the remaining nine applicable requirements require additional evaluation before definitive results can be established.

When interpreting accessibility evaluation coverage, testers should consider whether the available evidence is sufficient to determine requirement satisfaction throughout the established scope rather than relying on individual successful checks. Conformance conclusions should follow the requirements established in [Web Content Accessibility Guidelines (WCAG)](../1_level/1_accessibility_testing.md#web-content-accessibility-guidelines-wcag). Accessibility evaluation results can be incorporated into the **Test Progress Report** and **Test Completion Report** to support decisions concerning corrective actions, additional testing, accessibility risks, and release readiness. Although acceptance of an unresolved accessibility risk may influence release decisions, it does not alter the corresponding requirement evaluation or conformance outcome.

Building on the practical techniques examined throughout this level, [Accessibility Testing Level 3](../3_level/3_accessibility_testing.md) addresses more complex interface implementations, advanced assistive technology interactions, broader automation capabilities, and comprehensive accessibility evaluation.
