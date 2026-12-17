# Level 2

## Table of Contents: Usability Testing

- [Usability Test Design and Preparation](#usability-test-design-and-preparation)
- [Usability Evaluation Tools](#usability-evaluation-tools)
- [Heuristic Evaluation](#heuristic-evaluation)
- [Cognitive Walkthrough](#cognitive-walkthrough)
- [Navigation and Information Architecture](#navigation-and-information-architecture)
- [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy)
- [Forms and Data Entry](#forms-and-data-entry)
- [Search, Filtering, and Sorting](#search-filtering-and-sorting)
- [Interaction Controls and Feedback](#interaction-controls-and-feedback)
- [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance)
- [Usability Evaluation of Complete User Processes](#usability-evaluation-of-complete-user-processes)
- [Usability Problem Investigation and Evaluation](#usability-problem-investigation-and-evaluation)

**Usability Testing Level 2** focuses on practical usability evaluation performed by software testers. We apply the concepts established in Level 1 to prepare representative tasks, select evaluation tools, conduct systematic inspections, and examine individual interaction mechanisms and complete user processes. The resulting evidence supports investigation of usability problems and evaluation against applicable requirements. Participant-based studies, behavioral analytics, comparative experiments, and advanced usability measurement are developed in Level 3.

## Usability Test Design and Preparation

Usability test design and preparation translate requirements, evaluation objectives, and identified risks into practical evaluation activities. Building on [Usability Requirements, Scope, and Coverage](../1_level/1_usability_testing.md#usability-requirements-scope-and-coverage), preparation establishes which interactions will be evaluated, under what conditions, and what evidence is needed to assess their quality. The evaluation basis determines which criteria can be applied and how findings should be interpreted. Failure to satisfy an approved requirement can establish a requirement violation, whereas deviation from a heuristic generally indicates a potential usability problem requiring further consideration.

| Evaluation basis            | Application in usability test design                                                    |
| --------------------------- | ----------------------------------------------------------------------------------------|
| Usability requirements      | Define what must be evaluated and how usability requirements will be measured.          |
| Acceptance criteria         | Define the expected interaction behavior and successful task outcomes.                  |
| Business requirements       | Identify important business processes and the tasks users must be able to complete.     |
| Interaction specifications  | Derive test conditions for navigation, controls, feedback, and interaction flows.       |
| Design systems              | Derive checks for consistent use of interface components and design conventions.        |
| Usability heuristics        | Define checks for identifying potential usability problems within the interface.        |
| Interaction principles      | Define criteria for evaluating how easily users understand and use the interface.       |
| User research findings      | Select representative users, tasks, needs, and previously observed difficulties.        |
| Previous evaluation results | Design tests that re-examine known usability problems and areas requiring improvement.  |

Usability requirements should be examined to determine whether they provide a sufficiently clear basis for evaluation. Requirements such as *the application shall be intuitive* or *the purchasing process shall be easy to use* express intended quality but do not establish how their fulfilment will be determined. Where necessary, testers should collaborate with relevant stakeholders to clarify the intended users, interaction conditions, tasks, and acceptable outcomes. The refinement of quality requirements into measurable evaluation criteria is discussed in [Quality Requirements and Quality Attribute Scenarios](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#quality-requirements-and-quality-attribute-scenarios).

!!! example "Establishing Usability Evaluation Criteria"

    An online shopping application specifies that customers should be able to complete the purchasing process easily. To establish a practical evaluation basis, the team identifies first-time customers as a relevant user group and defines a representative purchasing task involving product selection, delivery information entry, and payment. The evaluation criteria may include successful task completion without assistance, an acceptable task completion time, and a predefined perceived task difficulty rating.

The establishment of evaluation criteria requires representative user profiles and interaction conditions derived from available requirements, user research, stakeholder information, and usage evidence. User characteristics should be selected according to their influence on the evaluated activity rather than treated as independent test conditions. For example, product familiarity may influence the need for guidance, while language proficiency and domain knowledge may affect the interpretation of terminology and controls. These characteristics should be considered together with relevant contextual conditions, such as the device, input mechanism, available time, interruptions, and access to assistance. Differences that may influence the evaluated interaction should be deliberately represented, while unrelated conditions should remain consistent where appropriate. Unsupported assumptions should be documented because they may affect the interpretation of findings. Although usability evaluation can examine interactions experienced by users with disabilities, successful task outcomes do not establish accessibility conformance, which is addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

Within the selected interaction conditions, task scenarios translate user goals into activities suitable for inspection or participant sessions. When evaluating discoverability, learnability, or independent task completion, scenarios should describe what users need to accomplish without prescribing how they should accomplish it. However, predefined interaction steps may be appropriate when the evaluation focuses on a particular control, interaction mechanism, or procedure.

| Task scenario element  | Purpose                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------|
| Scenario identifier    | Uniquely identify the scenario and link it to test results and evidence.             |
| User profile           | Describe the intended user's experience, knowledge, abilities, and needs.            |
| User goal              | Define what the user wants to achieve by completing the task.                        |
| Starting conditions    | Specify the interface state and circumstances before the task begins.                |
| Task description       | Describe what the user must accomplish without explaining how to do it.              |
| Supporting information | Provide the data and information the user needs to perform the task.                 |
| Completion criteria    | Define the conditions that indicate whether the task was completed successfully.     |
| Evaluation criteria    | Define which aspects of usability will be assessed during the task.                  |
| Evidence requirements  | Specify which user actions, difficulties, observations, and measurements to record.  |

!!! example "Preparing a Product Discovery Task"

    An online shopping application provides product categories, search functionality, and filtering controls. The evaluation objective is to determine whether first-time customers can independently locate a product that satisfies specified purchasing needs. The task is prepared as follows.

    | Scenario element       | Description                                                                                     |
    | ---------------------- | ----------------------------------------------------------------------------------------------- |
    | Scenario identifier    | USA-TS-01                                                                                       |
    | User profile           | First-time customer familiar with online shopping.                                              |
    | User goal              | Find a suitable product within an established budget.                                           |
    | Starting conditions    | The application home page is displayed without an authenticated session.                        |
    | Task description       | Find a pair of waterproof hiking shoes costing no more than €100 in size 42.                    |
    | Supporting information | No additional information beyond the task description is required.                              |
    | Completion criteria    | A product satisfying all specified conditions is identified.                                    |
    | Evaluation criteria    | Discoverability, information comprehension, interaction efficiency, and independent completion. |
    | Evidence requirements  | Interaction path, task outcome, completion time, observed difficulties, and task ease rating.   |

    Product categories, search, and filtering represent alternative interaction paths rather than mandatory steps. Any path that satisfies the completion criteria is acceptable.

The evaluation criteria established for a task determine both the necessary evidence and the suitability of available evaluation techniques. Direct inspection can establish whether applied filters remain visible or whether an approved interaction requirement is violated, while heuristic evaluation and cognitive walkthrough can identify potential difficulties associated with interaction quality, action discovery, and comprehension. Criteria concerning actual task completion rates, median completion time, or perceived usability require evidence collected from representative participants, together with agreed acceptance thresholds when requirement fulfilment is being assessed. Complementary techniques should therefore be selected according to the evidence required, following the considerations established in [Usability Evaluation Approaches](../1_level/1_usability_testing.md#usability-evaluation-approaches).

**Checklist-based usability testing** applies the principles of [Test Design Fundamentals](../../../../software_testing/test_case_design/test_design_fundamentals/test_design_fundamentals.md) by translating the evaluation basis into structured checks applicable to selected interfaces and processes. General usability principles should be adapted to the interaction context and expressed in terms of observable properties or outcomes rather than personal design preferences. For example, a check concerning the visibility of applied filters should not prescribe a particular color or position unless these properties are specified by an applicable requirement. The resulting checks should be maintained in the **Test Checklist** worksheet of the **Test Analysis, Design and Implementation** workbook, with references to the evaluation basis and any additional procedures required to collect appropriate evidence.

!!! example "Deriving a Usability Checklist for Product Search"

    An online shopping application provides a search field, product filtering controls, and a results page. Based on the intended product discovery activities, interaction requirements, and applicable usability principles, the evaluator prepares the following representative checks.

    | Check ID  | Evaluation check                                                                             |
    | --------- | -------------------------------------------------------------------------------------------- |
    | USA-CL-01 | Verify that the search functionality can be readily identified.                              |
    | USA-CL-02 | Verify that the purpose of available filtering controls is understandable.                   |
    | USA-CL-03 | Verify that applied filtering conditions remain identifiable.                                |
    | USA-CL-04 | Verify that individual filtering conditions can be removed without unnecessary effort.       |
    | USA-CL-05 | Verify that the interface clearly communicates when no matching products exist.              |
    | USA-CL-06 | Verify that users are provided with meaningful options for refining unsuccessful searches.   |
    | USA-CL-07 | Verify that product information supports comparison of relevant characteristics.             |
    | USA-CL-08 | Verify that returning from product details does not unnecessarily disrupt product discovery. |

    During inspection, the evaluator records observed behavior and any uncertainty concerning how intended users would interpret the interface. Checks requiring evidence of actual user understanding or interaction efficiency are complemented by suitable participant tasks.

Once the evaluation activities have been designed, the environment should be prepared to support the selected tasks, interaction conditions, and evidence collection procedures. Where evaluation is performed using prototypes or partially implemented software, limitations such as simulated responses, unavailable functionality, and incomplete navigation should be identified before execution because they may influence the resulting observations.

| Preparation area     | Representative preparation activities                                               |
| -------------------- | ----------------------------------------------------------------------------------- |
| Product or prototype | Establish the evaluated version, design alternative, and available functionality.   |
| User accounts        | Prepare accounts with representative roles, permissions, and interaction histories. |
| Test data            | Prepare realistic information required for representative tasks.                    |
| Initial system state | Establish consistent starting conditions for each evaluation activity.              |
| Interaction devices  | Prepare devices and input mechanisms relevant to the context of use.                |
| Supporting services  | Ensure that dependencies required for task execution are available.                 |
| Evaluation tools     | Configure observation, recording, measurement, and questionnaire tools.             |
| Evidence handling    | Establish recording permissions, access restrictions, and retention conditions.     |

For repeated tasks or participant sessions, the initial system state and test data should be restored where necessary to prevent previous interactions from influencing subsequent evaluation activities. Previously entered search terms, saved addresses, shopping cart contents, and completed onboarding may otherwise affect the experience of a first-time customer, although these conditions may be deliberately retained when evaluating returning users. Evidence collection should be configured alongside environment preparation so that screenshots, observations, recordings, task outcomes, and questionnaire responses can be associated with the relevant scenarios and evaluation criteria. Detailed procedures for participant studies and usability measurement are addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md).

Practical coverage is established by selecting representative combinations of the coverage dimensions introduced in Level 1. Rather than examining every possible combination of interface, user profile, and context, the selection should reflect differences that may affect interaction quality and the consequences of potential usability problems. The principles established in [Risk Management](../../../../software_testing/test_managment/risk_management/risk_management.md) guide both the selection and depth of evaluation, with particular attention given to essential tasks, complex decisions, frequently repeated interactions, consequential errors, limited recovery opportunities, and areas affected by previous findings or interface changes.

!!! example "Selecting Representative Usability Evaluation Coverage"

    An online shopping application supports product discovery, purchasing, order management, and customer account activities. The evaluation team identifies purchasing as a high-priority process because interaction difficulties may prevent customers from achieving their primary goal. Product discovery is evaluated for first-time customers using desktop and mobile interfaces, while the purchasing process is evaluated for both first-time and returning customers because saved delivery information may substantially change the interaction. Order management is additionally evaluated for returning customers who need to locate previous purchases and initiate permitted return activities.

    | User activity     | Representative user profile | Interaction condition | Primary evaluation focus                         |
    | ----------------- | --------------------------- | --------------------- | ------------------------------------------------ |
    | Product discovery | First-time customer         | Desktop interface     | Navigation and information discoverability.      |
    | Product discovery | First-time customer         | Mobile interface      | Search, filtering, and information presentation. |
    | Purchasing        | First-time customer         | Mobile interface      | Independent task completion and error recovery.  |
    | Purchasing        | Returning customer          | Desktop interface     | Interaction efficiency and saved information.    |
    | Order management  | Returning customer          | Desktop interface     | Information retrieval and action discoverability.|

    The selected combinations represent targeted rather than exhaustive coverage, with each combination addressing interaction characteristics relevant to the corresponding user activity.

The resulting evaluation scope and resources should be recorded in the **Test Plan**, identified risks in the **Risk Register**, and prepared scenarios and checks in the **Test Analysis, Design and Implementation** workbook. These work products should remain consistent with the overall approach established in the **Test Strategy**, while the **Requirements Traceability Matrix** and **Test Coverage Matrix** connect planned activities to applicable requirements and selected coverage. Reviewing these relationships before execution helps determine whether the selected techniques, scenarios, criteria, and interaction conditions can provide the evidence required by the evaluation objectives. Any remaining uncertainty concerning requirements, representative users, or the evaluated context should be clarified or documented. The resulting evaluation design also establishes the basis for selecting tools that support interface inspection, interaction execution, and evidence collection.

## Usability Evaluation Tools

Usability inspection can be performed directly on an implemented interface, interactive prototype, or design representation. Tools should support the evaluation objective rather than determine the evaluation approach. For heuristic evaluation and cognitive walkthrough, the principal requirements are access to the relevant interface states, representative test data, and a means of recording observations.

| Tool category               | Practical application                                                              | Examples                              |
| --------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------- |
| Design and prototype tools  | Inspect proposed layouts, navigation structures, and interaction flows.            | Figma, Penpot                         |
| Interaction recording tools | Capture interaction sequences and observable interface behavior for investigation. | OBS Studio, built-in screen recording |
| Test documentation tools    | Maintain evaluation criteria, findings, evidence, and traceability.                | Existing project test work products   |

When evaluating prototypes, testers should identify which interactions are implemented or simulated because incomplete functionality may limit the conclusions that can be drawn. Recordings can help reproduce problems involving transitions, temporary feedback, or changes in interface state, but should exclude unnecessary personal or sensitive information. Tool selection should account for the evaluated product, representative interaction conditions, evidence requirements, access restrictions, and the effort required to collect and maintain evidence.

Specialized platforms for participant studies, card sorting, tree testing, behavioral analytics, comparative experiments, and eye tracking are addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md). Their evidence complements inspection findings but requires additional evaluation design and interpretation. The prepared tasks and evaluation criteria determine which interface states must be accessible and which evidence the selected tools must capture.

## Heuristic Evaluation

Heuristic evaluation is an inspection-based usability evaluation technique in which evaluators examine an interface against established usability principles to identify potential interaction problems. Building on [Nielsen's Usability Heuristics](../1_level/1_usability_testing.md#usability-standards-and-guidelines), its practical application involves examining interface elements, interaction behavior, system responses, and complete user activities to determine whether the design supports intended user goals. Although Nielsen's heuristics provide a widely used evaluation basis, other established interaction principles and product-specific guidelines may be incorporated where relevant to the evaluation objectives.

Heuristic evaluation can be performed on design representations, interactive prototypes, and implemented software, provided that the available functionality supports the intended evaluation activities. Evaluators should consider the intended user profiles, context of use, and representative task scenarios established during [Usability Test Design and Preparation](#usability-test-design-and-preparation) rather than assess the interface solely according to personal preferences. The evaluation typically progresses from establishing its scope and exploring the interface to examining representative interactions, identifying potential problems, and assessing their consequences.

| Evaluation activity           | Practical application                                                             |
| ----------------------------- | ----------------------------------------------------------------------------------|
| Establish evaluation scope    | Identify which pages, features, and user processes will be evaluated.             |
| Select applicable heuristics  | Select the usability principles to apply during the evaluation.                   |
| Explore the interface         | Examine how information, navigation, and available actions are organized.         |
| Perform representative tasks  | Perform tasks that intended users would normally carry out.                       |
| Examine interaction states    | Examine interface behavior during normal use, alternative actions, and errors.    |
| Identify usability problems   | Record interface elements or behavior that may cause difficulties for users.      |
| Associate relevant heuristics | Determine which usability principles relate to each identified problem.           |
| Assess potential impact       | Determine how each problem may affect users and their ability to complete tasks.  |
| Consolidate findings          | Group related findings and identify problems that occur repeatedly.               |

Evaluation should extend beyond the initial presentation of an interface because usability problems may become apparent only after an action changes the system state, produces an unexpected result, or requires the user to make another decision. Examining representative tasks under different interaction conditions allows evaluators to investigate how usability principles apply to actual interface behavior rather than isolated design elements. The following checks demonstrate how Nielsen's heuristics can be translated into practical evaluation activities and should be adapted to the evaluated interface, intended tasks, and applicable requirements.

| Usability heuristic                                     | Representative evaluation checks                                                              |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| Visibility of system status                             | Check whether users are informed when an operation starts, progresses, completes, or fails.   |
| Match between system and the real world                 | Check whether terminology, information, and actions correspond to familiar user concepts.     |
| User control and freedom                                | Check whether users can cancel actions, undo changes, and leave unwanted interaction states.  |
| Consistency and standards                               | Check whether similar controls, terms, and actions are presented and behave consistently.     |
| Error prevention                                        | Check whether the interface prevents invalid input, accidental actions, and avoidable errors. |
| Recognition rather than recall                          | Check whether users can find required information and actions without remembering them.       |
| Flexibility and efficiency of use                       | Check whether users with different experience levels can complete tasks without extra effort. |
| Aesthetic and minimalist design                         | Check whether relevant information is presented without unnecessary content or distractions.  |
| Help users recognize, diagnose, and recover from errors | Check whether error messages explain what went wrong and how users can correct the problem.   |
| Help and documentation                                  | Check whether users can easily find and understand the assistance needed to complete tasks.   |

These checks can be maintained in the **Test Checklist** worksheet of the **Test Analysis, Design and Implementation** workbook and supplemented with checks derived from specific usability requirements and interaction risks. However, the checklist should support rather than restrict heuristic evaluation because exploratory interaction may reveal unexpected problems that were not anticipated during preparation.

!!! example "Heuristic Evaluation of a Shopping Cart"

    An online shopping application allows customers to review selected products, modify quantities, remove products, and proceed to checkout. The evaluator examines these interactions against applicable usability heuristics and identifies the following potential problems.

    | Observed behavior                                                                                  | Related usability heuristic                             | Potential usability impact                                                                 |
    | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
    | Updating a product quantity produces no visible feedback while the total is recalculated.          | Visibility of system status                             | Customers may repeat the action because its processing state is unclear.                   |
    | Product removal takes effect immediately without an available recovery mechanism.                  | User control and freedom                                | Customers may need to locate and add unintentionally removed products again.               |
    | The same quantity adjustment mechanism behaves differently on the product and cart pages.          | Consistency and standards                               | Customers may apply previously learned interaction patterns incorrectly.                   |
    | The cart accepts a quantity exceeding available stock and reports the problem only during checkout.| Error prevention                                        | Customers may need to interrupt checkout to correct the selected quantity.                 |
    | An unavailable product is identified using the message `ERR_104`.                                  | Help users recognize, diagnose, and recover from errors | Customers may not understand why purchasing cannot continue or how to resolve the problem. |

    Although these observations indicate potential usability problems, their significance depends on the surrounding interaction conditions. Immediate product removal, for example, may be acceptable when recovery is straightforward and the consequences are limited, whereas the absence of a recovery mechanism becomes more significant when reconstructing the previous cart contents requires considerable effort.

An observed usability problem may relate to more than one heuristic because the principles address complementary aspects of interaction quality. An error message that uses unfamiliar technical terminology and provides no corrective guidance may relate both to the match between the system and the real world and to error recognition and recovery. Rather than recording separate findings for each applicable heuristic, evaluators should document the underlying interaction problem and associate it with the relevant principles. Conversely, recurring deviations from the same heuristic should not automatically be combined when they arise from different interface behavior or require different corrective actions. The significance of a finding therefore depends on the affected activity and its potential consequences rather than the number of applicable heuristics.

When documenting findings, evaluators should distinguish observable interface properties from their anticipated effects on users. Inspection can establish that a processing indicator is absent, that an action cannot be reversed, or that terminology differs between related interfaces, but the resulting confusion, additional effort, or task abandonment remains an anticipated consequence unless supported by further evidence. Findings should therefore identify the affected interface, interaction context, observed behavior, applicable heuristics, supporting evidence, and potential impact without presenting predicted user behavior as an established outcome. These findings should be documented using the investigation structure established in [Usability Problem Investigation and Evaluation](#usability-problem-investigation-and-evaluation).

Where several evaluators participate, independent evaluation can help identify problems that might otherwise be overlooked because evaluators differ in experience, domain knowledge, and interpretation of interaction principles. Their findings should subsequently be consolidated to resolve duplicate observations, examine differences in interpretation, and establish a consistent assessment of the identified problems. Although agreement between evaluators can strengthen confidence in an observation, it does not establish how frequently representative users will experience the problem or its actual effects on task completion, efficiency, and satisfaction. Heuristic findings can nevertheless guide design improvements and focused participant studies, while complementary inspection techniques such as cognitive walkthrough can provide a more detailed examination of the difficulties users may encounter when discovering and performing actions within a particular task.

## Cognitive Walkthrough

Cognitive walkthrough is an inspection-based usability evaluation technique that examines whether intended users can discover, understand, and perform the actions required to achieve a particular goal. It is particularly useful for evaluating learnability and action discovery when users encounter unfamiliar interfaces, features, or interaction procedures. Unlike heuristic evaluation, which examines interaction quality against broader usability principles, cognitive walkthrough follows a representative task through the actions and system responses required for successful completion.

The evaluation begins with a task scenario and a representative user profile established during [Usability Test Design and Preparation](#usability-test-design-and-preparation). The evaluator identifies one or more valid interaction paths, establishing the expected system response after each action and the interface information available before the next action. These paths provide a structure for the walkthrough rather than prescribe how users should complete the task. Where several valid paths exist, alternative sequences may be examined to determine whether the interface provides sufficient guidance for discovering and selecting appropriate actions. Throughout this examination, the evaluator considers the intended user's knowledge, previous experience, and information acquired during preceding interactions without assuming that users possess the evaluator's own product knowledge. A commonly used cognitive walkthrough procedure structures this examination around four questions that address the user's immediate objective, the discoverability and interpretation of available actions, and the feedback provided by the system.

| Evaluation question                                                           | Practical consideration                                                               |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Will the user try to achieve the correct effect?                              | Determine whether the user is likely to recognize the immediate objective.            |
| Will the user notice that the correct action is available?                    | Examine whether the relevant control or interaction mechanism is discoverable.        |
| Will the user associate the correct action with the intended effect?          | Examine whether the purpose and expected outcome of the action are understandable.    |
| After performing the action, will the user recognize progress toward the goal?| Examine whether the resulting feedback communicates the outcome and task progression  |

These questions distinguish interaction difficulties that may otherwise appear to have the same cause. A user may understand what needs to be accomplished without recognizing an available action, or may discover a control without understanding its purpose. Similarly, correctly identifying and performing an action does not establish that the user can interpret its outcome. Examining these questions separately helps the evaluator identify which interface properties may hinder progression toward the intended goal.

!!! example "Cognitive Walkthrough of a Product Return Process"

    An online shopping application allows customers to initiate returns for eligible products. The evaluation focuses on returning customers who are familiar with purchasing products but have not previously used the return functionality. Their goal is to initiate a return for an eligible product from a completed order, starting from the customer account page. To examine whether these customers can complete the task independently, the evaluator identifies the following valid interaction path.

    | Step | Intended action           | Available interaction mechanism             | System response                                  |
    | ---- | ------------------------- | ------------------------------------------- | ------------------------------------------------ |
    | 1    | Locate previous purchases | Select the `Orders` navigation item.        | A list of previous orders is displayed.          |
    | 2    | Locate the relevant order | Select the corresponding order.             | Order details and purchased items are displayed. |
    | 3    | Initiate a product return | Select an icon beside the eligible product. | A return request form is displayed.              |
    | 4    | Specify the return reason | Select a reason from the available options.  | The selected reason is displayed.               |
    | 5    | Submit the return request | Select the `Submit return request` button.   | The request is submitted.                       |

    Each action is evaluated using the four cognitive walkthrough questions, considering the established user profile and the information available at the corresponding stage.

    | Step | Correct effect | Action discoverability | Action comprehension | Progress recognition |
    | ---- | -------------- | ---------------------- | -------------------- | -------------------- |
    | 1    | Yes            | Yes                    | Yes                  | Yes                  |
    | 2    | Yes            | Yes                    | Yes                  | Yes                  |
    | 3    | Yes            | Yes                    | No                   | Yes                  |
    | 4    | Yes            | Yes                    | Yes                  | Yes                  |
    | 5    | Yes            | Yes                    | Yes                  | No                   |

    The evaluation identifies two potential barriers to independent task completion. At step 3, the return mechanism is presented as an unlabeled circular arrow icon that customers may notice without understanding its purpose, indicating a problem with action comprehension. At step 5, the application returns the customer to the order details page without displaying a confirmation message or an updated return status, indicating a problem with progress recognition because customers cannot easily determine whether their return request was successfully submitted.

Responses to the walkthrough questions should be supported by reasoning rather than recorded solely as positive or negative assessments. A positive assessment should identify the interface information or expected user knowledge that supports the interaction, whereas a negative assessment should explain what information is missing, misleading, or insufficient. When the available evidence does not support a confident assessment, the uncertainty should be recorded together with the need for additional inspection or user-based evaluation.

| Assessment     | Interpretation                                                                      |
| -------------- | ----------------------------------------------------------------------------------- |
| Yes            | Available information and expected user knowledge support the intended interaction. |
| No             | An identified interface property may prevent or hinder the intended interaction.    |
| Uncertain      | Available evidence is insufficient to determine the likely user interpretation.     |
| Not applicable | The question is not relevant to the evaluated action under the selected conditions. |

These assessment categories provide a practical documentation convention rather than a standardized scoring system. The number of positive or negative assessments should not be interpreted as a usability score or a measured probability of successful task completion because individual difficulties may have substantially different consequences. A single problem that prevents users from discovering an essential action may be more significant than several minor difficulties encountered elsewhere in the task. Walkthrough records should therefore be maintained in the **Test Analysis, Design and Implementation** workbook, linking the scenario, action, interface state, question, assessment, reasoning, and supporting evidence. Where several negative assessments concern the same underlying problem, such as an unlabeled control affecting both discoverability and comprehension, they should be associated with a single finding where appropriate, following [Usability Problem Investigation and Evaluation](#usability-problem-investigation-and-evaluation).

The walkthrough should also consider how the information available to users changes throughout the interaction. Knowledge acquired during earlier actions may help users interpret subsequent controls, whereas unexpected interface changes may invalidate previously established assumptions. This becomes particularly important when evaluating alternative paths, unsuccessful actions, and recovery activities. For example, a walkthrough of a purchasing process may examine whether customers can continue after entering invalid delivery information or encountering an unavailable payment method. The same four evaluation questions can be applied to determine whether users are likely to recognize the changed situation, discover appropriate corrective actions, understand their expected outcomes, and recognize successful recovery.

The reliability of cognitive walkthrough findings depends on the accuracy of the assumed user characteristics, the completeness of the evaluated interaction paths, and the evaluator's ability to reason from the intended user's perspective. Although the technique can identify potential difficulties without involving representative participants, it does not establish actual task completion rates, learning performance, or user satisfaction. Where such evidence is required, the identified difficulties can guide complementary participant studies described in [Usability Testing Level 3](../3_level/3_usability_testing.md). Cognitive walkthrough can be applied to different aspects of interaction quality, particularly navigation and information architecture, where successful task progression depends on users recognizing relevant destinations and understanding how to reach them.

## Navigation and Information Architecture

Navigation and information architecture influence how users understand the organization of an application, locate information, discover available functionality, and move between the stages of intended activities. While information architecture concerns the organization, categorization, and relationships of information and functionality, navigation provides the interaction mechanisms through which users access them. Their evaluation should therefore extend beyond verifying that navigation controls lead to their intended destinations because technically correct navigation may still introduce difficulties when its placement, terminology, or relationship to surrounding content makes destinations difficult to discover. Heuristic evaluation and cognitive walkthrough can help identify such difficulties by examining navigation structures and representative interaction paths from the perspective of intended users.

Information architecture should reflect the terminology, expectations, and activities of intended users rather than the internal technical or organizational structure of the application. Evaluation should examine whether category names communicate their contents, related information is grouped appropriately, and distinctions between categories provide sufficient guidance for selecting relevant destinations. Where information reasonably belongs to several categories, alternative discovery paths may accommodate different user expectations. For example, customers may look for waterproof hiking shoes under either `Footwear` or `Outdoor Equipment`. The suitability of the navigation mechanisms through which these categories are accessed depends on the intended activities, available interaction space, and relationships between destinations.

| Navigation mechanism  | Representative evaluation considerations                                                  |
| --------------------- | ----------------------------------------------------------------------------------------- |
| Primary navigation    | Check whether users can easily find and access the main areas of the application.         |
| Secondary navigation  | Check whether users can find related features within the current application area.        |
| Breadcrumb navigation | Check whether users can identify their current location and return to higher levels.      |
| Contextual navigation | Check whether users can access information and actions related to their current task.     |
| Tab navigation        | Check whether users understand the available tabs and can identify the selected tab.      |
| Expandable navigation | Check whether users can find additional options and identify expanded or collapsed menus. |
| Pagination            | Check whether users can move between pages and identify their current page.               |
| Footer navigation     | Check whether users can easily find supporting information and resources in the footer.   |
| Back navigation       | Check whether users can return to the expected previous page or interaction state.        |
| Step navigation       | Check whether users can identify their current step and move between process stages.      |

The suitability of a navigation mechanism depends on its contribution to the intended activity rather than its presence alone. Breadcrumb navigation, for example, may support orientation within a hierarchical product catalog but provide limited value where meaningful hierarchical relationships do not exist. Similarly, combining several navigation mechanisms may improve discoverability when they address different user needs, whereas unnecessary duplication may introduce competing choices. Evaluation should examine how navigation mechanisms work together with page titles, contextual headings, selected navigation states, and process indicators to communicate the user's current location and available destinations. These orientation cues should remain meaningful when users enter an interface directly through a saved link, notification, search result, or another application rather than follow an expected path from the home page.

While **user orientation** helps users understand their current location, **navigation continuity** allows them to move between related interfaces without unnecessarily losing information or interaction context. Returning to a previous location should not require users to reconstruct valid selections, repeat completed activities, or locate information that was already available. However, the suitability of state preservation depends on the intended activity because some transitions may legitimately reset information or establish a new context. Evaluation should therefore examine representative navigation scenarios in relation to both the destination and the resulting interaction state.

| Interaction scenario                  | Representative evaluation consideration                                                      |
| ------------------------------------- | -------------------------------------------------------------------------------------------- |
| Returning from a product details page | Check whether search results, selected filters, and browsing position are retained.          |
| Moving between account sections       | Check whether users can continue their activity without losing relevant information.         |
| Returning to a previous process step  | Check whether previously entered information is retained where appropriate.                  |
| Following a link during a task        | Check whether users can easily return to the task they were performing.                      |
| Opening a page through a direct link  | Check whether users can identify their location and navigate to other relevant pages.        |
| Cancelling an ongoing task            | Check whether users return to an appropriate page and whether changes are handled correctly. |
| Navigating to the wrong page          | Check whether users can recognize their mistake and return to the intended page.             |

!!! example "Evaluating Navigation Continuity During Product Discovery"

    A customer applies several filtering conditions to a product catalog, scrolls through the results, and opens a product details page. After reviewing the product, the customer returns to the catalog, but the application removes the selected filters and displays the beginning of the unfiltered results. Although the navigation mechanism correctly returns the customer to the intended destination, the loss of interaction context requires the customer to reconstruct previous selections and locate the earlier browsing position. The evaluator identifies a potential usability problem associated with navigation continuity rather than the functional correctness of navigation.

The additional effort introduced by the loss of interaction context illustrates why navigation efficiency should be evaluated in relation to the intended user goal rather than solely through the number of required actions. A short interaction path may require difficult decisions or knowledge that unfamiliar users do not possess, whereas a longer path containing clearly differentiated options may be easier to understand and follow. Evaluation should therefore consider unnecessary transitions, repeated decisions, misleading destinations, and avoidable returns to previously visited interfaces, while recognizing that inspection identifies potential sources of inefficiency rather than establishing measured interaction effort. The suitability of navigation structures also depends on how destinations, available actions, and relationships between interface elements are communicated through content, layout, and visual hierarchy.

## Content, Layout, and Visual Hierarchy

Content, layout, and visual hierarchy influence how users locate information, understand its meaning, and identify available actions. While content provides the information required to perform intended activities, layout establishes relationships between interface elements, and visual hierarchy communicates their relative importance. Content evaluation should therefore examine whether users receive relevant information at the appropriate stage of interaction, using terminology that corresponds to their language and domain knowledge. Consistent wording helps users recognize related information and functionality across interfaces, while timely presentation supports informed decisions. For example, delivery restrictions and additional purchasing costs should be communicated before customers make decisions that depend on them.

The amount of information presented should reflect the complexity of the activity and the experience of intended users because excessive detail may obscure relevant information, whereas insufficient detail may require additional interactions or prevent informed decisions. Progressive disclosure can help manage information density by presenting essential information directly and making supplementary details available when needed. Its effectiveness depends on layout and visual hierarchy, which help users distinguish essential information from supplementary content and recognize relationships between information and actions. Evaluation should therefore consider both **readability**, which concerns the ease of reading textual information, and **scannability**, which concerns the ease of identifying relevant information without reading the entire content.

| Presentation characteristic | Representative evaluation consideration                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| Text size and style         | Whether typography supports comfortable reading under representative conditions.          |
| Line length                 | Whether text blocks support continuous reading without unnecessary effort.                |
| Line and paragraph spacing  | Whether spacing helps users follow text and distinguish separate ideas.                   |
| Headings                    | Whether headings communicate content structure and support information discovery.         |
| Paragraph structure         | Whether information is organized into meaningful and manageable units.                    |
| Spatial organization        | Whether positioning and grouping communicate relationships between elements.              |
| Labels and values           | Whether corresponding labels and values can be readily associated.                        |
| Tabular presentation        | Whether structured information supports identification and comparison of relevant values. |
| Visual emphasis             | Whether visual prominence corresponds to the importance of information and actions.       |

The suitability of these presentation characteristics depends on the intended activity and current interaction state because the relative importance of information and actions may change as users progress through an activity.

!!! example "Evaluating Visual Hierarchy During Checkout"

    An online shopping application displays promotional offers more prominently than the final payable amount during checkout. Although the purchasing information is available, its visual presentation may direct attention toward supplementary content rather than information required for completing the purchase. However, following an unsuccessful payment attempt, greater emphasis on alternative payment methods may become appropriate. The evaluator examines whether visual prominence corresponds to the information and actions relevant to the customer's current interaction state.

The relationship between visual prominence and interaction context should also be examined across representative devices and display conditions because changes in available space may affect information grouping, reading order, and relationships between content and actions. Evaluation should establish whether these adaptations preserve the information and interaction relationships necessary for completing the intended activity rather than require identical layouts across configurations. Requirements concerning contrast, text resizing, reflow, and other accessibility properties are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md), while technical rendering and environment-specific failures are addressed in [Compatibility Testing Level 2](../../compatibility_testing/2_level/2_compatibility_testing.md).

## Forms and Data Entry

Forms and data entry mechanisms enable users to provide information required for activities such as account registration, authentication, product purchasing, and information management. Whereas functional testing establishes whether entered information is processed according to specified requirements, usability evaluation examines whether users can understand what information is required, provide it using appropriate interaction mechanisms, and complete the activity without unnecessary effort or uncertainty. Evaluation should therefore begin by considering whether each requested value contributes to the intended activity because unnecessary fields increase interaction effort and may introduce uncertainty about why particular information is required. This is especially important when users are asked to provide personal or sensitive information that may be optional or more appropriately collected at a later stage.

Once the necessary information has been established, field identification and input expectations should be evaluated together because recognizing the purpose of a field does not necessarily establish that users understand what constitutes an acceptable value. Labels should communicate the requested information, while supplementary instructions should clarify requirements that are not apparent from the label alone.

| Field characteristic   | Representative evaluation consideration                                                   |
| ---------------------- | ----------------------------------------------------------------------------------------- |
| Field label            | Check whether users understand what information they need to enter.                       |
| Required field         | Check whether users can identify which fields must be completed.                          |
| Optional field         | Check whether users can identify which fields may be left empty.                          |
| Input format           | Check whether users understand the expected format, such as a date or phone number.       |
| Input restrictions     | Check whether users understand limits on input length, values, or allowed characters.     |
| Placeholder            | Check whether placeholders provide useful examples without replacing field labels.        |
| Default value          | Check whether prefilled values are appropriate and do not mislead users.                  |
| Supporting explanation | Check whether users receive sufficient guidance when unfamiliar information is requested. |

Input expectations should reflect applicable regional conventions, business rules, and interaction conditions. Telephone numbers, postal codes, dates, and addresses may follow different conventions, so guidance and restrictions should accommodate supported variations rather than assume that all users provide information in the same format. These expectations should also influence the organization of the form because related values and their dependencies determine the sequence in which information can be provided conveniently. Evaluation should examine field grouping, ordering, section headings, and conditional fields, together with the suitability of the mechanisms through which users provide individual values.

| Input mechanism      | Representative evaluation consideration                                                         |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| Text field           | Check whether entering text freely is appropriate for the requested information.                |
| Text area            | Check whether users can easily enter, review, and edit longer text.                             |
| Radio buttons        | Check whether users can compare available options and understand that only one can be selected. |
| Checkboxes           | Check whether users understand which options can be selected independently.                     |
| Dropdown list        | Check whether users can easily find and select the required option.                             |
| Searchable selection | Check whether users can quickly find the required option by searching a large list.             |
| Date picker          | Check whether users can easily find, select, and change the required date.                      |
| Numeric input        | Check whether users can easily enter and adjust numerical values.                               |
| File upload          | Check whether users can select, review, replace, and remove files before submission.            |

The suitability of an input mechanism depends on the nature of the requested information, the available options, and the circumstances under which users provide it. A date picker may support the selection of a nearby delivery date but introduce considerable effort when users must navigate through several decades to enter a date of birth. Similarly, a dropdown list may be suitable for a small collection of recognizable options, whereas a searchable selection mechanism may better support extensive collections. Alongside selecting appropriate input mechanisms, interaction effort can be reduced through autofill, autocomplete, suggestions, input masks, saved information, and automatically derived values. Evaluation should examine whether these mechanisms accommodate valid alternatives, pasting, and browser autofill without disrupting manual entry or editing. Automatically supplied values should remain recognizable, reviewable, and modifiable so that reduced interaction effort does not come at the expense of user control.

!!! example "Evaluating Address Entry Assistance"

    An online shopping application allows returning customers to reuse saved delivery addresses and provides address suggestions when new information is entered. During evaluation, selecting a suggested address removes a manually entered apartment number. Although the suggestion mechanism generally reduces data entry effort, customers may not recognize that part of their information has been removed. The evaluator examines whether suggested addresses can be reviewed and modified without losing manually supplied details.

While input assistance helps users provide information, validation feedback helps them recognize and correct incorrect or incomplete values. Its timing should correspond to the nature of the requested information because immediate feedback may prevent unnecessary progression with invalid values, whereas validation performed before users have had a reasonable opportunity to complete an entry may introduce distraction and confusion.

| Validation approach               | Representative evaluation consideration                                                           |
| --------------------------------- | ------------------------------------------------------------------------------------------------- |
| Validation while entering data    | Check whether feedback helps users enter valid data without reporting errors too early.           |
| Validation after leaving a field  | Check whether users receive clear feedback after completing and leaving a field.                  |
| Validation before the next step   | Check whether users are informed of errors before proceeding to the next step.                    |
| Validation when submitting a form | Check whether users can identify and correct all remaining errors after attempting submission.    |
| Validation across related fields  | Check whether users understand why related field values are incompatible and how to correct them. |

When validation identifies a problem, users should be able to locate the affected information, understand the applicable restriction, and correct the value without losing unrelated entries. This becomes particularly important in multistage forms, where dividing information into manageable sections may reduce cognitive effort but introduce navigation difficulties and obscure relationships between earlier and subsequent entries. Evaluation should examine whether users can recognize their current stage, understand remaining requirements, and return to previous stages without repeating completed work. Valid information should also be preserved during unsuccessful submissions, temporary interruptions, and modifications to dependent values, provided that its retention complies with applicable security and privacy requirements. Before consequential submission, users should have an appropriate opportunity to review and correct the provided information, while processing and completion feedback should communicate the resulting state. These considerations are developed further in [Interaction Controls and Feedback](#interaction-controls-and-feedback) and [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance).

The suitability of data entry mechanisms should be evaluated under representative interaction conditions because the required effort may vary considerably between devices, input mechanisms, and usage circumstances. A form that supports efficient keyboard interaction on a desktop computer may require additional effort on a mobile device when users repeatedly switch between keyboard layouts, scroll between related fields, or lose sight of supporting instructions. Evaluation should therefore establish whether the adapted interaction continues to support the intended activity rather than require identical presentation across devices. Detailed accessibility requirements concerning form labels, accessible names, keyboard interaction, and error identification are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md#accessible-forms-and-error-handling). These data entry considerations also apply to information retrieval activities, where users must formulate queries, interpret returned information, and refine their selections.

## Search, Filtering, and Sorting

Search, filtering, and sorting mechanisms support information retrieval by enabling users to locate relevant items, narrow available collections, and organize results according to their needs. Search allows users to express information needs through queries, filtering restricts collections according to selected conditions, and sorting changes the presentation order of available results. Whereas functional testing establishes whether these mechanisms produce the expected results, usability evaluation examines whether users can express their information needs, interpret the returned results, and refine their interactions without unnecessary effort. Although each mechanism serves a different purpose, their combined behavior should also be evaluated because users may move between them throughout a single information discovery activity.

Search functionality should correspond to the information needs and terminology of intended users, who may know the exact name of an item, possess only partial information about it, or describe their needs through relevant characteristics. The supported search interactions should allow users to express these needs without requiring knowledge of internal classification structures or query processing rules.

| Search interaction     | Representative evaluation consideration                                                 |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Exact item search      | Whether users can locate known items using recognizable names or identifiers.           |
| Partial query entry    | Whether incomplete information can support meaningful search attempts.                  |
| Descriptive search     | Whether users can express information needs through relevant characteristics.           |
| Query modification     | Whether existing queries can be reviewed and refined without unnecessary reentry.       |
| Search scope selection | Whether users can understand and modify the collection within which they are searching. |
| Search history         | Whether previous queries can be recognized and reused where appropriate.                |
| Query clearing         | Whether users can remove an existing query and initiate another search conveniently.    |

The suitability of search interactions depends on the intended purpose of the search mechanism. A search facility designed for retrieving records through unique identifiers may require more precise input than a product discovery mechanism intended for general customers. Where users have difficulty formulating suitable queries, autocomplete, suggested categories, spelling assistance, and alternative terminology may support information discovery without restricting valid alternatives. Automatic query correction requires particular attention because it may change the intended meaning, making it important for users to recognize modifications and recover their original queries where appropriate. While these mechanisms support query formulation, the subsequent presentation of search results should help users assess the relevance of returned information and determine whether further refinement is necessary.

| Result presentation element | Representative evaluation consideration                                              |
| --------------------------- | ------------------------------------------------------------------------------------ |
| Submitted query             | Whether users can recognize the query associated with the displayed results.         |
| Result count                | Whether the amount of available information is communicated meaningfully.            |
| Result identification       | Whether individual results can be distinguished through recognizable information.    |
| Result descriptions         | Whether sufficient information is available to assess potential relevance.           |
| Result differentiation      | Whether meaningful differences between similar results can be recognized.            |
| Result ordering             | Whether the presentation order supports the intended information discovery activity. |
| Result categories           | Whether distinctions between different result types are understandable.              |
| Promoted results            | Whether promoted content can be distinguished from other results where relevant.     |

The information presented for individual results should correspond to the decisions users are expected to make before opening additional details. Product search results, for example, may need to communicate price, availability, product type, and other distinguishing characteristics, whereas document search results may require titles, publication dates, and relevant content excerpts. Insufficient information may require users to repeatedly open individual results, while excessive detail may make comparison unnecessarily difficult. These considerations build on the presentation principles examined in [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy). When the available collection remains too broad for convenient exploration, filtering provides a means of narrowing it according to characteristics relevant to the user's information needs.

| Filtering characteristic  | Representative evaluation consideration                                              |
| ------------------------- | ------------------------------------------------------------------------------------ |
| Filter availability       | Whether relevant filtering options can be readily identified.                        |
| Filter terminology        | Whether filter names and values communicate understandable meanings.                 |
| Filter organization       | Whether related filtering conditions are grouped appropriately.                      |
| Filter relevance          | Whether available conditions correspond to meaningful information needs.             |
| Selection mechanisms      | Whether individual values, multiple values, and ranges can be selected conveniently. |
| Filter dependencies       | Whether relationships between dependent filtering conditions are understandable.     |
| Applied filter visibility | Whether currently selected conditions remain identifiable.                           |
| Filter modification       | Whether existing conditions can be adjusted without unnecessary repetition.          |
| Filter removal            | Whether individual conditions can be removed conveniently.                           |
| Filter reset              | Whether users can return to an appropriate unfiltered state.                         |

The suitability of filtering conditions depends on the characteristics users recognize and consider when making decisions. Internally meaningful classifications, such as inventory codes, may support administrative activities but provide little value to customers who select products according to price, size, material, or availability. The selection mechanism should similarly correspond to the nature and number of available values. Independent characteristics may be presented through checkboxes, whereas numerical ranges may be supported through direct value entry, predefined intervals, or adjustable range controls. Evaluation should examine whether these mechanisms allow users to express their intended conditions with appropriate precision and effort.

As users combine filtering conditions, the relationship between selected values becomes increasingly important. Evaluation should exercise combinations within and across filter groups, dependent selections, and unavailable options to determine whether users can understand how additional selections broaden or restrict the collection. This includes examining whether individual conditions can be modified without reconstructing unrelated selections and whether incompatible combinations are communicated clearly.

!!! example "Evaluating Combined Filtering Conditions"

    An online shopping application allows customers to filter footwear by size, color, price, and availability. After selecting size 42 and a maximum price of €100, a customer selects two preferred colors. The interface displays fewer results but does not indicate whether products must satisfy both color selections or either of them. The evaluator examines whether the presentation of applied conditions and resulting feedback allows customers to understand and refine the combined selection without requiring knowledge of the underlying logical expressions.

The ability to refine combined conditions also depends on when selections are applied. Immediate updates can provide useful feedback during exploration, but frequent changes may interrupt interaction when users intend to select several conditions. Requiring explicit application may support more deliberate refinement, particularly on interfaces with limited display space, provided that users can distinguish pending selections from conditions already applied to the results.

Unlike filtering, sorting changes the presentation order without inherently changing which items belong to the collection. Its evaluation should examine the discoverability of sorting controls, the suitability of default ordering, the clarity of available options, and the visibility and preservation of the active order. Price, publication date, popularity, relevance, and alphabetical order support different information needs, making understandable terminology particularly important. For example, `Price: low to high` may communicate the intended order more directly than `Price ascending`, while `Recommended` may require additional explanation when its meaning influences user decisions.

Since users may repeatedly search, filter, and sort results while refining their information needs, evaluation should examine how changes to one mechanism affect the others. The interface should preserve relevant interaction conditions unless modification is necessary to maintain a meaningful result collection, in which case the resulting changes should be understandable.

| Combined interaction scenario | Representative evaluation consideration                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| Filtering search results      | Whether available filters correspond to the current search collection.                                    |
| Sorting filtered results      | Whether changing the order preserves the intended filtering conditions.                                   |
| Modifying a search query      | Whether existing filters are retained or adjusted in an understandable manner.                            |
| Changing the search scope     | Whether incompatible filtering conditions are handled predictably.                                        |
| Removing a search query       | Whether the resulting collection and remaining conditions are understandable.                             |
| Returning from result details | Whether the previous query, filters, sorting order, and browsing context are preserved where appropriate. |

The relationships between retrieval mechanisms become particularly important when users cannot locate relevant information. An unsuccessful retrieval attempt may result from an unsuitable query, restrictive filtering conditions, unavailable information, or interrupted processing. Evaluation should examine whether users can distinguish these circumstances and refine their interactions without unnecessarily restarting the information discovery activity.

| Unsuccessful retrieval scenario | Representative evaluation consideration                                            |
| ------------------------------- | ---------------------------------------------------------------------------------- |
| No matching search results      | Whether the outcome is understandable and suitable query refinement is supported.  |
| Excessively restrictive filters | Whether applied conditions remain identifiable and can be adjusted conveniently.   |
| Unavailable filter combinations | Whether users can recognize incompatible or unavailable selections.                |
| Irrelevant results              | Whether users can refine the query or establish a more suitable search scope.      |
| Excessive result volume         | Whether filtering and sorting mechanisms support further refinement.               |
| Interrupted result retrieval    | Whether temporary problems can be distinguished from a genuine absence of results. |

The absence of results should not be presented as evidence that the requested information does not exist when the application cannot establish that conclusion. For example, displaying `No products found` while concealing applied filters within a collapsed panel may prevent customers from identifying which conditions restricted the collection. Keeping applied conditions visible and allowing individual selections to be removed supports recovery without discarding previous interaction progress.

When documenting identified usability problems, evaluators should preserve the submitted query, applied filtering conditions, selected sorting order, relevant collection state, and interaction sequence where these details are necessary to reproduce the difficulty. Findings should distinguish incorrect retrieval behavior from difficulties associated with expressing information needs, interpreting results, or refining selections. Where the anticipated consequences concern actual information discovery performance, complementary evidence from representative users may be required.

Effective information retrieval also depends on whether users can recognize when their actions have been received, whether results are being updated, and whether the displayed collection corresponds to their latest selections. Delayed or unclear updates may introduce uncertainty even when the underlying retrieval mechanisms function correctly. These considerations extend beyond information retrieval and concern the broader relationship between interaction controls, system state, and feedback.

## Interaction Controls and Feedback

Interaction controls enable users to perform actions, modify information, select options, and influence the state of an application, while feedback communicates how the application responds to those interactions. Their usability depends on whether users can recognize available actions, understand their expected outcomes, operate the corresponding controls, and interpret the resulting system responses. Recognizing an interactive element does not necessarily establish that its purpose is understood, which makes the relationship between affordances and signifiers particularly important. An **affordance** concerns the actions that an interaction mechanism makes possible, whereas a **signifier** communicates how or where an action can be performed. Evaluation should therefore examine whether the appearance, labeling, and context of interaction controls provide sufficient information for users to recognize and understand the actions they support.

The suitability of an interaction control depends on the action being performed, the nature of the available choices, and the intended interaction conditions. Evaluation should consider how the selected mechanism supports the intended activity rather than assume that particular interface components are universally preferable.

| Interaction control | Representative evaluation consideration                                              |
| ------------------- | -------------------------------------------------------------------------------------|
| Button              | Whether the control communicates the action it initiates and its expected outcome.   |
| Link                | Whether the destination or navigation outcome is understandable.                     |
| Icon control        | Whether the represented action can be recognized from its appearance and context.    |
| Toggle switch       | Whether the controlled setting and its current state are understandable.             |
| Checkbox            | Whether the meaning and independence of available selections are understandable.     |
| Radio button        | Whether mutually exclusive options can be recognized and compared.                   |
| Slider              | Whether the required value can be selected with appropriate precision and effort.    |
| Expandable control  | Whether additional content can be discovered and its expanded state recognized.      |
| Contextual menu     | Whether relevant actions can be discovered within the current interaction context.   |
| Gesture control     | Whether supported gestures can be discovered, understood, and performed conveniently.|
| Drag and drop       | Whether movable elements, available destinations, and resulting changes are clear.   |

The same interaction mechanism may support usability in one context while introducing difficulties in another. A toggle switch may communicate an immediately applied setting effectively, whereas a checkbox may be more suitable when several preferences are selected before submission. Regardless of the selected mechanism, control labels and behavior should establish predictable relationships between actions and outcomes. Labels such as `Continue`, `Save`, `Apply`, and `Confirm` may be appropriate when their meaning is established by the surrounding context, but they can introduce uncertainty when several actions are available or their consequences are unclear. Comparable controls should communicate similar meanings and produce predictable behavior under comparable conditions, allowing users to apply knowledge acquired during previous interactions. Different mechanisms may nevertheless be appropriate for different activities, provided that their purpose and behavior remain understandable.

Predictability also depends on whether changes in control appearance, availability, and behavior communicate the current interaction state. Evaluation should examine whether users can distinguish available actions from unavailable ones, recognize their selections, and understand how previous interactions have affected the interface.

| Control state | Representative evaluation consideration                                          |
| ------------- | -------------------------------------------------------------------------------- |
| Available     | Whether the control can be recognized as available for interaction.              |
| Unavailable   | Whether the reason for unavailability can be understood where relevant.          |
| Selected      | Whether the currently selected option or value is recognizable.                  |
| Unselected    | Whether available alternatives can be distinguished from selected options.       |
| Active        | Whether the currently active control, view, or interaction mode is identifiable. |
| Expanded      | Whether users can recognize that additional content or options are displayed.    |
| Collapsed     | Whether users can recognize that additional content or options remain available. |
| Processing    | Whether users can determine that an initiated action is being processed.         |
| Completed     | Whether users can recognize that the associated action has been completed.       |

Communicating a control state is particularly important when its availability depends on the completion of other activities. For example, an unavailable `Place order` button may correctly prevent incomplete submission but introduce unnecessary effort when customers must inspect several checkout sections to determine which information remains incomplete. The evaluation should therefore examine whether the interface communicates not only that an action is unavailable but also what users must do before it becomes available.

Interaction efficiency depends on the frequency, complexity, and physical effort associated with operating controls. Frequently performed actions should avoid unnecessary activation steps, repeated confirmations, and excessive movement between related interface elements. Alternative mechanisms, such as keyboard shortcuts, direct value entry, gestures, and actions applied to multiple selected items, may support experienced users without replacing more discoverable mechanisms intended for less familiar users. Their suitability also depends on the physical arrangement of controls and the intended input mechanism because small or closely positioned controls, extensive pointer movement, and repeated gestures may increase interaction effort. Evaluation should consider these conditions rather than rely on arbitrary interaction counts or control dimensions. Applicable accessibility requirements concerning target size, keyboard operation, pointer gestures, and alternative interaction mechanisms are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

While interaction controls communicate the actions users can perform, system feedback communicates what happens after those actions are initiated. Its form and timing should correspond to the nature of the interaction because routine actions may require only a recognizable state change, whereas consequential or prolonged operations may require more explicit information about processing, completion, and available subsequent actions.

| Feedback purpose        | Representative evaluation consideration                                             |
| ----------------------- | ----------------------------------------------------------------------------------- |
| Action acknowledgement  | Whether users can recognize that their interaction has been received.               |
| State change            | Whether changes to selected values, settings, or interface states are recognizable. |
| Processing indication   | Whether users can determine that an initiated operation remains in progress.        |
| Progress communication  | Whether prolonged activities provide meaningful information about progression.      |
| Completion confirmation | Whether users can recognize that an intended action has completed successfully.     |
| Outcome explanation     | Whether the resulting state and its consequences are understandable.                |
| Failure notification    | Whether unsuccessful actions are distinguishable from successful completion.        |
| Next action guidance    | Whether users can determine what further interaction is required where applicable.  |

The selection of feedback mechanisms should reflect the importance, duration, and context of the information being communicated. Control state changes and inline messages may communicate routine outcomes, while persistent notifications may be necessary when users need to review information later. Temporary notifications should remain available long enough to be understood, and dialogs should interrupt interaction only when justified by the importance of their contents. Audio and haptic feedback may complement visual information, provided that suitable alternatives are available where necessary. During prolonged operations, loading and progress indicators should distinguish ongoing processing from an unresponsive interface without implying progress that cannot be established.

!!! example "Evaluating Feedback During Payment Processing"

    A customer submits a payment through an online shopping application, but the interface continues to display the payment form without indicating that processing has started. The purchasing action remains visually unchanged, creating uncertainty about whether another submission is necessary. Even if the underlying payment service prevents duplicate transactions, insufficient feedback may cause repeated interaction and uncertainty about the purchasing outcome. The evaluator examines whether the interface acknowledges the submission, communicates the processing state, manages repeated activation, and provides a recognizable completion or failure outcome.

This example also illustrates the distinction between the usability of processing feedback and the performance efficiency of the underlying operation. An operation may satisfy its specified response time while providing insufficient information about its current state, just as an appropriately presented progress indicator does not establish that the operation satisfies its performance requirements. Usability evaluation examines how users understand and manage an ongoing interaction, including whether they can modify, interrupt, cancel, or reverse actions where appropriate. Since the availability of these actions depends on the current system state and the reversibility of the operation, controls and feedback should communicate which actions remain possible and what consequences may result from performing them. These considerations become particularly important when users need to prevent unintended actions or recover from unsuccessful interactions.

## Error Prevention, Recovery, and User Assistance

Error prevention, recovery, and user assistance support users in avoiding unintended actions, managing unsuccessful interactions, and continuing their intended activities. Since interaction difficulties may arise from misleading terminology, inconsistent behavior, inappropriate defaults, insufficient feedback, or unexpected changes in system conditions, evaluation should examine how the interface contributes to both the occurrence and resolution of problems. Particular attention should be given to unfamiliar activities, consequential decisions, irreversible actions, and circumstances involving limited time or attention. The suitability of error prevention mechanisms should therefore be evaluated in relation to the circumstances that may lead to incorrect or unintended interactions.

| Prevention mechanism        | Representative evaluation consideration                                                  |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| Input constraints           | Whether invalid values are prevented without restricting legitimate input.               |
| Appropriate defaults        | Whether initial values support intended activities without misleading assumptions.       |
| Contextual guidance         | Whether relevant instructions are available before incorrect actions occur.              |
| Conditional availability    | Whether unavailable actions prevent invalid interaction while remaining understandable.  |
| Preventive warnings         | Whether users receive relevant information about potential consequences.                 |
| Confirmation requests       | Whether consequential actions can be reviewed before they are performed.                 |
| Information review          | Whether users can inspect and correct important information before submission.           |
| Duplicate action prevention | Whether repeated activation is managed without introducing uncertainty.                  |
| Automatic correction        | Whether minor mistakes can be corrected without changing the intended meaning.           |

Preventive mechanisms should be proportionate to the likelihood and consequences of potential errors because excessive restrictions and confirmation requests may introduce unnecessary interaction effort. Requiring confirmation for routine actions, for example, may encourage users to acknowledge messages without considering their contents, reducing their effectiveness when confirmation is genuinely necessary. Where confirmation is justified, the request should identify the affected object, explain relevant consequences, and communicate the available choices. An order cancellation dialog containing the actions `Cancel order` and `Keep order` provides clearer guidance than a generic `Are you sure?` message accompanied by `Yes` and `No` buttons. The need for preventive intervention can also be reduced through error tolerance, which accommodates minor variations in capitalization, spacing, and formatting without requiring unnecessary correction. However, automatic interpretation should not silently modify information when the intended meaning is uncertain or the consequences of an incorrect interpretation are significant. Removing unnecessary spaces from a telephone number may support convenient data entry, whereas automatically replacing an unfamiliar delivery address may introduce incorrect information.

When a problem cannot be prevented or accommodated, error communication should provide sufficient information for users to understand the situation and determine how to proceed. The required information and its presentation depend on the nature of the problem, the affected interaction, and the available corrective actions.

| Error communication characteristic | Representative evaluation consideration                                            |
| ---------------------------------- | ---------------------------------------------------------------------------------- |
| Visibility                         | Whether the error notification can be readily identified when needed.              |
| Specificity                        | Whether the message identifies the affected information or operation.              |
| Clarity                            | Whether the problem is described using understandable terminology.                 |
| Accuracy                           | Whether the explanation corresponds to the actual known condition.                 |
| Actionability                      | Whether appropriate corrective or alternative actions are communicated.            |
| Contextual relevance               | Whether the message appears in relation to the affected interaction.               |
| Appropriate tone                   | Whether the message communicates the problem without unnecessary blame.            |
| Persistence                        | Whether relevant error information remains available until it is no longer needed. |

The usefulness of error information depends on both its content and its presentation. Although technical identifiers may support investigation, they should not replace explanations that help users understand unsuccessful outcomes. For example, a payment error containing only `Transaction failed. Error 503` provides insufficient information when customers cannot determine whether payment was completed or another attempt is appropriate. Where the underlying cause or outcome remains uncertain, the interface should communicate the known condition without presenting an unsupported explanation. The presentation of this information should correspond to the location and scope of the problem, with field-specific errors communicated near the affected input and unsuccessful operations affecting an entire activity receiving more prominent notifications. When several problems occur simultaneously, an error summary may help users understand the overall situation, while individual messages allow them to locate and correct specific problems. Validation timing is addressed in [Forms and Data Entry](#forms-and-data-entry), while applicable accessibility requirements are examined in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

Understanding an unsuccessful outcome is necessary for recovery, but users must also be able to perform the actions required to resolve the problem. Depending on the interaction state and the nature of the difficulty, recovery may involve correcting information, restoring a previous state, or establishing an alternative path toward the intended goal.

| Recovery mechanism     | Representative evaluation consideration                                              |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Information correction | Whether incorrect or incomplete values can be modified conveniently.                 |
| Retry                  | Whether unsuccessful operations can be repeated under appropriate conditions.        |
| Undo                   | Whether recently performed actions can be reversed where supported.                  |
| Cancellation           | Whether ongoing or incomplete activities can be discontinued appropriately.          |
| Alternative action     | Whether another suitable interaction path is available when the original path fails. |
| State restoration      | Whether a previous usable interaction state can be recovered where appropriate.      |
| Activity resumption    | Whether interrupted activities can continue without unnecessary repetition.          |
| Assistance escalation  | Whether additional support can be obtained when independent recovery is unavailable. |

The suitability of a recovery mechanism depends on the current system state, the reversibility of the action, and the consequences of repeating or modifying it. Retrying an unsuccessful search may be straightforward, whereas repeating a payment attempt may require confirmation that the original transaction was not completed. Such differences should be examined through scenarios involving temporary service failures, expired sessions, unavailable resources, interrupted submissions, partial completion, and changed business conditions. Across these scenarios, recovery should preserve valid information and completed work where applicable security, privacy, and business requirements permit. For example, when a product becomes unavailable during checkout, customers should be able to remove or replace it without unnecessarily reconstructing the shopping cart or reentering unrelated delivery information. Following a corrective action, the interface should communicate the resulting state so that users can distinguish completed activities from incomplete ones, recognize whether the problem has been resolved, and determine whether further interaction is necessary.

Although prevention and recovery mechanisms address potential and existing interaction difficulties, users may also require additional knowledge to understand functionality and perform unfamiliar or complex activities. User assistance can provide this knowledge directly within the interface or through separate supporting resources, depending on the complexity of the information and the circumstances under which it is required.

| Assistance mechanism       | Representative evaluation consideration                                                  |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| Inline instructions        | Whether essential guidance is available near the corresponding information or action.    |
| Contextual help            | Whether explanations address the functionality or interaction currently being used.      |
| Tooltips                   | Whether supplementary explanations can be discovered and understood when needed.         |
| Input examples             | Whether examples clarify expected information or supported interaction procedures.       |
| Onboarding                 | Whether introductory guidance supports initial understanding of the application.         |
| Guided walkthroughs        | Whether sequential instructions support learning or completing unfamiliar activities.    |
| Interactive tutorials      | Whether users can practice relevant interactions and understand their outcomes.          |
| Help documentation         | Whether detailed explanations can be located and applied to relevant activities.         |
| Frequently asked questions | Whether common questions and difficulties receive meaningful answers.                    |
| Support mechanisms         | Whether users can obtain additional assistance when available guidance is insufficient.  |

The relevance, timing, and amount of assistance should correspond to the user's knowledge and current activity because guidance presented too early may be forgotten before it becomes relevant, while guidance provided only after an unsuccessful interaction may fail to prevent avoidable difficulties. Essential instructions should therefore be available before users make decisions that depend on them, with supplementary information accessible when needed through the progressive disclosure mechanisms examined in [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy). This distinction is particularly important for onboarding and guided learning, where the objective is to support the transition from instructed to independent interaction rather than require users to memorize extensive information before beginning an activity. Evaluation should examine whether users can recognize their progress, dismiss nonessential guidance, revisit explanations, and apply acquired knowledge to subsequent activities. Completing an introductory sequence does not independently establish learnability because users may successfully follow instructions without understanding how to perform the same activity independently.

When the required knowledge cannot be presented conveniently within the primary interface, help documentation should allow users to locate relevant explanations and apply them to their current activities. Its evaluation should therefore be based on representative information needs rather than solely on the inspection of individual articles. Topic organization, titles, retrieval mechanisms, and terminology should support information discovery, while practical accuracy can be examined by following documented procedures in the corresponding application version. Since changes to functionality, navigation, or interaction behavior may invalidate previously accurate guidance, documentation should also be considered during usability regression testing. Regardless of whether assistance is embedded within the interface or provided separately, accessing it should not unnecessarily disrupt the primary activity. Users should be able to consult relevant guidance and return to their previous interaction state without losing information or repeating completed work. Evaluation should also consider whether assistance remains usable across representative devices and input mechanisms, particularly when guidance depends on pointer hovering or occupies substantial display space. Applicable accessibility requirements are addressed in [Accessibility Testing Level 2](../../accessibility_testing/2_level/2_accessibility_testing.md).

The use of assistance should be interpreted in relation to the complexity and frequency of the activity. Consulting documentation may be appropriate for complex or infrequently performed activities, whereas repeated requests for assistance during routine interactions may indicate that guidance compensates for unclear terminology, misleading controls, or poorly organized functionality. Evaluation should therefore distinguish between activities completed without assistance, those completed using available product assistance, and those requiring external intervention from an evaluator or another person. This distinction becomes particularly important when evaluating complete user processes because difficulties encountered at individual stages may accumulate and affect the user's ability to achieve the overall goal independently.

## Usability Evaluation of Complete User Processes

Usability testing of complete user processes examines whether intended users can achieve meaningful goals through a sequence of related interactions, decisions, and system responses. Although individual interfaces and interaction mechanisms may provide satisfactory usability when evaluated independently, difficulties may emerge from their relationships, transitions, dependencies, and cumulative interaction effort. Whereas functional testing establishes whether the participating functionality produces the expected business outcome, usability evaluation examines whether users can achieve that outcome effectively, efficiently, and with an appropriate level of satisfaction under representative conditions. A purchasing process may correctly create an order and process its payment while requiring customers to repeatedly provide information, interpret inconsistent terminology, or navigate between unrelated interfaces. Process-level evaluation therefore integrates the usability focus areas examined throughout the preceding sections to identify difficulties that may not become apparent when individual features are evaluated separately.

The selection of processes should reflect intended user goals, established usability requirements, representative contexts of use, and identified usability risks. Particular attention should be given to essential functionality, frequently performed activities, unfamiliar procedures, consequential decisions, and processes involving multiple interacting capabilities. Representative processes include account registration and recovery, product discovery and purchasing, order management, returns, preference changes, and information submission. Their starting and completion conditions should be defined from the user's perspective rather than according to individual application pages, technical components, or isolated business operations. For example, successful payment processing may represent an intermediate system outcome, while the customer's goal also requires recognizing that an order has been created and understanding any remaining activities. These boundaries provide a basis for preparing representative task scenarios using the principles established in [Usability Test Design and Preparation](#usability-test-design-and-preparation).

!!! example "Defining the Scope of a Complete Purchasing Process"

    An online shopping application enables customers to discover products, manage a shopping cart, provide delivery information, select payment methods, and complete purchases. The usability evaluation focuses on a first-time customer who wants to purchase waterproof hiking shoes in size 42 within a budget of €100, including delivery costs. The process begins when the customer accesses the application and ends when the customer has successfully purchased a suitable product and can recognize that the order has been confirmed.

    The evaluation encompasses the following process stages.

    | Stage                | Intended user activity                                                |
    | -------------------- | --------------------------------------------------------------------- |
    | Product discovery    | Locate products that satisfy the specified purchasing needs.          |
    | Product assessment   | Examine relevant characteristics, availability, and pricing.          |
    | Product selection    | Select a suitable product and its required configuration.             |
    | Cart review          | Verify selected products, quantities, and available cost information. |
    | Delivery preparation | Provide delivery information and select a suitable delivery method.   |
    | Payment preparation  | Select a payment method and review the final purchasing conditions.   |
    | Purchase submission  | Submit the purchase and interpret the processing state.               |
    | Order confirmation   | Recognize successful purchasing and identify the resulting order.     |

    These stages describe the activities involved in achieving the intended outcome without prescribing the exact interaction path. Customers may discover suitable products through category navigation, search, filtering, or another supported mechanism, provided that the resulting purchase satisfies the established task conditions.

A complete process should be evaluated as a continuous interaction rather than a collection of independently executed checks because resetting the application state between stages may conceal difficulties associated with information preservation, accumulated decisions, and knowledge acquired during earlier interactions. Evaluators should therefore follow representative processes from their established starting conditions while preserving the interaction history and resulting system state. Throughout this interaction, [Heuristic Evaluation](#heuristic-evaluation) and [Cognitive Walkthrough](#cognitive-walkthrough) can be applied to investigate recurring problems, action discovery, and the interpretation of feedback across successive stages, while checklist-based evaluation supports the examination of established process requirements.

Process progression should communicate the relationship between the current activity and the overall user goal, allowing users to understand which activities have been completed, what remains necessary, and whether earlier decisions can still be modified. Explicit progress indicators may support this understanding in complex processes, whereas shorter or familiar activities may communicate progression sufficiently through the interface itself. Building on [Navigation and Information Architecture](#navigation-and-information-architecture), [Content, Layout, and Visual Hierarchy](#content-layout-and-visual-hierarchy), and [Forms and Data Entry](#forms-and-data-entry), evaluation should pay particular attention to transitions between stages because information presented earlier may be required later, previous selections may influence available options, and changes in terminology or presentation may affect the interpretation of previously acquired knowledge.

| Transition characteristic | Representative evaluation consideration                                             |
| ------------------------- | ----------------------------------------------------------------------------------- |
| Context preservation      | Whether relevant information remains available after moving between stages.         |
| Information transfer      | Whether previously supplied information can be reused where appropriate.            |
| Selection continuity      | Whether earlier selections remain recognizable and applicable.                      |
| Terminology continuity    | Whether related concepts retain consistent meanings across interfaces.              |
| Dependency communication  | Whether the effects of earlier decisions on later activities are understandable.    |
| State transition feedback | Whether changes in process state and available actions are communicated.            |
| Return navigation         | Whether earlier stages can be revisited without unnecessary loss of completed work. |
| External transitions      | Whether movement between participating services preserves sufficient context.       |

The relationships between process stages also influence cumulative interaction effort because individually minor inconveniences may become significant when repeated throughout an activity. Evaluation should consider repeated data entry, decisions, confirmations, navigation, information recall, assistance, and recovery in relation to their combined contribution to the intended outcome. However, additional interactions may be justified by security verification, informed consent, review, or error prevention. Inspection should therefore distinguish potentially unnecessary effort from interactions that serve a meaningful purpose, while actual interaction efficiency requires participant evidence and appropriate measurements, as addressed in [Usability Testing Level 3](../3_level/3_usability_testing.md).

!!! example "Evaluating Cumulative Effort During Checkout"

    An online shopping application requires customers to confirm their contact information, delivery address, delivery method, billing address, and payment selection through separate dialogs. Each dialog communicates its purpose clearly and operates consistently, but customers must repeatedly acknowledge information that they have already reviewed. The evaluator identifies a potential process-level usability problem because the combined confirmation effort may be disproportionate to the purchasing activity. Consolidating relevant information into a meaningful review stage could reduce repetition while preserving necessary opportunities for verification.

Complete user processes should accommodate relevant differences in user goals, experience, preferences, and interaction circumstances. A first-time customer may require guidance when selecting delivery and payment options, whereas a returning customer may benefit from reusing previously supplied information. Users may also need to modify earlier decisions, interrupt an activity, or follow an alternative path when the original conditions change. Evaluating only the shortest or most straightforward interaction path may therefore overlook difficulties encountered during legitimate variations of the same process.

| Process variation      | Representative evaluation consideration                                                 |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Standard process       | Whether the intended goal can be achieved under ordinary interaction conditions.        |
| Alternative path       | Whether another supported interaction sequence provides a meaningful route to the goal. |
| Returning user         | Whether previously acquired knowledge and available information support interaction.    |
| First-time user        | Whether the process can be understood without unsupported assumptions about experience. |
| Modified selection     | Whether earlier decisions can be changed without unnecessary repetition.                |
| Interrupted process    | Whether users can understand the resulting state and resume where appropriate.          |
| Unsuccessful operation | Whether users can recover from a problem occurring within the process.                  |
| Changed conditions     | Whether users can adapt their activities when relevant circumstances change.            |

The selection of process variations should reflect representative usage conditions and identified risks rather than attempt to cover every possible interaction sequence. A variation is particularly relevant when it introduces different decisions, information requirements, transitions, or recovery mechanisms that may affect usability. Several technically distinct paths may provide equivalent interaction experiences, whereas a relatively small change in process conditions may introduce a substantially different usability challenge. This is especially important when evaluating recovery because resolving an individual error does not necessarily establish that users can continue toward their original goal. A corrective action may restore the immediate interface while removing earlier selections, invalidating completed stages, or introducing uncertainty about the overall process state. The principles established in [Error Prevention, Recovery, and User Assistance](#error-prevention-recovery-and-user-assistance) should therefore be applied to the consequences of difficulties across the remaining process rather than only to the affected interaction.

Some user processes extend beyond a single application and involve external services, communication channels, or interactions occurring at different times. Purchasing may involve an external payment provider, account recovery may require access to an email application, and product returns may require instructions delivered after a request has been submitted. Where these transitions fall within the evaluation scope, evaluators should examine whether users understand why the transition occurs, recognize the relationship between participating services, and determine how to continue the intended activity. Access restrictions, unavailable test environments, and organizational responsibilities may limit the evaluation of externally provided interfaces. Such limitations should be recorded because excluding a participating interaction may prevent a complete assessment of the process. Nevertheless, the application can still be evaluated with respect to the guidance provided before the transition, the preservation of relevant context, and the communication of resulting states after users return.

The communication of process completion extends the principles established in [Interaction Controls and Feedback](#interaction-controls-and-feedback) from individual actions to overall goal achievement. Evaluation should examine whether completion feedback allows users to recognize the resulting outcome and determine whether further activities remain necessary. Successful completion should be distinguishable from intermediate states such as submitted, awaiting confirmation, or processing, particularly when an operation will be completed later or depends on an external service.

Process-level evaluation coverage should reflect the relationships between selected user processes, representative user profiles, interaction conditions, applicable requirements, and relevant process variations. Evaluating every individual interface does not establish that all meaningful process transitions have been examined, just as successful execution of one interaction path does not establish that alternative paths provide equivalent usability. The **Test Coverage Matrix** can be used to maintain visibility of these relationships and identify areas requiring additional evaluation. When documenting process findings, evaluators should preserve the interaction history needed to establish how a difficulty originated, which stages were affected, and how the observed behavior influenced subsequent activities. This evidence, together with findings from individual interaction mechanisms, provides the basis for investigating usability problems and evaluating applicable requirements.

## Usability Problem Investigation and Evaluation

Usability problem investigation establishes the relationship between an observed interface condition, the intended user activity, and the applicable evaluation criterion. Testers should reproduce the interaction under relevant starting conditions and determine whether the observed behavior constitutes a requirement violation, a deviation from an established interaction principle, or a potential difficulty requiring further evidence. Although a successful functional outcome does not exclude a usability problem, the investigation should distinguish observable interface behavior from its anticipated consequences for users.

| Investigation element | Information to establish                                                            |
| --------------------- | ----------------------------------------------------------------------------------- |
| Context               | Product version, intended user profile, task, and relevant interaction conditions.  |
| Observation           | Actual interface behavior and the sequence necessary to reproduce it.               |
| Evaluation basis      | Applicable requirement, design specification, or usability principle.               |
| Consequence           | Observed effect on the interaction and any anticipated effect on the user goal.     |
| Evidence              | Screenshots, recordings, interaction history, and relevant test data.               |
| Significance          | Importance of the affected task, extent of the problem, and available alternatives. |

These investigation elements should be considered together because the same observed behavior may have different implications depending on the intended activity, applicable requirements, and available alternatives. Establishing this relationship helps testers justify the finding, assess its significance, and determine whether the available evidence is sufficient or further evaluation is required.

!!! example "Investigating a Checkout Interaction Problem"

    A customer can change the delivery method during checkout, but doing so clears unrelated contact information. The tester reproduces the behavior, identifies the affected stages, and records the additional data entry required to continue. If an approved requirement specifies that unrelated information must be preserved, the observation establishes a requirement violation. Otherwise, the finding can be justified against applicable interaction principles, with the anticipated effect on customers distinguished from observed user behavior or measured task performance.

Findings should be recorded in the **Defect Register** or the appropriate evaluation work product, consolidating related observations where they arise from the same underlying problem while preserving the affected scenarios and supporting evidence. The severity of each problem should reflect the importance of the affected user goal, the consequences of the difficulty, and the availability of reasonable alternatives rather than the number of violated heuristics. Following correction, confirmation testing should examine whether the original problem has been resolved under the relevant interaction conditions, while regression testing should investigate unintended effects on related interfaces and process transitions.

Evaluation results should be traced to applicable requirements and planned coverage using the **Requirements Traceability Matrix** and **Test Coverage Matrix** where appropriate. Requirement fulfilment should be distinguished from evaluation coverage by identifying requirements as satisfied, not satisfied, inconclusive, or not evaluated, while excluding genuinely inapplicable requirements from applicable coverage calculations. Counts of executed checks and recorded findings describe testing progress rather than overall usability, following the distinction established in [Software Quality Measurement and Metrics](../../../quality_models_and_characteristics/2_level/2_quality_models_and_characteristics.md#software-quality-measurement-and-metrics). Similarly, inspection findings can identify potential barriers to task completion and sources of unnecessary interaction effort but cannot independently establish actual task completion rates, measured efficiency, or user satisfaction.

The **Test Progress Report** and **Test Completion Report** should communicate established findings, unresolved risks, coverage limitations, and the need for further evaluation. These reports should distinguish conclusions supported by the available evidence from anticipated consequences and unresolved uncertainties because accepting a remaining usability risk does not change the underlying evaluation outcome. Where inspection provides insufficient evidence to determine actual usability outcomes, complementary evaluation techniques may be required. Their practical application through user-based studies, analytical techniques, comparative evaluation, and usability measurement is examined in [Usability Testing Level 3](../3_level/3_usability_testing.md).
