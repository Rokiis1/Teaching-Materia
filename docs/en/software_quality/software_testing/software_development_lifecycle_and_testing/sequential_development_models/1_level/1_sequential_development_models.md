# Level 1

## Table of Contents: Sequential Development Models

- [How Sequential Development Models Organize Work](#how-sequential-development-models-organize-work)
- [Waterfall Model](#waterfall-model)
- [V-Model](#v-model)
- [Comparing Waterfall and V-Model](#comparing-waterfall-and-v-model)

**Sequential Development Models Level 1** examines how software development is organized into defined phases and how dependencies, phase transitions, and feedback influence progression between them. It introduces the **Waterfall Model** and the **V-Model**, explaining their structures and how each represents the relationship between development and testing. To understand the characteristics of these models, the discussion begins with the principles underlying sequential development.

## How Sequential Development Models Organize Work

**Sequential development models** organize the software development process into defined phases with a planned progression between them. Each phase has particular objectives, activities, and expected work products that provide a foundation for subsequent phases. For example, requirements guide system design, while design specifications guide implementation. These relationships establish **dependencies between development phases**, making it important to evaluate whether the objectives of a preceding phase have been sufficiently achieved before proceeding. Such evaluations occur at **phase transitions** and may be organized as **phase gates**, with their formality depending on organizational practices and project requirements. The following diagram illustrates the planned progression between selected development phases and the possibility of revisiting earlier work.

```mermaid
flowchart LR
    A["Requirements"] --> B["Review and assess readiness"]
    B --> C["Design"]
    C --> D["Review and assess readiness"]
    D --> E["Implementation"]
    C -. Feedback and revision .-> A
    E -. Feedback and revision .-> C
```

Although sequential development models emphasize planned progression, they do not necessarily require all individual activities to follow a strictly linear order. **Feedback and revision** remain possible when new information or identified problems challenge earlier decisions. For example, a technical limitation discovered during implementation may require changes to the system design and its dependent work products, with the extent of the resulting rework depending on how much subsequent development has already taken place. Testing contributes to this feedback by identifying potential problems in development work products and discrepancies between the expected and actual behavior of the implemented software.

The organization of development into defined phases provides a structured basis for coordinating responsibilities, deliverables, and milestones. Individual sequential development models differ in how they represent these phases and their relationships with testing activities. The following sections examine two commonly recognized approaches, beginning with the **Waterfall Model** and continuing with the **V-Model**.

## Waterfall Model

The **Waterfall Model** represents software development as a predominantly linear progression through defined phases. In its simplified representation, each phase is completed before the next begins, progressing from requirements and design through implementation, testing, deployment, and maintenance. The following diagram illustrates this organization through six common SDLC activities.

![Waterfall Model diagram](./assets/images/waterfall_model.png)

A characteristic of the traditional Waterfall representation is that **testing appears as a dedicated phase following implementation**. However, the position of this phase does not prevent reviews and test preparation from taking place during earlier development phases. A potential limitation arises when the main system testing activities occur after implementation, as feedback about the behavior of the integrated software may become available relatively late in development. Defects originating from earlier requirements or design decisions may therefore require substantial revisions to previously established work products.

Waterfall may be suitable for projects in which requirements are relatively stable and well understood, allowing development activities to be planned around clearly defined deliverables and milestones. However, its traditional representation does not explicitly identify how individual development work products relate to different test levels. These relationships are made more explicit in the **V-Model**, which is examined in the following section.

## V-Model

The **V-Model** is a sequential development model that explicitly relates development activities to corresponding test levels. It is commonly represented by the letter V, with requirements and design activities descending along the left side, implementation at the bottom, and levels of dynamic testing ascending along the right side.

![V-Model diagram](./assets/images/v_model.png)

The dashed connections across the V illustrate how development work products provide a **test basis** for corresponding test levels. Stakeholder requirements provide a basis for acceptance testing, while system specifications support system testing. Architecture and interface specifications help guide integration testing, and detailed component designs can support component testing. Although these relationships are not exclusive, as a test level may draw upon several development work products, their explicit representation emphasizes early test planning and design while supporting **traceability** between development work products and corresponding tests. The position of the test levels on the right side of the V represents the execution of dynamic tests when the relevant test objects become available rather than the point at which all testing activities begin.

The V-Model is also commonly associated with **verification and validation**, as discussed in [Fundamentals of Software Quality on Verification and Validation](../../../quality_fundamentals/fundamentals_of_software_quality/fundamentals_of_software_quality.md). Although the left and right sides of the V are sometimes associated with verification and validation respectively, these concepts are not exclusive to either side. Reviews and dynamic tests can contribute to verification, while validation can also involve evaluating requirements and other development work products against stakeholder needs.

The explicit representation of relationships between development work products and test levels is a distinguishing characteristic of the V-Model. The following section compares this representation with the traditional organization of development and testing in the Waterfall Model.

## Comparing Waterfall and V-Model

The principal distinction between the **Waterfall Model** and the **V-Model** lies in how they represent the relationship between development and testing. The following table compares their characteristics with respect to development progression, testing organization, early testing, and traceability.

| Aspect                      | Waterfall Model                                                                                     | V-Model                                                                                               |
| --------------------------- | ----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| **Development progression** | Represents development as a predominantly linear sequence of phases.                                | Represents development activities and test levels through a V-shaped structure.                       |
| **Testing organization**    | Commonly represents testing as a dedicated phase following implementation.                          | Explicitly associates development activities and their work products with corresponding test levels.  |
| **Early testing**           | Early testing activities are possible but are not explicitly represented in the traditional model.  | Emphasizes test planning and design alongside the corresponding development activities.               |
| **Traceability**            | Relationships between development work products and tests can be established.                       | Makes relationships that support traceability more explicit through connections across the V.         |

These differences concern how the models represent development and testing rather than prescribing entirely different testing practices. Neither model inherently guarantees better software quality, as the effectiveness of testing depends on how activities are organized and performed within the project context. The practical application of testing within these models is examined in [Sequential Development Models Level 2](../2_level/2_sequential_development_models.md), covering test planning, analysis, design, preparation, execution, feedback, and completion.
