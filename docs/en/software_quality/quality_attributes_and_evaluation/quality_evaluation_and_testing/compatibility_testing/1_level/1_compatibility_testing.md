# Level 1

## Table of Contents: Compatibility Testing

- [Compatibility and Related Quality Characteristics](#compatibility-and-related-quality-characteristics)
- [Compatibility Testing Classification](#compatibility-testing-classification)
- [Compatibility Directions](#compatibility-directions)
- [Compatibility Aspects](#compatibility-aspects)
- [Compatibility Scenarios](#compatibility-scenarios)
- [Compatibility Requirements, Scope, and Coverage](#compatibility-requirements-scope-and-coverage)
- [Common Compatibility Failures](#common-compatibility-failures)
- [Compatibility Testing Approaches](#compatibility-testing-approaches)
- [Compatibility Testing in the Software Development Lifecycle](#compatibility-testing-in-the-software-development-lifecycle)

**Compatibility Testing Level 1** introduces the theoretical foundations of compatibility evaluation. We examine its classification, requirements, scope, coverage, common failures, and evaluation approaches, together with their application throughout the software development lifecycle. We begin with the relationship between compatibility and software quality characteristics.

## Compatibility and Related Quality Characteristics

As established in [Software Quality Models and Characteristics Level 1](../../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** defines compatibility through the subcharacteristics of *co-existence* and *interoperability*. Co-existence concerns the ability of a product to perform its required functions while sharing an environment and resources with other products without unacceptable interference. Interoperability concerns the ability of products or systems to exchange information and use the information exchanged. The distinction is important because products may share computing resources without communicating directly, while interoperating systems may operate in entirely separate environments.

The practical scope of compatibility testing also extends beyond this formal quality characteristic. Evaluating software across different operating environments, configurations, and technological dependencies particularly concerns adaptability within **flexibility**, although other flexibility subcharacteristics may also be relevant when technological conditions change.

| Quality subcharacteristic | Relationship with compatibility testing                                             |
| ------------------------- | ----------------------------------------------------------------------------------- |
| Adaptability              | Evaluating software operation across different or evolving environments.            |
| Scalability               | Examining compatibility with changes in deployment infrastructure and resources.    |
| Installability            | Examining compatibility with the environments in which software is installed.       |
| Replaceability            | Examining whether a replacement product can operate within an existing environment. |

These relationships concern overlapping evaluation objectives rather than a reclassification of flexibility as compatibility. Scalability, installability, and replaceability require dedicated evaluation when the objective extends beyond operation with the intended environment or dependencies.

!!! example "Distinguishing Compatibility and Scalability Testing"

    When additional server instances are introduced into an online shopping application, compatibility testing may examine whether application components continue to interact correctly within the modified deployment environment, whereas scalability testing evaluates whether the application can accommodate increasing workloads as additional computing resources become available. Although both activities examine the same infrastructure change, they address different software quality properties.

Compatibility testing may also involve properties associated with functional suitability, performance efficiency, interaction capability, reliability, and security, with the objective of determining whether applicable quality requirements remain satisfied under supported conditions rather than evaluating each characteristic comprehensively. Distinguishing these properties from the technological targets, version relationships, and operating circumstances provides the foundation for a multidimensional classification of compatibility testing.

## Compatibility Testing Classification

Compatibility testing can be classified according to several complementary dimensions that describe different aspects of its scope, objectives, and operating conditions. Unlike the quality characteristics and subcharacteristics defined by **ISO/IEC 25010:2023**, these practical classification dimensions do not constitute a single standardized taxonomy. Instead, they provide a structured framework for organizing compatibility testing according to the nature of the software product, its architecture, applicable requirements, and intended operating conditions.

| Classification dimension | Description                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------------ |
| Compatibility target     | Identifies the technologies, environments, components, or interfaces being evaluated.            |
| Compatibility direction  | Identifies the expected direction of compatibility between earlier and later versions.           |
| Compatibility aspect     | Identifies the software properties that must remain satisfactory under the evaluated conditions. |
| Compatibility scenario   | Identifies the circumstances under which compatibility is required and evaluated.                |

The dimensions describe complementary properties of the same evaluation. Targets such as browsers, devices, software dependencies, APIs, and file formats are introduced in the overview of compatibility testing. Their selection does not determine the other dimensions automatically. A browser evaluation may examine visual presentation during ordinary use or after an update, while version direction applies only when a relationship between earlier and later versions is required.

!!! example "Multidimensional Classification of Compatibility Testing"

    An online shopping application is evaluated to determine whether customers can complete purchases using supported mobile browsers. The evaluation involves the following classification dimensions.

    | Classification dimension | Application within the evaluation                                                       |
    | ------------------------ | --------------------------------------------------------------------------------------- |
    | Compatibility target     | Browsers, operating systems, devices, and displays.                                     |
    | Compatibility direction  | Not applicable because compatibility between different versions is not being evaluated. |
    | Compatibility aspect     | Functional correctness, visual presentation, and interaction behavior.                  |
    | Compatibility scenario   | Application usage across different supported operating environments.                    |

Identifying a technological target alone does not establish that an activity constitutes compatibility testing, since the objective must concern supported technological variations or interactions. When these interactions involve different versions, compatibility direction establishes the expected relationship between them.

## Compatibility Directions

**Compatibility directions** describe the expected relationships between earlier and later versions of software products, components, interfaces, and data formats. These relationships determine whether a particular version is expected to operate with other versions or correctly process information associated with them. Two principal directions of version compatibility are *backward compatibility* and *forward compatibility*, which are defined relative to the version of the product, component, or interface being evaluated.

| Compatibility direction | Description                                                                                 |
| ----------------------- | ------------------------------------------------------------------------------------------- |
| Backward compatibility  | A newer version can operate with or process information associated with an earlier version. |
| Forward compatibility   | An earlier version can operate with or process information associated with a later version. |

Backward compatibility is particularly important when introducing software updates, since existing users, client applications, stored data, and integrated systems may continue to depend on earlier versions. Forward compatibility requires anticipating future changes through mechanisms that allow earlier versions to handle extensions or unfamiliar information appropriately. However, it does not necessarily imply that an earlier version can support functionality introduced in a later version, since preserving existing functionality may instead involve safely ignoring unsupported optional information or handling unsupported capabilities in a defined manner.

!!! example "Backward and Forward Compatibility of an API"

    An online shopping application provides an API through which client applications retrieve order information. The original API response contains the order identifier, total amount, and order status, while a later version introduces an additional optional field containing delivery tracking information.

    | Compatibility direction | Evaluation scenario                                                                                     | Expected behavior                                                                            |
    | ----------------------- | ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
    | Backward compatibility  | The newer API processes requests submitted by an existing client developed for the earlier API version. | Existing requests remain supported according to the established interface contract.          |
    | Forward compatibility   | An earlier client receives an API response containing the additional delivery tracking field.           | The client safely ignores the unsupported optional field and continues processing the order. |

In this example, backward compatibility is assessed from the perspective of the newer API provider, while forward compatibility is assessed from the perspective of the earlier client. The same interaction can provide evidence about both obligations, but the evaluated component and its expected behavior must be identified explicitly. Beyond API interactions, version compatibility may concern stored data, database schemas, configuration files, communication protocols, software dependencies, and runtime environments. Changes to these elements may introduce **breaking changes**, which prevent previously supported interactions or operations from continuing as required. Such changes may result from removing supported functionality, modifying interface contracts, changing data types or formats, or introducing new mandatory dependencies.

Compatibility between versions is not necessarily symmetrical, since establishing backward compatibility does not automatically establish forward compatibility. The required version relationships depend on support policies, interface contracts, versioning practices, and stakeholder requirements rather than an expectation of compatibility with every earlier or later version. Whether or not version relationships are relevant to an evaluation, testers must identify the software properties that need to remain satisfactory under the selected conditions. These properties are examined through compatibility aspects.

## Compatibility Aspects

**Compatibility aspects** identify the properties of software operation and interaction that may be affected by differences between supported environments, technologies, configurations, and versions. While compatibility targets establish what is being evaluated, compatibility aspects determine which properties of those targets are relevant to the evaluation. A single compatibility target may therefore be examined from several aspects depending on the applicable requirements and the potential consequences of incompatibility.

| Compatibility aspect | Evaluation focus                                                                  |
| -------------------- | --------------------------------------------------------------------------------- |
| Functional           | Preservation of required functionality across supported technological conditions. |
| Visual               | Acceptable presentation, layout, rendering, and visibility of interface elements. |
| Interaction          | Appropriate responses to supported input mechanisms and interaction events.       |
| Data                 | Compatible interpretation, processing, preservation, and use of information.      |
| Communication        | Successful information exchange according to supported interfaces and protocols.  |
| Performance          | Preservation of applicable response time, throughput, and capacity requirements.  |
| Reliability          | Preservation of required operational stability and recovery behavior.             |
| Security             | Preservation of applicable protection and access control requirements.            |
| Resource utilization | Appropriate use of available and shared computing resources.                      |

These aspects describe practical evaluation objectives rather than independent software quality characteristics or an exhaustive taxonomy. Resource utilization is distinguished here as a specific concern when products share resources, although it belongs to performance efficiency in the product quality model. The distinction between data and communication compatibility is particularly relevant to interoperability, since successful information exchange does not necessarily establish that the receiving system can interpret and use the information correctly. As established in [Compatibility and Related Quality Characteristics](#compatibility-and-related-quality-characteristics), evaluating other quality properties constitutes compatibility evaluation when the objective concerns their preservation across supported technological variations or interactions.

!!! example "Evaluating Compatibility Aspects"

    An online shopping application is evaluated across supported browsers and devices, while its checkout process also involves exchanging information with an external payment service. Depending on the applicable requirements, the evaluation may address several compatibility aspects.

    | Compatibility aspect | Evaluation scenario                                                                                      |
    | -------------------- | -------------------------------------------------------------------------------------------------------- |
    | Functional           | Customers can apply promotional codes across supported browsers.                                         |
    | Visual               | Checkout information remains readable and appropriately arranged across supported displays.              |
    | Interaction          | Customers can modify product quantities using supported mouse, keyboard, and touch inputs.               |
    | Data                 | Order information containing supported character encodings is interpreted correctly.                     |
    | Communication        | Payment information is exchanged successfully using supported communication protocols.                   |
    | Performance          | Checkout meets its specified response time across supported deployment configurations.                   |
    | Reliability          | Order processing meets recovery requirements across supported runtime versions.                          |
    | Security             | Order access restrictions remain effective across supported authentication integrations.                 |
    | Resource utilization | Order processing remains within its resource limits when sharing infrastructure with inventory services. |

Compatibility aspects may overlap because a single incompatibility can affect several properties simultaneously. For instance, an incompatible runtime dependency may prevent recovery after an interruption and also cause a functional failure. Their selection should therefore reflect the applicable requirements rather than assume that every compatibility target must be evaluated against every aspect. Establishing these evaluation objectives also requires considering the circumstances under which compatibility must be maintained, which are examined through compatibility scenarios.

## Compatibility Scenarios

**Compatibility scenarios** describe the circumstances under which software compatibility is required and evaluated. While compatibility targets identify the technologies being examined and compatibility aspects establish the properties relevant to the evaluation, compatibility scenarios define the operational or transitional conditions under which these properties must remain satisfactory. Such conditions may involve introducing software into an environment, changing an existing installation, transferring information between systems, or operating multiple products and versions simultaneously.

| Compatibility scenario  | Evaluation focus                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------- |
| Clean installation      | Software operation following a new installation within a supported environment.                           |
| Upgrade                 | Preservation of required operation and compatibility with existing data and dependencies after an update. |
| Downgrade               | Software operation after returning to an earlier version, where this transition is supported.             |
| Migration               | Preservation of required operation and information when transitioning between systems or environments.    |
| Co-existence            | Simultaneous operation of products within a shared environment without unacceptable interference.         |
| Cross-environment usage | Software operation across different supported environments and configurations.                            |
| Mixed-version usage     | Compatible interactions between simultaneously operating versions of products or components.              |

Installation, upgrade, downgrade, and migration scenarios address transitions that may affect previously supported operations through changes to versions, dependencies, configurations, or environments. Compatibility evaluation during these transitions examines operation with the intended environment, existing information, and relevant dependencies, while complementary evaluation may address installability, recoverability, and data integrity. In contrast, cross-environment usage, co-existence, and mixed-version usage concern ongoing operation without necessarily involving an immediate transition. Operational and transitional scenarios may overlap when components are updated independently or different environments contain different versions of the same technologies.

!!! example "Compatibility Scenarios in an Online Shopping System"

    An online shopping system consists of a customer-facing application, backend services, a database, and an associated order management application. Compatibility may need to be evaluated under different circumstances throughout the operation and evolution of the system.

    | Compatibility scenario  | Evaluation scenario                                                                                                        |
    | ----------------------- | -------------------------------------------------------------------------------------------------------------------------- |
    | Clean installation      | A newly installed order management application operates with the supported operating system and drivers.                   |
    | Upgrade                 | An updated order management application continues to interpret previously stored configuration files.                      |
    | Downgrade               | An earlier supported application version can process data retained after a supported downgrade.                            |
    | Migration               | The application continues to access and interpret order information after migration to another supported database system.  |
    | Co-existence            | Order processing and inventory management services operate within shared infrastructure without unacceptable interference. |
    | Cross-environment usage | Customers can access order information across supported browsers and operating systems.                                    |
    | Mixed-version usage     | Existing client applications continue to exchange order information with an updated backend service.                       |

The applicability of each compatibility scenario depends on the software architecture, deployment practices, supported transition paths, and stakeholder expectations. Not every product is required to support downgrades, migrations, or simultaneous operation of different versions, and compatibility expectations may vary between scenarios. These expectations must therefore be established through compatibility requirements that define the supported environments, versions, configurations, interactions, and operational circumstances.

## Compatibility Requirements, Scope, and Coverage

**Compatibility requirements** establish the operating conditions, technological dependencies, version relationships, and system interactions that a software product must support, together with the properties that must remain satisfactory under those conditions. Their identification and specification follow the principles discussed in [Software Quality Models and Characteristics Level 2](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-requirements-and-quality-attribute-scenarios). Within compatibility testing, particular attention is given to defining *supported environments*, which represent combinations of technologies, versions, configurations, and operating conditions within which the software is expected to satisfy its applicable requirements.

Specifying individual supported technologies does not necessarily establish that every combination of those technologies is supported. Compatibility requirements should therefore identify relevant version ranges, dependencies, restrictions, and exceptions with sufficient precision to determine which combinations constitute supported operating environments. Where compatibility between versions or during operational transitions is required, the requirements should also establish the supported version relationships, applicable transition paths, and expected software behavior. These expectations should be established through requirements specifications, architectural decisions, interface contracts, support policies, and stakeholder agreements rather than inferred solely from the technical ability to execute the software under particular conditions.

!!! example "Specifying Browser and Operating System Support"

    An online shopping application identifies Chrome, Firefox, and Safari as supported browsers and Windows, macOS, Android, and iOS as supported operating systems. However, listing these browsers and operating systems independently does not establish that every browser and operating system combination must be supported. Similarly, a requirement stating that the application must support modern browsers is insufficiently precise unless the meaning of modern is established through an agreed version range or browser support policy. The applicable requirements must therefore identify the supported combinations, versions, and associated restrictions.

Compatibility requirements may also distinguish different **levels of support**, particularly when maintaining full compatibility across all operating conditions is neither necessary nor feasible. These distinctions establish the expected behavior and support obligations associated with particular environments, technologies, versions, and configurations.

| Support category    | Expected software behavior                                              |
| ------------------- | ----------------------------------------------------------------------- |
| Fully supported     | All applicable requirements must be satisfied under the conditions.     |
| Partially supported | Specified capabilities are supported subject to documented limitations. |
| Unsupported         | Compatibility under the specified conditions is not guaranteed.         |

These categories represent a possible support classification rather than a standardized compatibility model, and their associated obligations must be established for the particular product. Support may also be designated as *deprecated*, indicating that an existing support commitment is scheduled for withdrawal according to an established policy. Until that withdrawal takes effect, the applicable requirements remain in force. Similarly, successful operation under unsupported conditions does not establish a formal commitment to maintain compatibility under those conditions.

Where relevant, compatibility requirements should specify how software is expected to respond when unsupported technologies, versions, configurations, or unavailable capabilities are encountered. This may involve informing users about unsupported environments, preventing incompatible operations, or providing alternative functionality through *graceful degradation*. Maintaining limited functionality under such conditions does not establish full compatibility, but it may satisfy explicitly defined requirements concerning alternative behavior.

!!! example "Graceful Degradation"

    An online shopping application uses a browser feature to provide an enhanced product image viewer. When the feature is unavailable, the application presents a conventional image gallery that allows customers to examine product images without the enhanced interaction capabilities. If this alternative behavior satisfies the applicable requirements, the absence of the enhanced feature does not necessarily constitute a compatibility failure.

Compatibility requirements and support commitments should be reviewed as technologies, dependencies, versions, and stakeholder needs evolve because they establish the basis for distinguishing failures from acceptable limitations and defining the **compatibility testing scope**. Whereas supported conditions describe the product's commitments, testing scope identifies the portion addressed by a particular evaluation, including applicable requirements, environments, targets, version relationships, aspects, and scenarios. Selection should reflect the importance of affected functionality, expected usage, technological changes, and identified product risks.

!!! example "Establishing Compatibility Testing Scope"

    A release of an online shopping application changes the checkout interface and payment integration. The team establishes the following illustrative evaluation scope.

    | Scope dimension | Selected scope                                                                           |
    | --------------- | ---------------------------------------------------------------------------------------- |
    | Targets         | Browsers, devices, operating systems, and payment API.                                   |
    | Directions      | Backward compatibility of the updated payment interface with supported existing clients. |
    | Aspects         | Functional, visual, interaction, data, and communication compatibility.                  |
    | Scenarios       | Cross-environment usage and mixed-version usage.                                         |
    | Functionality   | Checkout, payment processing, and order confirmation.                                    |
    | Conditions      | Representative supported browser and device combinations and payment interface versions. |

**Compatibility coverage** describes the extent to which the elements within the established scope are addressed by planned or performed testing. Coverage may be examined through several complementary dimensions.

| Coverage dimension            | Coverage consideration                                                    |
| ----------------------------- | ------------------------------------------------------------------------- |
| Target coverage               | Relevant technologies, components, and interfaces.                        |
| Configuration coverage        | Selected combinations of supported technologies, versions, and settings.  |
| Version relationship coverage | Required interactions between earlier and later versions.                 |
| Aspect coverage               | Software properties that must remain satisfactory.                        |
| Scenario coverage             | Operational conditions and supported transitions.                         |
| Functional coverage           | Features and complete user processes exercised under selected conditions. |
| Requirements coverage         | Applicable compatibility requirements addressed by testing.               |
| Risk coverage                 | Identified compatibility risks addressed by testing.                      |

Coverage of individual configuration factors does not establish coverage of their combinations. Testing each supported browser and operating system at least once, for instance, does not demonstrate that every supported browser and operating system combination has been evaluated. Representative combinations should be selected according to dependencies, usage patterns, changes, and risks. Detailed configuration selection and combinatorial techniques are examined in [Compatibility Test Design and Preparation](../2_level/2_compatibility_testing.md#compatibility-test-design-and-preparation).

The established scope and coverage objectives should be reflected consistently in the relevant testing work products so that selected conditions can be traced to the requirements and risks that justify their evaluation.

| Testing work product                     | Application to compatibility testing                                       |
| ---------------------------------------- | -------------------------------------------------------------------------- |
| Test Strategy                            | Establishes general compatibility testing principles and approaches.       |
| Test Plan                                | Defines evaluation objectives, scope, resources, and completion criteria.  |
| Risk Register                            | Maintains identified compatibility risks and assessments.                  |
| Test Analysis, Design and Implementation | Maintains test conditions, selected configurations, scenarios, and checks. |
| Requirements Traceability Matrix         | Associates compatibility requirements with corresponding tests.            |
| Test Coverage Matrix                     | Records the coverage of selected evaluation elements.                      |

Completing planned tests establishes the extent of execution rather than satisfaction of compatibility requirements. Interpreting the resulting evidence requires distinguishing compatibility failures from other failures observed under the evaluated conditions.

## Common Compatibility Failures

**Compatibility failures** occur when software does not satisfy its applicable requirements due to incompatibilities involving supported environments, technologies, configurations, versions, or system interactions. They may arise from differences in technology implementations, incorrect assumptions about operating conditions, incompatible dependencies, changes to interface contracts, or interference between products operating within shared environments. Depending on the affected requirements, these incompatibilities may manifest through different observable failures, as illustrated in the following table.

| Observable failure                   | Example                                                                                                      |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Incorrect presentation               | Product information overlaps other interface elements in a supported browser.                                |
| Unresponsive interaction controls    | Product selection controls respond to mouse input but not to supported touch input.                          |
| Unavailable functionality            | Customers cannot complete checkout using a particular supported browser.                                     |
| Initialization failure               | The application fails to initialize when using a supported runtime version.                                  |
| Device communication failure         | An order management application cannot communicate with a supported barcode scanner.                         |
| Network communication failure        | The application cannot communicate with its services over a supported IPv6 network.                          |
| Incorrect information interpretation | Product names containing supported characters are displayed incorrectly after importing a file.              |
| Information exchange failure         | The application cannot process a valid payment response from a supported external service.                   |
| Loss of access to existing data      | An updated application cannot read configuration files created by an earlier supported version.              |
| Operational interference             | Another product operating within the shared environment prevents the application from functioning correctly. |

The observable symptoms of compatibility failures do not necessarily reveal their underlying causes, since similar failures may result from different defects or operating conditions. A functional failure observed during compatibility testing does not automatically constitute a compatibility failure unless its occurrence is related to the technological differences or interactions being evaluated. Comparing software behavior across supported conditions can help identify contributing technologies, versions, configurations, or dependencies, although further investigation may be necessary to establish the underlying cause.

!!! example "Distinguishing Functional and Compatibility Failures"

    During checkout testing, an online shopping application fails to calculate the correct promotional discount in all evaluated browsers because the discount calculation logic does not correctly implement the applicable business rule. Although the failure was observed during compatibility testing, its underlying cause is unrelated to browser compatibility. In contrast, if the discount is calculated correctly but the updated checkout total is not displayed in a particular supported browser because of an incompatible browser feature, the failure is associated with browser compatibility and also represents a functional correctness deficiency.

Since a compatibility failure may affect several software properties simultaneously, its classification and impact assessment should consider the affected requirements, targets, and contributing circumstances. Even a failure limited to one supported configuration may have significant consequences if it prevents essential business operations or affects a substantial proportion of users. Such failures may also emerge when external technologies and dependencies evolve without changes to the application itself, requiring evaluation approaches that address both implementation properties and actual behavior under changing conditions.

## Compatibility Testing Approaches

Compatibility evaluation combines static and dynamic testing according to the available work products and required evidence. Reviews of requirements, architectural descriptions, interface specifications, and dependency information can identify incompatible support commitments and technological dependencies without executing software. Dynamic testing examines actual behavior under selected operating conditions. Neither approach independently establishes compatibility across conditions that have not been evaluated.

| Testing approach          | Application to compatibility testing                                                                                  |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Static testing            | Examination of specifications, interface contracts, configuration information, and implementation properties.         |
| Manual dynamic testing    | Direct examination of software behavior, presentation, interaction, and complete processes under selected conditions. |
| Automated dynamic testing | Repeatable execution of checks across selected configurations, interfaces, and versions.                              |

Manual and automated execution can complement each other because automation supports repeated checks of defined expectations across configurations, while manual evaluation can help identify unexpected presentation and interaction differences. Both depend on the extent to which the execution environment reproduces the technological characteristics relevant to the evaluated requirement.

| Testing environment            | Application and limitation                                                                                            |
| ------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Physical devices and equipment | Provide evidence of actual hardware, input mechanisms, drivers, and device behavior.                                  |
| Virtual machines               | Provide isolated operating system and software configurations but may not reproduce all physical hardware properties. |
| Emulators                      | Reproduce selected platform characteristics to enable software execution in another environment.                      |
| Simulators                     | Model selected behavior or conditions without necessarily reproducing the underlying platform.                        |
| Containers                     | Support repeatable software dependency and runtime configurations while generally sharing the host kernel.            |
| Remote testing environments    | Provide access to remotely hosted physical or virtual configurations, subject to their available capabilities.        |

Remote access describes how an environment is accessed rather than how it is implemented, so a remote testing service may provide physical devices, virtual machines, or other environments. Environmental fidelity is the extent to which the selected environment reproduces characteristics relevant to the evaluation. Evidence from a simulated viewport, for example, cannot establish compatibility with physical device capabilities that the simulation does not reproduce.

!!! example "Selecting Compatibility Testing Environments"

    Automated browser checks may establish whether checkout functionality operates across selected browser configurations. A mobile viewport simulation may help identify layout problems, while testing on physical mobile devices provides additional evidence concerning touch interaction, platform behavior, and device capabilities. The appropriate combination depends on the applicable requirements and risks.

The appropriate test level and application layer depend on the test object and applicable compatibility requirements. Component testing may examine supported technologies and dependencies, while component integration testing evaluates interactions between components. System testing may examine behavior across supported environments, whereas system integration testing addresses interactions with other products and systems. Acceptance testing evaluates established compatibility acceptance criteria. These levels provide complementary evidence through the selected approaches and environments, with their application throughout development depending on the availability of relevant work products and the emergence of compatibility risks.

## Compatibility Testing in the Software Development Lifecycle

Compatibility testing should be incorporated throughout the software development lifecycle because compatibility failures may originate from incomplete requirements, inappropriate technology selections, architectural constraints, implementation decisions, or changes to operating environments. Early evaluation helps identify potential limitations and technological dependencies before implementation decisions become difficult or costly to modify, while evaluation of implemented software provides evidence that compatibility requirements are satisfied under supported conditions.

| Development activity             | Compatibility evaluation focus                                                                                             |
| -------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Requirements analysis            | Identification and review of compatibility requirements, supported environments, version relationships, and scenarios.     |
| Software architecture and design | Evaluation of architectural decisions, technology selections, interface contracts, dependencies, and compatibility risks.  |
| Implementation                   | Examination of implementation properties and interactions with supported technologies, interfaces, and dependencies.       |
| Software verification            | Evaluation of software behavior across representative environments and interactions with other products and systems.       |
| Product acceptance               | Assessment of whether the product satisfies established compatibility acceptance criteria and supported conditions.        |
| Release and deployment           | Evaluation of compatibility with intended deployment environments, existing installations, and supported transition paths. |
| Maintenance and evolution        | Evaluation of the effects of software updates, dependency changes, and changes to supported operating environments.        |

The organization of these activities depends on the development lifecycle model, release frequency, supported conditions, and product risks. In iterative and incremental development, requirements, architectural decisions, implementation properties, and software behavior may be evaluated within each iteration, with automated compatibility checks supporting continuous integration and delivery through repeatable feedback. Broader evaluations following significant technological or architectural changes may require collaboration between testers, developers, architects, operations specialists, and other stakeholders according to the technical knowledge needed.

!!! example "Compatibility Evaluation Throughout Checkout Development"

    During the development of an online shopping application, a review of the proposed payment integration may identify that the selected client library does not support a runtime version required by the application. Addressing this limitation during architectural design allows an appropriate technology or version to be selected before implementation. During system integration testing, the evaluation examines whether the application can exchange payment information with the external payment service according to the established interface requirements. If the payment service subsequently introduces a new interface version, compatibility regression testing examines whether previously supported payment operations remain satisfactory.

During operation and maintenance, production monitoring, user feedback, incident reports, and notifications of external technology changes help identify emerging risks. Compatibility regression testing then examines whether changes to functionality, interfaces, dependencies, or operating environments affect previously supported operations and interactions. Unlike changes originating within the product, updates to browsers, operating systems, external services, and other technological dependencies may require additional compatibility testing even when the software itself has not been modified. The selection of regression tests should reflect the nature of these changes, the compatibility requirements potentially affected, and the associated product risks. Building on these theoretical foundations, [Compatibility Testing Level 2](../2_level/2_compatibility_testing.md) examines the practical evaluation of compatibility targets and scenarios, the selection of representative testing conditions, the application of specialized testing techniques and tools, and the investigation and evaluation of compatibility testing results.
