# Level 1

## Table of Contents: Software Quality Models and Characteristics

- [Software Quality Models and Their Purpose](#software-quality-models-and-their-purpose)
- [Historical Software Quality Models](#historical-software-quality-models)
- [Development of International Software Quality Standards](#development-of-international-software-quality-standards)
- [Systems and Software Quality Requirements and Evaluation (SQuaRE)](#systems-and-software-quality-requirements-and-evaluation-square)
- [ISO/IEC 25010 Product Quality Model](#isoiec-25010-product-quality-model)
- [ISO/IEC 25019 Quality-in-Use Model](#isoiec-25019-quality-in-use-model)

**Software Quality Models and Characteristics Level 1** focuses on understanding the purpose, development, and structure of software quality models. It begins by examining why these models are needed before exploring historical approaches, the development of international software quality standards, and the contemporary product quality and quality-in-use models defined within the SQuaRE series of standards.

## Software Quality Models and Their Purpose

The need for software quality models arises partly from differences in how stakeholders perceive and communicate quality. Users may describe an application as difficult to use, developers may encounter difficulties when modifying its implementation, and business stakeholders may express concerns about interruptions to its operation. Although these observations concern the same product, they relate to different aspects of its quality. A **software quality model** provides a common framework through which these concerns can be classified, described, and understood by stakeholders with different responsibilities and technical knowledge.

By establishing consistent terminology and classifications, quality models support related activities throughout the software life cycle. During requirements specification, they help identify quality properties relevant to stakeholder needs, which subsequently guide architectural and implementation decisions during software design and development. During testing and evaluation, these properties provide a basis for determining what needs to be examined and relating evaluation findings to the original quality expectations. This continuity also supports quality management by establishing a consistent basis for communicating deficiencies and identifying opportunities for improvement.

A quality model serves as a **reference framework** rather than a predefined set of product requirements or an evaluation method. Although it identifies and defines quality properties, it does not prescribe their relative importance, acceptable levels, or methods of evaluation for a particular product. Both an online shopping application and a medical monitoring system, for example, require dependable operation, but the consequences of operational failures differ considerably. Their reliability requirements and evaluation criteria must therefore reflect their intended purposes, operating conditions, stakeholder needs, and associated risks.

The ways in which quality properties are classified and related differ among quality models. Examining the historical models helps explain these differences and provides the foundation for understanding the classifications adopted by contemporary international standards.

## Historical Software Quality Models

During the 1970s, the growing complexity of software systems increased the need for structured approaches to evaluating quality beyond functional correctness. Building on the early contributions discussed in [Quality Attributes and Evaluation](../../index.md), the **Boehm Quality Model**, introduced by **Boehm et al. (1976)** and developed further in 1978, organizes quality properties into a hierarchy of high-level, intermediate, and primitive characteristics. The **McCall Quality Model**, introduced by **McCall et al. (1977)**, takes a related approach by establishing relationships between quality factors, criteria, and metrics while organizing its factors according to different perspectives of the software product.

During the 1980s, quality classification also became important in requirements specification. The **FURPS model**, developed at Hewlett-Packard and described by **Grady and Caswell (1987)**, provides a classification for organizing functional requirements and other quality expectations. Its name is derived from the initial letters of its five categories, while its later extension, known as **FURPS+**, accommodates additional requirements and constraints concerning design, implementation, interfaces, and physical characteristics. The following table compares the classifications used by these early models.

| Quality model | Category or perspective | Quality factors or selected properties                      |
| ------------- | ----------------------- | ----------------------------------------------------------- |
| Boehm         | As-is utility           | Reliability, efficiency, human engineering                  |
| Boehm         | Maintainability         | Testability, understandability, modifiability               |
| Boehm         | Portability             | Portability                                                 |
| McCall        | Product operation       | Correctness, reliability, efficiency, integrity, usability  |
| McCall        | Product revision        | Maintainability, flexibility, testability                   |
| McCall        | Product transition      | Portability, reusability, interoperability                  |
| FURPS         | Functionality           | Features, capabilities, security                            |
| FURPS         | Usability               | Human factors, consistency, documentation                   |
| FURPS         | Reliability             | Failure frequency, predictability, recoverability           |
| FURPS         | Performance             | Response time, throughput, resource utilization             |
| FURPS         | Supportability          | Testability, adaptability, maintainability, configurability |

Although these models addressed many similar quality concerns, differences in their classifications highlighted the importance of a common terminology for specifying and evaluating software quality. International standardization provided such a foundation through **ISO/IEC 9126:1991**, which established six software quality characteristics known as functionality, reliability, usability, efficiency, maintainability, and portability. This classification was retained and developed further in **ISO/IEC 9126-1:2001**, which distinguished between internal quality, external quality, and quality in use.

The publication of **ISO/IEC 25010:2011** within the SQuaRE series of standards expanded the product quality model from six to eight characteristics by establishing compatibility and security as distinct characteristics, while accessibility received explicit recognition as a subcharacteristic of usability. Alongside the product quality model, the standard defined a more comprehensive quality-in-use model. Further revisions resulted in **ISO/IEC 25010:2023**, which expanded the product quality model to nine characteristics by replacing usability with interaction capability, replacing portability with flexibility, and introducing safety as a distinct characteristic. These changes were accompanied by the introduction or redefinition of several subcharacteristics, including inclusivity, user assistance, scalability, and resistance.

The revisions of 2023 and 2024 also changed the organization of the standards. Whereas the 2011 edition defined product quality and quality in use within a single publication, the revised structure established a separate quality-in-use model in **ISO/IEC 25019:2023** and general guidance on quality models in **ISO/IEC 25002:2024**. These publications form part of the broader SQuaRE framework, which connects quality models with standards addressing quality requirements, measurement, and evaluation.

## Systems and Software Quality Requirements and Evaluation (SQuaRE)

The **Systems and Software Quality Requirements and Evaluation (SQuaRE)** series of standards establishes a common framework for specifying, measuring, and evaluating the quality of systems and software products. Its standards are organized into divisions according to their respective purposes, as reflected in the numbering of the **ISO/IEC 25000** series. The notation *n* represents the final digit of a standard identifier within the corresponding division.

```mermaid
flowchart TB
    A["SQuaRE<br/>ISO/IEC 25000 Series"]
    A --- B["Quality Management<br/>ISO/IEC 2500n"]
    A --- C["Quality Model<br/>ISO/IEC 2501n"]
    A --- D["Quality Measurement<br/>ISO/IEC 2502n"]
    A --- E["Quality Requirements<br/>ISO/IEC 2503n"]
    A --- F["Quality Evaluation<br/>ISO/IEC 2504n"]
    A --- G["Extension<br/>ISO/IEC 25050–25099"]
```

The divisions address complementary aspects of quality specification and evaluation. The Quality Management division provides general guidance on the organization and application of the standards, while the Quality Model division establishes the properties through which quality is described. The Quality Measurement, Quality Requirements, and Quality Evaluation divisions support the specification of quality expectations, the measurement of relevant properties, and the evaluation of results. The Extension division addresses additional quality concerns and specialized applications of the framework.

Within the Quality Model division, **ISO/IEC 25010:2023** defines the product quality model, **ISO/IEC 25012:2008** defines the data quality model, and **ISO/IEC 25019:2023** defines the quality-in-use model. General guidance on the structure and application of quality models is provided by **ISO/IEC 25002:2024**. The product quality and quality-in-use models form the basis of the quality classifications examined in this module.

## Product Quality and Quality-in-Use Models

The product quality model defined in **ISO/IEC 25010:2023** comprises nine characteristics and 40 subcharacteristics applicable to software and other information and communication technology (ICT) products. Building on the hierarchical classification illustrated in the [Software Quality Models and Characteristics Overview](../overview.md), the following table describes the scope of each product quality characteristic.

| Quality characteristic | Description                                                          |
| ---------------------- | -------------------------------------------------------------------- |
| Functional suitability | Provision of functions that satisfy stated and implied needs.        |
| Performance efficiency | Performance in relation to time and resource requirements.           |
| Compatibility          | Ability to coexist and exchange information with other products.     |
| Interaction capability | Ability to support users in accomplishing tasks through interaction. |
| Reliability            | Ability to perform specified functions under specified conditions.   |
| Security               | Protection of information and data against security threats.         |
| Maintainability        | Effectiveness and efficiency with which a product can be modified.   |
| Flexibility            | Ability to adapt to changing requirements and environments.          |
| Safety                 | Ability to avoid unacceptable risks of harm.                         |

Evaluating these product properties does not necessarily establish whether their use produces satisfactory outcomes for all relevant stakeholders. The quality-in-use model defined in **ISO/IEC 25019:2023** addresses this broader evaluation perspective through three characteristics and ten subcharacteristics. Its application requires a specified **context of use**, encompassing the relevant stakeholders, their goals and tasks, available resources, and environmental conditions.

| Quality characteristic | Description                                      | Subcharacteristics                                                                                                              |
| ---------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| Beneficialness         | Benefits obtained through product or system use. | Usability, accessibility, suitability                                                                                           |
| Freedom from risk      | Mitigation of potential harm resulting from use. | Freedom from economic risk, freedom from environmental and societal risk, freedom from health risk, freedom from human life risk|
| Acceptability          | Favourable stakeholder response to adoption.     | Experience, trustworthiness, compliance                                                                                         |

The characteristics defined by the two models do not have a one-to-one correspondence. For example, the usability of an online shopping application may depend on its functional suitability, performance efficiency, interaction capability, and reliability, while its security and reliability may contribute to trustworthiness and freedom from economic risk.

The application of quality models to quality requirements, measurement, and evaluation criteria is explored in [Level 2](../2_level/2_quality_models_and_characteristics.md), while the practical evaluation of individual quality attributes is addressed in [Software Quality Evaluation and Testing](../../quality_evaluation_and_testing/overview.md).
