# Level 2

## Table of Contents: Compatibility Testing

- [Compatibility Test Design and Preparation](#compatibility-test-design-and-preparation)
- [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation)
- [Browser Compatibility Testing](#browser-compatibility-testing)
- [Device and Display Compatibility Testing](#device-and-display-compatibility-testing)
- [Operating System Compatibility Testing](#operating-system-compatibility-testing)
- [Hardware and Peripheral Compatibility Testing](#hardware-and-peripheral-compatibility-testing)
- [Network Compatibility Testing](#network-compatibility-testing)
- [Software, Database, and Runtime Compatibility Testing](#software-database-and-runtime-compatibility-testing)
- [Configuration Compatibility Testing](#configuration-compatibility-testing)
- [Interoperability Testing](#interoperability-testing)
- [Co-existence Testing](#co-existence-testing)
- [Version Compatibility Testing](#version-compatibility-testing)
- [Installation, Upgrade, Downgrade, and Migration Compatibility Testing](#installation-upgrade-downgrade-and-migration-compatibility-testing)
- [Compatibility Testing of Complete User Processes](#compatibility-testing-of-complete-user-processes)
- [Compatibility Failure Investigation and Evaluation](#compatibility-failure-investigation-and-evaluation)

**Compatibility Testing Level 2** focuses on the practical application of testing techniques, tools, and automation across supported browsers, devices, operating systems, hardware, networks, software dependencies, and configurations. We also examine how to evaluate interoperability, co-existence, compatibility between versions, technological transitions, and complete user processes, as well as how to investigate compatibility failures and evaluate the resulting evidence against applicable requirements. Since these activities require systematic selection of technological conditions and software behavior to be evaluated, we begin with compatibility test design and preparation.

## Compatibility Test Design and Preparation

**Compatibility test design** establishes what software behavior must be evaluated and under which technological conditions. Applying the principles discussed in [Test Design Fundamentals](../../../../software_testing/test_case_design/test_design_fundamentals/test_design_fundamentals.md), testers derive test conditions from compatibility requirements, supported environments, interface contracts, architectural descriptions, dependency information, and product risks. The nature of these conditions determines which [Black-Box Testing Techniques](../../../../software_testing/test_case_design/black_box_testing/black_box_testing.md) are appropriate. Equivalence Partitioning helps select representative configuration values, while Boundary Value Analysis examines boundaries such as supported version ranges or viewport widths. Decision Table Testing addresses behavior determined by combinations of conditions, State Transition Testing examines changes in system state, and Use Case Testing evaluates complete interaction paths. These techniques can be complemented by [Experience-Based Testing Techniques](../../../../software_testing/test_case_design/experience_based_testing/experience_based_testing.md), including error guessing based on previous compatibility failures, exploratory testing, and checklist-based testing.

Technological conditions that may influence software behavior are represented through **configuration factors**, each with a set of possible values. For example, an operating system factor may contain Windows and Linux. A configuration assigns one value to each factor, while a **compatibility test matrix** organizes these combinations in rows and columns for two factors or as individually identified records for multiple factors. As factors and values are added, the number of possible combinations increases rapidly, a phenomenon known as **combinatorial explosion**. When all combinations are feasible, their total number is calculated as follows.

$$
N = \prod_{i=1}^{k} n_i
$$

In this expression, $N$ is the total number of configurations, $k$ is the number of factors, and $n_i$ is the number of values for factor $i$. The calculation assumes that every value can be combined with every value of the other factors. Where technological dependencies or platform restrictions prevent such combinations, **configuration constraints** define which combinations are feasible. Feasible but unsupported combinations must be distinguished from infeasible ones because requirements may specify fallback or rejection behavior under unsupported conditions.

!!! example "Applying Configuration Constraints"

    Consider a configuration model containing Windows and macOS as operating system values and Chrome and Safari as browser values. Of the four possible combinations, Windows with Safari is infeasible if the required Safari implementation is unavailable on Windows. The remaining three combinations are technically feasible, but their support status depends on the product support policy. If Chrome on macOS is excluded by that policy, it remains feasible but unsupported, leaving two supported configurations.

To preserve this distinction, the **Test Analysis, Design and Implementation** workbook can contain a **Configuration Factors** worksheet recording factors, values, and constraints, and a **Test Configurations** worksheet recording individual combinations, their support status, and unique identifiers. This separation allows the configuration model to be maintained independently of the selection of configurations for testing.

!!! example "Establishing a Compatibility Test Matrix"

    An online shopping system includes a service responsible for exchanging order information with external systems. Its compatibility requirements establish supported operating systems, IP versions, regional settings, and data exchange formats, from which the following records are derived for the Configuration Factors worksheet.

    | Configuration factor | Possible values               |
    | -------------------- | ----------------------------- |
    | Operating system     | Windows, Linux                |
    | IP version           | IPv4, IPv6                    |
    | Regional setting     | English (US), Lithuanian (LT) |
    | Data exchange format | JSON, XML                     |

    Assuming that all combinations of these factor values are feasible and supported, the total number of configurations is calculated as follows.

    $$
    N = 2 \times 2 \times 2 \times 2 = 16
    $$

    Each combination is assigned a unique configuration identifier and documented in the Test Configurations worksheet.

    | Configuration ID | Operating system | IP version | Regional setting | Data exchange format |
    | ---------------- | ---------------- | ---------- | ---------------- | -------------------- |
    | CFG-01           | Windows          | IPv4       | English (US)     | JSON                 |
    | CFG-02           | Windows          | IPv4       | English (US)     | XML                  |
    | CFG-03           | Windows          | IPv4       | Lithuanian (LT)  | JSON                 |
    | CFG-04           | Windows          | IPv4       | Lithuanian (LT)  | XML                  |
    | CFG-05           | Windows          | IPv6       | English (US)     | JSON                 |
    | CFG-06           | Windows          | IPv6       | English (US)     | XML                  |
    | CFG-07           | Windows          | IPv6       | Lithuanian (LT)  | JSON                 |
    | CFG-08           | Windows          | IPv6       | Lithuanian (LT)  | XML                  |
    | CFG-09           | Linux            | IPv4       | English (US)     | JSON                 |
    | CFG-10           | Linux            | IPv4       | English (US)     | XML                  |
    | CFG-11           | Linux            | IPv4       | Lithuanian (LT)  | JSON                 |
    | CFG-12           | Linux            | IPv4       | Lithuanian (LT)  | XML                  |
    | CFG-13           | Linux            | IPv6       | English (US)     | JSON                 |
    | CFG-14           | Linux            | IPv6       | English (US)     | XML                  |
    | CFG-15           | Linux            | IPv6       | Lithuanian (LT)  | JSON                 |
    | CFG-16           | Linux            | IPv6       | Lithuanian (LT)  | XML                  |

    Introducing another configuration factor with three possible values would increase the number of configurations to forty-eight, assuming that all combinations remain feasible.

    $$
    N = 2 \times 2 \times 2 \times 2 \times 3 = 48
    $$

As the number of configurations increases, evaluating every feasible combination may become impractical. **Configuration selection** addresses this problem by identifying combinations according to the required coverage, support commitments, product risks, and available testing resources.

| Configuration selection approach     | Description                                                                                                 |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| Exhaustive configuration testing     | Evaluating every feasible combination within the established testing scope.                                 |
| Representative configuration testing | Selecting combinations that represent relevant technological characteristics and operating conditions.      |
| Boundary version testing             | Selecting versions at or near the boundaries of established version support ranges.                         |
| Risk-based configuration selection   | Prioritizing combinations according to the likelihood and potential consequences of compatibility failures. |
| Pairwise testing                     | Selecting combinations that cover every feasible pair of values belonging to different factors.             |
| T-wise testing                       | Selecting combinations that cover every feasible interaction across a specified number of factors.          |

These approaches can be combined because no single selection criterion necessarily addresses all support commitments and product risks. For example, pairwise selection may be supplemented with widely used configurations, combinations associated with previous failures, or those required by contractual obligations. Risk-based prioritization is discussed in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md).

Pairwise and t-wise testing are forms of **combinatorial testing**, in which the *interaction strength* specifies how many factors are considered together. Pairwise testing uses a strength of two, while higher strengths cover more complex interactions and generally require more configurations. Tools such as [Microsoft PICT (Pairwise Independent Combinatorial Testing)](https://github.com/microsoft/pict) and [NIST ACTS (Advanced Combinatorial Testing System)](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software) generate combinations from specified factors, values, constraints, and interaction strengths. Their output must be assessed against the required coverage criteria, since pairwise coverage does not guarantee coverage of every interaction involving three or more factors.

!!! example "Pairwise Configuration Selection"

    Applying pairwise testing to the previously established configuration model allows the number of selected configurations to be reduced from sixteen to six while maintaining coverage of every feasible pair of values belonging to different configuration factors. The selection status and applied approach are recorded against the existing configuration identifiers in the Test Configurations worksheet.

    | Configuration ID | Operating system | IP version | Regional setting | Data exchange format |
    | ---------------- | ---------------- | ---------- | ---------------- | -------------------- |
    | CFG-01           | Windows          | IPv4       | English (US)     | JSON                 |
    | CFG-02           | Windows          | IPv4       | English (US)     | XML                  |
    | CFG-08           | Windows          | IPv6       | Lithuanian (LT)  | XML                  |
    | CFG-12           | Linux            | IPv4       | Lithuanian (LT)  | XML                  |
    | CFG-13           | Linux            | IPv6       | English (US)     | JSON                 |
    | CFG-15           | Linux            | IPv6       | Lithuanian (LT)  | JSON                 |

    To understand how these configurations provide pairwise coverage, consider the relationship between the operating system and IP version factors. Each possible pair of their values appears in at least one selected configuration.

    | Operating system | IPv4           | IPv6           |
    | ---------------- | -------------- | -------------- |
    | Windows          | CFG-01, CFG-02 | CFG-08         |
    | Linux            | CFG-12         | CFG-13, CFG-15 |

    Applying the same verification to the remaining pairs of configuration factors establishes whether the selected configurations collectively satisfy the required pairwise coverage.

Once configurations have been selected, test case design establishes the operations and expected results to be evaluated under those conditions. Configurations can be supplied as parameters to reusable test cases when the same behavior is required across environments, reducing duplication and maintenance effort. Environment-specific behavior may instead require separate test cases. Within the Test Analysis, Design and Implementation workbook, the **Test Conditions** worksheet records the identified conditions, while technique-specific worksheets contain the derived test cases. A **Combinatorial Testing** worksheet can associate these cases with selected configuration identifiers through a *test case and configuration assignment matrix*, where each applicable combination represents a planned execution.

!!! example "Compatibility Test Case Design and Configuration Assignment"

    Continuing with the order information exchange service, reusable test cases are derived from the identified compatibility test conditions, with their technological parameters supplied by the configurations selected through pairwise testing. The following table presents a simplified combined view of the Test Conditions and Combinatorial Testing worksheets.

    | Test condition ID | Test condition                | Test case ID | Test action                                            | Expected result                                                 |
    | ----------------- | ----------------------------- | ------------ | ------------------------------------------------------ | --------------------------------------------------------------- |
    | COND-01           | Service initialization        | TCID-001     | Start the order information exchange service.          | The service initializes successfully.                           |
    | COND-02           | External system communication | TCID-002     | Establish communication with an external system.       | Communication uses the selected IP version.                     |
    | COND-03           | Order information export      | TCID-003     | Export valid order information.                        | Order information is correctly exported in the selected format. |
    | COND-04           | Order information import      | TCID-004     | Import valid order information in the selected format. | Order information is correctly interpreted and stored.          |
    | COND-05           | Regional data preservation    | TCID-005     | Exchange order information containing regional data.   | Characters, dates, and monetary values retain their meaning.    |

    Assuming that all five test cases are applicable to each selected configuration, the following assignment matrix can be derived from the Combinatorial Testing worksheet, with each cell marked with `X` representing a planned test execution.

    | Test case ID | CFG-01 | CFG-02 | CFG-08 | CFG-12 | CFG-13 | CFG-15 |
    | ------------ | ------ | ------ | ------ | ------ | ------ | ------ |
    | TCID-001     | X      | X      | X      | X      | X      | X      |
    | TCID-002     | X      | X      | X      | X      | X      | X      |
    | TCID-003     | X      | X      | X      | X      | X      | X      |
    | TCID-004     | X      | X      | X      | X      | X      | X      |
    | TCID-005     | X      | X      | X      | X      | X      | X      |

    Since each test case is assigned to every selected configuration, reducing the number of configurations also reduces the number of planned test executions without changing the number of reusable test cases.

    | Configuration selection approach | Configurations | Reusable test cases | Planned test executions |
    | -------------------------------- | -------------- | ------------------- | ----------------------- |
    | Exhaustive configuration testing | 16             | 5                   | 80                      |
    | Pairwise testing                 | 6              | 5                   | 30                      |

    Pairwise configuration selection reduces the number of planned test executions by 62.5%. However, complete pairwise coverage within the selected configuration model does not necessarily establish equivalent coverage during test execution. For example, a test case that only initializes the service may not exercise interactions between regional settings and data exchange formats, even when both factors are included in its assigned configuration.

During test implementation, the **Test Preparation** worksheet records the readiness of test cases, data, and environments. Configuration identifiers connect executions in the **Test Execution Report** with findings in the **Defect Register**, while the **Requirements Traceability Matrix** and **Test Coverage Matrix** maintain requirement relationships and distinguish planned from achieved coverage. These records support the **Test Monitoring and Control** workbook and the assessment of compatibility requirements in the **Quality Evaluation** worksheet of the **Software Quality Analysis and Evaluation** workbook.

Maintaining these relationships as support policies, dependencies, and risks change helps determine which previous results remain relevant and which tests must be repeated. For each planned execution, the assigned configuration defines the technological conditions that must be reproduced, guiding the preparation of environments, test data, tools, and automation.

## Compatibility Testing Tools and Automation

Compatibility testing tools support configuration generation, environment preparation, test execution, and failure investigation. Their selection depends on the technological conditions established during test design and the evidence required to evaluate software behavior under those conditions.

| Tool category                   | Purpose                                                                                       | Examples                              |
| ------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------- |
| Browser developer tools         | Examining browser rendering, script execution, and network communication.                     | Chrome DevTools, Firefox DevTools     |
| Remote compatibility platforms  | Accessing different browser, operating system, and device combinations.                       | BrowserStack, Sauce Labs, LambdaTest  |
| Device emulators and simulators | Reproducing selected device characteristics and mobile operating environments.                | Android Emulator, Xcode Simulator     |
| Virtualization tools            | Establishing isolated environments with different operating systems and configurations.       | VirtualBox, VMware Workstation        |
| Containerization tools          | Establishing reproducible environments with different software dependencies and runtimes.     | Docker                                |
| Combinatorial testing tools     | Generating configuration combinations according to defined factors, values, and constraints.  | Microsoft PICT, NIST ACTS             |
| Browser automation tools        | Executing automated tests across selected browser configurations.                             | Selenium WebDriver, Playwright        |
| Mobile automation tools         | Executing automated tests across mobile devices and operating environments.                   | Appium                                |
| API testing tools               | Evaluating API behavior across interface versions, implementations, and data formats.         | Postman, REST Assured, Rentgen, Bruno |
| Network analysis tools          | Examining network communication and investigating protocol-related failures.                  | Wireshark, Fiddler                    |

As discussed in [Compatibility Testing Approaches](../1_level/1_compatibility_testing.md#compatibility-testing-approaches), physical and virtual environments reproduce different operating characteristics. When preparing environments locally or accessing them through remote compatibility platforms, testers must verify that the available configurations reproduce the conditions required by the corresponding test cases.

| Evaluation objective                      | Suitable environment                    | Verification before execution                             |
| ----------------------------------------- | ----------------------------------------| --------------------------------------------------------- |
| Responsive layout boundaries              | Browser viewport emulation              | Viewport dimensions and scaling.                          |
| Mobile keyboard and touch behavior        | Physical mobile device                  | Device model, OS, browser, and input settings.            |
| Operating system permissions              | Virtual or physical machine             | OS version, privileges, and file system settings.         |
| Runtime and dependency combinations       | Containers or virtual machines          | Runtime versions, dependencies, and host restrictions.    |
| Peripheral communication                  | Environment with actual hardware access | Equipment model, driver, and connection.                  |

The choice of environment directly influences the conclusions that can be drawn from test results. A successful test establishes evidence for the conditions reproduced during execution, but its results cannot automatically be applied to environments with different technological characteristics.

!!! example "Selecting Compatibility Testing Environments"

    An online shopping application must support desktop and mobile browsers. Although checkout testing using browser viewport emulation demonstrates that the delivery form fits within the available display area, it does not establish that the form remains usable when a mobile device displays its virtual keyboard. Testing the same checkout scenario on a physical mobile device may reveal that the keyboard obscures the confirmation control, preventing customers from continuing their purchases. Combining these environments allows testers to examine responsive layouts efficiently while addressing device-specific behavior that viewport emulation alone cannot adequately reproduce.

The configuration assignments established in [Compatibility Test Design and Preparation](#compatibility-test-design-and-preparation) provide the basis for **compatibility test automation**, allowing reusable tests to be executed under different technological conditions. Automation can support not only test execution but also environment preparation, result comparison, and evidence collection, with integration into continuous integration and delivery processes enabling repeated evaluation as software and its dependencies change.

| Automation application          | Purpose                                                                              |
| ------------------------------- | ------------------------------------------------------------------------------------ |
| Environment provisioning        | Automatically preparing environments with specified technologies and dependencies.   |
| Parameterized test execution    | Executing reusable tests with different configuration values.                        |
| Parallel test execution         | Executing tests simultaneously across independent environments.                      |
| Visual regression testing       | Identifying unexpected visual differences against reference images.                  |
| Interface contract verification | Detecting incompatible changes to interface contracts and exchanged information.     |
| Test evidence collection        | Recording execution results, screenshots, logs, and configuration information.       |

Automation is particularly suitable for repeatable operations with clearly defined expected results, while manual evaluation complements automated checks when presentation, platform-specific interactions, or physical equipment require direct examination. Reliable automated execution also depends on controlling the testing conditions, particularly when tests run simultaneously. Shared data and resources must be managed to prevent interference between executions, while environment definitions, dependencies, test scripts, expected results, and reference images must be maintained as supported technologies evolve.

When an automated compatibility test fails, the recorded execution conditions help distinguish a product defect from an incorrect test expectation, an unsupported configuration, or a testing infrastructure problem. Associating execution results with configuration identifiers also supports comparisons between affected and unaffected environments. For web applications, such comparisons frequently involve differences in browser implementations, rendering engines, and supported web technologies.

## Browser Compatibility Testing

**Browser compatibility testing**, also referred to as *cross-browser testing*, evaluates whether web applications satisfy applicable requirements across supported browsers and their versions. Although web technologies are based on common standards, browsers may differ in their support for Web APIs, JavaScript execution, security policies, and rendering behavior. These differences are partly influenced by the underlying browser technologies, including the *rendering engine*, which processes web content and determines its layout and visual presentation.

| Rendering engine | Typical desktop browser examples |
| ---------------- | -------------------------------- |
| Blink            | Chrome, Edge, Opera, Brave       |
| Gecko            | Firefox                          |
| WebKit           | Safari                           |

Browsers sharing a rendering engine may still differ in engine versions, supported features, settings, and security policies. Furthermore, the same browser product may use different underlying technologies across operating systems, particularly on mobile platforms. Configuration selection must therefore consider the browser product, version, operating system, and underlying browser technologies where relevant, rather than relying exclusively on rendering engines.

!!! example "Browser and Operating System Compatibility Matrix"

    An online shopping application has a support policy defining the browser and operating system combinations under which customers must be able to complete their purchases. These combinations can be documented in the **Test Configurations** worksheet of the **Test Analysis, Design and Implementation** workbook.

    | Operating system | Chrome    | Firefox     | Edge        | Safari      |
    | ---------------- | --------- | ----------- | ----------- | ----------- |
    | Windows          | Supported | Supported   | Supported   | Unavailable |
    | macOS            | Supported | Supported   | Supported   | Supported   |
    | Android          | Supported | Unsupported | Unsupported | Unavailable |
    | iOS              | Supported | Unsupported | Unsupported | Supported   |

    The matrix distinguishes combinations that the application must support from those that are technically available but outside its support policy and those that cannot be established. It represents an illustrative product support policy rather than the general availability of browser technologies. Specific browser and operating system versions must also be recorded to establish reproducible testing configurations.

Once the supported configurations have been identified, test conditions are derived from application features that depend on browser technologies. The evaluation should focus on the browser capabilities used by the application and the consequences of differences in their availability or behavior.

| Evaluation area         | Testing considerations                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------------------- |
| Content rendering       | Rendering of HTML elements, CSS properties, fonts, images, and multimedia content.                |
| Script execution        | Execution of JavaScript and browser-dependent application logic.                                  |
| Web API support         | Availability and behavior of browser-provided interfaces and capabilities.                        |
| Native browser controls | Behavior of form controls, date selectors, file selectors, and dialogs.                           |
| Navigation and history  | Page navigation, redirects, browser history, and restoration of page state.                       |
| Client-side storage     | Behavior of cookies, local storage, session storage, and IndexedDB.                               |
| Browser permissions     | Handling of permissions for location, camera, microphone, and notifications.                      |
| Browser policies        | Application behavior under applicable cookie restrictions, popup controls, and security policies. |
| File handling           | Behavior of file uploads, downloads, and browser-supported file formats.                          |
| Feature fallbacks       | Alternative application behavior when required browser capabilities are unavailable.              |

Resources such as [MDN Web Docs](https://developer.mozilla.org/) and [Can I use](https://caniuse.com/) help identify differences in feature support across browser versions and determine which application features require particular attention during testing. However, documented browser support does not guarantee that a feature can be used successfully within the application, since permissions, security policies, execution conditions, and implementation details may restrict its use. Applications can accommodate these differences through implementation approaches that preserve required functionality when particular browser capabilities are unavailable or restricted.

| Implementation approach | Description                                                                                          |
| ----------------------- | ---------------------------------------------------------------------------------------------------- |
| Feature detection       | Determines whether a browser capability is available before attempting to use it.                    |
| Progressive enhancement | Provides essential functionality while introducing additional capabilities where supported.          |
| Polyfills               | Provide alternative implementations of certain web platform features that are otherwise unavailable. |

The implementation approach influences the test conditions and expected results. When an application provides alternative functionality, testing must establish whether the appropriate behavior is selected according to browser capabilities and whether required operations remain available when the primary feature cannot be used.

!!! example "Evaluating Browser Feature Compatibility"

    An online shopping application allows customers to share product information using the Web Share API. When native sharing is available, the application opens the browser's sharing interface. If the feature is unavailable or cannot be used, customers can copy the product link through an alternative mechanism.

    | Browser condition                       | Expected application behavior                                |
    | --------------------------------------- | ------------------------------------------------------------ |
    | Native sharing supported and usable     | The native sharing interface opens when sharing is requested.|
    | Web Share API unavailable               | The alternative link copying mechanism is available.         |
    | Native sharing prevented by restrictions| The alternative link copying mechanism remains available.    |
    | Sharing operation cancelled by the user | The application remains usable without reporting success.    |
    | Sharing operation fails unexpectedly    | The failure is handled and the alternative remains available.|

    Checking only whether the Web Share API is available would not establish that the sharing functionality satisfies its requirements. The evaluation must also examine how the application responds when the browser exposes the API but prevents its successful use.

When application behavior differs across browsers, browser developer tools help investigate whether the failure is associated with unsupported technologies, differences in browser implementation, or incorrect application logic. Comparing information collected from affected and unaffected configurations can help narrow the investigation to the relevant technological differences.

| Developer tool capability | Application in browser compatibility testing                                     |
| ------------------------- | -------------------------------------------------------------------------------- |
| Element inspection        | Examining HTML structure, applied CSS rules, computed styles, and layout.        |
| Console inspection        | Identifying JavaScript errors, unsupported features, and browser warnings.       |
| Network inspection        | Investigating failed requests, redirects, resource loading, and blocked content. |
| Storage inspection        | Examining cookies, stored application data, and storage-related differences.     |
| Debugging                 | Investigating differences in application logic and browser API behavior.         |

Repeated browser compatibility evaluations can be automated using tools such as Selenium WebDriver and Playwright. Selenium WebDriver controls supported browser implementations through browser drivers, while Playwright supports Chromium, Firefox, and WebKit, as well as selected branded browsers such as Google Chrome and Microsoft Edge. Since testing an underlying browser engine does not necessarily reproduce the behavior of a particular browser product, testing WebKit through Playwright does not constitute testing Safari itself. Tool selection must therefore reflect whether the requirements concern underlying browser technologies or specific browser products and versions.

Automated functional checks can be complemented by *visual regression testing*, which compares captured screenshots with established reference images to identify unexpected presentation differences. Since browsers may render fonts, native controls, and graphical elements differently without violating requirements, browser-specific reference images and appropriate comparison tolerances may be necessary. Manual evaluation helps determine whether detected differences represent acceptable variations or affect required presentation and interaction.

However, browser implementations are not the only technological factors influencing application presentation and interaction. Differences in viewport dimensions, display properties, and available input mechanisms may produce compatibility failures even when the same browser is used, requiring additional device and display compatibility testing.

## Device and Display Compatibility Testing

**Device and display compatibility testing** evaluates whether software satisfies applicable requirements across supported devices, display characteristics, and input mechanisms. Device compatibility concerns capabilities such as touch input, cameras, and sensors, while display compatibility concerns the conditions under which information is presented. Since devices within the same category may differ in both respects, selecting appropriate test conditions requires examining their actual capabilities rather than relying exclusively on categories such as smartphones, tablets, and desktop computers.

| Display characteristic | Description                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Screen size            | Physical size of the display, commonly expressed as its diagonal measurement.        |
| Screen resolution      | Number of physical pixels across the width and height of the display.                |
| Viewport dimensions    | Width and height of the area available for rendering web content.                    |
| Pixel density          | Number of physical pixels per unit of physical length, commonly expressed in PPI.    |
| Device pixel ratio     | Ratio between physical pixels and CSS pixels under the current rendering conditions. |
| Display orientation    | Orientation of the display, commonly represented as portrait or landscape.           |

The distinction between physical display characteristics and viewport dimensions is particularly important for web applications because devices with identical screen resolutions may provide different rendering areas depending on display scaling, browser controls, and window dimensions. These differences, together with the device capabilities used by the application, determine the relevant areas of compatibility evaluation.

| Evaluation area         | Testing considerations                                                                         |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| Responsive layouts      | Layout adaptation across supported viewport dimensions and responsive breakpoints.             |
| Dynamic display changes | Layout adaptation and state preservation during window resizing and orientation changes.       |
| Display scaling         | Application rendering under supported operating system display scaling settings.               |
| Graphical rendering     | Presentation of images, icons, and graphical elements across different pixel densities.        |
| Device capabilities     | Availability and behavior of required cameras, sensors, and device-specific services.          |
| Input capabilities      | Application behavior across devices with different supported input mechanisms.                 |
| Virtual keyboards       | Application adaptation to changes in the available display area when virtual keyboards appear. |
| Display restrictions    | Adaptation to screen cutouts, display safe areas, and system interface elements.               |

Web applications commonly accommodate differences in available rendering space through *responsive web design*, which uses flexible layouts, adaptable graphical elements, and conditional layout rules, often implemented through CSS media queries. Since layout failures may occur both within individual viewport ranges and at the boundaries between them, testing should combine representative viewport dimensions with Boundary Value Analysis around defined responsive breakpoints. These conditions should also be evaluated during ongoing operations to determine whether resizing a window or changing device orientation interrupts the operation or causes application state to be lost.

!!! example "Evaluating Responsive Checkout Behavior"

    An online shopping application displays checkout information using a two-column layout when the viewport width is at least 768 CSS pixels and a single-column layout below this boundary.

    | Viewport width | Expected layout |
    | -------------- | --------------- |
    | 767 CSS pixels | Single-column   |
    | 768 CSS pixels | Two-column      |
    | 769 CSS pixels | Two-column      |

    The selected boundary values and corresponding test cases can be documented in the **Boundary Value Analysis** worksheet of the **Test Analysis, Design and Implementation** workbook. Testing each width independently establishes whether the correct layout is displayed, while changing the viewport width after entering delivery information helps determine whether the transition between layouts preserves the entered data.

Correct layout adaptation does not necessarily establish that graphical elements are rendered with sufficient quality because displays may differ in pixel density and scaling even when the available viewport dimensions remain unchanged. Applications can accommodate these differences through scalable vector graphics or alternative image resources, with testing examining whether graphical elements retain their intended dimensions and visual quality under supported rendering conditions.

!!! example "Evaluating Graphical Rendering Across Pixel Densities"

    An online shopping application displays product thumbnails using a defined layout width of 200 CSS pixels and provides alternative image resources for different device pixel ratios.

    | Device pixel ratio | Intended image resource width | Rendered layout width |
    | ------------------ | ----------------------------- | --------------------- |
    | 1                  | 200 image pixels              | 200 CSS pixels        |
    | 2                  | 400 image pixels              | 200 CSS pixels        |
    | 3                  | 600 image pixels              | 200 CSS pixels        |

    Although the thumbnails occupy the same layout width under all three conditions, displaying a low-resolution image on a high-density display may reduce its visual quality. The evaluation therefore examines whether appropriate image resources are selected without introducing unexpected changes to layout dimensions or graphical presentation.

Device capabilities introduce additional compatibility conditions that cannot be determined from display characteristics alone. Mouse, touch, and stylus input may generate different events, requiring tests of operations that depend on these events, including switching between input mechanisms on devices that support several of them. Similarly, functionality that relies on cameras or sensors must be evaluated according to their availability, supported capabilities, and required alternative behavior when access is unavailable or restricted. Some input mechanisms also influence presentation directly, particularly when virtual keyboards reduce or partially obscure the available display area.

!!! example "Evaluating Virtual Keyboard Compatibility"

    A customer enters delivery information into the checkout form using a smartphone. Although the form is displayed correctly before data entry, selecting an input field causes the virtual keyboard to appear and partially obscure the checkout interface. Testing examines whether the customer can access the required form controls, continue entering information, and complete checkout without losing entered data when the keyboard appears or is dismissed.

As discussed in [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation), the selected testing environment must reproduce the characteristics required by each test condition. Viewport emulation and automated checks support repeated evaluation of responsive layouts, while physical devices may be necessary for examining actual input events, virtual keyboard behavior, cameras, sensors, and display restrictions.

Although these evaluations may overlap with accessibility and usability testing, their objectives differ. Compatibility testing examines whether required functionality and interaction remain available across supported technological conditions, while accessibility and usability testing evaluate the corresponding accessibility requirements and usability outcomes. Since applications access many device capabilities through platform-specific interfaces and services, investigating device compatibility failures may also require examining the behavior of the underlying operating system.

## Operating System Compatibility Testing

**Operating system compatibility testing** evaluates whether software satisfies applicable requirements across supported operating systems and their versions. Differences in file management, process management, memory allocation, networking, and hardware access may influence application behavior depending on how the application interacts with the underlying operating system. Native applications often depend directly on platform interfaces and services, whereas web applications typically access client operating system capabilities through browsers, although their server components may depend directly on operating system services.

| Evaluation area           | Testing considerations                                                                 |
| ------------------------- | -------------------------------------------------------------------------------------- |
| Operating system versions | Availability and behavior of required system services across supported versions.       |
| System interfaces         | Compatibility with operating system APIs and system calls.                             |
| File system behavior      | Handling of file naming restrictions, path conventions, and case sensitivity.          |
| System permissions        | Application behavior under supported user privileges and resource access restrictions. |
| Process management        | Process creation, termination, communication, and coordination.                        |
| System resource access    | Application access to required memory, storage, and operating system resources.        |
| Platform integration      | Interaction with operating system notifications, clipboard services, and file dialogs. |
| Application lifecycle     | Application behavior during suspension, resumption, and background execution.          |

Applications may accommodate differences between operating systems through platform-independent libraries, abstraction layers, or platform-specific implementations. Compatibility testing should therefore address both functionality that must behave consistently across platforms and operations whose behavior depends on particular operating system services. Differences in implementation or interaction do not necessarily represent compatibility failures, provided that the resulting behavior satisfies the requirements established for each supported platform.

!!! example "Evaluating File System Compatibility"

    An online shopping application generates product catalogue exports and stores them on the server. The development environment uses Windows with a case-insensitive file system configuration, while the supported production environment uses Linux with a case-sensitive file system configuration. The application references a directory named `Exports`, although the actual directory is named `exports`.

    | Operating system | File name handling | Evaluation result |
    | ---------------- | ------------------ | ----------------- |
    | Windows          | Case-insensitive   | Passed            |
    | Linux            | Case-sensitive     | Failed            |

    The export succeeds in the development environment because the file system treats both directory names as equivalent. However, the same operation fails in the production environment because the application incorrectly assumes that directory names are handled consistently across supported file system configurations.

Compatibility concerns arise not only from differences between operating systems but also from changes introduced across their versions. Updates may modify system interfaces, permission mechanisms, background execution rules, or the availability of platform services. When selecting versions for testing, particular attention should therefore be given to support boundaries and changes affecting application dependencies. This is especially important for operations that require access to protected system resources because permission mechanisms may differ between platforms and change across their versions.

!!! example "Evaluating Compatibility with Operating System Permissions"

    An online shopping application allows administrative users to export product catalogue information to a selected directory. Although these users are authorized to initiate the export within the application, the operation also depends on the operating system permissions of the process performing it. Testing must therefore account for the mechanisms through which each supported platform grants, restricts, or restores access to storage locations.

    | Operating condition                 | Expected application behavior                                |
    | ----------------------------------- | ------------------------------------------------------------ |
    | Write permission is granted         | The export file is created in the selected directory.        |
    | Write permission requires approval  | The application follows the applicable permission procedure. |
    | Write permission is denied          | The export is prevented and appropriate feedback is given.   |
    | Permission is restored after denial | The export can be completed when the operation is retried.   |

    Successful export under unrestricted conditions does not establish that the application handles platform-specific permission restrictions correctly. The evaluation must also determine whether the application responds appropriately when access is restricted or changes during operation.

Operating systems may also influence application behavior through rules governing suspension, resumption, and background execution. Compatibility testing should examine whether ongoing operations are preserved, interrupted, or resumed according to the requirements of each supported platform. For example, when an order management application returns from suspension, it may need to restore or refresh the current order without submitting the same operation twice. The evaluation must distinguish restrictions imposed by the operating system from application failures caused by incorrect handling of those restrictions.

Virtual machines support repeated evaluation across operating system versions, permission settings, and file system configurations, while physical environments may be necessary when platform services or application lifecycle behavior cannot be reproduced adequately. Comparing results across configurations helps determine whether observed failures are associated with operating system differences or other technological factors. Since applications may also depend on processor architectures, hardware capabilities, and connected equipment, these factors require further consideration through hardware and peripheral compatibility testing.

## Hardware and Peripheral Compatibility Testing
