# Level 1

## Table of Contents: Usability Testing

- [Usability and Related Quality Characteristics](#usability-and-related-quality-characteristics)
- [Usability Characteristics and Outcomes](#usability-characteristics-and-outcomes)
- [Users, Tasks, and Context of Use](#users-tasks-and-context-of-use)
- [Usability Standards and Interaction Principles](#usability-standards-and-interaction-principles)
- [Nielsen's Usability Heuristics](#nielsens-usability-heuristics)
- [Usability Requirements, Scope, and Coverage](#usability-requirements-scope-and-coverage)
- [Usability Evaluation Approaches](#usability-evaluation-approaches)
- [Usability Testing in the Software Development Lifecycle](#usability-testing-in-the-software-development-lifecycle)

**Usability Testing Level 1** introduces the theoretical foundations of usability evaluation. We examine usability characteristics and outcomes, the influence of users, tasks, and context of use, and the standards and interaction principles that guide usability evaluation. We also explore how usability requirements, evaluation scope, and coverage are established, how different evaluation approaches provide evidence of usability, and how usability testing is incorporated throughout the software development lifecycle. To establish a foundation for these topics, we begin by examining the relationship between usability and software quality characteristics.

## Usability and Related Quality Characteristics

As established in [Software Quality Models and Characteristics Level 1](../../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** defines *interaction capability* as a product quality characteristic encompassing properties that support interaction between users and software. These properties were primarily addressed through the usability characteristic in ISO/IEC 25010:2011. The current distinction between product properties and usability outcomes enables evaluators to examine the following subcharacteristics for design and implementation deficiencies that may affect interaction.

| Quality subcharacteristic       | Relationship with usability                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Appropriateness recognizability | Users can recognize whether the product and its available functionality meet their needs.                       |
| Learnability                    | Users can acquire the knowledge and skills necessary to operate the product.                                    |
| Operability                     | Users can operate and control the product without unnecessary interaction difficulties.                         |
| User error protection           | The product prevents foreseeable user errors and reduces their consequences.                                    |
| User engagement                 | Presentation and interaction properties encourage users to engage with the product.                             |
| Inclusivity                     | The product accommodates users with different backgrounds, capabilities, and needs.                             |
| User assistance                 | Users can obtain appropriate guidance and assistance when encountering difficulties.                            |
| Self-descriptiveness            | The product provides information that helps users understand its purpose, current state, and available actions. |

Although these properties contribute to usability, their satisfactory implementation does not independently establish that intended users can achieve their objectives effectively, efficiently, and with satisfaction. Usability concerns the outcomes of interaction, which depend on both product properties and the circumstances under which the product is used. **ISO/IEC 25019:2023** provides the quality in use model for evaluating the outcomes of using products and systems within specified contexts.

Accessibility is closely related to usability because both concern interaction between users and software. As discussed in [Accessibility and Related Quality Characteristics](../../accessibility_testing/1_level/1_accessibility_testing.md#accessibility-and-related-quality-characteristics), accessibility evaluation focuses on barriers restricting access to information and functionality, whereas usability evaluation considers interaction outcomes. Beyond accessibility and interaction capability, deficiencies in other quality characteristics may also affect these outcomes even when an interface is understandable and appropriately designed.

| Quality characteristic | Relationship with usability                                                                                         |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Functional suitability | Users depend on appropriate, complete, and correct functionality to achieve their intended objectives.              |
| Performance efficiency | Response times and processing delays may influence task completion time, interaction effort, and satisfaction.      |
| Compatibility          | Interaction difficulties may arise when software operates inconsistently across supported environments or systems.  |
| Reliability            | Interruptions, failures, and inadequate recovery mechanisms may prevent users from completing intended activities.  |
| Security               | Authentication, authorization, and other security mechanisms may influence the complexity of user interaction.      |
| Flexibility            | Adaptation to different devices, environments, and usage conditions may influence interaction effectiveness.        |
| Safety                 | Protective mechanisms, warnings, and operational restrictions may influence how users perform safety-related tasks. |

Evaluating these quality characteristics does not automatically constitute usability testing, since the distinction depends on the evaluation objectives and the evidence being collected. Measuring application response time against a technical performance requirement addresses performance efficiency, whereas examining how response delays affect task completion and user satisfaction addresses usability.

!!! example "Distinguishing Performance Efficiency and Usability Evaluation"

    An online shopping application processes a product search within its specified response time but does not provide visible feedback while the search is being performed. Performance testing may establish that the search satisfies its response time requirement, while usability evaluation may reveal that customers are uncertain whether their search has been initiated and consequently submit the same request repeatedly. Although the underlying functionality and its performance satisfy their respective requirements, the absence of appropriate interaction feedback introduces a usability problem.

## Usability Characteristics and Outcomes

As defined in **ISO 9241-11:2018**, usability concerns the extent to which specified users can achieve specified goals with effectiveness, efficiency, and satisfaction within a specified context of use. These three complementary outcomes provide a foundation for establishing usability requirements and interpreting evaluation results.

| Usability outcome | Description                                                                                                |
| ----------------- | ---------------------------------------------------------------------------------------------------------- |
| Effectiveness     | The accuracy and completeness with which users achieve their specified goals.                              |
| Efficiency        | The resources used in relation to the results achieved.                                                    |
| Satisfaction      | The extent to which users' physical, cognitive, and emotional responses meet their needs and expectations. |

These outcomes should be considered together because satisfactory performance in one respect does not necessarily establish satisfactory usability in others. Users may complete a task correctly while spending unnecessary time and effort, or they may complete it efficiently while experiencing uncertainty about the resulting system state. Similarly, a visually appealing interface may generate positive initial impressions without enabling users to achieve their intended objectives effectively.

!!! example "Distinguishing Usability Outcomes"

    An online shopping application allows customers to find a suitable product and complete a purchase. During usability evaluation, representative customers are asked to purchase a product that satisfies specified selection criteria.

    | Usability outcome | Observed behavior or response                                                                    |
    | ----------------- | ------------------------------------------------------------------------------------------------ |
    | Effectiveness     | Customers select the correct product and complete the purchase successfully.                     |
    | Efficiency        | Customers spend unnecessary time navigating between product categories and filtering options.    |
    | Satisfaction      | Customers report frustration with the navigation and difficulty understanding available filters. |

    Although customers achieve their intended purchasing objective, the observed interaction difficulties indicate that satisfactory effectiveness does not necessarily establish satisfactory efficiency or satisfaction.

To understand what contributes to these outcomes, usability evaluation also considers more specific characteristics of the product and user interaction. Some correspond directly to the interaction capability subcharacteristics introduced in [Usability and Related Quality Characteristics](#usability-and-related-quality-characteristics), while others originate from established usability models, interaction design principles, and practical evaluation approaches. They provide complementary evaluation perspectives rather than constituting a single standardized classification.

| Usability characteristic | Evaluation focus                                                                                         |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| Learnability             | How easily users acquire the knowledge and skills necessary to perform intended tasks.                   |
| Memorability             | How easily users resume effective interaction after a period of inactivity.                              |
| Discoverability          | How easily users locate available functionality, information, and interaction options.                   |
| Recognizability          | How easily users recognize the product's purpose and suitability for their needs.                        |
| Operability              | How easily users operate and control available functionality.                                            |
| Error prevention         | How effectively the product reduces opportunities for foreseeable user errors.                           |
| Error recovery           | How easily users recognize, understand, and recover from errors.                                         |
| Self-descriptiveness     | How clearly the product communicates its current state, available actions, and interaction consequences. |
| Consistency              | How consistently terminology, presentation, interaction mechanisms, and behavior are applied.            |
| User assistance          | How easily users obtain and apply relevant guidance when assistance is needed.                           |
| User engagement          | How well the product's presentation and interaction properties support appropriate user engagement.      |

The relationship between these characteristics and usability outcomes is not necessarily one-to-one. Poor discoverability may reduce effectiveness when users cannot locate required functionality, reduce efficiency when they spend unnecessary time searching for it, and reduce satisfaction when the resulting interaction causes frustration. Conversely, improving a single usability characteristic may contribute to several outcomes simultaneously.

!!! example "Evaluating Contributing Usability Characteristics"

    An online shopping application requires customers to create an account before completing their first purchase. The registration process provides an opportunity to examine several usability characteristics within the same user activity.

    | Usability characteristic | Evaluation consideration                                                              |
    | ------------------------ | ------------------------------------------------------------------------------------- |
    | Learnability             | Whether unfamiliar customers can understand how to complete registration.             |
    | Discoverability          | Whether customers can locate the registration action and relevant options.            |
    | Error prevention         | Whether input requirements are communicated before customers make predictable errors. |
    | Error recovery           | Whether customers can correct invalid information without losing valid input.         |
    | Self-descriptiveness     | Whether customers understand the current registration state and available actions.    |
    | Consistency              | Whether terminology and interaction behavior remain consistent throughout the flow.   |
    | User assistance          | Whether customers can obtain relevant guidance when they encounter difficulties.      |

    These characteristics guide the identification of potential interaction difficulties, while effectiveness, efficiency, and satisfaction provide a basis for evaluating their consequences during actual use.

Usability characteristics and outcomes should also be distinguished from usability focus areas. A characteristic identifies the property or aspect being evaluated, whereas a focus area identifies the part of the interface or user experience to which the evaluation is applied.

| Usability focus area                    | Evaluation focus                                                                     |
| --------------------------------------- | ------------------------------------------------------------------------------------ |
| Navigation and information architecture | Organization of information and movement between relevant content and functionality. |
| Layout and visual hierarchy             | Arrangement, prominence, and relationships between interface elements.               |
| Content and readability                 | Clarity, relevance, organization, and comprehensibility of presented information.    |
| Forms and data entry                    | Understanding input requirements and completing data entry activities.               |
| Search and filtering                    | Finding relevant information and refining available results.                         |
| Controls and interactions               | Identifying, understanding, and operating available interaction mechanisms.          |
| Feedback and system status              | Understanding system responses, ongoing activities, and resulting states.            |
| Error messages and recovery             | Recognizing interaction problems and determining appropriate corrective actions.     |
| Instructions and help                   | Obtaining relevant guidance and assistance during interaction.                       |
| Business workflows                      | Completing related activities across the stages of an intended process.              |
| Onboarding and guidance                 | Becoming familiar with the product and its available functionality.                  |

A single focus area may be evaluated against several characteristics, and the same characteristic may be examined across multiple focus areas. Consistency, for instance, can be assessed across navigation, form controls, error messages, and complete workflows. To understand the consequences of identified difficulties, evaluators may combine qualitative observations with quantitative measurements of task completion, accuracy, time, effort, and participant feedback. These measurements must be interpreted together because a shorter completion time may not represent an improvement if users make more errors or achieve incomplete results.

The relevance of particular usability characteristics, focus areas, and outcomes depends on who interacts with the product, what they intend to achieve, and the circumstances under which interaction occurs. Establishing these conditions requires understanding users, tasks, and context of use.

## Users, Tasks, and Context of Use

Usability depends on the people using a product, their intended goals, and the circumstances of interaction. An interface suitable for experienced users may introduce difficulties for unfamiliar users or under different operating conditions. The **context of use**, as defined in ISO 9241-11:2018, encompasses users, goals, tasks, resources, and environment. Establishing these elements supports the selection of representative evaluation scenarios and the interpretation of usability outcomes.

| Context element | Description                                                                     | Example in an online shopping application                       |
| --------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| Users           | People who interact with the product and their relevant characteristics.        | First-time customers, returning customers, and administrators.  |
| Goals           | Intended outcomes that users seek to achieve.                                   | Purchasing a product that satisfies particular requirements.    |
| Tasks           | Activities performed to achieve intended goals.                                 | Searching, comparing products, and completing checkout.         |
| Resources       | Equipment, information, time, and other resources available during interaction. | Mobile devices, payment information, and available time.        |
| Environment     | Physical, technical, social, and organizational conditions of product use.      | Shopping at home, while travelling, or in a public environment. |

Understanding the intended users requires identifying characteristics that may influence their interaction with the product. A **user profile** describes relevant characteristics of a particular user group, such as experience, knowledge, responsibilities, language, interaction preferences, and capabilities. These characteristics should reflect the intended users rather than assumptions based solely on the tester's own experience.

| User profile characteristic | Usability evaluation consideration                                                 |
| --------------------------- | ---------------------------------------------------------------------------------- |
| First-time users            | Ability to understand the product and discover functionality without prior use.    |
| Occasional users            | Ability to resume interaction without repeatedly learning the same procedures.     |
| Regular users               | Efficiency and consistency when performing recurring activities.                   |
| Experienced users           | Availability of efficient interaction mechanisms for familiar activities.          |
| Expert users                | Support for advanced functionality and specialized interaction requirements.       |
| Business roles              | Suitability of functionality and workflows for particular responsibilities.        |
| Domain knowledge            | Appropriateness of terminology, concepts, and required subject knowledge.          |
| Language and culture        | Comprehensibility of terminology, conventions, symbols, and presented information. |
| Accessibility needs         | Interaction requirements arising from differences in user capabilities and needs.  |

These characteristics are not mutually exclusive. A user may be experienced in a particular business domain while interacting with the evaluated application for the first time. Similarly, frequent use does not necessarily establish expertise in every available function. User profiles should therefore distinguish experience with the product from knowledge of the underlying domain and familiarity with particular tasks. Accessibility needs and their associated interaction barriers are examined separately in [Accessibility Needs and Barriers](../../accessibility_testing/1_level/1_accessibility_testing.md#accessibility-needs-and-barriers).

!!! example "Distinguishing User Profiles"

    An online shopping application provides product search and filtering functionality. A first-time customer may depend on recognizable product categories, understandable filter labels, and clear guidance, while a returning customer may expect efficient access to frequently purchased products and previously used search options. A product administrator may use similar search functionality to locate products requiring inventory or pricing updates. Although these users interact with related functionality, their objectives, knowledge, and interaction expectations differ, influencing the usability properties that require evaluation.

Users may achieve the same goal through different tasks or interaction sequences, depending on their preferences, experience, and available functionality. Distinguishing the intended outcome from the activities performed to achieve it helps establish representative evaluation tasks.

| User goal                     | Associated tasks                                                  |
| ----------------------------- | ----------------------------------------------------------------- |
| Find a suitable product.      | Browse categories, search, apply filters, and compare products.   |
| Complete a purchase.          | Review the shopping cart, provide delivery details, and pay.      |
| Determine an order's status.  | Access order history, locate the order, and review tracking data. |
| Return an unsuitable product. | Locate the purchase, select the product, and submit a request.    |
| Update product availability.  | Locate a product, modify inventory information, and save changes. |

The distinction between goals and tasks is particularly important when evaluating usability because users should not necessarily be required to follow a predetermined interaction sequence. If several legitimate interaction paths are available, users may select different approaches while still achieving the intended outcome. Prescribing every interaction step may conceal discoverability and navigation difficulties that would otherwise become apparent during evaluation.

!!! example "Distinguishing Goals from Prescribed Interaction Steps"

    A usability evaluation examines whether customers can find a pair of wireless headphones within a specified budget. Instructing customers to open a particular category, select a price filter, and choose a predefined sorting option would evaluate their ability to follow instructions rather than their ability to discover and use the available functionality independently. Establishing the intended purchasing goal without prescribing the interaction sequence allows the evaluation to reveal how customers select navigation paths, interpret filtering options, and identify suitable products.

The resources and environment associated with product use may also influence usability outcomes. Environmental conditions encompass more than the technical configuration of the application because physical surroundings, social circumstances, organizational practices, and available resources can affect how users perform their intended activities.

| Environmental dimension    | Usability evaluation consideration                                                 |
| -------------------------- | ---------------------------------------------------------------------------------- |
| Physical environment       | Lighting, noise, movement, available space, and other surrounding conditions.      |
| Technical environment      | Devices, displays, input mechanisms, connectivity, and supporting technologies.    |
| Social environment         | Interaction with other people, privacy expectations, and collaborative activities. |
| Organizational environment | Business procedures, responsibilities, policies, and operational constraints.      |

Different combinations of users, tasks, resources, and environmental conditions establish distinct contexts of use. Depending on the intended product usage, these contexts may introduce different interaction requirements and influence which usability outcomes are particularly important.

| Usage context              | Usability evaluation consideration                                                       |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Personal usage             | Interaction according to individual preferences and personal objectives.                 |
| Professional usage         | Support for business responsibilities and established working procedures.                |
| Mobile and on-the-go usage | Interaction under changing environmental conditions and limited attention.               |
| Time-constrained usage     | Ability to achieve intended objectives within available time constraints.                |
| High-pressure usage        | Clarity and reliability of interaction when mistakes may have significant consequences.  |
| Collaborative usage        | Coordination of activities and understanding of shared information or states.            |
| Interrupted usage          | Ability to resume activities without losing information or interaction context.          |
| Resource-constrained usage | Ability to complete activities with limited equipment, connectivity, or other resources. |

These contexts are not independent testing categories because several conditions may apply simultaneously. For example, a professional user may perform a time-constrained activity on a mobile device while experiencing frequent interruptions. Evaluation conditions should represent relevant combinations rather than examining each contextual characteristic in isolation.

!!! example "Evaluating a Purchasing Process Across Different Contexts of Use"

    An online shopping application supports purchasing through desktop and mobile browsers. The same purchasing goal may be evaluated under several representative contexts of use.

    | User profile        | Context of use                              | Evaluation consideration                                        |
    | ------------------- | ------------------------------------------- | --------------------------------------------------------------- |
    | First-time customer | Desktop interaction in a home environment.  | Discoverability of functionality and clarity of instructions.   |
    | Returning customer  | Mobile interaction with limited time.       | Efficiency of product selection and checkout.                   |
    | Occasional customer | Mobile interaction involving interruptions. | Preservation of entered information and resumption of checkout. |

    Although the purchasing functionality remains the same, the evaluation emphasizes different usability characteristics according to the intended users and interaction conditions.

Stakeholder requirements, user research, interviews, observations, usage data, and documented business processes can inform user profiles, personas, task descriptions, and usage scenarios. Distinguishing assumptions from evidence about intended users is important both when defining requirements and when interpreting evaluation results. Successful task completion by experienced users, for instance, does not establish equivalent outcomes for first-time users or for interaction under different environmental conditions. Having established the context of use, evaluators can draw on usability standards and interaction principles to determine appropriate expectations.

## Usability Standards and Interaction Principles

Usability standards and interaction principles provide evaluation criteria that extend beyond individual preferences and subjective judgments about interface design. While usability outcomes describe the results of interaction, interaction principles describe properties and behavior intended to support users in achieving their goals. Several international standards address complementary aspects of usability, interaction design, and human-centred development, with applicability depending on the product, requirements, and evaluation objectives.

| Standard           | Scope                                          | Relevance to usability evaluation                                                    |
| ------------------ | ---------------------------------------------- | ------------------------------------------------------------------------------------ |
| ISO 9241-11:2018   | Usability definitions and concepts             | Establishes usability outcomes and the concept of context of use.                    |
| ISO 9241-110:2020  | Interaction principles                         | Establishes principles and recommendations for designing and evaluating interaction. |
| ISO 9241-210:2019  | Human-centred design for interactive systems   | Establishes principles and activities for incorporating user needs into development. |
| ISO 9241-112:2017  | Principles for the presentation of information | Provides principles concerning the presentation of information to users.             |
| ISO/IEC 25010:2023 | Product quality model                          | Establishes interaction capability and its associated product quality properties.    |
| ISO/IEC 25019:2023 | Quality in use model                           | Establishes a model for evaluating quality resulting from product and system use.    |

Among these references, **ISO 9241-110:2020** establishes seven interaction principles applicable to interactive systems independently of particular interface technologies. These principles guide the examination of interface properties and behavior.

| Interaction principle             | Description                                                                                                |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| Suitability for the user's tasks  | Interaction supports the completion of intended tasks without introducing unnecessary activities.          |
| Self-descriptiveness              | The product provides information that helps users understand available actions and current system states.  |
| Conformity with user expectations | Interaction corresponds to user knowledge, established conventions, and reasonably anticipated behavior.   |
| Learnability                      | Interaction supports users in discovering functionality and acquiring the knowledge necessary for its use. |
| Controllability                   | Users can appropriately influence the direction, pace, and continuation of interaction.                    |
| Use error robustness              | Interaction supports the prevention, recognition, and recovery from user errors.                           |
| User engagement                   | Presentation and interaction properties encourage appropriate and sustained engagement with the product.   |

The interaction principles are complementary rather than independent. An interface that conforms to user expectations may also support learnability, while appropriate self-descriptiveness may improve controllability and reduce user errors. Evaluators should therefore consider the relationships between principles when examining interaction behavior rather than assuming that each identified usability problem corresponds exclusively to one principle.

!!! example "Applying Interaction Principles to a Checkout Process"

    An online shopping application provides a checkout process in which customers review selected products, enter delivery information, select a payment method, and confirm their purchase. The interaction principles can guide the evaluation of this process.

    | Interaction principle             | Evaluation consideration                                                          |
    | --------------------------------- | --------------------------------------------------------------------------------- |
    | Suitability for the user's tasks  | Customers are not required to provide information unrelated to the purchase.      |
    | Self-descriptiveness              | Customers can understand the current checkout stage and available actions.        |
    | Conformity with user expectations | The order total and payment information are presented using familiar conventions. |
    | Learnability                      | Unfamiliar customers can understand how to complete the purchasing process.       |
    | Controllability                   | Customers can review and modify their information before confirming the purchase. |
    | Use error robustness              | Customers can correct invalid information without losing previously entered data. |
    | User engagement                   | The interaction supports customers in remaining engaged with the purchasing task. |

    These considerations help identify potential usability problems without prescribing a particular visual design or implementation. Their applicability should be assessed in relation to the intended users, purchasing objectives, and established context of use.

**Human-centred design**, as established in ISO 9241-210, incorporates an explicit understanding of users, tasks, and environments, user involvement throughout development, and iterative refinement through evaluation. It addresses the complete user experience and draws on knowledge from different professional disciplines. Within this development approach, international standards can be supplemented by more specific references that guide design decisions and evaluation for particular technologies, interfaces, and interaction scenarios.

| Evaluation reference                | Purpose                                                                                       |
| ----------------------------------- | --------------------------------------------------------------------------------------------- |
| Usability heuristics                | Provide general principles for identifying potential usability problems.                      |
| Platform design guidelines          | Establish interaction and presentation conventions for particular platforms and technologies. |
| Organizational design systems       | Establish reusable components, interaction patterns, and presentation conventions.            |
| Domain-specific guidelines          | Address interaction expectations associated with particular industries and usage contexts.    |
| Product-specific requirements       | Establish usability expectations and acceptance criteria for the evaluated product.           |
| Established interaction conventions | Provide familiar interaction patterns based on commonly encountered product behavior.         |

Platform design guidelines such as Apple's Human Interface Guidelines and Google's Material Design provide recommendations for navigation, controls, feedback, and presentation. Organizational design systems establish more specific expectations for shared components and interaction patterns across products. Evaluating adherence to these references can identify inconsistencies, particularly when users perform related activities across different application areas or products.

!!! example "Distinguishing Design System Compliance from Usability"

    An online shopping application uses an organizational design system that defines the appearance and behavior of primary action buttons. The checkout confirmation button satisfies the defined component requirements but is positioned where customers may have difficulty discovering it. Evaluation against the design system may establish that the component has been implemented correctly, while usability evaluation may identify a problem concerning discoverability and task completion.

When applying usability standards and guidelines, evaluators should distinguish applicable requirements from general recommendations and established design practices. A deviation from an explicitly adopted requirement may constitute a requirement failure, whereas a deviation from a general interaction principle may indicate a potential usability problem requiring further investigation. Conversely, adherence to established principles does not guarantee satisfactory usability outcomes because their effectiveness depends on the intended users, tasks, and context of use.

Among the established references used in practical usability evaluation, Nielsen's usability heuristics provide a widely recognized set of general interaction principles. Their application supports the systematic identification of usability problems through inspection-based evaluation.

## Nielsen's Usability Heuristics

A **heuristic** is a general principle or practical rule of thumb that guides evaluation without prescribing a specific solution. Developed by Jakob Nielsen, **Nielsen's 10 usability heuristics** describe general expectations for interaction behavior across products and interface technologies. The following table explains each heuristic and illustrates a corresponding potential usability problem in an online shopping application.

| Usability heuristic                                     | Description                                                                                                             | Example of a potential usability problem                                                              |
| ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Visibility of system status                             | The system keeps users informed about its current state and ongoing activities through appropriate and timely feedback. | No visible feedback is provided while a payment is being processed.                                   |
| Match between the system and the real world             | The interface uses language, concepts, and conventions familiar to its intended users.                                  | Internal inventory terminology is used instead of language familiar to customers.                     |
| User control and freedom                                | Users can cancel actions, leave unwanted states, and reverse unintended actions where appropriate.                      | Customers cannot return to a previous checkout stage to modify delivery information.                  |
| Consistency and standards                               | Similar concepts, interface elements, and actions follow consistent behavior and established conventions.               | Similar actions use different labels and interaction behavior across checkout stages.                 |
| Error prevention                                        | The interface reduces opportunities for foreseeable user errors.                                                        | Customers can select an unavailable delivery option without receiving an appropriate warning.         |
| Recognition rather than recall                          | Relevant information, actions, and options remain visible or easily retrievable to reduce memory demands.               | Customers must remember product details from a previous page when reviewing their purchase.           |
| Flexibility and efficiency of use                       | Interaction supports the needs of both inexperienced and experienced users while enabling efficient task completion.    | Returning customers must repeatedly enter information that could appropriately be reused.             |
| Aesthetic and minimalist design                         | The interface prioritizes relevant information and avoids unnecessary content that competes for user attention.         | Promotional content competes with essential purchasing information and checkout controls.             |
| Help users recognize, diagnose, and recover from errors | Error information communicates problems understandably and provides appropriate guidance for recovery.                  | A payment error message does not explain the problem or provide guidance for recovery.                |
| Help and documentation                                  | Relevant assistance and supporting information are available, understandable, and easy to locate when needed.           | Information about available delivery options is difficult to locate when selecting a delivery method. |

Nielsen’s heuristics share concepts with ISO 9241-110, including self-descriptiveness, controllability, conformity with user expectations, and use error robustness. Whereas the standard establishes interaction principles and associated recommendations, Nielsen’s concise principles are commonly applied through **heuristic evaluation**, a systematic inspection of an interface. A single problem may relate to several heuristics, so classification is useful primarily for explaining the difficulty rather than assigning an exclusive category. Because the heuristics are not a formal conformance framework, the significance of a deviation depends on its consequences for intended users and tasks. As discussed in [Usability Evaluation Approaches](#usability-evaluation-approaches), inspection findings depend on evaluator judgment and complement evidence from representative users.

While heuristics provide general principles for identifying interaction problems, product-specific usability requirements establish more concrete expectations against which evaluation results can be assessed. These requirements, together with the intended evaluation scope and coverage, help determine which interaction properties and usability outcomes require examination.

## Usability Requirements, Scope, and Coverage

Usability requirements establish expected interaction properties and outcomes within a specified context of use. They may originate from stakeholder needs, user research, business objectives, applicable standards, design guidelines, and identified risks. As discussed in [Quality Requirements and Quality Attribute Scenarios](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-requirements-and-quality-attribute-scenarios), requirements should establish sufficiently specific and evaluable expectations. Describing a product as intuitive or easy to use expresses a desirable objective but does not establish criteria for determining requirement satisfaction. The distinction between interaction properties and outcomes also influences the evidence needed for evaluation.

| Requirement category           | Description                                                                        |
| ------------------------------ | ---------------------------------------------------------------------------------- |
| Interaction requirements       | Establish expected properties and behavior of interface elements and interactions. |
| Usability outcome requirements | Establish expected effectiveness, efficiency, and satisfaction during product use. |
| Context-specific requirements  | Establish usability expectations under specified interaction conditions.           |
| Design convention requirements | Establish applicable interface conventions and interaction design expectations.    |

Interaction requirements may often be evaluated through direct inspection or execution of software functionality, whereas usability outcome requirements generally require evidence obtained from representative users performing relevant tasks. Interaction and outcome requirements describe what is evaluated, while context-specific and design convention requirements describe conditions or references that may apply to either category.

!!! example "Defining Usability Requirements"

    An online shopping application establishes usability requirements for product discovery and the purchasing process.

    | Requirement ID | Requirement category          | Usability requirement                                                                                                               |
    | -------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
    | USA-01         | Interaction requirement       | Customers shall be able to review and modify delivery information before confirming a purchase.                                     |
    | USA-02         | Interaction requirement       | The checkout process shall preserve valid information when customers correct invalid input.                                         |
    | USA-03         | Usability outcome requirement | At least 90% of representative first-time customers shall complete the specified purchasing task without assistance.                |
    | USA-04         | Usability outcome requirement | The median completion time for the specified checkout task among representative returning customers shall not exceed three minutes. |
    | USA-05         | Context-specific requirement  | Customers shall be able to resume an interrupted checkout session within the established session validity period.                   |
    | USA-06         | Design convention requirement | Primary and secondary checkout actions shall follow the interaction conventions established in the product's design system.         |

    The requirements establish different evaluation expectations. USA-01 and USA-02 can be examined through direct interaction with the implemented functionality, whereas USA-03 and USA-04 require evidence of task performance obtained under defined evaluation conditions. The specified numerical thresholds are illustrative and should be established according to stakeholder expectations, user research, and product objectives.

The **usability evaluation scope** establishes the boundaries of planned evaluation by selecting relevant products, functionality, interaction properties, user groups, tasks, contexts of use, and requirements. Selection draws on the dimensions introduced in previous sections and should reflect evaluation objectives, the importance of supported activities, and the consequences of interaction difficulties.

!!! example "Establishing Usability Evaluation Scope"

    A planned release of an online shopping application introduces changes to product filtering and the checkout process. The usability evaluation scope may be established as follows.

    | Scope dimension           | Selected scope                                                              |
    | ------------------------- | --------------------------------------------------------------------------- |
    | Usability target          | Web application accessed through supported desktop and mobile browsers.     |
    | Usability characteristics | Discoverability, learnability, consistency, error prevention, and recovery. |
    | Usability outcomes        | Effectiveness, efficiency, and satisfaction.                                |
    | Focus areas               | Search and filtering, forms, feedback, and purchasing workflows.            |
    | User profiles             | First-time and returning customers.                                         |
    | User goals                | Finding a suitable product and completing a purchase.                       |
    | Contexts of use           | Desktop interaction, mobile interaction, and interrupted checkout sessions. |
    | Evaluation references     | Product-specific requirements, design guidelines, and usability heuristics. |

    Administrative functionality and other customer activities may remain outside the scope of this particular evaluation when they are unaffected by the release and do not introduce relevant usability risks.

Once the evaluation scope has been established, **usability coverage** describes the extent to which its identified elements are addressed by planned or performed evaluation activities. Coverage can be organized according to several complementary dimensions.

| Coverage dimension          | Coverage consideration                                                                 |
| --------------------------- | -------------------------------------------------------------------------------------- |
| Component-based coverage    | Interface components, controls, and reusable interaction patterns.                     |
| Page-based coverage         | Individual pages, screens, views, and interface states.                                |
| Feature-based coverage      | Available functionality and its associated interaction mechanisms.                     |
| Task-based coverage         | Activities performed by users to achieve specified goals.                              |
| User journey coverage       | Related activities and interaction stages across complete user processes.              |
| User profile coverage       | Relevant user groups and characteristics influencing interaction.                      |
| Context-of-use coverage     | Representative combinations of users, tasks, resources, and environmental conditions.  |
| Usability aspect coverage   | Selected usability characteristics and outcomes.                                       |
| Requirements-based coverage | Applicable usability requirements and their associated evaluation criteria.            |
| Risk-based coverage         | Identified usability risks and the interaction scenarios through which they may arise. |

Coverage dimensions identify the elements being evaluated, while requirements and risks also provide bases for selecting and prioritizing those elements. An individual evaluation activity may address several dimensions simultaneously. Evaluating a checkout task may provide evidence concerning multiple pages, interface components, usability requirements, interaction characteristics, and user goals. However, evaluating each component or page independently does not necessarily establish coverage of the complete task or user journey.

!!! example "Distinguishing Component and User Journey Coverage"

    An online shopping application provides a delivery address form, payment method selection, and an order confirmation page. Each interface component may be evaluated independently for clarity, consistency, and appropriate feedback. However, evaluating the complete purchasing journey may reveal additional usability problems, such as customers being unable to determine whether delivery information can still be modified after selecting a payment method or being required to re-enter information when returning to an earlier checkout stage.

Representative coverage requires considering combinations of user profiles, tasks, devices, environmental conditions, and usability characteristics. Exhaustive evaluation is rarely practical, so coverage should be prioritized according to requirement importance, expected usage, identified risks, and available resources. Particular attention should be given to difficulties that prevent essential activities, introduce significant errors, or result in undesirable business consequences.

| Usability risk                                        | Evaluation priority consideration                                       |
| ----------------------------------------------------- | ----------------------------------------------------------------------- |
| Users cannot discover essential functionality.        | Potential inability to achieve an important user goal.                  |
| Users misunderstand important information.            | Potential for incorrect decisions or unintended actions.                |
| Users cannot recover from interaction errors.         | Potential loss of information or inability to complete a task.          |
| Frequently performed tasks require excessive effort.  | Accumulated interaction inefficiency and reduced productivity.          |
| Interaction behavior differs across related features. | Increased cognitive effort and likelihood of user errors.               |
| Users abandon important processes due to difficulty.  | Potential loss of business opportunities and reduced user satisfaction. |

Risk priority depends on the context of use because a difficulty in an optional feature may have less serious consequences than a similar difficulty in an essential purchasing, payment, or administrative process. Coverage records should therefore identify the risks and conditions actually addressed rather than imply equivalent evidence for every user group or context. Completing all planned checks establishes the extent of evaluation, not necessarily satisfaction of the corresponding usability requirements.

The established requirements, evaluation scope, coverage objectives, and associated risks can be maintained through the relevant testing work products. These support traceability between usability expectations, planned evaluation activities, and the evidence obtained during evaluation.

| Testing work product                      | Application to usability evaluation                                                    |
| ----------------------------------------- | -------------------------------------------------------------------------------------- |
| Test Strategy                             | Establishes general usability evaluation principles, approaches, and responsibilities. |
| Test Plan                                 | Defines evaluation objectives, scope, resources, activities, and completion criteria.  |
| Risk Register                             | Maintains identified usability risks and their assessments.                            |
| Test Analysis, Design, and Implementation | Maintains usability test conditions, scenarios, checklists, and evaluation procedures. |
| Requirements Traceability Matrix          | Associates usability requirements with corresponding evaluation activities.            |
| Test Coverage Matrix                      | Associates selected coverage elements with planned and performed evaluations.          |

The established evaluation scope and coverage determine what should be examined, while the applicable requirements and evaluation objectives determine what evidence is needed. Obtaining this evidence requires selecting usability evaluation approaches appropriate to the intended users, interaction conditions, and properties or outcomes being evaluated.

## Usability Evaluation Approaches

Usability evaluation approaches differ in how evidence is obtained, and their selection depends on requirements, objectives, context of use, product maturity, and available resources. Combining approaches can address limitations of individual methods. **Inspection-based evaluation** identifies potential problems through examination of requirements, designs, prototypes, and implemented functionality by testers, designers, or other evaluators familiar with interaction principles and the intended context of use.

| Evaluation method       | Description                                                                                                |
| ----------------------- | ---------------------------------------------------------------------------------------------------------- |
| Heuristic evaluation    | Systematic examination of an interface against established usability heuristics or interaction principles. |
| Cognitive walkthrough   | Examination of task sequences from the perspective of users who must discover and understand interactions. |
| Checklist-based testing | Evaluation of interaction properties against predefined usability conditions and expectations.             |
| Consistency inspection  | Examination of consistency across interface elements, terminology, interaction patterns, and workflows.    |
| Standards inspection    | Examination of product properties against applicable standards, guidelines, and design requirements.       |

These methods differ in their evaluation focus. Heuristic evaluation examines interaction against general usability principles, whereas a cognitive walkthrough concentrates on whether users are likely to identify appropriate actions and understand their consequences while performing particular tasks. Checklist-based testing supports systematic examination of predefined conditions and can complement other inspection methods rather than necessarily constituting an independent evaluation method.

!!! example "Comparing Heuristic Evaluation and Cognitive Walkthrough"

    An online shopping application introduces a new product comparison feature. During heuristic evaluation, the evaluator examines whether the feature provides appropriate feedback, follows consistent interaction conventions, and presents relevant information without unnecessary complexity. In contrast, during a cognitive walkthrough, the evaluator examines whether a first-time customer would recognize that products can be compared, discover how to select products for comparison, locate the comparison view, and understand the presented differences.

Inspection-based evaluation can be performed before representative users or a fully implemented product are available, making it particularly useful during early development. However, its findings concerning expected user behavior remain dependent on evaluator judgment. An identified interface inconsistency may be directly observable, while its anticipated effect on task performance or satisfaction may require confirmation through user-based evaluation.

**User-based usability testing** involves representative users performing activities associated with specified goals while evaluators collect evidence of behavior, task performance, and experience. Its execution can be organized according to several complementary arrangements.

| Execution arrangement          | Description                                                                                                |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------- |
| Moderated usability testing    | A facilitator introduces tasks, observes interaction, and intervenes according to the evaluation protocol. |
| Unmoderated usability testing  | Participants complete assigned activities independently without a facilitator present.                     |
| In-person usability testing    | Participants and evaluators are physically present in the same location during the evaluation.             |
| Remote usability testing       | Participants interact with the product from a different location using remote evaluation facilities.       |
| Controlled usability testing   | Interaction takes place under predefined conditions that support consistent evidence collection.           |
| Naturalistic usability testing | Interaction takes place within an environment representative of actual product use.                        |

Moderation, location, and environmental control describe complementary dimensions of execution rather than mutually exclusive methods. A moderated evaluation may therefore be performed remotely under controlled conditions or in person within a natural usage environment. Within the selected arrangement, evaluators choose evidence collection techniques according to the information required to address their objectives.

| Evidence collection technique  | Description                                                                                         |
| ------------------------------ | --------------------------------------------------------------------------------------------------- |
| Direct observation             | Examination of participant actions, interaction sequences, difficulties, and task outcomes.         |
| Think-aloud technique          | Collection of verbalized participant thoughts and interpretations during or after interaction.      |
| Task performance measurement   | Collection of quantitative information concerning task completion, accuracy, duration, and errors.  |
| Questionnaire-based evaluation | Collection of structured participant responses concerning perceived usability and satisfaction.     |
| Interviews                     | Collection of detailed participant feedback concerning experiences, expectations, and difficulties. |
| Eye-tracking evaluation        | Collection of information concerning visual attention and viewing patterns during interaction.      |

These techniques provide different perspectives on user interaction. Observation and task performance measurements provide evidence of participant behavior, while questionnaires and interviews provide evidence of perceived usability and subjective experience. Think-aloud techniques may help explain participant decisions and difficulties, although verbalization can influence natural interaction behavior and task completion time. Eye-tracking evaluation can provide information about visual attention but does not independently establish whether users understand the information they observe.

!!! example "Combining User-Based Evaluation Techniques"

    Representative customers are asked to locate a suitable product and complete a purchase through an online shopping application. The evaluator observes their navigation behavior, records task completion outcomes and interaction errors, and collects feedback concerning the purchasing experience. Observation may reveal that customers repeatedly return to the product listing page, while task performance measurements indicate increased completion time. Participant feedback may explain that the available filtering options were difficult to understand.

User-based usability testing provides direct evidence concerning the participating users and evaluated conditions. However, the extent to which its findings can be generalized depends on participant selection, task representativeness, evaluation design, and the amount of evidence collected. Findings from a small formative evaluation may be sufficient to identify important usability problems without providing a reliable statistical estimate of their frequency across the entire user population.

**Analytical evaluation** examines recorded product usage and interaction data to identify patterns that may indicate usability difficulties. Unlike controlled user-based usability testing, analytical evaluation can provide evidence concerning interaction across larger user populations and extended periods of product use.

| Analytical method            | Description                                                                                               |
| ---------------------------- | --------------------------------------------------------------------------------------------------------- |
| Behavioral analytics         | Examination of recorded user actions, interaction events, and recurring usage patterns.                   |
| Funnel analysis              | Examination of progression and abandonment across successive stages of a user process.                    |
| Navigation path analysis     | Examination of interaction sequences and navigation paths through available functionality.                |
| Interaction heatmap analysis | Examination of aggregated interaction activity across different areas of an interface.                    |
| Session recording analysis   | Examination of recorded interaction sequences to identify recurring difficulties and unexpected behavior. |

Analytical evaluation can help identify where users encounter difficulties, how frequently particular interaction patterns occur, and which areas require further investigation. However, recorded behavior does not necessarily reveal the underlying reasons for user actions. Session recordings and other interaction data must also be collected and handled in accordance with applicable privacy and data protection requirements.

!!! example "Interpreting Behavioral Analytics"

    Usage data from an online shopping application indicates that a considerable proportion of customers abandon checkout after reaching the delivery method selection stage. Funnel analysis identifies the stage at which abandonment frequently occurs, while session recordings may reveal repeated changes between available delivery options. These observations suggest that the delivery selection process requires further investigation. However, abandonment may also result from delivery costs, unavailable delivery options, or changing purchasing intentions. Additional evaluation is necessary before attributing the observed behavior to a usability problem.

Usability evaluation may also involve **comparative and experimental approaches** when the objective is to determine differences between alternative designs, implementations, or products. These approaches can incorporate inspection-based, user-based, and analytical methods depending on the comparison objectives and required evidence.

| Comparative approach          | Description                                                                                                        |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Comparative inspection        | Examination of alternative designs against the same usability principles and evaluation criteria.                  |
| Comparative usability testing | Evaluation of alternative designs through representative users performing comparable tasks.                        |
| A/B testing                   | Comparison of alternative implementations by assigning users to different variants and measuring defined outcomes. |
| Benchmark evaluation          | Comparison of usability measurements against an established baseline or reference.                                 |

Meaningful comparisons require sufficiently consistent evaluation criteria and conditions. Differences in participant characteristics, task complexity, available resources, or interaction environments may influence the observed outcomes independently of the evaluated design. Experimental approaches such as A/B testing require appropriate assignment procedures and sufficient evidence to support conclusions about differences between variants.

!!! example "Comparing Alternative Checkout Designs"

    An online shopping application introduces an alternative checkout design that combines delivery information and payment method selection within a single page. The existing and alternative designs are evaluated using comparable purchasing tasks and established usability measurements. The alternative design may reduce task completion time while increasing the frequency of input errors. Evaluating efficiency alone could therefore suggest an improvement without accounting for reduced effectiveness. The comparison should consider the relevant usability outcomes together before determining whether the alternative design provides an improved interaction experience.

For general software testing practice, inspection-based evaluation provides an accessible approach through which testers can systematically examine interaction properties and identify potential usability problems. User-based evaluation and behavioral analytics may require collaboration with product specialists, UX researchers, designers, and other stakeholders, particularly when representative participant recruitment, specialized research methods, or statistical analysis is required. Testers should distinguish findings supported by direct evidence from assumptions that require further investigation.

## Usability Testing in the Software Development Lifecycle

Usability evaluation can begin with the identification of user needs and continue through design, implementation, release, and maintenance. Early evaluation helps identify interaction problems before design decisions become costly to change, while evaluation of implemented functionality provides evidence of actual behavior and outcomes. Activities vary according to the maturity of available work products and the decisions they support.

| Development stage     | Usability evaluation activities                                                                                 |
| --------------------- | --------------------------------------------------------------------------------------------------------------- |
| Requirements analysis | Examine intended users, goals, tasks, contexts of use, usability requirements, and associated risks.            |
| System and UI design  | Evaluate information architecture, navigation structures, interaction patterns, and proposed user workflows.    |
| Prototyping           | Evaluate wireframes and interactive prototypes to identify interaction difficulties before implementation.      |
| Implementation        | Examine implemented interface components, interaction behavior, feedback mechanisms, and individual features.   |
| Integration           | Evaluate consistency and continuity of interaction across integrated functionality and related user activities. |
| Release preparation   | Evaluate complete user processes and assess available evidence against established usability requirements.      |
| Operation             | Examine actual usage patterns, user feedback, support requests, and reported interaction difficulties.          |
| Maintenance           | Evaluate usability improvements and identify unintended effects of changes on existing interaction behavior.    |

In iterative and incremental development, usability evaluation is repeated as requirements, designs, and functionality evolve, with findings informing priorities and evaluation objectives for later iterations. The available work products determine whether static or dynamic approaches are appropriate. Static evaluation examines requirements, wireframes, and design specifications without executing software, whereas dynamic evaluation involves interaction with executable prototypes or implemented functionality to examine behavior and, with representative users, task performance and experience.

!!! example "Usability Evaluation Throughout the Development of a Checkout Process"

    An online shopping application introduces a redesigned checkout process. During requirements analysis, the team examines purchasing objectives, intended customer profiles, and usability expectations, which guide the evaluation of proposed navigation structures and checkout stages through design reviews and cognitive walkthroughs. As interactive prototypes become available, representative customers may perform purchasing tasks to identify difficulties concerning discoverability, comprehension, and task progression, while testers evaluate individual checkout components, input validation, interaction feedback, and consistency with established design requirements during implementation. Before release, these activities are complemented by an evaluation of the complete purchasing process against applicable usability requirements under representative interaction conditions. Following release, customer feedback, support requests, and usage data provide further opportunities to identify interaction difficulties that may not have been apparent during development.

Usability evaluation requires collaboration between different stakeholders because interaction quality is influenced by requirements, design decisions, technical implementation, and actual user needs. The distribution of responsibilities depends on the organization, development approach, available expertise, and evaluation objectives.

| Stakeholder              | Contribution to usability evaluation                                                                 |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| Business representatives | Establish business objectives, intended user activities, and relevant operational requirements.      |
| Product managers         | Define product priorities, usability objectives, and expected outcomes.                              |
| UX researchers           | Investigate user needs, behavior, interaction conditions, and experiences.                           |
| UX and UI designers      | Establish interaction designs and refine them using evaluation findings.                             |
| Developers               | Implement interaction behavior and investigate technical causes of usability problems.               |
| Testers                  | Evaluate usability requirements, examine interaction properties, and investigate usability findings. |
| Representative users     | Provide evidence concerning actual task performance, interaction difficulties, and user experiences. |

Testers can contribute to usability evaluation without independently conducting specialized user research. Their responsibilities may include reviewing usability requirements, identifying interaction risks, performing inspection-based evaluations, verifying implemented interaction behavior, and documenting findings. When evaluation objectives require evidence concerning actual user behavior or subjective experience, collaboration with representative users and appropriate specialists may be necessary.

Identified usability problems should enter the established defect management and product improvement processes, with priority reflecting affected user goals, applicable requirements, and potential consequences. Confirmation testing examines whether corrective changes address the original problem, while regression testing investigates unintended effects on related interactions. Findings about observed user behavior or measured outcomes may require further evaluation with representative users to establish improvement. The resulting evidence, together with unresolved problems and evaluation limitations, informs decisions about remaining quality risks and release readiness without equating completion of planned activities with requirement satisfaction.

Building on these theoretical foundations, [Usability Testing Level 2](../2_level/2_usability_testing.md) focuses on the practical application of usability evaluation techniques and tools, including evaluation design and preparation, checklist-based testing, heuristic evaluation, cognitive walkthroughs, evaluation of different usability focus areas, user-based usability testing, usability measurements, and the investigation and evaluation of usability findings.
