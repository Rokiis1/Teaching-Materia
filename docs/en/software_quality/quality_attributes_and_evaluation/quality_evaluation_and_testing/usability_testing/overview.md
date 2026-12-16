# Overview

**Usability testing** evaluates whether specified users can achieve their intended goals effectively, efficiently, and with satisfaction within a specified context of use. Whereas functional testing primarily establishes whether software provides the required functionality and produces expected results, usability testing considers how users discover, understand, and operate that functionality. Differences in user characteristics, experience, objectives, tasks, and interaction environments may therefore influence interaction outcomes, even when the available functionality operates correctly.

Consider an online shopping application that allows customers to search for products, add them to a shopping cart, and complete a purchase. Although functional testing may establish that search results correspond to the entered criteria, selected products are added correctly, and purchases are processed according to the applicable business rules, usability evaluation examines whether customers can discover relevant products, understand the available filtering options, and complete the purchasing process without unnecessary effort or confusion. Unclear navigation, unfamiliar terminology, or unnecessarily complicated interactions may prevent customers from achieving their purchasing objectives despite the correct operation of the underlying functionality.

In software testing practice, the term *usability testing* often encompasses activities that identify usability problems and evaluate usability requirements. In human-computer interaction, however, usability testing involving representative users is distinguished from the broader concept of *usability evaluation*, which also includes inspection-based and analytical approaches. These approaches can be applied to different products and interaction technologies, whose characteristics influence user expectations, available interaction mechanisms, and appropriate evaluation conditions.

| Usability target          | Evaluation focus                                                                          |
| ------------------------- | ----------------------------------------------------------------------------------------- |
| Web applications          | Interaction with browser-based content, functionality, and user processes.                |
| Mobile applications       | Interaction through mobile interfaces, touch controls, and device-specific capabilities.  |
| Desktop applications      | Interaction with application windows, menus, controls, and desktop workflows.             |
| Hardware products         | Interaction with physical controls, displays, and device feedback mechanisms.             |
| Self-service terminals    | Independent completion of tasks through kiosks and other public interaction systems.      |
| Conversational interfaces | Interaction through natural language, conversational exchanges, and contextual responses. |
| Voice interfaces          | Interaction through spoken commands, auditory feedback, and voice-based navigation.       |
| Gaming applications       | Understanding and operating game controls, menus, feedback, and interaction mechanisms.   |
| Documentation             | Finding, understanding, and applying information provided through supporting materials.   |

These targets are not mutually exclusive because a single product may incorporate several interaction technologies and supporting materials. For instance, a mobile banking application may provide touch controls for performing financial transactions, conversational assistance for resolving customer inquiries, and documentation for understanding available services. Whether these elements are evaluated individually or as part of the complete user experience depends on the evaluation objectives, which also guide the selection of approaches, required evidence, and interpretation criteria.

| Evaluation objective   | Purpose                                                                                     |
| ---------------------- | ------------------------------------------------------------------------------------------- |
| Exploratory evaluation | Discover usability needs, interaction difficulties, and opportunities for improvement.      |
| Formative evaluation   | Identify usability problems and support improvements during product development.            |
| Summative evaluation   | Determine whether the product achieves established usability objectives and requirements.   |
| Comparative evaluation | Examine differences in usability between alternative designs, implementations, or products. |
| Benchmark evaluation   | Establish or compare usability performance against a defined reference or baseline.         |

These objectives may be combined within the same evaluation activity, such as when a formative evaluation compares alternative interface designs to identify opportunities for improvement or a summative evaluation compares measured usability outcomes against an established benchmark. Regardless of the selected objectives, evaluators should distinguish observable product properties from assumptions about user behavior, since identifying potential interaction difficulties does not necessarily establish their actual consequences for intended users.

As discussed in [Software Quality Models and Characteristics Level 1](../../quality_models_and_characteristics/1_level/1_quality_models_and_characteristics.md), **ISO/IEC 25010:2023** addresses usability-related product properties through the *interaction capability* characteristic. Usability also relates to accessibility and other aspects of software quality, since successful interaction may depend on functional suitability, performance efficiency, reliability, and the conditions under which software is used. Standards such as **ISO 9241-11** complement the product quality model by providing a conceptual foundation for evaluating the outcomes of user interaction within a specified context of use.

The applicable requirements, intended user needs, interaction characteristics, contexts of use, and associated risks guide the establishment of usability evaluation scope and coverage. Incorporating usability evaluation throughout the software development lifecycle enables teams to identify potential interaction difficulties through reviews of requirements, interface designs, and prototypes, while heuristic evaluation, cognitive walkthroughs, observation of representative users, usability measurements, and analysis of product usage provide complementary evidence that supports the evaluation and improvement of interaction quality.

In [Usability Testing Level 1](./1_level/1_usability_testing.md), we examine the theoretical foundations that support systematic usability evaluation. [Usability Testing Level 2](./2_level/2_usability_testing.md) extends these foundations through the practical application of evaluation techniques and tools, usability measurement, and the investigation and evaluation of usability findings.
