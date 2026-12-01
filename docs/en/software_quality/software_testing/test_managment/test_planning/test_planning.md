# Test Planning

## Table of Contents: Test Planning

- [Test Planning and Test Plans](#test-planning-and-test-plans)
- [Test Scope and Objectives](#test-scope-and-objectives)
- [Testing Roles and Responsibilities](#testing-roles-and-responsibilities)
- [Test Environment and Resource Planning](#test-environment-and-resource-planning)
- [Test Estimation](#test-estimation)
- [Test Scheduling](#test-scheduling)
- [Test Prioritization](#test-prioritization)
- [Entry and Exit Criteria](#entry-and-exit-criteria)

Establishing a test strategy and understanding the risks associated with an application provide a foundation for testing, but these considerations must be translated into activities that can be performed within the circumstances of a particular project. Available resources, technical dependencies, project constraints, and changing circumstances influence how the testing effort can be organized. **Test planning** provides a structured means of addressing these practical considerations. We begin by examining test planning as an activity and the test plan as its resulting work product.

## Test Planning and Test Plans

**Test planning** is the activity of defining how testing will be organized and carried out to achieve its objectives. As introduced in [Fundamentals of Testing Level 1: Test Process and Activities](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities), it is one of the main activities within the test process. Planning involves determining what needs to be tested, which testing activities should be performed, who will be responsible for them, and what resources, environments, and timeframes are required. It also establishes the conditions for starting and completing testing activities and the arrangements for monitoring, reporting, and coordination.

While **test planning is an activity**, a **test plan is a work product** that documents the resulting decisions and provides a reference for managing the testing effort **(ISTQB, 2024, Section 5.1.1)**. As discussed in [Fundamentals of Testing Level 1: Testware and Deliverables](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#testware-and-deliverables), a test plan is a form of testware and may also be a deliverable when required by stakeholders. Depending on the context, it may cover an entire project, a particular test level, a release, or an iteration and may be maintained as a formal document or through appropriate project and test management tools.

The decisions made during test planning build on information established through other test management activities. As discussed in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md), the test strategy provides guiding principles and general direction, while the test approach determines how testing objectives will be addressed through selected testing activities. [Risk Management](../risk_management/risk_management.md) identifies and evaluates potential product failures and project circumstances that may influence these decisions. Together, these areas provide inputs for establishing the practical arrangements of a particular testing effort. The following table illustrates their complementary contributions using examples from an online shop.

| Area            | Purpose                                                                                   | Online shop example                                                                                                                  |
|-----------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Test strategy   | Establish guiding principles and general direction for testing.                           | Concentrate testing effort on significant product risks and automate suitable repeatable regression tests.                           |
| Test approach   | Determine how testing objectives will be addressed through selected testing activities.   | Combine component testing of discount calculation rules with integration and system testing of payment processing.                   |
| Risk management | Identify, assess, and address risks that may affect product quality or project objectives.| Assess the risk of duplicate charges and the potential unavailability of the external payment test environment.                      |
| Test planning   | Establish practical arrangements for performing and coordinating testing activities.      | Assign responsibilities, estimate testing effort, arrange access to payment test environments, and schedule the selected tests.      |
| Test plan       | Document and maintain the decisions established through test planning.                    | Record the agreed scope, selected activities, responsibilities, resources, schedule, and completion criteria for an upcoming release.|

The relationships illustrated in the preceding table do not represent independent activities performed in a fixed sequence. For example, test planning may reveal resource limitations that require adjustments to the selected test approach or identify previously unrecognized project risks. Similarly, changes in risk assessments may require the team to revise its testing scope, priorities, or resource allocation. These interdependencies make test planning an iterative activity in which previously established decisions are reviewed and adjusted as necessary. The following diagram illustrates how strategic direction, risk information, and project circumstances contribute to test planning and how the resulting test plan supports the organization and ongoing review of testing activities.

```mermaid
flowchart LR
    A[Test Strategy and Approach]
    B[Risk Management]
    C[Project Context and Constraints]

    A --> D["Test Planning<br/>(Activity)"]
    B --> D
    C --> D

    D -->|Documents decisions| E["Test Plan<br/>(Work Product)"]

    E --> F[Perform and Coordinate Testing Activities]
    F --> G[Review Progress, Results and Changes]
    G --> H{Planning Decisions Require Adjustment?}

    H -->|Yes| D
    H -->|No| F
```

The planning decisions represented in the diagram are documented in a test plan whose contents depend on the project's size, complexity, development approach, identified risks, and documentation requirements. Common elements include **test scope and objectives**, the **test approach**, **roles and responsibilities**, **test environments and resources**, **effort estimates**, **test priorities and schedules**, and **entry and exit criteria**. The plan may also document assumptions, constraints, dependencies, expected deliverables, and arrangements for monitoring, reporting, and coordinating testing activities. Where relevant information is already maintained in other work products, the test plan may reference those work products rather than duplicating their contents. The following example illustrates how these elements can be established for a particular release by applying information from the existing test strategy and risk management activities.

!!! example "Test planning for an online shop release"

    An online shop is preparing a release that introduces changes to discount calculations and integration with an external payment service. The existing test strategy establishes that testing effort should reflect assessed product risks and that suitable regression tests should be automated where practical. During risk management, the team identifies potential failures involving incorrect discount calculations and uncertain payment outcomes, together with a project risk concerning the availability of the external payment test environment. Taking these risks and strategic principles into consideration, the team establishes the following planning decisions for the release.

    | Planning element               | Planning decision                                                                                                                                    |
    |--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Test scope                     | Include modified discount calculations, payment processing, and affected checkout functionality.                                                     |
    | Test objectives                | Evaluate calculation correctness, payment recovery behavior, and the consistency of transaction and order statuses.                                  |
    | Test approach                  | Perform selected component, integration, and system tests, combining manual and automated execution where appropriate.                               |
    | Responsibilities               | Assign component testing to developers and coordinate integration and system testing among the relevant team members.                                |
    | Environments and resources     | Arrange suitable application builds, customer and order data, payment simulation capabilities, and access to the external payment test environment.  |
    | Effort and resource allocation | Estimate the effort required for test preparation, execution, defect investigation, confirmation testing, and regression testing.                    |
    | Priorities and scheduling      | Give appropriate attention to significant payment and discount risks while accounting for execution prerequisites and resource availability.         |
    | Entry and exit criteria        | Establish the conditions required to begin testing and the criteria used to evaluate whether the agreed completion requirements have been satisfied. |
    | Monitoring and communication   | Establish how testing progress, discovered defects, blockers, and remaining risks will be communicated to relevant stakeholders.                     |

    These decisions are documented in the test plan, which may also reference the existing test strategy, risk register, and other relevant testing work products. If the external payment test environment becomes unavailable, the team uses this information to review the affected planning decisions and determine which activities can proceed under the changed circumstances. Some testing activities may continue using simulated payment responses, while tests requiring interaction with the actual external service may need to be rescheduled. The test plan is subsequently updated to reflect the revised arrangements and any limitations in the expected testing evidence.

As illustrated in the preceding example, test planning is a continuous activity rather than an activity performed only before test execution begins. Changes in requirements, application functionality, risk assessments, resource availability, and testing results may require previously established decisions to be reconsidered. The level of planning detail may also vary throughout the development lifecycle, with a project-level test plan establishing broader arrangements and planning for individual iterations or releases defining more specific activities, responsibilities, and schedules. Although a test plan cannot guarantee that every defect will be discovered or that all planned activities will be completed as originally intended, it provides a shared reference for coordinating testing, evaluating progress, and communicating significant changes. Establishing these arrangements begins with a clear understanding of what the testing effort will include and what it is expected to achieve. The following section examines **test scope and objectives**, which define the boundaries and intended outcomes of the planned testing effort.

## Test Scope and Objectives

Establishing practical arrangements for testing begins with determining what the testing effort will include and what it is expected to achieve. **Test scope** and **test objectives** establish these boundaries and intended outcomes, providing a foundation for determining an appropriate test approach, identifying required resources, and evaluating the resulting testing evidence.

**Test scope** identifies the application features, components, behaviors, interactions, and other aspects of software quality included in a particular testing effort. As introduced in [Fundamentals of Testing Level 1: System Under Test (SUT)](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#system-under-test-sut), testing requires establishing boundaries around the software and its relevant interactions. Depending on the testing objectives, scope may also specify the test levels, test types, quality characteristics, supported configurations, and external integrations to be covered. Since not every possible condition can be examined, establishing these boundaries requires decisions about which areas of the application need testing attention and to what extent. As discussed in [Risk Management](../risk_management/risk_management.md), assessed product risks provide an important foundation for making these decisions, alongside requirements, application changes, applicable obligations, technical dependencies, and available resources. The following table illustrates how these considerations may influence the test scope for an online shop.

| Consideration                        | Influence on test scope                                                                                       | Online shop example                                                                                                      |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Product risks                        | Identify potential failures and consequences that require testing attention.                                  | Include payment recovery scenarios because uncertain payment outcomes may result in duplicate charges.                   |
| Requirements and acceptance criteria | Establish the specified functionality and quality characteristics that need to be evaluated.                  | Include supported discount eligibility and calculation rules.                                                            |
| Application changes                  | Identify new, modified, and potentially affected functionality.                                               | Include modified discount calculations and their effects on checkout totals.                                             |
| Technical dependencies               | Identify relevant interactions between components, systems, and external services.                            | Include interactions between payment processing and order management.                                                    |
| Previous defects and incidents       | Identify areas that may require additional examination or regression testing.                                 | Include regression tests for previously reported incorrect order statuses.                                               |
| Applicable obligations               | Identify mandatory testing requirements arising from contractual, regulatory, or organizational requirements. | Include applicable checks concerning the protection of customer and payment information.                                 |
| Project constraints                  | Determine what testing can feasibly be performed and identify associated limitations.                         | Document integration testing limitations if access to the external payment test environment cannot be obtained.          |

These considerations are closely related and should be evaluated together. For example, a change to discount calculation rules may require testing not only the modified calculation logic but also existing checkout and payment functionality that consumes the calculated order total. Similarly, project constraints may affect the feasibility of the planned testing scope without removing the underlying product risks or the need to communicate limitations in the available testing evidence. To make the resulting boundaries explicit, the test scope is commonly expressed through **in-scope** and **out-of-scope** items, distinguishing what is included in the current testing effort from what is excluded. Exclusions may concern functionality planned for a later release, unaffected application areas, unsupported configurations, or testing activities assigned to another team. The test plan should clarify the reasons for significant exclusions and, where appropriate, identify whether excluded items will be addressed through separate testing activities or remain untested. The following example illustrates how these boundaries can be established and justified for a particular release.

!!! example "Defining the test scope for an online shop release"

    An online shop is preparing a release that introduces changes to discount calculations and integration with an external payment service. Using the identified product risks, specified requirements, and information about affected functionality, the team establishes the boundaries of the planned testing effort.

    | Application area or testing activity                          | Scope                      | Justification                                                                                                                           |
    |---------------------------------------------------------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
    | Discount eligibility and calculation rules                    | In scope                   | The calculation rules have been modified and may affect order totals.                                                                   |
    | Shopping cart and checkout totals                             | In scope                   | These areas consume the results of discount calculations and may be affected by the changes.                                            |
    | Payment processing and recovery behavior                      | In scope                   | Changes to the external payment integration introduce risks associated with uncertain payment outcomes.                                 |
    | Payment and order status consistency                          | In scope                   | Incorrect handling of payment outcomes may result in inconsistent transaction and order information.                                    |
    | Selected regression tests for existing checkout functionality | In scope                   | Existing functionality may be affected indirectly by the implemented changes.                                                           |
    | Customer profile display preferences                          | In scope, limited coverage | The functionality remains unchanged and is associated with a Low product risk, but selected regression checks are retained.             |
    | Product recommendation functionality                          | Out of scope               | The functionality is planned for a later release and is not included in the current application changes.                                |
    | Comprehensive performance testing of the product catalogue    | Out of scope               | This activity is covered by a separate performance testing effort, and no relevant impact from the current changes has been identified. |

    The established scope reflects both the significance of identified risks and the relationship between modified and existing application functionality. Although customer profile display preferences receive limited testing attention, they are not automatically excluded because of their Low risk level. Similarly, excluding comprehensive performance testing from this particular effort does not mean that performance is considered unimportant.

Clearly documenting the scope boundaries and their justification, as illustrated in the preceding example, helps manage **scope creep**, which occurs when additional work is introduced beyond the agreed scope without appropriate review and adjustment of planning decisions. This does not mean that the established scope must remain unchanged throughout the testing effort. New requirements, previously unidentified risks, discovered defects, or unexpected dependencies may require its revision. Such changes should be evaluated for their effects on testing objectives, required effort, resources, schedules, and remaining risks before the relevant planning decisions are updated.

While test scope establishes what will be tested, **test objectives** describe what testing aims to accomplish. As discussed in [Test Objectives](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-objectives), testing may seek to evaluate work products, identify defects, achieve specified coverage, reduce product risks, and provide information about software quality. During test planning, these broader purposes are translated into objectives relevant to the particular application, release, or testing effort. To guide the selection of testing activities and the evaluation of their results, these objectives should be sufficiently clear and assessable. For example, an objective to evaluate payment processing is relatively broad and may not provide enough direction for determining which payment conditions require examination. A more specific objective may be to evaluate whether the application prevents duplicate charges and maintains consistent order statuses when payment responses are lost. Such an objective establishes a clearer relationship between the identified product risk and the evidence that testing is intended to provide. The following example demonstrates how specific test objectives can be established for the application areas included in the previously defined test scope.

!!! example "Establishing test objectives for an online shop release"

    Based on the established test scope and the product risks recorded in the risk register, the team defines objectives that guide the selection and preparation of testing activities.

    | Objective ID | Related application area        | Related risk | Test objective                                                                                                              |
    |--------------|---------------------------------|--------------|-----------------------------------------------------------------------------------------------------------------------------|
    | OBJ-01       | Discount calculations           | R-02         | Evaluate whether discount eligibility and calculation rules produce the specified results under relevant input conditions.  |
    | OBJ-02       | Shopping cart and checkout      | R-02         | Evaluate whether accepted discounts are correctly reflected in shopping cart and checkout totals.                           |
    | OBJ-03       | Payment processing              | R-01         | Evaluate whether the application prevents duplicate charges when payment outcomes are uncertain.                            |
    | OBJ-04       | Payment and order processing    | R-01         | Evaluate whether payment and order statuses remain consistent during payment recovery.                                      |
    | OBJ-05       | Existing checkout functionality | R-01, R-02   | Evaluate whether existing checkout functionality affected by payment and discount changes continues to behave as specified. |
    | OBJ-06       | Customer profile                | R-03         | Evaluate whether saved profile display preferences are retained and displayed correctly.                                    |

    These objectives provide a foundation for selecting relevant test conditions, scenarios, test cases, and other testing activities. Their association with identified product risks helps the team understand why particular areas require testing attention and reconsider the selected activities if risk assessments change. However, test objectives are not limited to those associated with individual risk register entries, as they may also arise directly from requirements, applicable obligations, or other testing needs.

Once the test scope and objectives have been established, the team needs to determine how the intended outcomes will be achieved and evaluated. The **test approach** addresses the former by establishing how testing will be performed through selected testing activities, while **exit criteria** establish the conditions used to evaluate whether agreed completion requirements have been satisfied. Although these planning elements serve distinct purposes, they collectively connect the boundaries and intended outcomes of testing with its execution and subsequent evaluation. The following diagram illustrates these relationships.

```mermaid
flowchart LR
    A["Requirements, Product Risks<br/>and Project Context"]

    A --> B["Test Scope<br/>What will be tested?"]
    A --> C["Test Objectives<br/>What should testing achieve?"]

    B --> D["Test Approach<br/>How will testing be performed?"]
    C --> D

    C --> E["Exit Criteria<br/>What conditions indicate completion?"]

    D --> F[Testing Activities]
    F --> G[Testing Evidence]

    G --> H[Evaluate Testing Outcomes]
    E --> H
```

The relationships illustrated in the diagram do not represent a mandatory sequence of planning activities. Scope, objectives, approach, and exit criteria may be established and refined together as the team obtains additional information about the application, identified risks, and project constraints. To demonstrate how these complementary planning elements serve different purposes within the same testing effort, the following table uses payment processing as an example.

| Planning element | Payment processing example                                                                                                                            |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Test scope       | Payment processing, recovery behavior, and related order statuses.                                                                                    |
| Test objective   | Evaluate whether duplicate charges are prevented when payment outcomes are uncertain.                                                                 |
| Test approach    | Combine component testing of recovery decision rules with integration testing of payment interactions and selected system tests of checkout behavior. |
| Exit criterion   | All designated critical payment recovery tests have been executed and passed, with no known unresolved critical payment recovery defects.             |

Although the exit criterion in the preceding example supports the evaluation of the corresponding test objective, satisfying it does not necessarily establish that every possible failure has been examined or that the associated product risk has been eliminated. We will discuss the establishment and evaluation of these conditions in [Entry and Exit Criteria](#entry-and-exit-criteria).

Having established the boundaries and intended outcomes of the testing effort, the team must also determine who will be responsible for carrying out the associated activities and how their work will be coordinated. The following section examines **testing roles and responsibilities** and how testing-related work is organized and assigned within a project.

## Testing Roles and Responsibilities

Once the test scope and objectives have been established, the team needs to determine how the associated testing activities will be organized among project participants. **Testing roles and responsibilities** establish who will coordinate testing, perform individual activities, provide technical support, review testing outcomes, and participate in decisions concerning the testing effort. Organizing these responsibilities also involves establishing decision authority, assigning specific activities, coordinating dependencies and handovers, and defining communication, conflict resolution, and escalation arrangements. The following diagram illustrates the main considerations involved in organizing testing responsibilities.

```mermaid
flowchart TD
    A["Organizing testing responsibilities"]
    subgraph S1[" "]
        direction LR
        B["Testing roles and responsibilities"]
        C["Test governance"]
        D["Activity assignments"]
    end
    subgraph S2[" "]
        direction LR
        E["Test coordination and handovers"]
        F["Communication responsibilities and methods"]
        G["Conflict resolution and escalation arrangements"]
    end
    A --> S1
    A --> S2
    style S1 fill:none,stroke:none
    style S2 fill:none,stroke:none
```

Within these organizational arrangements, a distinction is commonly made between **test management responsibilities**, which focus on planning, organizing, monitoring, and controlling testing, and **testing responsibilities**, which focus on test analysis, design, implementation, execution, and evaluation **(ISTQB, 2024, Section 1.4.3)**. Fulfilling these responsibilities also requires collaboration with participants whose primary responsibilities may concern development, requirements, infrastructure, or product decisions. The following table summarizes common roles and their respective contributions to the testing effort.

| Role                               | Common testing-related responsibilities                                                                                                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Test Manager / Test Lead           | Plans and coordinates testing, establishes resource requirements, monitors progress and risks, and communicates testing status and limitations.                                               |
| Tester                             | Analyzes the test basis, identifies test conditions, designs and implements tests, prepares test data, executes tests, evaluates results, and reports defects.                                |
| Developer                          | Performs component and component integration testing, investigates reported defects, implements corrections, and supports technical testing activities.                                       |
| Test Automation Engineer           | Develops and maintains automated tests, supporting frameworks, and mechanisms for repeatable test execution and result collection.                                                            |
| Business Analyst                   | Clarifies requirements, acceptance criteria, calculation rules, and expected application behavior.                                                                                            |
| Product Owner                      | Clarifies product objectives and priorities, supports decisions concerning testing scope, and participates in the evaluation of product risks and acceptance requirements.                    |
| Infrastructure Specialist          | Supports application deployment, environment configuration, access management, and the availability of technical infrastructure and supporting services.                                      |
| Specialist Tester                  | Performs testing activities requiring specialized knowledge, such as security, performance, or accessibility testing.                                                                         |
| Other Stakeholders                 | Provide relevant information, review testing outcomes, and participate in decisions concerning product quality, remaining risks, and release readiness according to their assigned authority. |

These roles represent common arrangements rather than a mandatory organizational structure. Depending on the team's structure, development approach, available expertise, and selected test levels and types, responsibilities may be distributed among different individuals or combined within the same role. A smaller team may distribute testing responsibilities among developers, testers, and a product owner, while a larger project may involve dedicated test management, automation, infrastructure, and specialist testing teams. Testing responsibilities are also not restricted to individuals with testing-related job titles. For example, developers may design and execute automated tests, product representatives may participate in acceptance testing, and testers may contribute to requirements reviews and discussions about application design.

While testing roles establish the general responsibilities of project participants, **test governance** establishes the decision authority and agreed processes within which testing is managed. Governance arrangements identify who can authorize changes to the testing scope, approve resource allocations, agree to the conclusion of testing with unmet exit criteria, or accept remaining product risks. These arrangements depend on the organizational and project context. A larger project may assign certain decisions to a steering group or another governance body, while a smaller team may assign the corresponding authority directly to designated roles or individuals.

Once general responsibilities and decision authority have been established, the planned testing activities need to be translated into specific **activity assignments**. During test planning, the team should determine who holds primary responsibility for performing each activity, whose contributions are required, what outcome is expected, and who reviews or approves that outcome where necessary. The following example illustrates how these assignments may be established according to the scope and technical characteristics of a particular testing effort.

!!! example "Assigning testing responsibilities for an online shop release"

    An online shop is preparing a release that introduces changes to discount calculations and integration with an external payment service. Based on the established test scope, objectives, and selected test approach, the team identifies the participants responsible for performing and supporting the planned testing activities.

    | Testing activity                                                   | Primary responsibility    | Supporting participants                     | Expected outcome                                                                    |
    | ------------------------------------------------------------------ | ------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------- |
    | Review discount calculation requirements and acceptance criteria   | Business Analyst          | Product Owner, Tester, Developer            | Clarified discount eligibility and calculation rules.                               |
    | Plan and coordinate release testing                                | Test Lead                 | Tester, Developer, Product Owner            | Established testing arrangements and maintained test plan.                          |
    | Prepare and execute component tests for discount calculation rules | Developer                 | Tester                                      | Component testing results for the modified calculation logic.                       |
    | Prepare and execute payment integration tests                      | Tester                    | Developer, Infrastructure Specialist        | Testing evidence concerning payment interactions and recovery behavior.             |
    | Prepare and execute system tests for checkout functionality        | Tester                    | Developer, Business Analyst                 | Testing evidence concerning checkout behavior and order totals.                     |
    | Implement and maintain automated regression tests                  | Test Automation Engineer  | Tester, Developer                           | Maintained automated regression tests and execution results.                        |
    | Prepare and configure the test environment                         | Infrastructure Specialist | Developer, Tester                           | Configured environment with the required application build and supporting services. |
    | Prepare suitable test data                                         | Tester                    | Developer, Infrastructure Specialist        | Customer accounts, orders, discount configurations, and payment test data.          |
    | Investigate reported defects and implement corrections             | Developer                 | Tester, Business Analyst                    | Investigation outcomes and implemented corrections where necessary.                 |
    | Perform confirmation and regression testing                        | Tester                    | Developer, Test Automation Engineer         | Evidence concerning defect corrections and potentially affected functionality.      |
    | Review testing outcomes and remaining product risks                | Test Lead                 | Tester, Product Owner, relevant risk owners | Consolidated testing information supporting subsequent decisions.                   |

    The assignments distinguish between primary responsibility for an activity and the contributions required from other participants. For example, the tester holds primary responsibility for payment integration testing, while the developer and infrastructure specialist provide the technical support needed to perform it. The expected outcomes establish what each activity should produce without implying that the participant holding primary responsibility has authority over all subsequent decisions.

Although activity assignments establish who performs and supports the planned work, dependent activities also require arrangements that allow participants to work together effectively. **Test coordination** involves aligning testing activities, responsibilities, dependencies, and shared resources throughout the testing effort, from preparation to execution, investigation, and completion. An important aspect of coordination is establishing appropriate **handovers** between participants when an activity depends on information, work products, resources, or technical conditions provided by others. During test planning, the team should identify what must be provided, who is responsible for providing it, who requires it, and which subsequent activities depend on its availability. The following table illustrates common coordination and handover arrangements within the online shop testing effort.

| Coordination or handover             | Providing participant                              | Receiving participant                 | Required information or outcome                                                                      |
| ------------------------------------ | -------------------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Requirements clarification           | Business Analyst / Product Owner                   | Tester, Developer                     | Clarified requirements, acceptance criteria, and expected application behavior.                      |
| Application build availability       | Developer / Infrastructure Specialist              | Tester                                | Available application build, version information, and relevant changes.                              |
| Test environment readiness           | Infrastructure Specialist                          | Tester, Test Lead                     | Environment access, configuration information, and known limitations.                                |
| Payment service availability         | Infrastructure Specialist / Integration Specialist | Tester, Test Lead                     | Confirmed access to the required payment test service or information about unavailable capabilities. |
| Defect investigation                 | Tester                                             | Developer                             | Defect report containing relevant reproduction information and supporting evidence.                  |
| Defect correction                    | Developer                                          | Tester                                | Correction details, affected functionality, and identification of the build containing the fix.      |
| Testing progress and limitations     | Tester                                             | Test Lead                             | Execution results, discovered defects, blockers, and limitations in testing evidence.                |
| Testing outcomes and remaining risks | Test Lead                                          | Relevant stakeholders and risk owners | Consolidated testing results, outstanding issues, and information supporting subsequent decisions.   |

Coordination arrangements become particularly important when dependencies extend beyond the testing team's direct control, such as when activities require contributions from other teams or external service providers. In these circumstances, test planning should establish how unavailable prerequisites will be addressed, who will coordinate their resolution, and how the resulting limitations will be evaluated. The following example illustrates how such arrangements may be established in response to an identified project risk.

!!! example "Coordinating responsibilities when payment testing is blocked"

    Returning to project risk R-04 from the [Risk Management](../risk_management/risk_management.md) chapter, the team has identified the possibility that the external payment test environment may be unavailable when integration testing is scheduled. To prepare for this possibility, the test plan establishes the following coordination arrangements.

    | Participant               | Assigned responsibility                                                                                                                                 |
    | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
    | Infrastructure Specialist | Confirm access to the external payment test environment and coordinate resolution of environment-related problems.                                      |
    | Developer                 | Provide technical information about payment integration behavior and support alternative testing arrangements where appropriate.                        |
    | Tester                    | Identify affected tests, record unavailable testing capabilities, and determine which planned tests can still be performed.                             |
    | Test Lead                 | Coordinate the response to the blocker, review its effect on the testing effort, and communicate significant limitations to relevant stakeholders.      |
    | Checkout Product Owner    | Review the implications of missing payment testing evidence for the associated product risk and participate in decisions within the assigned authority. |

    Once the external payment test environment becomes available, the infrastructure specialist communicates its readiness to the tester and test lead. Before resuming the affected testing activities, the participants confirm that the required application build, environment configuration, test data, and access arrangements remain suitable. If failures are subsequently identified, testers and developers coordinate their investigation, the availability of corrected builds, and the required confirmation and regression testing. Environment restoration and defect correction establish conditions for subsequent testing but do not themselves provide evidence that the affected tests have passed.

The exchange of information required by these coordination arrangements should be supported by clearly established **communication responsibilities**. During test planning, the team should determine who communicates testing progress, discovered defects, significant blockers, changes to planning decisions, and remaining risks, together with the intended recipients, communication channels, and expected reporting frequency. The selection of **communication methods** should reflect the purpose, urgency, and complexity of the information being exchanged. Direct discussions may support the clarification of requirements or investigation of unexpected results, while shared work items can preserve supporting evidence, agreed actions, and assigned responsibilities. Meetings may be necessary when coordinating dependencies or making decisions involving several participants, whereas dashboards and reports provide shared visibility into testing activities without replacing direct communication when coordinated action is required. Significant decisions and changes should be recorded and made accessible to the affected participants.

Communication arrangements should also support **conflict resolution**, as participants may have different interpretations of requirements, observed application behavior, defect severity, testing priorities, or the significance of remaining risks. Such disagreements should be evaluated using the relevant test basis, available testing evidence, established objectives, and associated risks. Where an agreement cannot be reached within the required time or a decision exceeds the authority of the participants involved, the issue should be communicated through the agreed escalation route. Escalation arrangements should also account for significant problems that require immediate intervention rather than waiting for the next scheduled progress update. The resulting decisions and their rationale should be documented together with any agreed actions. The practical application of reporting and escalation arrangements is examined in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

The established responsibilities and coordination arrangements should remain aligned with the testing scope, objectives, selected activities, and available resources throughout the development lifecycle. Changes in project circumstances may require activities to be reassigned, additional specialists to be involved, or communication and handover arrangements to be revised. However, establishing who is responsible for particular activities and how participants coordinate their work does not independently ensure that they have the technical capabilities, tools, data, environments, and time needed to fulfill their responsibilities. The following section examines **test environment and resource planning** and how these requirements are identified, allocated, and prepared to support the planned testing activities.

## Test Environment and Resource Planning

Having established the testing activities and assigned responsibilities, the team needs to identify the technical conditions and supporting resources required to perform the planned work. A **test environment** consists of the hardware, software, configurations, infrastructure, and supporting systems used to perform testing activities under defined conditions, while **testing resources** represent the broader collection of people, tools, data, environments, time, and other assets required to prepare, perform, and evaluate these activities. During test planning, the team identifies these requirements according to the established test scope, objectives, selected test approach, and project circumstances. Identifying them early helps determine whether the planned testing activities are feasible and reduces the possibility of delays or unreliable results caused by unavailable or unsuitable resources.

The requirements for a test environment depend on the nature of the application and the testing activities that need to be performed. Component testing may require an isolated execution environment with appropriate development and testing tools, while system testing may require a deployed application with configured databases, supported client applications, and relevant supporting services. System integration testing may additionally require access to external systems and interfaces. Consequently, a particular testing effort may require several environments or configurations rather than a single environment shared by all testing activities. In addition to these technical conditions, the team must identify the supporting resources required to prepare and perform the selected activities. The following table illustrates common test environment components and testing resources, together with their purpose and possible application within an online shop.

| Category                        | Purpose                                                                                           | Online shop example                                                                                       |
|---------------------------------|---------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Hardware and infrastructure     | Provide the technical infrastructure required to deploy, access, and execute the software.        | Application servers, computers, mobile devices, and network connections.                                  |
| Application builds              | Provide identifiable versions of the software to be evaluated.                                    | A release candidate containing modified discount calculation and payment recovery functionality.          |
| Software and configurations     | Establish the software conditions under which testing activities are performed.                   | Supported browsers, operating systems, database versions, application settings, and enabled features.     |
| Supporting systems and services | Enable testing of interactions between the application and its dependencies.                      | Authentication services, order processing components, and external payment services.                      |
| Test data                       | Provide the inputs and application states required for testing.                                   | Customer accounts, product records, discount configurations, orders, and payment test data.               |
| Testing tools                   | Support test preparation, execution, investigation, monitoring, and reporting.                    | Test management tools, API clients, automation frameworks, and diagnostic tools.                          |
| Documentation and test basis    | Provide information needed to prepare tests and evaluate application behavior.                    | Requirements, acceptance criteria, calculation rules, API specifications, and architecture descriptions.  |
| Personnel and expertise         | Provide the knowledge and capabilities required to perform testing activities.                    | Testers, developers, automation engineers, infrastructure specialists, and integration specialists.       |
| Time and availability           | Provide sufficient opportunities to prepare and perform the planned activities.                   | Allocated testing time and agreed periods of access to shared environments and external services.         |

The resources illustrated in the preceding table should be selected according to the planned testing activities rather than assuming that every testing effort requires the same collection of resources. For example, automated component tests for discount calculation rules may require relatively limited infrastructure, whereas testing uncertain payment outcomes may require configured application components, suitable transaction data, and mechanisms for reproducing communication failures. These differences also influence how test environments are organized and made available to the participants involved.

Test environments may be **dedicated** to particular testing activities or **shared** among different teams and activities. Dedicated environments generally provide greater control over application versions, configurations, test data, and execution conditions. Shared environments may reduce infrastructure requirements and support collaboration, but they can introduce dependencies when multiple participants modify configurations, deploy different application builds, or use the same test data. The following table compares these arrangements and illustrates their implications for organizing testing activities.

| Consideration         | Dedicated environment                                                                          | Shared environment                                                                       |
|-----------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Availability          | Reserved for an assigned team or testing purpose.                                              | Access may need to be coordinated among multiple participants.                           |
| Configuration control | Changes can be managed according to the needs of the assigned testing activities.              | Configuration changes may affect several teams or activities.                            |
| Test data isolation   | Data can generally be prepared and maintained with greater independence.                       | Data changes may interfere with other testing activities.                                |
| Reproducibility       | Controlled conditions may make unexpected results easier to reproduce.                         | Concurrent activities may introduce additional variability.                              |
| Resource requirements | May require additional infrastructure and maintenance effort.                                  | Infrastructure and maintenance resources may be shared.                                  |
| Typical application   | Controlled performance testing, isolated integration testing, or repeatable automated testing. | Collaborative system testing or testing activities coordinated across development teams. |

Neither arrangement is universally preferable, as the appropriate choice depends on the testing objectives, required level of control, available infrastructure, and consequences of interference between testing activities. Where shared environments are used, the team may need to establish access arrangements, deployment schedules, configuration ownership, and mechanisms for preventing conflicts between test data and execution activities.

Regardless of whether an environment is dedicated or shared, another important consideration is **test environment representativeness**, which concerns how closely the testing conditions reflect the conditions relevant to the intended use of the application. A test environment does not necessarily need to reproduce every characteristic of the production environment, but it should reproduce those characteristics that are significant to the testing objectives. For example, evaluating discount calculation correctness may not require production-scale infrastructure, whereas performance testing may require representative processing capacity, data volumes, network conditions, and workload characteristics. Differences in application configurations, infrastructure capacity, external service behavior, or available data should therefore be identified and considered when evaluating testing results. Where these differences affect the ability to evaluate identified product risks, the associated limitations should be recorded and communicated to relevant stakeholders.

Establishing representative testing conditions may be particularly challenging when the application depends on external systems. Where access to an actual supporting system is unavailable or particular failure conditions are difficult to reproduce, teams may use **simulated services**, test doubles, or other controlled mechanisms to reproduce relevant responses and interactions. These arrangements support repeatable testing and the examination of selected conditions, but they do not necessarily provide equivalent evidence to testing interactions with the actual supporting system. The following example illustrates how different testing objectives influence environment requirements and the selection of appropriate testing capabilities.

!!! example "Establishing environment requirements for payment and discount testing"

    An online shop is preparing a release that introduces changes to discount calculations and integration with an external payment service. Based on the established test objectives and selected test approach, the team identifies the environment requirements for different testing activities.

    | Testing activity                                              | Required environment or capability                                                                                 | Purpose                                                                                          |
    |---------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
    | Component testing of discount calculation rules               | Component execution environment with suitable testing frameworks and controlled input data.                        | Evaluate calculation rules independently of the complete application.                            |
    | Component integration testing of payment and order processing | Configured internal components with controlled transaction states.                                                 | Evaluate interactions between internal payment and order processing components.                  |
    | System testing of shopping cart and checkout functionality    | Deployed online shop, supported browsers, configured application services, and prepared test data.                 | Evaluate discount calculations and checkout behavior within the integrated application.          |
    | System testing of uncertain payment outcomes                  | Deployed application with controlled payment service simulation capabilities.                                      | Examine payment recovery behavior under selected communication failures and uncertain outcomes.  |
    | System integration testing with the external payment service  | Configured application integration and access to the actual external provider's test environment.                  | Evaluate interactions with the external payment service under supported testing conditions.      |
    | Automated regression testing                                  | Suitable execution environment, automation tools, controlled application configurations, and repeatable test data. | Repeatedly evaluate selected existing functionality following application changes.               |

    The distinction between testing activities that require simulated payment responses and those that require interaction with the actual external payment service is particularly relevant to project risk R-04 from the [Risk Management](../risk_management/risk_management.md) chapter. Since access to the external payment test environment may be unavailable when integration testing is scheduled, the team identifies alternative testing capabilities during planning. Although these arrangements may allow some activities to proceed, objectives requiring actual service interactions remain outstanding until suitable testing conditions become available. The associated limitations should be reflected in the test plan and relevant risk records.

Preparing suitable technical environments also requires identifying and preparing appropriate **test data** according to the testing objectives. Test data may include input values, existing application records, configuration values, user accounts, and application states required to examine particular conditions. Its preparation should consider the selected test case design techniques, expected application behavior, dependencies between records, and the ability to reproduce relevant starting conditions. The following table illustrates how different testing activities within the online shop influence the required test data.

| Testing area          | Required test data                                                                                        | Purpose                                                                           |
|-----------------------|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Discount eligibility  | Customer accounts, products, and discount configurations representing eligible and ineligible conditions. | Evaluate the application of specified eligibility rules.                          |
| Discount calculations | Product prices, quantities, discount values, and relevant boundary values.                                | Evaluate calculation correctness under selected input conditions.                 |
| Checkout functionality| Prepared shopping carts, customer information, and supported delivery and payment configurations.         | Establish suitable starting conditions for checkout testing.                      |
| Payment recovery      | Test payment credentials, transaction identifiers, and controlled payment and order states.               | Examine uncertain payment outcomes and recovery behavior.                         |
| Customer profile      | Prepared customer accounts with specified display preferences.                                            | Evaluate whether preferences are retained and displayed correctly.                |
| Regression testing    | Repeatable data sets representing selected existing application conditions.                               | Support consistent execution of regression tests following application changes.   |

In addition to preparing the required inputs and application states, test data management involves protecting sensitive information and maintaining suitable conditions for repeated execution. Where personal or confidential information is involved, teams should use synthetic, anonymized, or otherwise appropriately protected data according to applicable requirements. Access to test data should be controlled, and testing activities should not unnecessarily expose real customer information or payment credentials. Maintaining suitable test data also requires consideration of how testing activities modify application records and affect subsequent tests. For example, completing a purchase may change an order status, reduce available stock, or consume a discount that can only be used once. Where practical, the team should establish mechanisms for independently preparing, restoring, or recreating the required starting conditions. These arrangements improve reproducibility and reduce unintended dependencies between tests, particularly when automated tests are executed repeatedly or several participants share the same environment.

Alongside the environment and test data requirements, the team must identify suitable **testing tools** according to the planned activities and the capabilities required to perform them. Tools may support different parts of the test process, and their selection should consider compatibility with the application, available expertise, maintenance requirements, integration with existing tools, and associated costs. The following table illustrates common categories of testing tools and how they may support testing activities within an online shop.

| Tool category                               | Purpose                                                                                             | Online shop application                                                                           |
|---------------------------------------------|-----------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Test management tools                       | Organize test cases, execution results, traceability information, and testing work products.        | Maintain checkout test cases and their execution records.                                         |
| Defect management tools                     | Record, classify, track, and communicate discovered defects.                                        | Track incorrect discount calculations and payment recovery defects.                               |
| Test automation tools and frameworks        | Support automated test implementation, execution, and result collection.                            | Execute repeatable discount calculation and checkout regression tests.                            |
| API testing tools                           | Send requests, inspect responses, and evaluate service interactions.                                | Examine checkout and payment-related API behavior.                                                |
| Database tools                              | Inspect and, where authorized, prepare or manage application data.                                  | Examine stored order totals and payment transaction statuses.                                     |
| Simulation and service virtualization tools | Reproduce controlled responses and interactions with supporting systems.                            | Simulate declined payments, delayed responses, and selected communication failures.               |
| Diagnostic and monitoring tools             | Collect technical information that supports investigation and evaluation of application behavior.   | Examine application logs and transaction information when payment recovery fails.                 |
| Specialized testing tools                   | Support testing activities requiring particular technical capabilities.                             | Generate representative workloads for performance testing or support security testing activities. |

Selecting appropriate tools establishes the required testing capabilities, but the team must also ensure that these tools are available, correctly configured, suitable for their intended purpose, and supported by people with the necessary expertise. Automated testing may additionally require maintained test scripts, supporting frameworks, execution infrastructure, and mechanisms for managing test data and collecting results. These supporting requirements should be considered alongside the other environment and resource requirements when evaluating whether the planned testing activities can begin.

Before the relevant testing activities begin, the team should assess **test environment readiness** by confirming that the required environment, application build, configurations, supporting services, test data, tools, and access arrangements are available and suitable for the planned activities. Readiness should be evaluated against the particular testing objectives because an environment may be suitable for one activity while lacking capabilities required for another. The following diagram illustrates how the identified environment and resource requirements guide the preparation of testing conditions and how their readiness is evaluated.

```mermaid
flowchart LR
    A["Test Scope, Objectives<br/>and Test Approach"]
    A --> B[Identify Environment and Resource Requirements]
    B --> C[Prepare Environment and Configurations]
    B --> D[Prepare Test Data]
    B --> E[Arrange Tools and Supporting Resources]
    C --> F[Evaluate Readiness]
    D --> F
    E --> F
    F --> G{Requirements Satisfied?}
    G -->|Yes| H[Environment and Resources Ready]
    G -->|No| I[Identify Missing Prerequisites and Limitations]
    I --> J[Address Issues or Revise Testing Arrangements]
    J --> F
```

The relationships illustrated in the diagram do not represent a mandatory sequence, as environment and resource preparation may involve several participants and activities performed concurrently. Where readiness requirements are not satisfied, the team must determine which testing activities are affected and whether the missing prerequisites can be addressed or alternative arrangements established. The following example demonstrates how readiness can be evaluated against the requirements of the planned testing activities rather than treating the entire environment as either ready or unavailable.

!!! example "Evaluating test environment readiness for an online shop release"

    Before beginning the planned system and system integration testing activities, the team evaluates whether the required environment and supporting resources are available.

    | Readiness check                                                       | Status    | Notes                                                                    |
    |-----------------------------------------------------------------------|-----------|--------------------------------------------------------------------------|
    | Required application build is deployed and identifiable.              | Ready     | The designated release candidate is available.                           |
    | Required application configurations are established.                  | Ready     | Discount and payment configurations are prepared.                        |
    | Supported browsers and application interfaces are accessible.         | Ready     | Required system testing interfaces are available.                        |
    | Customer accounts, products, and discount test data are prepared.     | Ready     | Required starting conditions can be established.                         |
    | Payment simulation capabilities are available.                        | Ready     | Selected payment responses and communication failures can be reproduced. |
    | External payment provider test environment is accessible.             | Not ready | Access to the external provider's test environment remains unavailable.  |
    | Required testing tools and execution frameworks are available.        | Ready     | Manual and automated testing tools are configured.                       |
    | Required participants have appropriate access permissions.            | Ready     | Access to the available environment and tools has been confirmed.        |

    The readiness assessment indicates that discount testing, checkout testing, and selected payment recovery tests using simulated responses can proceed, while activities requiring interaction with the actual external payment service remain blocked. Rather than treating the entire environment as unavailable, the team records the missing prerequisite, coordinates its resolution with the responsible participants, and reviews the affected testing arrangements. The environment is therefore considered ready for those activities whose requirements are satisfied.

Although the preceding example illustrates readiness assessment before testing begins, the suitability of testing conditions must also be maintained throughout the testing effort. New application builds, configuration changes, data modifications, service interruptions, and changes in access arrangements may affect previously established readiness conditions. Maintaining identifiable application versions, relevant configuration information, environment ownership, and known limitations helps teams reproduce testing conditions and investigate unexpected results. Where significant changes occur, the affected readiness conditions should be reviewed again.

**Resource allocation** involves assigning available people, working capacity, environments, tools, and other resources to planned testing activities. Resource identification establishes what is needed, while allocation determines how those resources will be distributed. The team considers expertise, competing responsibilities, access restrictions, and the estimated effort of individual activities. Initial allocations may be provisional and refined as estimates and priorities become clearer.

!!! example "Allocating resources for an online shop release"

    Returning to the online shop release involving discount calculations and payment processing, the team uses provisional activity estimates to illustrate resource allocation. The estimation techniques used to establish such estimates are examined in the following section.

    | Testing activity                                      | Estimated effort |
    |-------------------------------------------------------|------------------|
    | Test analysis and design                              | 12 person-hours  |
    | Environment and test data preparation                 | 8 person-hours   |
    | Discount calculation and checkout testing             | 16 person-hours  |
    | Payment integration and recovery testing              | 24 person-hours  |
    | Selected regression testing                           | 12 person-hours  |
    | Defect investigation support and confirmation testing | 8 person-hours   |
    | Test monitoring and completion reporting              | 4 person-hours   |
    | Total estimated effort                                | 84 person-hours  |

    To determine whether the estimated work can be performed within the planned testing period, the team establishes the available working capacity of the participants. This capacity represents the time that each participant can dedicate to the testing effort after accounting for their other responsibilities.

    | Participant               | Available capacity |
    |---------------------------|--------------------|
    | Tester A                  | 32 person-hours    |
    | Tester B                  | 32 person-hours    |
    | Integration Specialist    | 16 person-hours    |
    | Test Lead                 | 8 person-hours     |
    | Total available capacity  | 88 person-hours    |

    Although the total available capacity exceeds the estimated effort, this comparison alone does not establish whether the planned work can be performed. The team must also determine whether individual participants have sufficient capacity and suitable expertise for the activities assigned to them. Taking these considerations into account, the team establishes the following resource allocation, with all values expressed in person-hours.

    | Testing activity                                      | Tester A | Tester B | Integration Specialist | Test Lead | Total allocated effort |
    |-------------------------------------------------------|----------|----------|------------------------|-----------|------------------------|
    | Test analysis and design                              | 6        | 4        | 0                      | 2         | 12                     |
    | Environment and test data preparation                 | 2        | 2        | 4                      | 0         | 8                      |
    | Discount calculation and checkout testing             | 12       | 4        | 0                      | 0         | 16                     |
    | Payment integration and recovery testing              | 0        | 12       | 12                     | 0         | 24                     |
    | Selected regression testing                           | 8        | 4        | 0                      | 0         | 12                     |
    | Defect investigation support and confirmation testing | 4        | 4        | 0                      | 0         | 8                      |
    | Test monitoring and completion reporting              | 0        | 0        | 0                      | 4         | 4                      |
    | Total allocated effort                                | 32       | 30       | 16                     | 6         | 84                     |
    | Available capacity                                    | 32       | 32       | 16                     | 8         | 88                     |
    | Remaining capacity                                    | 0        | 2        | 0                      | 2         | 4                      |

    The allocation indicates that the planned activities can be distributed within the available working capacity, leaving four person-hours of unallocated capacity. However, Tester A and the Integration Specialist have no remaining capacity. If payment integration testing requires additional specialist effort, the unused capacity of Tester B or the Test Lead may not necessarily compensate for the shortage because the additional work may require specific technical expertise. Furthermore, although the allocation establishes how the estimated work may be distributed, it does not yet determine when individual activities can be performed. The execution schedule must also consider environment availability, activity dependencies, participant availability at particular times, and test priorities.

Resource allocations should be reviewed as estimates, resource availability, or testing objectives change. Where suitable capacity is insufficient, the team may arrange additional resources, adjust the testing approach, extend the testing period, or review the scope with relevant stakeholders, ensuring that any reduction in planned coverage accounts for associated product risks and applicable obligations. Although resource planning establishes the capabilities and capacity available to support testing, determining whether these resources are sufficient requires an understanding of the effort involved in performing the planned activities. The following section examines **test estimation** and the techniques used to establish and refine these estimates.

## Test Estimation

**Test estimation** involves forecasting the effort, duration, and cost required to carry out a defined scope of testing. Its purpose is to support realistic planning decisions, including refining provisional resource allocations and establishing schedules, although estimates may need to be revised as additional information becomes available about the application, identified risks, and complexity of the planned work. An important consideration when establishing and interpreting estimates is distinguishing between **effort**, **duration**, **capacity**, and **cost**. Although these concepts are closely related, they represent different aspects of the planned testing effort, as illustrated in the following table.

| Concept  | Description                                                                                                                                      | Example                                                                                                     |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Effort   | The amount of work required to complete an activity, commonly expressed in person-hours or person-days.                                          | Preparing and executing payment recovery tests requires an estimated 40 person-hours.                       |
| Duration | The elapsed time required to complete an activity, considering resource availability, dependencies, and opportunities for parallel execution.    | Payment recovery testing is expected to take five working days.                                             |
| Capacity | The amount of working time or other resource availability that can be allocated to the planned activities within a defined period.               | Two testers can each dedicate 20 person-hours to release testing during a working week.                     |
| Cost     | The estimated financial expenditure associated with performing the planned activities.                                                           | Personnel costs, testing tool licenses, infrastructure costs, and external payment testing service charges. |

The distinction between these concepts is important because an estimated effort of 40 person-hours does not necessarily mean that testing can be completed within five working days by one tester or within two and a half working days by two testers. The actual duration depends on their availability, the distribution of responsibilities, technical dependencies, and whether the activities can be performed concurrently. Similarly, increasing the number of participants does not necessarily reduce duration in direct proportion because some activities require specialized expertise, coordination, or results from preceding activities.

Before selecting an estimation technique, the team should establish which activities are included in the estimate. Testing effort extends beyond executing test cases and may include reviewing requirements, performing test analysis and design, preparing test data and environments, implementing automated tests, investigating unexpected results, performing confirmation and regression testing, and communicating testing outcomes. Larger activities may be decomposed into smaller tasks that are easier to estimate, assign, and review. The effort required to perform these activities depends on various factors, while the accuracy and suitability of the resulting estimates depend on the information available and the assumptions made during estimation. The following table illustrates common factors that may influence testing estimates for an online shop.

| Estimation factor                    | Influence on testing effort                                                                                                          | Online shop example                                                                                                                           |
|------------------------------------  |--------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| Test scope and objectives            | Determine the extent of the activities included in the estimate.                                                                     | Testing modified discount calculations and affected checkout functionality requires more effort than testing the calculation component alone. |
| Application complexity               | Influences the number and complexity of conditions, interactions, and scenarios that need to be examined.                            | Payment recovery involves several possible transaction states and interactions with an external service.                                      |
| Product risks                        | May justify additional testing depth, coverage, or specialized activities.                                                           | The risk of duplicate charges requires detailed examination of uncertain payment outcomes.                                                    |
| Requirements quality and stability   | Influences the effort needed to clarify expected behavior and revise testing work products.                                          | Changes to discount eligibility rules may require existing test cases to be redesigned.                                                       |
| Test environments and data           | Influence the preparation and maintenance effort required before and during testing.                                                 | Reproducing uncertain payment outcomes requires controlled simulation capabilities and suitable transaction data.                             |
| Automation and existing testware     | May reduce repeated preparation and execution effort while introducing implementation and maintenance work.                          | Existing checkout regression tests can be reused, but some automated tests require updates.                                                   |
| Personnel and expertise              | Influence the effort needed to perform activities and resolve technical problems.                                                    | Payment integration testing may require support from someone familiar with the external payment interface.                                    |
| Defects and corrective changes       | May introduce additional investigation, confirmation testing, and regression testing effort.                                         | A discovered payment recovery defect may require additional testing after a correction is implemented.                                        |
| Project constraints and dependencies | Influence the feasibility and duration of the planned activities and may introduce additional coordination or preparation effort.    | Unavailable payment test services may require alternative testing arrangements.                                                               |

These factors should be considered when selecting an estimation technique and interpreting its results. For example, historical estimates may be less representative when the application introduces unfamiliar technology or substantially different testing requirements, while an estimate based only on the number of test cases may overlook differences in test complexity, preparation effort, and the investigation of unexpected results. Depending on the available information and characteristics of the planned work, estimation techniques may use historical measurements, observations from ongoing activities, or the judgement of people familiar with the work. Common techniques include **estimation based on ratios**, **extrapolation**, **Wideband Delphi**, and **three-point estimation** **(ISTQB, 2024, Section 5.1.4)**.

**Estimation based on ratios** uses relationships observed between measurable quantities in comparable previous work. For example, a team may use historical information about the relationship between development effort and testing effort to establish an initial estimate for a new project. Where these quantities have been recorded consistently, the historical testing effort ratio can be calculated as follows.

$$
\text{Testing Effort Ratio} =
\frac{\text{Historical Testing Effort}}
{\text{Historical Development Effort}}
$$

The resulting ratio represents the historical relationship between testing and development effort and can be applied to the estimated development effort for the new project.

$$
\text{Estimated Testing Effort} =
\text{Estimated Development Effort}
\times
\text{Testing Effort Ratio}
$$

!!! example "Estimating testing effort using a historical ratio"

    An organization reviews information from comparable previous projects and determines that approximately two person-days of testing were required for every three person-days of development. Using this relationship and the estimated development effort for a new project, the team establishes the following estimation inputs.

    | Estimation element              | Value           |
    |---------------------------------|-----------------|
    | Historical testing effort ratio | 2:3             |
    | Estimated development effort    | 600 person-days |

    Applying the historical ratio to the estimated development effort produces the following initial testing effort estimate.

    $$
    \text{Estimated Testing Effort} =
    600 \times \frac{2}{3}
    = 400 \text{ person-days}
    $$

    The resulting estimate indicates that approximately 400 person-days of testing effort may be required if the historical relationship remains representative of the new project. Before using this estimate for planning, the team considers whether the previous projects had comparable testing scope, application complexity, development practices, automation capabilities, and product risks. It also confirms that the historical and current estimates use consistent definitions of development and testing effort.

Ratio-based estimation is particularly useful when detailed information about individual testing activities is not yet available. However, the calculated result depends on the suitability of the historical relationship rather than representing a universal ratio between development and testing effort.

While ratio-based estimation uses relationships established through previous work, **extrapolation** uses measurements obtained from completed work to estimate the effort required for comparable remaining activities. As testing progresses, the team may calculate the average effort required to complete a representative group of tasks using the following formula.

$$
\text{Average Effort per Task} =
\frac{\text{Observed Testing Effort}}
{\text{Number of Completed Comparable Tasks}}
$$

Provided that the remaining tasks are sufficiently comparable to those already completed, the calculated average can be applied to the remaining work.

$$
\text{Estimated Remaining Effort} =
\text{Average Effort per Task}
\times
\text{Number of Remaining Comparable Tasks}
$$

!!! example "Estimating remaining testing effort through extrapolation"

    During an online shop testing cycle, the team records the effort required to complete a representative group of comparable testing tasks and identifies how many similar tasks remain.

    | Estimation element                 | Value           |
    |------------------------------------|-----------------|
    | Completed testing tasks            | 20              |
    | Observed testing effort            | 40 person-hours |
    | Remaining comparable testing tasks | 30              |

    Using the recorded effort and the number of completed tasks, the team calculates the average effort required to complete one testing task.

    $$
    \text{Average Effort per Task} =
    \frac{40}{20}
    = 2 \text{ person-hours}
    $$

    Applying this average to the 30 remaining comparable tasks produces the following estimate of the additional effort required.

    $$
    \text{Estimated Remaining Effort} =
    2 \times 30
    = 60 \text{ person-hours}
    $$

    By combining the estimated remaining effort with the actual effort already recorded, the team can also establish an updated estimate of the total testing effort.

    $$
    \text{Estimated Total Effort} =
    40 + 60
    = 100 \text{ person-hours}
    $$

    The resulting estimates assume that the remaining tasks require approximately the same effort as the completed tasks. If the remaining activities involve more complex payment recovery scenarios or additional environment preparation, the team should adjust the estimates accordingly.

Extrapolation is particularly useful when representative measurements become available during testing, but the completed activities must provide a reasonable basis for estimating the remaining work. For example, using the average execution effort of straightforward discount calculation tests to estimate complex payment integration tests may produce an unsuitable result. The team should also ensure that activities such as defect investigation, confirmation testing, and reporting are included where relevant.

While ratio-based estimation and extrapolation use measurable information, **expert-based estimation** uses the knowledge and judgement of people familiar with the planned work. This approach can be particularly useful when relevant historical information is limited or when testing activities involve technical complexity that is difficult to represent through simple measurements. One such technique is **Wideband Delphi**, a collaborative estimation technique in which participants independently estimate the required effort, compare their estimates, discuss differences and underlying assumptions, and revise their estimates as necessary. Its purpose is to develop a shared understanding of the planned work and establish an estimate that reflects the knowledge and experience of multiple participants rather than relying solely on one person's judgement. The following diagram illustrates the main activities involved in Wideband Delphi estimation.

```mermaid
flowchart LR
    A[Define the Work to Be Estimated]
    A --> B[Prepare Independent Estimates]
    B --> C[Compare Estimates]
    C --> D[Discuss Differences and Assumptions]
    D --> E[Revise Estimates Independently]
    E --> F{Sufficient Agreement Reached?}

    F -->|No| C
    F -->|Yes| G[Record Agreed Estimate and Assumptions]
```

As illustrated in the diagram, participants may perform several estimation rounds until sufficient agreement is reached. Where significant uncertainty remains, the team may retain an estimated range or document unresolved differences rather than forcing agreement on a single value. The following example demonstrates how discussing differences between independent estimates can help participants establish a common understanding of the work being estimated.

!!! example "Estimating payment recovery testing using Wideband Delphi"

    The online shop team needs to estimate the effort required to prepare and execute a selected group of payment recovery tests. Three participants independently estimate the work based on their understanding of the testing objectives and required activities.

    | Participant            | Initial estimate | Main assumption                                                                        |
    |------------------------|------------------|----------------------------------------------------------------------------------------|
    | Tester                 | 8 person-hours   | Required transaction data and payment simulation capabilities are already available.    |
    | Developer              | 10 person-hours  | Additional preparation is required to establish suitable transaction states.            |
    | Integration Specialist | 12 person-hours  | Payment simulation capabilities require configuration and verification before testing.  |

    During the estimation discussion, the participants identify that their estimates differ partly because they include different preparation activities. The team confirms that payment simulation capabilities are available but that additional transaction data preparation and configuration verification are required. Based on this shared understanding of the work and its prerequisites, the participants independently revise their estimates.

    | Participant            | Revised estimate |
    |------------------------|------------------|
    | Tester                 | 10 person-hours  |
    | Developer              | 10 person-hours  |
    | Integration Specialist | 10 person-hours  |

    The team records an agreed estimate of 10 person-hours together with the assumptions concerning environment availability, transaction data preparation, and the scope of the selected payment recovery tests. Recording these assumptions provides a basis for reviewing the estimate if the circumstances under which the work will be performed subsequently change.

Wideband Delphi helps reveal differences in how participants understand the scope, complexity, and prerequisites of the estimated work. Although agreement does not guarantee that the resulting estimate will be accurate, discussing the assumptions provides a stronger foundation for subsequent planning decisions.

Another way of addressing uncertainty during estimation is to consider how the required effort may vary under different circumstances. **Three-point estimation** establishes three estimates that reflect favorable, most likely, and unfavorable conditions under which the planned work may be performed. These estimates are commonly expressed using the following categories.

| Estimate             | Symbol | Description                                                                  |
|----------------------|--------|------------------------------------------------------------------------------|
| Optimistic estimate  | O      | The estimated effort under favorable but realistic conditions.               |
| Most likely estimate | M      | The estimated effort under the conditions considered most likely to occur.   |
| Pessimistic estimate | P      | The estimated effort under unfavorable but realistic conditions.             |

One commonly used method of combining these estimates is the **PERT-weighted estimate**, which assigns greater weight to the most likely estimate while accounting for optimistic and pessimistic circumstances.

$$
E = \frac{O + 4M + P}{6}
$$

While the weighted estimate provides a central planning value, the difference between the pessimistic and optimistic estimates can also be used to calculate an approximate standard deviation under the assumptions of the PERT method.

$$
\sigma = \frac{P - O}{6}
$$

Together, these calculations provide an estimate of the required effort and an indication of the uncertainty associated with the three underlying estimates. The following example illustrates how this information may support planning for testing activities affected by uncertain technical conditions.

!!! example "Estimating payment integration testing using three-point estimation"

    The online shop team needs to estimate the effort required to prepare and execute a selected group of payment integration tests. Recognizing that the required effort may vary depending on environment availability, data preparation, and unexpected technical problems, the team establishes estimates for three possible circumstances.

    | Estimate    | Estimated effort | Assumed circumstances                                                                                   |
    |-------------|------------------|---------------------------------------------------------------------------------------------------------|
    | Optimistic  | 6 person-hours   | The environment and test data are ready, and testing proceeds without significant interruptions.          |
    | Most likely | 9 person-hours   | Some additional configuration, data preparation, and investigation are required.                          |
    | Pessimistic | 18 person-hours  | Significant technical problems require additional preparation, investigation, and repeated execution.    |

    Using the PERT-weighted formula, the team calculates the estimated effort.

    $$
    E = \frac{6 + 4 \times 9 + 18}{6}
    = 10 \text{ person-hours}
    $$

    To obtain an indication of the uncertainty associated with this estimate, the team also calculates the approximate standard deviation.

    $$
    \sigma = \frac{18 - 6}{6}
    = 2 \text{ person-hours}
    $$

    The team therefore obtains a weighted estimate of 10 person-hours and an estimated standard deviation of 2 person-hours. Although these values provide information about the estimated effort and its uncertainty, they do not guarantee that the activity will be completed within 8 to 12 person-hours. The team considers the underlying assumptions, identified risks, and consequences of exceeding the estimate when determining whether additional contingency is necessary.

Three-point estimation makes uncertainty more visible than relying on a single estimate without considering alternative circumstances. Its usefulness nevertheless depends on the quality of the optimistic, most likely, and pessimistic estimates, as significant uncertainties that are not reflected in these values may still affect the actual effort required.

Each of the estimation techniques examined in this section provides a different basis for establishing estimates. Selecting an appropriate technique depends on the available information, characteristics of the planned work, and level of detail required. The following table summarizes their main differences, suitable circumstances, and limitations.

| Estimation technique       | Estimation basis                                             | Suitable circumstances                                                              | Main limitation                                                                                         |
|----------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Estimation based on ratios | Historical relationships between measurable quantities.      | Initial estimation when comparable historical information is available.             | Historical relationships may not represent the current testing effort.                                  |
| Extrapolation              | Measurements obtained from completed comparable activities.  | Updating estimates when representative progress information becomes available.      | Remaining activities may differ from the completed activities.                                          |
| Wideband Delphi            | Independent estimates and collaborative expert judgement.    | Estimating complex or unfamiliar work that benefits from multiple perspectives.     | Estimates remain dependent on participant knowledge and judgement.                                      |
| Three-point estimation     | Optimistic, most likely, and pessimistic estimates.          | Estimating activities with meaningful uncertainty.                                  | Results depend on the suitability of the three underlying estimates and the selected calculation method.|

These techniques are not mutually exclusive and may be combined at different stages or levels of planning. For example, a team may establish an initial project-level estimate using historical ratios, estimate individual complex activities through Wideband Delphi or three-point estimation, and subsequently update the remaining effort using extrapolation as representative measurements become available. Regardless of how these techniques are applied, the resulting estimates should account for uncertainty and the potential need for additional work.

To address such uncertainty, the team may establish **contingency**, which represents an allowance for potential additional work arising from unexpected defects, environment problems, or changes in requirements. The amount of contingency should reflect identified uncertainties and their potential consequences without counting work already included in the estimate, such as expected investigation and confirmation testing. As illustrated in [Test Environment and Resource Planning](#test-environment-and-resource-planning), unallocated capacity does not necessarily provide suitable contingency when additional work requires specialized expertise. As testing progresses, information about actual effort, completed activities, discovered defects, and changes in scope provides a basis for reviewing both the estimates and the associated contingency. Comparing estimated and actual effort helps the team understand the reasons for differences and improve future estimates, while revisions to existing estimates may require corresponding adjustments to resource allocations.

While test estimation establishes the expected effort, duration, and cost of testing activities, determining when these activities can be performed also requires consideration of resource availability and activity dependencies. The following section examines **test scheduling** and how these considerations are combined to establish realistic activity periods and coordinate testing work.

## Test Scheduling

Having estimated the required testing effort and established how the available resources may be distributed, the team needs to determine when the planned work can be performed. **Test scheduling** involves establishing the planned timing, sequence, and coordination of testing activities within the available project period. A test schedule translates the established testing scope, objectives, estimated effort, and resource allocations into practical arrangements that describe when activities are expected to begin, how long they may take, and when they are expected to be completed. Its purpose is to coordinate testing activities with each other and with related development and project activities.

Depending on the development approach and complexity of the testing effort, a test schedule may describe activities across an entire project, release, iteration, test level, or individual testing cycle. The level of detail should reflect the coordination needs of the participants and the circumstances under which the planned work will be performed. For example, a release involving several development teams and external system dependencies may require more detailed scheduling arrangements than a small iteration involving changes to an isolated application component. Regardless of the level of detail, scheduling builds on information established through several related test planning activities, as illustrated in the following table.

| Planning information               | Contribution to test scheduling                                                                                      |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Test scope and objectives          | Establish which testing activities need to be included in the schedule.                                              |
| Testing roles and responsibilities | Identify the participants responsible for performing and coordinating the activities.                                |
| Environment and resource planning  | Establish resource availability, access arrangements, and allocated working capacity.                                |
| Test estimation                    | Provide estimates of the effort and duration required to perform the activities.                                     |
| Project constraints                | Establish delivery deadlines, development milestones, and other restrictions affecting the available testing period. |
| Activity dependencies              | Identify relationships that influence when particular activities can begin or be completed.                          |

These considerations provide a foundation for preparing an initial schedule, which may subsequently be refined as additional planning decisions are established. For example, detailed test priorities may influence the order in which selected tests are executed within an already established system testing period. When determining the timing and sequence of planned activities, an important consideration is identifying **activity dependencies**, which represent relationships in which the progress or completion of one activity influences the ability to perform another. System test execution, for example, requires a suitable application build and the necessary testing conditions, while confirmation testing requires an implemented correction that is available for evaluation. Identifying these relationships helps the team determine which activities must follow others and which can be performed concurrently.

However, a dependency between activities does not necessarily mean that one activity must be completed in its entirety before another can begin. Test analysis and design may continue while environments are being prepared, and execution of previously prepared tests may begin while additional tests are still being designed. Similarly, defect investigation and confirmation testing may occur throughout the execution period rather than being performed only after all initial testing activities have been completed. The following diagram illustrates possible relationships between testing activities within a release testing cycle.

```mermaid
flowchart LR
    A[Test Analysis and Design]
    B[Environment and Test Data Preparation]
    C[Application Build Available]
    D[Execute Prepared Tests]
    E[Defect Investigation]
    F[Corrected Build Available]
    G[Confirmation and Regression Testing]
    H[Review Testing Outcomes]
    I[Test Completion Reporting]

    A --> D
    B --> D
    C --> D

    D -->|Unexpected Results| E
    E -->|Correction Implemented| F
    F --> G

    D --> H
    G --> H
    H --> I
```

The relationships illustrated in the diagram represent dependencies between selected activities rather than a mandatory sequence for the entire testing effort. Individual activities may begin once their relevant prerequisites are satisfied, while monitoring, coordination, and communication may occur throughout the testing period. In determining when these activities can be performed, the team must also account for the difference between estimated effort and the elapsed time available to perform that work, as discussed in [Test Estimation](#test-estimation). Although an activity may have sufficient allocated working capacity, it may still be affected by the timing of resource availability or the completion of preceding activities. For example, a specialist may have sufficient allocated hours for payment integration testing but may only be available during particular days of the testing period. The schedule must therefore reflect not only the total capacity available but also when that capacity can be used.

To support coordination and progress evaluation, a test schedule may also include **milestones**, which represent significant events or achievements within the testing effort. Unlike an activity that requires effort over a period of time, a milestone identifies a particular point at which an important event occurs or an agreed achievement is reached. For example, preparing a test environment represents an activity, whereas establishing that the required environment is ready represents a milestone. Other milestones may be associated with the availability of application builds, completion of test preparation, completion of selected execution activities, or preparation of required testing deliverables. Their selection should reflect the coordination and progress evaluation needs of the testing effort rather than assuming that every activity requires a separate milestone. The following example illustrates how estimated effort, resource allocations, activity dependencies, and milestones can be brought together within a release testing schedule.

!!! example "Establishing a test schedule for an online shop release"

    Returning to the online shop release involving changes to discount calculations and payment processing, the team uses the effort estimates and resource allocations established in [Test Environment and Resource Planning](#test-environment-and-resource-planning) to prepare a schedule for a five-day testing period. The planned testing activities require a total of 84 person-hours, while the participants provide 88 person-hours of available working capacity. The team must now determine when the allocated work can be performed, considering the availability of the participants, application builds, testing environments, and dependencies between activities. Since payment recovery testing using simulated responses and integration testing with the actual external payment service require different testing conditions, the team represents them as separate activities within the schedule. The previously estimated 24 person-hours for payment integration and recovery testing are distributed between these activities without increasing the total estimated effort.

    | Testing activity                                      | Estimated effort | Planned period | Assigned participants                      |
    |-------------------------------------------------------|------------------|----------------|--------------------------------------------|
    | Test analysis and design                              | 12 person-hours  | Day 1          | Tester A, Tester B, Test Lead              |
    | Environment and test data preparation                 | 8 person-hours   | Day 1          | Tester A, Tester B, Integration Specialist |
    | Discount calculation and checkout testing             | 16 person-hours  | Days 2–3       | Tester A, Tester B                         |
    | Payment recovery testing using simulated responses    | 8 person-hours   | Day 2          | Tester B, Integration Specialist           |
    | Integration testing with the external payment service | 16 person-hours  | Days 3–4       | Tester B, Integration Specialist           |
    | Selected regression testing                           | 12 person-hours  | Days 3–4       | Tester A, Tester B                         |
    | Defect investigation support and confirmation testing | 8 person-hours   | Days 4–5       | Tester A, Tester B                         |
    | Test monitoring and completion reporting              | 4 person-hours   | Days 2–5       | Test Lead                                  |
    | Total estimated effort                                | 84 person-hours  | Days 1–5       |                                            |

    The planned periods indicate when the activities are expected to be performed rather than the number of working hours assigned to each participant during those periods. Activities may overlap where the required resources and execution prerequisites allow them to be performed concurrently. To evaluate whether the proposed schedule is compatible with the resource allocations, the team distributes the estimated effort across the five working days, with all values in the following table expressed in person-hours.

    | Participant            | Day 1 | Day 2 | Day 3 | Day 4 | Day 5 | Total allocated | Available capacity |
    |------------------------|-------|-------|-------|-------|-------|-----------------|--------------------|
    | Tester A               | 8     | 8     | 8     | 8     | 0     | 32              | 32                 |
    | Tester B               | 6     | 8     | 4     | 8     | 4     | 30              | 32                 |
    | Integration Specialist | 4     | 4     | 4     | 4     | 0     | 16              | 16                 |
    | Test Lead              | 2     | 1     | 1     | 0     | 2     | 6               | 8                  |
    | Total allocated effort | 20    | 21    | 17    | 20    | 6     | 84              | 88                 |

    This distribution assumes that the participants are available during the indicated periods and that the required activities can be performed within the allocated hours. It also preserves the four person-hours of unallocated capacity identified during resource planning. Alongside the planned activity periods and daily resource allocations, the team establishes several milestones to provide reference points for evaluating progress against the schedule.

    | Milestone ID | Planned milestone                                         | Target       |
    |--------------|-----------------------------------------------------------|--------------|
    | MS-01        | Initial test preparation completed.                       | End of Day 1 |
    | MS-02        | External payment provider test environment available.     | End of Day 2 |
    | MS-03        | Planned initial test execution completed.                 | End of Day 4 |
    | MS-04        | Planned confirmation testing completed.                   | End of Day 5 |
    | MS-05        | Testing outcomes reviewed and completion report prepared. | End of Day 5 |

    Milestone MS-02 is particularly important because the availability of the external payment provider's test environment represents a prerequisite for the integration testing planned for Days 3–4. Establishing this milestone makes the dependency visible and provides a reference point for determining whether the subsequent activities can proceed as scheduled. To illustrate the timing of these milestones in relation to the planned activities, the team may represent the schedule visually using a **Gantt chart**, which shows the duration, sequence, and potential overlap of activities within the testing period.

    ```mermaid
    gantt
        title Online Shop Release Testing Schedule
        dateFormat YYYY-MM-DD
        axisFormat %d %b
        excludes weekends
        section Preparation
        Test analysis and design          :a1, 2026-12-07, 1d
        Environment and data preparation  :a2, 2026-12-07, 1d
        Initial preparation completed     :milestone, m1, after a1 a2, 0d
        section Test Execution
        Discount and checkout testing     :a3, 2026-12-08, 2d
        Simulated payment recovery        :a4, 2026-12-08, 1d
        External environment available    :milestone, m2, 2026-12-09, 0d
        External payment integration      :a5, 2026-12-09, 2d
        Selected regression testing       :a6, 2026-12-09, 2d
        Initial execution completed       :milestone, m3, after a3 a4 a5 a6, 0d
        section Supporting Activities
        Investigation and confirmation    :a7, 2026-12-10, 2d
        Monitoring and reporting          :a8, 2026-12-08, 4d
        section Completion
        Confirmation testing completed    :milestone, m4, after a7, 0d
        Completion report prepared        :milestone, m5, after a8, 0d
    ```

    The chart illustrates the planned activity periods rather than the continuous allocation of individual participants. For example, monitoring and reporting are represented across several days even though the total estimated effort for these activities is only four person-hours. The feasibility of the illustrated schedule also depends on the assumptions established during planning, including the availability of the required external payment test environment by the end of Day 2. If this milestone is not achieved, the team must review the planned integration testing period and determine whether the affected activities can still be completed within the available testing period, while activities that do not depend on the unavailable environment may continue according to their established arrangements.

Although milestones provide reference points for evaluating progress against the schedule, they should be distinguished from **entry and exit criteria**. While a milestone identifies a significant event or achievement within the schedule, entry and exit criteria establish the conditions used to determine whether particular testing activities are ready to begin or can be considered complete. Reaching a planned milestone date does not necessarily mean that the corresponding conditions have been satisfied. For example, reaching the scheduled completion date for initial test execution does not establish that the required coverage has been achieved or that significant defects have been addressed.

Since planned activity periods and milestones may not always be achieved as expected, the test schedule should be maintained throughout the testing effort to reflect actual progress, application changes, resource availability, and the completion of preceding activities. Where deviations occur, the team should evaluate their effect on subsequent activities and milestones and revise the planned timing where necessary. Significant changes and their implications for the testing objectives should be recorded and communicated to the relevant stakeholders. We will discuss the evaluation of progress against the schedule and the implementation of corrective actions in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

Establishing and maintaining a test schedule determines when testing activities can be performed, but within the available execution periods, the team must also decide which individual tests should receive earlier attention. These decisions depend on the significance of the behavior being evaluated, identified product risks, requirement importance, and the coverage provided by selected tests. The following section examines **test prioritization** and how these considerations influence the relative importance and preferred execution order of tests.

## Test Prioritization

**Test prioritization** establishes the relative importance of selected tests so that the team can direct attention toward the testing objectives that matter most. It is particularly important when available time and resources do not allow all selected tests to be executed immediately. Establishing priorities helps the team obtain important testing evidence earlier, identify significant defects sooner, and make informed decisions about the distribution of testing effort. Common approaches include **risk-based prioritization**, **requirements-based prioritization**, and **coverage-based prioritization** **(ISTQB, 2024, Section 5.1.5)**.

**Risk-based prioritization** considers the assessed product risks addressed by a test and its contribution to evaluating those risks. As discussed in [Risk Management](../risk_management/risk_management.md#risk-based-testing), assessed product risks influence the selection, depth, and extent of testing activities, providing a foundation for determining which selected tests should receive earlier attention. However, a test does not automatically receive the same priority as the product risk it addresses because several tests may address that risk in different ways or provide overlapping evidence. For example, a test that directly examines whether duplicate charges occur following a lost payment response may provide more significant evidence about an identified payment risk than a test that examines a less consequential aspect of the same recovery process.

**Requirements-based prioritization** considers the importance of the requirements addressed by selected tests, which may reflect product objectives, stakeholder expectations, essential application functionality, contractual commitments, or applicable regulatory obligations. Tests addressing more important requirements may therefore receive earlier attention than those addressing less important requirements. Although requirement importance and product risk are related, they are not interchangeable. A requirement may be essential to the intended use of the application even when the likelihood of its incorrect implementation is considered relatively low, while a technically complex interaction may introduce a significant product risk without being directly associated with a highly visible application feature. The following table illustrates how these two perspectives may influence test prioritization within the online shop.

| Selected test                                                                              | Risk-based consideration                                                               | Requirements-based consideration                                                                        |
|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Check payment handling when the provider response is lost.                                 | Incorrect recovery may result in duplicate charges or inconsistent order statuses.     | Correct payment handling is essential to completing purchases.                                          |
| Check that an accepted discount is carried into checkout.                                  | Incorrect calculation or transfer of the discount may produce an incorrect order total.| The application must apply the specified discount calculation rules.                                    |
| Check that an existing customer can complete checkout using a supported payment method.    | Existing checkout functionality may be affected by changes to payment processing.      | Completing a purchase represents essential application functionality.                                   |
| Check that a saved profile display preference is retained.                                 | Incorrect behavior has relatively limited consequences in the identified circumstances.| The requirement supports customer preferences but is less important to the current release objectives.  |

While risk-based and requirements-based prioritization evaluate the importance of tests according to product risks and specified requirements, **coverage-based prioritization** considers the coverage that a test provides against a defined coverage criterion, such as specified requirements, identified equivalence partitions, decision table rules, state transitions, or code branches. Depending on the selected criterion, coverage information may be obtained from traceability relationships, test design work products, previous execution results, or code analysis. A single test may address multiple related coverage items, while an individual coverage item may be addressed by several tests. For example, a test that evaluates shopping cart behavior may verify that a product is added successfully, the subtotal is calculated correctly, and an eligible discount is applied according to the specified requirements. Each requirement represents a separate coverage item, even though the corresponding behavior is evaluated within the same test. However, interacting with particular functionality does not automatically establish coverage of its associated requirements, as the identified coverage should reflect the behavior or conditions that the test is designed to evaluate.

Based on these coverage relationships, the team may prioritize tests according to either the overall coverage they provide or their contribution to extending the coverage of previously selected tests. These approaches are known as **total coverage prioritization**, which gives preference to tests that cover the greatest number of coverage items, and **additional coverage prioritization**, which gives preference to tests that cover the greatest number of items not already addressed by previously selected tests. The distinction between these approaches is illustrated in the following example.

!!! example "Prioritizing tests based on total and additional requirements coverage"

    Consider an online shop testing effort in which the team has identified five requirements to be covered by selected tests.

    | Requirement ID | Requirement                                                                                                                |
    |----------------|----------------------------------------------------------------------------------------------------------------------------|
    | R1             | The application shall allow customers to add products to the shopping cart.                                                |
    | R2             | The application shall calculate the shopping cart subtotal correctly.                                                      |
    | R3             | The application shall apply eligible discounts to the shopping cart subtotal according to the specified calculation rules. |
    | R4             | The application shall allow customers to save display preferences.                                                         |
    | R5             | The application shall retain saved display preferences after signing out and signing in again.                             |

    Based on these requirements, the team has designed three test cases that evaluate different combinations of related application behavior.

    | Test ID | Test case description                                                                                                                                                                    |
    |---------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | T-01    | Add a product to the shopping cart and verify that the product is added successfully and the subtotal is calculated correctly.                                                           |
    | T-02    | Add a product to the shopping cart, verify that the product is added successfully and the subtotal is calculated correctly, apply an eligible discount, and verify the discounted total. |
    | T-03    | Save a display preference, verify that it has been saved successfully, sign out, sign in again, and verify that the saved preference has been retained.                                  |

    Each test case evaluates related application behavior and may therefore address more than one requirement. The relationships between the identified requirements and the test cases can be represented using the following coverage matrix.

    | Test                    | R1 | R2 | R3 | R4 | R5 |
    |-------------------------|----|----|----|----|----|
    | T-01 (already selected) | Y  | Y  |    |    |    |
    | T-02                    | Y  | Y  | Y  |    |    |
    | T-03                    |    |    |    | Y  | Y  |

    Test T-01 has already been selected and addresses requirements R1 and R2. To determine which of the remaining candidate tests should receive preference for subsequent execution, the team compares the total number of requirements addressed by T-02 and T-03 with the number of requirements each test addresses that are not already covered by T-01.

    | Candidate test | Requirements covered | Total coverage | Additional coverage |
    |----------------|----------------------|----------------|---------------------|
    | T-02           | R1, R2, R3           | 3 requirements | 1 requirement       |
    | T-03           | R4, R5               | 2 requirements | 2 requirements      |

    Using total coverage prioritization, T-02 would receive preference because it covers three requirements, while T-03 covers two. In contrast, additional coverage prioritization would give preference to T-03 because it addresses two requirements not covered by the previously selected test, whereas T-02 provides additional coverage of only R3. Selecting T-03 next would therefore extend the combined planned coverage of T-01 and T-03 to four of the five identified requirements. Since additional coverage is recalculated after each selection to account for the requirements already addressed, the subsequent selection of T-02 would add coverage of the remaining requirement R3.

    This comparison assumes that all requirements are treated equally for the purpose of evaluating coverage. In practice, the team should also consider their relative importance and associated product risks because covering several less significant requirements is not necessarily more valuable than examining a single critical requirement. Furthermore, overlapping requirements coverage does not necessarily indicate that tests are redundant, as tests addressing the same requirement may examine different input values, application states, interactions, or execution conditions. The contribution of an individual test to the overall testing objectives therefore depends on both the significance of the requirements it covers and how those requirements are examined.

Coverage-based prioritization requires a clear understanding of what constitutes a coverage item and how coverage relationships are established. Planned coverage obtained from test design or traceability information should also be distinguished from achieved coverage obtained through test execution, since selecting a test that addresses a requirement does not establish that the requirement has already been exercised during testing. Similarly, exercising a requirement through one test does not necessarily establish that all relevant conditions associated with that requirement have been examined. We will discuss the measurement and interpretation of coverage in [Test Monitoring, Control, and Completion: Test Coverage](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage).

The prioritization approaches examined so far provide complementary perspectives and may be combined when assigning priorities to selected tests. To combine selected prioritization factors consistently, teams may use a **weighted scoring model**, which assigns numerical values to agreed ratings and applies weights that reflect the relative importance of the selected factors. The resulting scores provide a basis for comparing tests, although they remain dependent on the team's assessments and the assumptions used when defining the model. The following example illustrates how risk-based and requirements-based considerations can be combined using such a model.

!!! example "Combining prioritization factors using a weighted scoring model"

    The online shop team decides to combine a test's contribution to addressing product risks with the importance of the requirements it evaluates. To express these considerations numerically, the team assigns the following values to the selected ratings.

    | Rating | Numerical value |
    |--------|-----------------|
    | High   | 3               |
    | Medium | 2               |
    | Low    | 1               |

    The team agrees that the risk-related rating should receive twice the weight of requirement importance. The following formula is therefore used to calculate a prioritization score.

    $$
    \text{Priority Score} =
    2 \times \text{Risk-Related Rating}
    + \text{Requirement Importance Rating}
    $$

    To express the calculated scores using descriptive priority categories, the team establishes the following illustrative classification.

    | Weighted score | Assigned test priority |
    |----------------|------------------------|
    | 8–9            | High                   |
    | 5–7            | Medium                 |
    | 3–4            | Low                    |

    Using the agreed numerical values, weights, and classification thresholds, the team applies the model to three selected tests.

    | Selected test                                               | Risk-related rating | Requirement importance | Weighted score |
    |-------------------------------------------------------------|---------------------|------------------------|----------------|
    | Check payment handling when the provider response is lost.  | High (3)            | High (3)               | 2 × 3 + 3 = 9  |
    | Check that an accepted discount is carried into checkout.   | High (3)            | Medium (2)             | 2 × 3 + 2 = 8  |
    | Check that a saved profile display preference is retained.  | Low (1)             | Low (1)                | 2 × 1 + 1 = 3  |

    Although the payment and discount tests both receive High priority, the payment test receives a higher weighted score and may therefore receive preference when both tests are ready for execution. The High risk-related rating assigned to the discount test also illustrates that this rating reflects an individual test's contribution to addressing product risk rather than directly reproducing the assessed risk level from the risk register. Consequently, even though the discount calculation risk has been assessed as Medium, a test addressing that risk may receive a High risk-related rating because it provides important evidence about the affected checkout behavior.

The numerical values, weights, and priority categories used in the preceding example represent team-defined planning decisions rather than a standardized prioritization formula. When establishing such a model, the team should agree how ratings are assigned, how equal scores are handled, and whether certain tests must receive preference because of mandatory obligations. Related factors should also be reviewed to avoid unintentionally counting the same product impact more than once. Where several tests receive the same priority or weighted score, additional considerations may help establish their relative order, such as the additional coverage provided or whether the test examines recently modified functionality.

Although assigned priorities establish a preferred execution order, they do not independently determine the order in which tests can actually be performed. As discussed in [Test Scheduling](#test-scheduling), testing activities are organized within planned execution periods that account for available resources and activity dependencies. Within these periods, the execution order of individual tests must also account for their specific prerequisites and dependencies.

An **execution prerequisite** represents a condition that must be satisfied before a particular test can be performed, such as the availability of an application build, configured environment, prepared test data, or required service. An **execution dependency** between tests exists when the selected execution arrangement requires an earlier test to produce a state or result that a later test consumes. A required starting condition does not therefore automatically create a dependency on another test case. Where practical, independently prepared starting conditions make tests easier to execute and repeat without relying on the outcomes of unrelated tests.

!!! example "Identifying execution prerequisites and dependencies"

    The online shop team considers the starting conditions and execution dependencies associated with three selected tests.

    | Test                                  | Required starting condition                                                 | Execution dependency                                                          |
    |---------------------------------------|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------|
    | T-10 Complete checkout                | An eligible shopping cart and the required checkout services are available. | No preceding test is required in this arrangement.                            |
    | T-11 Cancel the created order         | The specific order created by T-10 exists and is eligible for cancellation. | T-10 must successfully create the required order before T-11 can be executed. |
    | T-12 Check a saved profile preference | A suitable customer account is prepared as test data.                       | No dependency on an account creation test.                                    |

    In the selected execution arrangement, T-11 depends on T-10 because it specifically uses the order created during the preceding test. In contrast, although T-12 requires an existing customer account, this account can be prepared independently as test data without executing an account creation test. The following diagram illustrates the difference between these arrangements.

    ```mermaid
    flowchart LR
        A[Prepared Shopping Cart]
        B[T-10 Complete Checkout]
        C[Created Order]
        D[T-11 Cancel Created Order]

        A --> B
        B -->|Required Order Created| C
        C --> D

        E[Independently Prepared Customer Account]
        F[T-12 Check Saved Profile Preference]

        E --> F
    ```

    If the objective of T-11 does not require using the specific order created by T-10, the team may instead prepare an eligible order independently. This would remove the execution dependency between the two tests and provide greater flexibility when organizing their execution order.

Execution dependencies may require a lower-priority test to be performed before a higher-priority test when the latter depends on a state or result produced by the former. Similarly, a high-priority test may remain temporarily blocked while other tests whose prerequisites are satisfied proceed. Neither situation necessarily requires changing the assigned test priorities because the importance of a test and its readiness for execution represent different considerations.

!!! example "Determining execution order based on test priorities and readiness"

    Returning to the online shop release involving changes to discount calculations and payment processing, the team has assigned High priority to the selected payment and discount tests and Low priority to the profile preference test. Before determining their execution order, the team evaluates whether the required execution prerequisites are satisfied. In this example, the payment test requires interaction with the actual external payment provider's test environment, which is currently unavailable.

    | Selected test                  | Weighted score | Assigned priority | Current condition                                       | Execution decision                                                       |
    |--------------------------------|----------------|-------------------|---------------------------------------------------------|--------------------------------------------------------------------------|
    | Payment response lost          | 9              | High              | Required external payment test environment unavailable. | Defer execution until the required environment becomes available.        |
    | Discount carried into checkout | 8              | High              | Ready for execution.                                    | Execute while the payment test is blocked.                               |
    | Profile display preference     | 3              | Low               | Ready for execution.                                    | Execute when capacity is available without delaying higher-priority work.|

    covery tests that do not require interaction with the actual external service. These activities can provide useful evidence during the delay but do not automatically replace the blocked integration test. Once the required environment becomes available, the team reassesses the execution order of the remaining tests based on their assigned priorities, execution prerequisites, and available capacity. Throughout this process, the payment test retains its High priority because the temporary restriction on its execution does not reduce its importance.

The relationship between assigned priorities, execution prerequisites, dependencies, and available execution capacity can be represented as follows.

```mermaid
flowchart LR
    A["Product Risks, Requirement<br/>Importance and Coverage"]
    A --> B[Assign Test Priorities]

    B --> C[Preferred Execution Order]

    C --> D[Determine Actual Execution Order]
    E[Execution Prerequisites] --> D
    F[Dependencies Between Tests] --> D
    G[Available Execution Capacity] --> D

    D --> H[Execute Ready Tests]
    D --> I[Defer Blocked Tests]

    I -->|Prerequisites Satisfied| D
```

The preferred execution order provides direction based on the relative importance of tests, while the actual execution order reflects the conditions under which they can be performed. Where several independent tests are ready and sufficient resources are available, they may also be executed concurrently rather than following a strictly sequential order. As testing progresses, priorities should be reviewed in light of additional information about the application, identified product risks, requirement importance, and existing testing evidence. For example, discovering an incorrect checkout total may justify increasing the priority of related discount calculation tests, while additional coverage obtained through completed testing activities may influence the relative importance of the remaining tests. However, changes that affect execution feasibility without changing test importance may require adjustments only to the execution order or the established test schedule.

Although test prioritization helps the team determine which tests should receive earlier attention, it does not establish whether the conditions required to begin testing have been satisfied or whether sufficient testing evidence has been obtained. Evaluating testing readiness and completion requires clearly defined conditions against which these decisions can be made. The following section examines **entry and exit criteria** and their role in establishing these conditions.

## Entry and Exit Criteria

**Entry criteria** and **exit criteria** establish the conditions used to determine whether testing activities are ready to begin and whether their agreed completion requirements have been satisfied. While the test schedule establishes when activities are expected to begin and end, entry and exit criteria provide a basis for evaluating whether the corresponding readiness and completion conditions have actually been achieved. These criteria should be established during test planning and aligned with the testing scope, objectives, selected test approach, identified risks, and applicable project constraints **(ISTQB, 2024, Section 5.1.3)**.

**Entry criteria** describe the prerequisites that should be satisfied before a particular testing activity, test level, or testing cycle begins. Their purpose is to establish suitable conditions for performing the planned work and reduce interruptions, unnecessary investigation, and unreliable results caused by missing prerequisites. The information needed to establish these criteria is obtained from related planning activities, including [Test Environment and Resource Planning](#test-environment-and-resource-planning), which identifies the required technical conditions and supporting resources, and [Test Scheduling](#test-scheduling), which identifies dependencies that influence when activities can begin. Entry criteria translate these considerations into specific readiness conditions that can be evaluated before the relevant activities are performed. The following table illustrates common areas addressed by entry criteria and the information that may be used to evaluate their satisfaction.

| Area                  | Example entry criterion                                                                                            | Evaluation basis                                                       |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------- |
| Test basis            | Relevant requirements, calculation rules, and other information required for the planned activities are available. | Identified test basis and its review status.                           |
| Test object           | The designated application build or component is available and identifiable.                                       | Build identification and deployment or component availability records. |
| Test environment      | The required environment is configured and accessible.                                                             | Environment readiness checks and configuration records.                |
| Test data             | Required test data has been prepared and verified.                                                                 | Test data preparation and verification records.                        |
| Testing tools         | Required tools and supporting execution infrastructure are configured and available.                               | Tool configuration and readiness checks.                               |
| Testware              | Required test cases, checklists, scripts, or other work products are prepared.                                     | Testware preparation and review status.                                |
| Personnel             | Participants with the required expertise and access permissions are available.                                     | Resource assignments, availability and access checks.                  |
| External dependencies | Required supporting systems and external services are accessible and appropriately configured.                     | Connectivity and integration readiness checks.                         |
| Preceding activities  | Required outcomes or work products from preceding activities are available.                                        | Activity results, work products or correction records.                 |

The applicability of these criteria depends on the nature and objectives of the planned testing activities. For example, component testing of discount calculation rules may require an available component and a configured testing framework without requiring deployment of the complete online shop. In contrast, system integration testing with an external payment service may require a deployed application build, configured interfaces, accessible external services, and suitable transaction data. Establishing activity-specific entry criteria therefore allows independent testing activities to proceed when their own prerequisites are satisfied without unnecessarily delaying them until the conditions required for other activities have been established.

While entry criteria establish the conditions required to begin testing activities, **exit criteria** describe the conditions used to determine whether the agreed completion requirements for a testing activity, test level, or testing cycle have been satisfied. They provide a basis for evaluating testing outcomes against the established objectives rather than relying solely on the amount of time spent testing or the number of activities performed. Depending on the testing objectives, exit criteria may address test execution, coverage, execution results, unresolved defects, remaining risks, and required testing deliverables. The following table illustrates common areas addressed by exit criteria and the information that may be used to evaluate their satisfaction.

| Area                  | Example exit criterion                                                                  | Evaluation basis                                          |
| --------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------- |
| Test execution        | All designated High-priority tests have been executed.                                  | Test execution records and assigned test priorities.      |
| Requirements coverage | All designated critical requirements have been exercised by at least one relevant test. | Requirements traceability and execution records.          |
| Structural coverage   | At least 90% branch coverage has been achieved for the designated components.           | Code coverage measurement results.                        |
| Test results          | All designated critical payment recovery tests have passed.                             | Recorded execution results.                               |
| Defect status         | No known unresolved critical-severity defects remain within the defined testing scope.  | Defect records and current defect classifications.        |
| Remaining risks       | Remaining product risks and testing limitations have been evaluated and documented.     | Updated risk records and testing outcome assessments.     |
| Testing deliverables  | The required test results and completion report have been prepared and communicated.    | Reviewed testing work products and communication records. |

The criteria illustrated in the preceding table are examples rather than mandatory conditions for every testing effort. Their selection should reflect the established testing objectives and the type of evidence needed to evaluate them. For example, branch coverage may be relevant to component testing where source code and coverage measurement capabilities are available, whereas requirements coverage and execution results may be more appropriate when evaluating specified application behavior through system testing. Regardless of their purpose, both entry and exit criteria should be sufficiently specific to allow their satisfaction to be evaluated consistently. A criterion stating that sufficient testing has been performed provides limited guidance because different participants may interpret sufficiency differently. In contrast, a criterion requiring all designated critical payment recovery tests to pass identifies a defined group of tests and an observable outcome against which completion can be evaluated.

When establishing such conditions, it is particularly important to distinguish between test execution, coverage, and successful test results. Executing all planned tests does not necessarily mean that they have passed, while achieving a specified coverage level does not necessarily mean that the examined behavior is correct. Where several of these aspects are significant to the testing objectives, the team may establish separate exit criteria for execution, coverage, and acceptable results. The following example illustrates how these considerations can be applied when establishing entry and exit criteria for a particular release.

!!! example "Establishing entry and exit criteria for an online shop release"

    Returning to the online shop release involving changes to discount calculations and payment processing, the team establishes entry and exit criteria based on the agreed testing scope, objectives, identified product risks, and planned testing activities. Since discount testing, simulated payment recovery testing, and integration testing with the actual external payment service require different testing conditions, the team establishes both common and activity-specific entry criteria, as illustrated in the following table.

    | Criterion ID | Applicable testing activities         | Entry criterion                                                                                                                                 |
    | ------------ | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
    | EC-01        | System and system integration testing | The designated release candidate is deployed and identifiable.                                                                                  |
    | EC-02        | System and system integration testing | Required internal application configurations, interfaces, and access permissions for the selected activities are established.                   |
    | EC-03        | Relevant execution activities         | The tests and test data required for the selected activities are prepared.                                                                      |
    | EC-04        | Discount and checkout testing         | Required customer accounts, products, discount configurations, and checkout services are available.                                             |
    | EC-05        | Simulated payment recovery testing    | Payment simulation capabilities are configured and verified.                                                                                    |
    | EC-06        | External payment integration testing  | The actual external payment provider's test environment is accessible, and the required integration configurations and test data are available. |

    Alongside these readiness conditions, the team establishes exit criteria that reflect the testing objectives and the significance of the application behavior being evaluated. In particular, the team distinguishes between completing the execution of High-priority tests, obtaining successful results for critical functionality, and achieving the required coverage. The resulting exit criteria are presented in the following table.

    | Criterion ID | Exit criterion                                                                                                                                       | Related testing objective or consideration                                                |
    | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
    | XC-01        | All designated High-priority tests have been executed.                                                                                               | Execution of tests addressing significant product risks and important requirements.       |
    | XC-02        | All designated critical discount calculation and checkout tests have passed.                                                                         | Correct discount calculations and consistent checkout totals.                             |
    | XC-03        | All designated critical payment recovery and external payment integration tests have passed.                                                         | Prevention of duplicate charges and maintenance of consistent payment and order statuses. |
    | XC-04        | All designated critical requirements within the release scope have been exercised by at least one relevant test under the agreed testing conditions. | Requirements coverage.                                                                    |
    | XC-05        | No known unresolved critical-severity defects remain within the agreed release testing scope.                                                        | Acceptable unresolved defect status.                                                      |
    | XC-06        | Remaining product risks, unexecuted tests, unresolved defects, and testing limitations have been evaluated and documented.                           | Visibility of remaining risks and limitations.                                            |
    | XC-07        | The required test execution results and test completion report have been prepared and communicated.                                                  | Availability of testing evidence for relevant stakeholders.                               |

    Although these criteria establish the agreed readiness and completion conditions, their establishment does not guarantee that the conditions will be achieved within the planned testing period. For example, the availability of the external payment provider's test environment remains uncertain because of project risk R-04 identified in [Risk Management](../risk_management/risk_management.md). Entry criterion EC-06 makes the required condition explicit, while milestone MS-02 established in [Test Scheduling](#test-scheduling) identifies when the team expects that condition to be achieved. If the environment remains unavailable, the team cannot treat EC-06 as satisfied merely because the planned milestone date has been reached. Similarly, completing simulated payment recovery tests does not independently satisfy XC-03 because this criterion also requires evidence obtained through integration testing with the actual external payment service.

As illustrated in the preceding example, the practical value of entry and exit criteria depends on the team's ability to evaluate their satisfaction using relevant information. Each criterion should therefore have an identifiable evaluation basis, such as environment readiness information, execution records, coverage measurements, defect records, or reviewed testing deliverables. Where appropriate, teams may record the evaluation status and supporting information for individual criteria to make outstanding conditions visible and support decisions about further action. The following diagram illustrates how the evaluation of entry and exit criteria influences the performance of testing activities and the decisions made when the required conditions have not been satisfied.

```mermaid
flowchart LR
    A[Established Entry Criteria]
    A --> B[Evaluate Entry Conditions]
    B --> C{Entry Criteria Satisfied?}

    C -->|Yes| D[Perform Relevant Testing Activities]
    C -->|No| E[Review Missing Prerequisites]
    E --> F[Resolve Issues or Review Arrangements]
    F --> B
    E -->|Cannot Resolve| M

    D --> G[Evaluate Exit Conditions]
    H[Established Exit Criteria] --> G

    G --> I{Exit Criteria Satisfied?}
    I -->|Yes| J[Agreed Completion Conditions Achieved]
    I -->|No| K[Review Outstanding Conditions and Risks]

    K --> L{Further Work Feasible?}
    L -->|Yes| B
    L -->|No| M[Document Unmet Criteria and Risks]
    M --> N[Authorized Decision on Further Action]
```

The relationships illustrated in the diagram apply to the relevant testing activities rather than requiring the entire testing effort to follow a single sequential process. Entry criteria may be evaluated separately for different activities, while exit criteria may be evaluated throughout testing as results and other evidence become available. When entry criteria are not satisfied, the team should determine which activities are affected and whether the missing prerequisites can be addressed, allowing independent activities to continue where their own entry conditions are satisfied. In some circumstances, alternative testing arrangements may be established following an assessment of the associated risks and limitations. However, proceeding under alternative arrangements does not automatically mean that the original entry criteria have been satisfied.

Once testing activities have been performed, the evaluation of exit criteria may reveal conditions that require further testing, defect correction, additional investigation, or other actions needed to obtain the required evidence. Where further work is feasible, the team should also consider whether the prerequisites for performing that work are satisfied. However, if time, budget, resource limitations, or other project constraints prevent further work, testing may be stopped following an authorized decision. In such circumstances, the outstanding criteria, associated risks, and limitations in the available testing evidence should remain visible rather than being recorded as satisfied. The following example illustrates how the team may evaluate established exit criteria when the planned testing period has ended but some required testing activities remain incomplete.

!!! example "Evaluating exit criteria at the end of the planned testing period"

    At the end of the five-day online shop testing period, the team reviews the established exit criteria using the available testing evidence. Although discount and checkout testing has been completed, the external payment provider's test environment became available later than expected, leaving some designated integration tests unexecuted. The following table illustrates the resulting evaluation of the established exit criteria.

    | Criterion ID | Evaluation status | Supporting information                                                                                              |
    | ------------ | ----------------- | ------------------------------------------------------------------------------------------------------------------- |
    | XC-01        | Not satisfied     | Some High-priority external payment integration tests remain unexecuted.                                            |
    | XC-02        | Satisfied         | All designated critical discount calculation and checkout tests have passed.                                        |
    | XC-03        | Not satisfied     | Simulated payment recovery tests have passed, but required external payment integration testing remains incomplete. |
    | XC-04        | Not satisfied     | Some designated critical payment requirements have not been exercised under the required integration conditions.    |
    | XC-05        | Satisfied         | No known unresolved critical-severity defects remain within the defined scope.                                      |
    | XC-06        | Satisfied         | Outstanding tests, remaining risks, and testing limitations have been evaluated and documented.                     |
    | XC-07        | Satisfied         | The required results and completion report have been prepared and communicated.                                     |

    The evaluation indicates that the planned testing period has ended, but the agreed exit criteria have not been fully satisfied. Although no known critical-severity defects remain unresolved, the incomplete integration testing limits the evidence available about the behavior of the application when interacting with the actual external payment service. The team therefore communicates the outstanding conditions and associated risks to the relevant stakeholders so that an informed decision can be made about further action. Depending on the available options, the testing period may be extended, additional integration testing may be arranged, or an authorized decision may be made to conclude the current testing cycle with documented limitations.

The possibility of concluding a testing cycle with outstanding exit criteria also highlights the importance of distinguishing between **test completion** and **release decisions**. Even when all agreed exit criteria have been satisfied, this does not guarantee that the application is defect-free or automatically authorize its release. Testing provides evidence about the evaluated application behavior, identified defects, achieved coverage, and remaining risks, whereas release decisions may additionally consider operational readiness, applicable obligations, product objectives, and other project constraints.

To ensure that entry and exit criteria remain relevant to the intended testing effort, they should be reviewed when significant changes occur in the testing scope, objectives, identified risks, or project circumstances. Any changes to agreed criteria should be justified, documented, and reviewed by the appropriate stakeholders rather than relaxing the criteria solely to make incomplete testing appear successful. We will discuss the practical evaluation of testing progress, completion conditions, and remaining risks in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

The planning activities examined throughout this chapter establish the scope and objectives of testing, responsibilities, resource arrangements, estimates, schedules, priorities, and conditions for starting and completing testing activities. To support coordination and provide a consistent basis for evaluating and adjusting the testing effort, the resulting decisions need to be brought together into a shared reference that can be maintained as project circumstances evolve. The following section examines how these decisions are documented and maintained within the **test plan**.

## Documenting and Maintaining the Test Plan

The decisions established during test planning need to be documented in a form that provides a shared reference for organizing, coordinating, and evaluating the testing effort. The **test plan** brings these decisions together by describing the intended testing objectives, scope, approach, responsibilities, resource arrangements, schedules, priorities, and conditions for starting and completing testing activities. It also establishes how testing progress, results, risks, and deviations from the planned arrangements will be communicated to the relevant stakeholders.

The structure and level of detail of a test plan depend on the development approach, complexity of the application, identified risks, organizational practices, and coordination needs of the participants. A test plan may be maintained as a dedicated document, represented through a test management tool, or distributed across related work products maintained within a shared project management environment. Regardless of its representation, the established planning decisions should be accessible, consistent, and sufficiently clear to support the planned testing effort.

A test plan should reflect the strategic direction established in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md) while addressing the specific circumstances of the testing effort for which it is prepared. Rather than reproducing the entire test strategy, the test plan identifies how its established principles and approaches will be applied within the selected project, release, iteration, test level, or testing cycle. The following table illustrates common areas that may be addressed within a test plan **(ISTQB, 2024, Section 5.1.1)**.

| Area | Information documented in the test plan |
|---|---|
| Purpose and context | The purpose of the testing effort and the project, release, iteration, or testing cycle to which the plan applies. |
| Test scope and objectives | The application functionality and quality characteristics included in or excluded from testing and the objectives to be addressed. |
| Test basis | References to the requirements, specifications, designs, calculation rules, and other work products used as a basis for testing. |
| Test approach | The selected test levels, test types, test layers, test techniques, and execution approaches. |
| Risk management | Relevant product and project risks, planned testing responses, and references to associated risk records. |
| Roles and responsibilities | Responsibilities for preparing, performing, coordinating, reviewing, and supporting testing activities. |
| Environment and resource planning | Required environments, configurations, test data, tools, personnel, available capacity, and resource allocations. |
| Test estimation | Estimated effort, duration, cost where applicable, and relevant estimation assumptions. |
| Test scheduling | Planned activity periods, dependencies, and significant milestones. |
| Test prioritization | The approaches and criteria used to establish test priorities and preferred execution order. |
| Entry and exit criteria | The agreed conditions for starting testing activities and evaluating their completion. |
| Defect management | Applicable arrangements for reporting, classifying, reviewing, tracking, and resolving defects. |
| Monitoring and reporting | The information used to evaluate testing progress and the arrangements for communicating testing outcomes. |
| Communication and escalation | Communication responsibilities, intended recipients, reporting frequency, and arrangements for escalating significant issues. |
| Testing deliverables | The work products expected to be prepared, maintained, reviewed, and communicated during the testing effort. |
| Assumptions, constraints, and dependencies | Conditions and restrictions that influence the feasibility of the established planning decisions. |
| Review and maintenance | Responsibilities and arrangements for reviewing, approving, and updating the test plan. |

These areas represent an illustrative structure rather than a mandatory test plan template. Their organization and level of detail may vary according to the circumstances of the testing effort. Some information may be documented directly within the test plan, while other information may be maintained in separate work products and referenced where appropriate.

For example, the detailed assessment of identified risks may be maintained in a risk register, while individual test cases, execution results, and traceability relationships may be maintained within a test management tool. The test plan should identify the relevant work products and explain their relationship to the established planning arrangements without unnecessarily reproducing their contents. Maintaining information in its designated location reduces duplication and helps prevent inconsistencies when individual work products are updated.

An important consideration when documenting a test plan is making its underlying **assumptions, constraints, and dependencies** explicit. Although these considerations may have been identified throughout the planning process, documenting them provides context for understanding the circumstances under which the established arrangements are considered feasible.

| Planning consideration | Description | Online shop example |
|---|---|---|
| Assumption | A condition expected to be true and used as a basis for planning decisions. | The external payment provider's test environment is expected to become available by the end of Day 2. |
| Constraint | A restriction that limits the available planning or execution options. | The testing effort is initially limited to a five-day period and 88 person-hours of available capacity. |
| Dependency | A relationship in which an activity relies on the availability or outcome of another activity, resource, or external service. | External payment integration testing depends on access to the payment provider's test environment. |

These considerations may be related without being interchangeable. For example, the expected availability of the external payment environment represents a planning assumption, while the need for that environment represents an execution dependency. Uncertainty about whether the environment will become available as expected introduces a project risk that may affect the feasibility of the planned testing arrangements.

The test plan should also establish how testing progress and outcomes will be monitored and communicated. This includes identifying the information required by relevant stakeholders, the participants responsible for preparing and reviewing that information, and the circumstances under which significant issues should be escalated. Establishing these arrangements during test planning helps ensure that the information needed to evaluate progress and make decisions is available throughout the testing effort.

The following table illustrates possible monitoring and communication arrangements.

| Information | Responsible participant | Intended recipients | Frequency or trigger |
|---|---|---|---|
| Test execution progress and results | Testers | Test Lead and relevant team members | Updated as testing activities are performed. |
| Defect information | Participants identifying defects | Developers, testers, and relevant stakeholders | When defects are identified or their status changes. |
| Testing progress summary | Test Lead | Project participants and relevant stakeholders | At agreed reporting intervals. |
| Significant blockers and deviations | Participant identifying the issue, supported by the Test Lead | Participants responsible for resolution and affected stakeholders | When an issue threatens the planned testing objectives or schedule. |
| Testing completion information | Test Lead | Relevant stakeholders and decision-makers | At the conclusion of the testing cycle. |

These arrangements establish communication responsibilities and expectations rather than prescribing the detailed procedures used to monitor testing, evaluate progress, manage defects, or prepare reports. These procedures are examined further in [Defect Management](../defect_management/defect_management.md) and [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

!!! example "Documenting a test plan for an online shop release"

    Throughout this chapter, the online shop team has established planning arrangements for a release involving changes to discount calculations and payment processing. The team now brings these decisions together into a test plan that provides a shared reference for coordinating the release testing effort.

    The test plan identifies the applicable release, its current version, the participant responsible for maintaining it, and its review status.

    | Document information | Value |
    |---|---|
    | Document title | Online Shop Release Test Plan |
    | Applicability | Release involving discount calculation and payment processing changes |
    | Version | 0.1 |
    | Document owner | Test Lead |
    | Status | Draft for review |

    The following table illustrates how the planning decisions established throughout this chapter may be represented within the test plan.

    | Planning area | Established planning arrangements |
    |---|---|
    | Purpose and context | Evaluate the modified discount calculation and payment processing functionality and identify unintended effects on existing application behavior before the release decision. |
    | Test scope | Include modified discount calculation rules, shopping cart and checkout totals, payment recovery, payment and order status consistency, selected checkout regression tests, and limited verification of saved profile display preferences. Product recommendation functionality and comprehensive product catalogue performance testing remain outside the scope of this testing effort. |
    | Test objectives | Evaluate the correctness of discount eligibility and calculations, consistency of shopping cart and checkout totals, prevention of duplicate charges, consistency of payment and order statuses, affected existing checkout functionality, and retention of saved profile display preferences. Reference objectives OBJ-01 through OBJ-06. |
    | Test basis | Reference the applicable release requirements, discount calculation rules, payment recovery specifications, interface information, and relevant existing testware. |
    | Test approach | Apply the established test strategy through component, component integration, system, and system integration testing where applicable. Use appropriate UI, API, and database checks, supported by selected black-box and experience-based test techniques and suitable manual and automated execution arrangements. |
    | Risk management | Concentrate testing effort on the identified payment recovery and discount calculation risks. Maintain limited coverage of profile preference behavior and monitor the availability of the external payment provider's test environment. Reference risk records R-01 through R-04. |
    | Roles and responsibilities | The Test Lead coordinates testing activities and communicates progress. Tester A concentrates on discount and checkout testing, while Tester B supports payment integration and recovery testing. The Integration Specialist supports payment-related configurations and testing. Developers perform relevant component testing and support defect investigation and correction. |
    | Test environments | Use suitable component testing capabilities, configured application environments, simulated payment responses, and the actual external payment provider's test environment for the relevant testing objectives. |
    | Test data and tools | Prepare customer accounts, products, discount configurations, shopping cart data, payment transaction data, and relevant application states. Use the designated test management, defect management, execution, simulation, and diagnostic tools. |
    | Resource allocation | Allocate 32 person-hours to Tester A, 30 person-hours to Tester B, 16 person-hours to the Integration Specialist, and 6 person-hours to the Test Lead. |
    | Test estimation | The planned testing activities require an estimated 84 person-hours against 88 person-hours of available working capacity. The remaining four person-hours represent unallocated capacity rather than a guarantee that all unexpected work can be accommodated. |
    | Test scheduling | Organize the planned testing activities within a five-day testing period. Schedule simulated payment recovery testing separately from external payment integration testing. Reference the detailed activity schedule and milestones MS-01 through MS-05. |
    | Test prioritization | Combine product risk, requirement importance, and coverage considerations. Assign High priority to the selected payment recovery and discount tests and Low priority to the selected profile preference test. Determine actual execution order according to prerequisites, dependencies, and available capacity. |
    | Entry criteria | Evaluate the common and activity-specific readiness conditions before beginning the relevant testing activities. Reference entry criteria EC-01 through EC-06. |
    | Exit criteria | Evaluate the agreed execution, coverage, result, defect, remaining risk, and reporting conditions. Reference exit criteria XC-01 through XC-07. |
    | Defect management | Record identified defects in the designated defect management system, associate them with relevant execution evidence, and coordinate investigation, classification, correction, and confirmation testing. |
    | Monitoring and reporting | Maintain current execution and defect information. Review testing progress against the established schedule, priorities, and completion conditions. Prepare regular progress summaries and a test completion report. |
    | Communication and escalation | Communicate testing progress through agreed reporting arrangements. Escalate significant payment defects, unavailable environments, and deviations that threaten the testing objectives or planned completion conditions. |
    | Testing deliverables | Maintain relevant test cases, checklists, scripts, test data, traceability information, execution records, defect reports, progress reports, and the test completion report. |
    | Assumptions | Suitable application builds and required testing resources will become available within the planned periods. The external payment provider's test environment is expected to become available by the end of Day 2. |
    | Constraints | The initial testing period is limited to five working days, with 88 person-hours of available working capacity and limited specialist availability. |
    | Dependencies | External payment integration testing depends on access to the actual provider environment. Confirmation testing depends on the availability of corrected application builds. |
    | Review and maintenance | The Test Lead maintains the test plan and coordinates its review with relevant participants and stakeholders when significant changes affect the established arrangements. |

    The test plan does not reproduce the complete risk register, resource allocation matrix, detailed schedule, individual test cases, or entry and exit criteria tables. Instead, it references the relevant supporting work products and records the planning decisions necessary to understand and coordinate the overall testing effort.

    The plan also makes its assumptions and limitations visible. If the external payment provider's test environment does not become available as expected, the team can identify the affected testing activities, associated project risk, relevant entry criterion, planned milestone, and potential implications for the established exit criteria.

Before the test plan is used as an agreed reference, it should be reviewed by the participants and stakeholders responsible for the relevant testing and project decisions. The review should consider whether the documented arrangements are consistent with the testing objectives, identified risks, available resources, technical dependencies, and applicable project constraints. It should also establish whether responsibilities are understood and whether the planned activities and completion conditions are realistic.

Depending on organizational practices, the review may result in formal approval of the test plan or agreement on the established arrangements through collaborative planning activities. Formal approval is not necessarily required for every testing effort, but the participants should have a shared understanding of the decisions that guide their work and the responsibilities associated with those decisions.

The test plan should be maintained as a **living work product** rather than treated as a document that remains unchanged after its initial preparation. Changes in requirements, application functionality, identified risks, resource availability, technical dependencies, and testing outcomes may affect the validity of previously established planning decisions. When such changes occur, the team should determine which parts of the test plan are affected and whether the established arrangements need to be revised.

| Change or new information | Potentially affected planning areas |
|---|---|
| Modified requirements or application functionality | Test scope, objectives, approach, estimates, priorities, and completion criteria. |
| Newly identified or reassessed product risks | Test objectives, coverage needs, approach, and priorities. |
| Unavailable personnel or testing resources | Resource allocations, estimates, schedules, and activity assignments. |
| Delayed application build or external service availability | Activity dependencies, entry conditions, schedules, and milestones. |
| Actual effort differs significantly from estimated effort | Remaining effort estimates, resource allocations, and planned completion dates. |
| Significant defects or unexpected execution results | Test priorities, confirmation and regression testing activities, schedules, and remaining risk assessments. |
| Revised delivery constraints | Testing scope, available capacity, schedules, and feasibility of achieving the agreed exit criteria. |

Changes to one planning area may affect several others. Updating a scheduled activity without considering its dependencies, resource allocations, and associated completion conditions may introduce inconsistencies into the overall plan. Consequently, maintaining the test plan requires reviewing the relationships between affected planning decisions rather than updating individual entries in isolation.

The following diagram illustrates how established planning decisions may be documented, reviewed, and maintained throughout the testing effort.

```mermaid
flowchart LR
    A[Established Planning Decisions]
    A --> B[Document Test Plan]
    B --> C[Review Planning Arrangements]
    C --> D{Arrangements Agreed?}

    D -->|No| E[Revise Planning Decisions]
    E --> B

    D -->|Yes| F[Use Test Plan to Coordinate Testing]
    F --> G[Review New Information and Changes]
    G --> H{Planning Update Required?}

    H -->|No| F
    H -->|Yes| I[Evaluate Affected Planning Areas]
    I --> E
```

The relationships illustrated in the diagram represent an ongoing planning and maintenance process rather than a mandatory sequence of formal document reviews. The frequency and formality of reviews should reflect the significance of the changes and the coordination needs of the testing effort.

Where the test plan is maintained as a dedicated document, version information and a change history may be used to distinguish its current arrangements from earlier versions. Where planning information is maintained through shared management tools, equivalent traceability may be provided through recorded changes, revision histories, and associated planning records. In either case, significant changes should be identifiable and communicated to the participants and stakeholders affected by them.

!!! example "Maintaining the online shop release test plan"

    During the planned testing period, the team receives confirmation that the external payment provider's test environment will not become available by the end of Day 2 as originally expected.

    The Test Lead reviews the implications of this information with the testers and Integration Specialist. The review identifies that milestone MS-02 will not be achieved as planned and that entry criterion EC-06 remains unsatisfied. The external payment integration tests cannot begin within their originally planned execution period.

    The team reviews the affected planning arrangements and records the following changes.

    | Planning area | Original arrangement | Revised arrangement |
    |---|---|---|
    | Environment availability assumption | External payment environment expected by the end of Day 2. | Original assumption no longer valid. Revised availability remains subject to confirmation. |
    | Project risk R-04 | Potential unavailability of the external payment test environment. | The anticipated environment availability issue has occurred. Its consequences and remaining uncertainties require review. |
    | Milestone MS-02 | External payment environment available by the end of Day 2. | Original target missed. Revised target pending confirmation. |
    | External payment integration testing | Planned for Days 3–4. | Execution period to be revised once environment availability and remaining specialist capacity are confirmed. |
    | Other testing activities | Discount, simulated recovery, and regression testing performed within their planned periods. | Continue or reorganize independent activities where their prerequisites and resource availability permit. |
    | Entry criterion EC-06 | External payment environment must be accessible and appropriately configured. | Criterion remains unchanged and is currently unsatisfied. |
    | Test priorities | Selected payment integration tests assigned High priority. | Priority remains unchanged because the environment issue affects execution feasibility rather than test importance. |
    | Exit criteria | Established execution, coverage, result, defect, and reporting conditions. | Criteria remain unchanged. The feasibility of satisfying them within the planned testing period requires reassessment. |

    Following review of the affected arrangements, the team updates the test plan and its referenced scheduling and risk records. The changes are communicated to the relevant participants and stakeholders so that subsequent testing activities can be coordinated using the current planning information.

    The team records the revision in the test plan's change history.

    | Version | Change | Responsible participant |
    |---|---|---|
    | 0.1 | Initial test plan prepared for review. | Test Lead |
    | 1.0 | Initial planning arrangements reviewed and agreed. | Test Lead |
    | 1.1 | Updated environment availability information, affected schedule arrangements, and associated risk considerations. | Test Lead |

    Updating the test plan does not mean that every affected testing objective or completion criterion has been changed. In this example, the team maintains the established payment testing objectives, priorities, and completion requirements while reviewing the practical arrangements needed to address them. Any subsequent decision to change the testing scope or agreed completion conditions would require separate consideration of its implications and associated risks.

Maintaining a test plan provides continuity between the original planning decisions and the circumstances under which testing is actually performed. A current and accessible plan helps participants coordinate their responsibilities, understand changes to the established arrangements, evaluate testing progress against a shared reference, and make informed decisions when activities cannot be performed as originally intended. While these planning arrangements provide a foundation for organizing and coordinating testing activities, their implementation also requires a consistent approach to handling defects identified during testing. The following chapter, [Defect Management](../defect_management/defect_management.md), examines how defects are reported, classified, tracked, prioritized, and reviewed throughout the testing effort.
