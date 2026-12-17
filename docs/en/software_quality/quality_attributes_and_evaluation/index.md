# Quality Attributes and Evaluation

## Table of Contents: Introduction

- [Scope of Quality Attributes and Evaluation](#scope-of-quality-attributes-and-evaluation)
- [References](#references)

**Quality attributes** represent properties through which the quality of software can be characterized, while **quality evaluation** concerns determining the extent to which software satisfies established quality expectations. Software quality cannot be adequately characterized by functional correctness alone, since software that provides the required functionality may still be unsuitable for its intended use because of inadequate performance, unreliable operation, insufficient security, or difficulties in use and maintenance. As satisfactory results in one quality area do not necessarily establish satisfactory quality in another, considering individual quality attributes provides a more precise basis for specifying quality expectations and determining what evidence is necessary to evaluate their fulfilment.

The systematic representation of software quality has its foundations in early research by **Barry W. Boehm, John R. Brown, and Myron Lipow (1976)** in *Quantitative Evaluation of Software Quality* and **Jim A. McCall, Paul K. Richards, and Gene F. Walters (1977)** in *Factors in Software Quality*. Their contributions established structured approaches to organizing software quality properties by identifying relationships between broader quality expectations and more specific properties that could provide a foundation for measurement. While these models help identify what should be considered when evaluating software quality, meaningful measurement also requires an understanding of why particular information is needed. **Victor R. Basili, Gianluigi Caldiera, and H. Dieter Rombach (1994)** addressed this consideration through the *Goal Question Metric (GQM)* approach, emphasizing the importance of establishing measurement objectives before selecting the information and metrics needed to address them.

The systematic representation, specification, measurement, and evaluation of software quality were developed further through international standards, particularly the **Systems and Software Quality Requirements and Evaluation (SQuaRE)** series of standards. Together, these historical contributions and international standards provide the theoretical and methodological foundations examined throughout this learning area.

## Scope of Quality Attributes and Evaluation

The scope of quality attributes and evaluation is organized into two complementary areas. **Software quality models and characteristics** examines the representation and application of software quality properties, while **software quality evaluation and testing** focuses on their practical assessment.

```mermaid
flowchart TB
    A["Quality Attributes and Evaluation"]
    A --> B["Software Quality Models and Characteristics"]
    A --> C["Software Quality Evaluation and Testing"]
    C --> D["Compatibility Testing"]
    C --> E["Accessibility Testing"]
    C --> F["Usability Testing"]
    C --> G["Performance Testing"]
    C --> H["Reliability Testing"]
    C --> I["Security Testing"]
    C --> J["Maintainability Testing"]
```

The practical coverage concentrates on the evaluation of selected non-functional quality attributes rather than the complete range of properties represented by software quality models. Achieving the desired level of quality extends beyond evaluation and may require contributions from several disciplines, including software architecture, performance engineering, cybersecurity engineering, and safety engineering. Although these disciplines share knowledge, techniques, and tools with software testing, their responsibilities also encompass the design, implementation, operation, and improvement of software systems.

This learning area builds on the concepts introduced in [Quality Fundamentals](../quality_fundamentals/index.md) and the testing principles, processes, levels, and techniques covered in [Software Testing](../software_testing/index.md). It also relates to [Quality Engineering](../quality_engineering/index.md), which considers how quality expectations can be incorporated into software development and delivery, and [Quality Management](../quality_management/index.md), which addresses quality objectives, organizational measurement practices, and continuous improvement.

Begin with [Software Quality Models and Characteristics](quality_models_and_characteristics/overview.md) before exploring the practical evaluation approaches presented in [Software Quality Evaluation and Testing](quality_evaluation_and_testing/overview.md).

## References

- **Basili, V. R., Caldiera, G., & Rombach, H. D.** (1994). *[Goal Question Metric Paradigm](https://www.cs.umd.edu/~basili/publications/technical/T89.pdf)*. Encyclopedia of Software Engineering, pp. 528–532. John Wiley & Sons.
- **Boehm, B. W., Brown, J. R., & Lipow, M.** (1976). *[Quantitative Evaluation of Software Quality](https://people.dsv.su.se/~joco2917/ft_gateway.101cfm.pdf)*. Proceedings of the Second International Conference on Software Engineering (ICSE), pp. 592–605.
- **IEEE Computer Society.** (2024). *[Guide to the Software Engineering Body of Knowledge (SWEBOK Guide)](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf)*, Version 4.0a. Software Quality knowledge area.
- **International Organization for Standardization and International Electrotechnical Commission (ISO/IEC).** (2024). *[ISO/IEC 25002:2024 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model overview and usage](https://www.iso.org/standard/78175.html)*.
- **McCall, J. A., Richards, P. K., & Walters, G. F.** (1977). *[Factors in Software Quality, Volume I: Concept and Definitions of Software Quality](https://cgi.csc.liv.ac.uk/~comp208/2013/GetTRDoc.pdf)*. Rome Air Development Center, Technical Report RADC-TR-77-369.
