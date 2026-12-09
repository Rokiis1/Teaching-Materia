# Test Planning

## Table of Contents: Test Planning

- [Test Planning and Test Plans](#test-planning-and-test-plans)
- [Test Scope and Objectives](#test-scope-and-objectives)
- [Test Approach](#test-approach)
- [Testing Roles and Responsibilities](#testing-roles-and-responsibilities)
- [Test Environment and Resource Planning](#test-environment-and-resource-planning)
- [Test Estimation](#test-estimation)
- [Test Prioritization](#test-prioritization)
- [Test Scheduling](#test-scheduling)
- [Entry and Exit Criteria](#entry-and-exit-criteria)
- [Test Deliverables](#test-deliverables)

The test strategy establishes the direction for testing, while risk management identifies and assesses risks that influence testing decisions. **Test planning** applies this information to a particular testing effort by establishing practical arrangements for achieving its objectives within the available time, resources, and project constraints. Understanding the distinction between the planning activity and its resulting work product provides a foundation for examining these arrangements.

## Test Planning and Test Plans

**Test planning** is the activity of determining how testing will be organized and carried out to achieve its objectives. As introduced in [Fundamentals of Testing Level 1: Test Process and Activities](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-process-and-activities), it is one of the main activities within the test process. While **test planning is an activity**, a **test plan is a work product** that records the resulting decisions and provides a reference for managing the testing effort **(ISTQB, 2024, Section 5.1.1)**. As discussed in [Fundamentals of Testing Level 1: Testware and Deliverables](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#testware-and-deliverables), a test plan is a form of testware and may also be a deliverable. It may cover a project, test level, release, or iteration and be maintained in a document or appropriate management tools. Planning may begin before all requirements and technical details are known, with broader arrangements refined as the work becomes better understood. The following table distinguishes planning from the related activities introduced in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md) and [Risk Management](../risk_management/risk_management.md).

| Area            | Purpose                                                                                   | Online shop example                                                                                                                  |
|-----------------|-------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Test strategy   | Establish guiding principles and general direction for testing.                           | Concentrate testing effort on significant product risks and automate suitable repeatable regression tests.                           |
| Test approach   | Determine how testing objectives will be addressed through selected testing activities.   | Combine component testing of discount calculation rules with integration and system testing of payment processing.                   |
| Risk management | Identify, assess, and address risks that may affect product quality or project objectives.| Assess the risk of duplicate charges and the potential unavailability of the external payment test environment.                      |
| Test planning   | Establish practical arrangements for performing and coordinating testing activities.      | Assign responsibilities, estimate testing effort, arrange access to payment test environments, and schedule the selected tests.      |
| Test plan       | Document and maintain the decisions established through test planning.                    | Record the agreed scope, selected activities, responsibilities, resources, schedule, and completion criteria for an upcoming release.|

The relationships illustrated in the preceding table do not imply that these decisions are established independently or in a fixed sequence. Test planning may reveal resource limitations that require adjustments to the selected test approach or identify previously unrecognized project risks. Similarly, changes in risk assessments may require the team to revise its testing scope, priorities, or resource allocation. These interdependencies make test planning an iterative activity in which previously established decisions are reviewed and adjusted as necessary. The following diagram illustrates how strategic direction, risk information, and project circumstances contribute to test planning and how the resulting test plan supports the organization and ongoing review of testing activities.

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

The contents of a test plan depend on the scope of the testing effort, application complexity, development approach, identified risks, and documentation requirements. Common elements include **test scope and objectives**, the **test approach**, **roles and responsibilities**, **test environments and resources**, **effort estimates**, **test priorities**, **test schedules**, **entry and exit criteria**, and **test deliverables**. The plan may also document assumptions, constraints, dependencies, and arrangements for monitoring, reporting, and coordinating testing activities. Where relevant information is already maintained in other work products, the test plan may reference them rather than duplicate their contents.

The planning context should identify the applicable test basis, strategy, risk information, release or other testing boundary, and relevant assumptions and constraints. An assumption is a condition treated as true for planning purposes, whereas a constraint limits the available options. For example, expecting access to a payment test service by a particular date is an assumption, while a fixed delivery deadline is a constraint. Recording these conditions and identifying who can review or approve significant changes makes the plan useful when circumstances differ from expectations. Where no separate applicable strategy exists, the plan may establish the necessary strategic and approach decisions directly.

!!! example "Test planning for an online shop release"

    An online shop is preparing a release that introduces changes to discount calculations and integration with an external payment service. The existing test strategy establishes that testing effort should reflect assessed product risks and that suitable regression tests should be automated where practical. During risk management, the team identifies potential failures involving incorrect discount calculations and uncertain payment outcomes, together with a project risk concerning the availability of the external payment test environment. Taking these risks and strategic principles into consideration, the team establishes the following planning decisions for the release.

    | Planning element             | Planning decision                                                                                                                                          |
    | ---------------------------- | -----------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Test scope                   | Include modified discount calculations, payment processing, and affected checkout functionality.                                                           |
    | Test objectives              | Evaluate calculation correctness, payment recovery behavior, and the consistency of transaction and order statuses.                                        |
    | Test approach                | Apply decision table testing to discount eligibility rules, automate component tests, and evaluate payment integration and checkout workflows.             |
    | Roles and responsibilities   | Assign component testing to developers and coordinate integration and system testing among the relevant team members.                                      |
    | Environments and resources   | Use a dedicated test environment with representative customer and order data, simulated payment responses, and access to the external test service.        |
    | Test estimation              | Allocate testing effort for test preparation, execution, defect investigation, confirmation testing, and regression testing.                               |
    | Test prioritization          | Prioritize scenarios involving incorrect order totals, duplicate charges, and inconsistent payment statuses.                                               |
    | Test scheduling              | Begin component testing during development and schedule external payment integration testing when the required environment becomes available.              |
    | Entry and exit criteria      | Begin integration testing when the required application build and test environment are available, and assess remaining product risks before completion.    |
    | Test deliverables            | Produce test cases, automated test scripts, defect reports, test results, and a test completion report.                                                    |
    | Monitoring and communication | Communicate testing progress, discovered defects, blockers, and remaining risks through regular team updates.                                              |

    These decisions are documented in the test plan, which may also reference the existing test strategy, risk register, and other relevant testing work products. If the external payment test environment becomes unavailable, the team reviews the affected planning decisions to determine which activities can proceed under the changed circumstances. Testing of the application's handling of payment responses may continue using simulations, while tests requiring interaction with the actual external service may need to be rescheduled. The test plan is subsequently updated to reflect the revised arrangements and any limitations in the expected testing evidence.

The planning decisions in this example are specific to a release rather than standing rules for the product. Their suitability depends on the boundaries and intended outcomes of that release testing effort, which are expressed through the test scope and objectives.

## Test Scope and Objectives

**Test scope** defines the boundaries of a particular testing effort by identifying the application features, components, behaviors, interactions, and quality characteristics to be evaluated. As introduced in [Fundamentals of Testing Level 1: System Under Test (SUT)](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#system-under-test-sut), testing requires establishing boundaries around the software and its relevant interactions. Depending on the testing objectives, the scope may also specify the test levels, test types, supported configurations, and external integrations to be covered. Since exhaustive testing is generally not feasible, establishing these boundaries involves determining which areas require testing attention and to what extent. As discussed in [Risk Management](../risk_management/risk_management.md), assessed product risks provide an important foundation for these decisions, alongside requirements, application changes, applicable obligations, technical dependencies, and available resources. The following table illustrates how these considerations may influence the test scope for an online shop.

| Consideration                        | Influence on test scope                                                                                     | Online shop example                                                                                             |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Product risks                        | Identify potential failures and consequences that require testing attention.                                | Include payment recovery scenarios because uncertain payment outcomes may result in duplicate charges.          |
| Requirements and acceptance criteria | Establish the specified functionality and quality characteristics that need to be evaluated.                | Include supported discount eligibility and calculation rules.                                                   |
| Application changes                  | Identify new, modified, and potentially affected functionality.                                             | Include modified discount calculations and their effects on checkout totals.                                    |
| Technical dependencies               | Identify relevant interactions between components, systems, and external services.                          | Include interactions between payment processing and order management.                                           |
| Previous defects and incidents       | Identify areas that may require additional examination or regression testing.                               | Include regression tests for previously reported incorrect order statuses.                                      |
| Applicable obligations               | Identify mandatory testing activities arising from contractual, regulatory, or organizational requirements. | Include applicable checks concerning the protection of customer and payment information.                        |
| Project constraints                  | Influence the feasibility of the planned testing scope and the extent of achievable coverage.               | Identify integration testing limitations if access to the external payment test environment cannot be obtained. |

To make the boundaries of a testing effort explicit, the test scope is commonly expressed through **in-scope** and **out-of-scope** items, distinguishing what is included in the current testing effort from what is excluded. Exclusions may concern functionality planned for a later release, application areas not affected by the changes, unsupported configurations, or testing activities assigned to another team. The test plan should clarify the reasons for significant exclusions and, where appropriate, identify whether excluded items will be addressed through separate testing activities or remain untested. Since project constraints may limit achievable coverage without removing the underlying product risks, any resulting limitations in testing evidence should be identified and communicated. The following example illustrates how these boundaries can be established and justified for a particular release.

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

A distinction should also be made between agreed scope and proposed extensions. For example, focused cart performance, security, browser compatibility, or checkout usability checks may be proposed after reviewing the product strategy and applicable quality requirements. Such proposals should identify the relevant objectives, required expertise, environments, and additional effort before being incorporated into the committed scope. The six objectives and resource allocation used in the following examples do not include these proposed extensions. Developer-led testing and business acceptance activities may also be coordinated with the release testing effort without being included in its dedicated testing capacity.

Clearly documenting the scope boundaries and their justification helps manage **scope creep**, which occurs when additional work is introduced beyond the agreed scope without appropriate review and adjustment of planning decisions. However, managing scope creep does not mean that the established scope must remain unchanged throughout the testing effort. New requirements, previously unidentified risks, discovered defects, or unexpected dependencies may require its revision. Proposed changes should therefore be evaluated in terms of their effects on testing objectives, required effort, resources, schedules, and remaining risks before the relevant planning decisions are updated.

While test scope establishes what will be tested, **test objectives** describe what testing aims to accomplish. As discussed in [Test Objectives](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#test-objectives), testing may seek to evaluate work products, identify defects, achieve specified coverage, reduce product risks, and provide information about software quality. During test planning, these broader purposes are translated into objectives relevant to a particular application, release, or testing effort. Such objectives should be sufficiently clear and assessable to guide the selection of testing activities and the evaluation of their results. For example, an objective to evaluate whether duplicate charges are prevented when payment responses are lost provides clearer direction than a general objective to evaluate payment processing because it identifies the specific behavior to examine and connects the intended testing evidence to a product risk. The following example illustrates how such objectives can be established for a particular release.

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

    These objectives provide a foundation for selecting relevant test conditions, scenarios, test cases, and other testing activities. Associating objectives with identified product risks helps the team understand why particular areas require testing attention and reconsider the selected activities if risk assessments change. However, test objectives do not necessarily need to correspond to individual risk register entries, as they may also arise from requirements, applicable obligations, or other testing needs.

The test scope and objectives provide a foundation for establishing other planning decisions, particularly those concerning how testing will be performed and how its completion will be evaluated. The **test approach** determines which testing activities, methods, and techniques will be used to address the objectives within the established scope, while **exit criteria** define the conditions used to evaluate whether agreed completion requirements have been satisfied. Although these planning elements serve distinct purposes, they collectively connect the boundaries and intended outcomes of testing with the activities performed and the evidence obtained. The following diagram illustrates these relationships.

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

Test scope, objectives, approach, and exit criteria are interrelated and may be refined together rather than established in a mandatory sequence. Establishing what needs to be examined and achieved provides a foundation for determining how testing should be carried out. The following section examines how these considerations influence the selection and refinement of the test approach during test planning.

## Test Approach

A **test approach** establishes how testing activities are selected and organized, as discussed in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md). During test planning, an applicable test approach is adopted or refined according to the scope, objectives, assessed risks, development practices, and practical constraints of the particular testing effort. Where an applicable test strategy already provides sufficient direction, the test plan may reference it and record only the additional decisions, adaptations, or justified deviations. Where such direction is unavailable or insufficient, the necessary approach decisions may be established directly during test planning. Depending on the nature and complexity of the testing effort, decisions concerning test levels, types, layers, design techniques, and execution methods should provide sufficient direction for test analysis, design, implementation, and execution without requiring every test case to be specified in advance. The approach should also establish how static testing, development collaboration, and change-related testing will support the objectives. The following example illustrates how these decisions can be combined for a release.

!!! example "Refining the test approach for an online shop release"

    Based on the established test scope and objectives, the online shop team refines its test approach for the release involving changes to discount calculations and integration with an external payment service. The team applies a risk-based approach to concentrate testing on financial correctness, payment recovery, and transaction consistency, while retaining appropriate regression coverage of affected functionality.

    | Related test objectives | Test focus                                                                          | Test level         | Test type               | Test layer     | Test design technique or practice               | Test execution       |
    |-------------------------|-------------------------------------------------------------------------------------|--------------------|-------------------------|----------------|-------------------------------------------------|----------------------|
    | OBJ-01                  | Discount calculation rules                                                          | Component          | Functional              | Not applicable | Decision table testing, boundary value analysis | Automated            |
    | OBJ-02                  | Shopping cart and checkout totals                                                   | System             | Functional              | API            | Decision table testing, boundary value analysis | Automated            |
    | OBJ-02                  | Presentation of calculated totals                                                   | System             | Functional              | UI             | Equivalence partitioning                        | Manual and automated |
    | OBJ-03, OBJ-04          | Recovery and status consistency under simulated payment failures                    | System             | Functional, reliability | API, database  | State transition testing, error guessing        | Manual and automated |
    | OBJ-03                  | Prevention of duplicate charges following uncertain payment outcomes and retries    | System integration | Functional, reliability | API            | State transition testing                        | Manual and automated |
    | OBJ-04                  | Payment and order status consistency during recovery                                | System integration | Functional, reliability | API            | State transition testing                        | Manual and automated |
    | OBJ-05                  | Existing affected checkout functionality                                            | System             | Functional, regression  | API, UI        | Reuse of existing test cases                    | Automated            |
    | OBJ-05                  | Unexpected behavior within affected checkout workflows                              | System             | Functional              | UI             | Exploratory testing                             | Manual               |
    | OBJ-06                  | Retention and presentation of customer profile display preferences                  | System             | Functional, regression  | UI             | Equivalence partitioning                        | Manual               |

    The approach also includes reviewing modified discount requirements and payment integration specifications to identify ambiguities, inconsistencies, and missing conditions before the corresponding dynamic tests are performed. To evaluate payment processing and recovery behavior under controlled failure conditions, selected scenarios may initially be tested using a simulated payment service. However, the evidence obtained through simulation complements rather than replaces testing against the actual external service, which is required to evaluate integration behavior under the agreed conditions.

The test plan should also establish the triggers for recurring testing activities. A new build may require smoke testing before broader execution, a limited change may justify focused sanity checks, and an implemented correction requires appropriate confirmation testing and consideration of regression testing. The scope of regression testing should reflect the impact of the change, including relevant non-functional characteristics. Where developers perform component and component integration testing separately, the plan should identify the evidence expected from those activities and how it will inform subsequent testing. Similarly, business acceptance testing may be coordinated separately while using system testing evidence to support acceptance decisions.

The selected test approach may require refinement as functionality, risk assessments, dependencies, or resource availability change. Applying and maintaining the approach requires a clear distribution of responsibilities and effective coordination among the participants involved in the testing effort. The following section examines how these organizational arrangements are established during test planning.

## Testing Roles and Responsibilities

**Testing roles and responsibilities** establish who will coordinate testing, perform individual activities, provide technical support, review testing outcomes, and participate in decisions concerning the testing effort. Organizing these responsibilities also involves establishing decision authority, assigning specific activities, coordinating dependencies and handovers, and defining arrangements for communication, conflict resolution, and escalation. The following diagram illustrates the main considerations involved in organizing testing responsibilities.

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

Within these organizational arrangements, a distinction is commonly made between the **test management role** and the **testing role**. The test management role primarily focuses on test planning, monitoring, control, and completion, while the testing role primarily focuses on test analysis, design, implementation, and execution **(ISTQB, 2024, Section 1.4.3)**. Fulfilling these responsibilities also requires collaboration with participants whose primary responsibilities may concern development, requirements, infrastructure, or product decisions. The following table summarizes common roles and their contributions to the testing effort.

| Role                      | Common testing-related responsibilities                                                                                                                                                        |
| ------------------------- | -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Test Manager / Test Lead  | Plans and coordinates testing, establishes resource requirements, monitors progress and risks, and communicates testing status and limitations.                                                |
| Tester                    | Analyzes the test basis, identifies test conditions, designs and implements tests, prepares test data, executes tests, evaluates results, and reports defects.                                 |
| Developer                 | Performs component and component integration testing, investigates reported defects, implements corrections, and supports technical testing activities.                                        |
| Test Automation Engineer  | Develops and maintains automated tests, supporting frameworks, and mechanisms for repeatable test execution and result collection.                                                             |
| Business Analyst          | Clarifies requirements, acceptance criteria, business rules, and expected application behavior.                                                                                                |
| Product Owner             | Clarifies product objectives and priorities, supports decisions concerning testing scope, and participates in the evaluation of product risks and acceptance requirements.                     |
| Infrastructure Specialist | Supports application deployment, environment configuration, access management, and the availability of technical infrastructure and supporting services.                                       |
| Specialist Tester         | Performs testing activities requiring specialized knowledge, such as security, performance, or accessibility testing.                                                                          |
| Other Stakeholders        | Provide relevant information, review testing outcomes, and participate in decisions concerning product quality, remaining risks, and release readiness according to their assigned authority.  |

These roles represent common organizational arrangements rather than a mandatory set of job positions. Depending on the team's structure, development approach, available expertise, and selected test levels and types, responsibilities may be distributed among different individuals or combined within the same role. A smaller team may distribute testing responsibilities among developers, testers, and a product owner, while a larger project may involve dedicated test management, automation, infrastructure, and specialist testing teams. Regardless of the organizational arrangement, testing responsibilities are not restricted to individuals with testing-related job titles. For example, developers may design and execute automated tests, product representatives may participate in acceptance testing, and testers may contribute to requirements reviews and discussions about application design.

While testing roles establish the general responsibilities of project participants, **test governance** establishes the decision authority and processes through which testing is directed and managed. Governance arrangements determine who may approve changes to the testing scope, authorize resource allocations, approve the conclusion of testing when exit criteria remain unmet, or accept remaining product risks. Responsibility for performing or coordinating testing activities does not necessarily include authority to make these decisions, which may instead be assigned to designated individuals, management roles, or governance bodies according to the organizational and project context.

General responsibilities and decision authority provide a foundation for establishing specific **activity assignments**. During test planning, these assignments identify who holds primary responsibility for each planned activity, whose contributions are required, what outcome is expected, and who reviews or approves that outcome where necessary. The following example illustrates how activity assignments can be established according to the scope, objectives, and approach of a particular testing effort.

!!! example "Assigning testing responsibilities for an online shop release"

    Based on the previously established test scope, objectives, and approach for the online shop release involving changes to discount calculations and integration with an external payment service, the team assigns responsibilities for performing and supporting the planned testing activities.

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

Although activity assignments establish who performs and supports the planned work, activities involving multiple participants or shared resources also require appropriate coordination arrangements. **Test coordination** involves aligning testing activities, responsibilities, dependencies, and shared resources throughout the testing effort. An important aspect of coordination is establishing appropriate **handovers** between participants when an activity depends on information, work products, resources, or technical conditions provided by others. During test planning, the team should identify what must be provided, who is responsible for providing it, who requires it, and which subsequent activities depend on its availability. The following table illustrates common coordination and handover arrangements within the online shop testing effort.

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

Coordination arrangements become particularly important when dependencies extend beyond the testing team's direct control, such as when activities require contributions from other teams or external service providers. Where significant dependencies or potential blockers have been identified, test planning should establish who will coordinate their resolution, which alternative arrangements may be considered, and how any resulting limitations will be evaluated and communicated. The following example illustrates how these responsibilities may be established in response to an identified project risk.

!!! example "Coordinating responsibilities when payment testing is blocked"

    Returning to project risk R-04 from the [Risk Management](../risk_management/risk_management.md) chapter, the team has identified the possibility that the external payment test environment may be unavailable when integration testing is scheduled. To prepare for this possibility, the test plan establishes the following coordination arrangements.

    | Participant               | Assigned responsibility                                                                                                                                |
    | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | Infrastructure Specialist | Confirm access to the external payment test environment and coordinate resolution of environment-related problems.                                     |
    | Developer                 | Provide technical information about payment integration behavior and support alternative testing arrangements where appropriate.                       |
    | Tester                    | Identify affected tests, record unavailable testing capabilities, and determine which planned tests can still be performed.                            |
    | Test Lead                 | Coordinate the response to the blocker, review its effect on the testing effort, and communicate significant limitations to relevant stakeholders.     |
    | Checkout Product Owner    | Review the implications of missing payment testing evidence for the associated product risk and participate in decisions within the assigned authority.|

    Once the external payment test environment becomes available, the infrastructure specialist communicates its readiness to the tester and test lead. Before resuming the affected testing activities, the participants confirm that the required application build, environment configuration, test data, and access arrangements remain suitable. If failures are subsequently identified, testers and developers coordinate their investigation, the availability of corrected builds, and the required confirmation and regression testing. Environment restoration and defect correction establish conditions for subsequent testing but do not themselves provide evidence that the affected tests have passed.

Effective coordination depends on clearly established **communication responsibilities and methods**. During test planning, the team should determine who communicates testing progress, discovered defects, significant blockers, changes to planning decisions, and remaining risks, together with the intended recipients, communication channels, and reporting frequency. The selected methods should reflect the purpose, urgency, and complexity of the information being exchanged. Direct discussions may support requirements clarification and defect investigation, while shared work items preserve supporting evidence, agreed actions, and assigned responsibilities. Meetings may facilitate coordination and decisions involving several participants, whereas dashboards and reports provide shared visibility into testing progress and outcomes. Regardless of the communication method used, significant decisions should be recorded and made accessible to the affected participants.

Communication arrangements should also support **conflict resolution and escalation**, as participants may have different interpretations of requirements, observed application behavior, defect severity, testing priorities, or remaining risks. During test planning, the team should establish how disagreements will be addressed, who has the authority to resolve them, and under which circumstances escalation is required. Disagreements should be evaluated against the relevant test basis, available testing evidence, established objectives, and associated risks. Where an agreement cannot be reached within the required time, a decision exceeds the authority of the participants involved, or a significant problem requires immediate intervention, the issue should be communicated through the agreed escalation route rather than deferred until the next scheduled progress update. The practical application of these arrangements is examined in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

Responsibilities and coordination arrangements may require adjustment as the testing effort evolves. Their feasibility depends on the technical conditions and supporting resources available to participants, which are examined in the following section.

## Test Environment and Resource Planning

A **test environment** consists of the hardware, software, configurations, infrastructure, and supporting systems used to perform testing activities under defined conditions. **Testing resources** represent a broader category that includes test environments, personnel, tools, data, time, and other assets required to prepare, perform, and evaluate testing activities. During test planning, these requirements are identified according to the test scope, objectives, approach, and project circumstances. Early identification helps assess the feasibility of the planned activities and reduces the risk of delays or unreliable testing results caused by unavailable or unsuitable resources.

The composition and configuration of a test environment depend on the nature of the application and the selected testing activities. Component testing may require an isolated execution environment with appropriate development and testing tools, whereas system testing may require a deployed application with configured databases, supported client applications, and relevant supporting services. System integration testing may additionally require access to external systems and interfaces. These differing requirements may necessitate several test environments or configurations rather than a single environment shared by all testing activities. The following table illustrates common test environment components and supporting resources, together with their purposes and possible applications within an online shop.

| Category                        | Purpose                                                                                          | Online shop example                                                                                      |
| ------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Hardware and infrastructure     | Provide the technical infrastructure required to deploy, access, and execute the software.       | Application servers, computers, mobile devices, and network connections.                                 |
| Application builds              | Provide identifiable versions of the software to be evaluated.                                   | A release candidate containing modified discount calculation and payment recovery functionality.         |
| Software and configurations     | Establish the software conditions under which testing activities are performed.                  | Supported browsers, operating systems, database versions, application settings, and enabled features.    |
| Supporting systems and services | Enable testing of interactions between the application and its dependencies.                     | Authentication services, order processing components, and external payment services.                     |
| Test data                       | Provide the inputs and application states required for testing.                                  | Customer accounts, product records, discount configurations, orders, and payment test data.              |
| Testing tools                   | Support test preparation, execution, investigation, monitoring, and reporting.                   | Test management tools, API clients, automation frameworks, and diagnostic tools.                         |
| Documentation and test basis    | Provide information needed to prepare tests and evaluate application behavior.                   | Requirements, acceptance criteria, calculation rules, API specifications, and architecture descriptions. |
| Personnel and expertise         | Provide the knowledge and capabilities required to perform testing activities.                   | Testers, developers, automation engineers, infrastructure specialists, and integration specialists.      |
| Time and availability           | Provide sufficient opportunities to prepare and perform the planned activities.                  | Allocated working time and agreed periods of access to shared environments and external services.        |

In addition to determining the required environment components and supporting resources, test planning involves deciding how test environments will be allocated and managed. Test environments may be **dedicated** to particular testing activities or **shared** among teams and activities. The following table compares these arrangements and the trade-offs associated with their use.

| Consideration         | Dedicated environment                                                                          | Shared environment                                                                       |
|-----------------------|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Availability          | Reserved for an assigned team or testing purpose.                                              | Access may need to be coordinated among multiple participants.                           |
| Configuration control | Changes can be managed according to the needs of the assigned testing activities.              | Configuration changes may affect several teams or activities.                            |
| Test data isolation   | Data can generally be prepared and maintained with greater independence.                       | Data changes may interfere with other testing activities.                                |
| Reproducibility       | Controlled conditions may make unexpected results easier to reproduce.                         | Concurrent activities may introduce additional variability.                              |
| Resource requirements | May require additional infrastructure and maintenance effort.                                  | Infrastructure and maintenance resources may be shared.                                  |
| Typical application   | Controlled performance testing, isolated integration testing, or repeatable automated testing. | Collaborative system testing or testing activities coordinated across development teams. |

Neither arrangement is universally preferable, as the appropriate choice depends on the testing objectives, required level of control, available infrastructure, and potential consequences of interference between testing activities. Where shared environments are used, the test plan may need to establish access arrangements, deployment schedules, configuration ownership, and mechanisms for preventing conflicts involving test data and execution activities.

Regardless of whether an environment is dedicated or shared, another important consideration is **test environment representativeness**, which concerns how closely the testing conditions reflect those relevant to the intended use of the application and the established testing objectives. Rather than reproducing every characteristic of the production environment, a representative test environment should reproduce those significant to the behaviors and quality characteristics being evaluated. For example, evaluating discount calculation correctness may not require production-scale infrastructure, whereas performance testing may require representative processing capacity, data volumes, network conditions, and workload characteristics. Significant differences in application configurations, infrastructure capacity, external service behavior, or available data should therefore be identified during planning and considered when interpreting testing results. Where these differences limit the evaluation of identified product risks, the resulting limitations in testing evidence should be recorded and communicated to relevant stakeholders.

Establishing representative testing conditions may be particularly challenging when the application depends on external systems. Where access to an actual supporting system is unavailable or particular failure conditions are difficult to reproduce, teams may use **simulated services**, test doubles, or other controlled mechanisms to reproduce relevant responses and interactions. Given the limitations of simulation discussed in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md), the test plan should distinguish between activities that can be performed using simulated interactions and those that require access to actual supporting systems. The following example illustrates how these considerations influence environment requirements for a particular testing effort.

!!! example "Establishing environment requirements for payment and discount testing"

    Based on the previously established test objectives and approach for the online shop release involving changes to discount calculations and integration with an external payment service, the team identifies the environment requirements for the planned testing activities.

    | Testing activity                                              | Required environment or capability                                                                                 | Purpose                                                                                          |
    |---------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
    | Component testing of discount calculation rules               | Component execution environment with suitable testing frameworks and controlled input data.                        | Evaluate calculation rules independently of the complete application.                            |
    | Component integration testing of payment and order processing | Configured internal components with controlled transaction states.                                                 | Evaluate interactions between internal payment and order processing components.                  |
    | System testing of shopping cart and checkout functionality    | Deployed online shop, supported browsers, configured application services, and prepared test data.                 | Evaluate discount calculations and checkout behavior within the integrated application.          |
    | System testing of uncertain payment outcomes                  | Deployed application with controlled payment service simulation capabilities.                                      | Examine payment recovery behavior under selected communication failures and uncertain outcomes.  |
    | System integration testing with the external payment service  | Configured application integration and access to the actual external provider's test environment.                  | Evaluate interactions with the external payment service under supported testing conditions.      |
    | Automated regression testing                                  | Suitable execution environment, automation tools, controlled application configurations, and repeatable test data. | Repeatedly evaluate selected existing functionality following application changes.               |

    These arrangements address project risk R-04 from [Risk Management](../risk_management/risk_management.md) by allowing selected recovery tests to proceed independently of the external provider. Tests requiring actual service interactions remain outstanding if access is unavailable.

Preparing suitable technical environments also requires identifying appropriate **test data** according to the testing objectives and selected test approach. Test data may include input values, existing application records, configuration values, user accounts, and application states required to examine particular conditions. Its preparation should consider the selected test design techniques, expected application behavior, dependencies between records, and the ability to reproduce relevant starting conditions. During test planning, the team should identify the required categories of data, their sources, preparation responsibilities, and any restrictions affecting their availability or use. The following table illustrates how different testing activities within the online shop influence test data requirements.

| Testing area           | Required test data                                                                                        | Purpose                                                                         |
| ---------------------- | --------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Discount eligibility   | Customer accounts, products, and discount configurations representing eligible and ineligible conditions. | Evaluate the application of specified eligibility rules.                        |
| Discount calculations  | Product prices, quantities, discount values, and relevant boundary values.                                | Evaluate calculation correctness under selected input conditions.               |
| Checkout functionality | Prepared shopping carts, customer information, and supported delivery and payment configurations.         | Establish suitable starting conditions for checkout testing.                    |
| Payment recovery       | Test payment credentials, transaction identifiers, and controlled payment and order states.               | Examine uncertain payment outcomes and recovery behavior.                       |
| Customer profile       | Prepared customer accounts with specified display preferences.                                            | Evaluate whether preferences are retained and displayed correctly.              |
| Regression testing     | Repeatable data sets representing selected existing application conditions.                               | Support consistent execution of regression tests following application changes. |

**Test data management** involves protecting sensitive information and maintaining reproducible starting conditions. Where personal or confidential information is involved, teams should use synthetic, anonymized, or otherwise appropriately protected data and control access according to applicable requirements. Since completing a purchase may change an order status, reduce stock, or consume a single-use discount, the team should also establish mechanisms for independently preparing, restoring, or recreating data where practical, particularly for repeatable automated tests and shared environments.

Alongside environment and test data requirements, the team must identify suitable **testing tools** according to the planned activities and the capabilities required to perform them. Tool selection should consider compatibility with the application, available expertise, maintenance requirements, integration with existing tools, and associated costs. During test planning, the emphasis is on establishing which tool capabilities are required, whether suitable tools are already available, and what additional arrangements are needed to support their use. The following table illustrates common categories of testing tools and their possible applications within an online shop.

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

Selecting appropriate tools establishes the required testing capabilities, but the team must also ensure that these tools are available, correctly configured, suitable for their intended purpose, and supported by participants with the necessary expertise. Automated testing may additionally require maintained test scripts, supporting frameworks, execution infrastructure, and mechanisms for managing test data and collecting results. The effort and resources required to establish and maintain these capabilities should be considered when planning the corresponding testing activities.

Before the relevant testing activities begin, the team should assess **test environment readiness** by confirming that the required environment, application build, configurations, supporting services, test data, tools, and access arrangements are available and suitable for the planned activities. The conditions used to evaluate readiness should be identified during test planning and may form part of the entry criteria for particular testing activities. Readiness should be evaluated against the requirements of those activities because an environment may be suitable for one activity while lacking capabilities required for another. The following diagram illustrates how environment and resource requirements guide the preparation and evaluation of testing conditions.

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

Preparation activities may occur concurrently. If readiness requirements are unmet, the team identifies affected activities and evaluates whether missing prerequisites can be resolved or suitable alternatives established.

!!! example "Evaluating test environment readiness for an online shop release"

    Before beginning the planned system and system integration testing activities, the team evaluates whether the required environment and supporting resources are available and suitable.

    | Readiness check                                                   | Status    | Notes                                                                    |
    | ----------------------------------------------------------------- | --------- | ------------------------------------------------------------------------ |
    | Required application build is deployed and identifiable.          | Ready     | The designated release candidate is available.                           |
    | Required application configurations are established.              | Ready     | Discount and payment configurations are prepared.                        |
    | Supported browsers and application interfaces are accessible.     | Ready     | Required system testing interfaces are available.                        |
    | Customer accounts, products, and discount test data are prepared. | Ready     | Required starting conditions can be established.                         |
    | Payment simulation capabilities are available.                    | Ready     | Selected payment responses and communication failures can be reproduced. |
    | External payment provider test environment is accessible.         | Not ready | Access to the external provider's test environment remains unavailable.  |
    | Required testing tools and execution frameworks are available.    | Ready     | Manual and automated testing tools are configured.                       |
    | Required participants have appropriate access permissions.        | Ready     | Access to the available environment and tools has been confirmed.        |

    The readiness assessment indicates that discount testing, checkout testing, and selected payment recovery tests using simulated responses can proceed, provided that any other applicable entry criteria are satisfied. Activities requiring interaction with the actual external payment service remain blocked. Rather than treating the entire environment as unavailable, the team records the missing prerequisite, coordinates its resolution with the responsible participants, and reviews the affected testing arrangements. The environment is therefore considered ready for those activities whose environment and resource requirements are satisfied.

Although the preceding example illustrates readiness assessment before testing begins, the suitability of testing conditions must be maintained throughout the testing effort. New application builds, configuration changes, data modifications, service interruptions, and changes in access arrangements may affect previously established readiness conditions. Maintaining identifiable application versions, relevant configuration information, environment ownership, and known limitations helps teams reproduce testing conditions and investigate unexpected results. Significant changes should therefore prompt a reassessment of the affected readiness conditions.

Identifying and preparing the required resources establishes what is needed to support the planned testing activities, while **resource allocation** determines how available personnel, environments, tools, and other resources will be distributed among those activities. When allocating personnel, an important distinction is made between **estimated effort**, which represents the amount of work expected to be required, and **available capacity**, which represents the working time that participants can dedicate to the testing effort after accounting for their other responsibilities. Comparing these values helps assess the feasibility of the planned work, although sufficient overall capacity does not necessarily ensure that the required expertise is available or that individual activities can be performed within the required timeframes. Resource allocation should therefore also account for expertise, competing responsibilities, access restrictions, and activity dependencies. The following example illustrates how estimated effort and available capacity can be used to establish an initial resource allocation.

!!! example "Allocating resources for an online shop release"

    Returning to the online shop release involving discount calculations and payment processing, the team establishes an initial allocation of personnel by comparing provisional activity estimates with the available working capacity of each participant. The resulting allocation is presented in the following table, with all values expressed in person-hours.

    | Testing activity                                      | Tester A | Tester B | Integration Specialist | Test Lead | Total allocated effort |
    | ----------------------------------------------------- | -------- | -------- | ---------------------- | --------- | ---------------------- |
    | Test analysis and design                              | 6        | 4        | 0                      | 2         | 12                     |
    | Environment and test data preparation                 | 2        | 2        | 4                      | 0         | 8                      |
    | Discount calculation and checkout testing             | 12       | 4        | 0                      | 0         | 16                     |
    | Payment integration and recovery testing              | 0        | 12       | 12                     | 0         | 24                     |
    | Selected regression testing                           | 8        | 4        | 0                      | 0         | 12                     |
    | Defect investigation support and confirmation testing | 4        | 4        | 0                      | 0         | 8                      |
    | Test monitoring and completion reporting              | 0        | 0        | 0                      | 4         | 4                      |
    | **Total allocated effort**                            | **32**   | **30**   | **16**                 | **6**     | **84**                 |
    | Available capacity                                    | 32       | 32       | 16                     | 8         | 88                     |
    | **Remaining capacity**                                | **0**    | **2**    | **0**                  | **2**     | **4**                  |

    The allocation indicates that the estimated work can be distributed within the available working capacity, leaving four person-hours of unallocated capacity. However, Tester A and the Integration Specialist have no remaining capacity. If payment integration testing requires additional specialist effort, the unused capacity of Tester B or the Test Lead may not compensate for the shortage because the additional work may require specific technical expertise. Furthermore, although the allocation establishes how the estimated work may be distributed, it does not determine when individual activities can be performed. Establishing a feasible testing schedule also requires consideration of environment availability, activity dependencies, participant availability at particular times, and test priorities. The allocation therefore provides an input for scheduling rather than establishing a complete execution schedule.

Resource allocations should be reviewed as estimates, availability, objectives, or project circumstances change. Where resources are insufficient, the team may arrange additional capacity, adjust the test approach, extend the testing period, or review the scope with stakeholders, taking account of product risks and applicable obligations. Since the feasibility of these arrangements depends on the anticipated amount and complexity of the work, resource allocation and test estimation are closely related and may be refined together. The following section examines the considerations and techniques involved in establishing test estimates.

## Test Estimation

**Test estimation** involves forecasting the effort, duration, and cost required to carry out a defined scope of testing. These estimates support realistic planning decisions and may be refined as additional information becomes available about the application, identified risks, and complexity of the planned work. Establishing and interpreting test estimates requires distinguishing between **effort**, **duration**, **capacity**, and **cost**, which represent different but interrelated aspects of the planned testing effort. The following table illustrates these distinctions.

| Concept  | Description                                                                                                                                      | Example                                                                                                     |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Effort   | The amount of work required to complete an activity, commonly expressed in person-hours or person-days.                                          | Preparing and executing payment recovery tests requires an estimated 40 person-hours.                       |
| Duration | The elapsed time required to complete an activity, considering resource availability, dependencies, and opportunities for parallel execution.    | Payment recovery testing is expected to take five working days.                                             |
| Capacity | The amount of working time or other resource availability that can be allocated to the planned activities within a defined period.               | Two testers can each dedicate 20 person-hours to release testing during a working week.                     |
| Cost     | The estimated financial expenditure associated with performing the planned activities.                                                           | Personnel costs, testing tool licenses, infrastructure costs, and external payment testing service charges. |

An estimated effort of 40 person-hours does not necessarily mean that testing can be completed within five working days by one tester or within two and a half working days by two testers. Increasing the number of participants does not necessarily reduce duration proportionally, as the time required depends on participant availability, required expertise, coordination needs, activity dependencies, and opportunities for concurrent execution.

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

Estimates should identify their scope, units, assumptions, and exclusions so that they can be compared with actual effort on a consistent basis. For example, the 84 person-hours allocated in the preceding release example represent the dedicated testing participants rather than the total effort of every developer, infrastructure specialist, and business representative involved in the release. Where financial planning is required, personnel effort can be converted into estimated cost using applicable rates, with additional costs for tools, infrastructure, and external services accounted for separately.

These factors should be considered when selecting an estimation technique and interpreting its results. For example, historical measurements may be less representative when the application introduces unfamiliar technology or substantially different testing requirements, while estimates based solely on the number of test cases may overlook differences in test complexity, preparation effort, and the investigation of unexpected results. Depending on the available information and characteristics of the planned work, estimation techniques may rely on historical measurements, observations from ongoing activities, or the judgement of people familiar with the work. Common techniques include **estimation based on ratios**, **extrapolation**, **Wideband Delphi**, and **three-point estimation** **(ISTQB, 2024, Section 5.1.4)**.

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
    | Tester                 | 8 person-hours   | Required transaction data and payment simulation capabilities are already available.   |
    | Developer              | 10 person-hours  | Additional preparation is required to establish suitable transaction states.           |
    | Integration Specialist | 12 person-hours  | Payment simulation capabilities require configuration and verification before testing. |

    During the estimation discussion, the participants identify that their estimates differ partly because they include different preparation activities. The team confirms that payment simulation capabilities are available but that additional transaction data preparation and configuration verification are required. Based on this shared understanding of the work and its prerequisites, the participants independently revise their estimates.

    | Participant            | Revised estimate |
    |------------------------|------------------|
    | Tester                 | 10 person-hours  |
    | Developer              | 10 person-hours  |
    | Integration Specialist | 10 person-hours  |

    The team records an agreed estimate of 10 person-hours together with the assumptions concerning environment availability, transaction data preparation, and the scope of the selected payment recovery tests. Recording these assumptions provides a basis for reviewing the estimate if the circumstances under which the work will be performed subsequently change.

A commonly used variant of Wideband Delphi in Agile development is **Planning Poker**, in which participants independently select estimation values from a predefined set of cards or their digital equivalents. The selected values are revealed simultaneously to prevent participants from being influenced by one another's initial estimates. Participants discuss the reasons for significant differences and repeat the estimation process until sufficient agreement is reached. Depending on the team's estimation practices, the selected values may represent relative effort, such as story points, rather than absolute effort expressed in person-hours or person-days.

While Wideband Delphi and Planning Poker use collaborative expert judgement to establish estimates, uncertainty can also be addressed by considering how the required effort may vary under different circumstances. **Three-point estimation** establishes three estimates that reflect favorable, most likely, and unfavorable conditions under which the planned work may be performed. These estimates are commonly expressed using the following categories.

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
    | Optimistic  | 6 person-hours   | The environment and test data are ready, and testing proceeds without significant interruptions.        |
    | Most likely | 9 person-hours   | Some additional configuration, data preparation, and investigation are required.                        |
    | Pessimistic | 18 person-hours  | Significant technical problems require additional preparation, investigation, and repeated execution.   |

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

Each of the estimation techniques examined in this section provides a different basis for establishing estimates. Selecting an appropriate technique depends on the available information, characteristics of the planned work, and level of detail required. The following table summarizes their main differences, suitable circumstances, and limitations.

| Estimation technique       | Estimation basis                                             | Suitable circumstances                                                              | Main limitation                                                                                         |
|----------------------------|--------------------------------------------------------------|-------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Estimation based on ratios | Historical relationships between measurable quantities.      | Initial estimation when comparable historical information is available.             | Historical relationships may not represent the current testing effort.                                  |
| Extrapolation              | Measurements obtained from completed comparable activities.  | Updating estimates when representative progress information becomes available.      | Remaining activities may differ from the completed activities.                                          |
| Wideband Delphi            | Independent estimates and collaborative expert judgement.    | Estimating complex or unfamiliar work that benefits from multiple perspectives.     | Estimates remain dependent on participant knowledge and judgement.                                      |
| Three-point estimation     | Optimistic, most likely, and pessimistic estimates.          | Estimating activities with meaningful uncertainty.                                  | Results depend on the suitability of the three underlying estimates and the selected calculation method.|

Estimates reflect the information and assumptions available when they are established rather than guaranteeing the actual effort, duration, or cost of testing. To account for this uncertainty, the team may establish **contingency**, which represents an additional allowance for potential work, delays, or costs arising from unexpected defects, environment problems, changes in requirements, or other circumstances affecting the planned activities. The amount of contingency should reflect identified uncertainties and their potential consequences without duplicating work already included in the estimate, such as anticipated defect investigation and confirmation testing. Contingency should be distinguished from unallocated resource capacity, which represents available working time that has not yet been assigned to planned activities. As illustrated in [Test Environment and Resource Planning](#test-environment-and-resource-planning), unused capacity may not accommodate additional work requiring specialized expertise or other unavailable resources. As testing progresses, comparing estimated and actual effort helps explain deviations, refine estimates and contingency, and improve future estimation practices. Where revised estimates reveal resource constraints, the team may need to reconsider testing priorities, just as established priorities may influence the extent of work to be estimated. The following section examines how test prioritization supports these planning decisions.

## Test Prioritization

**Test prioritization** establishes the relative importance of selected tests to guide their execution order and the distribution of testing effort according to the established testing objectives. It is particularly important when time and resource constraints prevent all selected tests from being executed immediately or within the available testing period. Establishing priorities helps the team obtain important testing evidence earlier, identify significant defects sooner, and make informed decisions about the remaining testing activities. Common approaches include **risk-based prioritization**, **requirements-based prioritization**, and **coverage-based prioritization** **(ISTQB, 2024, Section 5.1.5)**.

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

    The following matrix records the requirements addressed by each test.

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

    The online shop team decides to combine the significance of a test's contribution to evaluating identified product risks with the importance of the requirements it addresses. For this purpose, the team establishes a risk-related rating that considers both the assessed product risk and the significance of the evidence expected from the individual test rather than directly reproducing the assessed risk level recorded in the risk register. To express these considerations numerically, the team assigns the following values to the selected ratings.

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

    While the payment integration test remains blocked, the team may perform other payment recovery tests that do not require interaction with the actual external service, such as those using simulated payment responses. These activities can provide useful testing evidence during the delay but do not automatically replace the blocked integration test. Once the required environment becomes available, the team reassesses the execution order of the remaining tests according to their assigned priorities, execution prerequisites, and available capacity. Throughout this process, the payment integration test retains its High priority because the temporary restriction on its execution does not reduce its importance.

Discovered defects, changes in risk assessments, or achieved coverage may justify revising test priorities, whereas temporary blockers may require adjustments only to the execution order. Translating these priorities into feasible activity periods requires consideration of effort estimates, resource availability, and dependencies, which are brought together through test scheduling.

## Test Scheduling

**Test scheduling** establishes the planned timing and sequence of testing activities so they can be coordinated with related development and project activities. A schedule may cover a project, release, iteration, test level, or testing cycle, with its level of detail reflecting coordination needs and technical dependencies. The following table identifies the planning information used to establish it.

| Planning information               | Contribution to test scheduling                                                                                       |
|------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Test scope and objectives          | Establish which testing activities need to be included in the schedule.                                               |
| Test approach                      | Identify the test levels, types, methods, and execution arrangements that influence the timing of testing activities. |
| Testing roles and responsibilities | Identify the participants responsible for performing and coordinating the activities.                                 |
| Environment and resource planning  | Establish resource availability, access arrangements, and allocated working capacity.                                 |
| Test estimation                    | Provide estimates of the effort and duration required to perform the activities.                                      |
| Test prioritization                | Guide the preferred execution order of selected tests and the allocation of testing effort.                           |
| Project constraints                | Establish delivery deadlines, development milestones, and other restrictions affecting the available testing period.  |
| Activity dependencies              | Identify relationships that influence when particular activities can begin or be completed.                           |

These considerations provide a foundation for preparing an initial schedule, which may subsequently be refined as additional information becomes available or previously established planning decisions change. For example, assigned test priorities may influence the execution order of selected tests within a planned system testing period, while changes in resource availability may require adjustments to the timing of particular activities. An important consideration when determining their timing and sequence is identifying **activity dependencies**, which represent relationships in which the progress or completion of one activity influences the ability to perform another. System test execution, for example, requires a suitable application build and the necessary testing conditions, while confirmation testing requires an implemented correction that is available for evaluation. Identifying these relationships helps the team determine which activities must follow others and which can be performed concurrently.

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
    | Test monitoring and completion reporting              | 4 person-hours   | Days 1–5       | Test Lead                                  |
    | Total estimated effort                                | 84 person-hours  | Days 1–5       |                                            |

    The planned periods indicate when the activities are expected to be performed rather than the number of working hours assigned to each participant during those periods. Activities may overlap where the required resources and execution prerequisites allow them to be performed concurrently. To evaluate whether the proposed schedule is compatible with the resource allocations, the team distributes the estimated effort across the five working days, with all values in the following table expressed in person-hours.

    | Participant            | Day 1 | Day 2 | Day 3 | Day 4 | Day 5 | Total allocated | Available capacity |
    |------------------------|-------|-------|-------|-------|-------|-----------------|--------------------|
    | Tester A               | 8     | 8     | 8     | 8     | 0     | 32              | 32                 |
    | Tester B               | 6     | 8     | 4     | 8     | 4     | 30              | 32                 |
    | Integration Specialist | 4     | 4     | 4     | 4     | 0     | 16              | 16                 |
    | Test Lead              | 2.5   | 0.5   | 0.5   | 0.5   | 2     | 6               | 8                  |
    | Total allocated effort | 20.5  | 20.5  | 16.5  | 20.5  | 6     | 84              | 88                 |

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
        Monitoring and reporting          :a8, 2026-12-07, 5d
        section Completion
        Confirmation testing completed    :milestone, m4, after a7, 0d
        Completion report prepared        :milestone, m5, after a7 a8, 0d
    ```

    The chart illustrates the planned activity periods rather than the continuous allocation of individual participants. For example, monitoring and reporting are represented across several days even though the total estimated effort for these activities is only four person-hours. The feasibility of the illustrated schedule also depends on the assumptions established during planning, including the availability of the required external payment test environment by the end of Day 2. If this milestone is not achieved, the team must review the planned integration testing period and determine whether the affected activities can still be completed within the available testing period, while activities that do not depend on the unavailable environment may continue according to their established arrangements.

A schedule should make significant assumptions and dependencies visible without treating every target date as a confirmed commitment. Where a dependency threatens a delivery deadline, the team should assess the effect on subsequent activities, available capacity, and expected testing evidence before agreeing to a revised schedule. A schedule change may preserve the original objectives, but a reduction in testing scope or depth requires separate consideration of the resulting risks.

The schedule should be maintained as actual progress, resource availability, and dependencies change. Significant deviations and their implications should be recorded and communicated, as discussed in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md). Although milestones provide reference points for progress, reaching a planned date does not establish that the corresponding readiness or completion conditions have been satisfied. These conditions are defined through entry and exit criteria, which are examined in the following section.

## Entry and Exit Criteria

**Entry criteria** and **exit criteria** establish the conditions used to determine whether testing activities are ready to begin and whether their agreed completion requirements have been satisfied. They should be established during test planning according to the testing scope, objectives, selected test approach, identified risks, and applicable project constraints **(ISTQB, 2024, Section 5.1.3)**.

**Entry criteria** describe the prerequisites that should be satisfied before a particular testing activity, test level, or testing cycle begins. Establishing these prerequisites helps reduce interruptions, unnecessary investigation, and unreliable results caused by unsuitable testing conditions. The information needed to define entry criteria is obtained from related planning activities, including [Test Environment and Resource Planning](#test-environment-and-resource-planning), which identifies the required technical conditions and supporting resources, and [Test Scheduling](#test-scheduling), which identifies dependencies that influence when activities can begin. Depending on the nature of the planned activities, readiness may be evaluated through reviews, configuration checks, availability checks, or preliminary testing activities such as smoke tests that establish whether the application build is sufficiently stable for further testing. The following table illustrates common areas addressed by entry criteria and the information that may be used to evaluate their satisfaction.

| Area                  | Example entry criterion                                                                                                                 | Evaluation basis                                                                   |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------| ---------------------------------------------------------------------------------- |
| Test basis            | Relevant requirements, calculation rules, and other information required for the planned activities are available.                      | Identified test basis and its review status.                                       |
| Test object           | The designated application build or component is available, identifiable, and sufficiently stable for the planned testing activities.   | Build identification, deployment records, and smoke test results where applicable. |
| Test environment      | The required environment is configured and accessible.                                                                                  | Environment readiness checks and configuration records.                            |
| Test data             | Required test data has been prepared and verified.                                                                                      | Test data preparation and verification records.                                    |
| Testing tools         | Required tools and supporting execution infrastructure are configured and available.                                                    | Tool configuration and readiness checks.                                           |
| Testware              | Required test cases, checklists, scripts, or other work products are prepared.                                                          | Testware preparation and review status.                                            |
| Personnel             | Participants with the required expertise and access permissions are available.                                                          | Resource assignments, availability and access checks.                              |
| External dependencies | Required supporting systems and external services are accessible and appropriately configured.                                          | Connectivity and integration readiness checks.                                     |
| Preceding activities  | Required outcomes or work products from preceding activities are available.                                                             | Activity results, work products or correction records.                             |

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

Entry criteria may be evaluated separately for different activities, allowing independent work to proceed when its prerequisites are satisfied. Alternative arrangements require assessment of associated risks and limitations and do not automatically satisfy the original criteria. Exit criteria may be evaluated throughout testing as evidence becomes available. If outstanding conditions require further work, its feasibility and prerequisites should be reviewed. When constraints prevent further work, an authorized decision may conclude testing, but unmet criteria and limitations must remain visible. The following example illustrates such an evaluation.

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

Entry and exit criteria should be reviewed when significant changes occur in scope, objectives, risks, or project circumstances. Changes to agreed criteria should be justified, documented, and reviewed by the appropriate stakeholders rather than made solely to portray incomplete testing as successful. Evaluating these criteria requires identifiable evidence, including the testing work products examined in the following section.

## Test Deliverables

**Test deliverables** are testing work products that must be made available to designated recipients according to agreed requirements. As discussed in [Fundamentals of Testing Level 1: Testware and Deliverables](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md#testware-and-deliverables), not every item of testware necessarily constitutes a deliverable. For example, test cases, test data, automated test scripts, and execution records may be maintained to support testing activities without being delivered separately to stakeholders. Whether a particular work product constitutes a deliverable depends on the agreed information needs and applicable organizational, contractual, or regulatory requirements.

During test planning, the team determines which deliverables are required, who is responsible for preparing them, who should receive them, when they must be available, and whether review or approval is necessary. Where an applicable test strategy already establishes documentation and reporting expectations, the test plan should reference these expectations and define the arrangements specific to the planned testing effort. Deliverables may be provided through documents, shared dashboards, or other agreed mechanisms without unnecessarily duplicating information maintained in existing testing tools.

!!! example "Establishing test deliverables for an online shop release"

    For the online shop release involving changes to discount calculations and payment processing, the team establishes the following delivery arrangements.

    | Test deliverable       | Responsible participant | Recipients                            | Delivery arrangement                  |
    |------------------------|-------------------------|---------------------------------------|---------------------------------------|
    | Test progress report   | Test Lead               | Product Owner, development team       | Daily during the testing period.      |
    | Test completion report | Test Lead               | Product Owner, relevant stakeholders  | At the conclusion of release testing. |

    Supporting testware, including test cases, automated test scripts, traceability information, execution records, and defect reports, remains accessible through the designated testing and development tools. These work products provide the evidence required to prepare the agreed reports without requiring their separate delivery.

Establishing delivery arrangements during test planning ensures that relevant testing information is available when participants need it to evaluate progress, coordinate further activities, and make informed decisions. The preparation and use of this information throughout the testing effort are examined in the following chapter, [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).
