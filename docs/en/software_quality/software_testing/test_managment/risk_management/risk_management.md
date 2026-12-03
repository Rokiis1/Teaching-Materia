# Risk Management

## Table of Contents: Risk Management

- [Risk Management in Software Testing](#risk-management-in-software-testing)
- [Product Risks and Project Risks](#product-risks-and-project-risks)
- [Risk Identification](#risk-identification)
- [Risk Assessment](#risk-assessment)
- [Risk Control](#risk-control)
- [Risk-Based Testing](#risk-based-testing)
- [Risk Metrics](#risk-metrics)

**Risk Management** examines how risks associated with software quality and the achievement of project objectives are identified, assessed, and controlled throughout the development lifecycle. The chapter begins by establishing the role of risk management in software testing and distinguishing between product risks and project risks before examining risk identification, assessment, and control. It then explores how product risks influence the selection and organization of testing activities through risk-based testing and concludes by examining how risk metrics support the evaluation of risk management activities.

## Risk Management in Software Testing

A **risk** is a potential event or circumstance that may have adverse consequences. **Risk management** involves identifying, assessing, and controlling risks that could affect product quality or the achievement of project objectives. Its purpose is to support informed decisions about how risks should be addressed and whether the risks that remain are acceptable. As introduced in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md), information about risks also influences the selection of testing approaches and the activities performed to obtain evidence about software quality.

Risk management consists of two closely related areas, **risk analysis** and **risk control**. Risk analysis involves identifying potential risks and assessing their likelihood and impact to determine their significance, while risk control involves selecting and implementing appropriate actions, monitoring their effectiveness, and evaluating the risks that remain. These activities are interconnected, as the results of risk control may reveal the need for further analysis or additional actions. The following diagram illustrates the relationship between the main risk management activities.

```mermaid
flowchart LR
    subgraph RA["Risk Analysis"]
        A[Risk Identification] --> B[Risk Assessment]
    end

    subgraph RC["Risk Control"]
        C[Select Risk-Control Actions] --> D[Implement Actions]
        D --> E[Monitor and Review Risks]
    end

    B --> C
    E --> F{Further Action Needed?}
    F -->|Yes| B
    F -->|No| G[Record Risk Decision and Continue Monitoring]
    G -->|New Evidence or Changed Conditions| A

    R[Risk Register]
    R -.- A
    R -.- B
    R -.- C
    R -.- E
```

Risk management is a continuous activity rather than a process performed only during initial test planning. Changes in requirements, application functionality, dependencies, project circumstances, and testing results may introduce new risks or affect previously assessed risks, requiring teams to reconsider their assessments and adapt their actions throughout the development lifecycle. A **risk register** supports this ongoing process by providing a shared record of identified risks, their assessments, assigned responsibilities, planned actions, and current status. As this information develops throughout risk analysis and control, it enables teams to review previous decisions, monitor changes in individual risks, and derive quantitative measurements that support the broader evaluation of risk management activities.

Since the actions required to address individual risks depend on what they may affect and the consequences that may arise, it is important to distinguish between **product risks** and **project risks**, which are examined in the following section..

## Product Risks and Project Risks

In software testing, risks can be distinguished according to what they may affect and the consequences that may arise if they occur. **Product risks** arise from the possibility that the software may fail to satisfy specified requirements, expected quality characteristics, or user needs. They may concern functional correctness, reliability, performance efficiency, usability, security, or other aspects of software quality, with potential financial, operational, security, or other consequences for users and the organization.

In contrast, **project risks** arise from circumstances that may affect the team's ability to achieve project objectives or carry out planned activities, including those associated with testing. They may concern resource availability, technical dependencies, schedules, communication, team capabilities, or changes in project scope. Distinguishing between these two types of risk helps teams determine which activities and responsibilities are involved in addressing them, as illustrated in the following table using examples from an online shop.

| Area                  | Product risk                                                                               | Project risk                                                                                                    |
|-----------------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Payment processing    | A customer may be charged twice for the same order.                                        | The external payment test environment may be unavailable when integration testing is scheduled.                 |
| Discount calculations | Incorrect discount calculations may result in customers paying incorrect amounts.          | Late changes to discount eligibility requirements may require additional test preparation and execution effort. |
| Security              | Unauthorized users may gain access to customer order information.                          | The required security testing expertise may not be available before the planned release.                        |
| Performance           | The application may respond too slowly during periods of high customer activity.           | A suitable performance testing environment may not be available.                                                |
| Test automation       | Defects in existing checkout functionality may remain undetected after application changes.| Changes to application interfaces may require more automation maintenance effort than anticipated.              |
| Order processing      | Orders may be stored with incorrect details or statuses.                                   | Delays in delivering the order processing functionality may reduce the time available for planned testing.      |

Although product risks and project risks concern different potential consequences, they are not necessarily independent. A project risk that limits testing activities may reduce the available evidence about a product risk, while addressing a product risk may require additional resources, technical changes, or adjustments to the project schedule. These relationships become particularly important when both types of risk are associated with the same technical dependency, as illustrated in the following example.

!!! example "Product and project risks associated with the same dependency"

    An online shop relies on an external payment service to process customer payments. Although this dependency supports the same application functionality, it introduces different risks depending on the potential unwanted events and their consequences.

    | Risk type    | Unwanted event                                                                          | Potential consequence                                                                                 |
    |--------------|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
    | Product risk | A payment succeeds at the provider, but the online shop does not receive the response.  | The customer may be charged twice or the order may display an incorrect payment status.               |
    | Project risk | The external payment test environment is unavailable during planned integration testing.| The team may be unable to complete the required payment integration tests before the planned release. |

    If the external payment test environment remains unavailable, the team may be unable to obtain sufficient evidence about how the application handles uncertain payment outcomes. Although this limitation does not establish that the payment functionality contains defects, it leaves uncertainty about whether the identified product risk has been adequately addressed. Managing the project risk by restoring access to the required environment would enable the planned integration testing to proceed, while the resulting evidence would support the evaluation of the product risk.

The relationship between these risks demonstrates why their identification and management require consideration of potential unwanted events, contributing circumstances, and consequences rather than simply the application features or dependencies with which they are associated. The following section examines **risk identification** and how teams establish meaningful risk descriptions that support subsequent assessment and control.

## Risk Identification

Having established the distinction between product risks and project risks, the next step is to determine which specific risks may affect the application or the project. **Risk identification** is the activity of discovering and describing potential risks through collaboration between the people responsible for testing, development, product decisions, and other relevant activities. By combining their knowledge of the application, its technical characteristics, intended use, dependencies, and project circumstances, participants can uncover risks that might otherwise remain unnoticed. The information supporting this activity may come from various sources throughout the development lifecycle, as illustrated in the following table using examples from an online shop.

| Source of information                | Contribution to risk identification                                                                      | Online shop example                                                                                                    |
|--------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Requirements and acceptance criteria | Reveal complex, ambiguous, incomplete, or conflicting expectations.                                      | Unclear discount eligibility rules may lead to incorrect discount calculations.                                        |
| Application architecture and design  | Reveal technical dependencies, interactions, and potential points of failure.                            | Communication failures between the shop and an external payment service may result in inconsistent transaction states. |
| Application changes                  | Reveal functionality that may be affected directly or indirectly by modifications.                       | Changes to discount calculations may affect existing checkout totals and payment amounts.                              |
| Previous defects and incidents       | Reveal recurring problems and areas that have previously experienced failures.                           | Previous defects involving duplicate orders may indicate weaknesses in order processing.                               |
| Intended use and user workflows      | Reveal circumstances in which failures may affect users or prevent them from achieving their objectives. | Customers may abandon purchases if the checkout process becomes unresponsive.                                          |
| Project plans and dependencies       | Reveal circumstances that may affect the team's ability to complete planned activities.                  | Delayed access to a payment test environment may prevent planned integration testing.                                  |

To uncover potential risks from these sources, teams may apply different identification techniques according to the available information, application complexity, and expertise of the participants. These techniques can complement one another, particularly when the findings obtained through one technique require further investigation through another. For example, a review of application architecture may reveal technical dependencies that require further discussion with developers or integration specialists. The following table describes commonly used risk identification techniques.

| Risk identification technique | Description                                                                                                                              |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Brainstorming                 | Participants collectively identify potential failures, unwanted events, and their consequences.                                          |
| Stakeholder interviews        | Discussions with relevant stakeholders and specialists help uncover concerns and risks based on their knowledge and experience.          |
| Risk workshops                | Participants systematically examine selected application areas, changes, dependencies, and project circumstances to identify risks.      |
| Checklist-based identification| Established risk checklists and categories help teams consider commonly encountered risks.                                               |
| Work product reviews          | Requirements, designs, architecture descriptions, and project plans are examined to identify potential problems and uncertainties.       |
| Historical analysis           | Previous defects, incidents, testing results, and project experiences are examined to identify recurring or previously encountered risks.|

Regardless of the technique used, identifying a risk requires more than naming an application feature, technical dependency, or general area of concern. The information obtained should be examined to establish the circumstances or contributing factors that may lead to an unwanted event, the event itself, and its potential consequences. Together, these elements provide the basis for formulating a meaningful **risk description** that communicates what could go wrong and why it matters, while any relevant assumptions and uncertainties should be documented to support subsequent investigation and assessment.

Identified risks are recorded in the **Risk Register**, which is progressively developed throughout the risk management process. Before creating a new entry, the team should determine whether the identified risk has already been recorded, represents an additional aspect of an existing risk, or requires a separate entry. Each distinct risk is then assigned a unique identifier, classified according to its type, and associated with the relevant application or project area. When the register is maintained as a workbook, the principal risk records and their supporting information may be organized into separate worksheets connected through these identifiers, allowing consolidated risk descriptions to be maintained without losing the information from which they were derived. The following example demonstrates how these records are established for an online shop.

!!! example "Identifying risks and establishing an initial risk register for an online shop"

    The team reviews the application requirements, architecture, planned changes, and project dependencies to identify potential product and project risks. During the review of the payment integration architecture and discussions with developers, the team identifies a concern associated with communication failures between the online shop and the external payment service. By examining the relevant dependency, contributing circumstance, unwanted event, and potential consequences, the team determines that the concern represents a distinct risk, assigns it the identifier R-01, and records the supporting information in the **Identification Details** worksheet of the risk register, as illustrated in the following extract.

    | Risk identification element | Description                                                                                |
    |-----------------------------|--------------------------------------------------------------------------------------------|
    | Risk ID                     | R-01                                                                                       |
    | Information source          | Application architecture and design                                                        |
    | Identification technique    | Work product review and discussions with developers                                        |
    | Dependency                  | External payment service                                                                   |
    | Contributing circumstance   | Communication between the online shop and the payment service is interrupted.              |
    | Unwanted event              | The payment succeeds at the provider, but the online shop does not receive the response.   |
    | Potential consequence       | Incorrect recovery behavior may result in a duplicate charge or an incorrect order status. |

    Since the potential consequences concern the behavior of the application and its effect on customers, the team classifies R-01 as a product risk associated with payment processing and consolidates the supporting information into a risk description. Applying the same process to other application areas and project circumstances, the team identifies additional risks associated with discount calculations, customer profile preferences, and the availability of the external payment test environment. The resulting records are maintained in the **Risk Identification** worksheet, as illustrated in the following extract.

    | Risk ID | Risk type    | Affected area         | Risk description                                                                                                                   |
    |---------|--------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------|
    | R-01    | Product risk | Payment processing    | A lost payment response may lead to a duplicate charge or an incorrect order status.                                               |
    | R-02    | Product risk | Discount calculations | An accepted discount may be calculated incorrectly at checkout, resulting in an incorrect order total.                             |
    | R-03    | Product risk | Customer profile      | A saved profile display preference may not be retained, resulting in inconsistent application presentation.                        |
    | R-04    | Project risk | Test environment      | The external payment test environment may be unavailable, preventing planned integration testing from being completed on schedule. |

As further information becomes available throughout the development lifecycle, newly identified risks may be added to the register, while existing records may be refined. Although these records establish what could go wrong and the consequences that may arise, determining which risks require greater attention involves evaluating their likelihood and impact. The following section examines **risk assessment** and how its results extend the existing risk register.

## Risk Assessment

**Risk assessment** establishes the relative significance of identified risks by evaluating their likelihood and impact, enabling teams to determine which risks require greater attention. The **likelihood** of a risk represents the possibility that the identified unwanted event will occur. When assessing product risks, the team may consider the complexity of the affected functionality, the extent of application changes, technical dependencies, previous defects, and experience with similar functionality, whereas project risk assessments may consider resource availability, dependency reliability, previous delays, and uncertainties associated with planned activities.

While likelihood concerns the possibility of an unwanted event occurring, **impact** represents the severity of its potential consequences. For product risks, these consequences may include financial losses, security breaches, disruption of user activities, or failure to satisfy specified requirements. For project risks, they may include delayed testing activities, increased effort, reduced testing scope, or failure to achieve planned project objectives.

Teams may evaluate these factors using qualitative or quantitative assessment methods. **Qualitative assessment** expresses likelihood and impact using descriptive categories such as Low, Medium, and High, while **quantitative assessment** uses numerical estimates, such as probabilities of occurrence or estimated financial losses. The selected method should reflect the available information, the nature of the risks, and the level of precision required to support decisions. When using qualitative assessment, the team should establish common criteria for interpreting each category so that different participants assess risks consistently. These criteria may be documented in an **Assessment Criteria** worksheet within the risk register, providing a common reference for initial and subsequent assessments. The following table illustrates possible criteria for assessing the likelihood of an unwanted event.

| Likelihood | Description                                                                                                          |
|------------|----------------------------------------------------------------------------------------------------------------------|
| Low        | The unwanted event is considered unlikely under the anticipated conditions, although its occurrence remains possible.|
| Medium     | The unwanted event could reasonably occur based on the available information and identified uncertainties.           |
| High       | The unwanted event is considered likely to occur under the anticipated conditions.                                   |

When assessing impact, the team considers the severity of the potential consequences without reducing their significance merely because the unwanted event is unlikely to occur. For example, a payment processing failure may be considered unlikely but could still have significant financial consequences. The following table illustrates possible impact criteria.

| Impact | Description                                                                                                                                                           |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Low    | The consequences are limited and have a minor effect on application use or project objectives.                                                                        |
| Medium | The consequences cause noticeable disruption, require corrective effort, or affect the achievement of some objectives.                                                |
| High   | The consequences significantly affect important application functionality, users, financial transactions, security, or the achievement of critical project objectives.|

These criteria may be adapted to the organizational or project context by establishing more specific thresholds based on financial consequences, service interruptions, affected users, or delays to planned releases. Once likelihood and impact have been assessed, they are combined using an agreed method to establish the **risk level**. A commonly used supporting tool is a **risk matrix**, which defines how different combinations of likelihood and impact correspond to risk levels and may be maintained alongside the assessment criteria in the same worksheet, as illustrated below.

| Likelihood / Impact | Low    | Medium | High   |
|---------------------|--------|--------|--------|
| High                | Medium | High   | High   |
| Medium              | Low    | Medium | High   |
| Low                 | Low    | Low    | Medium |

According to this matrix, a risk with Medium likelihood and High impact is assessed as High, whereas a risk with High likelihood and Low impact is assessed as Medium. These results reflect the agreed assessment criteria rather than universal rules for determining risk levels. Alternatively, teams may assign numerical ratings to qualitative likelihood and impact categories and combine them to calculate a **risk score**. For example, values of 1, 2, and 3 may be assigned to Low, Medium, and High ratings, with the risk score calculated using the following formula.

$$
\text{Risk Score} = \text{Likelihood Rating} \times \text{Impact Rating}
$$

The resulting score can be mapped to risk levels using agreed thresholds. However, when numerical ratings represent qualitative categories, the calculated score provides a relative assessment aid rather than a precise quantitative estimate of risk. Organizations and projects may therefore establish different scales, calculation methods, and thresholds according to their objectives and tolerance for risk.

Regardless of the assessment method used, the resulting likelihood and impact ratings, risk levels, supporting justification, and assessment dates should be recorded in the risk register. Since assessments reflect the team's understanding of a risk at a particular point in time, their supporting justification should explain how the available information, assumptions, uncertainties, and potential consequences influenced the assigned ratings. When the register is maintained as a workbook, this information may be organized in a **Risk Assessments** worksheet, with each assessment linked to the corresponding identification record through its risk identifier. This arrangement allows subsequent assessments to be recorded without duplicating risk descriptions or overwriting previous assessment results.

!!! example "Assessing risks identified for an online shop"

    Using the information maintained in the Risk Identification and Identification Details worksheets, the team evaluates the likelihood and impact of the previously identified risks according to the qualitative criteria and risk matrix established in the Assessment Criteria worksheet. For each risk, the team also documents the **assessment basis**, explaining the reasoning behind the assigned ratings. The resulting records are added to the Risk Assessments worksheet, as illustrated in the following extract.

    | Risk ID | Likelihood | Impact | Risk level | Assessment basis                                                                                                                                                                               |
    |---------|------------|--------|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | R-01    | Medium     | High   | High       | Changes to the payment integration introduce uncertainty about recovery behavior. Incorrect handling may have significant financial consequences for customers.                                |
    | R-02    | Medium     | Medium | Medium     | Changes to discount eligibility and calculation rules introduce opportunities for calculation defects. Incorrect discounts may affect order totals and require corrective action.              |
    | R-03    | Low        | Low    | Low        | The profile preference functionality remains unchanged and has previously demonstrated stable behavior. Failure to retain the preference would have a limited effect on application use.       |
    | R-04    | Medium     | High   | High       | Availability of the external payment test environment has not been confirmed. Its unavailability could prevent important integration testing from being completed before the planned release.  |

    The High risk levels assigned to R-01 and R-04 indicate that payment recovery behavior and the availability of the external payment test environment require greater attention. Although these risks have the same assessed risk level, their different characteristics and potential consequences may require different control actions.

As the information supporting an assessment changes, the corresponding risk may need to be reassessed. For example, discovering a defect in payment recovery behavior may affect the assessed likelihood of R-01, while confirmation of payment test environment availability may affect the assessment of R-04. Preserving subsequent assessments alongside previous results enables teams to evaluate changes in risk levels, understand the circumstances that influenced those changes, and derive risk metrics.

Although risk levels establish the relative significance of identified risks, they do not determine whether those risks are acceptable or which actions should be taken. The following section examines **risk control** and how teams use assessment results to select, implement, and review appropriate actions.

## Risk Control

Once the significance of identified risks has been established, the team needs to determine how they should be addressed. **Risk control** involves selecting, implementing, monitoring, and reviewing actions intended to manage risks to an acceptable level. By evaluating the effectiveness of these actions against the available evidence, the team determines whether further measures are necessary or whether the remaining risk can be accepted. The following diagram illustrates the relationship between these activities and the decisions they support.

```mermaid
flowchart LR
    A[Assessed Risk] --> B[Select Risk Response and Control Actions]
    B --> C[Implement Planned Actions]
    C --> D[Review Evidence and Effectiveness]
    D --> E[Reassess Residual Risk]
    E --> F{Is the Remaining Risk Acceptable?}

    F -->|No| B
    F -->|Yes| G[Obtain and Record Authorized Acceptance]
    G --> H[Continue Risk Monitoring]
    H -->|New Evidence or Changed Circumstances| E

    R[Risk Register]
    R -.- B
    R -.- D
    R -.- E
    R -.- G
    R -.- H
```

The selection of appropriate actions depends on the nature of the risk, its assessed significance, potential consequences, applicable obligations, and available resources. These considerations influence the selection of a **risk response**, which establishes the general approach to addressing the risk, and the specific control actions through which that response is implemented. The following table describes common risk responses and illustrates their application within an online shop project.

| Risk response   | Description                                                                                                                  | Online shop example                                                                                                                |
|-----------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Risk avoidance  | Remove the activity or condition that gives rise to the risk.                                                                | Postpone the introduction of a new payment method until the required technical and testing capabilities are available.             |
| Risk mitigation | Take actions intended to reduce the likelihood of occurrence or the potential impact of a risk.                              | Improve payment recovery behavior to prevent duplicate charges when payment responses are lost.                                    |
| Risk transfer   | Transfer or share responsibility for specified consequences of a risk with another party through an appropriate arrangement. | Establish a contractual arrangement with an external payment provider concerning specified financial liabilities.                  |
| Risk acceptance | Make an informed decision to tolerate a risk without requiring further immediate mitigation.                                 | Accept the remaining risk associated with a minor profile display preference issue because its potential consequences are limited. |

These responses are not necessarily mutually exclusive, since a team may implement mitigation measures, establish contingency arrangements, and subsequently accept the risk that remains. Risk transfer may also be combined with technical mitigation because transferring responsibility for specified consequences does not necessarily remove the possibility of product failure or eliminate the organization's responsibility for software quality.

Testing supports the implementation and evaluation of risk responses by identifying defects, providing evidence about potential failures, and evaluating the effectiveness of mitigation measures. However, obtaining evidence about a product risk is different from directly reducing its likelihood or impact. For example, testing may reveal that the application incorrectly handles an uncertain payment outcome, while correcting the underlying defect requires development actions. Subsequent testing can then establish whether the correction works as intended.

Coordinating these activities requires clearly established responsibilities. A **risk owner** is the person assigned responsibility for ensuring that a particular risk is addressed and reviewed through the agreed risk management process. Although the risk owner oversees the risk, individual development, testing, operational, and coordination actions may be assigned to different participants according to their responsibilities and expertise. To support this distinction, the selected responses, risk owners, planned actions, implementation responsibilities, and action statuses should be recorded in the risk register.

When the register is maintained as a workbook, this information may be organized into two related tables within a **Risk Control** worksheet. The first maintains the selected responses and ownership of individual risks, while the second maintains the corresponding control actions. By assigning each action a unique identifier and associating it with the relevant risk through its risk identifier, the team can monitor the implementation and effectiveness of individual actions independently, particularly when several complementary actions are required to address the same risk.

!!! example "Establishing risk control actions for an online shop"

    Using the results maintained in the Risk Assessments worksheet, the team selects appropriate responses and establishes responsibilities for the identified risks. For R-01, the team selects risk mitigation as the principal response and assigns the checkout product owner responsibility for overseeing the risk. The selected responses and assigned risk owners are recorded in the Risk Control worksheet, as illustrated in the following extract.

    | Risk ID | Risk response   | Risk owner                     |
    |---------|-----------------|--------------------------------|
    | R-01    | Risk mitigation | Checkout product owner         |
    | R-02    | Risk mitigation | Checkout product owner         |
    | R-03    | Risk mitigation | Customer profile product owner |
    | R-04    | Risk mitigation | Test manager                   |

    Having established the responses and ownership, the team defines individual control actions and assigns implementation responsibilities. For R-01, these actions involve improving payment recovery behavior, obtaining relevant testing evidence, establishing contingency arrangements for situations in which automated recovery is insufficient, and monitoring the effectiveness of the implemented measures. The resulting action records are maintained in the same Risk Control worksheet, as illustrated in the following extract.

    | Action ID | Risk ID | Control action                                                                                                                           | Responsible participant       | Action status |
    |-----------|---------|------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------|---------------|
    | RCA-01    | R-01    | Review and, where necessary, improve the handling of uncertain payment outcomes and duplicate charge prevention.                         | Development team              | In progress   |
    | RCA-02    | R-01    | Simulate lost payment responses and verify duplicate charge prevention, recovery behavior, and transaction state handling.               | Testing team                  | In progress   |
    | RCA-03    | R-01    | Establish a payment reconciliation or recovery procedure for situations in which the payment outcome cannot be determined automatically. | Checkout product owner        | Planned       |
    | RCA-04    | R-01    | Review payment test results, identified defects, and relevant incidents to determine whether further action is necessary.                | Checkout product owner        | Planned       |
    | RCA-05    | R-02    | Review discount calculation rules and test relevant eligibility conditions and checkout totals.                                          | Development and testing teams | Planned       |
    | RCA-06    | R-03    | Perform selected checks of preference persistence and review whether further action is necessary.                                        | Testing team                  | Planned       |
    | RCA-07    | R-04    | Confirm payment test environment availability, coordinate access, and establish alternative testing arrangements where appropriate.      | Test manager                  | In progress   |

    Although R-01 and R-04 have the same assessed risk level, their control actions differ because R-01 concerns potential product failure, while R-04 concerns the availability of the conditions required to perform planned testing activities.

Once control actions have been established, **risk monitoring** involves reviewing their implementation progress and effectiveness, existing risk assessments, and circumstances that may affect them. These reviews may be performed at agreed intervals or triggered by relevant events, such as the completion of mitigation measures, the discovery of defects, or changes in dependency availability. As implementation progresses, the corresponding action records are updated with their current statuses, implementation results, and supporting evidence, providing a basis for evaluating the risk that remains.

The risk remaining after the actions taken is referred to as **residual risk**. Its significance is established by reconsidering the likelihood and impact in light of the available evidence and remaining uncertainties. Since this activity represents a subsequent assessment of an existing risk, its results are recorded in the Risk Assessments worksheet alongside previous assessments rather than replacing them. The following example demonstrates how implementation results and testing evidence support such a reassessment.

!!! example "Reviewing residual risk after payment testing"

    Following the implementation of changes intended to improve payment recovery behavior, a review of the revised design indicates that the identified cause of duplicate charges has been addressed, and the executed tests for uncertain payment outcomes pass. However, an important failure condition involving the actual external payment service cannot be reproduced in the available test environment. To reflect these findings, the team updates the corresponding action records in the Risk Control worksheet with their implementation results, available evidence, and current statuses, as illustrated in the following extract.

    | Action ID | Action status | Implementation results and available evidence                                                                                                |
    |-----------|---------------|----------------------------------------------------------------------------------------------------------------------------------------------|
    | RCA-01    | Completed     | Payment recovery behavior has been improved, and a review of the revised design indicates that the identified cause has been addressed.      |
    | RCA-02    | In progress   | Executed simulated payment recovery tests passed, but an important failure condition involving the actual external service remains untested. |

    The team considers the combined evidence from the design review and executed tests sufficient to justify reducing the assessed likelihood of R-01 from Medium to Low, while the potential impact remains High. If the evidence were insufficient to justify a lower likelihood rating, the risk could remain at its previously assessed level. Applying the established assessment criteria and risk matrix, the team records the subsequent assessment in the Risk Assessments worksheet, as illustrated in the following extract.

    | Risk ID | Likelihood | Impact | Risk level | Assessment basis                                                                                                                                                                                      |
    |---------|------------|--------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | R-01    | Low        | High   | Medium     | The revised payment recovery design and successful simulated tests support a lower likelihood rating. However, an important failure condition involving the actual external service remains untested. |

    Despite the reduction in the assessed risk level, the remaining uncertainty warrants further investigation. The team therefore keeps R-01 open and plans to obtain additional integration testing evidence before reconsidering whether the residual risk can be accepted.

When reviewing residual risk, the team must determine whether further control actions are necessary or whether the remaining risk can be accepted. **Risk acceptance** involves making an informed decision to tolerate a risk under the applicable circumstances and requires authorization from stakeholders with the appropriate authority. Such decisions should consider the potential consequences, available evidence, remaining uncertainties, applicable obligations, and feasibility of further mitigation. To distinguish authorized acceptance from the completion of individual control actions or a reduction in the assessed risk level, each decision should be recorded together with its supporting justification, responsible decision makers, decision date, and associated conditions or review arrangements. When the risk register is maintained as a workbook, these records may be organized in a **Risk Acceptance** worksheet and linked to the corresponding risk and assessment records.

Beyond supporting decisions about control actions and risk acceptance, the information established through risk assessment and control also guides the selection and organization of testing activities. The following section examines **risk-based testing** and how assessed product risks are translated into testing objectives and appropriate testing activities.

## Risk-Based Testing

Beyond providing evidence to support risk control decisions, testing can be organized according to the product risks identified and assessed during risk analysis. **Risk-based testing** is an analytical test approach in which information about product risks guides the selection, design, prioritization, and execution of testing activities. As introduced in [Test Strategy and Approach on Types of Test Approaches](../test_strategy_and_approach/test_strategy_and_approach.md#types-of-test-approaches), this approach concentrates testing effort according to the significance and nature of potential software failures. It can complement requirements-based testing because specified requirements provide a basis for evaluating expected behavior, while product risks help determine where additional testing attention may be necessary and how testing should be performed. The following table illustrates how product risks influence different aspects of a test approach.

| Aspect of testing           | Influence of product risks                                                                                                            |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------- |
| Testing objectives          | Establish which potential failures and consequences need to be examined.                                                              |
| Test scope                  | Determine which application functionality, quality characteristics, and interactions require testing attention.                       |
| Test depth and coverage     | Determine the extent to which relevant conditions, scenarios, input combinations, and failure situations should be examined.          |
| Test levels                 | Select appropriate levels at which evidence about the identified risks can be obtained.                                               |
| Test types                  | Select functional and non-functional testing activities relevant to the nature of the risks.                                          |
| Test layers                 | Determine whether risks should be examined through the UI, API, database, or a suitable combination of layers.                        |
| Test case design techniques | Select techniques that help identify relevant test conditions and scenarios associated with potential failures.                       |
| Test execution methods      | Determine an appropriate combination of manual and automated testing activities.                                                      |
| Testing resources           | Identify the environments, test data, tools, expertise, and effort needed to examine the identified risks.                            |
| Test prioritization         | Influence the relative importance of tests according to their contribution to addressing product risks.                               |

A higher assessed risk level generally justifies greater testing attention, while the nature of the potential failure determines which testing activities are suitable. For example, a significant security risk may require specialized security testing, whereas a similarly assessed risk involving incorrect financial calculations may require detailed functional testing using decision table testing and boundary value analysis. Concentrating additional effort on higher risks does not mean that functionality associated with lower risks should automatically be excluded from testing, since applicable requirements, mandatory testing obligations, dependencies between application features, and broader regression testing needs may justify testing activities regardless of the assessed risk level. The following diagram illustrates how testing decisions are established from assessed product risks and subsequently reviewed using the resulting evidence.

```mermaid
flowchart LR
    A[Identified and Assessed Product Risks]
    A --> B[Establish Risk-Related Testing Objectives]
    B --> C[Determine Test Scope and Depth]

    C --> D[Select Test Levels, Types and Layers]
    C --> E[Select Test Case Design Techniques]
    C --> F[Determine Execution Methods and Required Resources]

    D --> G[Prepare and Execute Tests]
    E --> G
    F --> G

    G --> H[Evaluate Testing Evidence]
    H --> I[Review Product Risks and Remaining Uncertainty]
    I --> J{Testing Approach Requires Adjustment?}

    J -->|Yes| B
    J -->|No| K[Continue Risk Monitoring]
    K -->|New Evidence or Changed Conditions| I
```

The testing decisions established through this process should be reflected in the relevant testing work products. While the Risk Register maintains information about identified risks, their assessments, and associated control actions, the general approach to examining product risks is established in the **Test Strategy** and developed into project specific testing objectives, scope, priorities, and activities in the **Test Plan**. References to the corresponding risk identifiers allow these work products to remain connected without duplicating risk descriptions and assessment records. The following example demonstrates how the information established during risk assessment and control is used to develop a risk-based test approach for an online shop.

!!! example "Defining a risk-based test approach for an online shop"

    Using the initial product risk assessments maintained in the Risk Assessments worksheet and the corresponding actions recorded in the Risk Control worksheet, the team determines how each product risk should influence testing. The resulting testing decisions are documented in the Test Strategy, as illustrated in the following extract.

    | Risk ID | Selected testing approach                                                                                                                   |
    |---------|---------------------------------------------------------------------------------------------------------------------------------------------|
    | R-01    | Examine uncertain payment outcomes, duplicate charge prevention, payment recovery behavior, and transaction state handling.                 |
    | R-02    | Examine discount eligibility conditions, calculation rules, relevant boundary values, and the transfer of calculated amounts into checkout. |
    | R-03    | Perform selected functional checks to verify that the preference is saved and displayed correctly.                                          |

    Given the initial High assessment of R-01, the team develops the selected testing approach into a more detailed set of testing objectives and complementary activities. These decisions address the testing needs associated with control action RCA-02 and identify additional testing activities necessary to examine payment recovery behavior and its potential consequences. The following Test Plan extract illustrates how the selected objectives are associated with appropriate test levels, types, layers, design techniques, and execution methods.

    | Testing objective                                                                                               | Test level                    | Test type          | Test layer     | Test case design technique | Execution method         |
    |-----------------------------------------------------------------------------------------------------------------|-------------------------------|--------------------|----------------|----------------------------|--------------------------|
    | Verify payment recovery decision rules.                                                                         | Component testing             | Functional testing | Not applicable | Decision table testing     | Automated                |
    | Verify interactions between internal payment and order processing components.                                   | Component integration testing | Functional testing | Not applicable | State transition testing   | Automated                |
    | Verify handling of successful, declined, and uncertain payment outcomes involving the external payment service. | System integration testing    | Functional testing | API            | Equivalence partitioning   | Automated where feasible |
    | Verify permitted changes between payment and order statuses.                                                    | System testing                | Functional testing | API            | State transition testing   | Automated                |
    | Verify that payment and order information remains consistent after an uncertain payment outcome.                | System testing                | Functional testing | Database       | Checklist-based testing    | Manual or automated      |
    | Verify that customers receive appropriate information when the payment outcome is uncertain.                    | System testing                | Functional testing | UI             | Use case testing           | Manual or automated      |
    | Investigate unexpected behavior involving repeated payment attempts and interrupted checkout workflows.         | System testing                | Functional testing | UI             | Exploratory testing        | Manual                   |

    The selected activities are intended to provide complementary evidence about R-01 without requiring every payment condition to be examined at every test level or through every application layer. Their implementation requires suitable test data, test environments, and mechanisms for reproducing relevant payment responses and communication failures, making the availability of the external payment test environment associated with project risk R-04 an important consideration. Where supported, simulated payment service responses may help examine conditions that are difficult to reproduce through the actual external service, although they do not necessarily provide equivalent evidence about external service interactions. By distinguishing between objectives that can be addressed using simulated responses and those requiring actual integration testing, the team can establish feasible testing arrangements and accurately communicate any remaining coverage limitations.

As the established testing objectives are developed into test conditions, test scenarios, and test cases, **traceability** should be maintained between these work products and the corresponding product risks. These relationships provide a basis for evaluating whether the selected testing activities adequately address identified risks, with greater emphasis placed on the relevance of the tests, the coverage achieved, and the quality of the resulting evidence than on the number of tests designed or executed. A smaller set of tests that examines relevant contributing circumstances and potential failure conditions may therefore provide more useful information about a product risk than a larger set that does not adequately address those conditions. We will discuss how these relationships are established and evaluated in [Test Monitoring, Control, and Completion on Traceability in Software Testing](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#traceability-in-software-testing) and [Test Monitoring, Control, and Completion on Test Coverage](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage). Maintaining these relationships also helps teams identify coverage gaps and adjust testing activities when risk assessments or available evidence change. For example, unexpected payment recovery behavior may justify extending integration test coverage to examine additional failure conditions associated with R-01.

As risk information and associated testing evidence accumulate, they also provide a basis for evaluating the overall risk management situation through quantitative measurements that help teams identify concentrations of significant risks, monitor the implementation of control actions, and evaluate changes in risk assessments. The following section examines **risk metrics** and how they support the evaluation of risk management activities.

## Risk Metrics

Throughout the risk management process, information about identified risks, their assessments, control actions, and associated testing activities accumulates within the risk register and related testing work products. **Risk metrics** are quantitative measurements derived from this information to evaluate the overall risk management situation, monitor the progress of risk control activities, and identify changes that may require further attention. While individual risk assessments establish the significance of particular risks, risk metrics provide a broader perspective on their distribution, current status, and the implementation and effectiveness of control actions. The selection of appropriate metrics depends on the objectives of risk management, the information available, and the decisions that the measurements are intended to support. The following table describes commonly used risk metrics and the information from which they may be derived.

| Risk metric                        | Description                                                                                                          | Source of information                    |
|------------------------------------|----------------------------------------------------------------------------------------------------------------------|------------------------------------------|
| Identified risk count              | Number of distinct risks identified within the defined scope.                                                        | Risk Identification                      |
| Risk type distribution             | Distribution of identified risks according to their classification as product or project risks.                      | Risk Identification                      |
| Risk level distribution            | Distribution of assessed risks according to their risk levels.                                                       | Risk Assessments                         |
| Outstanding risk count             | Number of risks that remain open and require further attention or review.                                            | Risk Identification and Risk Control     |
| Outstanding high risk count        | Number of open risks currently assessed as High.                                                                     | Risk Assessments and Risk Control        |
| Risk status distribution           | Distribution of risks according to their current management status.                                                  | Risk Identification and Risk Control     |
| Risk materialization rate          | Percentage of risks within a defined population that materialized during a specified period.                         | Risk monitoring records                  |
| Risk control action completion rate| Percentage of planned risk control actions that have been completed.                                                 | Risk Control                             |
| Control action status distribution | Distribution of individual control actions according to their implementation status.                                 | Risk Control                             |
| Accepted risk count                | Number of risks for which an applicable authorized acceptance decision exists.                                       | Risk Acceptance                          |
| Residual risk level distribution   | Distribution of residual risk levels among risks reassessed following control actions.                               | Risk Assessments                         |
| Risk level change distribution     | Distribution of reassessed risks according to whether their risk levels increased, decreased, or remained unchanged. | Risk Assessments                         |
| Product risk test coverage         | Extent to which identified product risks are addressed by relevant testing activities.                               | Risk Register and testing work products  |

Some risk metrics are expressed as absolute counts, while others are expressed as percentages or distributions. The population used in each calculation should correspond to the information being evaluated. For example, risk type distribution may include all identified risks, whereas risk level distribution should distinguish between assessed and unassessed risks. When evaluating current risk levels, the latest applicable assessment of each risk should be used rather than counting historical assessments as separate risks. The proportion of risks associated with a particular risk type, risk level, or other defined category can be calculated using the following formula.

$$
\text{Risk Category Percentage} =
\frac{\text{Number of Risks in the Category}}
{\text{Total Number of Risks in the Defined Population}}
\times 100
$$

Unlike metrics describing the distribution of risks, measurements associated with the implementation of risk control actions use individual action records as their basis. The **risk control action completion rate** indicates the proportion of planned actions that have been completed and can be calculated using the following formula.

$$
\text{Risk Control Action Completion Rate} =
\frac{\text{Number of Completed Control Actions}}
{\text{Total Number of Planned Control Actions}}
\times 100
$$

Although this measurement provides information about implementation progress, the completion of a control action does not necessarily indicate that the corresponding risk has been reduced to an acceptable level. Evaluating its effectiveness requires consideration of implementation results, supporting evidence, subsequent risk assessments, and remaining uncertainties.

Another aspect of risk monitoring involves examining whether identified unwanted events have occurred. The **risk materialization rate** indicates the proportion of risks within a defined population that materialized during a specified observation period and requires records of actual risk occurrences. It can be calculated using the following formula.

$$
\text{Risk Materialization Rate} =
\frac{\text{Number of Risks That Materialized}}
{\text{Total Number of Risks in the Defined Population}}
\times 100
$$

A low materialization rate does not necessarily indicate that risks have been eliminated or adequately controlled, since the circumstances under which the unwanted events could occur may not yet have arisen.

In risk-based testing, **product risk test coverage** provides information about the extent to which identified product risks are addressed by relevant testing activities. Depending on the measurement objective, coverage may be evaluated using established testing objectives, designed tests, executed tests, or other agreed coverage criteria. While measurements based on designed tests indicate whether testing activities have been established for the identified risks, measurements based on executed tests provide information about whether those activities have been performed. Neither measurement alone establishes that the risks have been adequately mitigated. We will discuss the calculation and interpretation of coverage measurements in [Test Monitoring, Control, and Completion on Test Coverage](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md#test-coverage).

To support consistent interpretation, each risk metric should have a defined calculation method, measurement scope, applicable reporting period, and source of information. When the risk register is maintained as a workbook, these definitions and the resulting measurements may be organized in a **Risk Metrics** worksheet that derives its values from existing risk identification, assessment, control, and acceptance records, together with information maintained in related testing work products where necessary. Percentage measurements for which the denominator is zero should be reported as not applicable rather than zero, while measurements that cannot be calculated because the required information is unavailable should be identified accordingly. The following example demonstrates how the information accumulated throughout risk management can be used to establish and interpret risk metrics for an online shop.

!!! example "Deriving risk metrics for an online shop"

    Using the records established in the Risk Identification and Risk Assessments worksheets, the team evaluates the distribution of identified risks according to their types and initial risk levels. The following extract from the Risk Metrics worksheet presents the distribution of the four previously identified risks according to their classification.

    | Risk category          | Number of risks | Percentage |
    |------------------------|-----------------|------------|
    | Product risks          | 3               | 75%        |
    | Project risks          | 1               | 25%        |
    | Total identified risks | 4               | 100%       |

    Although most identified risks concern potential application failures, their relative significance cannot be determined from their numbers alone. The team therefore examines the initial assessment records to establish how the identified risks are distributed according to their assessed risk levels.

    | Initial risk level   | Number of risks | Percentage |
    |----------------------|-----------------|------------|
    | High                 | 2               | 50%        |
    | Medium               | 1               | 25%        |
    | Low                  | 1               | 25%        |
    | Total assessed risks | 4               | 100%       |

    Half of the initially assessed risks were classified as High, indicating that significant attention was required for payment recovery behavior and the availability of the external payment test environment. To determine how the actions established to address the identified risks have progressed, the team examines the individual action records maintained in the Risk Control worksheet, including the updates recorded during the review of payment recovery activities.

    | Control action status | Number of actions | Percentage |
    |-----------------------|-------------------|------------|
    | Planned               | 4                 | 57.1%      |
    | In progress           | 2                 | 28.6%      |
    | Completed             | 1                 | 14.3%      |
    | Total control actions | 7                 | 100%       |

    Based on the distribution of control action statuses, the team calculates the proportion of completed actions using the risk control action completion rate.

    $$
    \text{Risk Control Action Completion Rate} =
    \frac{1}{7} \times 100 \approx 14.3\%
    $$

    To examine whether the implemented actions have influenced the assessed significance of the corresponding risks, the team compares the initial and subsequent assessments maintained in the Risk Assessments worksheet. At this stage, only R-01 has a recorded residual assessment, resulting in the following comparison.

    | Risk ID | Initial risk level | Residual risk level | Risk level change |
    |---------|--------------------|---------------------|-------------------|
    | R-01    | High               | Medium              | Decreased         |

    The decrease in the assessed risk level of R-01 reflects the evidence obtained from the revised payment recovery design and successful simulated tests, although uncertainty associated with actual external payment service interactions remains. Since the available residual assessment represents only one of the four identified risks, the team also establishes the proportion of risks for which residual assessments have been recorded.

    | Residual assessment status       | Number of risks | Percentage |
    |----------------------------------|-----------------|------------|
    | Residual assessment recorded     | 1               | 25%        |
    | Residual assessment not recorded | 3               | 75%        |
    | Total identified risks           | 4               | 100%       |

    With residual assessments recorded for only 25% of the identified risks, the available information is insufficient to evaluate the effectiveness of control actions across the entire risk population. Other measurements, such as the risk materialization rate, outstanding risk count, accepted risk count, and product risk test coverage, also require additional information about risk occurrences, current risk statuses, authorized acceptance decisions, and associated testing activities. These measurements remain unavailable until the required information has been established.

As demonstrated by the example, risk metrics should be interpreted in relation to one another and the circumstances under which their underlying information was established. A decrease in assessed risk levels may reflect new evidence, changes in application behavior, or revisions to the assumptions supporting previous assessments, while a reduction in the number of outstanding risks may result from authorized acceptance decisions or changes in project circumstances rather than improvements in application quality. To support meaningful interpretation and communication throughout testing activities, quantitative measurements should therefore be presented alongside qualitative information about remaining uncertainties, implementation limitations, and the reasons for changes in risk assessments. During test monitoring and control, this information may be included in the **Test Progress Report** to communicate newly identified risks, changes in risk levels, outstanding significant risks, control action progress, and limitations affecting risk-based testing. At test completion, relevant measurements may be consolidated in the **Test Completion Report** together with information about residual risks, unresolved control actions, achieved test coverage, and applicable risk acceptance decisions. We will discuss how this information supports monitoring, control, and completion activities in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

The following chapter, [Test Planning](../test_planning/test_planning.md), examines how teams use the decisions established through [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md) and risk management to determine testing scope, responsibilities, resource requirements, priorities, schedules, and completion criteria.
