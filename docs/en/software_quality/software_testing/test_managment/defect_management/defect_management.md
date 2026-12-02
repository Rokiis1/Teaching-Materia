# Defect Management

## Table of Contents: Defect Management

- [Defect Management in Software Testing](#defect-management-in-software-testing)
- [Defect Life Cycle](#defect-life-cycle)
- [Defect Severity and Priority](#defect-severity-and-priority)
- [Defect Reporting](#defect-reporting)
- [Defect Triage](#defect-triage)
- [Defect Metrics](#defect-metrics)

Testing activities may reveal unexpected application behavior, inconsistencies with specified requirements, and other problems that require investigation. Identifying these problems alone does not ensure that they will be appropriately addressed, as the information obtained through testing must be communicated, evaluated, and used to determine further action. **Defect management** provides a structured approach to handling reported problems throughout software development and testing, supporting their documentation, classification, prioritization, investigation, resolution, and verification. It also helps establish clear responsibilities, maintain visibility into unresolved problems, and support informed decisions about corrective actions and remaining product risks. We begin by examining the purpose of defect management and its relationship with software testing.

## Defect Management in Software Testing

**Defect management** is the systematic process of documenting, evaluating, tracking, and resolving reported problems throughout software development and testing. Its purpose is to ensure that identified problems are appropriately investigated, assigned clear responsibilities, and managed until an agreed outcome is reached. It also provides information about unresolved defects, corrective actions, and remaining product risks. As discussed in [Fundamentals of Testing Level 1](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md), defects may exist in requirements, designs, source code, configurations, and other work products and may be identified through static testing, dynamic testing, development activities, or the operational use of the application.

However, an unexpected testing result does not necessarily indicate a defect in the application under evaluation. An **anomaly** is an observed condition that deviates from expectations and may require investigation to determine its nature and appropriate handling. Depending on the investigation findings, the observed problem may be associated with the application itself, the supporting testing conditions, or the work products used to establish and evaluate expected behavior. The following table illustrates how different observed problems within an online shop may require different handling decisions.

| Observed problem                                                                       | Investigation finding                                                                 | Appropriate handling                                                      |
|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| An eligible 10% discount reduces a €100 shopping cart total to €95 instead of €90.     | The application incorrectly implements the discount calculation rule.                 | Manage the application defect.                                            |
| A discount test fails because the customer is not eligible for the selected promotion. | The prepared customer account does not satisfy the required eligibility conditions.   | Correct the test data and repeat the test.                                |
| A test reports an incorrect checkout total.                                            | The expected result in the test case does not reflect the specified calculation rules.| Correct the defective testware and reevaluate the result.                 |
| External payment integration testing cannot begin.                                     | The external payment provider's test environment is unavailable.                      | Manage the environment issue or testing blocker.                          |
| A checkout result differs from the tester's expectations.                              | The applicable calculation requirements are incomplete or ambiguous.                  | Clarify the requirements and address any identified requirements defect.  |

Depending on the established workflow, these problems may be recorded within the same issue-tracking system or managed through separate processes. A reported anomaly may initially be recorded as a suspected defect and subsequently reclassified as additional information becomes available. Once the nature of a reported problem is better understood, **defect classification** supports its organization, the assignment of appropriate responsibilities, and the identification of recurring patterns. Defects may be classified according to several complementary dimensions, each describing a different aspect of the problem, as illustrated in the following table.

| Classification dimension           | Purpose                                                         | Examples                                                                                                               |
|------------------------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Affected functionality             | Identifies the application area affected by the problem.        | Shopping cart, checkout, payment processing, customer profile.                                                         |
| Affected quality aspect            | Identifies the quality characteristic affected by the defect.   | Functional correctness, performance efficiency, reliability, security, accessibility.                                  |
| Defect category                    | Describes the nature of the identified problem.                 | Incorrect calculation, missing functionality, validation error, incorrect state transition.                            |
| Affected work product or component | Identifies where the defect has been located.                   | Requirements specification, discount calculation component, payment integration configuration.                         |
| Underlying cause                   | Records the identified reason why the defect occurred.          | Incorrect interpretation of a requirement, incorrect implementation of a calculation rule, omitted recovery condition. |

The available classification dimensions and categories depend on the application, organizational practices, and objectives of defect analysis. They may address both functional and non-functional defects, providing complementary information about the same problem. However, not all classification information may be available when a problem is initially reported, particularly when establishing its location or underlying cause requires further investigation. The following example illustrates how the classification of a reported defect may be refined as additional information becomes available.

!!! example "Classifying a discount calculation defect"

    During testing of the online shop, a tester observes that an eligible 10% discount reduces a €100 shopping cart total to €95 instead of €90. The problem is recorded as DEF-001, with its initial classification reflecting the information available at the time of reporting. Subsequent investigation allows the team to refine this classification, as illustrated in the following table.

    | Classification dimension           | Initial classification     | Classification following investigation                         |
    |------------------------------------|----------------------------|----------------------------------------------------------------|
    | Affected functionality             | Shopping cart and checkout | Shopping cart and checkout                                     |
    | Affected quality aspect            | Functional correctness     | Functional correctness                                         |
    | Defect category                    | Incorrect calculation      | Incorrect calculation                                          |
    | Affected work product or component | Not yet established        | Discount calculation component                                 |
    | Underlying cause                   | Not yet established        | Incorrect implementation of the applicable discount percentage.|

    Although the incorrect total is observed through the user interface, this does not establish that the defect originates from the interface itself. Subsequent investigation provides more precise information about the location and cause of the defect, allowing the corresponding classification dimensions to be updated.

As illustrated in the preceding example, initial classifications should reflect the available evidence rather than assumptions about the underlying cause. Further investigation and root cause analysis may provide additional information about why the defect occurred and help identify opportunities for improving development and testing practices. To maintain this information throughout the defect management process, teams commonly use a **defect management system** or an **issue-tracking system** to record reported problems, supporting evidence, responsibilities, classifications, and handling decisions. Where applicable, these records are associated with relevant requirements, test cases, execution results, and application builds to maintain traceability between the observed problem and its subsequent resolution.

As reported problems are evaluated and addressed, their status, ownership, and required actions may change. Managing these changes consistently requires an established workflow that defines how reported problems progress and under which conditions they can be considered resolved or closed. The following section examines the **defect life cycle** and how it provides a structure for representing these changes throughout the defect management process.

## Defect Life Cycle

The **defect life cycle** describes the stages and transitions through which a reported defect may progress until an agreed outcome is reached. It provides visibility into the current state of the defect, the responsibility for its next action, and the conditions required for further progression or closure. The particular stages and transitions depend on the established defect management workflow and the nature of the reported problem. The following diagram illustrates a typical workflow for handling a defect that requires correction.

![Defect life cycle](./assets/images/defect_life_cycle.png)

The activities illustrated in the diagram do not necessarily correspond to individual statuses within a defect management system. For example, identification may occur before a defect record exists, while investigation and correction may both be performed under a single status. Rather than representing every individual activity, **defect statuses** indicate the current state of a reported problem within the established workflow, allowing participants to understand its progress and determine what action may be required next. The following table illustrates common defect statuses and their meanings.

| Status                 | Meaning                                                                                      |
|------------------------|----------------------------------------------------------------------------------------------|
| New                    | The problem has been recorded and awaits initial evaluation.                                 |
| Under Review           | The reported problem is being evaluated to determine its validity and appropriate handling.  |
| Assigned               | Responsibility for the next action has been established.                                     |
| In Progress            | Investigation or corrective work is being performed.                                         |
| Resolved               | A correction or another resolution has been recorded.                                        |
| Ready for Verification | An implemented correction is available for verification.                                     |
| Closed                 | The applicable closure conditions have been satisfied.                                       |
| Reopened               | Further investigation or corrective work is required after a previous resolution or closure. |

While a defect status represents the current state of a reported problem within the workflow, its **resolution outcome** describes how the problem has been addressed or is intended to be handled. For example, a defect may have a Closed status because a correction has been successfully verified or because investigation has established that the report duplicates an existing defect. Although both records may have the same status, their resolution outcomes describe different handling decisions. The following table illustrates common resolution or handling outcomes.

| Resolution or handling outcome | Meaning                                                                                      |
|--------------------------------|----------------------------------------------------------------------------------------------|
| Fixed                          | A correction has been implemented.                                                           |
| Duplicate                      | The problem is already represented by another defect record.                                 |
| Not a Bug                      | Investigation establishes that the reported behavior does not represent a defect.            |
| Deferred                       | A valid defect will not be corrected within the current planned period.                      |
| Cannot Reproduce               | The reported behavior cannot be reproduced with the available information or conditions.     |
| Won't Fix                      | A decision has been made not to correct the identified defect.                               |

Depending on the configured workflow, some of these outcomes may be represented as statuses rather than separate resolution values. The terminology and permitted transitions should therefore reflect the established defect management process. Not every reported problem follows the complete correction and verification path illustrated in the diagram. For example, a duplicate report may be associated with an existing defect, while a deferred defect may remain open for consideration during a subsequent release. Similarly, a report that cannot be reproduced may require additional evidence before an appropriate handling decision can be made.

For defects that require correction, recording a defect as resolved does not necessarily establish that its correction has been successfully verified. If verification reveals that the original problem remains, the defect may be reopened and returned for further investigation or corrective work. A previously closed defect may also be reopened if the same problem reappears, depending on the established workflow. The progression of a defect through its life cycle therefore depends not only on the completion of particular activities but also on decisions about its validity, impact, urgency, and appropriate handling. The following section examines **defect severity and priority**, two important attributes that support these decisions.

## Defect Severity and Priority

**Defect severity** describes the degree of impact that a defect has on the application, its users, or the affected quality characteristics. It reflects the consequences of the defect, considering factors such as the importance of the affected functionality, the extent of the incorrect behavior, potential data loss, security implications, and the availability of suitable workarounds. To support consistent assessment and communication of these consequences, organizations may establish severity classification levels, as illustrated in the following table.

| Severity     | Meaning                                                                                                                                                                | Online shop example                                                               |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| **Critical** | Causes severe consequences, such as the loss of essential application capabilities, significant data loss, serious security exposure, or substantial financial harm.   | Customers are charged multiple times for a single purchase.                       |
| **High**     | Significantly affects important functionality or quality characteristics.                                                                                              | Eligible discounts are calculated incorrectly during checkout.                    |
| **Medium**   | Causes a noticeable problem with limited consequences or an acceptable workaround.                                                                                     | Customers must apply a product filter twice before the correct results appear.    |
| **Low**      | Causes minor consequences without significantly affecting the intended use of the application.                                                                         | Text within a shopping cart button is slightly misaligned.                        |

Severity should be assessed according to the actual or reasonably foreseeable consequences of the defect rather than solely according to the affected application area or the way in which the problem is observed. For example, a visual defect may have significant consequences if it prevents customers from understanding important payment information or accessing essential functionality. Similarly, although the availability of a workaround may influence the severity assessment, its existence does not necessarily reduce the significance of the defect. Manually refunding duplicate customer charges, for instance, provides a recovery mechanism without eliminating the financial consequences and operational effort associated with the problem.

While defect severity concerns the consequences of an identified problem, **defect priority** describes the relative urgency with which it should be addressed. It reflects the importance of taking action within the current product, development, testing, and delivery circumstances, considering factors such as defect severity, product risks, release objectives, regulatory requirements, technical dependencies, and the extent to which the defect prevents other planned activities from progressing. The following table illustrates how different levels of urgency may be represented through a defect priority classification scheme.

| Priority     | Meaning                                                                                                                                    | Online shop example                                                                                       |
|--------------|--------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| **Critical** | Requires immediate attention because delaying action would have unacceptable consequences or prevent essential activities from progressing.| A payment defect causes duplicate customer charges in the operational application.                        |
| **High**     | Requires prompt attention because it significantly affects current product or release objectives.                                          | An incorrect discount calculation affects functionality modified for the upcoming release.                |
| **Medium**   | Should be addressed within an appropriate planned period but does not require immediate action.                                            | Product filtering requires an additional interaction, but customers can still obtain the intended results.|
| **Low**      | Can be postponed because immediate action is not necessary to support current objectives.                                                  | A minor alignment issue affects a rarely used customer profile page.                                      |

The severity and priority classifications presented above are illustrative rather than universally applicable, since organizations may establish different classification levels, names, assessment criteria, and expectations regarding response or resolution time. Consistent assessment therefore requires a shared understanding of what each classification represents within the applicable defect management process. Although severity and priority are related, the consequences of a defect do not independently determine the urgency with which it should be addressed. Defects with the same severity may receive different priorities, while defects with different severity levels may require similarly urgent attention. The following example illustrates how these attributes may be assessed together according to the consequences of each defect and the circumstances of an upcoming release.

!!! example "Assessing defect severity and priority for an online shop release"

    Consider the following defects within the online shop and the circumstances affecting their assessment. Their severity reflects the consequences of the incorrect behavior, while their priority reflects the urgency of addressing each problem in relation to the current release objectives, identified risks, and planned activities.

    | Defect                                                                                               | Severity | Priority | Assessment basis                                                                                                                                                                                               |
    |------------------------------------------------------------------------------------------------------|----------|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Customers may be charged twice when payment recovery is performed following a lost response.         | Critical | Critical | The defect may cause significant financial consequences and affects payment recovery functionality included in the release.                                                                                    |
    | An eligible 10% discount reduces a €100 shopping cart total to €95 instead of €90.                   | High     | High     | The defect affects calculation correctness within functionality modified for the release.                                                                                                                      |
    | A product filter must be applied twice before displaying the correct results.                        | Medium   | Medium   | The defect affects customer interactions, but an acceptable workaround exists.                                                                                                                                 |
    | An incorrect promotional heading is displayed on the home page.                                      | Low      | High     | The defect has limited functional impact but must be corrected before the planned promotional campaign begins.                                                                                                 |
    | Payment processing fails for a payment method that is disabled and excluded from the current release.| High     | Low      | The defect would significantly affect payment functionality if enabled, but the affected payment method cannot be accessed or unintentionally enabled in the current release and is not required for delivery. |
    | A saved profile display preference is not retained after signing out and signing in again.           | Low      | Low      | The defect has limited consequences and does not significantly affect the current release objectives.                                                                                                          |

    The promotional heading and disabled payment method examples demonstrate how release circumstances can influence priority independently of severity. If the disabled payment method becomes part of a subsequent release, its priority may need to be increased even though the consequences of its incorrect behavior remain unchanged.

Responsibility for assigning severity and priority depends on the established defect management process. The participant reporting a defect may propose its initial severity based on the available evidence, while developers, testers, and relevant specialists may contribute additional information about its consequences. Priority is commonly determined or confirmed by the participants responsible for coordinating product development, testing, and delivery decisions. These assessments may be reviewed collectively during defect triage, particularly when participants have different perspectives on the significance or urgency of a reported problem. The assigned classifications and their supporting reasoning may be maintained within the **defect report**, while the current severity and priority of multiple reported defects may be presented within the **defect register**. Maintaining this information within existing defect records supports consistent assessment without requiring separate classification documents.

As further investigation is performed or project circumstances change, severity and priority should be reassessed whenever the information supporting their original classifications is affected. For example, investigation may reveal that a defect affects more functionality than initially understood, resulting in a revised severity classification, whereas changes in release objectives, deadlines, dependencies, or product risks may affect its priority without changing its severity. Any resulting changes should be reflected in the existing defect records together with the information supporting the revised assessment.

Defect severity and priority should also be distinguished from related concepts examined in previous sections. As discussed in [Test Management: Risk Management](../risk_management/risk_management.md), a product risk level reflects both the likelihood and impact of a potential unwanted event, whereas defect severity concerns the consequences of an identified defect. Discovering a severe defect may influence the assessment of an associated product risk, but its severity classification does not independently constitute a complete risk assessment. Similarly, the test priority established during [Test Management: Test Planning — Test Prioritization](../test_planning/test_planning.md#test-prioritization) concerns the relative importance of performing a selected test rather than the urgency of addressing an identified problem. Although these attributes may influence one another, they support different decisions within testing and defect management.

Severity and priority also contribute to decisions about how a reported defect should be handled throughout its life cycle, but neither attribute independently determines the appropriate resolution outcome. A defect with Critical priority may require immediate investigation, containment, or another corrective action rather than an immediately implemented permanent correction, while a defect with Low priority does not automatically require a decision to defer it or leave it unresolved. Establishing an appropriate handling decision requires consideration of the available evidence, assessed consequences, current circumstances, and feasible actions. Since these decisions depend on the quality and completeness of the information available about the observed problem, the following section examines **defect reporting** and how this information is communicated and maintained throughout the defect management process.

## Defect Reporting

A **defect report** is a work product that documents an observed problem and provides a shared reference for its investigation and subsequent management. Its purpose is to communicate the observed behavior and the circumstances under which it occurred so that the responsible participants can investigate the problem without unnecessarily repeating the initial discovery process. Before creating a new defect report, the participant identifying the problem should determine whether it has already been reported by searching existing defect records using relevant functionality, observed behavior, error messages, or other identifying characteristics. If an existing report describes the same problem, additional reproduction information or supporting evidence may be associated with that report according to the established defect management process. However, similar symptoms do not necessarily indicate the same underlying defect, so the available information should be evaluated before determining whether a separate report is necessary.

When a new defect report is created, it should establish what happened, where and under what circumstances the problem occurred, and how it may be reproduced or investigated. The following table illustrates the essential information generally needed to establish an actionable defect report.

| Reporting information   | Purpose                                                                                                  |
| ----------------------- | -------------------------------------------------------------------------------------------------------- |
| Unique identifier       | Uniquely identifies the defect report and supports subsequent communication and tracking.                |
| Title                   | Provides a concise and specific summary of the observed problem.                                         |
| Affected area           | Identifies the functionality, work product, or application area in which the problem was observed.       |
| Environment and version | Identifies the application version and relevant technical conditions under which the problem occurred.   |
| Preconditions           | Establishes the application state and conditions required to reproduce or investigate the problem.       |
| Test data               | Identifies relevant input values, accounts, configurations, or other data associated with the problem.   |
| Steps to reproduce      | Describes the actions or sequence of events leading to the observed problem, where known.                |
| Expected result         | Describes the behavior expected according to the applicable test basis.                                  |
| Actual result           | Describes the behavior that was observed and its discrepancy from the expected behavior.                 |
| Supporting evidence     | Provides available screenshots, recordings, logs, captured responses, or other relevant evidence.        |
| Reporting information   | Identifies who reported the problem and when it was reported.                                            |

These information elements do not necessarily need to be maintained as separate fields. For example, preconditions, test data, and reproduction steps may be combined within a structured description, while environment information and supporting evidence may be available through a referenced test execution record. Other information, such as the unique identifier, reporter, and creation date, may be generated automatically by the defect management system. Beyond documenting the initial observation, defect reports may contain additional attributes supporting the management of reported problems throughout the defect life cycle, as illustrated in the following table.

| Additional field                   | Purpose                                                                                                 |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Description                        | Provides additional context, observed consequences, or information not captured by other fields.        |
| Reproducibility                    | Indicates the observed frequency of occurrence and the results of reproduction attempts.                |
| Severity                           | Records the assessed impact of the defect.                                                              |
| Priority                           | Records the assessed urgency of addressing the defect.                                                  |
| Affected quality aspect            | Identifies the quality characteristic affected by the defect.                                           |
| Defect category                    | Classifies the nature of the identified problem.                                                        |
| Affected component or work product | Identifies where the defect has been located following investigation.                                   |
| Traceability references            | Associates the defect with relevant requirements, test cases, execution records, risks, or other items. |
| Assignee                           | Identifies the participant or team responsible for the next required action.                            |
| Status                             | Represents the current state of the defect within the established workflow.                             |
| Affected release                   | Identifies the product release or releases affected by the defect.                                      |
| Target release                     | Identifies the release in which the defect is intended to be addressed.                                 |
| Underlying cause                   | Records the established reason why the defect occurred.                                                 |
| Resolution information             | Records corrective actions or another agreed handling outcome.                                          |
| Corrected version                  | Identifies the application build or work product version containing the correction.                     |
| Verification information           | Records the results of evaluating an implemented correction.                                            |
| Related defects                    | Identifies duplicate, dependent, or otherwise related defect records.                                   |
| Relevant dates                     | Records significant events such as assignment, resolution, verification, and closure.                   |

The distinction between essential reporting information and additional management attributes does not establish a universal classification of mandatory and optional fields. The selection of fields, the stage at which they must be completed, and the responsibilities for maintaining them depend on organizational practices, product characteristics, project requirements, team responsibilities, and the established defect management workflow. For example, an organization may require severity and priority to be proposed during initial reporting or determined during subsequent triage. A web application may require browser and operating system information, a mobile application may require the device model and operating system version, and a distributed application may require service versions or correlation identifiers. Projects subject to contractual or regulatory requirements may additionally require formal approvals, detailed change histories, or specific supporting evidence.

Regardless of the selected fields, defect reports should communicate observed facts accurately and concisely, distinguishing them from investigation hypotheses and confirmed findings. As established during defect classification, the location at which incorrect behavior is observed does not necessarily indicate where the underlying defect originates. Reproduction instructions should therefore focus on relevant actions and conditions rather than unsupported assumptions about the cause. When a problem cannot be reproduced consistently, its observed frequency, circumstances of occurrence, and reproduction attempts should be documented where known, since the absence of consistent reproduction does not establish that the reported problem is invalid. Supporting evidence may be particularly important in such circumstances, but it should complement rather than replace the written description. Sensitive customer information, authentication credentials, payment details, and other confidential data must be protected according to the applicable security and data handling requirements. The following example illustrates how these reporting practices may be applied when documenting an observed defect during system testing.

!!! example "Preparing a defect report for an incorrect discount calculation"

    During system testing of the online shop release, a tester executes test case TC-DISC-01 against Build A to evaluate whether an eligible 10% discount is correctly applied to a shopping cart containing products worth €100. Although the expected shopping cart total is €90, the application displays €95. The tester records the execution result as RUN-001 and, after checking that the problem is not already represented by an existing defect record, creates defect report DEF-001. Following a subsequent reproduction attempt recorded as RUN-002, the defect report contains the following information.

    | Field                    | Recorded information                                                                                                                                                                           |
    |--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | Unique identifier        | DEF-001                                                                                                                                                                                        |
    | Title                    | Incorrect total after applying an eligible 10% discount to a €100 shopping cart.                                                                                                               |
    | Affected functionality   | Shopping cart and checkout                                                                                                                                                                     |
    | Affected component       | Not yet established                                                                                                                                                                            |
    | Environment              | Designated system testing environment                                                                                                                                                          |
    | Application build        | Build A                                                                                                                                                                                        |
    | Preconditions            | The customer is signed in, is eligible for the selected promotion, and has a shopping cart containing products worth €100.                                                                     |
    | Test data                | Shopping cart subtotal of €100 and an eligible discount of 10%. No other discounts are applied.                                                                                                |
    | Steps to reproduce       | 1. Open the shopping cart containing products worth €100.<br>2. Apply the eligible 10% discount.<br>3. Review the calculated shopping cart total.                                              |
    | Expected result          | The application applies a discount of €10 and displays a shopping cart total of €90.                                                                                                           |
    | Actual result            | The application applies a reduction of €5 and displays a shopping cart total of €95.                                                                                                           |
    | Reproducibility          | Reproduced during subsequent execution RUN-002 under the same recorded conditions.                                                                                                             |
    | Supporting evidence      | The execution records RUN-001 and RUN-002 provide evidence of the observed discrepancy. A screenshot showing the original subtotal, applied discount, and resulting total may also be attached.|
    | Severity                 | High                                                                                                                                                                                           |
    | Priority                 | High, proposed for review during triage.                                                                                                                                                       |
    | Affected quality aspect  | Functional correctness                                                                                                                                                                         |
    | Defect category          | Incorrect calculation                                                                                                                                                                          |
    | Requirement reference    | REQ-DISC-01                                                                                                                                                                                    |
    | Test case reference      | TC-DISC-01                                                                                                                                                                                     |
    | Execution references     | RUN-001, RUN-002                                                                                                                                                                               |
    | Reporter                 | Tester A                                                                                                                                                                                       |
    | Assignee                 | Pending assignment                                                                                                                                                                             |
    | Status                   | New                                                                                                                                                                                            |
    | Underlying cause         | Not yet established                                                                                                                                                                            |
    | Resolution information   | Not yet available                                                                                                                                                                              |
    | Verification information | Not yet available                                                                                                                                                                              |

The references maintained within defect report DEF-001 establish **traceability** between the applicable requirement, the test case, and the execution records through which the problem was identified and reproduced, as illustrated in the following diagram.

```mermaid
flowchart LR
    A["Requirement<br/>REQ-DISC-01"]
    B["Test Case<br/>TC-DISC-01"]
    C["Initial Execution<br/>RUN-001"]
    D["Reproduction Execution<br/>RUN-002"]
    E["Defect Report<br/>DEF-001"]

    A -->|Evaluated by| B
    B -->|Executed as| C
    B -->|Re-executed as| D
    C -->|Initial observation| E
    D -->|Additional evidence| E
```

Maintaining these relationships allows subsequent investigation findings, corrected application builds, and verification results to be associated with the original observation. The defect report should therefore preserve relevant historical information as new findings and handling decisions are recorded rather than replace earlier observations with the latest assessment. The evaluation of this information supports decisions about the validity, significance, urgency, and appropriate handling of reported problems, which are examined in the following section on **defect triage**.

## Defect Triage

**Defect triage** is the process of evaluating reported problems and determining how they should be handled within the established defect management process. It involves reviewing existing defect reports, assessing the validity and significance of the reported problems, confirming or revising their classifications, and establishing responsibility for subsequent actions. Its purpose is to support informed and consistent handling decisions rather than ensure that every reported problem is corrected immediately. Depending on the nature of the problem and the available information, different handling outcomes may be established, as illustrated in the following diagram.

![Defect triage outcomes](./assets/images/defect_triage_outcomes.png)

The outcomes illustrated in the diagram represent different ways of handling reported problems rather than mandatory defect statuses or final resolutions. Some establish an agreed direction for further action, while others indicate that additional investigation or information is required before a decision can be made. Determining an appropriate outcome requires consideration of both the available evidence and the broader product, testing, and delivery circumstances, as illustrated in the following table.

| Triage consideration                 | Assessment focus                                                                                             |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Validity                             | Whether the observed behavior represents a defect in the application or another work product.                |
| Available information                | Whether the report contains sufficient information to support investigation and evaluation.                  |
| Existing defect records              | Whether the same problem is already represented by another defect record.                                    |
| Scope of the reported problem        | Whether the report describes a single defect or several independent problems requiring separate handling.    |
| Severity                             | Whether the assigned severity accurately reflects the identified consequences of the defect.                 |
| Priority                             | How urgently the defect should be addressed within the current product and release circumstances.            |
| Product risks                        | How the defect affects identified product risks and whether additional risks need to be considered.          |
| Testing and development dependencies | Whether the defect prevents other testing or development activities from progressing.                        |
| Resolution feasibility               | Whether the required expertise, resources, and time are available to address the defect.                     |
| Remaining risk                       | What consequences and uncertainties would remain if correction were postponed or not performed.              |

These considerations are often evaluated collectively rather than independently, since an appropriate handling decision may require knowledge of different aspects of the application and project. Testers contribute information about the observed behavior, reproduction conditions, and supporting evidence, while test leads evaluate implications for testing objectives, schedules, and completion criteria. Developers and development leads contribute technical knowledge concerning affected components, dependencies, and potential resolution effort, whereas product owners or product managers assess the significance of reported problems in relation to customer needs, product objectives, and release expectations. Relevant specialists may also participate when additional expertise is required in areas such as security, performance, accessibility, infrastructure, or external integrations.

The participants involved in defect triage depend on the nature of the reported problems and the responsibilities established within the organization or project. Not every defect requires collective review by all participants, and decisions may be made during scheduled triage meetings or continuously as part of the team's regular workflow. The frequency and formality of these reviews should reflect the number and significance of reported problems, the pace of development, and the current delivery circumstances. Defects requiring immediate attention should be reviewed and, where necessary, escalated through the agreed arrangements rather than remain unaddressed until the next scheduled review.

During defect triage, participants use the information maintained within existing defect reports to discuss the reported problems and establish appropriate handling decisions. Following the review, the corresponding defect reports are updated with the confirmed or revised assessments, agreed outcomes, supporting justification, assigned responsibilities, and next required actions. The original observations and supporting evidence remain associated with their respective records, allowing subsequent decisions to be examined in relation to the information available when the problems were reported.

As introduced earlier in this chapter, a **defect register** provides a consolidated view of reported defects and their current management status. It supports the coordination of defect triage by allowing participants to identify problems requiring review, compare their significance and urgency, and monitor the progression of agreed actions. Depending on the established workflow, the register may contain information such as defect identifiers, titles, affected functionality, severity, priority, status, handling outcomes, assigned responsibilities, and references to individual defect reports. Where defect information is maintained within an issue-tracking system, the register may be generated dynamically from the underlying defect records rather than maintained as a separate document.

The following diagram illustrates the relationship between defect reporting, triage, and the maintenance of individual and consolidated defect information.

```mermaid
flowchart LR
    A["Existing Defect Reports"]
    B["Defect Triage"]
    C["Updated Defect Reports"]
    D["Defect Register"]

    A -->|Review reported problems| B
    D -->|Identify problems requiring review| B
    B -->|Record agreed decisions| C
    C -->|Consolidate current defect information| D
```

The following example demonstrates how the results of a defect triage review may be reflected within the online shop's defect register and the corresponding individual defect reports.

!!! example "Conducting defect triage and updating defect records"

    During testing of the online shop release, the team reviews several existing defect reports involving discount calculations, payment recovery, and other application functionality. The participants evaluate the available evidence, previously established severity and priority assessments, release objectives, and identified product risks. Following the discussion, the team establishes handling decisions and responsibilities for the reported problems and updates the existing defect records accordingly. The consolidated outcomes of the review are reflected in the following extract from the defect register.

    **Defect Register — Online Shop**

    | Defect ID | Reported problem                                                     | Triage outcome         | Decision basis                                                                                       | Next action                                                                                  |
    | --------- | -------------------------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
    | DEF-001   | Incorrect calculation of an eligible 10% discount.                   | Accepted               | The observed behavior contradicts the specified calculation rule and affects the planned release.    | Confirm High severity and High priority. Assign to the development team for correction.       |
    | DEF-002   | Duplicate customer charges following payment recovery.               | Accepted               | The defect has significant financial consequences and affects a High product risk.                   | Confirm Critical severity and Critical priority. Initiate immediate investigation.           |
    | DEF-003   | Saved profile display preference is not retained.                    | Deferred               | The defect has limited consequences and does not significantly affect current release objectives.    | Retain the defect record and review it during subsequent release planning.                    |
    | DEF-004   | Incorrect discounted total displayed during checkout.                | Duplicate              | Investigation establishes that the behavior originates from the defect recorded as DEF-001.          | Associate additional evidence with DEF-001 and record the duplicate relationship.             |
    | DEF-005   | Discount unavailable for an ineligible customer.                     | Not a Bug              | The observed behavior complies with the specified promotion eligibility rules.                       | Record the applicable requirement and the reason for the decision.                            |
    | DEF-006   | Payment confirmation message occasionally fails to appear.           | Needs More Information | The available report does not establish the relevant application state or payment response.          | Request additional execution information and supporting evidence.                             |
    | DEF-007   | Shopping cart becomes unresponsive after changing product quantity.  | Cannot Reproduce       | Reproduction attempts under the available conditions have been unsuccessful.                         | Record the attempts and determine whether further investigation or monitoring is required.   |
    | DEF-008   | Incorrect product filtering and an unrelated profile display issue. | Split                  | The report contains two independent problems requiring separate handling.                            | Create or associate separate defect records and evaluate each problem individually.          |

    While the defect register provides a consolidated overview of the triage outcomes, the detailed information supporting each decision is maintained within the corresponding defect report. For example, following the acceptance of DEF-001 for correction, the team supplements the defect report introduced in the preceding section with the following information.

    **Defect Report DEF-001**

    **Updated information following defect triage**

    | Field                | Recorded information                                                                                                 |
    | -------------------- | -------------------------------------------------------------------------------------------------------------------- |
    | Status               | Assigned                                                                                                             |
    | Severity             | High, confirmed during triage.                                                                                       |
    | Priority             | High, confirmed during triage.                                                                                       |
    | Handling decision    | Accepted for correction.                                                                                             |
    | Assignee             | Development team responsible for discount calculations.                                                              |
    | Decision basis       | The incorrect calculation contradicts REQ-DISC-01, and the affected functionality is included in the planned release.|
    | Related product risk | R-02                                                                                                                 |
    | Next action          | Investigate the calculation behavior and implement an appropriate correction.                                        |

    The updated information supplements the original defect report without replacing its reproduction instructions, expected and actual results, execution references, or supporting evidence. The corresponding entry in the defect register reflects the agreed handling decision, while the individual defect report retains the detailed information required for subsequent investigation and corrective work.

Decisions to defer a defect or not implement a correction require consideration of the consequences of leaving it unresolved. As discussed in [Test Management: Risk Management](../risk_management/risk_management.md), decisions concerning remaining product risks should involve the participants authorized to evaluate and accept those risks. Deferring a defect does not automatically establish that its associated risk has been accepted or that the applicable exit criteria have been satisfied. Similarly, an unsuccessful reproduction attempt does not establish that a reported problem is invalid. Triage decisions may therefore require reassessment when investigation findings, additional execution results, changes in release objectives, or revised risk assessments affect the circumstances supporting the original decision.

Although defect triage establishes how individual reported problems should be handled, evaluating the overall defect management situation requires a broader view of the number, significance, and progression of reported defects. The information maintained within defect reports and the defect register provides a basis for deriving quantitative measurements that support this evaluation. The following section examines **defect metrics** and how they contribute to monitoring defect management activities and informing testing and delivery decisions.

## Defect Metrics

 The following chapter, [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), examines how this information is used to evaluate testing progress, determine appropriate corrective actions, and assess whether the established testing objectives and completion conditions have been satisfied.
