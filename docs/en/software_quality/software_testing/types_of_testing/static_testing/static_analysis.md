# Static Analysis

## Table of Contents: Static Analysis

- [Static Analysis in Software Testing](#static-analysis-in-software-testing)
- [Types of Static Analysis](#types-of-static-analysis)
- [Static Analysis Tools](#static-analysis-tools)
- [Static Analysis Findings and Reporting](#static-analysis-findings-and-reporting)
- [Benefits of Static Analysis](#benefits-of-static-analysis)
- [Limitations of Static Analysis](#limitations-of-static-analysis)

As discussed in the preceding chapter, reviews allow participants to evaluate work products through human examination, contextual understanding, and professional judgment. However, certain characteristics of source code, models, and other work products can also be evaluated systematically using tools without executing the software. This complementary form of static testing, known as **static analysis**, supports the early identification of potential defects, violations of established rules, and other quality concerns. Its application throughout the software development lifecycle can provide valuable feedback to developers and testers, support improvements to work product quality, and reduce the risk of defects affecting subsequent development and testing activities. To understand how these contributions are achieved, we begin by examining the fundamental principles of static analysis and its role in software testing.

## Static Analysis in Software Testing

As established in the preceding chapter on [Reviews](./reviews.md), software quality can be evaluated without executing the software through the examination of work products produced throughout the software development lifecycle. While reviews primarily rely on human examination, contextual understanding, and professional judgment, certain properties of work products can also be evaluated systematically using specialized analysis tools. **Static analysis** is a form of static testing in which the content, structure, properties, and relationships of work products are examined without executing the software under evaluation. It is typically performed using tools that analyze work products against applicable rules, constraints, standards, or other formally defined properties to identify potential defects and evaluate relevant quality characteristics.

Although static analysis is commonly associated with source code, its application is not limited to executable software. Work products examined through static analysis generally need to contain a structure or formally defined properties against which they can be evaluated. Such work products may include source code, models, configuration files, interface specifications, and documents containing formally structured information **(ISTQB, 2024, Section 3.1.1)**. The properties examined depend on the nature of the work product, the objectives of the evaluation, and the capabilities of the applied analysis techniques and tools. For example, source code may be examined to identify incorrect syntax, unreachable statements, potentially uninitialized variables, and insecure implementation patterns, while structured models may be examined to identify inconsistent relationships, invalid transitions, or violations of established modeling constraints. The following table illustrates different work products that may be examined through static analysis and examples of the potential findings associated with their evaluation.

| Work product              | Examples of potential static analysis findings                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Source code               | Syntax errors, unreachable code, unused variables, potentially unsafe operations, and coding standard violations.               |
| Application design models | Invalid relationships, inconsistent model elements, and violations of formally defined design constraints.                      |
| State transition models   | Unreachable states, invalid transitions, and inconsistencies with defined transition rules.                                     |
| Database definitions      | Invalid schema definitions, inconsistent constraints, and violations of established database design rules.                      |
| API specifications        | Invalid specification structures, unresolved references, missing required properties, and inconsistencies with defined schemas. |
| Configuration files       | Invalid syntax, unsupported configuration properties, missing required settings, and potentially insecure configurations.       |
| Automated test scripts    | Unused variables, unreachable statements, duplicated logic, and violations of established coding standards.                     |
| Structured documentation  | Broken references, invalid markup, spelling errors, and violations of defined documentation rules.                              |

The applicability of static analysis to these work products depends on whether their relevant properties can be represented and examined through the selected analysis techniques. For example, a tool may determine whether an API specification conforms to a formally defined schema, but it may not be able to determine whether the specified interface adequately supports the intended business process. Such evaluation may require human examination and contextual understanding through reviews. Static analysis and reviews can therefore address complementary aspects of the same work product, with each approach contributing information according to its examination capabilities.

To perform such evaluation, static analysis tools interpret the content of work products and, depending on the applied technique, may construct internal representations of their structure and relationships. In the context of source code, these representations may describe relationships between statements, variables, functions, components, and possible execution paths. The tool evaluates the represented information against applicable rules or analysis criteria, which may originate from programming language specifications, coding standards, security guidelines, organizational policies, formally defined constraints, or other relevant sources. Some criteria allow tools to identify direct violations of established rules, while others help identify patterns or conditions that may indicate potential problems and require further examination. The following diagram illustrates the general principle of tool-supported static analysis and the subsequent evaluation of its findings.

```mermaid
flowchart LR
    A["Work product"] --> B["Static analysis tool"]
    C["Analysis rules and criteria"] --> B
    B --> D["Examination of content, structure and relationships"]
    D --> E["Static analysis findings"]
    E --> F["Evaluation of findings"]
    F --> G["Corrective actions or other handling decisions"]
```

Unlike dynamic testing, which evaluates software through execution under specified conditions, static analysis examines the work product itself and reasons about its properties without observing its actual runtime behavior. This distinction influences both the types of problems that can be identified and the evidence available to support their evaluation. For example, static analysis may identify that a particular statement cannot be reached because of the preceding control structure, whereas dynamic testing may demonstrate that an executed discount calculation produces an incorrect result under particular input conditions. The former identifies a structural problem within the implementation, while the latter provides evidence of an observed failure from which the underlying defect may subsequently be determined. The following example illustrates how static analysis, reviews, and dynamic testing can contribute complementary information about the implementation of the online shop discount functionality introduced in the preceding chapter.

!!! example "Applying static analysis to discount calculation code"

    Consider the following simplified JavaScript implementation of a discount calculation function, which calculates a discount for eligible customers whose cart total reaches the minimum qualifying amount.

    ```javascript
    function calculateDiscount(cartTotal, eligible) {
        let discount = 0;

        if (eligible && cartTotal >= 50) {
            const discountRate = 0.10;
            discount = cartTotal * 0.15;
        }

        return discount;
    }
    ```

    The function contains a variable named `discountRate` that is declared and initialized but never used. Instead, the discount is calculated using a separately specified numeric value. A static analysis tool with an applicable unused variable rule, such as the `no-unused-vars` rule provided by ESLint, may identify the following finding without executing the function.

    | Finding               | Explanation                                                                                                    |
    | --------------------- | -------------------------------------------------------------------------------------------------------------- |
    | Unused local variable | The variable `discountRate` is declared and initialized but its value is not used in the discount calculation. |

    Although the unused variable represents a detectable implementation concern, it also draws attention to a potentially more significant problem. The declared discount rate is 10%, while the calculation applies a rate of 15%. If the applicable business requirement specifies a discount rate of 10%, the calculation contains a functional defect. However, a general static analysis tool may not identify this discrepancy as a violation of the business requirement unless the expected discount rate has been represented through an applicable analysis rule or formal specification.

    A review of the implementation against the business requirements may identify the incorrect calculation rule, while dynamic testing may demonstrate that an eligible cart total of €100 produces a discount of €15 instead of the expected €10. In this example, static analysis identifies an unused implementation element, a review can establish the inconsistency between the implementation and the intended business rule, and dynamic testing can provide evidence of the resulting failure during execution.

The results produced through static analysis are commonly referred to as **static analysis findings**. These findings provide information about identified rule violations, potentially defective structures, suspicious implementation patterns, and other conditions requiring consideration. As with findings identified during reviews, a static analysis finding does not necessarily represent a confirmed defect. Some findings may identify definite violations of applicable rules, while others may indicate potential problems whose significance depends on the circumstances under which the software operates or the work product is used. For example, a tool may identify a potentially unsafe operation because it cannot establish whether a particular input condition is prevented by another application component. Further examination may confirm that the operation introduces a defect or establish that the relevant condition cannot occur under the intended application constraints. Confirmed defects can subsequently be managed through the established [Defect Management](../../test_managment/defect_management/defect_management.md) process, while the evaluation and handling of static analysis findings will be examined later in this chapter.

The ability to examine work products systematically without executing the software supports several related objectives of static analysis. These objectives extend beyond identifying implementation defects and include evaluating adherence to established standards, identifying potential risks, improving maintainability, and providing timely feedback throughout development and maintenance.

One of the principal objectives of static analysis is **early defect detection**. Since static analysis does not require the software to be executed, applicable work products can be examined as soon as the information required for their analysis becomes available. Source code may be analyzed while it is being developed, configuration files may be examined before deployment, and formally structured specifications may be evaluated before their corresponding functionality is implemented. Identifying defects at these stages can reduce the likelihood that they propagate into dependent work products or subsequent development activities. For example, detecting an invalid API specification before implementation may prevent inconsistencies between application components, while identifying an unsafe operation in source code may allow the underlying implementation problem to be addressed before it produces an observable failure during dynamic testing.

Early defect detection is closely related to another objective of static analysis, namely **evaluating adherence to standards and established rules**. Organizations may define coding standards, architectural constraints, naming conventions, security guidelines, and other criteria intended to promote consistency and maintainability across work products. Static analysis tools can evaluate supported properties against these criteria and identify conditions such as inconsistent naming conventions, prohibited language constructs, invalid dependencies between application components, or deviations from established implementation practices. However, the extent of this evaluation depends on which requirements and rules are represented within the supported analysis capabilities. The absence of reported violations does not necessarily establish complete adherence to every applicable organizational, technical, or regulatory standard.

Beyond identifying deviations from established rules, static analysis also supports the **identification of potential risks and security vulnerabilities**. Certain implementation patterns, data relationships, and structural properties may indicate conditions that could result in failures, unintended behavior, or security weaknesses. For example, static analysis may identify potentially unsafe handling of externally supplied data, inadequate resource management, possible null reference operations, or insecure configuration settings. Such findings provide information that can support further investigation and corrective actions before the affected software is deployed or exposed to operational conditions. Nevertheless, security concerns that depend on runtime behavior, environmental conditions, external integrations, or business logic may require complementary evaluation through reviews and dynamic testing.

Another important objective is the **evaluation and improvement of maintainability**. Certain structural properties of source code and other work products may influence the effort required to understand, modify, extend, and maintain them throughout the software lifecycle. Static analysis tools may identify duplicated code, excessively complex functions, unnecessary dependencies, unused implementation elements, and other structural characteristics that may indicate maintainability concerns. They may also calculate measurements that provide additional information about the complexity, size, and organization of the evaluated work product. These findings and measurements can support decisions concerning refactoring, simplification, and improvements to implementation practices. However, structural measurements should be interpreted in the context of the work product and its intended purpose, as complexity or other measured characteristics do not necessarily represent defects independently of their circumstances.

The systematic nature of static analysis also supports **continuous and repeatable evaluation** throughout software development and maintenance. Once appropriate analysis rules and tool configurations have been established, the same work products or subsequent versions can be examined repeatedly using consistent evaluation criteria. Static analysis may be performed within an integrated development environment, during local development activities, when changes are submitted for review, or as part of automated continuous integration pipelines. For example, when a developer modifies the discount calculation functionality, an automated static analysis activity may examine the changed source code and report newly introduced violations or potential defects, allowing the developer to investigate and address them close to the development activity that introduced the change. Integrating static analysis into regular development activities rather than performing it exclusively at isolated project milestones supports timely and consistent feedback throughout the development lifecycle **(ISTQB, 2024, Section 3.1)**.

Although these objectives address different aspects of work product quality, they are closely related and may be pursued simultaneously through the same analysis activity. For example, identifying an unnecessarily complex implementation may reveal potential logical problems, violations of established coding guidelines, and opportunities to improve maintainability. The following table summarizes the principal objectives of static analysis and their contributions to software quality.

| Objective                                                      | Contribution to software quality                                                                                          |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Early defect detection                                         | Supports the identification of defects before they propagate into subsequent development and testing activities.          |
| Evaluation of adherence to standards and rules                 | Supports consistency and identifies violations of applicable and analyzable criteria.                                     |
| Identification of potential risks and security vulnerabilities | Provides information about implementation patterns and conditions that may introduce failures or security weaknesses.     |
| Evaluation and improvement of maintainability                  | Identifies structural characteristics that may increase the effort required to understand, modify, and maintain software. |
| Continuous and repeatable evaluation                           | Supports consistent examination of work products and their subsequent versions throughout development and maintenance.    |

The achievement of these objectives depends on which work products and quality concerns are selected for evaluation and whether their relevant properties can be examined through the available analysis capabilities. Static analysis may concentrate on different areas, including source code correctness, structural quality, security vulnerabilities, model consistency, and configuration validity. Understanding these areas helps establish what static analysis is intended to evaluate before considering the specific techniques and tools through which that evaluation is performed. The following section examines the **types of static analysis** and their application to different work products and quality concerns.

## Types of Static Analysis

Static analysis can be applied in different ways depending on what aspects of the code or work product are being evaluated. These types focus on identifying various categories of issues, from basic syntax problems to complex security vulnerabilities.

One common type is **syntax analysis**, which checks whether the code follows the correct language rules. It helps identify issues such as missing symbols, incorrect structure, or invalid statements that would prevent the code from compiling or running correctly.

Another important type is **code quality analysis**. This focuses on maintainability and readability by detecting issues such as duplicated code, overly complex logic, unused variables, and violations of coding standards. Improving these aspects makes the code easier to understand and maintain.

**Control flow analysis** examines how the program executes by analyzing the paths that the code can take. It helps identify unreachable code, infinite loops, and logical inconsistencies in the flow of execution.

**Data flow analysis** focuses on how data moves through the program. It can detect issues such as uninitialized variables, incorrect data usage, and potential data inconsistencies that may lead to runtime errors.

Another critical type is **security analysis**, which identifies potential vulnerabilities in the code. This includes detecting insecure coding patterns, improper input validation, and risks such as injection attacks or unsafe data handling.

Some tools also perform **dependency analysis**, which examines external libraries and components used by the system. This helps identify outdated or vulnerable dependencies that could introduce risks into the application.

Each type of static analysis targets a specific area of the code, and together they provide a more comprehensive evaluation of software quality.

While understanding the different types of analysis is important, static analysis is typically performed using specialized tools that automate these checks.

To see how this is applied in practice, we now look at static analysis tools.

## Static Analysis Tools

Static analysis is typically performed using specialized tools that automatically examine source code and other work products. These tools scan the codebase to detect defects, enforce coding standards, and identify potential security vulnerabilities.

One of the main advantages of static analysis tools is their ability to process large amounts of code quickly and consistently. They provide immediate feedback, allowing developers to detect and fix issues early in the development process.

Modern static analysis tools are often integrated into **development environments**, **version control systems**, and **CI/CD pipelines**, enabling continuous inspection of code whenever changes are introduced.

Different tools focus on different aspects of analysis. Some emphasize **code quality**, identifying issues such as code duplication, complexity, and violations of coding standards. Others focus on **security**, detecting vulnerabilities such as injection risks, improper data handling, or insecure configurations. Many modern tools combine both aspects.

For example, **SonarQube** is widely used for continuous inspection of code quality and security. It detects bugs, code smells, and vulnerabilities, and integrates with CI/CD pipelines to provide ongoing feedback.

**ESLint** is commonly used in JavaScript and TypeScript development to enforce coding standards and identify potential issues. It supports customizable rules and can automatically fix certain problems.

**Pylint** is a tool for Python that analyzes code for errors, enforces coding standards, and highlights potential improvements.

**Bandit** focuses specifically on identifying security vulnerabilities in Python code, helping teams detect risks early in the development process.

In addition to these, modern development environments often use integrated tools such as **GitHub Code Scanning**, **GitLab SAST**, and cloud-based analysis platforms that automatically run static analysis as part of the development workflow.

By using these tools, teams can automate repetitive checks, improve code quality, and ensure consistency across the codebase.

While tools make static analysis efficient and scalable, it is also important to understand the overall value they provide.

To better evaluate their impact, we now look at the benefits of static analysis.

## Static Analysis Findings and Reporting

## Benefits of Static Analysis

Static analysis provides several important benefits that contribute to improving software quality and development efficiency.

One of the main benefits is **early defect detection**. By identifying issues before the code is executed, static analysis helps prevent defects from propagating to later stages, where they are more costly and difficult to fix.

Another key advantage is **improved code quality**. Static analysis tools enforce coding standards and highlight issues such as code duplication, complexity, and poor structure, making the code more maintainable and easier to understand.

Static analysis also enhances **security** by detecting potential vulnerabilities early in the development process. This includes identifying insecure coding patterns, improper input handling, and other risks that could lead to security breaches.

In addition, it provides **fast and consistent feedback**. Automated tools can analyze large codebases quickly and apply the same rules consistently, reducing human error and ensuring uniform quality checks.

Static analysis supports **continuous integration and development practices**. It can be integrated into development pipelines, allowing teams to receive immediate feedback whenever code changes are introduced.

Another benefit is **reduced rework and cost**. Fixing defects early requires less effort compared to resolving issues found during testing or production.

By providing these advantages, static analysis helps teams build more reliable, secure, and maintainable software.

While static analysis offers many benefits, it also has limitations that should be understood to use it effectively.

To gain a balanced view, we now look at the limitations of static analysis.

## Limitations of Static Analysis

While static analysis provides many benefits, it also has limitations that should be considered when using it as part of the testing process.

One limitation is that static analysis cannot detect all types of defects. Because it does not execute the software, it cannot identify issues related to runtime behavior, such as performance problems, incorrect system interactions, or user experience issues.

Another challenge is the presence of **false positives**. Static analysis tools may report issues that are not actual defects, requiring developers to review and validate the findings. This can increase effort if not managed properly.

Static analysis may also produce **false negatives**, where certain defects are not detected. This means that relying solely on static analysis is not sufficient to ensure complete software quality.

In addition, static analysis tools depend on **predefined rules and configurations**. If rules are not properly defined or updated, important issues may be missed or irrelevant warnings may be generated.

Some tools may have **limited context awareness**. They analyze code based on patterns and rules, but may not fully understand application logic or complex system behavior, which can lead to incomplete analysis.

There is also an **initial setup and maintenance effort**. Configuring tools, integrating them into development pipelines, and maintaining rule sets require time and resources.

Because of these limitations, static analysis should be used together with other testing approaches, such as dynamic testing and reviews, to achieve more comprehensive coverage.

By understanding both the strengths and limitations of static analysis, teams can apply it more effectively as part of a balanced quality assurance strategy.
