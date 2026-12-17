# Level 1

## Table of Contents: Software Quality Models and Characteristics

- [Early Software Quality Models](#early-software-quality-models)
- [Standardization of Software Quality Models](#standardization-of-software-quality-models)

**Software Quality Models and Characteristics Level 1** examines the historical development, structure, and terminology of software quality models, focusing on how they classify quality properties and establish relationships between them. This provides a foundation for applying quality models in practice.

## Early Software Quality Models

Early software quality research addressed the difficulty of evaluating broad quality characteristics that cannot be measured directly. The Boehm and McCall models approached this problem by relating these characteristics to more specific software properties that could be examined and measured. One of these approaches, the **Boehm Quality Model**, was presented by **Barry W. Boehm, John R. Brown, and Myron Lipow (1976)** in *Quantitative Evaluation of Software Quality* and developed further in *Characteristics of Software Quality* (1978). Their research investigated software quality characteristics and associated metrics, initially concentrating on Fortran source code, and resulted in a hierarchical model in which **general utility** encompasses three principal characteristics.

| Principal characteristic | Question addressed                                                     |
| ------------------------ | ---------------------------------------------------------------------- |
| As-is utility            | How effectively can the software be used in its existing form?         |
| Maintainability          | How easily can the software be understood, modified, and retested?     |
| Portability              | How easily can the software be transferred to a different environment? |

A program may operate reliably and efficiently in its existing environment while remaining difficult to modify or transfer elsewhere. Boehm distinguishes the properties contributing to these different aspects of general utility through the *software quality characteristics tree*, shown below according to **Boehm et al. (1976, p. 595)**.

```mermaid
flowchart TB
    subgraph L1["Overall Quality"]
        GU["General Utility"]
    end

    subgraph L2["Principal Characteristics"]
        P["Portability"]
        AU["As-is Utility"]
        M["Maintainability"]
    end

    subgraph L3["Intermediate Characteristics"]
        R["Reliability"]
        E["Efficiency"]
        HE["Human Engineering"]
        T["Testability"]
        U["Understandability"]
        MO["Modifiability"]
    end

    subgraph L4["Primitive Characteristics"]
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
    end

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

The hierarchy distinguishes broad quality expectations from the properties used to evaluate them. As-is utility and maintainability are divided into intermediate characteristics, whereas portability is associated directly with primitive characteristics. The following table describes the intermediate characteristics.

| Intermediate characteristic | Description                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| Reliability                 | Ability of software to perform its intended functions consistently.                       |
| Efficiency                  | Ability of software to perform its functions while using computing resources efficiently. |
| Human engineering           | Ease with which users can learn and operate the software.                                 |
| Testability                 | Ease with which software behavior and implementation can be tested.                       |
| Understandability           | Ease with which the purpose, structure, and behavior of software can be understood.       |
| Modifiability               | Ease with which software can be changed to meet new or changing requirements.             |

The decomposition of maintainability reflects the different difficulties that may arise during maintenance. A developer may understand where a change is required, yet dependencies between components may make it difficult to implement. Even after implementing the change, the developer may struggle to test the affected functionality. To examine the software properties contributing to these difficulties, the model identifies the following primitive characteristics.

| Primitive characteristic | Description                                                                                                              | Example                                                                                                                                                        |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Device independence      | Ability of software to operate without depending on specific hardware.                                                   | An application can save and retrieve files using either an HDD or an SSD without requiring changes to its code.                                                |
| Self-containedness       | Ability of software to perform its functions without relying on external components.                                     | An application calculates order totals and discounts using its own code rather than relying on an external calculation service.                                |
| Accuracy                 | Ability of software to produce correct and precise results.                                                              | An order calculation produces a total of 121.00 when applying 21% tax to an amount of 100.00.                                                                  |
| Completeness             | Extent to which software provides all required functions and information.                                                | An order report includes product quantities, prices, discounts, taxes, and the final payable amount.                                                           |
| Robustness / Integrity   | Ability of software to handle errors and unexpected conditions appropriately.                                            | When a user enters an invalid product quantity, the application displays an error message instead of crashing or changing the existing order.                  |
| Consistency              | Use of the same terminology, conventions, structures, and behavior throughout software.                                  | Application components follow the same naming conventions and error handling mechanisms.                                                                       |
| Accountability           | Ability to determine how much CPU time, memory, or other computing resources are used by individual software operations. | An application records how much memory is used when generating a sales report or processing an order.                                                          |
| Device efficiency        | Ability of software to use hardware resources without wasting them.                                                      | A report processes records incrementally instead of loading the entire database into memory.                                                                   |
| Accessibility            | Ease with which individual parts of software can be accessed and used separately.                                        | A tester can test the order total calculation without adding products to the shopping cart or completing the checkout process.                                 |
| Communicativeness        | Ability of software to provide clear and useful information to its users.                                                | When a user enters an incorrect postal code, the application explains what is wrong and shows the expected postal code format.                                 |
| Self-descriptiveness     | Extent to which software explains what it does and how it works.                                                         | The documentation of a discount calculation function explains which discounts it applies, what information it requires, and how the final price is calculated. |
| Structuredness           | Extent to which software is organized into clearly defined and related components.                                       | Order calculation, payment processing, and inventory management are organized into distinct components.                                                        |
| Conciseness              | Ability to implement software functionality without unnecessary code or complexity.                                      | The discount calculation is written once and reused wherever needed instead of writing the same code in several places.                                        |
| Legibility               | Ease with which developers can read source code.                                                                         | A variable is named `totalPrice` instead of `x`, and the code uses consistent indentation and spacing.                                                         |
| Augmentability           | Ease with which new functionality can be added to existing software.                                                     | An online shop can support a new payment method without changing how its existing payment methods work.                                                        |

Some primitive characteristics address closely related but distinct properties. An application may provide detailed information about memory consumption, demonstrating accountability, while continuing to consume excessive amounts of memory, indicating poor device efficiency. Similarly, source code may be easy to read without providing enough information for developers to understand its purpose, illustrating the distinction between legibility and self-descriptiveness.

The arrows in the model represent **logical implications**, indicating that lower-level characteristics are necessary but not necessarily sufficient conditions for achieving the associated broader characteristics. For example, structuredness may contribute to testability by allowing individual components to be tested separately, understandability by making their responsibilities easier to identify, and modifiability by limiting the parts of the software affected by a change. However, organizing software into distinct components does not guarantee maintainability if those components remain difficult to understand, test, or modify.

!!! info "Historical Terminology"

    Accessibility in the Boehm Quality Model concerns the selective use of individual program elements rather than the contemporary understanding of accessibility for people with disabilities. Human engineering is more closely related to what contemporary quality models describe through usability and interaction capability.

The **McCall Quality Model** was introduced by **Jim A. McCall, Paul K. Richards, and Gene F. Walters (1977)** in the technical report *Factors in Software Quality*. Developed by General Electric in support of the United States Air Force, the model addressed the need to establish software quality expectations during acquisition and evaluate their fulfilment throughout development rather than relying solely on the evaluation of completed software. To support this purpose, the model organizes eleven quality factors according to three product perspectives. **Product operation** concerns software properties during use, **product revision** addresses the examination, modification, and testing of software, and **product transition** considers the transfer, reuse, and integration of software across different applications and computing environments.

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

The eleven quality factors shown in the diagram identify what is evaluated within each product perspective. Their historical meanings are described in the following table.

| Product perspective | Quality factor   | Description                                                                                               |
| ------------------- | ---------------- | --------------------------------------------------------------------------------------------------------- |
| Product operation   | Correctness      | Extent to which software satisfies its specified requirements and fulfils the user's intended objectives. |
| Product operation   | Reliability      | Ability of software to perform its intended functions with the required level of accuracy and precision.  |
| Product operation   | Efficiency       | Amount of computing resources and program code required to perform the intended software functions.       |
| Product operation   | Integrity        | Ability to control access to software and data and prevent unauthorized use.                              |
| Product operation   | Usability        | Ease with which users can learn to use the software, operate it, prepare input, and interpret its output. |
| Product revision    | Maintainability  | Ease with which developers can locate and correct defects in existing software.                           |
| Product revision    | Flexibility      | Ease with which existing operational software can be modified to meet new or changing needs.              |
| Product revision    | Testability      | Ease with which software can be tested to determine whether it performs its intended functions.           |
| Product transition  | Portability      | Ease with which software can be transferred from one hardware or software environment to another.         |
| Product transition  | Reusability      | Extent to which existing software or its components can be used in other software applications.           |
| Product transition  | Interoperability | Ease with which software can be connected to other systems to exchange information and work together.     |

The distinction between maintainability and flexibility reflects the different purposes of software modification within the McCall model. Correcting an incorrect order calculation concerns maintainability, whereas changing a correct calculation to support a new pricing policy concerns flexibility. Similarly, product transition distinguishes between moving an entire application to another computing environment (portability), using one of its components in another application (reusability), and enabling it to exchange information with another system (interoperability).

!!! info "Historical Meaning of Integrity"

    McCall's definition of integrity encompasses the control of unauthorized access to software and data. In modern information security, protection against unauthorized disclosure is associated with confidentiality, while integrity concerns protection against unauthorized modification or destruction of information.

McCall distinguishes between identifying an aspect of quality, identifying the software properties that contribute to it, and determining how those properties can be measured. This distinction is commonly referred to as the *Factor-Criteria-Metric (FCM) approach*.

| Model element     | Purpose                                                               |
| ----------------- | --------------------------------------------------------------------- |
| Quality factor    | Defines what aspect of software quality is being evaluated.           |
| Quality criterion | Identifies a specific software property that contributes to a factor. |
| Quality metric    | Defines how a specific software property is measured.                 |

The model identifies twenty-three quality criteria associated with the eleven quality factors. While some criteria correspond to primitive characteristics introduced in the Boehm model, others address additional software properties, including the relationship between requirements and implementation, access control, software operation, and communication between systems.

| Quality criterion            | Description                                                                         | Example                                                                                                      |
| ---------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Traceability                 | Ability to establish relationships between requirements and their implementation.   | A developer can identify which software component implements a particular checkout requirement.              |
| Completeness                 | Extent to which all required software functions are implemented.                    | An online shop implements all payment methods specified in its requirements.                                 |
| Consistency                  | Use of consistent terminology, conventions, and implementation practices.           | All application components use the same date format and naming conventions.                                  |
| Accuracy                     | Ability of software to produce correct and precise results.                         | The application calculates the correct total after applying discounts and taxes.                             |
| Error tolerance              | Ability of software to continue operating appropriately when errors occur.          | If a payment fails, the customer can retry the payment without losing the shopping cart.                     |
| Simplicity                   | Extent to which software can be understood without unnecessary difficulty.          | A discount calculation uses straightforward conditions instead of several levels of nested conditions.       |
| Modularity                   | Extent to which software is divided into components with separate responsibilities. | Payment processing is implemented separately from order calculation and inventory management.                |
| Generality                   | Extent to which software can be used for different purposes or situations.          | A discount calculation function supports different product categories instead of only one specific category. |
| Expandability                | Ease with which new functionality can be added to existing software.                | A new delivery method can be added without rewriting the existing delivery functionality.                    |
| Instrumentation              | Ability of software to provide information about its operation.                     | The application records which processing steps were completed before an error occurred.                      |
| Self-descriptiveness         | Extent to which software explains its purpose and implementation.                   | Function documentation explains what information the function requires and what result it returns.           |
| Execution efficiency         | Extent to which software uses processing resources efficiently.                     | The application calculates an order total without repeatedly performing the same calculations.               |
| Storage efficiency           | Extent to which software uses memory and storage resources efficiently.             | The application stores each product image once instead of creating a separate copy for every order.          |
| Access control               | Ability of software to restrict access to authorized users.                         | Only users with administrator permissions can change product prices.                                         |
| Access audit                 | Ability of software to record and review access to software and data.               | The application records which administrator accessed customer information and when.                          |
| Operability                  | Ease with which users can operate the software.                                     | Customers can complete a purchase by following clearly presented checkout steps.                             |
| Training                     | Extent to which software helps users learn how to use it.                           | The application provides instructions explaining how employees can process customer returns.                 |
| Communicativeness            | Ability of software to provide clear and useful information to its users.           | The application explains why a payment was unsuccessful and what the customer can do next.                   |
| Software system independence | Ability of software to operate without depending on specific supporting software.   | An application can operate on different supported operating systems without requiring changes to its code.   |
| Machine independence         | Ability of software to operate without depending on specific hardware.              | An application can run on different supported computer models without requiring changes to its code.         |
| Communications commonality   | Use of common communication methods when interacting with other systems.            | An online shop and an external delivery system exchange information using HTTP.                              |
| Data commonality             | Use of common data formats and representations across software systems.             | An online shop and an accounting system exchange order information using an agreed JSON structure.           |
| Conciseness                  | Extent to which software avoids unnecessary code and implementation complexity.     | A calculation function is reused instead of duplicating its implementation in several components.            |

The relationships between quality factors and criteria are illustrated in the following matrix based on the classification presented by **McCall et al. (1977, Table 4.1-1)**. Each marked cell indicates an association between a criterion and a factor, with columns identifying the criteria associated with individual quality factors and rows identifying the factors associated with individual criteria.

![McCall Quality Model relationships between quality factors and criteria](./assets/images/mccall_quality_factors_and_criteria.png)

The maintainability column illustrates how several criteria contribute to a single quality factor. Consistency and self-descriptiveness may reduce the effort required to understand an unfamiliar implementation, simplicity and conciseness may reduce the complexity and amount of code that must be examined, and modularity may help isolate the components affected by a defect. The modularity row illustrates the reverse relationship, showing how a single criterion contributes to several quality factors. Separating payment processing from the remaining functionality of an online shop may make it easier to correct payment defects (maintainability), introduce new payment methods (flexibility), test payment processing separately (testability), replace implementations that depend on a particular computing environment (portability), use the payment component in another application (reusability), and connect it to external payment systems (interoperability).

Although the matrix identifies which criteria are relevant to each quality factor, it does not indicate their relative importance, the strength of their influence, or the level of quality achieved by the software. Quality metrics provide a means of obtaining evidence about individual criteria, as illustrated by the following example.

| Model element     | Example                                            |
| ----------------- | -------------------------------------------------- |
| Quality factor    | Maintainability                                    |
| Quality criterion | Modularity                                         |
| Quality metric    | Number of dependencies between software components |

Consider two implementations of an online shop. In the first implementation, correcting a defect in payment processing may require examining several other components because payment processing depends on their functionality. In the second implementation, fewer components depend on one another, potentially making the defect easier to locate and correct. Counting dependencies provides an illustrative metric for examining modularity, although the number of dependencies alone cannot establish the level of maintainability because their nature and the responsibilities of the connected components also influence the difficulty of making changes.

Although many properties identified by Boehm and McCall remain relevant today, the models differ in how they name, group, and relate these properties. International standardization provided a common terminology and structure for specifying and evaluating software quality across projects and organizations.

## Standardization of Software Quality Models

International standardization of software quality models began with **ISO/IEC 9126:1991**, which established six quality characteristics: functionality, reliability, usability, efficiency, maintainability, and portability. **ISO/IEC 9126-1:2001** retained this classification and distinguished between internal quality, external quality, and quality in use. Internal quality concerns properties that can be examined without executing software, external quality concerns properties demonstrated through execution, and quality in use concerns the outcomes achieved by stakeholders within a specified context. The accompanying parts of the ISO/IEC 9126 series provided measures for these aspects of quality, while the **ISO/IEC 14598** series addressed software product evaluation processes. These complementary areas were subsequently integrated into the **Systems and Software Quality Requirements and Evaluation (SQuaRE)** series, bringing quality models, measurement, evaluation, requirements, and management together within a common framework.

Within this framework, **ISO/IEC 25010:2011** expanded the product quality model from six to eight characteristics by establishing compatibility and security as independent characteristics. It also explicitly recognized accessibility within usability and defined a separate quality-in-use model consisting of five characteristics. **ISO/IEC 25010:2023** subsequently expanded the product quality model to nine characteristics by replacing usability with interaction capability, replacing portability with flexibility, and introducing safety. The quality-in-use model was published separately as **ISO/IEC 25019:2023**.

The organization of the SQuaRE series reflects the complementary activities involved in specifying, measuring, and evaluating quality through five principal divisions and an extension division. The following table presents their respective purposes, with the notation *n* representing the final digit of a standard identifier within the corresponding division.

| Division             | Standard identifiers | Description                                                                                              | Example                                                                                       |
| -------------------- | -------------------- | -------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Quality Management   | ISO/IEC 2500n        | Provides common definitions and guidance on how to plan quality activities and use the SQuaRE standards. | Determining which quality standards to apply and how quality activities should be organized.  |
| Quality Model        | ISO/IEC 2501n        | Defines the quality characteristics and subcharacteristics that can be used to describe quality.         | Identifying performance efficiency, reliability, and security as relevant quality properties. |
| Quality Measurement  | ISO/IEC 2502n        | Defines how to obtain measurable values that describe the quality properties of a product.               | Measuring how many seconds the application takes to process an order.                         |
| Quality Requirements | ISO/IEC 2503n        | Provides guidance on specifying which quality properties are required and what levels must be achieved.  | Specifying that the application must process an order within two seconds.                     |
| Quality Evaluation   | ISO/IEC 2504n        | Provides guidance on assessing quality using collected evidence and established evaluation criteria.     | Comparing the measured order processing time with the required response time.                 |
| Extension            | ISO/IEC 25050–25099  | Provides additional standards for quality concerns that require more specific guidance.                  | Defining quality requirements for ready-to-use software products or evaluating data quality.  |

The standards most relevant to this level are those that provide general guidance on quality models or define models for particular subjects of evaluation. The following table presents these standards and illustrates their application.

| Standard              | Focus                  | Description                                                                                               | Example                                                                                                |
| --------------------- | ---------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| ISO/IEC 25002:2024    | Quality model guidance | Explains how to understand quality models, select an appropriate model, and apply it in practice.         | Selecting the product quality model to specify and evaluate the quality of an online shop.             |
| ISO/IEC 25010:2023    | Product quality model  | Defines the characteristics used to describe and evaluate the quality of software and other ICT products. | Evaluating whether an online shop provides correct functionality, responds quickly, and protects data. |
| ISO/IEC TS 25011:2017 | Service quality models | Defines the characteristics used to describe and evaluate the quality of information technology services. | Evaluating whether a hosting service is available when needed and provides adequate technical support. |
| ISO/IEC 25012:2008    | Data quality model     | Defines the characteristics used to determine whether data is accurate, complete, consistent, and usable. | Evaluating whether product prices, stock quantities, and customer records are accurate and up to date. |
| ISO/IEC 25019:2023    | Quality-in-use model   | Defines the characteristics used to evaluate the benefits, risks, and stakeholder responses during use.   | Evaluating whether customers can complete purchases successfully, safely, and with confidence.         |

This module focuses on the **ISO/IEC 25010:2023 product quality model** and the **ISO/IEC 25019:2023 quality-in-use model**, drawing on the general guidance provided by **ISO/IEC 25002:2024**. Together, they distinguish the properties of a product from the outcomes associated with its use. The product quality model applies to software and other information and communication technology (ICT) products, including components such as hardware, firmware, data, and communication infrastructure. It organizes product quality into nine **quality characteristics** and forty **quality subcharacteristics**, establishing a hierarchical structure through which broad quality expectations can be refined into more specific properties for specification and evaluation. The following diagram illustrates this structure, highlighting the characteristics and subcharacteristics introduced or renamed since the 2011 edition.

![ISO/IEC 25010:2023 Product Quality Model](./assets/images/product_quality_model_hierarchy.png)

The relevance of individual quality characteristics depends on the purpose of the product, its intended operating conditions, and stakeholder expectations. The following table describes the nine product quality characteristics and illustrates their meaning using an online shopping application as a common example.

| Quality characteristic | Description                                                                                                                       | Example                                                                                                                          |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Functional suitability | Ability of a product to provide all required functions, produce correct results, and support the intended tasks.                  | The online shop allows customers to add products to their cart, calculates the correct total, and completes payments.            |
| Performance efficiency | Ability of a product to perform its functions within the required time while efficiently using computing resources.               | The online shop processes orders within two seconds under the expected workload without excessive CPU or memory usage.           |
| Compatibility          | Ability of a product to operate alongside other products and exchange and use information with other systems.                     | The online shop exchanges payment information with an external payment service and correctly processes its responses.            |
| Interaction capability | Ability of a product to help users understand, learn, and operate its functions and prevent or correct user errors.               | The checkout interface clearly identifies required fields, explains incorrect inputs, and guides customers through payment.      |
| Reliability            | Ability of a product to perform its required functions consistently, continue operating during faults, and recover from failures. | If a temporary service interruption occurs during checkout, the online shop recovers without losing the customer's order.        |
| Security               | Ability of a product to protect information and functionality against unauthorized access, modification, or misuse.               | Customers can access only their own orders, and only authorized employees can modify product prices.                             |
| Maintainability        | Ability of a product to be understood, analyzed, modified, and tested without unnecessary effort.                                 | Developers can identify and correct an error in the discount calculation without modifying unrelated application components.     |
| Flexibility            | Ability of a product to adapt to changing requirements, workloads, and operating environments.                                    | The online shop can support an increasing number of customers by adding computing resources without redesigning the application. |
| Safety                 | Ability of a product to prevent or reduce unacceptable risks of harm to people, property, or the environment.                     | The online shop prevents customers from purchasing products that have been recalled because they pose a health or safety risk.   |

Although individual subcharacteristics may belong to the same quality characteristic, they represent distinct properties that may require different quality expectations and evaluation approaches. Within functional suitability, for example, *functional completeness* concerns whether all required capabilities are provided, *functional correctness* concerns whether those capabilities produce accurate results, and *functional appropriateness* concerns whether they adequately support the intended tasks. An application may calculate order totals correctly while remaining functionally incomplete if it does not provide a required order cancellation capability. Even when both capabilities are provided and produce correct results, unnecessary steps in the cancellation process may reduce functional appropriateness.

Similar distinctions apply to related properties classified under different quality characteristics. An application may process orders within the required response time under its current workload, demonstrating performance efficiency, but remain unable to accommodate increasing transaction volumes, indicating limited scalability within flexibility. Likewise, successful information exchange with an external payment service demonstrates interoperability within compatibility but does not establish whether the application can operate in a different computing environment, which concerns adaptability within flexibility. Security and safety also address distinct concerns because, although unauthorized actions may create hazardous conditions, security concerns protection against unauthorized actions, whereas safety concerns the prevention of unacceptable harm to people, property, or the environment.

The outcomes associated with product use depend on the **context of use**, including users, their goals and tasks, available resources, and the technical, physical, social, cultural, and organizational environments. Consequently, the same product may demonstrate different levels of quality in use for different users or circumstances. The quality-in-use model organizes these outcomes into three characteristics and ten subcharacteristics, as shown below alongside illustrative relationships with product quality characteristics.

| Quality characteristic | Description                                                                          | Subcharacteristics                                                                                                               | Examples of related product quality characteristics                                                             | Example in the context of use                                                                    |
| ---------------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Beneficialness         | Benefits obtained by stakeholders through use.                                       | Usability, accessibility, suitability                                                                                            | Functional suitability, performance efficiency, compatibility, interaction capability, reliability, flexibility | Customers complete purchases successfully and efficiently across supported devices.              |
| Freedom from risk      | Mitigation of potential harm resulting from use.                                     | Freedom from economic risk, freedom from environmental and societal risk, freedom from health risk, freedom from human life risk | Functional suitability, compatibility, reliability, security, maintainability, safety                           | Customers complete purchases without financial losses caused by incorrect or duplicate payments. |
| Acceptability          | Favorable human response when accepting or installing a product, system, or service. | Experience, trustworthiness, compliance                                                                                          | Functional suitability, compatibility, interaction capability, reliability, security                            | Customers develop confidence in the application and are willing to continue using it.            |

!!! note "Interpretation of Model Relationships"

    While the quality characteristics and subcharacteristics presented in the table follow the classification defined in **ISO/IEC 25019:2023**, their relationships with product quality characteristics and the examples of stakeholder outcomes are illustrative rather than exhaustive and do not constitute a normative mapping prescribed by the ISO/IEC standards.

A single product quality characteristic may contribute to several stakeholder outcomes. Functional suitability, for example, may contribute to beneficialness by enabling successful purchases, freedom from risk by preventing financial losses caused by incorrect calculations, and acceptability by supporting customer confidence. Conversely, achieving a particular outcome may depend on several product properties. This relationship between product properties and stakeholder outcomes also explains why quality model classifications do not correspond directly to software testing disciplines, since a single testing discipline may address properties and outcomes across both models. Accessibility testing, for example, may examine product properties associated with inclusivity and user assistance while also evaluating whether people with disabilities can achieve their intended goals in representative contexts of use.

!!! warning "Product Quality Does Not Guarantee Quality in Use"

    Satisfying individual product quality requirements does not necessarily establish that the intended stakeholder outcomes have been achieved. An online shopping application may provide correct functionality, satisfactory response times, and accessible interface components without enabling all intended customers to complete their purchases independently and successfully.

Evaluating quality in use may require representative user tasks, stakeholder feedback, observations of actual use, operational data, and risk assessments. Such evidence complements the findings about product properties obtained through software testing, reviews, static analysis, and technical measurements. Building on these complementary approaches, [Software Quality Models and Characteristics: Level 2](../2_level/2_quality_models_and_characteristics.md) examines how to identify and prioritize quality attributes, specify quality requirements, establish quality scenarios, select measurements, define evaluation criteria, and manage trade-offs between quality attributes.
