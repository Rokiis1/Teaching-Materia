# Quality Attributes and Evaluation

## Table of Contents: Introduction

- [Scope of Quality Attributes and Evaluation](#scope-of-quality-attributes-and-evaluation)
- [References](#references)

**Quality attributes and evaluation** concern the properties through which software quality can be described, measured, and assessed. Software quality depends not only on whether the software provides the required functionality but also on how efficiently and reliably it operates, how effectively it protects information, and how easily it can be used and maintained. Considering these properties individually provides a more precise basis for determining whether a software product satisfies stakeholder needs.

The systematic description of software quality has its foundations in early research by **Barry W. Boehm, John R. Brown, and Myron Lipow (1976)** in *Quantitative Evaluation of Software Quality* and **Jim A. McCall, Paul K. Richards, and Gene F. Walters (1977)** in *Factors in Software Quality*. Their contributions established structured approaches to representing software quality as a combination of related properties rather than a single measure of correctness.

While quality models help identify the properties that should be considered, evaluating those properties requires meaningful measurement objectives and appropriate evidence. **Victor R. Basili, Gianluigi Caldiera, and H. Dieter Rombach (1994)** described the *Goal Question Metric (GQM)* approach, which connects measurement goals with questions that clarify what needs to be understood and metrics that provide the information needed to answer those questions. This approach emphasizes the importance of selecting measurements according to their intended purpose.

The systematic representation and evaluation of software quality were developed further through international standards, particularly the **Systems and Software Quality Requirements and Evaluation (SQuaRE)** series of standards. These standards establish a common foundation for describing product quality and quality in use, specifying quality requirements, selecting appropriate measurements, and conducting quality evaluations.

Building on [Quality Fundamentals](../quality_fundamentals/index.md) and [Software Testing](../software_testing/index.md), this area connects the theoretical foundations and application of software quality models with the practical evaluation of selected non-functional quality attributes.

## Scope of Quality Attributes and Evaluation

The scope of quality attributes and evaluation is organized into two closely related areas. Understanding and applying software quality models provides the foundation for determining what should be evaluated, while software quality evaluation and testing address how evidence can be obtained and assessed. The following diagram illustrates the organization of these subjects.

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

The study of **software quality models and characteristics** begins with the historical development, structure, and classification of quality models, including those defined within the SQuaRE series of standards. Understanding the characteristics and subcharacteristics represented by these models provides the foundation for their application in specifying quality requirements, establishing measurements and evaluation criteria, and managing relationships and trade-offs between quality attributes according to stakeholder needs, operating conditions, technical constraints, and associated risks.

The practical evaluation of software quality involves selecting appropriate methods, techniques, and tools according to the properties being assessed. **Compatibility testing** examines whether software operates correctly across supported environments and interacts with other products, while **accessibility testing** considers whether people with disabilities can access and use the software and **usability testing** examines how effectively, efficiently, and satisfactorily intended users can achieve their goals.

**Performance testing** examines software responsiveness, resource utilization, and capacity under different operating conditions, while **reliability testing** considers consistent operation, availability, fault tolerance, and recovery from failures. **Security testing** evaluates security requirements and controls while identifying potential vulnerabilities, whereas **maintainability evaluation** considers how effectively and efficiently software can be analyzed, modified, and tested following changes.

Achieving the desired level of quality extends beyond evaluation and may require contributions from several disciplines, including software architecture, performance engineering, cybersecurity engineering, and safety engineering. Although these disciplines share knowledge, techniques, and tools with software testing, their responsibilities also encompass the design, implementation, operation, and improvement of software systems. The practical coverage presented here focuses on evaluation through software testing and complementary assessment activities, including reviews, static analysis, and measurement.

The evaluation of individual quality attributes draws on the general testing principles, processes, levels, and techniques covered in [Software Testing](../software_testing/index.md). It also relates to [Quality Engineering](../quality_engineering/index.md), which considers how quality expectations can be incorporated into software development and delivery, and [Quality Management](../quality_management/index.md), which addresses quality objectives, organizational measurement practices, and continuous improvement.

Begin with [Software Quality Models and Characteristics](quality_models_and_characteristics/overview.md) to understand the foundations and application of quality models before exploring the practical approaches presented in [Software Quality Evaluation and Testing](quality_evaluation_and_testing/overview.md).

## References

- **Basili, V. R., Caldiera, G., & Rombach, H. D.** (1994). *[Goal Question Metric Paradigm](https://www.cs.umd.edu/~basili/publications/technical/T89.pdf)*. Encyclopedia of Software Engineering, pp. 528–532. John Wiley & Sons.
- **Boehm, B. W., Brown, J. R., & Lipow, M.** (1976). *[Quantitative Evaluation of Software Quality](https://people.dsv.su.se/~joco2917/ft_gateway.101cfm.pdf)*. Proceedings of the Second International Conference on Software Engineering (ICSE), pp. 592–605.
- **IEEE Computer Society.** (2024). *[Guide to the Software Engineering Body of Knowledge (SWEBOK Guide)](https://ieeecs-media.computer.org/media/education/swebok/swebok-v4.pdf)*, Version 4.0a. Software Quality knowledge area.
- **International Organization for Standardization and International Electrotechnical Commission (ISO/IEC).** (2024). *[ISO/IEC 25002:2024 — Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Quality model overview and usage](https://www.iso.org/standard/78175.html)*.
- **ISO 25000 Portal.** (n.d.). *[ISO/IEC 25010 — Product Quality Model](https://iso25000.com/index.php/en/iso-25000-portal/22-english/iso-iec-25010)*.
- **McCall, J. A., Richards, P. K., & Walters, G. F.** (1977). *[Factors in Software Quality, Volume I: Concept and Definitions of Software Quality](https://cgi.csc.liv.ac.uk/~comp208/2013/GetTRDoc.pdf)*. Rome Air Development Center, Technical Report RADC-TR-77-369.
