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

**Defect management** is the systematic process of documenting, evaluating, tracking, and resolving reported problems throughout software development and testing. Its purpose is to ensure that identified problems are appropriately investigated, assigned clear responsibilities, and managed until an agreed outcome is reached, while providing information about unresolved defects, corrective actions, and remaining product risks. As discussed in [Fundamentals of Testing Level 1](../../fundamentals_of_testing/1_level/1_fundamentals_of_testing.md), defects may exist in requirements, designs, source code, configurations, and other work products and may be identified through static testing, dynamic testing, development activities, or the operational use of the application.

However, an unexpected testing result does not necessarily indicate a defect in the application under evaluation. An **anomaly** is an observed condition that deviates from expectations and may require investigation to determine its nature and appropriate handling. Depending on the investigation findings, the observed problem may be associated with the application itself, the supporting testing conditions, or the work products used to establish and evaluate expected behavior. The following table illustrates how different observed problems within an online shop may require different handling decisions.

| Observed problem                                                                       | Investigation finding                                                                 | Appropriate handling                                                      |
|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| An eligible 10% discount reduces a €100 shopping cart total to €95 instead of €90.     | The application incorrectly implements the discount calculation rule.                 | Manage the application defect.                                            |
| A discount test fails because the customer is not eligible for the selected promotion. | The prepared customer account does not satisfy the required eligibility conditions.   | Correct the test data and repeat the test.                                |
| A test reports an incorrect checkout total.                                            | The expected result in the test case does not reflect the specified calculation rules.| Correct the defective testware and reevaluate the result.                 |
| External payment integration testing cannot begin.                                     | The external payment provider's test environment is unavailable.                      | Manage the environment issue or testing blocker.                          |
| A checkout result differs from the tester's expectations.                              | The applicable calculation requirements are incomplete or ambiguous.                  | Clarify the requirements and address any identified requirements defect.  |

Depending on the established workflow, these problems may be recorded within the same issue-tracking system or managed through separate processes. A reported anomaly may initially be recorded as a suspected defect and subsequently reclassified as additional information becomes available. To maintain this information throughout defect management, teams commonly use a **defect management system** or an **issue-tracking system** that supports the recording of reported problems, supporting evidence, classifications, responsibilities, and handling decisions. A **defect register** provides a consolidated representation of these records and their current management attributes, allowing teams to monitor individual problems and evaluate the overall defect management situation.

When the defect register is maintained as a workbook, its information may be organized into several related worksheets that distinguish principal defect records from detailed reporting information, assessments, handling decisions, and management history. The principal **Defect Register** worksheet establishes a unique identifier for each reported problem together with its identifying information, while additional worksheets maintain the information established through subsequent defect management activities. By associating related records through their defect identifiers, the team can progressively extend the register without independently maintaining the same information in several places.

One of the activities that contributes to the development of these records is **defect classification**, which supports the organization of reported problems, the assignment of appropriate responsibilities, and the identification of recurring patterns. Defects may be classified according to several complementary dimensions, each describing a different aspect of the problem, as illustrated in the following table.

| Classification dimension           | Purpose                                                         | Examples                                                                                                               |
|------------------------------------|-----------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Affected functionality             | Identifies the application area affected by the problem.        | Shopping cart, checkout, payment processing, customer profile.                                                         |
| Affected quality aspect            | Identifies the quality characteristic affected by the defect.   | Functional correctness, performance efficiency, reliability, security, accessibility.                                  |
| Defect category                    | Describes the nature of the identified problem.                 | Incorrect calculation, missing functionality, validation error, incorrect state transition.                            |
| Affected work product or component | Identifies where the defect has been located.                   | Requirements specification, discount calculation component, payment integration configuration.                         |
| Underlying cause                   | Records the identified reason why the defect occurred.          | Incorrect interpretation of a requirement, incorrect implementation of a calculation rule, omitted recovery condition. |

The available classification dimensions and categories depend on the application, organizational practices, and objectives of defect analysis and may address both functional and non-functional defects. To support consistent classification, the established dimensions, categories, and applicable criteria may be maintained in a **Classification Criteria** worksheet. Individual classification assessments may then be recorded in a **Defect Assessments** worksheet, with each assessment associated with the corresponding defect identifier. Since not all classification information may be available when a problem is initially reported, subsequent assessments can be added as investigation findings establish more precise information about its nature, location, or underlying cause. The following example illustrates how the initial defect register is established and progressively extended through these activities.

!!! example "Establishing a defect register and classifying a discount calculation defect"

    During testing of the online shop, a tester observes that an eligible 10% discount reduces a €100 shopping cart total to €95 instead of €90. After checking that the problem is not already represented by an existing defect record, the tester assigns it the unique identifier DEF-001 and establishes its principal record in the Defect Register worksheet.

    | Defect ID | Title                                                                            |
    |-----------|----------------------------------------------------------------------------------|
    | DEF-001   | Incorrect total after applying an eligible 10% discount to a €100 shopping cart. |

    Using the classification dimensions established in the Classification Criteria worksheet, the tester records an initial classification based on the observed behavior and available evidence. Although the incorrect total is observed through the user interface, this does not establish that the defect originates from the interface itself. The affected component and underlying cause therefore remain undetermined until further investigation provides sufficient information. The following extract from the Defect Assessments worksheet presents the initial classification.

    | Defect ID | Classification dimension           | Classification             |
    |-----------|------------------------------------|----------------------------|
    | DEF-001   | Affected functionality             | Shopping cart and checkout |
    | DEF-001   | Affected quality aspect            | Functional correctness     |
    | DEF-001   | Defect category                    | Incorrect calculation      |
    | DEF-001   | Affected work product or component | Not yet established        |
    | DEF-001   | Underlying cause                   | Not yet established        |

    If subsequent investigation establishes that the incorrect total originates from an incorrect implementation of the applicable discount percentage within the discount calculation component, the team can extend the existing assessment records with the following classification updates.

    | Defect ID | Classification dimension           | Revised classification                                           |
    |-----------|------------------------------------|------------------------------------------------------------------|
    | DEF-001   | Affected work product or component | Discount calculation component                                   |
    | DEF-001   | Underlying cause                   | Incorrect implementation of the applicable discount percentage.  |

    By recording subsequent classification findings without overwriting the initial assessments, the team preserves the distinction between the information available when the problem was first reported and the information established through further investigation. The principal defect record remains associated with the same identifier, while its current classification can be derived from the latest applicable assessment records.

As illustrated in the preceding example, defect classification should reflect available evidence rather than assumptions about the underlying cause. Further investigation and root cause analysis may provide additional information about why a defect occurred and help identify opportunities for improving development and testing practices. Where applicable, defect records should also be associated with relevant requirements, test cases, execution results, application builds, and other work products to maintain traceability between the observed problem and its subsequent resolution.

As reported problems are evaluated and addressed, their status, ownership, and required actions may change, requiring an established workflow that defines how these problems progress and under which conditions they can be considered resolved or closed. The following section examines the **defect life cycle** and how its stages and transitions are represented within the defect management process and maintained in the existing defect register.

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

While a defect status represents the current state of a reported problem within the workflow, its **resolution outcome** describes how the problem has been addressed, while a handling outcome may establish the intended direction of further action. For example, a defect record may have a Closed status because a correction has been successfully verified or because investigation has established that the report duplicates an existing defect. Although both records may have the same status, their resolution outcomes describe different reasons for closure. The following table illustrates common resolution or handling outcomes.

| Resolution or handling outcome | Meaning                                                                                      |
|--------------------------------|----------------------------------------------------------------------------------------------|
| Fixed                          | A correction has been implemented.                                                           |
| Duplicate                      | The problem is already represented by another defect record.                                 |
| Not a Bug                      | Investigation establishes that the reported behavior does not represent a defect.            |
| Deferred                       | A valid defect will not be corrected within the current planned period.                      |
| Cannot Reproduce               | The reported behavior cannot be reproduced with the available information or conditions.     |
| Won't Fix                      | A decision has been made not to correct the identified defect.                               |

Depending on the configured workflow, some of these outcomes may be represented as statuses rather than separate resolution or handling values. The terminology, permitted transitions, and conditions governing those transitions should therefore reflect the established defect management process. When the defect register is maintained as a workbook, these definitions may be organized in separate reference tables within the existing **Classification Criteria** worksheet, providing a consistent basis for recording and interpreting defect management information.

Not every reported problem follows the complete correction and verification path illustrated in the diagram. For example, a duplicate report may be associated with an existing defect, while a deferred defect may remain open for consideration during a subsequent release. Similarly, a report that cannot be reproduced may require additional evidence before an appropriate handling decision can be made. Even when a correction has been implemented, recording a defect as resolved does not necessarily establish that its correction has been successfully verified. If verification reveals that the original problem remains, the defect may be reopened and returned for further investigation or corrective work. A previously closed defect may also be reopened if the same problem reappears, depending on the established workflow.

As reported problems progress through their life cycles, changes to their statuses and assigned responsibilities should be recorded together with the circumstances supporting those changes. When the defect register is maintained as a workbook, this information may be organized in a **Defect Life Cycle History** worksheet, with each management event associated with the corresponding defect identifier. Individual records may establish the previous and resulting statuses, the participant responsible for the next action, the date of the event, and its supporting justification or reference. The current status and assigned responsibility presented in the principal Defect Register worksheet may then be derived from the latest applicable history records, providing visibility into the current state of each reported problem without overwriting its previous management information.

Detailed investigation findings, implemented corrections, resolution outcomes, and verification results may be maintained in a **Defect Resolution and Verification** worksheet. These records are associated with the corresponding defect identifiers and, where applicable, with relevant application builds, test execution records, and supporting evidence. When investigation findings establish new information about the affected component or underlying cause, the corresponding classification records may also be extended in the Defect Assessments worksheet. By maintaining relationships between these records, the team can distinguish the progression of a defect through its life cycle from the technical findings and evidence supporting that progression. The following example illustrates how this information may be maintained for the discount calculation defect introduced in the preceding section.

!!! example "Recording the life cycle of a discount calculation defect"

    When the tester establishes the principal record for DEF-001 in the Defect Register worksheet, the initial status of the reported problem is recorded as New. The corresponding management event is added to the Defect Life Cycle History worksheet, as illustrated in the following extract.

    | Event ID | Defect ID | Previous status | Resulting status | Responsible participant | Event basis                                             |
    |----------|-----------|-----------------|------------------|-------------------------|---------------------------------------------------------|
    | DLE-001  | DEF-001   | Not applicable  | New              | Pending assignment      | The reported problem has been recorded for evaluation.  |

    At this stage, the defect has not yet been evaluated for correction, and its current status can be derived from the recorded management event. As the reported problem is subsequently reviewed, investigated, and addressed, additional events can be associated with the existing defect record.

    To illustrate how the history may develop, assume that DEF-001 is subsequently accepted for correction, assigned to the development team, investigated, and corrected before being made available for verification. The following extract demonstrates the additional records that would be established if these activities were performed.

    | Event ID | Defect ID | Previous status | Resulting status       | Responsible participant | Event basis                                               |
    |----------|-----------|-----------------|------------------------|-------------------------|-----------------------------------------------------------|
    | DLE-002  | DEF-001   | New             | Under Review           | Triage participants     | Evaluation of the reported problem has begun.             |
    | DLE-003  | DEF-001   | Under Review    | Assigned               | Development team        | The defect has been accepted and assigned for correction. |
    | DLE-004  | DEF-001   | Assigned        | In Progress            | Development team        | Investigation and corrective work have begun.             |
    | DLE-005  | DEF-001   | In Progress     | Resolved               | Development team        | A correction has been implemented.                        |
    | DLE-006  | DEF-001   | Resolved        | Ready for Verification | Testing team            | The corrected application build is available for testing. |

    The management events describe how the reported problem progresses through the established workflow, while the technical information supporting its resolution is maintained separately in the Defect Resolution and Verification worksheet. Assuming that investigation confirms the incorrect implementation of the applicable discount percentage and that the corresponding correction is introduced in Build B, the following records could be established.

    | Record ID | Defect ID | Record type           | Recorded information                                             | Application build |
    |-----------|-----------|-----------------------|------------------------------------------------------------------|-------------------|
    | DRV-001   | DEF-001   | Investigation finding | The discount calculation component applies an incorrect rate.    | Build A           |
    | DRV-002   | DEF-001   | Corrective action     | The implementation of the applicable discount rate is corrected. | Build B           |
    | DRV-003   | DEF-001   | Resolution outcome    | Fixed                                                            | Build B           |

    Although the recorded resolution outcome indicates that a correction has been implemented, the defect remains Ready for Verification until the applicable verification activities have been performed. If subsequent confirmation testing establishes that the original problem has been corrected and the applicable closure conditions have been satisfied, a corresponding verification record and closure event can be added. If the problem remains, the defect may instead be reopened for further investigation and corrective work.

    These illustrative records demonstrate how the defect life cycle history and the associated resolution information may develop without replacing the original defect record or its initial classification. The subsequent events and resolution records represent possible future developments rather than completed activities at the time of initial reporting.

The progression of a defect through its life cycle depends not only on the completion of particular activities but also on decisions about its validity, impact, urgency, and appropriate handling. These decisions may influence the assigned responsibilities, the timing of corrective work, and the conditions under which a reported problem can be considered resolved or closed. The following section examines **defect severity and priority**, two important attributes that support these decisions, and how their assessments are maintained within the existing defect register.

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

The severity and priority classifications presented above are illustrative rather than universally applicable, since organizations may establish different classification levels, names, assessment criteria, and expectations regarding response or resolution time. Consistent assessment therefore requires a shared understanding of what each classification represents within the applicable defect management process. When the defect register is maintained as a workbook, the established severity and priority levels and their corresponding assessment criteria may be maintained in separate reference tables within the existing **Classification Criteria** worksheet alongside other defect classification and workflow definitions.

Although severity and priority are related, the consequences of a defect do not independently determine the urgency with which it should be addressed. Defects with the same severity may receive different priorities, while defects with different severity levels may require similarly urgent attention. Responsibility for assigning these attributes depends on the established defect management process. The participant reporting a defect may propose its initial severity based on the available evidence, while developers, testers, and relevant specialists may contribute additional information about its consequences. Priority is commonly determined or confirmed by the participants responsible for coordinating product development, testing, and delivery decisions. These assessments may subsequently be reviewed during defect triage, particularly when participants have different perspectives on the significance or urgency of a reported problem.

The assigned severity and priority classifications, together with their supporting reasoning and assessment status, may be recorded in the existing **Defect Assessments** worksheet, with each assessment associated with the corresponding defect identifier. As further investigation is performed or project circumstances change, additional assessment records may be established without overwriting earlier assessments. For example, investigation may reveal that a defect affects more functionality than initially understood, resulting in a revised severity classification, whereas changes in release objectives, deadlines, dependencies, or product risks may affect its priority without changing its severity. The current severity and priority presented in the principal Defect Register worksheet and individual defect reports may then be derived from the latest applicable assessment records, while distinguishing proposed assessments from those that have been confirmed. The following example illustrates how these attributes may be assessed and maintained according to the consequences of individual defects and the circumstances of an upcoming release.

!!! example "Assessing defect severity and priority for an online shop release"

    In addition to the discount calculation problem already represented by DEF-001, testing of the online shop reveals problems involving payment recovery and the persistence of customer profile preferences. The team establishes principal records for these additional problems in the Defect Register worksheet.

    | Defect ID | Title                                                   |
    |-----------|---------------------------------------------------------|
    | DEF-002   | Duplicate customer charges following payment recovery.  |
    | DEF-003   | Saved profile display preference is not retained.       |

    Using the severity and priority criteria maintained in the Classification Criteria worksheet, the team establishes initial assessments for the three reported problems. Their severity reflects the consequences of the incorrect behavior, while their priority reflects the urgency of addressing each problem in relation to the current release objectives, identified risks, and planned activities. The following extract from the Defect Assessments worksheet presents the proposed assessments and their supporting reasoning.

    | Defect ID | Severity | Priority | Assessment status | Assessment basis                                                                                                            |
    |-----------|----------|----------|-------------------|-----------------------------------------------------------------------------------------------------------------------------|
    | DEF-001   | High     | High     | Proposed          | The defect affects calculation correctness within functionality modified for the release.                                   |
    | DEF-002   | Critical | Critical | Proposed          | The defect may cause significant financial consequences and affects payment recovery functionality included in the release. |
    | DEF-003   | Low      | Low      | Proposed          | The defect has limited consequences and does not significantly affect the current release objectives.                       |

    These assessments provide an initial basis for determining which reported problems require greater attention. However, the relationship between severity and priority may become less direct when additional release circumstances influence the urgency of addressing a defect. Consider the following additional illustrative situations involving the online shop.

    | Defect                                                                                                | Severity | Priority | Assessment basis                                                                                                                                                                                                |
    |-------------------------------------------------------------------------------------------------------|----------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | A product filter must be applied twice before displaying the correct results.                         | Medium   | Medium   | The defect affects customer interactions, but an acceptable workaround exists.                                                                                                                                  |
    | An incorrect promotional heading is displayed on the home page.                                       | Low      | High     | The defect has limited functional impact but must be corrected before the planned promotional campaign begins.                                                                                                  |
    | Payment processing fails for a payment method that is disabled and excluded from the current release. | High     | Low      | The defect would significantly affect payment functionality if enabled, but the affected payment method cannot be accessed or unintentionally enabled in the current release and is not required for delivery.  |

    The promotional heading and disabled payment method examples demonstrate how release circumstances can influence priority independently of severity. If the disabled payment method becomes part of a subsequent release, its priority may need to be increased even though the consequences of its incorrect behavior remain unchanged. Such a change would result in an additional assessment record if the defect were maintained in the register, preserving the reasoning supporting both the original and revised classifications.

Defect severity and priority should also be distinguished from related concepts examined in other chapters. As discussed in [Risk Management](../risk_management/risk_management.md), a product risk level reflects both the likelihood and impact of a potential unwanted event, whereas defect severity concerns the consequences of an identified defect. Discovering a severe defect may influence the assessment of an associated product risk, but its severity classification does not independently constitute a complete risk assessment. Similarly, test priority, which we will discuss in [Test Planning on Test Prioritization](../test_planning/test_planning.md#test-prioritization), concerns the relative importance of performing a selected test rather than the urgency of addressing an identified problem. Although these attributes may influence one another, they support different decisions within testing and defect management.

Severity and priority also contribute to decisions about how a reported defect should be handled throughout its life cycle, but neither attribute independently determines the appropriate resolution outcome. A defect with Critical priority may require immediate investigation, containment, or another corrective action rather than an immediately implemented permanent correction, while a defect with Low priority does not automatically require a decision to defer it or leave it unresolved. Establishing an appropriate handling decision requires consideration of the available evidence, assessed consequences, current circumstances, and feasible actions. Since these decisions depend on the quality and completeness of the information available about the observed problem, the following section examines **defect reporting** and how detailed information about reported problems is communicated and maintained within the existing defect register.

## Defect Reporting

A **defect report** is a work product that documents an observed problem and provides a shared reference for its investigation and subsequent management. Its purpose is to communicate the observed behavior and the circumstances under which it occurred so that the responsible participants can investigate the problem without unnecessarily repeating the initial discovery process. Although a defect report may be presented as an individual document, its information is commonly maintained within a defect management system or an associated defect register. In this arrangement, the individual defect report provides a detailed representation of the information associated with a particular reported problem, while the defect register provides a consolidated representation of multiple defect records and their current management attributes.

Before establishing a new defect record, the participant identifying the problem should determine whether it has already been reported by searching the existing defect register using relevant functionality, observed behavior, error messages, or other identifying characteristics. If an existing record describes the same problem, additional reproduction information or supporting evidence may be associated with that record according to the established defect management process. However, similar symptoms do not necessarily indicate the same underlying defect, so the available information should be evaluated before determining whether a separate record is necessary. When a new problem is reported, its documentation should establish what happened, where and under what circumstances the problem occurred, and how it may be reproduced or investigated. The following table illustrates the essential information generally needed to establish an actionable defect report.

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

These information elements do not necessarily need to be maintained as separate fields. For example, preconditions, test data, and reproduction steps may be combined within a structured description, while environment information and supporting evidence may be available through a referenced test execution record. Other information, such as the unique identifier, reporter, and creation date, may be generated automatically by the defect management system. When the defect register is maintained as a workbook, the principal identifying and reporting information may be maintained in the existing **Defect Register** worksheet, while detailed observations, reproduction conditions, expected and actual results, and supporting evidence may be organized in a **Defect Reporting Details** worksheet. By associating these details with the corresponding defect identifier, the team can preserve the original observation and supplement it with additional information as further reproduction attempts or investigations are performed.

Beyond documenting the initial observation, an individual defect report may present additional information supporting the management of the reported problem throughout its life cycle. Much of this information is established through the classification, assessment, and management activities examined in the preceding sections. Rather than maintaining these attributes independently within each defect report, they may be retrieved from the corresponding records within the defect register. The following table illustrates additional information that may be presented in a defect report and the worksheets in which its underlying records may be maintained.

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

The relationships between defect records and other work products may be maintained in a **Defect Traceability** worksheet, with each relationship associated with the relevant defect identifier, referenced item, and relationship type. This arrangement allows a defect to be associated with multiple requirements, test cases, execution records, product risks, or related defects without repeatedly recording their detailed information within the defect register. Where the information required to investigate a problem is already maintained in another work product, the corresponding reference may provide access to that information without requiring an independently maintained copy.

The distinction between essential reporting information and additional management attributes does not establish a universal classification of mandatory and optional fields. The selection of fields, the stage at which they must be completed, and the responsibilities for maintaining them depend on organizational practices, product characteristics, project requirements, team responsibilities, and the established defect management workflow. For example, an organization may require severity and priority to be proposed during initial reporting or determined during subsequent triage. Similarly, a web application may require browser and operating system information, a mobile application may require the device model and operating system version, and a distributed application may require service versions or correlation identifiers. Projects subject to contractual or regulatory requirements may additionally require formal approvals, detailed change histories, or specific supporting evidence.

Regardless of the selected fields, defect reports should communicate observed facts accurately and concisely, distinguishing them from investigation hypotheses and confirmed findings. As established during defect classification, the location at which incorrect behavior is observed does not necessarily indicate where the underlying defect originates. Reproduction instructions should therefore focus on relevant actions and conditions rather than unsupported assumptions about the cause. When a problem cannot be reproduced consistently, its observed frequency, circumstances of occurrence, and reproduction attempts should be documented where known, since the absence of consistent reproduction does not establish that the reported problem is invalid. Supporting evidence may be particularly important in such circumstances, but it should complement rather than replace the written description. Sensitive customer information, authentication credentials, payment details, and other confidential data must also be protected according to the applicable security and data handling requirements.

By maintaining the information required for defect reporting within related worksheets, the team can retrieve the records associated with a particular defect identifier and present them as an individual defect report. Where a standalone document is required for communication, review, or formal documentation, it may be generated from the existing records, reflecting the information available at the time of its preparation. Subsequent findings and management decisions continue to be maintained within the underlying defect register rather than through independent updates to the generated document. The following example illustrates how the existing defect register for an online shop can be extended with detailed reporting information and traceability references to support the preparation of an individual defect report.

!!! example "Recording detailed defect information and preparing a defect report"

    The discount calculation defect represented by DEF-001 was introduced in the preceding sections to illustrate the establishment of principal defect records, classification assessments, and life cycle information. To establish the detailed reporting information associated with this defect, the team examines the circumstances under which the problem was originally identified and subsequently reproduced.

    During system testing of the online shop release, Tester A executes test case TC-DISC-01 against Build A to evaluate whether an eligible 10% discount is correctly applied to a shopping cart containing products worth €100. Although the expected shopping cart total is €90, the application displays €95. The tester records the execution result as RUN-001, checks that the problem is not already represented by an existing defect record, and establishes the principal record for DEF-001. A subsequent reproduction attempt recorded as RUN-002 establishes that the same discrepancy occurs under the same recorded conditions.

    The reporting information identifying the participant responsible for the original report is associated with the existing principal record in the Defect Register worksheet.

    | Defect ID | Reporter | Reporting date      |
    |-----------|----------|---------------------|
    | DEF-001   | Tester A | Not specified       |

    The detailed information describing the original observation and its reproduction conditions is maintained in the Defect Reporting Details worksheet. The following extract presents the information associated with DEF-001.

    | Reporting element | Recorded information                                                                                                                               |
    |-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
    | Defect ID         | DEF-001                                                                                                                                            |
    | Environment       | Designated system testing environment                                                                                                              |
    | Application build | Build A                                                                                                                                            |
    | Preconditions     | The customer is signed in, is eligible for the selected promotion, and has a shopping cart containing products worth €100.                         |
    | Test data         | Shopping cart subtotal of €100 and an eligible discount of 10%. No other discounts are applied.                                                    |
    | Steps to reproduce | 1. Open the shopping cart containing products worth €100.<br>2. Apply the eligible 10% discount.<br>3. Review the calculated shopping cart total. |
    | Expected result   | The application applies a discount of €10 and displays a shopping cart total of €90.                                                               |
    | Actual result     | The application applies a reduction of €5 and displays a shopping cart total of €95.                                                               |

    The original observation remains unchanged when the tester subsequently reproduces the problem. Instead, the additional reproduction information is associated with DEF-001 through a supplementary record in the Defect Reporting Details worksheet.

    | Defect ID | Reporting element    | Recorded information                                                   |
    |-----------|----------------------|------------------------------------------------------------------------|
    | DEF-001   | Reproduction attempt | The same discrepancy was reproduced under the same recorded conditions.|

    The corresponding requirement, test case, and execution records are associated with DEF-001 through individual relationships maintained in the Defect Traceability worksheet.

    | Defect ID | Referenced item type | Referenced item ID | Relationship                    |
    |-----------|----------------------|--------------------|---------------------------------|
    | DEF-001   | Requirement          | REQ-DISC-01        | Affected requirement            |
    | DEF-001   | Test case            | TC-DISC-01         | Associated test case            |
    | DEF-001   | Test execution       | RUN-001            | Initial observation             |
    | DEF-001   | Test execution       | RUN-002            | Reproduction evidence           |

    The execution records provide supporting evidence of the observed discrepancy and its subsequent reproduction. Additional evidence, such as a screenshot showing the original subtotal, applied discount, and resulting total, may also be associated with the detailed reporting records where available.

    Together with the principal defect record, initial classification, proposed severity and priority assessments, and initial life cycle event established in the preceding sections, these records provide the information required to prepare an individual defect report for DEF-001. The following table identifies the information retrieved from the corresponding worksheets when preparing this report.

    | Source worksheet                   | Information presented in the defect report                                                        |
    |------------------------------------|---------------------------------------------------------------------------------------------------|
    | Defect Register                    | Defect identifier, title, reporter, and reporting date.                                           |
    | Defect Reporting Details           | Observation, environment, application build, reproduction conditions, and supporting evidence.    |
    | Defect Assessments                 | Initial classification and proposed severity and priority assessments.                            |
    | Defect Life Cycle History          | Initial status and assigned responsibility.                                                       |
    | Defect Traceability                | Associated requirement, test case, and execution references.                                      |
    | Defect Resolution and Verification | Investigation findings, resolution information, and verification results when available.          |

    At the time of preparing the initial defect report, DEF-001 has the New status, its severity and priority assessments remain proposed, and responsibility for corrective work has not yet been assigned. Since the affected component and underlying cause have not yet been established, and no correction or verification has been performed at this stage, the report identifies this information as unavailable rather than presenting assumptions as confirmed findings.

    If a standalone Defect Report is required, the team can generate it using the records associated with DEF-001 without independently maintaining another collection of the same information. Subsequent reports can be generated as additional assessments, handling decisions, investigation findings, and verification results become available.

The relationships maintained within the Defect Traceability worksheet establish **traceability** between the applicable requirement, the test case, and the execution records through which the problem was identified and reproduced. These relationships remain associated with the principal defect record and are presented within the individual defect report, as illustrated in the following diagram.

```mermaid
flowchart LR
    A["Requirement<br/>REQ-DISC-01"]
    B["Test Case<br/>TC-DISC-01"]
    C["Initial Execution<br/>RUN-001"]
    D["Reproduction Execution<br/>RUN-002"]
    E["Defect Record<br/>DEF-001"]
    F["Individual Defect Report"]

    A -->|Evaluated by| B
    B -->|Executed as| C
    B -->|Re-executed as| D
    A -.->|Affected requirement| E
    B -.->|Associated test case| E
    C -->|Initial observation| E
    D -->|Additional evidence| E
    E -->|Consolidated representation| F
```

Maintaining these relationships allows subsequent investigation findings, corrected application builds, and verification results to be associated with the original observation while preserving the distinction between historical information and current management attributes. As additional information becomes available, the corresponding records within the defect register are extended, providing an increasingly complete basis for evaluating the validity, significance, urgency, and appropriate handling of reported problems. The following section examines **defect triage** and how its resulting assessments and handling decisions are maintained within the existing defect register.

## Defect Triage

**Defect triage** is the process of evaluating reported problems and determining how they should be handled within the established defect management process. It involves reviewing existing defect records to assess the validity and significance of the reported problems, confirm or revise their classifications, and establish responsibility for subsequent actions. Rather than ensuring that every reported problem is corrected immediately, defect triage supports informed and consistent handling decisions based on the nature of the problem and the available information, as illustrated in the following diagram.

![Defect triage outcomes](./assets/images/defect_triage_outcomes.png)

The outcomes illustrated in the diagram represent different ways of handling reported problems rather than mandatory defect statuses or final resolutions. Some establish an agreed direction for further action, while others indicate that additional investigation or information is required before a decision can be made. Determining an appropriate outcome therefore requires consideration of both the available evidence and the broader product, testing, and delivery circumstances, as illustrated in the following table.

| Triage consideration                 | Assessment focus                                                                                          |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Validity                             | Whether the observed behavior represents a defect in the application or another work product.             |
| Available information                | Whether the report contains sufficient information to support investigation and evaluation.               |
| Existing defect records              | Whether the same problem is already represented by another defect record.                                 |
| Scope of the reported problem        | Whether the report describes a single defect or several independent problems requiring separate handling. |
| Severity                             | Whether the assigned severity accurately reflects the identified consequences of the defect.              |
| Priority                             | How urgently the defect should be addressed within the current product and release circumstances.         |
| Product risks                        | How the defect affects identified product risks and whether additional risks need to be considered.       |
| Testing and development dependencies | Whether the defect prevents other testing or development activities from progressing.                     |
| Resolution feasibility               | Whether the required expertise, resources, and time are available to address the defect.                  |
| Remaining risk                       | What consequences and uncertainties would remain if correction were postponed or not performed.           |

These considerations are often evaluated collectively, since an appropriate handling decision may require knowledge of different aspects of the application and project. Testers contribute information about the observed behavior, reproduction conditions, and supporting evidence, while test leads evaluate implications for testing objectives, schedules, and completion criteria. Developers and development leads contribute technical knowledge concerning affected components, dependencies, and potential resolution effort, whereas product owners or product managers assess the significance of reported problems in relation to customer needs, product objectives, and release expectations. Relevant specialists may also participate when additional expertise is required in areas such as security, performance, accessibility, infrastructure, or external integrations.

The involvement of these participants depends on the nature of the reported problems and the responsibilities established within the organization or project. Not every defect requires collective review by all participants, and decisions may be made during scheduled triage meetings or continuously as part of the team's regular workflow. The frequency and formality of these reviews should reflect the number and significance of reported problems, the pace of development, and the current delivery circumstances. Defects requiring immediate attention should therefore be reviewed and, where necessary, escalated through the agreed arrangements rather than remain unaddressed until the next scheduled review.

During defect triage, participants use the consolidated information presented in the Defect Register worksheet to identify reported problems requiring review, compare their significance and urgency, and monitor the progression of previously agreed actions. Where more detailed information is required, the participants may examine the associated reporting details, assessments, management history, investigation findings, and traceability references directly or through individual defect reports derived from these records. The resulting triage decisions should establish the agreed handling outcome, its supporting justification, and the next required actions while preserving the original observations and supporting evidence.

When the defect register is maintained as a workbook, the established triage outcomes and their meanings may be maintained in an additional reference table within the existing **Classification Criteria** worksheet, while individual decisions may be recorded in a **Defect Triage** worksheet. Each decision is associated with the corresponding defect identifier and may include a unique decision identifier, the agreed outcome, supporting justification, decision date, participating individuals, and next required action. Subsequent triage decisions may be added when further information or changes in project circumstances affect the original decision, allowing the team to preserve the history of how each reported problem has been evaluated.

Where triage results in confirmed or revised classifications, corresponding assessment records are added to the Defect Assessments worksheet, while changes to statuses and assigned responsibilities are recorded in the Defect Life Cycle History worksheet. Newly established relationships with requirements, product risks, or other defect records are maintained in the Defect Traceability worksheet. These records may reference the corresponding triage decision to preserve the relationship between the decision and the resulting changes without independently maintaining the same information in several places. The current management attributes presented in the principal Defect Register worksheet and individual defect reports can then be derived from the latest applicable records, as illustrated in the following diagram.

```mermaid
flowchart LR
    A["Defect Register"]
    B["Associated Defect Records"]
    C["Defect Triage"]
    D["Triage Decision Records"]
    E["Defect Assessments"]
    F["Defect Life Cycle History"]
    G["Defect Traceability"]
    H["Individual Defect Reports"]

    A -->|Identify problems requiring review| C
    B -->|Provide detailed information and evidence| C
    C -->|Record agreed decisions| D

    D -->|Confirm or revise assessments| E
    D -->|Establish management changes| F
    D -->|Establish relevant relationships| G

    D -->|Current handling outcomes| A
    E -->|Current assessments| A
    F -->|Current management attributes| A

    A -->|Principal and current information| H
    B -->|Associated detailed information| H
    D -->|Handling decisions| H
    E -->|Assessment information| H
    F -->|Management history| H
    G -->|Traceability references| H
```

The following example demonstrates how the results of a defect triage review may extend the information maintained within the existing defect register for an online shop.

!!! example "Conducting defect triage and extending defect management records"

    During testing of the online shop release, the team reviews several reported problems involving discount calculations, payment recovery, customer profile preferences, and other application functionality. In addition to DEF-001, DEF-002, and DEF-003 introduced in the preceding sections, the team considers five additional reports for which principal records have been established in the Defect Register worksheet.

    | Defect ID | Title                                                               |
    |-----------|---------------------------------------------------------------------|
    | DEF-004   | Incorrect discounted total displayed during checkout.               |
    | DEF-005   | Discount unavailable for an ineligible customer.                    |
    | DEF-006   | Payment confirmation message occasionally fails to appear.          |
    | DEF-007   | Shopping cart becomes unresponsive after changing product quantity. |
    | DEF-008   | Incorrect product filtering and an unrelated profile display issue. |

    The participants examine the information associated with the eight reported problems, including the available evidence, previously established severity and priority assessments, release objectives, and identified product risks. Using the triage outcomes established in the Classification Criteria worksheet, the team records the resulting decisions in the Defect Triage worksheet.

    | Decision ID | Defect ID | Triage outcome         | Decision basis                                                                                      | Next action                                                                                  |
    |-------------|-----------|------------------------|-----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
    | DTD-001     | DEF-001   | Accepted               | The observed behavior contradicts the specified calculation rule and affects the planned release.   | Investigate the calculation behavior and implement an appropriate correction.                |
    | DTD-002     | DEF-002   | Accepted               | The defect has significant financial consequences and concerns payment recovery risk R-01.          | Initiate immediate investigation.                                                            |
    | DTD-003     | DEF-003   | Deferred               | The defect has limited consequences and does not significantly affect current release objectives.   | Retain the defect record and review it during subsequent release planning.                   |
    | DTD-004     | DEF-004   | Duplicate              | Investigation establishes that the behavior originates from the defect recorded as DEF-001.         | Associate additional evidence with DEF-001 and record the duplicate relationship.            |
    | DTD-005     | DEF-005   | Not a Bug              | The observed behavior complies with the specified promotion eligibility rules.                      | Record the applicable requirement and the reason for the decision.                           |
    | DTD-006     | DEF-006   | Needs More Information | The available report does not establish the relevant application state or payment response.         | Request additional execution information and supporting evidence.                            |
    | DTD-007     | DEF-007   | Cannot Reproduce       | Reproduction attempts under the available conditions have been unsuccessful.                        | Record the attempts and determine whether further investigation or monitoring is required.   |
    | DTD-008     | DEF-008   | Split                  | The report contains two independent problems requiring separate handling.                           | Create or associate separate defect records and evaluate each problem individually.          |

    Although these records establish the agreed handling outcomes, some decisions also result in changes to information maintained in other worksheets. For DEF-001 and DEF-002, the participants review the proposed severity and priority assessments established in the preceding sections and confirm their classifications. The corresponding records are added to the Defect Assessments worksheet and associated with the triage decisions that established them.

    | Defect ID | Severity | Priority | Assessment status | Decision reference |
    |-----------|----------|----------|-------------------|--------------------|
    | DEF-001   | High     | High     | Confirmed         | DTD-001            |
    | DEF-002   | Critical | Critical | Confirmed         | DTD-002            |

    The proposed Low severity and Low priority assessments for DEF-003 remain associated with its defect record, but the decision to defer its correction does not independently establish that these assessments have been formally confirmed. Consequently, the register preserves the distinction between the proposed assessments and the confirmed handling decision.

    Following the acceptance of DEF-001 for correction, responsibility for investigating and correcting the defect is assigned to the development team responsible for discount calculations. The corresponding management events are added to the Defect Life Cycle History worksheet.

    | Event ID | Defect ID | Previous status | Resulting status | Responsible participant                                | Decision reference |
    |----------|-----------|-----------------|------------------|--------------------------------------------------------|--------------------|
    | DLE-002  | DEF-001   | New             | Under Review     | Triage participants                                    | DTD-001            |
    | DLE-003  | DEF-001   | Under Review    | Assigned         | Development team responsible for discount calculations | DTD-001            |

    The triage review also establishes relationships between reported defects and previously identified product risks. These relationships, together with the duplicate relationship established for DEF-004, are recorded in the Defect Traceability worksheet.

    | Defect ID | Referenced item type | Referenced item ID | Relationship          | Decision reference |
    |-----------|----------------------|--------------------|-----------------------|--------------------|
    | DEF-001   | Product risk         | R-02               | Associated risk       | DTD-001            |
    | DEF-002   | Product risk         | R-01               | Associated risk       | DTD-002            |
    | DEF-004   | Defect               | DEF-001            | Duplicates            | DTD-004            |

    The relationship between DEF-002 and R-01 provides information that may influence the assessment of the associated payment recovery risk. Since the discovery of a defect may affect the information supporting an existing risk assessment, the team should review the applicable assessment records in the Risk Register and determine whether reassessment or additional control actions are necessary.

    Together, the triage decisions, confirmed assessments, management events, and traceability records extend the information associated with the existing defect records. For DEF-001, the current status is now Assigned, its High severity and High priority assessments have been confirmed, and responsibility for corrective work has been established. These attributes can be retrieved when presenting the current Defect Register view or generating an updated individual defect report without replacing the original reproduction instructions, expected and actual results, execution references, or supporting evidence.

    At this stage, the triage decisions do not establish that any corrective work has been completed or verified. Investigation findings, implemented corrections, and subsequent verification results will be maintained in the Defect Resolution and Verification worksheet as the corresponding activities are performed. Similarly, the decision to split DEF-008 establishes the need for separate handling but does not indicate that the resulting defect records have already been created or confirmed.

Decisions to defer a defect or not implement a correction require consideration of the consequences of leaving it unresolved. As discussed in [Risk Management](../risk_management/risk_management.md), decisions concerning remaining product risks should involve the participants authorized to evaluate and accept those risks. Deferring a defect does not automatically establish that its associated risk has been accepted or that the applicable exit criteria have been satisfied, just as an unsuccessful reproduction attempt does not establish that a reported problem is invalid. Triage decisions may therefore require reassessment when investigation findings, additional execution results, changes in release objectives, or revised risk assessments affect the circumstances supporting the original decision. Recording subsequent decisions and their supporting information within the existing Defect Triage worksheet allows the team to maintain visibility into these changes and preserve the reasoning supporting earlier decisions.

While defect triage establishes how individual reported problems should be handled, evaluating the overall defect management situation requires a broader view of the number, significance, distribution, and progression of reported defects. The information accumulated throughout the defect register provides a basis for deriving quantitative measurements without requiring the underlying defect information to be recorded again. The following section examines **defect metrics** and how these measurements support the evaluation of defect management activities and inform testing and delivery decisions.

## Defect Metrics

**Defect metrics** are quantitative measurements derived from defect information that support the evaluation of reported problems, their significance, distribution, and progression throughout the defect management process. They provide a consolidated perspective that complements the evaluation of individual defect records, enabling teams to identify recurring problems, monitor outstanding corrective work, and recognize patterns requiring further investigation. These measurements are derived from information accumulated within the defect register throughout defect reporting, classification, assessment, triage, resolution, and verification activities.

When the defect register is maintained as a workbook, the records established in the preceding sections provide the underlying information required to derive these measurements. The following table illustrates common defect metrics, their measurement focus, and the principal sources from which the corresponding information may be obtained.

| Defect metric                | Measurement focus                                                                                          |
| ---------------------------- | -----------------------------------------------------------------------------------------------------------|
| Reported defect count        | Number of defect reports recorded within a specified scope or reporting period.                            |
| Confirmed defect count       | Number of reported problems confirmed as distinct defects.                                                 |
| Defect severity distribution | Distribution of defects according to their assessed severity levels.                                       |
| Defect priority distribution | Distribution of defects according to their assigned priorities.                                            |
| Defect status distribution   | Distribution of defect records across the established defect life cycle statuses.                          |
| Triage outcome distribution  | Distribution of reviewed defect reports according to their agreed handling outcomes.                       |
| Defect distribution by area  | Distribution of defects across affected functionality, components, or other work products.                 |
| Outstanding defect count     | Number of confirmed defects that remain unresolved according to the established management workflow.       |
| Defect reporting rate        | Number of newly reported defect records per unit of time.                                                  |
| Defect closure rate          | Number of defect closure events per unit of time.                                                          |
| Defect age                   | Elapsed time since a defect was reported, measured at a specified reporting point.                         |
| Defect resolution time       | Elapsed time between defect reporting and the recorded resolution event.                                   |
| Defect reopening rate        | Proportion of eligible defect records reopened during a specified evaluation period.                       |
| Defect density               | Number of confirmed defects relative to a defined measure of the size of the evaluated test object.        |
| Defect removal effectiveness | Proportion of known defects removed before a defined milestone relative to the known defect population.    |

The selection of appropriate defect metrics depends on the objectives of the evaluation. For example, combining severity assessments with defect age may help identify significant defects that have remained unresolved for extended periods, while examining defect distribution across application areas alongside defect density may help identify areas requiring additional investigation. Deriving meaningful measurements requires consistent definitions of the records, events, and measurement boundaries included in each calculation. The number of reported problems should be distinguished from the number of confirmed defects, since defect reports may subsequently be classified as duplicates, expected behavior, or problems requiring additional investigation. Similarly, a closed defect record does not necessarily represent a corrected defect, as closure may result from different handling outcomes or resolutions.

The established metric definitions, measurement scopes, calculation rules, information sources, reporting periods, and derived results may be maintained in a **Defect Metrics** worksheet. Rather than independently maintaining defect classifications, statuses, or handling outcomes within this worksheet, the corresponding measurements are derived from the applicable records maintained elsewhere in the workbook. Where a defect has multiple assessment, triage, or management history records, measurements describing its current state should use the latest applicable information at the selected measurement point, while measurements describing changes or event frequencies may require the evaluation of multiple historical records.

Defect metrics may be expressed as absolute counts, proportions, rates, durations, or normalized measurements. Absolute counts describe the number of records satisfying specified conditions, while proportions establish their relationship to a defined population. Rates describe the frequency of events within specified time intervals, durations measure elapsed time between relevant events, and normalized measurements support comparisons relative to an established measurement basis. For example, the proportion of reviewed defect reports associated with a particular triage outcome can be calculated using the following formula.

$$
\text{Triage Outcome Proportion} =
\frac{\text{Reports with the Selected Outcome}}
{\text{Total Reviewed Reports}}
\times 100\%
$$

The resulting percentage describes the relative frequency of the selected handling outcome within the reviewed population. When evaluating the distribution of current triage outcomes, each reviewed defect report should be counted once according to its latest applicable decision rather than counted repeatedly because several triage decisions have been recorded for it. Measurements based on recorded dates and management events provide additional information about the progression of defect records through the established workflow, as illustrated in the following table.

| Metric                 | Calculation basis                                                              |
| ---------------------- | ------------------------------------------------------------------------------ |
| Defect reporting rate  | Number of newly reported defect records divided by the reporting interval.     |
| Defect closure rate    | Number of defect closure events divided by the reporting interval.             |
| Defect age             | Measurement date and time minus the original reporting date and time.          |
| Defect resolution time | Recorded resolution date and time minus the original reporting date and time.  |

When deriving these measurements, the team needs to establish consistent rules for handling reopened defects, repeated closure events, deferred defects, and records that have not yet reached the relevant life cycle stage. For example, rather than calculating defect resolution time for an unresolved defect using an assumed resolution date, the team may measure its current age to determine how long the problem has remained outstanding. Where a defect has been resolved more than once, the calculation rules should specify whether resolution time refers to the first resolution, the latest resolution, or another defined resolution event.

The **defect reopening rate** provides additional information about defects that require further investigation or corrective work following a previous resolution or closure. It may be calculated using the following formula.

$$
\text{Defect Density} =
\frac{\text{Number of Confirmed Defects}}
{\text{Size of the Evaluated Test Object}}
$$

The eligible population and evaluation period should be defined consistently according to the measurement objectives and established defect management workflow. For example, the population may consist of defect records that reached a resolved or closed state during a specified period and were subsequently observed for reopening within a defined interval. Where a defect is reopened more than once, it should be counted once when measuring the proportion of reopened defects, while individual reopening events may be counted separately when evaluating the frequency of reopening activities.

Other defect metrics support comparisons relative to a defined measurement basis. **Defect density** relates the number of confirmed defects to the size of the evaluated test object and can be calculated using the following formula.

$$
\text{DRE} =
\frac{D_{\text{removed}}}
{D_{\text{removed}} + D_{\text{remaining}}}
\times 100\%
$$

In this calculation, $D_{\text{removed}}$ represents the number of distinct confirmed defects removed before the specified milestone, while $D_{\text{remaining}}$ represents the number of distinct known defects that remained in the evaluated product at that milestone. The latter includes previously identified defects that remained in the product and additional defects attributable to the evaluated product version that were discovered during a defined observation period after the milestone. Records closed because they duplicate existing defects or describe expected behavior should not be counted as removed defects. Similarly, a decision to defer correction or accept the associated risk does not establish that a defect has been removed. The calculation should therefore use applicable resolution and verification information rather than rely solely on defect statuses. Since the resulting measurement depends on the completeness of the available defect information and the duration of the subsequent observation period, it represents removal effectiveness relative to known defects rather than all defects that may exist within the product.

For measurements involving proportions, rates, or normalized values, the corresponding denominator must be available and greater than zero. Where no eligible records exist or the applicable measurement basis is unavailable, the result should be identified as not applicable or unavailable rather than represented as zero. The following example illustrates how the information established throughout the online shop defect management process may be used to derive measurements within the Defect Metrics worksheet.

!!! example "Deriving and evaluating defect metrics for an online shop"

    Continuing the online shop example, the team uses the information accumulated within the defect register at the completion of the triage review described in the preceding section. The Defect Register worksheet contains eight principal defect records, while the Defect Triage worksheet establishes the handling outcomes agreed for these reports.

    To determine the number of distinct confirmed defects, the team evaluates the recorded triage decisions rather than treating every reported problem as a confirmed defect. The Accepted outcomes for DEF-001 and DEF-002 establish that these reports represent valid defects requiring correction, while the Deferred outcome for DEF-003 establishes that it represents a valid defect whose correction has been postponed.

    In contrast, DEF-004 duplicates an existing defect, DEF-005 describes expected behavior, DEF-006 and DEF-007 require further consideration, and DEF-008 contains two independent problems requiring separate evaluation. Consequently, the available information establishes the following measurements, which are recorded in the Defect Metrics worksheet.

    | Defect metric                   | Measurement result | Information source             |
    |---------------------------------|--------------------|--------------------------------|
    | Reported defect count           | 8                  | Defect Register                |
    | Reviewed defect report count    | 8                  | Defect Triage                  |
    | Confirmed defect count          | 3                  | Defect Register, Defect Triage |
    | Defects accepted for correction | 2                  | Defect Triage                  |
    | Deferred confirmed defect count | 1                  | Defect Triage                  |

    These measurements distinguish the overall population of reported problems from the smaller population of confirmed defects and those accepted for correction. To examine the distribution of the reviewed reports according to their handling outcomes, the team calculates the proportion associated with each outcome using the decision records maintained in the Defect Triage worksheet. For example, two of the eight reviewed reports were assigned the Accepted outcome.

    $$
    \text{Accepted Report Proportion} =
    \frac{2}{8} \times 100\% = 25\%
    $$

    Applying the same calculation to the remaining handling outcomes produces the following distribution, which is maintained as an additional measurement table within the Defect Metrics worksheet.

    **Distribution of Defect Triage Outcomes**

    | Triage outcome         | Number of reports | Proportion of reviewed reports |
    |------------------------|-------------------|--------------------------------|
    | Accepted               | 2                 | 25.0%                          |
    | Deferred               | 1                 | 12.5%                          |
    | Duplicate              | 1                 | 12.5%                          |
    | Not a Bug              | 1                 | 12.5%                          |
    | Needs More Information | 1                 | 12.5%                          |
    | Cannot Reproduce       | 1                 | 12.5%                          |
    | Split                  | 1                 | 12.5%                          |
    | **Total**              | **8**             | **100%**                       |

    While this distribution describes how the eight reviewed reports are being handled, the significance and urgency of the three distinct confirmed defects can be evaluated using the information maintained in the Defect Assessments worksheet. During triage, the participants confirmed the High severity and High priority assessments for DEF-001 and the Critical severity and Critical priority assessments for DEF-002. The Low severity and Low priority assessments for DEF-003 remain proposed rather than confirmed.

    To preserve this distinction, the team derives the following distribution using only confirmed severity and priority assessments, while retaining defects without confirmed assessments as a separate category.

    **Distribution of Confirmed Severity and Priority Assessments**

    | Classification level | Severity count | Priority count |
    |----------------------|----------------|----------------|
    | Critical             | 1              | 1              |
    | High                 | 1              | 1              |
    | Medium               | 0              | 0              |
    | Low                  | 0              | 0              |
    | Not yet confirmed    | 1              | 1              |
    | **Total**            | **3**          | **3**          |

    The distribution indicates that two of the three confirmed defects have confirmed severity and priority assessments. The completeness of these assessments can therefore be expressed as an additional measurement.

    $$
    \text{Assessment Confirmation Proportion} =
    \frac{2}{3} \times 100\% \approx 66.7\%
    $$

    These measurements identify DEF-002 as requiring particular attention because of its Critical severity and priority assessments, potential financial consequences, and relationship to the payment recovery risk R-01. The proposed assessments for DEF-003 also identify information that may require confirmation during subsequent defect reviews. Although the associated risk information may contribute to the interpretation of these measurements, its current assessment should be obtained from the applicable records maintained in the Risk Register.

    The team can also establish that three confirmed defects remain outstanding at this measurement point. DEF-001 and DEF-002 have been accepted for correction, while correction of DEF-003 has been deferred. No completed correction or verification has been established for these defects at the completion of the triage review. The corresponding measurement is therefore derived from the confirmed defect population, agreed handling decisions, and available resolution information.

    | Defect metric            | Measurement result | Measurement basis                                                     |
    |--------------------------|--------------------|-----------------------------------------------------------------------|
    | Outstanding defect count | 3                  | Two defects accepted for correction and one deferred confirmed defect.|

    Although the available records support these measurements, other defect metrics require additional information about the management histories, classification assessments, evaluated test object, and relevant reporting periods. The team identifies these information requirements within the Defect Metrics worksheet so that the corresponding measurements can be derived when the necessary records become available.

    **Additional Defect Measurement Requirements**

    | Defect metric                | Additional information required                                                                         | Information source                                                     |
    |------------------------------|---------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
    | Defect status distribution   | Current life cycle status of each included defect record.                                               | Defect Life Cycle History                                              |
    | Defect distribution by area  | Applicable classification assessments for the complete measurement population.                          | Defect Assessments                                                     |
    | Defect reporting rate        | Reporting dates and a defined measurement interval.                                                     | Defect Register                                                        |
    | Defect closure rate          | Closure events and a defined measurement interval.                                                      | Defect Life Cycle History                                              |
    | Defect age                   | Original reporting dates and the selected measurement date.                                             | Defect Register                                                        |
    | Defect resolution time       | Original reporting dates and applicable resolution events.                                              | Defect Register, Defect Life Cycle History                             |
    | Defect reopening rate        | Reopening history, evaluation period, and a consistently defined population of eligible defect records. | Defect Life Cycle History                                              |
    | Defect density               | An appropriate measure of the size of the evaluated test object.                                        | Test object size information                                           |
    | Defect removal effectiveness | Defects removed before the milestone, defects remaining at the milestone, and subsequent discoveries.   | Defect Resolution and Verification, subsequent defect records          |

    Rather than assigning assumed values to these measurements, the team records them as unavailable at the selected measurement point. As additional assessments, management events, investigation findings, corrective actions, and verification results are established, the corresponding measurements can be recalculated from the updated underlying records without independently maintaining the same defect information within the Defect Metrics worksheet.

As demonstrated by the example, defect metrics should be interpreted in relation to one another and the circumstances under which their underlying information was established. A decrease in the number of outstanding defects may reflect successful corrective activities, revised validity decisions, or changes in the measurement scope, while an increase in reported defects may result from more extensive testing rather than a deterioration in application quality. Quantitative measurements should therefore be considered alongside qualitative information about the significance of reported problems, the reasons for handling decisions, remaining uncertainties, and the results of corrective activities.

Depending on the reporting objectives and established reporting requirements, selected measurements derived from the Defect Metrics worksheet may be presented within the **Test Progress Report** and the **Test Completion Report** or made available through dedicated reports and dashboards generated from the underlying defect records. During test monitoring and control, the Test Progress Report uses defect metrics to communicate the current defect management situation, identify significant changes and emerging trends, and support decisions concerning outstanding defects and corrective actions. At test completion, the Test Completion Report provides a consolidated evaluation of defect information within the completed testing scope, including the significance of identified defects, the results of corrective activities, and the implications of remaining defects for testing objectives, completion criteria, and product risks. Although the same metrics may contribute to both reports, their measurement periods, scope, and interpretation reflect the different purposes of progress and completion reporting.

By providing a consolidated perspective on reported problems and their progression, defect metrics establish a connection between the management of individual defects and the broader evaluation of testing activities. The following chapter, [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md), examines how these measurements are considered alongside test execution results, coverage measurements, product risks, resource utilization, and other testing information to evaluate testing progress, determine appropriate corrective actions, and assess whether the established testing objectives and completion conditions have been satisfied.
