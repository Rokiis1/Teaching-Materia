# Level 1

## Table of Contents: Accessibility Testing

- [Accessibility and Related Quality Characteristics](#accessibility-and-related-quality-characteristics)
- [Accessibility Needs and Barriers](#accessibility-needs-and-barriers)
- [Interaction Modalities and Assistive Technologies](#interaction-modalities-and-assistive-technologies)
- [Accessibility Standards and Regulatory Requirements](#accessibility-standards-and-regulatory-requirements)
- [Web Content Accessibility Guidelines (WCAG)](#web-content-accessibility-guidelines-wcag)
- [Accessibility Requirements, Scope, and Coverage](#accessibility-requirements-scope-and-coverage)
- [Accessibility Testing Approaches](#accessibility-testing-approaches)
- [Accessibility Testing in the Software Development Lifecycle](#accessibility-testing-in-the-software-development-lifecycle)

**Accessibility Testing Level 1** introduces the theoretical foundations of accessibility testing by examining the relationship between accessibility and software quality characteristics, the origins of accessibility barriers, and the mechanisms through which users access information and interact with software. Particular attention is given to accessibility standards and regulatory requirements, including the structure and conformance requirements of the Web Content Accessibility Guidelines (WCAG). These foundations provide a basis for establishing accessibility evaluation scope and coverage, selecting appropriate testing approaches, and integrating accessibility evaluation throughout the software development lifecycle.

## Accessibility and Related Quality Characteristics

**Accessibility** concerns the extent to which a product can be accessed and used by people with different capabilities and access needs. It depends on whether software enables users to perceive information, understand content, and operate available functionality, either directly or through assistive technologies. As established in [Software Quality Models and Characteristics Level 1](../../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** defines *inclusivity* as a subcharacteristic of interaction capability. Although inclusivity addresses human diversity more broadly, accessibility is an important aspect of this subcharacteristic, and accessibility barriers may also affect other subcharacteristics of interaction capability.

| Quality subcharacteristic       | Relationship with accessibility                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Appropriateness recognizability | Users need accessible information about what the application does and whether it meets their needs.             |
| Learnability                    | Users need accessible instructions and opportunities to learn how to operate the application.                   |
| Operability                     | Controls must accommodate the interaction mechanisms users need.                                                |
| User error protection           | Users must be able to identify errors, understand warnings, and correct invalid information.                    |
| User engagement                 | Features intended to encourage engagement should not introduce barriers such as unavoidable distracting motion. |
| User assistance                 | Help and supporting information must be accessible when users need them.                                        |
| Self-descriptiveness            | Users must be able to understand the current system state and available actions.                                |

Accessibility and **usability** are closely related because both concern interaction between users and software. Whereas accessibility testing focuses on barriers that restrict access, usability testing evaluates whether specified users can achieve their intended goals effectively, efficiently, and with satisfaction within a specified context of use. Satisfying accessibility requirements does not necessarily establish satisfactory usability, while satisfactory usability demonstrated with one group of users does not establish accessibility for people whose access needs were not represented in the evaluation.

!!! example "Distinguishing Accessibility and Usability Testing"

    An online shopping application provides a checkout process in which all controls can be operated using a keyboard, input fields have accessible labels, and validation messages are communicated appropriately to screen readers. Although these properties address particular accessibility requirements, usability evaluation may reveal that customers spend unnecessary time and effort navigating numerous pages before completing a purchase.

Accessibility may also depend on properties associated with other product quality characteristics, particularly when deficiencies in these properties restrict access to information or functionality.

| Quality characteristic | Relationship with accessibility                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------- |
| Functional suitability | Caption controls and alternative navigation must perform their intended functions correctly.        |
| Compatibility          | The application must work with relevant assistive technologies and platform accessibility services. |
| Performance efficiency | Delayed feedback may leave users uncertain whether an action has completed.                         |
| Reliability            | Failure of an accessibility mechanism may prevent users from completing a task.                     |
| Security               | Authentication that requires a particular sensory or motor capability may exclude users.            |
| Flexibility            | The application may need to adapt to different presentation settings and interaction conditions.    |

Evaluating these quality characteristics does not automatically constitute accessibility testing, since the distinction depends on the requirements being evaluated and the purpose for which evidence is collected. Determining whether a particular software property introduces an accessibility barrier therefore requires understanding the capabilities and access needs of the people who interact with the product.

## Accessibility Needs and Barriers

**Accessibility needs** arise from differences in how people perceive information, process content, communicate, and interact with products, depending on their individual capabilities and circumstances. An **accessibility barrier** occurs when the characteristics of a product do not adequately accommodate these needs, making information or functionality difficult or impossible to access. The following table distinguishes common areas of accessibility concern according to the capabilities involved, the associated access needs, and examples of barriers that may arise.

| Area                     | Associated limitations and conditions                                       | Accessibility needs                                                                                | Examples of accessibility barriers                                              |
| ------------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Visual                   | Blindness, low vision, color vision deficiencies.                           | Access information without relying exclusively on vision or color.                                 | Missing text alternatives, low contrast, errors indicated only by color.        |
| Auditory                 | Deafness and hearing loss.                                                  | Access spoken information and relevant sounds through alternatives.                                | Videos without captions, audio-only notifications.                              |
| Motor                    | Limitations affecting movement, dexterity, or precision.                    | Operate controls without requiring particular movements or precise input.                          | Mouse-only controls, mandatory dragging, small targets.                         |
| Cognitive                | Differences affecting memory, attention, comprehension, or learning.        | Understand instructions and navigate predictable interfaces.                                       | Complex instructions, inconsistent navigation, unclear errors.                  |
| Speech                   | Difficulties producing speech.                                              | Use functionality without being required to speak.                                                 | Mandatory spoken commands or voice authentication.                              |
| Neurological and sensory | Sensitivity to flashing lights, movement, sounds, or other sensory stimuli. | Access content without exposure to effects that may cause discomfort, disorientation, or seizures. | Hazardous flashing, unavoidable distracting motion, and unexpected loud sounds. |

Accessibility needs differ even within the same area. Blindness may require nonvisual representations, while low vision may require magnification. A person may also have several access needs, and different people may encounter the same barrier. Similar needs can arise from permanent disabilities, temporary limitations such as an injured hand, or situational difficulties such as a noisy environment. These circumstances do not represent equivalent lived experiences, so evaluation should consider actual interaction needs rather than assume that a diagnosis determines how a person uses software.

!!! example "Accessibility Needs Within an Account Registration Process"

    A registration form may provide accessible field labels for screen reader users, keyboard-operable controls for customers who cannot use a mouse, and clear instructions for customers who need support understanding the form. These properties must work together: an error message that is clearly written but cannot be reached or identified through a screen reader still creates a barrier.

Accommodating accessibility needs does not necessarily require identical presentation or interaction mechanisms for every user. Instead, products can accommodate different access needs by supporting alternative input and output modalities, either through built-in accessibility features or through assistive technologies.

## Interaction Modalities and Assistive Technologies

An **interaction modality** refers to the means through which users provide input to a product or receive information from it. Supporting alternative modalities reduces dependence on particular sensory or physical capabilities. **Input modalities** enable users to enter information, communicate instructions, and operate functionality.

| Input modality | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Keyboard       | Interaction through individual keys, key combinations, and shortcuts. |
| Pointer        | Interaction through pointing, selecting, dragging, and scrolling.     |
| Touch          | Interaction through contact with a touch-sensitive surface.           |
| Speech         | Interaction through spoken commands or dictated information.          |
| Switch input   | Interaction through the activation of one or more switches.           |
| Gaze           | Interaction through detected eye movements or gaze direction.         |

While input modalities determine how users communicate with a product, **output modalities** determine how the product communicates information, responses, and changes in its state to users. Alternative output modalities reduce dependence on a particular sensory capability.

| Output modality    | Description                                                                         |
| ------------------ | ----------------------------------------------------------------------------------- |
| Visual             | Information presented through text, images, icons, and animation.                   |
| Auditory           | Information communicated through speech, sounds, and audio signals.                 |
| Tactile and haptic | Information or feedback communicated through braille patterns, vibration, or force. |

Interaction modalities describe how interaction occurs rather than the specific devices or technologies through which it is performed. For example, keyboard commands may originate from a conventional keyboard or software that translates spoken commands into keyboard input. Such adaptations are often facilitated by **assistive technologies**, which are hardware or software products that support people with disabilities by providing alternative interaction mechanisms or adapting existing ones.

| Assistive technology         | Purpose                                                                                      |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| Screen readers               | Provide access to digital content through synthesized speech or a connected braille display. |
| Screen magnifiers            | Enlarge displayed content to support visual access.                                          |
| Refreshable braille displays | Represent digital textual information through dynamically changing braille cells.            |
| Voice control software       | Enable navigation and operation through spoken commands.                                     |
| Alternative keyboards        | Provide adapted mechanisms for keyboard input.                                               |
| Switch access devices        | Enable interaction through one or more switches.                                             |
| Eye tracking systems         | Enable interaction through detected gaze direction.                                          |

Users may combine several assistive technologies and interaction modalities when performing a task. They may also use **accessibility features**, such as text enlargement, zoom, contrast adjustments, reduced motion, alternative input settings, and caption controls. These features adapt presentation or interaction behavior and may be provided by the application, browser, or operating system. They can be used independently or together with assistive technologies.

!!! example "Combining Interaction Modalities and Assistive Technologies"

    A customer completing an online purchase uses a keyboard to navigate the checkout form and a screen reader to receive information about input fields and validation messages. A connected braille display allows the customer to verify the entered delivery address through tactile output. Although these mechanisms provide different forms of interaction, they depend on access to the same underlying application information and functionality.

To support such interaction, software must make relevant information about its content and interface components available to assistive technologies. This communication is facilitated through **accessibility application programming interfaces (APIs)**, which enable accessibility services to obtain information, monitor changes, and perform supported actions. In web applications, browsers interpret document structure and accessibility semantics to construct an **accessibility tree**, a structured representation of content and interface components from which relevant information is exposed through platform accessibility APIs.

| Accessibility information | Purpose                                            | Example                                           |
| ------------------------- | -------------------------------------------------- | ------------------------------------------------- |
| Accessible name           | Identifies a component or its purpose.             | Add to cart.                                      |
| Role                      | Identifies the type of component.                  | Button or checkbox.                               |
| State                     | Communicates the current condition of a component. | Expanded or checked.                              |
| Value                     | Communicates the current value of a component.     | Product quantity of three.                        |
| Relationships             | Associates components with related information.    | An input field associated with its error message. |
| Structure                 | Represents the organization of content.            | Heading hierarchy or list structure.              |

Correct visual presentation does not necessarily ensure that equivalent information is available to assistive technologies. A component may communicate its purpose or current state visually while failing to expose the corresponding accessibility information.

!!! example "Visual Presentation and Accessibility Information"

    An online shopping application provides an expandable section containing delivery options. When the section is opened, its content becomes visible and the graphical indicator changes direction. However, if the expanded state is not exposed through the accessibility interface, a customer using a screen reader may be unable to determine whether the section is open or closed.

Interaction modalities, assistive technologies, accessibility features, and accessibility information explain how software can accommodate different access needs. Determining which of these capabilities a particular product must support requires consideration of applicable accessibility standards and regulatory requirements.

## Accessibility Standards and Regulatory Requirements

**Accessibility standards and guidelines** provide a technical basis for defining accessibility requirements. Guidelines may contain normative requirements, as WCAG does. Legislation and regulation establish legal obligations, while contracts, procurement requirements, organizational policies, and product requirements may establish further obligations or expectations. These sources can reference technical frameworks and introduce additional requirements. The appropriate framework depends on the type of product and the content or functionality being evaluated.

| Framework                                      | Type                   | Scope and purpose                                                                             |
| ---------------------------------------------- | ---------------------- | --------------------------------------------------------------------------------------------- |
| Web Content Accessibility Guidelines (WCAG)    | Technical guidelines   | Accessibility of web content and web applications.                                            |
| Authoring Tool Accessibility Guidelines (ATAG) | Technical guidelines   | Accessibility of authoring tools and support for creating accessible web content.             |
| User Agent Accessibility Guidelines (UAAG)     | Technical guidelines   | Accessibility of browsers and other user agents.                                              |
| EN 301 549                                     | Technical standard     | Accessibility of information and communication technology products and services.              |
| ISO 14289 (PDF/UA)                             | International standard | Accessibility of PDF documents.                                                               |
| Section 508                                    | US legal requirement   | Accessibility obligations for applicable US federal information and communication technology. |

The [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/), [Authoring Tool Accessibility Guidelines (ATAG)](https://www.w3.org/WAI/standards-guidelines/atag/), and [User Agent Accessibility Guidelines (UAAG)](https://www.w3.org/WAI/standards-guidelines/uaag/) are developed through the [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/) of the World Wide Web Consortium (W3C). Together, they address complementary parts of the web ecosystem, while broader standards such as EN 301 549 cover multiple categories of information and communication technology, including web content, electronic documents, software, and hardware.

The applicability of legal obligations depends on the jurisdiction, product category, intended market, service provided, and responsible organization. Within the European Union, the [Web Accessibility Directive](https://eur-lex.europa.eu/eli/dir/2016/2102/oj) addresses websites and mobile applications of public sector bodies, while the [European Accessibility Act](https://eur-lex.europa.eu/eli/dir/2019/882/oj) addresses specified categories of products and services. Their different scopes must be considered when determining applicable obligations and technical evaluation requirements.

!!! example "Accessibility Requirements for Different Product Targets"

    An online shopping application provides a web interface through which customers browse products and complete purchases, as well as downloadable PDF invoices. The accessibility requirements for the web interface may reference WCAG, while requirements specific to the PDF invoices may additionally reference PDF/UA. If the shopping service falls within the scope of the European Accessibility Act, the evaluation must also consider the applicable legal obligations, including any requirements not fully addressed by these technical frameworks.

Conformance with one technical standard does not automatically establish conformance with other standards or compliance with all applicable regulatory requirements. For web content and web applications, WCAG provides a principal technical basis for evaluation, making its structure and conformance requirements particularly important.

## Web Content Accessibility Guidelines (WCAG)

The [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/) provide a technical basis for developing and evaluating accessible web content. WCAG has evolved through versions 2.0, 2.1, and 2.2. WCAG 2.2 adds nine success criteria compared with WCAG 2.1 and removes success criterion 4.1.1 Parsing. Earlier versions may remain applicable when referenced by legislation, contracts, or organizational requirements, so the required version must be established before evaluation.

WCAG organizes accessibility objectives and requirements through a hierarchy of **principles**, **guidelines**, and **success criteria**. Principles establish broad objectives, guidelines identify more specific objectives within each principle, and success criteria define testable requirements associated with those guidelines. The four principles are collectively known as **POUR**, an abbreviation of Perceivable, Operable, Understandable, and Robust.

| Principle      | Accessibility objective                                                               | Associated guidelines                                                                           |
| -------------- | ------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Perceivable    | Users can perceive information and interface components.                              | Text Alternatives, Time-based Media, Adaptable, Distinguishable.                                |
| Operable       | Users can navigate interfaces and operate functionality.                              | Keyboard Accessible, Enough Time, Seizures and Physical Reactions, Navigable, Input Modalities. |
| Understandable | Users can understand information and interface behavior.                              | Readable, Predictable, Input Assistance.                                                        |
| Robust         | Content can be interpreted reliably by user agents, including assistive technologies. | Compatible.                                                                                     |

Each success criterion is assigned to one of three **conformance levels**, A, AA, or AAA. These levels determine which requirements must be satisfied for a selected conformance target. They are cumulative: Level A requires Level A criteria, Level AA requires Level A and AA criteria, and Level AAA requires criteria from all three levels. Levels are assigned to success criteria, not principles or guidelines, so one guideline may contain criteria at different levels.

!!! example "Relationship Between WCAG Structure and Conformance Levels"

    Principle 1 Perceivable includes Guideline 1.4 Distinguishable, which addresses the ability to distinguish information from its surrounding presentation. Selected success criteria under this guideline illustrate how a single accessibility objective leads to different testable requirements.

    | Success criterion         | Level | Requirement addressed                                                                                        |
    | ------------------------- | ----- | ------------------------------------------------------------------------------------------------------------ |
    | 1.4.1 Use of Color        | A     | Color must not be the only visual means of communicating information or distinguishing elements.             |
    | 1.4.3 Contrast (Minimum)  | AA    | Text must meet minimum contrast requirements, subject to specified exceptions.                               |
    | 1.4.4 Resize Text         | AA    | Text must be resizable up to 200% without loss of content or functionality, subject to specified exceptions. |
    | 1.4.6 Contrast (Enhanced) | AAA   | Text must meet enhanced contrast requirements, subject to specified exceptions.                              |
    | 1.4.10 Reflow             | AA    | Content must reflow without loss of information or functionality under specified conditions.                 |

    For an online shopping application targeting WCAG 2.2 Level AA, the applicable A and AA criteria must be satisfied across all four principles. Enhanced contrast under 1.4.6 is not required for AA conformance, although it may be an additional product requirement.

Level AA is a common conformance target, although the required level depends on applicable obligations and product requirements. W3C does not recommend requiring Level AAA as a general policy for entire websites because some AAA criteria cannot be satisfied for all content. Conformance levels describe sets of requirements rather than defect severity or percentages of criteria satisfied, while the severity of an accessibility failure depends on its impact on users and their ability to complete intended tasks.

The [WCAG 2.2 specification](https://www.w3.org/TR/WCAG22/) defines normative requirements, supported by informative resources such as [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/), which explains the intent and benefits of success criteria, and [Techniques for WCAG](https://www.w3.org/WAI/WCAG22/Techniques/), which provides possible implementation techniques, evaluation procedures, and common failures. These techniques are not mandatory if an alternative implementation satisfies the applicable success criterion. However, satisfying individual success criteria alone is insufficient to establish WCAG conformance, which must also be assessed against all five **conformance requirements** governing the applicable level, content, processes, and use of technologies.

| Conformance requirement                            | Description                                                                                                                              | Example                                                                                                              |
| -------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Conformance level                                  | All success criteria required for the claimed level must be satisfied.                                                                   | A keyboard accessibility failure at Level A prevents Level AA conformance.                                           |
| Full pages                                         | Conformance applies to complete pages, not selected parts.                                                                               | An accessible checkout form is insufficient if navigation on the page is inaccessible.                               |
| Complete processes                                 | Every page in a complete process must conform at the specified level or higher.                                                          | Delivery, payment, and confirmation pages must all conform.                                                          |
| Accessibility-supported ways of using technologies | Only accessibility-supported uses of technologies may be relied upon to satisfy success criteria.                                        | A custom payment control must support accessible interaction in the relevant user agents and assistive technologies. |
| Non-interference                                   | Content not relied upon for conformance must not interfere with access to the rest of the page; specified criteria apply to all content. | An optional widget must not trap keyboard focus.                                                                     |

Because WCAG conformance does not guarantee that every accessibility need is accommodated, the evaluation scope must account for both the applicable WCAG requirements and any additional accessibility requirements established for the product.

## Accessibility Requirements, Scope, and Coverage

**Accessibility requirements** establish what a product must satisfy, while the **scope of accessibility testing** identifies which requirements, components, pages, user processes, interaction conditions, and technical environments are included in evaluation. Requirements derived from the sources established earlier must be interpreted in relation to the intended users and the content and functionality to which they apply. For example, caption requirements for prerecorded video do not apply to a page without such media. Non-applicable criteria should be distinguished from criteria that have not yet been evaluated, and the reason for non-applicability should be recorded.

!!! example "Establishing Accessibility Requirements and Evaluation Scope"

    An online shopping application is required to conform to WCAG 2.2 Level AA. The evaluation of its account registration process includes the registration form, input validation, error correction, and account creation confirmation. Applicable accessibility requirements establish that users must be able to navigate and operate the registration controls through a keyboard interface, identify the purpose of input fields, and obtain information about validation errors. The evaluation scope includes the complete registration process and the relevant browser and assistive technology configurations through which these requirements will be evaluated.

An **accessibility interaction scenario** describes a task performed under defined interaction conditions. The modalities, assistive technologies, and accessibility features introduced earlier provide the basis for selecting these conditions. Rather than treating each mechanism as a separate test type, scenarios combine relevant mechanisms and constraints within a task. An **evaluation configuration** identifies the technical environment used to evaluate that scenario, including the browser, operating system, device, and assistive technology. The selected combinations should reflect applicable requirements and user needs. Although simulating restricted sensory or motor interaction may reveal barriers, it does not reproduce the experiences of people with disabilities or replace evaluation involving those users.

!!! example "Interaction Scenarios and Evaluation Configurations"

    A checkout scenario may require entering delivery information, correcting errors, and completing payment using keyboard input and screen reader output without relying on visual presentation. The same scenario can be evaluated using different supported browser and screen reader combinations. A separate scenario may examine checkout with enlarged content, since it addresses different presentation barriers.

Once accessibility requirements, evaluation scope, and relevant interaction scenarios have been established, **accessibility test coverage** describes the extent to which the identified evaluation targets and conditions have been addressed. Coverage can be considered from several complementary perspectives, depending on the objectives of the evaluation.

| Coverage perspective          | Evaluation focus                                     | Example                                                                   |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------- |
| Requirements coverage         | Applicable requirements addressed by testing.        | WCAG success criteria evaluated.                                          |
| Component coverage            | Interface components and content elements evaluated. | Buttons, dialogs, forms, and menus.                                       |
| Page coverage                 | Pages, templates, and relevant states evaluated.     | Cart and checkout pages, including error states.                          |
| User process coverage         | Complete user processes evaluated.                   | Registration and purchasing.                                              |
| Interaction scenario coverage | Selected ways of interacting evaluated.              | Checkout using keyboard and screen reader.                                |
| Configuration coverage        | Selected technical environments evaluated.           | Browser, operating system, device, and assistive technology combinations. |

These coverage perspectives complement one another because evaluating all identified components does not necessarily establish coverage of complete user processes, just as evaluating a process through one interaction modality does not establish coverage of other relevant modalities. Assistive technology coverage may therefore be considered through both interaction scenarios and configurations, depending on whether the evaluation focuses on the way users interact with the product or the specific technologies through which that interaction occurs.

The selection of evaluation targets and configurations may be guided by the principles established in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md). Greater evaluation effort may be directed toward essential user processes, frequently used components, complex interaction mechanisms, and areas where accessibility failures could prevent users from completing important tasks. Representative selection can also help address repeated components, similar page templates, and comparable interaction conditions without evaluating every possible combination. However, such selection determines the extent of testing rather than reducing the requirements the product must satisfy.

The **scope of accessibility testing** must therefore be distinguished from the **scope of WCAG conformance**. Evaluating representative pages, selected components, or supported configurations may provide evidence concerning particular accessibility requirements, but it does not automatically establish conformance for an entire website or complete user process. Similarly, achieving the planned test coverage does not demonstrate that all accessibility requirements have been satisfied, since coverage describes what has been evaluated rather than whether the evaluated requirements have been met. Determining whether those requirements are satisfied depends on the evidence obtained through appropriate accessibility testing approaches.

## Accessibility Testing Approaches

**Accessibility testing approaches** describe how evidence about accessibility is obtained. They can be distinguished according to whether software is executed, how checks are performed, which interaction conditions are used, and who participates in the evaluation. These dimensions describe different aspects of a testing activity rather than mutually exclusive test types.

| Classification dimension | Distinction                                                       | Evaluation purpose                                                                                        |
| ------------------------ | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Software execution       | Static and dynamic testing.                                       | Examine work products without execution or evaluate software behavior during execution.                   |
| Evaluation mechanism     | Manual and automated testing.                                     | Apply human judgment or repeatable checks performed by tools.                                             |
| Interaction conditions   | Testing with or without selected assistive technologies.          | Examine accessibility properties and interaction through relevant mechanisms.                             |
| Evaluator involvement    | Testers, accessibility specialists, and people with disabilities. | Obtain technical evidence, specialized interpretation, and evidence of barriers experienced during tasks. |

These dimensions can be combined. For example, an accessibility specialist may perform manual dynamic testing with a screen reader, while a developer may perform automated static analysis of source code. The suitability of each combination depends on the requirements being evaluated and the evidence needed. Static examination can identify implementation problems but cannot independently establish accessible interaction during execution. Dynamic testing provides behavioral evidence, although its findings are limited to the evaluated states and conditions.

Automated checks support efficient and repeatable evaluation of detectable properties, but their results depend on the rules and technologies supported by the tool. Manual evaluation enables contextual interpretation of requirements and findings, including whether information is meaningful and interaction is appropriate. Combining these mechanisms helps address limitations that neither can overcome independently.

!!! example "Complementary Manual and Automated Accessibility Testing"

    An online shopping application displays product images with alternative text. An automated accessibility testing tool may identify images that do not provide the required alternative text attributes. However, an image containing alternative text such as "image123" may not be reported as a violation by a rule that only checks for the presence of the attribute. A contextual evaluation is needed to determine whether the alternative text communicates the relevant information about the product.

!!! example "Expert Evaluation and Accessibility User Testing"

    An online shopping application provides a product filtering mechanism that updates the displayed results whenever a customer changes a filter. An accessibility expert examines whether the filter controls communicate their purpose and state, whether they can be operated through appropriate input mechanisms, and whether changes to the product results are communicated to assistive technologies. During accessibility user testing, participants using screen readers may additionally experience difficulties maintaining orientation when repeatedly modifying filters and reviewing the updated results. These observations provide evidence about the accessibility of the complete interaction that complements the technical findings.

Expert evaluation provides specialized interpretation of requirements, while accessibility user testing reveals barriers experienced by participants during representative tasks. Findings from either approach must be interpreted within the evaluated scope, including the tasks, access needs, and technical environments represented. Neither the absence of automated findings nor successful interaction by selected participants establishes WCAG conformance. The combination of approaches should reflect the established scope, coverage objectives, and accessibility risks, as well as the work products available at each stage of software development.

## Accessibility Testing in the Software Development Lifecycle

Accessibility testing contributes to broader **accessibility assurance**, which includes establishing requirements, designing accessible interfaces, implementing accessibility properties, and evaluating the resulting work products. Barriers may originate at any of these points, so testing should begin with available requirements and designs and continue through implementation, release, and maintenance.

| Development activity          | Accessibility evaluation focus                                                                                      |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Requirements analysis         | Identification and review of accessibility requirements, applicable standards, conformance targets, and user needs. |
| Software and interface design | Evaluation of interaction mechanisms, navigation structures, visual presentation, and proposed interface behavior.  |
| Implementation                | Examination of accessibility semantics, component implementation, and support for accessible interaction.           |
| Software verification         | Evaluation of implemented accessibility properties, interaction behavior, and complete user processes.              |
| Product acceptance            | Assessment of whether the product satisfies established accessibility acceptance criteria and relevant user needs.  |
| Release and deployment        | Verification that the release configuration and deployed content preserve the evaluated accessibility properties.   |
| Maintenance and evolution     | Evaluation of new or modified functionality and preservation of previously established accessibility properties.    |

In iterative and incremental development, accessibility requirements, designs, implementation, and interaction behavior may be evaluated within each iteration rather than through a fixed sequence of activities. Continuous integration workflows can incorporate automated accessibility checks to provide repeatable feedback when implementation changes occur. During maintenance and evolution, **accessibility regression testing** examines whether changes introduce barriers into previously evaluated interactions. Regression test selection should reflect the nature of the changes, their potential impact on accessibility, and the importance of affected functionality.

The applicability of accessibility testing at different test levels depends on the test object and requirements. Component testing may examine keyboard operation of an individual dialog, while component integration testing may examine focus movement between interacting components. System integration testing may examine accessibility barriers introduced by an external payment interface. System testing evaluates complete interfaces and user processes under supported interaction conditions, while acceptance testing assesses the product against established accessibility acceptance criteria.

Across these development activities and test levels, accessibility evaluation is a shared responsibility. Requirements specialists establish accessibility expectations, designers consider accessible presentation and interaction, developers implement the necessary accessibility properties, and testers evaluate whether the resulting software satisfies the applicable requirements. Accessibility specialists and people with disabilities may contribute specialized knowledge and direct interaction evidence to these activities.

!!! example "Accessibility Evaluation Throughout Checkout Development"

    During the development of an online shopping application, a review of the proposed checkout design may identify that validation errors are communicated exclusively through color. Addressing this barrier before implementation allows developers to incorporate additional error identification mechanisms into the form controls. During system testing, the evaluation examines whether customers can identify and correct invalid information throughout the complete checkout process. If a new payment method subsequently changes the checkout interaction sequence, accessibility regression testing examines whether previously accessible interactions remain available.

Building on these theoretical foundations, [Accessibility Testing Level 2](../2_level/2_accessibility_testing.md) examines practical techniques and tools for evaluating text alternatives, visual presentation, content adaptation, semantic structure, keyboard interaction, focus management, forms, dynamic content, motion, and interaction through assistive technologies.
