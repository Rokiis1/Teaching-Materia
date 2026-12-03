# Level 1

## Table of Contents: Iterative, Incremental, and Agile Approaches

- [How Iterative, Incremental, and Agile Approaches Organize Work](#how-iterative-incremental-and-agile-approaches-organize-work)
- [Iterative Development](#iterative-development)
- [Incremental Development](#incremental-development)
- [Agile Software Development](#agile-software-development)
- [Comparing Iterative, Incremental, and Agile Approaches](#comparing-iterative-incremental-and-agile-approaches)

**Iterative, Incremental, and Agile Approaches Level 1** explains how development work can be organized through repeated cycles, the gradual addition of functionality, and adaptation based on feedback. It examines **Iterative Development** and how a solution is refined over successive iterations, followed by **Incremental Development** and how functionality is built in increments. It then introduces **Agile Software Development** and its emphasis on collaboration, feedback, and responding to change. Finally, it compares these approaches and explains how they can be used together.

## How Iterative, Incremental, and Agile Approaches Organize Work

**Iterative development** emphasizes refining a solution through repeated cycles, while **incremental development** focuses on extending a product by adding functionality in successive portions. **Agile software development**, on the other hand, provides values and principles that guide how teams organize and adapt their work. Requirements, design, implementation, and testing remain relevant activities, but rather than organizing them primarily around development phases for the entire product, teams can perform and revisit these activities across smaller portions of work.

Although iterative and incremental development can be used independently, Agile teams commonly combine them to support collaboration, frequent delivery of working software, and adaptation based on feedback. The following diagram illustrates how development, testing, and stakeholder feedback can influence subsequent work without prescribing a specific development lifecycle.

```mermaid
flowchart LR
    A["Plan requirements and development activities"] --> B["Develop or refine functionality"]
    B --> C["Test functionality and gather stakeholder feedback"]
    C --> D["Identify corrections, improvements, and new development needs"]
    D --> A
```

Testing contributes to this process by providing information about the quality of newly developed or refined functionality, its effects on the existing product, and any remaining risks. For example, testing may reveal that newly introduced functionality adversely affects previously implemented behavior, requiring corrective work before additional capabilities can be introduced. The following sections examine how each approach organizes development and incorporates such findings, beginning with **Iterative Development**.

## Iterative Development

**Iterative development** organizes development into repeated cycles called **iterations**, through which a team progressively develops and refines a solution. Rather than attempting to establish the complete solution before implementation begins, teams can develop an initial version, evaluate its characteristics, and use the acquired knowledge to guide subsequent refinements. This allows earlier decisions concerning requirements, design, or implementation to be reconsidered as understanding develops. The following diagram illustrates how a solution evolves through successive iterations.

![Iterative development diagram](./assets/images/iterative_development.png)

Each iteration is organized around particular objectives that determine which development activities are required, such as clarifying requirements, revising designs, modifying implementation, and evaluating the resulting solution. These activities may overlap or be revisited within an iteration rather than follow a strictly linear sequence. Testing and stakeholder feedback help identify limitations in the current solution and establish objectives for subsequent iterations, as illustrated in the following example.

!!! example "Refining product search through successive iterations"

    An online shop team develops product search functionality through successive iterations. Rather than attempting to establish an optimal search solution during the initial implementation, the team progressively refines its behavior based on the findings obtained during each iteration.

    | Iteration   | Development objective            | Evaluation findings                                                          |
    | ----------- | -------------------------------- | -----------------------------------------------------------------------------|
    | Iteration 1 | Implement basic product search.  | Search results are returned, but their relevance is insufficient.            |
    | Iteration 2 | Refine the search ranking logic. | Search relevance improves, but response times are too long.                  |
    | Iteration 3 | Optimize search query processing.| Response times improve while the established search relevance is maintained. |

    Throughout these iterations, the primary functionality remains product search, while its behavior and quality characteristics are progressively improved.

Individual iterations do not necessarily introduce additional functionality or result in separate software releases. This emphasis on **progressive refinement through repeated cycles** distinguishes iterative development from **Incremental Development**, examined in the following section, where the primary objective is to extend the capabilities of the product.

## Incremental Development

**Incremental development** organizes development into successive portions of functionality called **increments**. Rather than developing the entire product as a single unit, teams develop and integrate these portions progressively, with each increment extending the capabilities of the existing product, as illustrated in the following diagram.

![Incremental development diagram](./assets/images/incremental_development.png)

The organization of increments depends on factors such as business priorities, functional dependencies, architectural considerations, and the value that individual capabilities provide. Functionality that establishes a foundation for subsequent development may need to be introduced earlier, while other capabilities can be developed independently or added later. Each increment involves the development and testing activities necessary to establish the selected functionality and evaluate its operation within the existing product, as illustrated in the following example.

!!! example "Extending an online shop through successive increments"

    An online shop team organizes development into increments that introduce complementary capabilities. The sequence reflects functional dependencies, as customers need to select products before proceeding to checkout.

    | Increment   | Introduced functionality | Resulting product capabilities                                      |
    | ----------- | ------------------------ | ------------------------------------------------------------------- |
    | Increment 1 | Product catalogue        | Customers can browse and search for products.                       |
    | Increment 2 | Shopping cart            | Customers can browse, select products, and manage their quantities. |
    | Increment 3 | Checkout                 | Customers can browse, select products, and submit orders.           |

    Each increment introduces additional functionality while retaining the capabilities established by preceding increments, progressively transforming the product catalogue into an online shopping solution.

The completion of an increment does not necessarily result in a software release. Depending on product readiness and delivery objectives, teams may release individual increments or combine several increments into a single release. Incremental development can also be combined with iterative development to refine existing functionality as new capabilities are introduced. The following section examines **Agile Software Development** and how its values and principles guide teams in organizing and adapting their work when combining these approaches.

## Agile Software Development

**Agile software development** is an approach guided by the values and principles established in the [Manifesto for Agile Software Development](https://agilemanifesto.org/), published in 2001 and commonly called the **Agile Manifesto**. Although Agile commonly incorporates iterative and incremental development, its defining characteristics concern how teams collaborate, deliver value, and respond to change. The four fundamental values establish relative priorities that guide development decisions.

| Agile value                      | Explanation                                                                                                                                    |
| -------------------------------- | -----------------------------------------------------------------------------------------------------------------------------------------------|
| **Individuals and interactions** | Value individuals and interactions over processes and tools, emphasizing effective communication and collaboration among team members.         |
| **Working software**             | Value working software over comprehensive documentation, emphasizing the delivery of functioning software that addresses customer needs.       |
| **Customer collaboration**       | Value customer collaboration over contract negotiation, encouraging ongoing cooperation to establish and refine a shared understanding.        |
| **Responding to change**         | Value responding to change over following a plan, enabling teams to adapt their work as requirements, priorities, and circumstances evolve.    |

These values do not imply that processes, tools, documentation, contracts, or plans are unnecessary, but that greater importance is placed on the corresponding elements on the left. The [12 principles behind the Agile Manifesto](https://agilemanifesto.org/principles.html) elaborate on how these values can be applied throughout software development. The following table summarizes each principle in its original order.

| Principle                      | Explanation                                                                                                                               |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------|
| **1. Customer satisfaction**   | Prioritize customer satisfaction through the early and continuous delivery of valuable software.                                          |
| **2. Changing requirements**   | Welcome changing requirements, even late in development, to support the customer's competitive advantage.                                 |
| **3. Frequent delivery**       | Deliver working software frequently, with a preference for shorter delivery intervals.                                                    |
| **4. Daily collaboration**     | Encourage business representatives and developers to work together daily throughout the project.                                          |
| **5. Motivated individuals**   | Provide motivated individuals with the environment, support, and trust they need to accomplish their work.                                |
| **6. Direct communication**    | Recognize face-to-face conversation as an effective and efficient method of communicating information within a development team.          |
| **7. Measuring progress**      | Use working software as the primary measure of development progress.                                                                      |
| **8. Sustainable development** | Maintain a sustainable pace that sponsors, developers, and users can continue over the long term.                                         |
| **9. Technical excellence**    | Maintain continuous attention to technical excellence and good design to enhance the ability to adapt.                                    |
| **10. Simplicity**             | Minimize unnecessary work by focusing effort on what is needed.                                                                           |
| **11. Self-organizing teams**  | Recognize that effective architectures, requirements, and designs emerge from self-organizing teams.                                      |
| **12. Regular improvement**    | Reflect regularly on how the team can become more effective and adjust its behavior accordingly.                                          |

Agile values and principles can be applied through different **frameworks, methods, and practices**, such as Scrum, Kanban, and Extreme Programming (XP), which provide mechanisms for organizing work, coordinating responsibilities, and managing priorities. Agile itself does not prescribe a fixed sequence of development activities, mandatory iteration lengths, specific roles, or a particular set of work products. Consequently, using iterations or increments does not by itself make development Agile.

In Agile development, the [Fundamentals of Testing: Whole Team Approach](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#whole-team-approach) is particularly relevant because testing is integrated into ongoing development activities. Testers collaborate with developers and business representatives when clarifying requirements, establishing acceptance criteria, and evaluating working software. This enables testing to contribute to development decisions before and during implementation rather than only after functionality has been developed.

The following section compares **Iterative, Incremental, and Agile Approaches** to clarify their distinct characteristics and complementary roles.

## Comparing Iterative, Incremental, and Agile Approaches

Although **iterative development**, **incremental development**, and **Agile software development** can complement one another, they differ in their primary emphasis and implications for organizing development and testing activities. The following table summarizes these distinctions.

| Aspect                       | Iterative development                         | Incremental development                                                        | Agile software development                                                                     |
| ---------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **Primary emphasis**         | Refining a solution through repeated cycles   | Extending a product by adding functionality in successive portions             | Guiding development through values and principles                                              |
| **Progress**                 | Progressive refinement of the solution        | Progressive extension of product functionality                                 | Working software as the primary measure of progress                                            |
| **Feedback**                 | Informs subsequent refinements                | Influences the selection and development of subsequent increments              | Supports collaboration and adaptation throughout development                                   |
| **Testing**                  | Evaluates refinements and their effects       | Evaluates added functionality and its interactions with existing functionality | Emphasizes timely quality feedback and collaboration throughout development                    |
| **Relationship to releases** | An iteration need not result in a release     | An increment need not be released separately                                   | Encourages frequent delivery of valuable software without prescribing a fixed release schedule |

!!! example "Combining iterative, incremental, and Agile approaches"

    An online shop team may combine all three approaches when developing shopping cart functionality.

    | Approach                    | Application within the online shop project                                                      |
    | --------------------------- | ------------------------------------------------------------------------------------------------|
    | Incremental development     | Introduce shopping cart functionality alongside the existing product catalogue.                 |
    | Iterative development       | Refine how customers update product quantities based on evaluation findings.                    |
    | Agile software development  | Collaborate with stakeholders to evaluate working software and adjust development priorities.   |

    Testing supports these activities by evaluating the newly introduced shopping cart functionality, its integration with the product catalogue, and the effects of subsequent refinements on previously established behavior.

Building on this comparison, [Iterative, Incremental, and Agile Approaches Level 2](../2_level/2_iterative_incremental_agile_approaches.md) examines how testing activities are planned, prepared, performed, and adapted throughout development.
