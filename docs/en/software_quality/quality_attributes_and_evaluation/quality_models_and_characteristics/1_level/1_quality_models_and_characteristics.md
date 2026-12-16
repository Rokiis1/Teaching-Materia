# Level 1

## Table of Contents: Software Quality Models and Characteristics

- [Boehm Quality Model](#boehm-quality-model)
- [McCall Quality Model](#mccall-quality-model)
- [Evolution of ISO/IEC Quality Models and SQuaRE](#evolution-of-isoiec-quality-models-and-square)
- [ISO/IEC Product Quality and Quality-in-Use Models](#isoiec-product-quality-and-quality-in-use-models)

**Software Quality Models and Characteristics Level 1** examines individual quality models in their historical context, focusing on their structure, terminology, and relationships between quality properties. Comparing early approaches with contemporary standardized models helps explain how the classification of software quality has evolved and establishes the foundation for applying these models in practice. The examination begins with the hierarchical representation of software quality introduced by Boehm and his colleagues.

## Boehm Quality Model

The **Boehm Quality Model** was presented by **Barry W. Boehm, John R. Brown, and Myron Lipow (1976)** in *Quantitative Evaluation of Software Quality* and developed further in *Characteristics of Software Quality* (1978). Recognizing that software satisfying its functional requirements could still be difficult to use, expensive to maintain, or dependent on a particular computing environment, the authors investigated software quality characteristics and their associated metrics, initially concentrating on Fortran source code. Their research resulted in a hierarchical representation in which **general utility** encompasses three principal characteristics, each addressing a practical question that arises when acquiring and evaluating software.

| Characteristic  | Question addressed                                                  | Description                                                                |
| --------------- | --------------------------------------------------------------------| -------------------------------------------------------------------------- |
| As-is utility   | How well can the software be used in its existing form?             | Ability to use the software easily, reliably, and efficiently.             |
| Maintainability | How easily can the software be understood, modified, and retested?  | Ease with which software changes and corrections can be performed.         |
| Portability     | Can the software still be used if its environment changes?          | Ability to operate effectively in different computing environments.        |

The relationships between these characteristics and more specific quality properties form the *software quality characteristics tree*, reproduced below from the model presented by **Boehm et al. (1976, p. 595)**.

```mermaid
flowchart TB
    GU["General Utility"]
    P["Portability"]
    AU["As-is Utility"]
    M["Maintainability"]
    R["Reliability"]
    E["Efficiency"]
    HE["Human Engineering"]
    T["Testability"]
    U["Understandability"]
    MO["Modifiability"]
    DI["Device Independence"]
    SC["Self-containedness"]
    AC["Accuracy"]
    CO["Completeness"]
    RI["Robustness / Integrity"]
    CS["Consistency"]
    AT["Accountability"]
    DE["Device Efficiency"]
    AS["Accessibility"]
    CM["Communicativeness"]
    SD["Self-descriptiveness"]
    ST["Structuredness"]
    CN["Conciseness"]
    L["Legibility"]
    AG["Augmentability"]
    GU --> P
    GU --> AU
    GU --> M
    P --> DI
    P --> SC
    AU --> R
    AU --> E
    AU --> HE
    M --> T
    M --> U
    M --> MO
    R --> SC
    R --> AC
    R --> CO
    R --> RI
    R --> CS
    E --> AT
    E --> DE
    E --> AS
    HE --> RI
    HE --> AS
    HE --> CM
    T --> AT
    T --> AS
    T --> CM
    T --> SD
    T --> ST
    U --> CS
    U --> SD
    U --> ST
    U --> CN
    U --> L
    MO --> ST
    MO --> AG
```

The hierarchical structure connects broader quality characteristics with the more specific properties required to achieve them. As-is utility encompasses the **intermediate characteristics** of reliability, efficiency, and human engineering, while maintainability encompasses testability, understandability, and modifiability. Portability, however, is connected directly to device independence and self-containedness, which concern the software's ability to operate across different computing environments and perform its explicit and implicit functions within itself.

At the lowest level, the model identifies **primitive characteristics**, such as accuracy, completeness, consistency, structuredness, legibility, and augmentability, which provide a foundation for defining quality metrics and may contribute to several higher-level characteristics. The arrows connecting these properties represent **logical implications**, indicating that the associated lower-level characteristics are necessary but not necessarily sufficient conditions for achieving broader quality characteristics. Maintainability, for example, requires testability, understandability, and modifiability, all of which depend on structuredness because the organization of software affects how easily its implementation can be examined, understood, and changed.

!!! info "Historical Terminology"

    Human engineering concerns the ability of software to fulfil its purpose without imposing unnecessary effort on users, while accessibility refers to the ease with which individual parts of a program can be selectively used. This historical meaning of accessibility differs from its contemporary interpretation, which concerns enabling people with disabilities to access and use software.

Although individual characteristics and their associated metrics provide a structured basis for evaluating software quality, the authors recognized that these characteristics may conflict with one another and that individual metrics provide only partial evidence of overall quality. Optimizing execution efficiency, for example, may reduce understandability, maintainability, or portability, making it necessary to evaluate relationships between quality characteristics according to the needs and priorities of intended users rather than relying on a single universal quality metric. By connecting broader quality expectations with measurable properties and recognizing the interdependencies between them, the Boehm Quality Model established an important conceptual foundation for software quality evaluation. Another contribution to the development of software quality models was made by McCall and his colleagues, who organized quality according to different perspectives of the software product.

## McCall Quality Model

The **McCall Quality Model** was introduced by **Jim A. McCall, Paul K. Richards, and Gene F. Walters (1977)** in the technical report *Factors in Software Quality*. Developed by General Electric in support of the United States Air Force, the model addressed the need to establish software quality expectations during acquisition and evaluate their fulfilment throughout development rather than relying solely on the evaluation of completed software. To support this approach, the authors identified eleven quality factors organized according to three complementary perspectives of the software product. **Product operation** concerns the properties that influence how effectively software performs its intended functions during use, while **product revision** addresses the effort required to examine, modify, and test software. **Product transition** complements these perspectives by considering the ability to transfer software between computing environments, reuse its components, and integrate it with other systems.

```mermaid
flowchart TB
    SQ["Software Quality"]

    SQ --> PO["Product Operation"]
    SQ --> PR["Product Revision"]
    SQ --> PT["Product Transition"]
    PO --> C["Correctness"]
    PO --> R["Reliability"]
    PO --> E["Efficiency"]
    PO --> I["Integrity"]
    PO --> U["Usability"]
    PR --> M["Maintainability"]
    PR --> F["Flexibility"]
    PR --> T["Testability"]
    PT --> P["Portability"]
    PT --> RE["Reusability"]
    PT --> IN["Interoperability"]
```

The following table describes the eleven quality factors according to their original meaning within the model.

| Product perspective | Quality factor   | Description                                                                             |
| ------------------- | ---------------- | --------------------------------------------------------------------------------------- |
| Product operation   | Correctness      | Degree to which software satisfies its specifications and intended objectives.          |
| Product operation   | Reliability      | Degree to which software performs its intended functions with required precision.       |
| Product operation   | Efficiency       | Computing resources and code required to perform the intended functions.                |
| Product operation   | Integrity        | Ability to control unauthorized access to software and data.                            |
| Product operation   | Usability        | Effort required to learn, operate, prepare input, and interpret the output of software. |
| Product revision    | Maintainability  | Effort required to locate and correct defects in software.                              |
| Product revision    | Flexibility      | Effort required to modify operational software.                                         |
| Product revision    | Testability      | Effort required to test whether software performs its intended functions.               |
| Product transition  | Portability      | Effort required to transfer software between computing environments.                    |
| Product transition  | Reusability      | Extent to which software or its components can be reused in other applications.         |
| Product transition  | Interoperability | Effort required to connect one software system with another.                            |

!!! info "Historical Meaning of Integrity"

    McCall's definition of integrity encompasses the control of unauthorized access to software and data. In modern information security, protection against unauthorized disclosure is associated with confidentiality, while integrity concerns protection against unauthorized modification or destruction of information.

The internal structure of the model connects desirable software properties with measurable evidence through relationships between **quality factors**, **quality criteria**, and **quality metrics**, commonly referred to as the *Factor-Criteria-Metric (FCM) approach*. While user-oriented quality factors represent desirable properties of the software product, software-oriented quality criteria describe the underlying properties that contribute to these factors and can be assessed through appropriate metrics. Although measurement serves different purposes in software product evaluation and test management, both rely on clearly defined measurement objectives, scopes, calculation methods, and interpretation criteria, as discussed in [Test Managment: Test Monitoring, Control, and Completion](../../../software_testing/test_managment/test_monitoring_control_and_completion/test_monitoring_control_and_completion.md). Within this structure, the model identifies twenty-three quality criteria associated with the eleven quality factors, whose relationships are illustrated in the following matrix based on the classification presented by **McCall et al. (1977, Table 4.1-1)**, with each marked cell indicating an association between a criterion and a factor.

![McCall Quality Model relationships between quality factors and criteria](./assets/images/mccall_quality_factors_and_criteria.png)

The relationships illustrated in the matrix demonstrate that an individual quality criterion may contribute to several quality factors, while a single factor may depend on several criteria. Modularity, for example, is associated with maintainability, flexibility, testability, portability, reusability, and interoperability because the organization of software into relatively independent components influences how easily those components can be examined, modified, tested, transferred, reused, and integrated. In addition to these relationships, the authors examined how improvements in one quality factor may positively or negatively affect another, recognizing that increasing portability by reducing dependence on a particular computing environment may introduce compromises in execution or storage efficiency.

Although both the Boehm and McCall models represent software quality hierarchically, a distinctive contribution of McCall's approach is the explicit separation of user-oriented quality expectations from the software-oriented criteria used to characterize them. Many of the properties identified in these early models remain recognizable in contemporary quality models, although their definitions and classification have evolved. Differences in terminology, structure, and scope between early approaches highlighted the need for a common foundation for describing, specifying, and evaluating software quality, which was later established through international standardization.

## Evolution of ISO/IEC Quality Models and SQuaRE

International standardization of software quality models began with the publication of **ISO/IEC 9126:1991**, which established a common terminology for describing and evaluating software quality through six characteristics known as functionality, reliability, usability, efficiency, maintainability, and portability. This classification was retained and developed further in **ISO/IEC 9126-1:2001**, which distinguished between internal quality, external quality, and quality in use. While internal quality concerns properties that can be examined without executing the software and external quality concerns properties demonstrated through its execution, quality in use considers the outcomes achieved when stakeholders use the software within a specified context. The accompanying parts of the ISO/IEC 9126 series provided measures for evaluating these different aspects of quality, while the ISO/IEC 14598 series addressed software product evaluation processes. The need to integrate these complementary areas led to the establishment of the **Systems and Software Quality Requirements and Evaluation (SQuaRE)** series of standards, which replaced both series by bringing quality models, measurement, evaluation, quality requirements, and quality management together within a common framework.

Within this framework, **ISO/IEC 25010:2011** expanded the product quality model from six to eight characteristics by establishing compatibility and security as independent characteristics, while explicitly recognizing accessibility as a subcharacteristic of usability and defining a separate perspective of quality in use through a model consisting of five characteristics. The continued development of these models resulted in **ISO/IEC 25010:2023**, which expanded the product quality model to nine characteristics by replacing usability with interaction capability, replacing portability with flexibility, and introducing safety as an independent characteristic. Alongside these changes, the standards governing quality models were reorganized by establishing the quality-in-use model separately in **ISO/IEC 25019:2023** and providing general guidance on understanding and applying quality models in **ISO/IEC 25002:2024**.

The organization of the SQuaRE series of standards reflects the complementary activities involved in specifying and evaluating quality through five principal divisions and an extension division. The following table presents their respective purposes, with the notation *n* representing the final digit of a standard identifier within the corresponding division.

| Division             | Standard identifiers | Purpose                                                                        |
| -------------------- | -------------------- | ------------------------------------------------------------------------------ |
| Quality Management   | ISO/IEC 2500n        | Provides common terminology and guidance for organizing quality activities.    |
| Quality Model        | ISO/IEC 2501n        | Defines models for representing and classifying quality properties.            |
| Quality Measurement  | ISO/IEC 2502n        | Establishes measurement frameworks, quality measures, and application guidance.|
| Quality Requirements | ISO/IEC 2503n        | Provides guidance for specifying expected quality properties and levels.       |
| Quality Evaluation   | ISO/IEC 2504n        | Establishes requirements and guidance for conducting quality evaluations.      |
| Extension            | ISO/IEC 25050–25099  | Addresses specialized applications and complementary quality concerns.         |

While **ISO/IEC 25002:2024** within the Quality Management division provides general guidance on understanding and applying quality models, the standards within the Quality Model division define individual models according to their respective subjects of evaluation.

| Standard             | Quality model          | Subject of evaluation                                                         |
| -------------------- | ---------------------- | ------------------------------------------------------------------------------|
| ISO/IEC 25010:2023   | Product quality model  | Quality properties of ICT products and software products.                     |
| ISO/IEC TS 25011:2017| Service quality models | Quality properties of information technology services.                        |
| ISO/IEC 25012:2008   | Data quality model     | Quality properties of data maintained within computer systems.                |
| ISO/IEC 25019:2023   | Quality-in-use model   | Outcomes and consequences of product or system use within a given context.    |

Among these models, the product quality and quality-in-use models form the focus of this module because they provide complementary perspectives for evaluating product properties and the outcomes associated with product use.

## ISO/IEC Product Quality and Quality-in-Use Models

The **ISO/IEC 25010:2023 product quality model** and the **ISO/IEC 25019:2023 quality-in-use model** provide complementary perspectives on quality by distinguishing between the properties of a product and the benefits, risks, and stakeholder responses associated with using a product, system, or service within a specified context. The product quality model applies to software and other information and communication technology (ICT) products, including components such as hardware, firmware, data, and communication infrastructure. It organizes product quality into nine **quality characteristics** and forty **quality subcharacteristics**, establishing a hierarchical structure through which broad quality expectations can be refined into more specific properties for specification and evaluation. The following diagram illustrates this structure, highlighting the characteristics and subcharacteristics introduced or renamed since the 2011 edition.

![ISO/IEC 25010:2023 Product Quality Model](./assets/images/product_quality_model_hierarchy.png)

The relevance of individual quality characteristics depends on the purpose of the product, its intended operating conditions, and stakeholder expectations. The following table describes the nine product quality characteristics and illustrates their meaning using an online shopping application as a common example.

| Quality characteristic | Description                                                                 | Example                                                                      |
| ---------------------- | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Functional suitability | Ability to provide appropriate, complete, and correct functionality.        | The application provides the required purchasing and payment capabilities.   |
| Performance efficiency | Ability to operate within expected time, resource, and capacity limits.     | The application processes orders within the required response time.          |
| Compatibility          | Ability to coexist and exchange information with other products.            | The application exchanges payment information with an external service.      |
| Interaction capability | Ability to support effective interaction between users and the product.     | The checkout interface provides understandable navigation and instructions.  |
| Reliability            | Ability to perform required functions consistently under given conditions.  | Order processing recovers following a service interruption.                  |
| Security               | Ability to protect information and resist unauthorized actions.             | Access controls prevent customers from viewing other customers' orders.      |
| Maintainability        | Ability to be examined, modified, and tested effectively and efficiently.   | Discount calculation rules can be modified without extensive changes.        |
| Flexibility            | Ability to accommodate changes in requirements and operating environments.  | The application can accommodate increasing transaction volumes.              |
| Safety                 | Ability to avoid unacceptable risks of harm arising from product operation. | The application prevents the purchase of products subject to safety recalls. |

Although individual subcharacteristics may belong to the same quality characteristic, they represent distinct properties that may require different quality expectations and evaluation approaches. Within functional suitability, for example, *functional completeness* concerns whether all necessary capabilities are provided, *functional correctness* concerns whether those capabilities produce accurate results, and *functional appropriateness* concerns whether they adequately support the intended tasks. An application may therefore calculate order totals correctly while remaining functionally incomplete if it does not provide a required order cancellation capability.

Similar distinctions are necessary when considering related properties classified under different quality characteristics. While performance efficiency concerns operation within established performance and capacity limits, scalability within flexibility concerns the ability to accommodate changing demands. Compatibility addresses coexistence and interoperability with other products, whereas adaptability within flexibility concerns operation across different environments. Security and safety also address distinct concerns because, although a security failure may create hazardous conditions, security primarily concerns protection against unauthorized actions, whereas safety concerns the prevention of unacceptable harm to people, property, or the environment.

Understanding these product properties provides a foundation for examining how they influence stakeholder outcomes within a particular **context of use**, which encompasses the relevant users, their goals and tasks, available resources, and the technical, physical, social, cultural, and organizational environments in which use occurs. Because these conditions may vary, the same product may demonstrate different levels of quality in use depending on who uses it, for what purpose, and under which circumstances. The quality-in-use model organizes these outcomes into three characteristics and ten subcharacteristics, as presented in the following table alongside examples of related product quality characteristics and outcomes experienced by stakeholders when using an online shopping application.

| Quality characteristic | Description                                                                          | Subcharacteristics                                                                                                               | Examples of related product quality characteristics                                                             | Example in the context of use                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Beneficialness         | Benefits obtained by stakeholders through use.                                       | Usability, accessibility, suitability                                                                                            | Functional suitability, performance efficiency, compatibility, interaction capability, reliability, flexibility | Customers complete purchases successfully and efficiently across supported devices.              |
| Freedom from risk      | Mitigation of potential harm resulting from use.                                     | Freedom from economic risk, freedom from environmental and societal risk, freedom from health risk, freedom from human life risk | Functional suitability, compatibility, reliability, security, maintainability, safety                           | Customers complete purchases without financial losses caused by incorrect or duplicate payments. |
| Acceptability          | Favorable human response when accepting or installing a product, system, or service. | Experience, trustworthiness, compliance                                                                                          | Functional suitability, compatibility, interaction capability, reliability, security                            | Customers develop confidence in the application and are willing to continue using it.            |

!!! note "Interpretation of Model Relationships"

    While the quality characteristics and subcharacteristics presented in the table follow the classification defined in **ISO/IEC 25019:2023**, their relationships with product quality characteristics and the examples of stakeholder outcomes are illustrative rather than exhaustive and do not constitute a normative mapping prescribed by the ISO/IEC standards.

The relationships between the two models demonstrate that several product quality characteristics may contribute to the same stakeholder outcome, while an individual characteristic may influence different aspects of quality in use. Functional suitability, for example, may contribute to successful task completion, the prevention of harm arising from incorrect functionality, and stakeholder trust. These relationships also explain why the classifications established by the models do not correspond directly to the organization of software testing disciplines, as individual evaluation activities may address several characteristics or subcharacteristics across both models. Accessibility testing may therefore examine product properties associated with inclusivity and user assistance while also evaluating whether people with disabilities can achieve their intended goals within representative contexts of use.

!!! warning "Product Quality Does Not Guarantee Quality in Use"

    Satisfying individual product quality requirements does not necessarily establish that the intended stakeholder outcomes have been achieved. An online shopping application may provide correct functionality, satisfactory response times, and accessible interface components without enabling all intended customers to complete their purchases independently and successfully.

Establishing whether the intended stakeholder outcomes have been achieved may therefore require evidence obtained through representative user tasks, stakeholder feedback, observations of actual use, operational data, and risk assessments, complementing the evidence obtained through software testing, reviews, static analysis, and technical measurements. Building on this distinction and the quality models examined throughout this level, [Software Quality Models and Characteristics: Level 2](../2_level/2_quality_models_and_characteristics.md) explores their practical application in identifying and prioritizing quality attributes, specifying quality requirements, establishing quality scenarios, selecting appropriate measurements, defining evaluation criteria, and managing trade-offs between quality attributes.
