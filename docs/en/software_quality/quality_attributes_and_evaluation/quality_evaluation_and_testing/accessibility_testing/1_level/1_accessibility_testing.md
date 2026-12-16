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

**Accessibility Testing Level 1** introduces the theoretical foundations of accessibility evaluation. We examine accessibility needs and barriers, interaction modalities, assistive technologies, and the standards and regulatory requirements that guide accessibility evaluation. We also explore how accessibility requirements, evaluation scope, and coverage are established, how different testing approaches provide accessibility evidence, and how accessibility testing is incorporated throughout the software development lifecycle. To establish a foundation for these topics, we begin by examining the relationship between accessibility and software quality characteristics.

## Accessibility and Related Quality Characteristics

As established in [Software Quality Models and Characteristics Level 1](../../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** defines *inclusivity* as a subcharacteristic of interaction capability. Accessibility represents an important aspect of inclusivity, which also encompasses broader considerations associated with human diversity. Accessibility barriers may affect properties associated with other subcharacteristics of interaction capability, influencing how users recognize, learn, operate, and understand software.

| Quality subcharacteristic       | Relationship with accessibility                                                                                                  |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Appropriateness recognizability | Recognizing whether software meets user needs depends on access to information about its purpose and capabilities.               |
| Learnability                    | Learning to use software depends on access to instructions, demonstrations, and opportunities to interact with functionality.    |
| Operability                     | Operating and controlling software depends on whether its interaction mechanisms accommodate different user capabilities.        |
| User error protection           | Preventing and correcting errors depends on whether users can perceive warnings and operate error recovery mechanisms.           |
| User engagement                 | Presentation and interaction mechanisms intended to encourage engagement should not introduce sensory or interaction barriers.   |
| User assistance                 | Obtaining help depends on whether assistance mechanisms and supporting information are accessible when needed.                   |
| Self-descriptiveness            | Understanding the current system state and available actions depends on whether relevant information is communicated accessibly. |

Accessibility is particularly closely related to **usability**, since both concern interaction between users and software. Whereas accessibility testing focuses on barriers that restrict access, usability testing evaluates whether specified users can achieve their intended goals effectively, efficiently, and with satisfaction within a specified context of use. Satisfying accessibility requirements does not necessarily establish satisfactory usability, while satisfactory usability demonstrated with one group of users does not establish accessibility for people whose access needs were not represented in the evaluation.

!!! example "Distinguishing Accessibility and Usability Testing"

    An online shopping application provides a checkout process in which all controls can be operated using a keyboard, input fields have accessible labels, and validation messages are communicated appropriately to screen readers. Although these properties address particular accessibility requirements, usability evaluation may reveal that customers spend unnecessary time and effort navigating numerous pages before completing a purchase.

Accessibility may also depend on properties associated with other product quality characteristics, particularly when deficiencies in these properties restrict access to information or functionality.

| Quality characteristic | Relationship with accessibility                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| Functional suitability | Accessibility depends on the correct operation of functionality such as caption controls and alternative navigation.         |
| Compatibility          | Accessibility depends on successful interaction with supported assistive technologies and platform accessibility services.   |
| Performance efficiency | Delayed information or feedback may make it difficult for users to recognize system responses and continue interacting.      |
| Reliability            | Failures in accessibility mechanisms may prevent users from continuing or completing their intended tasks.                   |
| Security               | Authentication and other security controls may restrict access when they depend on particular sensory or motor capabilities. |
| Flexibility            | Adaptation to different presentation settings and interaction conditions may be necessary to accommodate user needs.         |

Evaluating these quality characteristics does not automatically constitute accessibility testing, since the distinction depends on the requirements being evaluated and the purpose for which evidence is collected. Determining whether a particular software property introduces an accessibility barrier therefore requires understanding the capabilities and access needs of the people who interact with the product.

## Accessibility Needs and Barriers

**Accessibility needs** arise from differences in how people perceive information, process content, communicate, and interact with products, depending on their individual capabilities and circumstances. An **accessibility barrier** occurs when the characteristics of a product do not adequately accommodate these needs, making information or functionality difficult or impossible to access. The following table distinguishes common areas of accessibility concern according to the capabilities involved, the associated access needs, and examples of barriers that may arise.

| Area                     | Associated limitations and conditions                                                          | Accessibility needs                                                                  | Examples of accessibility barriers                                            |
| ------------------------ | ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- |
| Visual                   | Blindness, low vision, and color vision deficiencies.                                          | Nonvisual representations, adjustable presentation, and distinguishable information. | Missing text alternatives, insufficient contrast, color-only information.     |
| Auditory                 | Deafness and different degrees of hearing loss.                                                | Visual or textual alternatives to auditory information.                              | Missing captions, audio-only instructions and notifications.                  |
| Motor                    | Limitations affecting mobility, dexterity, precision, and physical control.                    | Alternative input mechanisms and interactions requiring less physical effort.        | Mouse-only controls, complex gestures, small interactive targets.             |
| Cognitive                | Difficulties affecting memory, attention, comprehension, learning, and information processing. | Clear information, predictable interactions, and understandable guidance.            | Complex instructions, inconsistent navigation, unclear error messages.        |
| Speech                   | Difficulties affecting speech production and articulation.                                     | Interaction mechanisms that do not require particular speech capabilities.           | Mandatory voice commands or speech-based authentication.                      |
| Neurological and sensory | Photosensitivity, vestibular sensitivity, and sensory processing difficulties.                 | Presentation that accommodates sensory sensitivities and avoids harmful stimuli.     | Hazardous flashing content, unexpected motion, excessive sensory stimulation. |

Accessibility needs may differ considerably within the same area. Blindness may require nonvisual representations, while low vision may require magnification or adjustable presentation, and color vision deficiencies may require information to be distinguishable through properties other than color. These areas overlap because a person may have multiple access needs and people with different capabilities may encounter the same barrier. Such needs may also arise from permanent disabilities, temporary limitations, or situational difficulties.

| Circumstance           | Description                                                            | Example                                                              |
| ---------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Permanent disability   | An enduring condition that affects particular capabilities.            | A person with hearing loss relies on captions to understand a video. |
| Temporary limitation   | A condition that affects particular capabilities for a limited period. | A person with an injured hand cannot operate a mouse comfortably.    |
| Situational difficulty | An environmental or contextual condition that restricts interaction.   | A person in a noisy environment cannot hear spoken instructions.     |

Although these circumstances differ, they may introduce similar accessibility needs. Evaluation should therefore focus on the needs associated with particular interactions rather than assume that a person's diagnosis or circumstances independently determine how they interact with software.

!!! example "Accessibility Needs Within an Account Registration Process"

    An online shopping application provides an account registration form through which customers enter personal information and create an account. Evaluating the form for customers with visual limitations involves examining whether input fields and validation messages can be identified without relying on visual presentation, while addressing motor limitations requires evaluating whether the form can be completed without using a mouse. For customers with cognitive limitations, the evaluation considers the clarity of instructions, predictability of navigation, and guidance provided when correcting invalid information.

Accommodating accessibility needs does not necessarily require identical presentation or interaction mechanisms for every user. Products may provide alternative ways of receiving information and operating functionality through built-in accessibility features or support for assistive technologies.

## Interaction Modalities and Assistive Technologies

An **interaction modality** refers to the means through which users provide input to a product or receive information from it. Supporting multiple modalities allows products to accommodate different capabilities, preferences, and circumstances. Input modalities enable users to enter information, communicate instructions, and operate functionality.

| Input modality | Description                                                           |
| -------------- | --------------------------------------------------------------------- |
| Keyboard       | Interaction through individual keys, key combinations, and shortcuts. |
| Pointer        | Interaction through pointing, selecting, dragging, and scrolling.     |
| Touch          | Interaction through direct contact with a touch-sensitive surface.    |
| Speech         | Interaction through spoken commands or dictated information.          |
| Switch input   | Interaction through the activation of one or more physical switches.  |
| Gaze           | Interaction through detected eye movements or gaze direction.         |

**Output modalities** determine how information, system responses, and changes in system state are communicated. Alternative output modalities can reduce dependence on particular sensory capabilities.

| Output modality | Description                                                          |
| --------------- | -------------------------------------------------------------------- |
| Visual          | Information presented through text, images, icons, and animation.    |
| Auditory        | Information communicated through speech, sounds, and audio signals.  |
| Tactile         | Information communicated through physical patterns, such as braille. |
| Haptic          | Information or feedback communicated through vibration or force.     |

Interaction modalities are not necessarily associated with a single input or output device. Keyboard input may originate from a conventional keyboard, an alternative keyboard, or software that translates another form of input into keyboard commands. Similarly, textual information may be presented visually, converted into synthesized speech, or represented through braille. These alternative forms of interaction are often facilitated by **assistive technologies**, which are hardware or software products that support people with disabilities by adapting information presentation, translating input into supported commands, or providing alternative interaction mechanisms.

| Assistive technology         | Purpose                                                                                   |
| ---------------------------- | ----------------------------------------------------------------------------------------- |
| Screen readers               | Present textual and structural information through synthesized speech or braille.         |
| Screen magnifiers            | Enlarge displayed content and may provide additional visual presentation adjustments.     |
| Refreshable braille displays | Present digital textual information through dynamically changing braille cells.           |
| Voice control software       | Enable navigation, text entry, and control activation through spoken commands.            |
| Alternative keyboards        | Provide adapted layouts, key arrangements, or input mechanisms for different motor needs. |
| Switch access devices        | Enable navigation and control through the activation of one or more switches.             |
| Eye tracking systems         | Enable navigation, selection, and control through detected gaze direction.                |

Users may combine several assistive technologies and interaction modalities, making it necessary to evaluate how they operate together during complete user processes.

!!! example "Combining Interaction Modalities and Assistive Technologies"

    A customer using an online shopping application operates the checkout form through keyboard input while a screen reader presents information about input fields, available controls, and validation messages through synthesized speech. The customer may also use a refreshable braille display to read and verify the entered delivery address.

In addition to supporting assistive technologies, products may provide **accessibility features** that allow users to adapt presentation and interaction behavior. These features may be provided by the application itself, the browser, or the operating system and can be used independently or in combination with assistive technologies.

| Accessibility feature         | Purpose                                                                     |
| ----------------------------- | --------------------------------------------------------------------------- |
| Text enlargement              | Increases text size to improve readability.                                 |
| Zoom                          | Enlarges displayed content and interface elements.                          |
| Contrast adjustment           | Modifies color and contrast settings to improve visual distinguishability.  |
| Reduced motion                | Reduces or removes nonessential animations and motion effects.              |
| Alternative input settings    | Adjusts input behavior to accommodate different physical capabilities.      |
| Caption and subtitle settings | Adjusts the presentation of textual alternatives to audiovisual content.    |
| Display and color adjustments | Modifies brightness, color filters, and other visual presentation settings. |

Accessibility evaluation considers whether software remains accessible when these settings change. Enlarging content should not make essential controls unavailable, while reducing motion should preserve access to information conveyed through animation.

Assistive technologies often depend on **accessibility application programming interfaces (APIs)** to obtain information about interface components, monitor changes, and perform supported actions. In web applications, browsers interpret document structure and accessibility semantics to construct an **accessibility tree**, which represents content and interface components in a form suitable for accessibility services. Relevant information from this representation is exposed through platform accessibility APIs.

| Accessibility information | Purpose                                                                      |
| ------------------------- | ---------------------------------------------------------------------------- |
| Accessible name           | Identifies a component or communicates its purpose.                          |
| Role                      | Identifies the type of component and its expected interaction behavior.      |
| State                     | Communicates conditions such as whether a control is expanded or checked.    |
| Value                     | Communicates the current value of a component, such as a slider.             |
| Relationships             | Associates components with relevant labels, descriptions, or other elements. |
| Structure                 | Communicates the organization and hierarchy of content and components.       |

Correct visual presentation does not necessarily ensure that equivalent accessibility information is available to assistive technologies. Accessibility evaluation must therefore consider both the observable behavior of interface components and whether their semantic information accurately represents their purpose, structure, and current state.

!!! example "Visual Presentation and Accessibility Information"

    An online shopping application provides an expandable section containing delivery options. When a customer activates its control, the section becomes visible and the graphical indicator changes direction. However, if the control does not expose its expanded or collapsed state through the accessibility interface, a customer using a screen reader may be unable to determine whether the delivery options are currently displayed.

Although alternative interaction modalities, accessibility features, and assistive technology support contribute to accessible interaction, the mechanisms and properties that a product must support depend on its applicable accessibility standards and regulatory requirements.

## Accessibility Standards and Regulatory Requirements

**Accessibility standards and guidelines** provide principles, technical requirements, and evaluation criteria that support consistent accessibility evaluation. **Regulatory requirements** establish legal obligations, while contracts, procurement requirements, organizational policies, and product requirements may establish additional expectations. These sources differ in their purpose, scope, and authority.

| Requirement source         | Purpose                                                                                      |
| -------------------------- | -------------------------------------------------------------------------------------------- |
| Accessibility standards    | Establish technical requirements and criteria for evaluating accessibility.                  |
| Accessibility guidelines   | Provide principles, requirements, or recommendations for accessible design and evaluation.   |
| Legislation and regulation | Establish legally binding accessibility obligations within an applicable jurisdiction.       |
| Contractual requirements   | Establish accessibility obligations agreed upon between contracting parties.                 |
| Procurement requirements   | Specify accessibility conditions that products or services must satisfy during acquisition.  |
| Organizational policies    | Establish accessibility expectations applicable within an organization.                      |
| Product requirements       | Define accessibility expectations associated with particular product capabilities and needs. |

These sources may complement one another because legislation, contracts, procurement requirements, and organizational policies can reference established accessibility standards or guidelines while introducing additional obligations associated with particular products, users, or contexts of use. Since accessibility frameworks address different types of products and technologies, selecting an appropriate evaluation basis requires understanding their intended scope and relevance to the product being evaluated.

| Standard, guideline, or framework              | Scope and purpose                                                                                          |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Web Content Accessibility Guidelines (WCAG)    | Define accessibility principles and testable success criteria for web content and web applications.        |
| Authoring Tool Accessibility Guidelines (ATAG) | Address the accessibility of authoring tools and their support for creating accessible web content.        |
| User Agent Accessibility Guidelines (UAAG)     | Address the accessibility of user agents, including browsers and media players.                            |
| EN 301 549                                     | Specifies accessibility requirements for information and communication technology products and services.   |
| ISO 14289 (PDF/UA)                             | Defines technical requirements for accessible PDF documents.                                               |
| Section 508                                    | Establishes accessibility obligations for information and communication technology in US federal agencies. |

The [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/), [Authoring Tool Accessibility Guidelines (ATAG)](https://www.w3.org/WAI/standards-guidelines/atag/), and [User Agent Accessibility Guidelines (UAAG)](https://www.w3.org/WAI/standards-guidelines/uaag/) are developed through the [Web Accessibility Initiative (WAI)](https://www.w3.org/WAI/) of the World Wide Web Consortium (W3C). Together, they address complementary parts of the web ecosystem, while broader standards such as EN 301 549 cover multiple categories of information and communication technology, including web content, electronic documents, software, and hardware.

The applicability of legal obligations depends on the jurisdiction, product category, intended market, service provided, and responsible organization. Within the European Union, the [Web Accessibility Directive](https://eur-lex.europa.eu/eli/dir/2016/2102/oj) addresses websites and mobile applications of public sector bodies, while the [European Accessibility Act](https://eur-lex.europa.eu/eli/dir/2019/882/oj) addresses specified categories of products and services. Their different scopes must be considered when determining applicable obligations and technical evaluation requirements.

!!! example "Accessibility Requirements for Different Product Targets"

    An online shopping application provides a web interface through which customers browse products and complete purchases, as well as downloadable PDF invoices. The accessibility requirements for the web interface may reference WCAG, while requirements specific to the PDF invoices may additionally reference PDF/UA. If the shopping service falls within the scope of the European Accessibility Act, the evaluation must also consider the applicable legal obligations, including any requirements not fully addressed by these technical frameworks.

Conformance with one technical standard does not automatically establish conformance with other standards or compliance with all applicable regulatory requirements. For web content and web applications, WCAG provides a principal technical basis for evaluation, making its structure and conformance requirements particularly important.

## Web Content Accessibility Guidelines (WCAG)

The [Web Content Accessibility Guidelines (WCAG)](https://www.w3.org/WAI/standards-guidelines/wcag/) provide an internationally recognized technical basis for developing and evaluating accessible web content. WCAG has evolved through several versions, including WCAG 2.0, WCAG 2.1, and WCAG 2.2, extending accessibility requirements to address additional user needs and interaction conditions. WCAG 2.2 introduces nine additional success criteria compared with WCAG 2.1 and removes the obsolete success criterion 4.1.1 Parsing. Since earlier versions may remain applicable when referenced by legislation, contracts, or organizational requirements, the required version must be identified before establishing evaluation criteria. Within each version, accessibility requirements are organized through a hierarchy of **principles**, **guidelines**, and **success criteria**, progressing from broad accessibility objectives to specific, testable requirements.

| Structural element | Purpose                                                                                     |
| ------------------ | ------------------------------------------------------------------------------------------- |
| Principles         | Establish the fundamental qualities that accessible web content should possess.             |
| Guidelines         | Define broader accessibility objectives associated with each principle.                     |
| Success criteria   | Establish testable requirements used to determine whether accessibility objectives are met. |

The interpretation and application of these requirements are supported by additional resources, including [Understanding WCAG](https://www.w3.org/WAI/WCAG22/Understanding/) and [Techniques for WCAG](https://www.w3.org/WAI/WCAG22/Techniques/), which explain the intended meaning and benefits of success criteria and provide possible implementation and evaluation approaches. Unlike the normative requirements defined by WCAG, these resources are informative, meaning that a particular technique is not mandatory if another implementation satisfies the corresponding success criterion.

!!! example "Relationship Between Principles, Guidelines, and Success Criteria"

    Within WCAG 2.2, Principle 1 Perceivable establishes that information and user interface components must be presented in ways users can perceive. Guideline 1.1 Text Alternatives addresses the provision of textual alternatives for non-text content, while success criterion 1.1.1 Non-text Content establishes specific requirements for those alternatives. An online shopping application that displays informative product images may satisfy the relevant requirement by providing appropriate alternative text through the HTML `alt` attribute. The evaluation examines whether the alternative serves an equivalent purpose rather than merely verifying the presence of the attribute.

The four foundational WCAG principles are collectively known as **POUR**, which stands for **Perceivable**, **Operable**, **Understandable**, and **Robust**. Each principle addresses a complementary aspect of accessibility and provides a foundation for its associated guidelines and success criteria.

| Principle      | Accessibility objective                                                                           | Examples of evaluation considerations                                         |
| -------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Perceivable    | Information and user interface components can be perceived by users with different sensory needs. | Text alternatives, captions, color contrast, text resizing, and reflow.       |
| Operable       | Interface components and navigation can be operated through appropriate interaction mechanisms.   | Keyboard access, focus management, navigation, gestures, and time limits.     |
| Understandable | Information and interface behavior can be understood by users.                                    | Readable content, predictable interactions, instructions, and error guidance. |
| Robust         | Content can be interpreted reliably by user agents, including assistive technologies.             | Accessible names, roles, states, values, and programmatic notifications.      |

The principles do not represent separate stages of accessibility testing, since a single component or user process may involve requirements associated with several principles. Evaluation is performed against the corresponding success criteria, which WCAG assigns to three **conformance levels**, identified as **A**, **AA**, and **AAA**. These levels are cumulative, meaning that conformance at a higher level requires satisfying the success criteria assigned to that level and all preceding levels.

| Conformance level | Required success criteria        | Examples of requirements                                                                    |
| ----------------- | -------------------------------- | ------------------------------------------------------------------------------------------- |
| Level A           | Level A                          | Text alternatives for informative images and keyboard access to functionality.              |
| Level AA          | Level A and Level AA             | Minimum text contrast, text resizing, and visible keyboard focus.                           |
| Level AAA         | Level A, Level AA, and Level AAA | Enhanced text contrast and sign language interpretation for prerecorded synchronized media. |

Level AA is a common conformance target for web accessibility projects, although the required level depends on applicable legislation, contracts, organizational policies, and product requirements. Level AAA represents the highest conformance level, but W3C does not recommend requiring it as a general policy for entire websites because some Level AAA success criteria cannot be satisfied for all types of content. Conformance levels describe sets of requirements rather than the severity of individual accessibility failures or the percentage of success criteria satisfied.

!!! example "Evaluating WCAG Level AA Conformance"

    An online shopping application is required to conform to WCAG 2.2 Level AA. During evaluation, the checkout process satisfies the applicable Level AA success criteria but contains a payment control that cannot be operated using a keyboard, resulting in a failure of a Level A success criterion. Consequently, the checkout process does not achieve Level AA conformance because the requirements associated with both Level A and Level AA must be satisfied.

Satisfying the success criteria associated with a particular conformance level is only one condition for establishing WCAG conformance. The [WCAG 2.2 specification](https://www.w3.org/TR/WCAG22/) defines five **conformance requirements** that also address the completeness of the evaluated content and processes, the accessibility support of technologies, and the prevention of interference with accessible content.

| Conformance requirement                            | Description                                                                                             |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Conformance level                                  | All success criteria required for the claimed conformance level must be satisfied.                      |
| Full pages                                         | Conformance applies to complete web pages rather than selected components or portions of a page.        |
| Complete processes                                 | Every web page within a complete process must conform at the specified level or higher.                 |
| Accessibility-supported ways of using technologies | Only accessibility-supported uses of technologies may be relied upon to satisfy success criteria.       |
| Non-interference                                   | Content that is not relied upon for conformance must not interfere with access to the rest of the page. |

WCAG conformance does not guarantee that every accessibility need is accommodated. Evaluation must therefore consider additional requirements when establishing its scope and coverage.

## Accessibility Requirements, Scope, and Coverage

**Accessibility requirements** define the conditions a product must satisfy to meet its accessibility expectations, while the **scope of accessibility testing** determines which product components, content, user processes, and interaction conditions are included in the evaluation. Establishing an appropriate scope requires translating applicable standards and broader accessibility expectations into defined evaluation objectives that reflect the characteristics of the product and its intended users.

| Factor                  | Evaluation consideration                                                                       |
| ----------------------- | ---------------------------------------------------------------------------------------------- |
| Applicable requirements | Accessibility standards, versions, regulatory obligations, and product requirements.           |
| Conformance target      | The required WCAG conformance level or other applicable conformance criteria.                  |
| Product scope           | Components, pages, content, functionality, and complete user processes included in evaluation. |
| User needs              | Relevant accessibility needs and potential barriers associated with product use.               |
| Interaction scenarios   | Ways in which users perceive information and interact with the product.                        |
| Supported environments  | Relevant browsers, operating systems, devices, and assistive technologies.                     |
| Evaluation criteria     | Conditions used to determine whether accessibility requirements have been satisfied.           |

Requirements must be interpreted in the context of the functionality and interaction mechanisms to which they apply.

!!! example "Establishing Accessibility Requirements and Evaluation Scope"

    An online shopping application is required to conform to WCAG 2.2 Level AA. The evaluation of its account registration process includes the registration form, input validation, error correction, and account creation confirmation. Applicable accessibility requirements establish that users must be able to navigate and operate the registration controls through a keyboard interface, identify the purpose of input fields, and obtain information about validation errors. The evaluation scope includes the complete registration process and the relevant browser and assistive technology configurations through which these requirements will be evaluated.

An **accessibility interaction scenario** describes a particular way of accessing information or operating functionality under defined interaction conditions. Whereas requirements establish what must be satisfied, scenarios describe the circumstances under which those requirements are evaluated.

| Interaction scenario             | Evaluation focus                                                                            |
| -------------------------------- | ------------------------------------------------------------------------------------------- |
| Conventional interaction         | Access to information and functionality through commonly used input and output mechanisms.  |
| Alternative input                | Operation through keyboard input, speech input, switch input, or other input mechanisms.    |
| Assistive technology interaction | Access to information and functionality through relevant assistive technologies.            |
| Enlarged content                 | Access to information and controls when text enlargement or magnification is applied.       |
| Adjusted visual presentation     | Access to information when contrast, color, or other display settings are modified.         |
| Reduced motion                   | Access to information and functionality when motion effects are reduced.                    |
| Restricted sensory interaction   | Access to information without relying exclusively on a particular sensory modality.         |
| Restricted motor interaction     | Operation of functionality without requiring particular movements or physical capabilities. |

These scenarios are not mutually exclusive because users may combine interaction modalities, assistive technologies, and accessibility settings within the same process. Their selection should reflect relevant accessibility requirements and user needs rather than assume that every possible interaction combination must be evaluated. Simulating restricted sensory or motor interaction may help identify particular accessibility barriers, but such simulations do not reproduce the experiences of people with disabilities or replace evaluation involving those users.

!!! example "Accessibility Interaction Scenarios Within a Checkout Process"

    An online shopping application allows customers to enter delivery information, select a payment method, and confirm a purchase. The checkout process may be evaluated through keyboard interaction without a mouse, screen reader interaction combined with keyboard input, and visual interaction with enlarged content. Additional scenarios may examine whether the process remains accessible when contrast settings are modified or reduced motion preferences are enabled. Although these scenarios address the same purchasing functionality, they expose different accessibility properties and potential barriers.

Once accessibility requirements, evaluation scope, and relevant interaction scenarios have been established, **accessibility test coverage** describes the extent to which the identified evaluation targets and conditions have been addressed. Coverage can be considered from several complementary perspectives, depending on the objectives of the evaluation.

| Coverage perspective          | Evaluation focus                                                                           |
| ----------------------------- | ------------------------------------------------------------------------------------------ |
| Requirements coverage         | Applicable accessibility requirements and success criteria addressed by testing.           |
| Component coverage            | Interface components, content elements, and interaction mechanisms evaluated.              |
| Page coverage                 | Individual pages, page templates, and distinct page states evaluated.                      |
| User process coverage         | Complete user processes and their relevant interaction sequences evaluated.                |
| Interaction scenario coverage | Selected input modalities, output modalities, and accessibility settings evaluated.        |
| Configuration coverage        | Selected combinations of browsers, operating systems, devices, and assistive technologies. |

These coverage perspectives complement one another because evaluating all identified components does not necessarily establish coverage of complete user processes, just as evaluating a process through one interaction modality does not establish coverage of other relevant modalities. Assistive technology coverage may therefore be considered through both interaction scenarios and configurations, depending on whether the evaluation focuses on the way users interact with the product or the specific technologies through which that interaction occurs.

The selection of evaluation targets and configurations may be guided by the principles established in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md). Greater evaluation effort may be directed toward essential user processes, frequently used components, complex interaction mechanisms, and areas where accessibility failures could prevent users from completing important tasks. Representative selection can also help address repeated components, similar page templates, and comparable interaction conditions without evaluating every possible combination. Such selection determines the extent of testing rather than reducing the requirements the product must satisfy, so the **scope of accessibility testing** must be distinguished from the **scope of WCAG conformance**. Evaluating representative pages, selected components, or supported configurations may provide evidence concerning particular accessibility requirements, but it does not automatically establish conformance for an entire website or complete user process. Similarly, achieving the planned test coverage does not demonstrate that all accessibility requirements have been satisfied, since coverage describes what has been evaluated rather than whether the evaluated requirements have been met.

Once evaluation targets and conditions have been established, appropriate testing approaches must be selected to obtain evidence about the applicable requirements.

## Accessibility Testing Approaches

**Accessibility testing approaches** describe how evidence concerning accessibility requirements and potential barriers is obtained. Their selection depends on the evaluation objectives, product characteristics, and interaction scenarios. Static testing examines work products without executing software, while dynamic testing evaluates software behavior during execution. Both may contribute to accessibility evaluation through the following complementary approaches.

| Testing approach                | Evaluation focus and strengths                                                                                                  | Limitations                                                                                                   |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Source code inspection          | Examines implementation properties such as document structure and accessibility semantics without executing the software.       | Does not independently establish accessibility during actual interaction.                                     |
| Manual accessibility testing    | Supports contextual interpretation of requirements and examination of dynamic interaction behavior.                             | Requires tester knowledge, time, and consistent evaluation procedures.                                        |
| Automated accessibility testing | Applies predefined rules to detectable accessibility properties, supporting efficient and repeatable checks.                    | Depends on supported rules, technologies, and software states and cannot evaluate every requirement reliably. |
| Assistive technology testing    | Examines information presentation, control operation, state changes, and orientation through particular assistive technologies. | Findings depend on the selected technologies, configurations, and interaction scenarios.                      |
| Expert evaluation               | Uses specialized knowledge to interpret complex requirements and identify underlying accessibility barriers.                    | Does not independently represent the experiences of people with different access needs.                       |
| Accessibility user testing      | Involves people with disabilities performing representative tasks to identify barriers and their practical impact.              | Findings depend on the participants, tasks, environments, and access needs represented.                       |

These approaches are not mutually exclusive. Source code inspection may be performed manually or supported by automated analysis, while assistive technology testing may form part of manual testing, expert evaluation, or accessibility user testing. Combining approaches allows technical findings to be interpreted in the context of actual interaction behavior. In particular, automated checks may detect implementation problems without establishing whether the resulting information is meaningful to users.

!!! example "Complementary Manual and Automated Accessibility Testing"

    An online shopping application displays product images with alternative text. An automated accessibility testing tool may identify images that do not provide the required alternative text attributes. However, an image containing alternative text such as "image123" may not be reported as a violation by a rule that only checks for the presence of the attribute. Manual evaluation is necessary to determine whether the alternative text communicates meaningful information about the product in the context in which the image appears.

Expert evaluation and accessibility user testing provide complementary evidence because specialized interpretation of requirements may identify technical barriers, while direct user participation may reveal difficulties that are not apparent through technical inspection alone.

!!! example "Expert Evaluation and Accessibility User Testing"

    An online shopping application provides a product filtering mechanism that updates the displayed results whenever a customer changes a filter. An accessibility expert examines whether the filter controls communicate their purpose and state, whether they can be operated through appropriate input mechanisms, and whether changes to the product results are communicated to assistive technologies. During accessibility user testing, participants using screen readers may additionally experience difficulties maintaining orientation when repeatedly modifying filters and reviewing the updated results. These observations provide evidence about the accessibility of the complete interaction that complements the technical findings.

Automated testing alone cannot establish WCAG conformance, and successful interaction through a particular assistive technology or by selected participants does not establish accessibility across all applicable requirements and interaction conditions. An appropriate combination of approaches should therefore reflect the established scope, coverage objectives, and accessibility risks, as well as the work products available at different stages of software development.

## Accessibility Testing in the Software Development Lifecycle

Accessibility testing is an integral part of the software development lifecycle because barriers may originate from incomplete requirements, inappropriate design decisions, incorrect implementation, or changes to existing functionality. Its objectives and approaches evolve according to available work products and accessibility risks, progressing from the evaluation of requirements and design decisions to the examination of implemented software and actual interaction behavior.

| Development activity          | Accessibility evaluation focus                                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Requirements analysis         | Identification and review of accessibility requirements, applicable standards, conformance targets, and user needs.    |
| Software and interface design | Evaluation of interaction mechanisms, navigation structures, visual presentation, and proposed interface behavior.     |
| Implementation                | Examination of accessibility semantics, component implementation, and support for accessible interaction.              |
| Software verification         | Evaluation of implemented accessibility properties, interaction behavior, and complete user processes.                 |
| Product acceptance            | Assessment of whether the product satisfies established accessibility acceptance criteria and relevant user needs.     |
| Release and deployment        | Verification that the release configuration and deployed content preserve the evaluated accessibility properties.      |
| Maintenance and evolution     | Evaluation of accessibility following changes to functionality, content, dependencies, and supported environments.     |

The organization of these activities depends on the software development lifecycle model. In iterative and incremental development, accessibility requirements, design decisions, implementation properties, and interaction behavior may be evaluated within each iteration rather than through a fixed sequence of activities. Continuous integration workflows may support this process by incorporating automated accessibility checks that provide repeatable feedback when implementation changes occur.

The applicability of accessibility testing at different test levels depends on the characteristics of the test object and the requirements being evaluated. Component testing may address accessibility properties of individual interface components, while component integration testing and system integration testing may address barriers arising from interactions between components or systems. Accessibility testing is particularly relevant during system testing, where complete interfaces and user processes can be evaluated under supported interaction conditions, and acceptance testing, where the product is assessed against established accessibility acceptance criteria.

Accessibility evaluation is a shared responsibility involving different roles throughout development. Requirements specialists establish accessibility expectations, designers consider accessible presentation and interaction, developers implement the necessary accessibility properties, and testers evaluate whether the resulting software satisfies the applicable requirements. Accessibility specialists and people with disabilities may contribute specialized knowledge and direct interaction evidence to these activities.

!!! example "Accessibility Evaluation Throughout Checkout Development"

    During the development of an online shopping application, a review of the proposed checkout design may identify that validation errors are communicated exclusively through color. Addressing this barrier before implementation allows developers to incorporate additional error identification mechanisms into the form controls. During system testing, the evaluation examines whether customers can identify and correct invalid information throughout the complete checkout process. If a new payment method subsequently changes the checkout interaction sequence, accessibility regression testing examines whether previously accessible interactions remain available.

As software evolves, accessibility regression testing examines whether changes to functionality, content, dependencies, or supported technologies introduce barriers into previously evaluated interactions. The selection of regression tests and appropriate evaluation approaches should reflect the nature of the changes, their potential impact on accessibility, and the importance of the affected functionality.

Building on these theoretical foundations, [Accessibility Testing Level 2](../2_level/2_accessibility_testing.md) examines practical techniques and tools for evaluating text alternatives, visual presentation, content adaptation, semantic structure, keyboard interaction, focus management, forms, dynamic content, motion, and interaction through assistive technologies.
