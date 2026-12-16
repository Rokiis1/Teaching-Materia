# Level 2

## Table of Contents: Compatibility Testing

- [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation)
- [Compatibility Test Design and Preparation](#compatibility-test-design-and-preparation)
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

**Compatibility Testing Level 2** focuses on the practical application of compatibility testing techniques and tools across different technological targets and operational scenarios. We examine how testing environments are established, how representative configurations are selected, and how software compatibility is evaluated across supported browsers, devices, operating systems, hardware, networks, software dependencies, and configurations. We also explore techniques for evaluating interoperability, co-existence, compatibility between versions, and compatibility during installation, upgrades, and migration. These activities are complemented by the investigation of compatibility failures and the evaluation of testing results against applicable requirements and established support conditions.

## Compatibility Testing Tools and Automation

Compatibility testing often requires access to multiple operating environments, technologies, software versions, and configurations that cannot be adequately evaluated using a single testing environment. Testing tools help establish these conditions, generate configuration combinations, execute tests, observe software behavior, and collect information necessary for investigating compatibility failures. The selection of tools depends on the compatibility targets, applicable requirements, required environmental fidelity, and available testing resources.

| Tool category                   | Purpose                                                                                              | Examples                             |
| ------------------------------- | ---------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Browser developer tools         | Examining browser behavior, rendering, network communication, and client-side execution.             | Chrome DevTools, Firefox DevTools    |
| Remote compatibility platforms  | Accessing combinations of browsers, operating systems, and physical or virtual devices.              | BrowserStack, Sauce Labs, LambdaTest |
| Device emulators and simulators | Reproducing selected device characteristics and mobile operating environments.                       | Android Emulator, Xcode Simulator    |
| Virtualization tools            | Establishing isolated environments with different operating systems and configurations.              | VirtualBox, VMware Workstation       |
| Containerization tools          | Establishing reproducible environments with different software dependencies and runtimes.            | Docker                               |
| Combinatorial testing tools     | Generating configuration combinations according to defined factors, values, and constraints.         | Microsoft PICT, NIST ACTS            |
| Browser automation tools        | Executing reusable automated tests across supported browsers, versions, and configurations.          | Selenium WebDriver, Playwright       |
| Mobile automation tools         | Executing reusable automated tests across supported mobile devices and operating environments.       | Appium                               |
| API testing tools               | Evaluating API behavior across supported interface versions, implementations, and data formats.      | Postman, REST Assured, Rentgen, Bruno|
| Network analysis tools          | Examining communication protocols and investigating compatibility-related network failures.          | Wireshark, Fiddler                   |

Not all tools used in compatibility testing are specifically designed for compatibility evaluation. General-purpose testing tools may also support functional, performance, security, and other testing activities, with their application to compatibility testing determined by the evaluation objectives and technological conditions being examined. For example, browser automation tools can execute the same test cases across different browser configurations, while API testing tools can evaluate whether existing interface requirements remain satisfied across different API versions or implementations.

An important consideration when selecting compatibility testing tools is the extent to which the testing environment reproduces the characteristics of the intended operating environment. Physical devices provide direct access to actual hardware, operating systems, drivers, and device capabilities, whereas simulated, emulated, and virtualized environments reproduce operating conditions with varying degrees of fidelity. The following table distinguishes commonly used approaches to establishing compatibility testing environments.

| Testing environment       | Characteristics                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------|
| Physical environment      | Uses actual hardware, operating systems, devices, peripherals, and associated software components.          |
| Simulated environment     | Models selected characteristics or behavior of a target environment without reproducing it completely.      |
| Emulated environment      | Reproduces characteristics of a target platform to enable software execution within another environment.    |
| Virtual machine           | Provides an isolated virtual computing environment capable of running a guest operating system.             |
| Containerized environment | Provides an isolated software execution environment that generally shares the host operating system kernel. |

Remote compatibility testing platforms may provide access to several of these environment types rather than represent a separate type of execution environment. Similarly, device emulation features within browser developer tools reproduce selected characteristics, such as viewport dimensions, pixel density, and touch input, but do not necessarily reproduce the complete operating system, browser implementation, hardware capabilities, or device behavior. Test results should therefore be interpreted according to the characteristics reproduced by the selected environment, with physical environments used where relevant compatibility requirements cannot be adequately evaluated through virtual alternatives.

!!! example "Selecting Compatibility Testing Environments"

    An online shopping application must support desktop and mobile browsers. During development, browser developer tools are used to examine responsive layouts across different viewport dimensions, while browser automation tools execute selected purchasing scenarios across supported browser engines. A remote compatibility testing platform provides access to additional browser and operating system combinations, including physical mobile devices.

    Although these tools support the same compatibility evaluation, they provide different types of evidence. Browser viewport emulation helps identify layout problems, whereas testing on physical mobile devices allows software testers to evaluate interactions involving actual touch input, virtual keyboards, and device-specific browser behavior.

**Compatibility test automation** enables selected tests to be executed repeatedly across different supported environments, versions, and configurations. Rather than developing an independent automated test suite for every environment, reusable tests may be parameterized to execute under different conditions, provided that their expected results account for applicable environmental variations. Automated execution can also be integrated into continuous integration and delivery processes, allowing compatibility concerns to be identified when changes are introduced into the application or its technological dependencies.

Automation is particularly useful for compatibility evaluations involving repeatable operations and objectively verifiable results, although manual testing remains important when evaluating visual presentation, platform-specific interactions, physical equipment, and behavior that is difficult to assess automatically.

| Automation application          | Purpose                                                                                       |
| ------------------------------- | --------------------------------------------------------------------------------------------- |
| Environment provisioning        | Establishing reproducible testing environments with specified technologies and dependencies.  |
| Parameterized test execution    | Executing reusable tests across selected environments, versions, and configurations.          |
| Parallel test execution         | Executing tests simultaneously across multiple independent testing environments.              |
| Visual regression testing       | Identifying unexpected visual differences against established reference images.               |
| Interface contract verification | Detecting incompatible changes to interface contracts and exchanged information.              |
| Test evidence collection        | Recording execution results, screenshots, logs, and environmental information.                |

Automated compatibility testing requires maintaining test scripts, environment definitions, dependencies, expected results, and reference artifacts as supported technologies evolve. Differences between environments may also require distinct expected results, particularly when acceptable variations in presentation or interaction mechanisms have been established. Consequently, an automated test failure does not necessarily indicate a compatibility defect, since it may also result from an incorrect test expectation, an unsupported configuration, or a problem within the testing infrastructure.

Although specialized tools and automation increase the range of conditions that can be evaluated, their effective application depends on systematic compatibility test design and preparation. This involves analyzing applicable compatibility requirements, identifying relevant configuration factors, selecting representative combinations, and preparing test scenarios that provide sufficient evidence within the established testing scope.

## Compatibility Test Design and Preparation

**Compatibility test design** involves establishing test conditions and designing test cases that evaluate software against applicable compatibility requirements. Building on the principles discussed in [Test Design Fundamentals](../../../../software_testing/test_case_design/test_design_fundamentals/test_design_fundamentals.md), requirements, supported environments, interface contracts, architectural descriptions, dependency information, and associated product risks are examined to determine which software behavior must be evaluated and under which technological conditions.

Established [Black-Box Testing Techniques](../../../../software_testing/test_case_design/black_box_testing/black_box_testing.md) can be applied according to the compatibility objectives and characteristics being evaluated. Equivalence Partitioning supports the selection of representative configuration values, while Boundary Value Analysis examines the boundaries of ordered configuration partitions. Decision Table Testing addresses behavior determined by combinations of conditions, State Transition Testing examines behavior dependent on system states and events, and Use Case Testing supports the evaluation of complete interaction paths across supported environments. These systematic techniques can be complemented by [Experience-Based Testing Techniques](../../../../software_testing/test_case_design/experience_based_testing/experience_based_testing.md), including error guessing based on known compatibility failure patterns, exploratory testing across different operating environments, and checklist-based testing of relevant compatibility characteristics.

The technological conditions that may influence software behavior can be represented through **configuration factors**, each containing a set of possible values. A configuration represents a particular combination of values assigned to these factors, while a **compatibility test matrix** organizes the configurations relevant to the evaluation. Combinations involving two factors can be represented through rows and columns, whereas configurations involving multiple factors can be documented as individual records with unique identifiers.

As additional factors and values are introduced, the number of possible configurations may increase rapidly, a phenomenon commonly referred to as **combinatorial explosion**. If every combination of factor values is feasible, the total number of possible configurations can be calculated as follows.

$$
N = \prod_{i=1}^{k} n_i
$$

In this expression, $N$ represents the total number of possible configurations, $k$ represents the number of configuration factors, and $n_i$ represents the number of possible values for factor $i$.

In practice, technological dependencies and platform restrictions may prevent particular factor values from being combined. Such restrictions can be represented through **configuration constraints**, which distinguish feasible combinations from those that cannot be established. However, feasibility does not necessarily imply support, since technically feasible configurations outside established support commitments may still require evaluation when requirements specify how the software must respond under unsupported conditions.

To document the configuration model, the existing **Test Analysis, Design and Implementation** workbook can be extended with a **Configuration Factors** worksheet containing the identified factors, their possible values, and applicable constraints, together with a **Test Configurations** worksheet containing configuration combinations and their unique identifiers.

!!! example "Establishing a Compatibility Test Matrix"

    An online shopping system includes a service responsible for exchanging order information with external systems. Its compatibility requirements establish supported operating systems, network protocols, regional settings, and data exchange formats, from which the following records are derived for the Configuration Factors worksheet.

    | Configuration factor | Possible values              |
    | -------------------- | ---------------------------- |
    | Operating system     | Windows, Linux               |
    | Network protocol     | IPv4, IPv6                   |
    | Regional setting     | English (US), Lithuanian (LT)|
    | Data exchange format | JSON, XML                    |

    Assuming that all combinations of these factor values are feasible and supported, the total number of configurations is calculated as follows.

    $$
    N = 2 \times 2 \times 2 \times 2 = 16
    $$

    The resulting compatibility test matrix is documented in the Test Configurations worksheet.

    | Configuration ID | Operating system | Network protocol | Regional setting | Data exchange format |
    | ---------------- | ---------------- | ---------------- | ---------------- | -------------------- |
    | CFG-01           | Windows          | IPv4             | English (US)     | JSON                 |
    | CFG-02           | Windows          | IPv4             | English (US)     | XML                  |
    | CFG-03           | Windows          | IPv4             | Lithuanian (LT)  | JSON                 |
    | CFG-04           | Windows          | IPv4             | Lithuanian (LT)  | XML                  |
    | CFG-05           | Windows          | IPv6             | English (US)     | JSON                 |
    | CFG-06           | Windows          | IPv6             | English (US)     | XML                  |
    | CFG-07           | Windows          | IPv6             | Lithuanian (LT)  | JSON                 |
    | CFG-08           | Windows          | IPv6             | Lithuanian (LT)  | XML                  |
    | CFG-09           | Linux            | IPv4             | English (US)     | JSON                 |
    | CFG-10           | Linux            | IPv4             | English (US)     | XML                  |
    | CFG-11           | Linux            | IPv4             | Lithuanian (LT)  | JSON                 |
    | CFG-12           | Linux            | IPv4             | Lithuanian (LT)  | XML                  |
    | CFG-13           | Linux            | IPv6             | English (US)     | JSON                 |
    | CFG-14           | Linux            | IPv6             | English (US)     | XML                  |
    | CFG-15           | Linux            | IPv6             | Lithuanian (LT)  | JSON                 |
    | CFG-16           | Linux            | IPv6             | Lithuanian (LT)  | XML                  |

    Introducing another configuration factor with three possible values would increase the number of configurations to forty-eight, assuming that all combinations remain feasible.

    $$
    N = 2 \times 2 \times 2 \times 2 \times 3 = 48
    $$

Since exhaustive evaluation of all feasible configurations may require considerable time and resources, **configuration selection** involves identifying combinations that provide appropriate compatibility coverage according to the evaluation objectives, support commitments, and associated product risks.

| Configuration selection approach     | Description                                                                                                |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Exhaustive configuration testing     | Evaluating every feasible combination within the established testing scope.                                |
| Representative configuration testing | Selecting combinations that represent relevant technological characteristics and operating conditions.     |
| Boundary version testing             | Selecting versions at or near the boundaries of established version support ranges.                        |
| Risk-based configuration selection   | Prioritizing combinations according to the likelihood and potential consequences of compatibility failures.|
| Pairwise testing                     | Selecting combinations that cover every feasible pair of values belonging to different factors.            |
| T-wise testing                       | Selecting combinations that cover every feasible interaction across a specified number of factors.         |

These approaches can be combined according to technology usage, architectural differences, stakeholder obligations, historical compatibility failures, and the importance of affected business operations. The principles governing the prioritization of testing activities according to product risks are discussed in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md).

Pairwise and t-wise testing belong to **combinatorial testing**, which provides a systematic approach to selecting configurations according to interactions between factor values. The number of factors considered within each interaction is referred to as the *interaction strength*, with pairwise testing corresponding to an interaction strength of two. Although increasing the interaction strength provides coverage of more complex interactions, it generally requires a larger number of configurations. Complete pairwise coverage therefore does not guarantee the detection of compatibility failures dependent on interactions involving three or more factors.

Specialized tools such as [Microsoft PICT (Pairwise Independent Combinatorial Testing)](https://github.com/microsoft/pict) and [NIST ACTS (Advanced Combinatorial Testing System)](https://csrc.nist.gov/projects/automated-combinatorial-testing-for-software) support combinatorial test generation by producing configuration combinations according to specified factors, values, interaction strengths, and constraints. These tools generate combinations rather than execute tests, and their output may need to be supplemented with additional configurations to address mandatory support obligations or significant product risks.

!!! example "Pairwise Configuration Selection"

    Applying pairwise testing to the previously established configuration model allows the number of selected configurations to be reduced from sixteen to six while maintaining coverage of every possible pair of values belonging to different configuration factors. The selection status and applied approach are recorded against the existing configuration identifiers in the Test Configurations worksheet, from which the following view can be derived.

    | Configuration ID | Operating system | Network protocol | Regional setting | Data exchange format |
    | ---------------- | ---------------- | ---------------- | ---------------- | -------------------- |
    | CFG-01           | Windows          | IPv4             | English (US)     | JSON                 |
    | CFG-02           | Windows          | IPv4             | English (US)     | XML                  |
    | CFG-08           | Windows          | IPv6             | Lithuanian (LT)  | XML                  |
    | CFG-12           | Linux            | IPv4             | Lithuanian (LT)  | XML                  |
    | CFG-13           | Linux            | IPv6             | English (US)     | JSON                 |
    | CFG-15           | Linux            | IPv6             | Lithuanian (LT)  | JSON                 |

    The following table demonstrates how the selected configurations collectively cover all four combinations of operating system and network protocol values.

    | Operating system | IPv4          | IPv6          |
    | ---------------- | ------------- | ------------- |
    | Windows          | CFG-01, CFG-02 | CFG-08        |
    | Linux            | CFG-12        | CFG-13, CFG-15 |

    The same coverage principle applies to the remaining pairs of configuration factors.

Test design techniques provide systematic approaches to identifying coverage items and deriving test cases without prescribing a single structure for documenting the resulting tests. In compatibility testing, selected configurations can be incorporated directly into individual test cases or supplied as parameters to reusable test cases. Parameterization can reduce duplication and simplify maintenance when equivalent software behavior must be evaluated across multiple configurations, while additional test cases may be necessary to address behavior specific to particular operating environments.

Following the established organization of the Test Analysis, Design and Implementation workbook, identified test conditions are maintained in the existing **Test Conditions** worksheet, while test cases are documented in the worksheets corresponding to the applied test design techniques. An additional **Combinatorial Testing** worksheet can support test design based on combinations of factor values by maintaining test cases and their associations with selected configuration identifiers. These associations can be presented through a *test case and configuration assignment matrix*, with each applicable combination representing a planned test execution.

!!! example "Compatibility Test Case Design and Configuration Assignment"

    Continuing with the order information exchange service, reusable test cases are derived from the identified compatibility test conditions, with their technological parameters supplied by the configurations selected through pairwise testing. The following table presents a simplified combined view of the Test Conditions and Combinatorial Testing worksheets.

    | Test condition ID | Test condition                | Test case ID | Test action                                           | Expected result                                                  |
    | ----------------- | ----------------------------- | ------------ | ----------------------------------------------------- | ---------------------------------------------------------------- |
    | COND-01           | Service initialization        | TCID-001     | Start the order information exchange service.         | The service initializes successfully.                            |
    | COND-02           | External system communication | TCID-002     | Establish communication with an external system.      | Communication uses the selected network protocol.                |
    | COND-03           | Order information export      | TCID-003     | Export valid order information.                       | Order information is correctly exported in the selected format.  |
    | COND-04           | Order information import      | TCID-004     | Import valid order information in the selected format.| Order information is correctly interpreted and stored.           |
    | COND-05           | Regional data preservation    | TCID-005     | Exchange order information containing regional data.  | Characters, dates, and monetary values retain their meaning.     |

    Assuming that all five test cases are applicable to each selected configuration, the following assignment matrix can be derived from the Combinatorial Testing worksheet, with each cell marked with `X` representing a planned test execution.

    | Test case ID | CFG-01 | CFG-02 | CFG-08 | CFG-12 | CFG-13 | CFG-15 |
    | ------------ | ------ | ------ | ------ | ------ | ------ | ------ |
    | TCID-001     | X      | X      | X      | X      | X      | X      |
    | TCID-002     | X      | X      | X      | X      | X      | X      |
    | TCID-003     | X      | X      | X      | X      | X      | X      |
    | TCID-004     | X      | X      | X      | X      | X      | X      |
    | TCID-005     | X      | X      | X      | X      | X      | X      |

    The resulting reduction in planned test executions can be determined by comparing pairwise and exhaustive configuration testing.

    | Configuration selection approach | Configurations | Reusable test cases | Planned test executions |
    | -------------------------------- | -------------- | ------------------- | ----------------------- |
    | Exhaustive configuration testing | 16             | 5                   | 80                      |
    | Pairwise testing                 | 6              | 5                   | 30                      |

    Pairwise configuration selection reduces the number of planned test executions by 62.5% without reducing the number of reusable test cases. Although the selected configurations collectively provide complete pairwise coverage, the coverage achieved during testing depends on which factor interactions are exercised by the executed test cases.

During test implementation, the preparation and readiness of test cases, required test data, and associated environments can be tracked through the existing **Test Preparation** worksheet. Configuration identifiers can then be used to associate individual executions recorded in the **Test Execution Report** workbook with compatibility failures documented in the **Defect Register** workbook. These associations complement the relationships maintained in the **Requirements Traceability Matrix**, while the **Test Coverage Matrix** supports the evaluation of planned and achieved configuration coverage.

Coverage limitations and compatibility findings can inform monitoring and control activities documented in the **Test Monitoring and Control** workbook, with the resulting evidence supporting the evaluation of compatibility requirements through the existing **Quality Evaluation** worksheet of the **Software Quality Analysis and Evaluation** workbook. As supported technologies, version ranges, dependencies, and product risks evolve, configuration records and their associations with test cases should be maintained to ensure that this evidence remains relevant.

The established principles of test design, configuration selection, and coverage evaluation provide a common foundation for the practical evaluation of individual compatibility targets, beginning with browser compatibility testing.

## Browser Compatibility Testing

**Browser compatibility testing**, also referred to as *cross-browser testing*, evaluates whether web applications satisfy applicable requirements across supported browsers and browser versions. Although web technologies are based on common standards, browsers may differ in their implementation of these standards, supported Web APIs, JavaScript engines, security policies, and rendering behavior. One of the principal technological factors influencing these differences is the *browser rendering engine*, which processes web content and determines how it is laid out and rendered.

| Rendering engine | Browser examples          |
| ---------------- | ------------------------- |
| Blink            | Chrome, Edge, Opera, Brave|
| Gecko            | Firefox                   |
| WebKit           | Safari                    |

Although browsers using the same rendering engine may exhibit similar behavior, differences in engine versions, browser settings, implemented features, and platform restrictions can still result in compatibility failures. Browser implementations may also differ between operating systems, particularly on mobile platforms where operating system policies can influence the available browser technologies. Configuration selection should therefore consider both the underlying browser technologies and the specific browser implementations, versions, and operating environments identified in the compatibility requirements.

!!! example "Browser and Operating System Compatibility Matrix"

    An online shopping application has an established support policy defining the browser and operating system combinations that must be supported. These technologies represent configuration factors whose applicable combinations can be documented in the Test Configurations worksheet of the Test Analysis, Design and Implementation workbook.

    | Operating system | Chrome      | Firefox     | Edge        | Safari      |
    | ---------------- | ----------- | ----------- | ----------- | ----------- |
    | Windows          | Supported   | Supported   | Supported   | Unavailable |
    | macOS            | Supported   | Supported   | Supported   | Supported   |
    | Android          | Supported   | Unsupported | Unsupported | Unavailable |
    | iOS              | Supported   | Unsupported | Unsupported | Supported   |

    The matrix represents an illustrative product support policy rather than the general availability of browser technologies. Applicable browser and operating system versions must also be specified when establishing reproducible testing configurations.

Browser compatibility test conditions can be established by examining the application capabilities that depend on browser technologies and their implementation.

| Evaluation area         | Testing considerations                                                                            |
| ----------------------- | --------------------------------------------------------------------------------------------------|
| Content rendering       | Rendering of HTML elements, CSS properties, fonts, images, and multimedia content.                |
| Script execution        | Execution of JavaScript and browser-dependent application logic.                                  |
| Web API support         | Availability and behavior of browser-provided interfaces and capabilities.                        |
| Native browser controls | Behavior of form controls, date selectors, file selectors, and dialogs.                           |
| Navigation and history  | Page navigation, redirects, browser history, and restoration of page state.                       |
| Client-side storage     | Behavior of cookies, local storage, session storage, and IndexedDB.                               |
| Browser permissions     | Handling of permissions for location, camera, microphone, and notifications.                      |
| Browser policies        | Application behavior under applicable cookie restrictions, popup controls, and security policies. |
| File handling           | Behavior of file uploads, downloads, and browser-supported file formats.                          |
| Feature fallbacks       | Alternative application behavior when particular browser capabilities are unavailable.            |

Information about browser feature availability can be obtained from resources such as [MDN Web Docs](https://developer.mozilla.org/) and [Can I use](https://caniuse.com/), which help identify differences in web technology support across browser versions and establish test conditions for potentially incompatible features. However, documented feature support does not replace testing the actual application because browser permissions, security policies, execution contexts, and application implementation may influence whether a supported feature can be used successfully.

Applications may accommodate differences in browser capabilities through implementation approaches that preserve required functionality when particular web technologies are unavailable or behave differently across browsers.

| Implementation approach | Description                                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------------------------|
| Feature detection       | Determines whether a browser capability is available before attempting to use it.                     |
| Progressive enhancement | Provides essential functionality while introducing additional capabilities where supported.           |
| Polyfills               | Provide alternative implementations of certain web platform features that are otherwise unavailable.  |

Compatibility testing should evaluate both the functionality provided through supported browser features and the alternative behavior intended for conditions in which those features are unavailable or cannot be used successfully.

!!! example "Evaluating Browser Feature Compatibility"

    An online shopping application allows customers to share product information using the Web Share API. When native sharing is supported and usable, the application provides access to the browser's sharing interface. Otherwise, customers can copy the product link using an alternative mechanism.

    | Browser condition                         | Expected application behavior                                 |
    | ----------------------------------------- | --------------------------------------------------------------|
    | Native sharing supported and usable       | The native sharing interface opens when sharing is requested. |
    | Web Share API unavailable                 | The alternative link copying mechanism is available.          |
    | Native sharing prevented by restrictions  | The alternative link copying mechanism remains available.     |
    | Sharing operation cancelled by the user   | The application remains usable without reporting success.     |
    | Sharing operation fails unexpectedly      | The failure is handled and the alternative remains available. |

Browser developer tools support compatibility failure investigation by providing access to information about content rendering, script execution, network communication, client-side storage, and browser policies. Comparing this information across affected and unaffected browsers can help identify technological differences associated with observed failures.

| Developer tool capability | Application in browser compatibility testing                                     |
| ------------------------- | ---------------------------------------------------------------------------------|
| Element inspection        | Examining HTML structure, applied CSS rules, computed styles, and layout.        |
| Console inspection        | Identifying JavaScript errors, unsupported features, and browser warnings.       |
| Network inspection        | Investigating failed requests, redirects, resource loading, and blocked content. |
| Storage inspection        | Examining cookies, stored application data, and storage-related differences.     |
| Debugging                 | Investigating differences in application logic and browser API behavior.         |

Cross-browser testing can be automated using the tools discussed in [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation), including Selenium WebDriver and Playwright, allowing reusable test cases to be executed across selected browser configurations. Selenium WebDriver controls supported browser implementations through their corresponding browser drivers, while Playwright supports Chromium, Firefox, and WebKit, as well as selected branded browsers, including Google Chrome and Microsoft Edge. When selecting these tools, it is important to distinguish between testing a browser engine and testing a particular browser product, since testing WebKit through Playwright does not constitute testing Safari itself. Compatibility requirements concerning specific browser products and versions must therefore be evaluated in environments that reproduce the required browser behavior with sufficient fidelity.

Automated browser compatibility testing can be complemented by *visual regression testing*, which compares captured application screenshots against established reference images. Since differences in font rendering, native controls, and graphical presentation do not necessarily represent compatibility failures, browser-specific reference images and appropriate comparison tolerances may be necessary. Manual evaluation helps determine whether observed differences affect content presentation, interaction, or the completion of required operations. However, such differences may arise not only from browser implementations but also from device characteristics, display conditions, and available input mechanisms, extending the evaluation to device and display compatibility testing.

## Device and Display Compatibility Testing

**Device and display compatibility testing** evaluates whether software satisfies applicable requirements across supported devices, display characteristics, and input capabilities. Since these technological characteristics may influence application presentation and interaction behavior even among devices belonging to the same category, compatibility evaluation should consider actual operating conditions rather than relying exclusively on categories such as smartphones, tablets, and desktop computers. For web applications, this requires distinguishing the physical characteristics of a display from the space available for rendering web content.

| Display characteristic | Description                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Screen size            | Physical size of the display, commonly expressed as its diagonal measurement.        |
| Screen resolution      | Number of physical pixels across the width and height of the display.                |
| Viewport dimensions    | Width and height of the area available for rendering web content.                    |
| Pixel density          | Number of physical pixels per unit of physical length, commonly expressed in PPI.    |
| Device pixel ratio     | Ratio between physical pixels and CSS pixels under the current rendering conditions. |
| Display orientation    | Orientation of the display, commonly represented as portrait or landscape.           |

Devices with identical screen resolutions may provide different viewport dimensions because of display scaling, browser interface elements, window dimensions, and other operating conditions. These differences, together with the available input capabilities, help establish relevant compatibility test conditions.

| Evaluation area         | Testing considerations                                                                        |
| ----------------------- | ----------------------------------------------------------------------------------------------|
| Responsive layouts      | Layout adaptation across supported viewport dimensions and responsive breakpoints.            |
| Dynamic display changes | Layout adaptation and state preservation during window resizing and orientation changes.      |
| Display scaling         | Application rendering under supported operating system display scaling settings.              |
| Graphical rendering     | Presentation of images, icons, and graphical elements across different pixel densities.       |
| Input capabilities      | Application behavior across devices with different supported input mechanisms.                |
| Virtual keyboards       | Application adaptation to changes in the available display area when virtual keyboards appear.|
| Display restrictions    | Adaptation to screen cutouts, display safe areas, and system interface elements.              |

Web applications commonly accommodate differences in display characteristics through *responsive web design*, which uses flexible dimensions, adaptable graphical elements, and conditional layout rules to adjust interface layouts to available viewport dimensions. These adjustments are frequently implemented through CSS media queries and defined responsive breakpoints. Since presentation failures may occur both within individual layout ranges and during transitions between them, testing should cover representative and intermediate viewport dimensions, with boundary value analysis applied around defined breakpoints. The evaluation should also consider changes to viewport dimensions during application operation, such as window resizing and device orientation changes, to determine whether layouts adapt correctly while preserving the relevant application state.

!!! example "Evaluating Responsive Checkout Behavior"

    An online shopping application displays checkout information using a two-column layout when the viewport width is at least 768 CSS pixels and a single-column layout below this boundary.

    | Viewport width | Expected layout |
    | -------------- | --------------- |
    | 767 CSS pixels | Single-column   |
    | 768 CSS pixels | Two-column      |
    | 769 CSS pixels | Two-column      |

    The selected boundary values and corresponding test cases can be documented in the **Boundary Value Analysis** worksheet of the **Test Analysis, Design and Implementation** workbook. In addition to verifying the layout at each selected viewport width, the evaluation examines whether checkout components are repositioned correctly and entered information is preserved when the viewport width changes across the breakpoint during checkout.

While responsive layouts address the available rendering area, differences in pixel densities and display scaling settings may also affect the presentation of graphical elements. Applications can accommodate these differences by using scalable vector graphics or providing alternative image resources for different rendering conditions. Compatibility testing should therefore examine whether graphical elements retain their intended layout dimensions and rendering quality across supported displays.

!!! example "Evaluating Graphical Rendering Across Pixel Densities"

    An online shopping application displays product thumbnails using a defined layout width of 200 CSS pixels and provides alternative image resources for different device pixel ratios.

    | Device pixel ratio | Intended image resource width | Rendered layout width |
    | ------------------ | ----------------------------- | --------------------- |
    | 1                  | 200 image pixels              | 200 CSS pixels        |
    | 2                  | 400 image pixels              | 200 CSS pixels        |
    | 3                  | 600 image pixels              | 200 CSS pixels        |

    The evaluation examines whether the browser selects an appropriate image resource under the established rendering conditions and whether the thumbnail retains its intended layout dimensions without unexpected distortion or substantial degradation in graphical quality.

In addition to display characteristics, devices may differ in their supported input mechanisms, which cannot be reliably determined from viewport dimensions alone. Devices may provide mouse, touch, stylus, or multiple input mechanisms, and differences in the events generated by these technologies may influence application behavior. Compatibility testing should examine whether functionality that depends on particular input events operates correctly across supported input configurations, including conditions in which users switch between available input mechanisms. On mobile devices, input operations may also introduce changes to the available display area when virtual keyboards or other system interface elements appear, requiring the application to adapt its layout without interrupting ongoing operations.

!!! example "Evaluating Virtual Keyboard Compatibility"

    A customer enters delivery information into the checkout form using a smartphone. Selecting an input field causes the virtual keyboard to appear, changing or partially obscuring the available display area. The evaluation examines whether the checkout layout adapts correctly, preserves entered information, and remains functional as the virtual keyboard appears and is dismissed.

Device and display compatibility testing can be supported by the environments and tools discussed in [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation). Browser device emulation and automated testing enable evaluation across selected viewport dimensions, responsive breakpoints, and display configurations, while visual regression testing helps identify unexpected layout and graphical rendering differences. When these approaches cannot reproduce actual input events, virtual keyboard behavior, display cutouts, or other device-specific conditions with sufficient fidelity, evaluation on physical devices becomes particularly important.

Although some of these test conditions are also relevant to accessibility testing, their purpose within compatibility testing is to evaluate software adaptation to supported technological conditions rather than conformance to accessibility requirements concerning text resizing, reflow, keyboard navigation, focus management, and accessible interaction mechanisms. However, software adaptation depends not only on device and display characteristics but also on the underlying operating system and the platform services it provides.

## Operating System Compatibility Testing

**Operating system compatibility testing** evaluates whether software satisfies applicable requirements across supported operating systems and their versions. Operating systems provide essential services and resources, including file management, process management, memory allocation, networking, and access to hardware, whose implementation and availability may differ between platforms. The extent to which these differences influence application behavior depends on how directly the application interacts with the underlying operating system. Native desktop and mobile applications may rely extensively on operating system interfaces and services, whereas web applications typically access client operating system capabilities indirectly through browsers, although their server components may depend directly on system services and resources.

| Evaluation area           | Testing considerations                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------- |
| Operating system versions | Availability and behavior of required system services across supported versions.         |
| System interfaces         | Compatibility with operating system APIs and system calls.                               |
| File system behavior      | Handling of file naming restrictions, path conventions, and case sensitivity.            |
| System permissions        | Application behavior under supported user privileges and resource access restrictions.   |
| Process management        | Process creation, termination, communication, and coordination.                          |
| System resource access    | Application access to required memory, storage, and operating system resources.          |
| Platform integration      | Interaction with operating system notifications, clipboard services, and file dialogs.   |
| Application lifecycle     | Application behavior during suspension, resumption, and background execution.            |

Applications intended to operate across multiple operating systems may use platform-independent libraries, abstraction layers, or platform-specific implementations to accommodate differences in system behavior. Compatibility testing should therefore examine both functionality intended to behave consistently across platforms and functionality that depends on particular operating system services. Although the underlying implementations may differ, the resulting application behavior must satisfy the requirements established for each supported platform.

!!! example "Evaluating File System Compatibility"

    An online shopping application generates product catalogue exports and stores them on the server. The development environment uses Windows with a case-insensitive file system configuration, while the supported production environment uses Linux with a case-sensitive file system configuration. The application references a directory named `Exports`, although the actual directory is named `exports`, resulting in different outcomes across these environments.

    | Operating system | File name handling | Evaluation result |
    | ---------------- | ------------------ | ----------------- |
    | Windows          | Case-insensitive   | Passed            |
    | Linux            | Case-sensitive     | Failed            |

    Investigation reveals that the application incorrectly assumes that directory names are treated without regard to letter case. Although this assumption does not prevent the export operation in the selected development environment, it causes a compatibility failure under the file system conditions of the supported production environment.

Compatibility concerns may arise not only from differences between operating systems but also from changes introduced across their versions. Operating system updates may modify system interfaces, permission mechanisms, background execution restrictions, or the availability of platform services. When selecting representative versions according to established support requirements, particular attention should be given to version boundaries and changes that may affect application dependencies. Where required system services have been modified, deprecated, or removed, testing should examine whether the application continues to operate through supported implementations or appropriate alternatives.

!!! example "Evaluating Compatibility with Operating System Permissions"

    An online shopping application allows administrative users to export product catalogue information to a selected directory. Although administrative users may be authorized to initiate the export within the application, the operation also depends on the operating system permissions of the process performing it. Since supported platforms may provide different mechanisms for granting and restricting access to storage locations, the export functionality is evaluated under the applicable permission conditions.

    | Operating condition                 | Expected application behavior                                |
    | ----------------------------------- | ------------------------------------------------------------ |
    | Write permission is granted         | The export file is created in the selected directory.        |
    | Write permission requires approval  | The application follows the applicable permission procedure. |
    | Write permission is denied          | The export is prevented and appropriate feedback is given.   |
    | Permission is restored after denial | The export can be completed when the operation is retried.   |

    The applicable permission conditions and procedures depend on the operating system and its version. The evaluation examines whether the application accommodates these platform differences without incorrectly assuming that access to storage locations is established through the same mechanism in every environment.

Operating system compatibility testing can be supported by the environments and tools discussed in [Compatibility Testing Tools and Automation](#compatibility-testing-tools-and-automation). Virtual machines enable the establishment of isolated environments with different operating systems and versions, allowing reusable automated tests to be executed across selected platform configurations. Physical machines and manual evaluation complement these approaches when platform services, system interactions, or other relevant characteristics cannot be reproduced with sufficient fidelity.

Comparing application behavior across these environments can help isolate compatibility failures associated with differences in system interfaces, permissions, file system behavior, or other platform services. However, observed differences may also originate from processor architectures, hardware capabilities, or connected equipment rather than the operating system itself, requiring consideration of hardware and peripheral compatibility.
