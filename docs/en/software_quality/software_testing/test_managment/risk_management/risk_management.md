# Risk Management

## Table of Contents: Risk Management

- [Risk Management in Software Testing](#risk-management-in-software-testing)
- [Product Risks and Project Risks](#product-risks-and-project-risks)
- [Risk Identification](#risk-identification)
- [Risk Assessment](#risk-assessment)
- [Risk Control](#risk-control)
- [Risk-Based Testing](#risk-based-testing)

Testing resources are limited, and not every aspect of an application requires the same level of testing attention. Some failures may have more significant consequences than others, while certain circumstances may affect the team's ability to achieve its testing objectives. Understanding these uncertainties helps teams make informed decisions about where testing effort should be concentrated and how potential problems should be addressed. **Risk management** provides a structured foundation for making these decisions throughout the development lifecycle. To understand how risk information influences testing activities, we begin by examining the purpose of risk management and its role in software testing.

## Risk Management in Software Testing

A **risk** is a potential event or circumstance that may have adverse consequences. **Risk management** involves identifying, assessing, and controlling risks that could affect product quality or the achievement of project objectives. Its purpose is to support informed decisions about how risks should be addressed and whether the risks that remain are acceptable. As introduced in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md), information about risks also influences the selection of testing approaches and the activities performed to obtain evidence about software quality.

Risk management consists of two closely related areas, **risk analysis** and **risk control**. Risk analysis involves identifying potential risks and assessing their likelihood and impact to determine their significance, while risk control involves selecting and implementing appropriate actions, monitoring their effectiveness, and reviewing the risks that remain after these actions have been taken. These activities are interconnected, as the results of risk control may reveal the need for further analysis or additional actions. The following diagram illustrates the relationship between the main risk management activities.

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

Risk management is a continuous activity rather than a process performed only during initial test planning. Changes in requirements, application functionality, dependencies, project circumstances, and testing results may introduce new risks or affect previously assessed risks, requiring teams to review and adapt their actions throughout the development lifecycle. A **risk register** supports this ongoing process by providing a shared record of identified risks, their assessments, assigned responsibilities, planned actions, and current status. Its contents are progressively developed throughout risk analysis and control, allowing teams to maintain current risk information and review the reasoning behind previous decisions. Since the actions required to address individual risks depend on what they may affect and the consequences that may arise, it is important to distinguish between **product risks** and **project risks**, which are examined in the following section.

## Product Risks and Project Risks

In software testing, risks can be distinguished according to what they may affect and the consequences that may arise if they occur. **Product risks** arise from the possibility that the software may fail to satisfy specified requirements, expected quality characteristics, or user needs. They may concern functional correctness, reliability, performance efficiency, usability, security, or other aspects of software quality, with potential financial, operational, security, or other consequences for users and the organization. In contrast, **project risks** arise from circumstances that may affect the team's ability to achieve project objectives or carry out planned activities, including those associated with testing. They may concern resource availability, technical dependencies, schedules, communication, team capabilities, or changes in project scope. Understanding this distinction helps teams determine which activities and responsibilities are involved in addressing each type of risk. The following table illustrates how product risks and project risks may relate to different areas of an online shop.

| Area                  | Product risk                                                                               | Project risk                                                                                                    |
|-----------------------|--------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Payment processing    | A customer may be charged twice for the same order.                                        | The external payment test environment may be unavailable when integration testing is scheduled.                 |
| Discount calculations | Incorrect discount calculations may result in customers paying incorrect amounts.          | Late changes to discount eligibility requirements may require additional test preparation and execution effort. |
| Security              | Unauthorized users may gain access to customer order information.                          | The required security testing expertise may not be available before the planned release.                        |
| Performance           | The application may respond too slowly during periods of high customer activity.           | A suitable performance testing environment may not be available.                                                |
| Test automation       | Defects in existing checkout functionality may remain undetected after application changes.| Changes to application interfaces may require more automation maintenance effort than anticipated.              |
| Order processing      | Orders may be stored with incorrect details or statuses.                                   | Delays in delivering the order processing functionality may reduce the time available for planned testing.      |

Although product risks and project risks concern different potential consequences, they are not necessarily independent. A project risk that limits testing activities may reduce the available evidence about a product risk, while addressing a product risk may require additional resources, technical changes, or adjustments to the project schedule. These relationships become particularly important when both types of risk arise from the same technical dependency.

!!! example "Product and project risks associated with the same dependency"

    An online shop relies on an external payment service to process customer payments. This dependency introduces different potential risks depending on the circumstances and consequences being considered.

    | Risk type    | Unwanted event                                                                          | Potential consequence                                                                                 |
    |--------------|-----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
    | Product risk | A payment succeeds at the provider, but the online shop does not receive the response.  | The customer may be charged twice or the order may display an incorrect payment status.               |
    | Project risk | The external payment test environment is unavailable during planned integration testing.| The team may be unable to complete the required payment integration tests before the planned release. |

    If the payment test environment remains unavailable, the team may be unable to obtain sufficient evidence about the identified product risk. This does not establish that the payment functionality contains defects, but it increases uncertainty about whether the application handles the relevant payment conditions correctly.

The distinction between product risks and project risks is therefore based on their potential consequences rather than simply the application feature, dependency, or activity with which they are associated. Regardless of the risk type, appropriate assessment and control depend on a clear understanding of what could go wrong and how it may affect the application or the project. The following section examines **risk identification** and how teams establish meaningful risk descriptions that support subsequent assessment and control.

## Risk Identification

Having established the distinction between product risks and project risks, the next step is to determine which specific risks may affect the application or the project. **Risk identification** is the activity of discovering and describing these risks by establishing what could go wrong, under which circumstances it could occur, and what consequences may arise. This activity involves collaboration between the people responsible for testing, development, product decisions, and other relevant activities, who contribute different knowledge about the application, its technical characteristics, intended use, dependencies, and project circumstances. Combining these perspectives helps teams identify risks that might otherwise remain unnoticed. The information used during risk identification may come from various sources throughout the development lifecycle, as illustrated in the following table using examples from an online shop.

| Source of information                | Contribution to risk identification                                                                      | Online shop example                                                                                                    |
|--------------------------------------|----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| Requirements and acceptance criteria | Reveal complex, ambiguous, incomplete, or conflicting expectations.                                      | Unclear discount eligibility rules may lead to incorrect discount calculations.                                        |
| Application architecture and design  | Reveal technical dependencies, interactions, and potential points of failure.                            | Communication failures between the shop and an external payment service may result in inconsistent transaction states. |
| Application changes                  | Reveal functionality that may be affected directly or indirectly by modifications.                       | Changes to discount calculations may affect existing checkout totals and payment amounts.                              |
| Previous defects and incidents       | Reveal recurring problems and areas that have previously experienced failures.                           | Previous defects involving duplicate orders may indicate weaknesses in order processing.                               |
| Intended use and user workflows      | Reveal circumstances in which failures may affect users or prevent them from achieving their objectives. | Customers may abandon purchases if the checkout process becomes unresponsive.                                          |
| Project plans and dependencies       | Reveal circumstances that may affect the team's ability to complete planned activities.                  | Delayed access to a payment test environment may prevent planned integration testing.                                  |

To examine these sources of information and uncover potential risks, teams may use different techniques to examine these sources depending on the available information, application complexity, and people involved. The techniques can be combined where additional investigation is necessary. For example, a review of application architecture may reveal technical dependencies that require further discussion with developers or integration specialists. The following table describes commonly used risk identification techniques.

| Risk identification technique | Description                                                                                                                              |
|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Brainstorming                 | Participants collectively identify potential failures, unwanted events, and their consequences.                                          |
| Stakeholder interviews        | Discussions with relevant stakeholders and specialists help uncover concerns and risks based on their knowledge and experience.          |
| Risk workshops                | Participants systematically examine selected application areas, changes, dependencies, and project circumstances to identify risks.      |
| Checklist-based identification| Established risk checklists and categories help teams consider commonly encountered risks.                                               |
| Work product reviews          | Requirements, designs, architecture descriptions, and project plans are examined to identify potential problems and uncertainties.       |
| Historical analysis           | Previous defects, incidents, testing results, and project experiences are examined to identify recurring or previously encountered risks.|

Regardless of the technique used, identifying a risk requires more than naming an application feature, technical dependency, or general area of concern. A meaningful risk description should identify a potential unwanted event and its possible consequences, together with the circumstances or contributing factors that may lead to the event where these are known. The following example demonstrates how these elements can be combined into a risk description.

!!! example "Identifying a payment processing risk"

    Continuing with the external payment service example, the team examines the interaction between the online shop and the payment service to identify the circumstances, unwanted event, and potential consequences associated with a communication failure.

    | Risk identification element | Description                                                                                  |
    |-----------------------------|----------------------------------------------------------------------------------------------|
    | Application area            | Payment processing                                                                           |
    | Dependency                  | External payment service                                                                     |
    | Contributing circumstance   | Communication between the online shop and the payment service is interrupted.                |
    | Unwanted event              | The payment succeeds at the provider, but the online shop does not receive the response.     |
    | Potential consequence       | Incorrect recovery behavior may result in a duplicate charge or an incorrect order status.   |

    Based on this information, the team establishes the following risk description: *A successful payment response may be lost during communication with the external payment service, potentially resulting in a duplicate charge or an incorrect order status if the uncertain payment outcome is handled incorrectly.* This description establishes what could go wrong and the consequences that may arise without assuming that the failure has already occurred or determining its likelihood and impact at this stage.

Once risks have been identified and described, the resulting information should be recorded in the **risk register** to provide a consistent reference for subsequent assessment and control. During risk identification, the register may initially contain a unique risk identifier, risk type, affected area, risk description, and available supporting information. Assigning unique identifiers allows individual risks to be referenced consistently as further information is added throughout the risk management process. The following table illustrates an initial risk register containing product and project risks identified for an online shop.

| Risk ID | Risk type    | Affected area         | Risk description                                                                                                                         |
|---------|--------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| R-01    | Product risk | Payment processing    | A lost payment response may lead to a duplicate charge or an incorrect order status.                                                     |
| R-02    | Product risk | Discount calculations | An accepted discount may be calculated incorrectly at checkout, resulting in an incorrect order total.                                   |
| R-03    | Product risk | Customer profile      | A saved profile display preference may not be retained, resulting in inconsistent application presentation.                              |
| R-04    | Project risk | Test environment      | The external payment test environment may be unavailable, preventing planned integration testing from being completed on schedule.       |

As illustrated in the preceding table, the initial risk register establishes which risks have been identified and described, but their relative significance has not yet been determined. As further information becomes available, newly identified risks may be added to the register, while existing risk descriptions may be refined to reflect a better understanding of the circumstances and potential consequences. To determine which risks require greater attention, the team needs to evaluate their likelihood and impact. The following section examines **risk assessment** and how these factors are used to establish the significance of identified risks.

## Risk Assessment

Once risks have been identified and described, the team needs to establish their relative significance to determine which risks require greater attention. **Risk assessment** involves evaluating this significance by considering two main factors: likelihood and impact. The **likelihood** of a risk represents the possibility that the identified unwanted event will occur. When assessing product risks, the team may consider the complexity of the affected functionality, the extent of application changes, technical dependencies, previous defects, and experience with similar functionality. For project risks, relevant considerations may include resource availability, dependency reliability, previous delays, and uncertainties associated with planned activities. While likelihood concerns the possibility of an unwanted event occurring, **impact** represents the severity of its potential consequences. For product risks, these consequences may include financial losses, security breaches, disruption of user activities, or failure to satisfy specified requirements. For project risks, they may include delayed testing activities, increased effort, reduced testing scope, or failure to achieve planned project objectives.

To evaluate these factors consistently, teams may use qualitative or quantitative assessment methods. Qualitative assessment expresses likelihood and impact using descriptive categories such as Low, Medium, and High, while quantitative assessment uses numerical estimates, such as probabilities or estimated financial losses. The selected method should reflect the available information, the nature of the risks, and the level of precision required to support decisions. When using qualitative assessment, the team should establish common criteria for interpreting each category so that different participants assess risks consistently. The following table illustrates possible criteria for assessing the likelihood of an unwanted event.

| Likelihood | Description                                                                                                          |
|------------|----------------------------------------------------------------------------------------------------------------------|
| Low        | The unwanted event is considered unlikely under the anticipated conditions, although its occurrence remains possible.|
| Medium     | The unwanted event could reasonably occur based on the available information and identified uncertainties.           |
| High       | The unwanted event is considered likely to occur under the anticipated conditions.                                   |

Impact is assessed by considering the potential consequences independently of how likely the unwanted event is to occur. For example, a payment processing failure may be considered unlikely but could still have significant financial consequences if it occurs. Similarly, a relatively likely failure involving a minor display preference may have limited consequences for users. The following table illustrates possible impact criteria.

| Impact | Description                                                                                                                                                           |
|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Low    | The consequences are limited and have a minor effect on application use or project objectives.                                                                        |
| Medium | The consequences cause noticeable disruption, require corrective effort, or affect the achievement of some objectives.                                                |
| High   | The consequences significantly affect important application functionality, users, financial transactions, security, or the achievement of critical project objectives.|

These criteria may need to be adapted to the context in which risk assessment is performed. For example, an organization may establish more specific impact criteria based on financial consequences, service interruptions, affected users, or delays to planned releases. The assessed likelihood and impact are then combined using an agreed method to establish the **risk level**. A commonly used supporting tool is a **risk matrix**, which defines how different combinations of likelihood and impact correspond to risk levels. The following matrix illustrates one possible qualitative assessment method.

| Likelihood / Impact | Low    | Medium | High   |
|---------------------|--------|--------|--------|
| High                | Medium | High   | High   |
| Medium              | Low    | Medium | High   |
| Low                 | Low    | Low    | Medium |

According to this matrix, a risk with Medium likelihood and High impact is assessed as High, while a risk with High likelihood and Low impact is assessed as Medium. These results reflect the agreed assessment criteria rather than universal rules for determining risk levels. Alternatively, some assessment methods assign numerical values to likelihood and impact and combine them to calculate a risk score. For example, a team may assign values of 1, 2, and 3 to Low, Medium, and High ratings and calculate the score by multiplying the assigned values.

$$
\text{Risk Score} = \text{Likelihood Rating} \times \text{Impact Rating}
$$

The resulting score can be mapped to risk levels using agreed thresholds. However, when numerical values represent qualitative categories, the calculated score remains a relative assessment aid rather than a precise measurement of risk. Organizations and projects may therefore establish different scales, calculation methods, and thresholds according to their objectives and tolerance for risk. The following example applies the previously established qualitative assessment criteria and risk matrix to the risks identified for an online shop.

!!! example "Assessing risks identified for an online shop"

    Returning to the risks recorded during risk identification, the team evaluates the likelihood and impact of each risk using the previously established qualitative assessment criteria and risk matrix. The resulting assessments are added to the risk register to establish the relative significance of the identified risks.

    | Risk ID | Risk type    | Risk description                                                                                                                    | Likelihood | Impact | Risk level |
    |---------|--------------|-------------------------------------------------------------------------------------------------------------------------------------|------------|--------|------------|
    | R-01    | Product risk | A lost payment response may lead to a duplicate charge or an incorrect order status.                                                | Medium     | High   | High       |
    | R-02    | Product risk | An accepted discount may be calculated incorrectly at checkout, resulting in an incorrect order total.                              | Medium     | Medium | Medium     |
    | R-03    | Product risk | A saved profile display preference may not be retained, resulting in inconsistent application presentation.                         | Low        | Low    | Low        |
    | R-04    | Project risk | The external payment test environment may be unavailable, preventing planned integration testing from being completed on schedule.  | Medium     | High   | High       |

    Although the assigned ratings and resulting risk levels provide a concise representation of the assessment results, they do not explain why particular likelihood and impact ratings were selected. To make these decisions understandable and support subsequent reviews, the team also records the information, circumstances, and potential consequences that influenced each assessment.

    | Risk ID | Assessment basis                                                                                                                                                                             |
    |---------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
    | R-01    | Changes to the payment integration introduce uncertainty about recovery behavior. Incorrect handling may have significant financial consequences for customers.                              |
    | R-02    | Changes to discount eligibility and calculation rules introduce opportunities for calculation defects. Incorrect discounts may affect order totals and require corrective action.            |
    | R-03    | The profile preference functionality remains unchanged and has previously demonstrated stable behavior. Failure to retain the preference would have a limited effect on application use.     |
    | R-04    | Availability of the external payment test environment has not been confirmed. Its unavailability could prevent important integration testing from being completed before the planned release.|

    Under the team's agreed assessment criteria, R-01 and R-04 receive High risk levels because their Medium likelihood ratings are combined with High impact ratings. In comparison, R-02 receives a Medium risk level, while R-03 receives a Low risk level. The assessment results indicate that payment processing and the availability of the external payment test environment require greater attention than the other identified areas.

As illustrated in the preceding example, the assigned risk levels reflect the team's understanding of the identified risks at the time of assessment. Where information is incomplete, relevant assumptions and uncertainties should be recorded rather than presenting the assessment as an established fact. Participants may also have different perspectives on likelihood and impact, making collaboration and agreement on assessment criteria important for maintaining consistency. Recording the assessment basis in the risk register allows individual ratings to be reconsidered when the information supporting them changes. For example, discovering a defect in payment recovery behavior may affect the assessed likelihood of R-01, while confirmation of payment test environment availability may affect the assessment of R-04.

Although the resulting risk levels establish the relative significance of identified risks, they do not determine whether those risks are acceptable or which actions should be taken. Translating assessment results into appropriate actions requires consideration of the nature of each risk and the circumstances in which it must be addressed. The following section examines **risk control** and how teams use assessment results to select, implement, and review appropriate actions.

## Risk Control

Once the significance of identified risks has been established, the team needs to determine how these risks should be addressed. **Risk control** involves selecting, implementing, monitoring, and reviewing actions intended to manage risks to an acceptable level. This requires not only establishing appropriate actions but also evaluating their effectiveness and determining whether further measures are necessary. The following diagram illustrates how assessed risks are addressed through risk-control actions, how the risks that remain are evaluated, and how the resulting evidence supports subsequent decisions.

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

The actions selected to address a risk depend on its nature, assessed significance, potential consequences, applicable obligations, and the resources available. Different risks may therefore require different responses even when they have the same assessed risk level. The following table describes common risk responses and illustrates how they may be applied within an online shop project.

| Risk response   | Description                                                                                                                  | Online shop example                                                                                                                |
|-----------------|------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| Risk avoidance  | Remove the activity or condition that gives rise to the risk.                                                                | Postpone the introduction of a new payment method until the required technical and testing capabilities are available.             |
| Risk mitigation | Take actions intended to reduce the likelihood of occurrence or the potential impact of a risk.                              | Improve payment recovery behavior to prevent duplicate charges when payment responses are lost.                                    |
| Risk transfer   | Transfer or share responsibility for specified consequences of a risk with another party through an appropriate arrangement. | Establish a contractual arrangement with an external payment provider concerning specified financial liabilities.                  |
| Risk acceptance | Make an informed decision to tolerate a risk without requiring further immediate mitigation.                                 | Accept the remaining risk associated with a minor profile display preference issue because its potential consequences are limited. |

These responses are not necessarily mutually exclusive. A team may implement mitigation measures, establish contingency arrangements, and subsequently accept the risk that remains. Risk transfer may also be combined with technical mitigation because transferring responsibility for specified consequences does not necessarily remove the possibility of product failure or eliminate the organization's responsibility for software quality.

Testing contributes to risk control by providing evidence about potential failures, identifying defects, and evaluating the effectiveness of implemented mitigation measures. However, obtaining evidence about a product risk is different from directly reducing its likelihood or impact. For example, testing may reveal that the application incorrectly handles an uncertain payment outcome, but correcting the underlying defect requires development actions. Subsequent testing can then evaluate whether the correction works as intended. The following example illustrates how testing and other risk-control activities complement one another.

!!! example "Selecting risk-control actions for payment processing"

    Returning to R-01 from the risk register, the team has identified a High product risk associated with lost payment responses that may result in duplicate charges or incorrect order statuses. To address this risk, the team establishes several complementary actions that aim to improve application behavior, obtain relevant testing evidence, and manage potential consequences.

    | Action                 | Application to R-01                                                                                                                       |
    |------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
    | Development mitigation | Review and, where necessary, improve how the online shop handles uncertain payment outcomes and prevents duplicate charges.               |
    | Testing action         | Simulate lost payment responses and verify duplicate-charge prevention, recovery behavior, and transaction-state handling.                |
    | Contingency            | Establish a payment reconciliation or recovery procedure for situations in which the payment outcome cannot be determined automatically.  |
    | Monitoring             | Review payment test results, identified defects, and relevant incidents to determine whether further action is necessary.                 |

    These actions address different aspects of the same risk. Development mitigation aims to reduce the possibility or consequences of incorrect payment recovery, while testing provides evidence about the behavior of the application. Contingency arrangement is particularly important because some payment outcomes may remain uncertain despite the implemented technical measures. It provides a means of managing such situations when automated recovery cannot resolve them.

Effective risk control requires clearly established responsibilities. A **risk owner** is the person assigned responsibility for ensuring that a particular risk is addressed and reviewed through the agreed risk management process. The risk owner does not necessarily perform every associated action, since individual development, testing, operational, or coordination activities may be assigned to different participants according to their responsibilities and expertise. For example, the checkout product owner may oversee the payment processing risk, while developers implement mitigation measures, testers evaluate application behavior, and the test manager coordinates relevant testing activities and communicates limitations in the available evidence. The following table illustrates how risk ownership, planned actions, and implementation status may be recorded for the previously assessed risks.

| Risk ID | Assessed risk level | Risk owner                     | Planned risk-control actions                                                                                                        | Status      |
|---------|---------------------|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------ |-------------|
| R-01    | High                | Checkout product owner         | Review payment recovery behavior and perform targeted payment integration testing.                                                  | In progress |
| R-02    | Medium              | Checkout product owner         | Review discount calculation rules and test relevant eligibility conditions and checkout totals.                                     | Planned     |
| R-03    | Low                 | Customer profile product owner | Perform selected checks of preference persistence and review whether further action is necessary.                                   | Planned     |
| R-04    | High                | Test manager                   | Confirm payment test environment availability, coordinate access, and establish alternative testing arrangements where appropriate. | In progress |

The selected actions reflect the nature of each risk rather than its assessed level alone. Although R-01 and R-04 have the same assessed risk level, their control actions differ because R-01 concerns potential product failure, while R-04 concerns the team's ability to perform planned testing activities. The assigned responsibilities and planned actions provide a basis for **risk monitoring**, which involves reviewing the progress and effectiveness of control actions, existing risk assessments, and circumstances that may affect them. Reviews may be performed at agreed intervals or triggered by relevant events, such as the completion of mitigation measures or changes in dependency availability.

An important part of evaluating the effectiveness of implemented actions is assessing the **residual risk**, which represents the risk that remains following the actions taken. Its significance is established by reconsidering the likelihood and impact using the available evidence and accounting for remaining uncertainties. The following example illustrates how development and testing results may support a reassessment of an identified product risk.

!!! example "Reviewing residual risk after payment testing"

    The development team implements changes intended to improve payment recovery behavior. A review of the revised design indicates that the identified cause of duplicate charges has been addressed, and the executed tests for uncertain payment outcomes pass. However, an important failure condition involving the actual external payment service cannot be reproduced in the available test environment.

    | Risk review element            | Recorded information                                                                                                                    |
    |--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
    | Risk ID                        | R-01                                                                                                                                    |
    | Previously assessed risk level | High                                                                                                                                    |
    | Implemented mitigation         | Improved handling of uncertain payment outcomes.                                                                                        |
    | Available evidence             | The revised payment recovery design has been reviewed, and the executed payment recovery and duplicate-charge prevention tests passed.  |
    | Remaining uncertainty          | An important failure condition involving the actual external payment service remains untested.                                          |
    | Reassessed likelihood          | Low                                                                                                                                     |
    | Reassessed impact              | High                                                                                                                                    |
    | Residual risk level            | Medium                                                                                                                                  |
    | Review decision                | Keep the risk open and obtain additional integration testing evidence.                                                                  |

    The team considers the combined evidence from the design review and testing sufficient to justify reducing the assessed likelihood to Low, while the potential impact remains High. According to the previously established risk matrix, the resulting residual risk level is Medium. If the evidence were insufficient to justify a lower likelihood rating, the risk could remain at its previously assessed level. Given the remaining uncertainty, the team decides to keep the risk open and obtain additional integration testing evidence.

When reviewing residual risk, an alternative to undertaking further risk-control actions is to accept the risk that remains. **Risk acceptance** involves making an informed decision to tolerate a risk under the applicable circumstances. Such a decision should be made by authorized stakeholders, considering the potential consequences, available evidence, remaining uncertainties, applicable obligations, and feasibility of further mitigation. The acceptance decision, its justification, and any associated conditions or review arrangements should be recorded in the risk register together with the results of implemented actions and residual risk assessments.

While testing contributes to risk control by providing evidence about potential failures and the effectiveness of implemented measures, information about assessed product risks also influences how testing activities are selected and organized. When this information is used directly to guide testing decisions, the team applies **risk-based testing**. The following section examines how product risks are translated into testing objectives and appropriate testing activities.

## Risk-Based Testing

Beyond providing evidence to support risk-control decisions, testing can be organized according to the product risks identified and assessed during risk analysis. **Risk-based testing** is a test approach in which information about these risks guides the selection, design, prioritization, and execution of testing activities. Its purpose is to concentrate testing effort according to the significance and nature of potential software failures. As introduced in [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md#types-of-test-approaches), risk-based testing belongs to the analytical category of test approaches. It can complement requirements-based testing because specified requirements provide a basis for evaluating expected behavior, while product risks help determine where additional testing attention may be necessary. These considerations influence not only which areas receive greater testing attention but also how testing is performed within those areas. The following table illustrates how product risks influence different aspects of a test approach.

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

A higher assessed risk level generally justifies greater testing attention, while the nature of the potential failure determines which testing activities are suitable. For example, a significant security risk may require specialized security testing, whereas a similarly assessed risk involving incorrect financial calculations may require detailed functional testing using decision table testing and boundary value analysis. The following diagram illustrates how these testing decisions are established and subsequently reviewed using the resulting evidence.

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

Using the initial risk assessments established for the online shop, the team determines suitable testing responses for each product risk. The following table illustrates how the nature and assessed significance of these risks influence the selected testing activities.

| Risk ID | Product risk                                                                                                        | Risk level | Selected testing response                                                                                                                  |
|---------|---------------------------------------------------------------------------------------------------------------------|------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| R-01    | A lost payment response may lead to a duplicate charge or an incorrect order status.                                | High       | Examine uncertain payment outcomes, duplicate-charge prevention, payment recovery behavior, and transaction-state handling.                |
| R-02    | An accepted discount may be calculated incorrectly at checkout, resulting in an incorrect order total.              | Medium     | Examine discount eligibility conditions, calculation rules, relevant boundary values, and the transfer of calculated amounts into checkout.|
| R-03    | A saved profile display preference may not be retained, resulting in inconsistent application presentation.         | Low        | Perform selected functional checks to verify that the preference is saved and displayed correctly.                                         |

Concentrating additional effort on higher risks does not mean that lower-risk functionality should automatically be excluded from testing. Applicable requirements, mandatory testing obligations, dependencies between application features, and the need for broader regression testing may justify testing activities regardless of the assessed risk level. For higher-risk functionality, the selected testing response may be developed into a more detailed combination of testing objectives and activities, as illustrated in the following example.

!!! example "Defining a risk-based test approach for payment processing"

    Using the initial High assessment of R-01, the team establishes testing objectives for examining payment recovery behavior and its potential consequences. These objectives are addressed through complementary testing activities at different test levels and through different application layers.

    | Testing objective                                                                                               | Test level                    | Test type          | Test layer     | Test case design technique | Execution method         |
    |---------------------------------------------------------------------------------------------------------------- |-------------------------------|--------------------|----------------|----------------------------|--------------------------|
    | Verify payment recovery decision rules.                                                                         | Component testing             | Functional testing | Not applicable | Decision table testing     | Automated                |
    | Verify interactions between internal payment and order processing components.                                   | Component integration testing | Functional testing | Not applicable | State transition testing   | Automated                |
    | Verify handling of successful, declined, and uncertain payment outcomes involving the external payment service. | System integration testing    | Functional testing | API            | Equivalence partitioning   | Automated where feasible |
    | Verify permitted changes between payment and order statuses.                                                    | System testing                | Functional testing | API            | State transition testing   | Automated                |
    | Verify that payment and order information remains consistent after an uncertain payment outcome.                | System testing                | Functional testing | Database       | Checklist-based testing    | Manual or automated      |
    | Verify that customers receive appropriate information when the payment outcome is uncertain.                    | System testing                | Functional testing | UI             | Use case testing           | Manual or automated      |
    | Investigate unexpected behavior involving repeated payment attempts and interrupted checkout workflows.         | System testing                | Functional testing | UI             | Exploratory testing        | Manual                   |

    The selected testing activities provide complementary evidence about the same product risk without requiring every payment condition to be examined at every test level or through every application layer. Their implementation requires suitable test data, test environments, and mechanisms for reproducing relevant payment responses and communication failures. Where supported, simulated payment service responses may help examine conditions that are difficult to reproduce through the actual external service, but they do not necessarily provide equivalent evidence about external service interactions. If the required external test environment is unavailable, as described by project risk R-04, the team must distinguish between testing objectives that can be addressed using simulated responses and those requiring actual integration testing. This distinction allows outstanding testing needs and limitations to be communicated accurately.

Risk-based testing requires maintaining **traceability** by associating identified product risks with relevant test conditions, test scenarios, test cases, and other testing work products. These relationships help teams identify coverage gaps and adjust testing activities when risk assessments change. For example, unexpected payment recovery behavior may justify extending integration test coverage to examine additional failure conditions. When evaluating the adequacy of risk-based testing, the emphasis should be on the relevance of the selected testing activities, the coverage achieved, and the quality of the resulting evidence rather than the number of tests designed or executed. A smaller set of well-designed tests may therefore provide more useful information about a particular risk than a larger set that fails to examine its contributing circumstances or potential failure conditions. We will discuss traceability and test coverage in [Test Monitoring, Control, and Completion](../test_monitoring_control_and_completion/test_monitoring_control_and_completion.md).

Having established how product risks influence testing decisions, these decisions must ultimately be translated into organized and feasible testing activities. The following chapter, [Test Planning](../test_planning/test_planning.md), examines how teams use the decisions established through [Test Strategy and Approach](../test_strategy_and_approach/test_strategy_and_approach.md) and risk management to determine testing scope, responsibilities, resource requirements, priorities, schedules, and completion criteria.
