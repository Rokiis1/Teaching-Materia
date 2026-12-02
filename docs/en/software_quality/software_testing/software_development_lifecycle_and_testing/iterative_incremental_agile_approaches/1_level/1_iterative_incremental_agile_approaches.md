# Level 1

## Table of Contents: Iterative, Incremental, and Agile Approaches

- [How Iterative, Incremental, and Agile Approaches Organize Work](#how-iterative-incremental-and-agile-approaches-organize-work)
- [Iterative Development](#iterative-development)
- [Incremental Development](#incremental-development)
- [Agile Software Development](#agile-software-development)
- [Comparing Iterative, Incremental, and Agile Approaches](#comparing-iterative-incremental-and-agile-approaches)

**Iterative, Incremental, and Agile Approaches Level 1** explains how development work can be organized through repeated cycles, the gradual addition of functionality, and adaptation based on feedback. It examines **Iterative Development** and how a solution is refined over successive iterations, followed by **Incremental Development** and how functionality is built in increments. It then introduces **Agile Software Development** and its emphasis on collaboration, feedback, and responding to change. Finally, it compares these approaches and explains how they can be used together.

## How Iterative, Incremental, and Agile Approaches Organize Work

**Iterative and incremental development** provide ways to organize development through repeated cycles and successive portions of functionality, while **Agile software development** provides values and principles that guide how teams organize and adapt their work. Requirements, design, implementation, and testing remain relevant activities, but rather than organizing them primarily around development phases for the entire product, teams can perform and revisit these activities across smaller portions of work. The organization of this work depends on the objectives of the chosen approach: iterative development emphasizes refining a solution through repeated cycles, whereas incremental development emphasizes extending a product by adding functionality in successive portions.

Although iterative and incremental development can be used independently, Agile teams commonly combine them to support collaboration, frequent delivery of working software, and adaptation based on feedback. Combining these approaches enables teams to evaluate the results of completed work and use what they learn to influence subsequent development decisions. The following diagram illustrates this general feedback pattern rather than prescribing a specific development lifecycle.

```mermaid
flowchart LR
    A["Select and plan work"] --> B["Develop or refine software"]
    B --> C["Evaluate results and gather feedback"]
    C --> D["Adapt subsequent work"]
    D --> A
```

Testing contributes to this feedback by providing information about the quality of newly developed or refined functionality and its effects on the existing product. Together with feedback from stakeholders, this information helps teams determine whether existing functionality requires further refinement or development should progress toward additional capabilities. Understanding how these decisions influence the organization of development requires examining the distinct characteristics of each approach, beginning with **Iterative Development**.

## Iterative Development

**Iterative development** organizes development into repeated cycles called **iterations**, through which a team progressively develops and refines a solution. Rather than attempting to establish the complete solution before implementation begins, teams can develop an initial version, evaluate its characteristics, and use the acquired knowledge to guide subsequent refinements. This allows earlier decisions concerning requirements, design, or implementation to be reconsidered as understanding develops. The following diagram illustrates how a solution evolves through successive iterations.

![Iterative development diagram](./assets/images/iterative_development.png)

Each iteration is organized around particular objectives that determine which development activities are required, such as clarifying requirements, revising designs, modifying implementation, and evaluating the resulting solution. These activities may overlap or be revisited within an iteration rather than following a strictly linear sequence, with testing and stakeholder feedback providing information about the characteristics of the current solution, its limitations, and potential areas for improvement. For example, an online shop team might initially implement a basic product search to establish its essential behavior. After evaluating the initial implementation, the team may identify limitations in the relevance of search results and refine the search logic in a subsequent iteration. Further evaluation may reveal performance limitations, leading to changes in how search queries are processed.

Through this process, each iteration builds upon the knowledge and results of preceding iterations, progressively improving the solution without necessarily introducing additional functionality or resulting in a separate release. This emphasis on **progressive refinement through repeated cycles** distinguishes iterative development from **Incremental Development**, examined in the following section, where the primary objective is to extend the capabilities of the product.

## Incremental Development

**Incremental development** organizes development into successive portions of functionality called **increments**, through which the capabilities of a product are progressively extended. Instead of developing the entire product as a single unit, teams divide its intended functionality into smaller portions that can be developed and integrated progressively. Each increment contributes additional capabilities to the existing product, as illustrated in the following diagram.

![Incremental development diagram](./assets/images/incremental_development.png)

The organization of increments depends on factors such as business priorities, functional dependencies, architectural considerations, and the value that individual capabilities provide. Functionality that establishes a foundation for subsequent development may need to be introduced earlier, while other capabilities can be developed independently or added later. Each increment therefore involves the development and testing activities necessary to establish the selected functionality and evaluate its operation within the existing product. For example, an online shop team might initially develop a product catalogue that enables customers to browse and search for products, followed by a shopping cart that allows customers to select products and manage quantities. A subsequent increment may introduce checkout functionality to support order submission, progressively extending the product from a catalogue into an online shopping solution.

Although each increment extends the capabilities of the product, the decision to release that functionality depends on product readiness and delivery objectives. Teams may release individual increments or combine several increments into a single release, while also applying iterative development to refine existing functionality as new capabilities are introduced. The following section examines **Agile Software Development** and how its values and principles guide teams in organizing and adapting their work when combining these development approaches.

## Agile Software Development

**Agile software development** is an overarching approach to software development that commonly builds upon **iterative and incremental development**, combining progressive refinement with the gradual addition of product capabilities. While iterative and incremental development describe how development work can be structured, Agile provides values and principles that guide how teams organize, perform, and adapt that work. These values and principles are established in the [Manifesto for Agile Software Development](https://agilemanifesto.org/), published in 2001 and commonly called the **Agile Manifesto**, which emphasizes collaboration, the delivery of valuable working software, and responsiveness to change. Its four fundamental values establish priorities that guide development decisions.

| Agile value                      | Explanation                                                                                                                                    |
| -------------------------------- | -----------------------------------------------------------------------------------------------------------------------------------------------|
| **Individuals and interactions** | Value individuals and interactions over processes and tools, emphasizing effective communication and collaboration among team members.         |
| **Working software**             | Value working software over comprehensive documentation, emphasizing the delivery of functioning software that addresses customer needs.       |
| **Customer collaboration**       | Value customer collaboration over contract negotiation, encouraging ongoing cooperation to establish and refine a shared understanding.        |
| **Responding to change**         | Value responding to change over following a plan, enabling teams to adapt their work as requirements, priorities, and circumstances evolve.    |

These values do not imply that processes, tools, documentation, contracts, or plans are unnecessary. Instead, they establish relative priorities that guide teams when making decisions about how to deliver value and adapt their work. The [12 principles behind the Agile Manifesto](https://agilemanifesto.org/principles.html) elaborate on how these values can be applied throughout software development. The following table summarizes each principle in its original order.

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

Unlike a development model that establishes a particular structure for development activities, Agile provides guidance that can be applied through different **frameworks, methods, and practices**, such as Scrum, Kanban, and Extreme Programming (XP). These approaches provide different mechanisms for organizing work, coordinating responsibilities, managing priorities, and incorporating feedback. Agile itself does not prescribe a fixed sequence of development activities, mandatory iteration lengths, specific roles, or a particular set of work products.

For example, an online shop team may apply incremental development by introducing a product catalogue followed by a shopping cart, while using iterative development to refine product search and filtering capabilities. Agile values and principles guide how the team determines which capabilities to develop or refine next, collaborates with stakeholders, evaluates the value of completed work, and adapts its priorities based on customer feedback. In this context, iterative and incremental development provide mechanisms for evolving the product, while Agile guides the decisions and collaborative practices through which that evolution takes place.

Testing supports Agile development by providing timely information about software quality and associated risks throughout development. Rather than treating testing as an isolated responsibility, Agile encourages collaboration among testers, developers, business representatives, and other relevant stakeholders. This supports a **shared responsibility for quality**, helping teams establish a common understanding of expected behavior, identify potential problems early, and evaluate working software as it evolves. Test findings and stakeholder feedback provide complementary perspectives on whether the software meets established expectations and continues to address customer needs, supporting informed decisions about corrections, further refinement, and subsequent development priorities.

Using iterations or increments does not by itself make development Agile, as the way teams collaborate, deliver value, and respond to feedback must also reflect Agile values and principles. The following section compares **Iterative, Incremental, and Agile Approaches** to clarify their distinct characteristics and demonstrate how they can complement one another.

## Comparing Iterative, Incremental, and Agile Approaches

**Iterative development**, **incremental development**, and **Agile software development** have distinct but complementary emphases. Iterative and incremental development describe ways of organizing development work, while Agile provides values and principles that guide how teams approach that work. The following table compares their characteristics.

| Aspect                      | Iterative development                       | Incremental development                                                         | Agile software development                                                                     |
| --------------------------- | ------------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **Primary emphasis**        | Refining a solution through repeated cycles | Adding functionality in successive portions                                     | Guiding development through values and principles                                              |
| **Progress**                | The solution is evaluated and refined       | The product gains additional capabilities                                       | Working software is the primary measure of progress                                            |
| **Feedback**                | Informs further refinement                  | Can influence later increments                                                  | Supports collaboration and adaptation throughout development                                   |
| **Testing**                 | Evaluates refinements and their effects     | Evaluates added capabilities and their interactions with existing functionality | Emphasizes timely quality feedback and collaboration throughout development                    |
| **Relationship to releases**| An iteration need not produce a release     | An increment need not be released separately                                    | Encourages frequent delivery of valuable software without prescribing a fixed release schedule |

A team can combine all three approaches when developing the same product. For example, an online shop team might add a shopping cart as an **increment**, then refine how customers update quantities over several **iterations**. The team may also apply **Agile values and principles** by collaborating with stakeholders, using feedback to adjust priorities, and delivering working software frequently. Testing can evaluate the new cart functionality, its interaction with the product catalogue, and the effects of subsequent refinements.

These approaches are therefore not mutually exclusive, and using iterations or increments does not by itself make development Agile. Building on this comparison, [Iterative, Incremental, and Agile Approaches Level 2](../2_level/2_iterative_incremental_agile_approaches.md) examines how teams plan, prepare, perform, and adapt testing as software evolves, functionality is added, and feedback becomes available.
